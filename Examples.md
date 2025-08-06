**エンドポイント** https://rdfportal.org/primary/sparql

**クエリ例** :
ヒトの遺伝子(NCBI Gene 217, 128)に対応する、マウスのオーソログ遺伝子を取得する

```sparql
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX ncbigene: <http://identifiers.org/ncbigene/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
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

| human_gene   | mouse_gene     | human_symbol | mouse_symbol |
| - | - | - | - |
| ncbigene:128 | ncbigene:11532 | ADH5         | Adh5         |
| ncbigene:217 | ncbigene:11669 | ALDH2        | Aldh2        |
