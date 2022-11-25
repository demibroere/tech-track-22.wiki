# Data in tabel

To get a better overview of the data I'm working with, I wanted to generate the data in a table. Processing *all* data was also not of great importance, because not all data will be used. In the table I didn't want to show all of the data, because I want to go more indepth about the planets when the cursor moves over the planet. 


***


First, we need to select the data that we want to return within the table. I've selected a couple of interesting, but general bits from the API.  

>  const allPlanets = data.bodies.map(i => { <br>
>      return { <br>
>          id: i.id, <br>
>          englishName: i.englishName, <br>
>          bodyType: i.bodyType, <br>
>          gravity: i.gravity, <br>
>          radius: i.equaRadius, <br>
>       } <br>
>  }).filter (i => { <br>
>      return i.gravity <= 1; <br>
>  }) <br>

Then,  the function must be called to generate the table. To generate the table, we need to use queryselector to select the data from the html. 

`function generateTable(t) {=` <br>
    `let table = document.querySelector('table'); ` <br>
    `let tHeading = document.querySelector('thead tr'); ` <br>
    `let tBody = document.querySelector('tbody') `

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

This code is approached as if there are going to be multiple buttons and multiple ways ( queryselectorAll )

`const openModalButtons = document.querySelectorAll('[data-modal-target]'); ` <br>
`const closeModalButtons = document.querySelectorAll('[data-close-button]');` <br>

This bit is so you can show and hide the overlay on the background when the popup comes up.
`const overlay = document.getElementById('overlay');` 

You want to loop over it and for that we use forEach. forEach() always returns undefined and is not chainable, 
The forEach() method calls a function for each element in an array. We want to open the modal when clicking on the button.

`openModalButtons.forEach(button => { `<br>
`    button.addEventListener('click', () => {` <br>
     // Using the query selector to target #modal from the HTML <br>
`     	const modal = document.querySelector(button.dataset.modalTarget);` <br>
`       openModal(modal);` <br>
  `})` <br>
`})`


The overlay needs to open when the popup opens. 

`overlay.addEventListener('click', () => {` <br>
  `const modal = document.querySelectorAll('.modal.active');` <br>
  `modal.forEach(modal => {`<br>
    `closeModal(modal);` <br>
  `})`
`})`




# Alien
# Clock
# SVG's 
# Tooltip
# Cursor tracker

Because I wanted to give a sense of traveling across the planets, there is a little spaceship that follows the cursor around, when you move your mouse over the screen. By hiding the cursor in the CSS, the cursor is no longer visible, so it looks like the spaceship is your cursor. 

***

The first line of code selects the tracker from the html and css.  

`const tracker = document.querySelector(".tracker");`

This line of code tells the tracker what to do, we add an eventlistener on mouseover. The clientX and clientY tells are mouseevents and makes it so the tracker follows your cursor when moving over the body. 

> document.body.addEventListener("mousemove", e => { <br>
>       tracker.style.left = `${e.clientX}px`; <br>
>       tracker.style.top = `${e.clientY}px`; <br>
>     })


