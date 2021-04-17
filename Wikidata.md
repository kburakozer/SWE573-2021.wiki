Wikidata is one of the largest open source data services where people can find data on almost anything. The important feature of wiki data is that every data has a unique identifier and it holds data as linked to each other.

Wikidata has its own query service called Sparql which offers users a convenient way of querying information. Therefore, it is a good database for researchers because it is possible to extract big datasets with the tool provided. Furthermore, it can also be used with software applications and web pages. 

Example of a query is presented below.

```
#American Journalist
SELECT ?item ?itemLabel 
WHERE 
{
  # Item property value
  ?item wdt:P31 wd:Q5. # all the items that have the instance of with value of human.
  ?item wdt:P27 wd:Q30 .# and who are us citizens
  ?item wdt:P106 wd:Q1930187 .# and who are us journalist
  MINUS {
  ?item wdt:P19 wd:Q1297 # who were born in chicago
  
  }
        
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```