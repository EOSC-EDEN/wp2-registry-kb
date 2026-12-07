# Load the knowledge base into Fuseki

The registry reads the knowledge base from its Fuseki triple store. This guide loads the files of the knowledge base repository, [EOSC-EDEN/wp2-registry-kb](https://github.com/EOSC-EDEN/wp2-registry-kb), into a Fuseki dataset, either with the loader script or with its Docker image. Each run replaces the knowledge base graphs, so running it again after a change is safe.

The loader needs three environment variables:

| Variable | Content |
|----------|---------|
| `FUSEKI_URL` | URL of the dataset, such as `http://localhost:3030/eden` |
| `FUSEKI_USERNAME` | Fuseki user with write access |
| `FUSEKI_PASSWORD` | Password of that user |

## With the script

The script needs `bash` and `curl`. Clone the knowledge base repository and run the script from its root:

```bash
git clone https://github.com/EOSC-EDEN/wp2-registry-kb.git
cd wp2-registry-kb
FUSEKI_URL=http://localhost:3030/eden \
FUSEKI_USERNAME=admin \
FUSEKI_PASSWORD=... \
scripts/load.sh
```

The script prints `Loaded` and the graph name for every graph it replaces. It retries for about 30 seconds while Fuseki starts.

## With Docker

From the root of the clone, build the image and run it with the same variables:

```bash
docker build -t wp2-registry-kb .
docker run --rm \
  -e FUSEKI_URL=http://fuseki:3030/eden \
  -e FUSEKI_USERNAME=admin \
  -e FUSEKI_PASSWORD=... \
  --network <network of the Fuseki container> \
  wp2-registry-kb
```

The container exits when every graph is loaded.

## Check the result

Count the triples per knowledge base graph in the Fuseki query editor:

```sparql
SELECT ?g (COUNT(*) AS ?triples)
WHERE { GRAPH ?g { ?s ?p ?o } FILTER(STRSTARTS(STR(?g), "eden://kb/")) }
GROUP BY ?g
```

[Knowledge base files](../reference/knowledge-base.md) lists the graphs to expect.
