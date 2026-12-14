# Search strategy

Sources: Scopus and Web of Science Core Collection. Date of search: 25 September 2026.
Fields: title, abstract and keywords (Scopus TITLE-ABS-KEY; Web of Science Topic, TS).
Limits: publication years 2005 to 2025; English; document types article and book chapter (conference papers excluded).

A record is retrieved when it matches A AND (B1 OR B2):
- A: the population (product–service systems);
- B1: a representation or formalisation;
- B2: the objects, attributes, relationships or structure of the system.

Records identified: 2,456 (Scopus 1,186; Web of Science 1,270). After removal of duplicates: 1,534 records screened.

## Scopus

```
TITLE-ABS-KEY (
 ( "product service system*" OR "product-service system*"
   OR "product/service system*" OR serviti* OR IPS2
   OR "industrial product service system*"
   OR "industrial product-service system*"
   OR "smart PSS" OR "smart product service system*"
   OR "product service offering*" OR "product-service offering*"
   OR "integrated product service*" )
 AND
 ( ( meta-model* OR metamodel* OR "meta model*" OR ontolog*
     OR taxonom* OR "conceptual model*" OR "reference model*"
     OR "domain model*" OR "information model*" OR "data model*"
     OR "class diagram*" OR "class model*" OR UML OR SysML
     OR "design structure matrix" OR DSM OR "feature model*"
     OR formaliz* OR formalis* OR "model-based systems engineering"
     OR MBSE OR "model-driven" OR "enterprise model*" )
   OR
   ( "building block*" OR "functional block*" OR "block diagram*"
     OR attribute* OR "service feature*" OR modular* OR reconfigur*
     OR configuration* OR coupling OR dependenc* OR interdependenc*
     OR architectur* OR "design parameter*" OR "design method*"
     OR "design methodolog*" OR "design framework*"
     OR "design approach*" OR "design process*" OR "design pattern*"
     OR "design specification*" OR interface* ) ) )
AND PUBYEAR > 2004 AND PUBYEAR < 2026
AND ( LIMIT-TO ( LANGUAGE , "English" ) )
AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "ch" ) )
```

## Web of Science

The same three blocks with TS = ( ... ), PY = (2005-2025), LA = (English) and the document types Article and Book Chapter.
