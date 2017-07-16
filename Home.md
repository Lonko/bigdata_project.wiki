# Big Data 2017 - Author and Paper Citation Knowledge Graphs on DBLP	

### Specifiche del progetto
**Input**: grafo delle citazioni dal dataset di [ArnetMiner](https://aminer.org/billboard/aminernetwork), che raccoglie dati estratti da [DBLP](http://dblp.uni-trier.de), [ACM](http://www.acm.org) e altre fonti, sia con nodi che rappresentano autori che con nodi che rappresentano articoli.

**Output**: costruzione dei Knowledge Graph relativi agli articoli e agli autori secondo l'ontologia di dominio di DBLP [SwetoDBLP](http://knoesis.org/swetodblp).

### Scopo
Il progetto prevede l'uso di vari tool per trasformare in diversi grafi i dati in input, fonderli e arricchirli, al fine di costruire dei Knowledge Graph su articoli e autori di ricerche scientifiche.

### Uso
- Creare i grafi di citazioni tra articoli e tra autori in formato .graphml tramite il tool [dblp](https://github.com/fcibecchini/dblp)
  - Dopo aver installato le dipendenze e aver scaricato il dataset, lanciare i seguenti comandi:
    ````
    python aminer.py ParseAminerNetworkDataToCSV --local-scheduler
    python build_graphs.py BuildPaperCitationGraph --local-scheduler
    python build_graphs.py BuildAuthorCitationGraph --local-scheduler
    ````
    Ottenendo in output `paper-citation-graph.graphml` e `author-citation-graph.graphml`

- Importare su [Neo4J](https://neo4j.com/) i grafi graphml così generati tramite il tool [neo4j-graphml](https://github.com/jexp/neo4j-shell-tools)
  - Creare i seguenti indici su Neo4J:
    ````
    create index on :Author(author_name);
    create index on :Paper(title);
    create index on :Author(name);
    create index on :Paper(name);
    ````
  - All'interno di una shell Neo4J: `neo4-shell`
    ````
    import-graphml -i paper-citation-graph.graphml -r PAPER_REFERENCE -b 20000 -c -t
    import-graphml -i author-citation-graph.graphml -r AUTHOR_REFERENCE -b 20000 -c -t
    ````

- Creare l'ontologia aggiornata di SwetoDBLP tramite [swetoDBLP Parser](https://github.com/fcibecchini/swetodblp_parser)
- Importare l'ontologia ottenuta in `output.xml` (in formato RDF/XML) su [BlazeGraph](https://www.blazegraph.com/download/)
- Lanciare spark-submit con la seguente configurazione per fondere i grafi di Neo4J e Blazegraph: 
  ````
  $SPARK_HOME/bin/spark-submit \
	--class "main.Main" \
	--master yarn \
	--driver-memory 12g \
	--conf spark.neo4j.bolt.url=<url> \
	--conf spark.neo4j.bolt.user=<user> \
	--conf spark.neo4j.bolt.password=<password> \
	--packages neo4j-contrib:neo4j-spark-connector:2.0.0-M2,graphframes:graphframes:0.2.0-spark2.0-s_2.11,com.blazegraph:bigdata-core:2.0.0 \
	./bdproject-0.0.1-SNAPSHOT.jar \
	<blazegraph.url> kb <batch.size> <index.first> <index.last>
  ````
  Parametri: 
    - Indirizzo del driver Java di Neo4j (es. [bolt://localhost:7687](bolt://localhost:7687))
    - Username di Neo4j
    - Password di Neo4j
    - SPARQL Endpoint di BlazeGraph (es. [http://localhost:9999/blazegraph](http://localhost:9999/blazegraph))
    - Numero di nodi da aggiornare per ogni batch
    - Indice del primo nodo articolo (paper.name, in Neo4J) da processare
    - Indice dell'ultimo nodo articolo (paper.name, in Neo4J) da processare

- Una volta eseguito il job, è possibile interrogare BlazeGraph per ottenere dei Knowledge Graph di autori e articoli
  - Esempio di query SPARQL che restituisce informazioni su un autore (a profondità limitata)
    ````
    construct {?s ?p ?o} 
    where { {?s foaf:name "Tim Berners-Lee" . ?s ?p ?o} 
            union {?o foaf:name "Tim Berners-Lee" . 
                   ?s ?p ?seq . ?seq rdf:type rdf:Seq . ?seq ?x ?o }
            union {?auth foaf:name "Tim Berners-Lee" . 
                   ?s ?x ?seq . ?seq rdf:type rdf:Seq . ?seq ?d ?auth .
                   ?s rdfs:label ?o . 
                   bind(rdfs:label as ?p) }
           }
    ````
  - Esempio analogo con un articolo
    ````
    PREFIX opus: <http://lsdis.cs.uga.edu/projects/semdis/opus#>
    PREFIX bibo: <http://purl.org/ontology/bibo#>

    construct {?s ?p ?o} 
    where { {?s rdfs:label "Clustering Web pages based on their structure" . ?s ?p ?o 
          . filter(?p != opus:author)} 
        union
        {?art rdfs:label "Clustering Web pages based on their structure" . ?art opus:cites 
         ?s . ?s rdfs:label ?o bind(rdfs:label as ?p )} 
        union
        {?art rdfs:label "Clustering Web pages based on their structure" . 
         ?art bibo#citedBy ?s . ?s rdfs:label ?o bind(rdfs:label as ?p )} 
        union
      	{?s rdfs:label "Clustering Web pages based on their structure" . 
         ?s opus:author ?seq . ?seq ?x ?o . ?o rdf:type foaf:Person . bind(opus:author as ?p)} 
        union
        {?art rdfs:label "Clustering Web pages based on their structure" . 
         ?art opus:author ?seq . ?seq ?x ?s . ?s rdf:type foaf:Person . ?s foaf:name ?o . bind(foaf:name as ?p)}
      }
    ````
  - Esportare le query risultati come "export.csv" e salvarle nella root del progetto
  - Trasformare il CSV in documento JSON tramite [KGWriter.java](https://github.com/Lonko/bigdata_project/blob/master/src/main/java/main/KGWriter.java)
  - Visualizzare il Knowledge Graph tramite il tool [RDF4U](https://github.com/Rathachai/rdf4u) fornendo il JSON in input