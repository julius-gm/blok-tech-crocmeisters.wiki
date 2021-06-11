# API

Als Topic heb ik gekozen om met API's aan de slag te gaan, voor het individuele gedeelte had ik al bedacht dat ik met de Spotify API wilde gaan werken, in de individuele feature zat er wel al een verbinding met Spotify maar deze ha nog geen functie, ook werkte de verbinding nog niet met OAuth waardoor niet alle functionaliteiten van de API te benaderen waren.

## Wat is een API

Een API is een afkorting voor Application Programming Interface en wordt gebruikt om verschillende stukken software met elkaar te laten communiceren en zo technisch slimme oplossingen te creëren. Zo hebben de meeste grote apps wel een API waar je requests naar kunt sturen, afhankelijk van wat er in de request staat kan er informatie van de Applicatie worden opgehaald. In mijn geval ga ik dus Data opvragen van Spotify.  

## Spotify API

My Music Match draait om het vinden van nieuwe muziek, het is mogelijk om hier een formulier voor te maken waarin de gebruiker
zijn of haar favoriete nummers kan invullen. Deze oplossing is niks mis mee en zou niet slecht zijn, maar om een makkelijkere oplossing te kunnen realiseren zouden we ook een API kunnen gebruiken. Door een request te doen naar de Spotify API kunnen we informatie over de benodigde nummers doen, dit kan een artiest, genre of albumhoes zijn. allemaal informatie die nodig is voor de applicatie, het gebruiken van de API is dus makkelijker dan alle gegevens zelf in te vullen, de data staat immers gewoon online.

## Gebruik

Om de Spotify API te kunnen gebruiken moet je eerst toegang vragen aan de API voordat deze je toegang kan verlenen, meer hier over in oAuth pagina. Zodra je toegang hebt gekregen kan je verschillende end points benaderen. Zelf gebruik ik een NPM Package om op een makkelijkere manier Requests te kunnen versturen, deze library heet ```spotify-web-api```. 