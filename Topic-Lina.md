# Error Handling
Er zijn veel soorten errors die voor kunnen komen bij het gebruiken van een app. Bij elke error is het belangijk dat
deze duidelijk en rustig naar de gebruiker gecommuniceerd wordt. De melding van error moet duidelijk zijn, om de
gebruiker niet af te schrikken. Het beste is nog als de melding de gebruiker helpt om de error op te lossen. Denk
hierbij aan een regel tekst met uitleg, of een duidelijke markering van waar de error is.

## Error object
Een error object zit ingebouwd in Node.js. Het geeft je informatie over wat er fout gaat op moment dat er een error is. Door de onderstaande code te runnen wordt het programma gestopt op moment dat er iets fout gaat. Deze fout kan dan hersteld worden door de informatie die meegegeven wordt.
````javascript
throw new Error('Can not load page')
````

## Exception Handler
Een van de Exception Handlers is try /catch. Als er iets fout gaat met de code die in het gedeelte "try" staat, dan wordt de code uitgevoerd die in "catch" staat. Deze code neemt dus de controle over en zo kan de app verder werken. Is er geen exception in "try", dan wordt de code in "catch" nooit aangeraakt.
````javascript
try {
//code
} catch (value) {
//code
}
````

## Uncaught exception
Het kan gebeuren dat er een onverwachtse error optreed. Je programma zal dan vastlopen. Door onderstaande code toe te voegen krijgt de gebruiker een melding en weet hij/zij dat er iets fout is gegaan. Zo wordt de gebruiker geholpen bij het oplossen van het probleem.
````javascript
process.on('uncaughtException', err => {
console.error('There was an uncaught error', err)
process.exit(1)
})
````

## Progressive Enhancement
Bij het inloggen en aanmaken van een account kan er veel misgaan. Zo vergeet de gebruiker bijvoorbeeld om een wachtwoord in te voeren, na het invullen van de gebruikersnaam. Het is belangrijk dat de gebruiker dan op een vriendelijke manier verteld wordt dat hij/zij nog een wachtwoord in moet voeren. Dit geldt ook bij het aanmaken van een account, als de gebruiker vergeet om een invoerveld in te vullen. In deze app wordt de gebruiker verteld om nog een invoerveld in te vullen, op moment dat hij/zij op de knop klikt om verder te gaan. De gebruiker wordt dan niet doorgestuurd naar de volgende pagina. In plaats daarvan komt er een melding in het scherm te staan. Dit is een eenvoudige melding, die de gebruiker enkel helpt.

````javascript
if (form) {
form.addEventListener("submit", (event) => {
// Zorg dat de melding nog niet tevoorschijn komt
event.preventDefault();
// Roep de velden aan die gechecked moeten worden
const inputs = event.target.querySelectorAll("input");
// Geeft aan waar error te staan komt
const errormelden = event.target.querySelector(".error");
if (!inputs[0].value || !inputs[1].value) {
// css voor error melding
errormelden.classList.add("errorcss");
// Tekst van de melding
errormelden.innerHTML = "Niet alle invoervelden zijn ingevuld!";
} else {
event.target.submit();
}
});
}
````

## 404
Het kan voorkomen dat de gebruiker wil linken naar een pagina die niet bestaat, of dat het apparaat niet verbonden is met internet. De app gaat dan niet verder dan de huidige staat, maar het is mogelijk voor de gebruiker niet duidelijk waarom de app niet verder gaat. Dan is het belangrijk dat de gebruiker duidelijkheid krijgt over waarom er niks gebeurt. De app linkt in dit geval door naar een 404-pagina. Hier kan de gebruiker zien wat er fout gaat en het probleem oplossen.
Onderstaande stukje code zegt: voor welke pagina dan ook (*), als er een 404 melding is, link dan door naar 404.hbs.
````javascript
app.get('*', (req, res) => {
  res.status(404).render('404');
});
````