# Analyse
Ik begon deze sprint met een bezoek bij de Correspondent. We kregen hier een briefing over wat er van ons verwacht werd.
Hier vind je de link naar de volledige debriefing: https://github.com/IvarSchuyt/de-correspondent/wiki/Debriefing
Na het maken van de debriefing was de opdracht duidelijk: "Aan ons is de taak om van deze app een webapplicatie te maken. Ook moeten we de app aanpassen om voor desktop te werken en zelf dus bedenken hoe we dat het best kunnen doen. De nadruk bij deze opdracht ligt op toegankelijkheid".

Na de briefing kregen we allemaal een gratis abonnement voor drie maanden zodat we toegang hadden tot de bestaande podcast-app. Toen ik de app opende keek ik meteen naar de opmaak en dacht ik na over hoe ik dat met CSS na kon maken. Tijdens de briefing kregen we uitleg over de JSON bestanden die we gingen gebruiken. Ik wist dat ik dit lastig ging vinden dus mijn focus lag vanaf het begin al meer bij het uiterlijk van de site en toegankelijkheid dan de diepgang met API-gebruik.

## Ideeën sparren
Stefan had een afspraak gemaakt met Robert Spier om te praten over zijn podcast-project. Robert vertelde dat hij een systeem in python heeft gemaakt die live ondertiteling genereert voor podcasts. Ik heb hier niet heel veel nieuwe ideeën uitgehaald voor mijn site, maar het was wel een interessant en leerzaam gesprek.
![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/6b13f59f-aa5a-4625-b369-e4c362eefdf0)

# Ontwerpen
## Sitemap
De eerste dag dat ik op school was, begon ik met het maken van een sitemap. Dit deed ik om wat overzicht voor mezelf te creëren voordat ik begon met het maken van schetsen. 

![IMG_0117](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/0359af4a-29c0-4595-9400-0e0b865c77df)

## Breakdown
Na het maken van de sitemap wilde ik nog meer overzicht en duidelijkheid hebben, zodat ik een duidelijk plan kon maken voor mezelf. Ik heb hiervoor Figjam gebruikt, omdat het een van mijn eerste keren Figma gebruiken was ziet het er nog een beetje primitief uit. Desondanks het gekrabbel heeft de schets mij wel enorm geholpen bij het opzetten van de site.

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/63e424e5-eafa-43f7-91d4-4bcd3f01e1f7)

## Zero state (mobile > desktop)
Hieronder zie je de zes schetsen die ik heb gemaakt voor de zero-state deeltaak. Voordat we deze opdracht kregen had ik nog geen ontwerp voor desktop gemaakt. Na deze opdracht had ik die wel.

![IMG_0166](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/16b2d9ee-bea9-4a87-97dc-ba68677bbdf9)
![IMG_0167](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/23ead49f-e20b-46d7-84e3-7d1aa4e3a145)

## Zero state hifi
Ik had na het maken van de zes schetsen mijn twee favoriete ontwerpen in Figma met meer detail uitgewerkt.  

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/6c7cd3de-0bda-4178-b383-fe1609bd73ee)
![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/0fe307e7-d6b6-438e-840a-e56fc63513ae)

# Bouwen
Ik begon de bouwfase met het maken van een skelet voor de site. Ik zorgde dat de site eerst mobile-first goed in elkaar zat met wat placeholders voordat ik de content inlaadde. Pas nadat ik de lege vlakken met content had gevuld, begon ik met het maken van de desktopversie.

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/c44670ae-3e0c-43bb-922f-f6b304d70576)
![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/e943ca66-56fb-417a-bfb8-8ff5be012b63)

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/ef147d4a-2518-43d9-963c-8999a9d72910)

# Integreren
De site is live gezet met adaptable.io.

# Testen
Ik heb deze sprint mijn best gedaan om op de toegankelijkheid en performance van mijn site te letten. Na een aantal keer testen ben ik uiteindelijk best trots op mijn score.

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/568893a6-f6bb-4d09-a7dd-f71430a05d4b)
![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/8066dd7c-527a-416f-8795-958052512b31)

Ook heb ik de site constant getest om te zien of het responsive was. De mobiele versie en de desktopversie werken beide goed, alleen heb ik wat meer kunnen werken aan de afmetingen die daartussen zitten (tablet bijvoorbeeld).

# Oplevering
Op 22 juni hadden we de oplevering bij De Correspondent. Het was een redelijk simpele ochtend die bestond uit vier presentaties en telkens wat individuele feedback. We lieten eerst onze site zien en daarna liepen we even door onze HTML en CSS heen. Ik heb twee belangrijke tips meegenomen uit deze oplevering. De eerste was dat ik op sommige momenten, om hiërarchie te bewaren, gebruik kan maken van een screenreader-only class. Op deze manier kan je meer context creëren voor slechtzienden, zonder te veel tekst in beeld te hebben van je pagina. De tweede tip was het opsplitsen van CSS net als je dat doet bij EJS met partials. De rede daarachter was dat als je met frameworks gaat werken, je nog meer in componenten denkt en dus ook je CSS wilt gaan opsplitsen.

![MicrosoftTeams-image (2)](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/5de945c4-e239-4588-8a43-70f3841a33f5)