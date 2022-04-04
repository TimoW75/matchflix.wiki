# Topic Robin


## Proces Socket.io
Ik heb gekozen voor Topic **13 Implement real-time data with socket.io**. Dit was een logische keuze omdat ik de chatfunctie ging maken. Omdat ik toch vanaf 0 moest beginnen met bouwen kon ik gelijk kijken wat socket.io inhield. Ik heb de get started gevolgd alleen dit ging niet zonder slag of stoot. De ene foutmelding na de ander stroomde binnen. Janno gaf me de tip om het in plaats van gelijk in ons project te implementeren het eerst los daarvan werkend te krijgen. Ook los van ons project gaf dit een hoop foutmeldingen. Eindstand was het grote probleem `const chat = () => { return true };` en `module.exports = { chat: chat,};` Ik had daar dus nog geen functie en blijkbaar moet je de functie ook altijd exporteren. Hierna werkte hij eindelijk. Socket.io maakt hierna een soort van sessie aan zodat je berichten realtime binnen komen bij de gene met wie je chat.

## Installation
**Express required** 

`$ npm install express@4`

**input Required**

_Example:_ 

````
<ul id="messages"></ul>
 <form id="form" action="">
  <input id="input" autocomplete="off" /><button>Send</button>
 </form>
````

Make sure you also have something where your messages can go. Here you see an ul where messages come in through multiple li elements.

**Install Socket.io**

`npm install socket.io`

**index.js**

_At the top_

````
const server = http.createServer(app);
const { Server } = require("socket.io");
const io = new Server(server);
````

_Somewhere between app.get and server.listen something like this_

````
io.on('connection', (socket) => {
  socket.on('chat message', (msg) => {
    io.emit('chat message', msg);
  });
});
````

**main.hbs**

Link to your Javascript file and to Socket.io

````
<script src="/socket.io/socket.io.js"></script>
````

**And last but not least the chat.js**
````
<script>
  //connects to io
  const socket = io();

  // gets id's from the html to convert the elements to variable
  const messages = document.getElementById('messages');
  const form = document.getElementById('form');
  const input = document.getElementById('input');

  //If there is something in input that it will be sent
  form.addEventListener('submit', function(e) {
    e.preventDefault();
    if (input.value) {
      socket.emit('chat message', input.value);
      input.value = '';
    }
  });

  //the input is converted into a li to be displayed on the page
  socket.on('chat message', function(msg) {
    const item = document.createElement('li');
    item.textContent = msg;
    messages.appendChild(item);
    window.scrollTo(0, document.body.scrollHeight);
  });
</script>
````

