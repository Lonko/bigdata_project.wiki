# Big Data 2017 - Author and Paper Citation Knowledge Graphs on DBLP	

### Specifiche del progetto
**Input**: grafo delle citazioni dal dataset di [ArnetMiner](https://aminer.org/billboard/aminernetwork), che raccoglie dati estratti da [DBLP](http://dblp.uni-trier.de), [ACM](http://www.acm.org) e altre fonti, sia con nodi che rappresentano autori che con nodi che rappresentano articoli.

**Output**: costruzione dei Knowledge Graph relativi agli articoli e agli autori secondo l'ontologia di dominio di DBLP [SwetoDBLP](http://knoesis.org/swetodblp).

### Scopo
Il progetto prevede l'uso di diversi tool per trasformare in diversi grafi i dati in input, fonderli e arricchirli, al fine di costruire dei Knowledge Graph su articoli e autori di ricerche scientifiche.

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
    ```
    import-graphml -i paper-citation-graph.graphml -r PAPER_REFERENCE -b 20000 -c -t
    import-graphml -i author-citation-graph.graphml -r AUTHOR_REFERENCE -b 20000 -c -t`
    ````

- Creare l'ontologia aggiornata di SwetoDBLP tramite [swetoDBLP Parser](https://github.com/fcibecchini/swetodblp_parser)
- Importare l'ontologia ottenuta in `output.xml` (in formato RDF/XML) su [BlazeGraph](https://www.blazegraph.com/download/)
- Lanciare lo [script Spark](./spark-job.sh) specificando i seguenti parametri: 
  - Indirizzo del driver Java di Neo4j (ad es. [bolt://localhost:7687](bolt://localhost:7687))
  - Username di Neo4j
  - Password di Neo4j
  - SPARQL Endpoint di BlazeGraph (ad es. [http://localhost:9999/blazegraph](http://localhost:9999/blazegraph))
  - Numero di nodi da aggiornare per ogni batch
  - Indice del primo nodo articolo (paper.name, in Neo4J) da processare
  - Indice dell'ultimo nodo articolo (paper.name, in Neo4J) da processare
