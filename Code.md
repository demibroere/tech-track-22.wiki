# Data in tabel

Om een beter overzicht te krijgen van de data waarmee ik aan het werk ga, wilde ik de data eerst in een tabel genereren. Het was ook niet van groot belang om *alle* data te verwerken, omdat niet alle data zal worden gebruikt. 

Eerst moeten we de data selecteren die we terug willen geven. 

> const allPlanets = data.bodies.map(i => { <br>
>     return { <br>
>         id: i.id, <br>
>         englishName: i.englishName, <br>
>         bodyType: i.bodyType, <br>
>         gravity: i.gravity <br>
>     } <br>
> }).filter (i => { <br>
>     return i.gravity <= 1; <br>
>   }) <br>

Vervolgens moet de functie worden aangeroepen om een tabel te genereren

function generateTable(t) {
    /* Continue using the code from thursday-1.js */
    let table = document.querySelector('table'); 
    let tHeading = document.querySelector('thead tr'); 
    let tBody = document.querySelector('tbody') 


     Object.keys(t[0]).forEach(i => {
        let newElement = document.createElement('th');
        newElement.textContent = i;
        tHeading.appendChild(newElement);

     })

      let tr = document.createElement('tr');
      tBody.appendChild(tr);

      for (const [j, t] of Object.entries(i)) {
              let td = document.createElement('td');
              td.textContent = t; 
              tr.appendChild(td) 
      }
    })

# Pop up
It was important to me to get the data table within the project. However, it shouldn't be the center of attention, thus I created a popup that would show the used data when clicked. 

# Alien
# Clock
# SVG's 
# Tooltip
# Tracker
