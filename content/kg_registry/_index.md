---
title: Public SPARQL Endpoint
date: 2025-01-01
type: page

dropdown_items:
  - query_label: "Get all triplets"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/list_all_triplets.rq"
    
  - query_label: "Count all triplets"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/count_all_triplets.rq"
    
  - query_label: "KGs overview list"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/kg_overview_list.rq"

  - query_label: "List KG SPARQL endpoints"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/list_sparql_endpoints.rq"

  - query_label: "Federated: KG publishers on a map (Wikidata)"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/federated_publishers_map.rq"

  - query_label: "Research question: which KG publishers are most active in KG research? (Registry + Wikidata + dblp)"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/federated_kg_research_by_publisher.rq"
    
  - query_label: "List all distinct types"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/list_all_types.rq"
    
  - query_label: "List all distinct properties"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/list_all_properties.rq"
    
  - query_label: "Count all types"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/count_all_types.rq"
    
  - query_label: "Count all properties"
    backend: "https://sparql.kgi.services.base4nfdi.de/api/"
    query_path: "query_examples/count_all_properties.rq"
---


The [KG Monitor](https://monitor.dev.kgi.services.base4nfdi.de/) shows the registry metadata of the knowledge graphs in this registry and the state of their SPARQL endpoints.

{{< query_control >}}

