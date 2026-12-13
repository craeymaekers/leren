# Leerhoek

Interactieve samenvattingen en oefeningen om thuis samen te studeren (1e middelbaar, Vlaanderen). Elke les heeft een klikbare samenvatting, flitskaarten, een examenquiz en spelletjes.

**Website:** https://craeymaekers.github.io/leren/

| Vak | Les | Map |
|---|---|---|
| Wetenschappen | Materie & het deeltjesmodel | `wetenschappen/materie/` |
| Aardrijkskunde | Thema 1: Aardrijkskunde rondom ons | `aardrijkskunde/thema1/` |
| Geschiedenis | Sapiens 1, H1 & H2: Ötzi en de eerste mensen | `geschiedenis/sapiens1/` |

## Hoe het werkt

- Gewone HTML, CSS en JavaScript, zonder build-stap. GitHub Pages publiceert de `main`-branch.
- Alle lesinhoud (begrippen, quizvragen, sorteerkaartjes, bronnen) staat in de `data.js` van elke les en kan je aanpassen zonder de code te raken.
- Gedeelde stijlen: `leren.css` (basis) en `les.css` (lesonderdelen).
- Sterren en voortgang worden lokaal in de browser bewaard (localStorage).
- Kaartgegevens: [Natural Earth](https://www.naturalearthdata.com) (publiek domein).

Lokaal bekijken: `python3 -m http.server` in deze map en open http://localhost:8000.

Deze lessen stonden eerst in de `portfolio`-repository; de commitgeschiedenis is meegenomen.
