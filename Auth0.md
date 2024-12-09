Auth0 verwendet [Json-Web-Token](https://en.wikipedia.org/wiki/JSON_Web_Token), um Userinfos zum [Backend](Backend) zu senden. Das Backend prüft die signierung des Tokens und kann dann entsprechend antworten.

Wir selber müssen keine Daten speichern, alle Daten liegen bei Auth0. Wie und welche Infos wir nutzen bleibt uns überlassen, allerdings müssen wir die `sub` verwenden, die mit einer [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) vergleichbar ist

Die Nötigen Daten liegen in der .env Datei des Front/Backend.


```
Frontend:
AUTH0_SECRET=<BASE_64_ENCODED_SECRET>
AUTH0_BASE_URL=<FRONTEND_BASE_ADDRESS>
AUTH0_ISSUER_BASE_URL=<URL_TO_AUTH_AGAINST>
AUTH0_CLIENT_ID=<CHECK_AUTH0_APP>
AUTH0_CLIENT_SECRET=<CHECK_AUTH0_APP>
AUTH0_AUDIENCE=<BACKEND_BASE_URL/api>

Backend:
AUTH0_AUDIENCE=<BACKEND_BASE_URL/api>
AUTH0_ISSUER_BASE_URL=<URL_TO_AUTH_AGAINST>
```