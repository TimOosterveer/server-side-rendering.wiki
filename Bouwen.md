Tijdens het bouwen heb ik veel dingen gebruikt van de vorige sprint zoals het het ophalen van data uit een api, ik liep echter tegen een aantal problemen aan die ik met behulp van medestudenten op heb kunnen lossen.

Het eerste waar ik tegen aan liep is om meerdere url te gebruiken in mijn index.js, dit moet omdat ik werk met json files die op gihub staan. Thomas heeft mij uitgelegd hoe hij dit heeft gedaan:


Met dit stukje code verzamel ik alle url's uit github. Het tweede stukje code is om elke url een te verdelen in data1, data2 en data3 zodat ik ik precies weet welk json file ik aan spreek.
```js
const urls = [
  "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943.json",
  "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943/statistics.json",
  "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/facts/Player/8607.json"
];


app.get("/", async function (request, response) {
  const [data1, data2, data3] = await Promise.all(urls.map(fetchJson));
  const data = { data1, data2, data3 };
  console.log(data3)
  response.render("index", data);
});
```

Doordat ik alles url's had in mijn project kan makkelijk data ophalen uit de json files. In dit stukje code zit een if else statement, dit heb ook nieuw geleerd, ziet er beter uit denk ik.

```html
          <tr class="score-info-team-1">
            <% data2.scoredPoints.forEach(point => { %>
          </tr>
          <tr class="score-info-team-1 <%= (point.scored===point.team1Name) ? 'green' : 'red' %>">
            <td><%= point.team1Passes %></td>
            <td><%= point.team1Turnovers %></td>
            <td><%= point.team1OorD %></td>
          </tr>
         <% }) %>
```

Op de website heb ik ook client-side javascript gebruikt om een dialog te openen voor extra informatie van de speler.

```html
<dialog id="dialog">
  <form method="dialog">
    <% data3.forEach(info => { %>
      <p id="title"><%= info.title %></p>
       <p id="answer"><%= info.content %></p>
    <% }) %>
  </form>
</dialog>
```

```js
const players = document.getElementById('playerss')

players.addEventListener('click', () => {
  const dialog = document.getElementById('dialog')
  dialog.showModal();
});
```