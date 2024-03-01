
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
-  <% persons.forEach(person => { %> : Dit is een ejs opdracht die een loop start die door elke persoon in de 'persons' array gaat.
- 
