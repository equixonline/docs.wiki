EquiX storage is separated into 4 separate graphs by vendor -- each vendor contributes 4 graphs to the triplestore.

The graphs are: 

* Asserted (raw or asrt)
* Ontology (ont)
* Mappings (map)
* Inferred (inf or infr)

### Asserted Graph
The Asserted graph stores exactly what the vendor provided us and nothing more.  It serves as the foundation for creating and inferring other information about the vendor and as a baseline for comparing new vendor data-feeds to the current known state.

### Ontology Graph
The Ontology graph stores derived category and product-to-category mappings.

### Mappings Graph
The Mappings graph stores equivalence relations between EquiX standard ontologies and vendors proprietary organizations.  The primary mappings are between categories and properties.

### Inferred Graph
The Inferred graph is an aggregation of the other graphs alone with additional inferred information from the OWL reasoner.  The inferred graph literally has everything about a vendor