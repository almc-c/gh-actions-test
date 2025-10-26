# gh-actions-test

Goal of this project is setup a scheduled job (cron) to pull data and store it in a branch.  A github action will be used to perform the work.

The Star Wars API from swapi.dev is used.  

To observe the endpoints available, ```curl -X GET https://swapi.dev/api | jq .``` Use of the JQ library is helpful, but not necessary.

Docs: https://swapi.dev/documentation#search

Sample Response:

```
{
  "people": "https://swapi.dev/api/people/",
  "planets": "https://swapi.dev/api/planets/",
  "films": "https://swapi.dev/api/films/",
  "species": "https://swapi.dev/api/species/",
  "vehicles": "https://swapi.dev/api/vehicles/",
  "starships": "https://swapi.dev/api/starships/"
}
```

A cool modifier is the ability to return the text as Wookiee with the query string ```/?format=wookiee''' 

To search for a subject, you can use ?search= such as ```curl -X GET https://swapi.dev/api/people/?search=Palpatine```
