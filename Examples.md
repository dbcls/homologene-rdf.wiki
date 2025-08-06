https://rdfportal.org/primary/sparql

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX orth: <http://purl.org/net/orth#>

SELECT ?human_gene ?mouse_gene ?human_symbol ?mouse_symbol
FROM <http://rdfportal.org/dataset/homologene>
WHERE {
  VALUES ?human_gene { ncbigene:217 ncbigene:128 }
  ?group orth:hasHomologousMember ?human_gene , ?mouse_gene .
  ?human_gene obo:RO_0002162 taxid:9606 ; # in taxon 9606
      rdfs:label ?human_symbol .
  ?mouse_gene obo:RO_0002162 taxid:10090 ; # in taxon 10090
      rdfs:label ?mouse_symbol .
}
```