## SVG's

SVG's kunnen met Javascript worden veranderd, waardoor het handig is om deze te gebruiken voor visualisaties. Je kan er mee met CSS werken, denk aan dark mode. Je kan de SVG elementen een class geven.
<br><br>
Circle < circle /> positie: <br>
cx (horizontaal, x-as), cy (diagonaal, y-as), r (radius)
<br><br>
Ellipse < ellipse /> <br>
r (radius), rx (radius, x-as), ry (radius, y-as)
<br><br>
< path > <br>
Path kan je gebruiken als er iets niet bestaat in een cirkel, ellips, vierkant, etc. Code in de path staat voor de tekenrichtlijnen. M, D,
<br><br>
SVG path builder: <br>
M = move, C = curve, L = Line. (mavo.io)
<br><br>
xml moet altijd worden afgesloten, denk aan: />. Het is NIET vergevingsgezind.



## Imports and exports

Webarchitectuur
NPM & nodes
Bundlers
Boilerplates
Node_modules are pieces of JavaScript written by other people, it's supposed to make the lives of programmers a little easier. Node exists in the terminal, this is where you put the commands. In the terminal it is possible to quickly remove something (rm). The downside of this is that, when you use rm, you remove everything.
<br><br>
**Boilerplates**
<br>
Boilerplates are pieces of code that you can use to build.
<br><br>
## D3 & SVG
D3 is a javascript livvrar for manipulating documents bsed on data. It helps you bring data to life using HTML, SVG and CSS. D3 is fast supporting large atsets and dynamic behaviours for interaction and animation. 

**Functions**<br>
* A selection selects everything you want to select and gives you the opportunity to change the data(set). <br>
* Joins means that you can merge the data in the table. <br>
* Scale helps you scaling your data to visualize it better ( continuing on Wednesday ). <br>
* The axes renders human-readable reference marks for scales. Graphs have two axes: the horizontal axis or the x-axis and the vertical axis or the y-axis. <br>
* Ticks generate an array of nicely-rounded numbers inside an interval [start, stop]. The third argument indicates the approximate count of values needed. For example, to cover the extent [0, 10] with about 100 values, d3.ticks will return these ticks: start = 0. 

# Documentation, deployment and presentation. 

Build creëert een pakketje voor ons, als je vite build runned, maakt het enkele nieuwe linkjes voor ons aan die je kan gebruiken. Het maakt het mogelijk om de code die je hebt te hosten. 

**Vercel.com** Vercel is onze hosting service, je logt hierin met je Github account. 