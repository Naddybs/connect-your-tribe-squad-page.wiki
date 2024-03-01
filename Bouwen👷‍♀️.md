## Index.js gegevens weergeven

```HTML
<section class="squad">
    <ul>
       <% persons.forEach(person => { %>
          <li>
             <div href="./person/<%= person.id %>"></div> %> 
                 <a href="./person/<%= person.id %>">
                 <img src="<%= person.avatar %>"`
                 onerror="this.onerror=null; this.src='../assets/placeholder.jpg'"></a>
          </li><% }) %>   
    </ul> 
</section>
```
- ```<% persons.forEach(person => { %> ```: Dit is een ejs opdracht die een loop start die door elke persoon in de 'persons' array gaat.
- ```a href="./person/<%= person.id %>" ```: Dit is een link naar een detailpagina voor elke persoon met behulp van de id van die persoon.
- ```img src="<%= person.avatar %>" onerror="this.onerror=null; this.src='../assets/placeholder.jpg'"> ```: Hier wordt de avatar van de persoon weergegeven. Als de avatar niet kan worden geladen, wordt een standaard vervangende afbeelding gebruikt.

_Kortom deze code maakt dus een lijst van teamleden (persons) met hun avatars en een link naar een detailpagina voor elke persoon._

### Wat is een loop?
Een loop is een herhaald proces. Het wordt gebruikt om bepaalde code herhaaldelijk uit te voeren. Er zijn verschillende soorten loops, for, while, do while. In mijn code heb ik een loop gebruikt die door de array persons gaat. Er is een lijst met personen in een squad, deze loop helpt dan om voor elk persoon dezelfde opmaak te herhalen. Zo hoef je niet handmatig code te herhalen.

### Wat is een array?
een array is een soort container waarin je meerdere dingen kunt opslaan. Hierin kan je verschillende informatie bewaren. Zo kan je gegevens makkelijker organiseren. In mijn code voorbeeld is de array "persons". Deze array bevat info over elk teamlid. De loop gebruikt deze array om door elk teamlid te gaan en de html te genereren.

 
***

## Index.js comment section

```HTML <section class="comment-section">
    <h2>Bee kind & leave a comment 🐝</h2>
      <form method="POST" action="/">
        <textarea id="comment" name="bericht" required placeholder="plaats een opmerking"></textarea>
        <button type="submit">Submit message</button>
      </form> 

  <ul class="messageboard">
    <h3>Messages</h3>
        <% messages.forEach(message => { %>
        <li><%= message %></li>
         <% console.log('Displayed message:', message); %>
        <% }) %>
  </ul>
</section>
```
- ```  <form method="POST" action="/"> ```: Hier maak ik een formulier. Het attribuut "method" geeft aan dat er gegevens worden verzonden met een POST request. Het attribuut action specificeert de route op de server waarnaar het formulier de gegevens zal verzenden.
-  ```<textarea id="comment" name="bericht" required placeholder="plaats een opmerking"></textarea> ```: Dit is een tekstvlak waarin gebruikers hun opmerking kunnen schrijven. Met id en name zorg je voor identificatie en requierd zorgt ervoor dat gebruikers iets moeten invullen voordat ze het form verzenden.
- ``` <button type="submit">Submit message</button>```: Dit is een knop waarmee gebruikers het formulierkunnen verzenden.

- ``` <% messages.forEach(message => { %>```: Dit is een loop dat door elk element in de messages array loopt.
- ``` <li><%= message %></li>```: Binnen de loop wordt dit stukje htmk gegenereerd voor elke message in de messages array. Het wordt weergegeven als list item.

Kortom, met deze code wordt een lijst gecreëerd van berichten binnen een ul. Voor elk bericht in de messages array wordt een list item gemaakt en wordt het bericht weergegeven. Ik heb ook een console log gemaakt om de weergegeven berichten te volgen. Dit was handig tijdens het debuggen. Ik had namelijk het probleem dat mijn berichten niet werden weergegeven maar er werden wel list items aangemaakt.



