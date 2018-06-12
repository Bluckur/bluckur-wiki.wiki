# Introductie

## Architectuur
Het netwerk bestaat uit een aantal relevante componenten. De ‘initialconnector’, ‘sender’, ‘receiver’ en de ‘disconnector’. Deze componenten zijn ieder verantwoordelijk voor hun eigen stuk in het netwerk; namelijk wat de naam doet suggereren. 

*De ‘initialconnector’ is verantwoordelijk voor het maken van een initiële connectie. Er wordt aan de server (gedefinieerd in de constructor van deze klasse) gevraagd of er al peers online zijn, waar deze dan zitten en wat het eigen ip-adres is. Er wordt vervolgens naar behoren gereageerd.
*De ‘sender’ is verantwoordelijk voor het verzenden van berichten. De klasse wordt niet gebruikt wanneer er gereageerd wordt op berichten (dit wordt gedaan in ‘receiver’)
*De ‘receiver’ is verantwoordelijk voor het ontvangen van berichten. Zodra een bericht ontvangen is wordt deze naar behoren afgehandeld en eventueel wordt er geantwoord of wordt het bericht doorgestuurd naar andere bekende peers.
*De ‘disconnector’ is verantwoordelijk voor de heropbouw van het netwerk wanneer er iemand verbinding verliest. Er wordt aan een bekende peer gevraagd of deze iemand kent. Indien dit niet het geval is, wordt de volgende peer gevraagd. Wanneer ook deze peer niemand kent wordt de initialconnector aangeroepen om de gehele code flow overnieuw op te starten.

Er wordt gebruik gemaakt van socket.io om een connectie te maken met andere computers (hierna ‘peers’ genoemd). De basis van socket.io vereist dat elke peer zowel een server als client draait. Een peer draait hierbij meerdere clients, maar slechts één server. Elke client van deze peer is verbonden met de server van andere peer. Een peer’s server heeft dus connectie met meerdere clients, maar let hierbij op: de clients van peer A zijn niet noodzakelijk verbonden met dezelfde peers als de server van peer A. 

De flow van het netwerk verloopt over het algemeen op de volgende wijze: De client van een peer (of alle clients, afhankelijk van het soort bericht) verstuurt een bericht naar de server van een andere peer. Deze server handelt dit bericht naar behoren af en stuurt het, indien nodig, door naar de verzender. Ook kan deze server de clients van deze zelfde peer gebruiken om het bericht door te sturen naar alle bij hem bekende servers, waardoor dit bericht het gehele netwerk over gaat.

# Gebruik

*Wanneer een nieuwe peer gestart wordt dient de peer.initiate methode aangeroepen te worden. Deze methode initialiseert de peer zodat deze deel kan nemen aan het netwerk. 

*Het toevoegen van een handler van een message kan gedaan worden door het aanroepen van de peer.addMessageHandler methode. Deze methode vereist een messagetype, in de vorm van een string, en een callback waarin de reactie op de message gedefinieerd wordt. 

*Het versturen van een message naar iedereen binnen het netwerk kan gedaan worden volgens de peer.broadcastMessage methode. Deze methode verwacht een messagetype, in de vorm van een string, en de te versturen content. 

*Het toevoegen van een handler op een message die naar 1 specifieke peer gaat kan gedaan worden via peer.addSingleMessageHandler methode. Deze methode verwacht een type message en twee functies. De eerste callback, de handleRequest, is de functie die door de ontvangende peer (peer A) uitgevoerd dient te worden wanneer deze de message ontvangt. De twee functie, handleResponse, is de functie die uitgevoerd moet worden op de peer die het bericht in eerste instantie verstuurd (peer B). Kortom, peer A ontvangt het bericht, handelt deze af met de handleRequest methode waarna deze een antwoord verstuurt naar peer B, die dit afhandeld met de handleResponse methode. 

*Het versturen van een message naar een willekeurige enkele peer kan gedaan worden via de peer.sendSingleMessage methode. Deze methode verwacht een messageType, in de vorm van een string, en de te versturen content. 


# How not to use

Er zijn een aantal dingen die binnen het netwerk niet mogelijk zijn, het is belangrijk dat er aan deze regels gevolgd worden. Indien dit niet gedaan wordt werkt het netwerk niet zoals behoren. 

*Een message object mag geen .id bevatten. Deze wordt overschreven door het netwerk.
*Een message object mag geen .type bevatten. Deze wordt overschreven door het netwerk.
*Een message object mag niet van het type 'i_am_back' of 'disconnection' zijn. Je overschrijft hiermee netwerk calls wat het hele netwerk om zeep helpt