# Error Handling
Er zijn veel soorten errors die voor kunnen komen bij het gebruiken van een app. Bij elke error is het belangijk dat deze duidelijk en rustig naar de gebruiker gecommuniceerd wordt. De melding van error moet duidelijk zijn, om de gebruiker niet af te schrikken. Het beste is nog als de melding de gebruiker helpt om de error op te lossen. Denk hierbij aan een regel tekst met uitleg, of een duidelijke markering van waar de error is. 

````javacsript
process.on('uncaughtException', err => {
  console.error('There was an uncaught error', err)
  process.exit(1) //mandatory (as per the Node.js docs)
})
````


## Progressive Enhancement
Bij het inloggen en aanmaken van een account kan er veel misgaan. Zo vergeet de gebruiker bijvoorbeeld om een wachtwoord in te voeren, na het invullen van de gebruikersnaam. Het is belangrijk dat de gebruiker dan op een vriendelijke manier verteld wordt dat hij/zij nog een wachtwoord in moet voeren. Dit geldt ook bij het aanmaken van een account, als de gebruiker vergeet om een invoerveld in te vullen.

In deze app wordt de gebruiker verteld om nog een invoerveld in te vullen, op moment dat hij/zij op de knop klikt om verder te gaan. De gebruiker wordt dan niet doorgestuurd naar de volgende pagina. In plaats daarvan komt er een melding in het scherm te staan. Dit is een eenvoudige melding, die de gebruiker enkel helpt. 

## 404
Het kan voorkomen dat de gebruiker wil linken naar een pagina die niet bestaat, of dat het apparaat niet verbonden is met internet. De app gaat dan niet verder dan de huidige staat, maar het is mogelijk voor de gebruiker niet duidleijk waarom de app niet verder gaat. Dan is het belangrijk dat de gebruiker duidelijkheid krijgt over waarom er niks gebeurt. De app linkt in dit geval door naar een 404-pagina. Hier kan de gebruiker zien wat er fout gaat en het probleem oplossen.