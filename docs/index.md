# EDEN Registry

The EDEN Registry describes long-term preservation repositories and the services they offer, so that people can find a repository and judge whether it fits their needs. It starts from the repositories of the FIDELIS network and shows, for each repository, its attributes, its data services and the profiles it meets.

The registry runs at <https://eden-registry.vm.fedcloud.eu>.

## Components

| Component | Purpose | Source |
|-----------|---------|--------|
| Registry website | Search, record pages and the FAIRiCat LinkSet editor | [DANS-KNAW/dans-frontend-framework](https://github.com/DANS-KNAW/dans-frontend-framework), app `apps/eden` |
| Knowledge base | Attributes, profiles, memberships, EDEN service types and EDEN services as RDF | [EOSC-EDEN/wp2-registry-kb](https://github.com/EOSC-EDEN/wp2-registry-kb) |
| Repository harvester | Collects and harmonises repository and service descriptions | [EOSC-EDEN/wp2-repo-harvester](https://github.com/EOSC-EDEN/wp2-repo-harvester) |
| Fuseki to Elastic exporter | Builds the search index and serves the search API | [EOSC-EDEN/wp2-fuseki-to-elastic-exporter](https://github.com/EOSC-EDEN/wp2-fuseki-to-elastic-exporter) |
| Service validator | Checks whether service endpoints answer | [EOSC-EDEN/wp2-service-validator](https://github.com/EOSC-EDEN/wp2-service-validator) |

## Status

Beta release of the EDEN Registry (MS7). The data is as complete as the sources the harvester reads.

## Where to start

| I want to | Go to |
|-----------|-------|
| Find a repository that fits my needs | [Find a repository](tutorials/find-a-repository.md) |
| Describe the services of my repository | [Create a FAIRiCat linkset](how-to/create-linkset.md) |
| Load the knowledge base into a triple store | [Load the knowledge base into Fuseki](how-to/load-knowledge-base.md) |
| Look up what a knowledge base file holds | [Knowledge base files](reference/knowledge-base.md) |
| Understand where the data comes from | [How the registry works](explanation/architecture.md) |
