Wikidata is one of the largest open source data services where people can find data on almost anything. The important feature of wiki data is that every data has a unique identifier and it holds data as linked to each other.

Wikidata has its own query service called Sparql which offers users a convenient way of querying information. Therefore, it is a good database for researchers because it is possible to extract big datasets with the tool provided. Furthermore, it can also be used with software applications and web pages. 

Example of a query is presented below.

```
#Cats
SELECT ?item ?itemLabel 
WHERE 
{
  # Item property value
  ?item wdt:P31 wd:Q146. # all the items that have the instance of with value of house cat.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```