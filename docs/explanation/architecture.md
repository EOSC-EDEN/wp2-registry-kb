# How the registry works

The registry does not ask repositories to fill in forms. It reads what repositories and registries already publish, combines it, and makes it searchable.

```mermaid
flowchart LR
    sources["Repository websites,<br>FAIRiCat linksets,<br>re3data, FAIRsharing"] --> harvester["Repository harvester"]
    harvester --> fuseki[("Fuseki")]
    kb["Knowledge base"] --> fuseki
    fuseki --> exporter["Fuseki to Elastic exporter"]
    exporter --> es[("Elasticsearch")]
    es --> exporter
    exporter --> website["Registry website"]
    fuseki --> attributes["Registry API"]
    attributes --> website
```

## Collecting

The [repository harvester](https://github.com/EOSC-EDEN/wp2-repo-harvester) starts from a list of repositories. For each one it reads the landing page, the [FAIRiCat](https://signposting.org/FAIRiCat/) linkset, and the entries in re3data and FAIRsharing. It stores what each source says as DCAT in its own graph in the Fuseki triple store. A harmoniser then merges these graphs into one harmonised graph per repository. The [service validator](https://eosc-eden.github.io/wp2-service-validator/) checks whether each service endpoint answers and stores the result with the service.

## Knowledge base

The [knowledge base](../reference/knowledge-base.md) adds the definitions the registry needs on top of the harvested data: attributes, profiles, network memberships, the EOSC EDEN service types and the EOSC EDEN services.

## Indexing

The [Fuseki to Elastic exporter](https://github.com/EOSC-EDEN/wp2-fuseki-to-elastic-exporter) reads the harmonised graphs and the knowledge base, turns each repository and service into a flat document, works out which profiles each repository meets, and writes the documents to Elasticsearch. It checks Fuseki for changes every ten minutes. It also serves the search API the website uses.

## Showing

The registry website is an app of the [DANS frontend framework](https://github.com/DANS-KNAW/dans-frontend-framework). Its search page and record pages read from the exporter's search API. The LinkSet editor reads the services of a repository through the Registry API, which queries Fuseki directly, and checks links through the same API.

## Where to change what

| To change | Change |
|-----------|--------|
| The data of a repository | The repository's own website, linkset or registry entry; the next harvest picks it up |
| Which repositories are harvested | The harvest list of the harvester |
| Attributes, profiles or memberships | The files in the [knowledge base repository](https://github.com/EOSC-EDEN/wp2-registry-kb); then [load them into Fuseki](../how-to/load-knowledge-base.md) |
| Filters and labels on the website | The configuration of the `eden` app in the frontend framework |
