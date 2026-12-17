# Knowledge base files

The knowledge base is kept in [EOSC-EDEN/wp2-registry-kb](https://github.com/EOSC-EDEN/wp2-registry-kb). All files are RDF in Turtle. The loader puts the files in `kb/` together into one graph and every other file into a graph named after its path.

| File | Graph | Content |
|------|-------|---------|
| `kb/schema.ttl` | `eden://kb/definitions` | Classes and properties of the knowledge base, in the namespace `https://w3id.org/eosc-eden/kb#` |
| `kb/attributes.ttl` | `eden://kb/definitions` | The TRSP repository attributes as SKOS concepts, each with a label and a definition |
| `kb/profiles/drawg.ttl` | `eden://kb/definitions` | The RDA Common Descriptive Attributes profile and its properties |
| `kb/profiles/fidelis-network.ttl` | `eden://kb/definitions` | The FIDELIS network profile and its properties |
| `kb/service-types.ttl` | `eden://kb/definitions` | The EOSC EDEN service types, with their specifications and Core Preservation Processes |
| `kb/trsp-service-types.ttl` | `eden://kb/definitions` | The TRSP service types the EOSC EDEN services use, copied from the TRSP service type vocabulary |
| `services/eden-services.ttl` | `eden://kb/services/eden-services` | The EOSC EDEN services |
| `vocabs/cpp.ttl` | `eden://kb/vocabs/cpp` | The Core Preservation Processes vocabulary, copied from [EOSC-EDEN/wp1-cpp-skos](https://github.com/EOSC-EDEN/wp1-cpp-skos) |
| `memberships/fidelis-network.ttl` | `eden://kb/memberships/fidelis-network` | Repositories assigned to the FIDELIS network profile |

## Schema

| Term | Kind | Meaning |
|------|------|---------|
| `edenkb:Profile` | Class | A named group of profile properties, such as the requirements of a repository network |
| `edenkb:ProfileProperty` | Class | One attribute as a profile words it, with the profile's own label and definition |
| `edenkb:profile` | Property | The profile a profile property belongs to |
| `edenkb:minimumCoverage` | Property | The share of a profile's properties, from 0 to 1, that a repository needs to conform to the profile |
| `edenkb:mandatory` | Property | True when a repository must have the property to conform to the profile |
| `edenkb:sourcePattern` | Property | A SPARQL pattern that finds an attribute's value in harvested data |
| `edenkb:EdenService` | Class | A `dcat:DataService` developed in EOSC EDEN |
| `edenkb:cpp` | Property | A [Core Preservation Process](https://w3id.org/cppv) that a service type relates to |

A profile property points to its attribute with `skos:exactMatch` or `skos:closeMatch`.

## Service types

`kb/service-types.ttl` is the SKOS concept scheme `https://w3id.org/eosc-eden/kb/service-types`. Each service type gives its name with `skos:prefLabel`, its specification with `rdfs:isDefinedBy`, its source repository with `foaf:page` and its Core Preservation Processes with `edenkb:cpp`.

## EOSC EDEN services

`services/eden-services.ttl` describes the services developed in EOSC EDEN, each as a `dcat:DataService` and an `edenkb:EdenService` with the IRI `https://w3id.org/eosc-eden/kb/services#<name>`. The registry search shows these services as their own category. A service type classifies a harvested service endpoint; a service entry describes the EDEN service itself.

| Property | Content |
|---|---|
| `dct:title` | The name of the service |
| `dct:description` | What the service does |
| `dct:type` | Its EOSC EDEN service type from `kb/service-types.ttl` and its TRSP service types from `kb/trsp-service-types.ttl` |
| `foaf:page` | The documentation site, when the service has one |
| `schema:codeRepository` | The source repository |

An entry has no endpoint URL: deployments change, and the registry lists only links that stay stable. To add or remove a service, add or delete its entry in `services/eden-services.ttl`.
