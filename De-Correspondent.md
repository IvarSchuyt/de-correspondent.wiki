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

## Basisstructuur inladen verschillende shows
``` ejs
 <section class="section-our-shows">
<% data.forEach(collection => { %>

            <div class="div-show">
                <a
                id="<%= collection.attributes.slug %>"
                class="a-show"
                href="/collection/<%= collection.attributes.slug %>">
                <picture class="picture-show">
                        <img  srcset=".<%= imageFiles[mainVisuals[collection.relationships.mainVisual.data.id]] %>" alt="<%= collection.attributes.title %>" width="320" height="320" loading="lazy"/>
                </picture>
                <p class="p-show-title"><%= collection.attributes.title %></p>
                </a>
            </div>
        
<% }); %>
        </section>
```

## Navigatie voor mobiel

``` ejs
<footer class="footer-mobile">

    <nav>
        <a class="nav-a-home" href="/">
            <figure alt="knop voor home">
              <svg class="svg-home" alt="button home"> <use xlink:href="/course/icons.svg#logo-small"></use> </svg>
              <figcaption class="nav-text">Home</figcaption>
            </figure>
        </a>

        <a class="nav-a-recent" href="/recent">
             <figure alt="knop voor recente afleveringen">
               <svg class="svg-recent" alt="button recent" xmlns="http://www.w3.org/2000/svg" width="30" height="30"><g transform="translate(0 -289.063)"><rect style="opacity:1;fill:#ffffff;fill-opacity:1;stroke:none;stroke-width:0.5;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:.71555553" width="4" height="24" x="3" y="292.063" rx="2" ry="2"/><rect ry="2" rx="2" y="292.063" x="9" height="24" width="4" style="opacity:1;fill:#ffffff;fill-opacity:1;stroke:none;stroke-width:1;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:.71555553"/><rect style="opacity:1;fill:#ffffff;fill-opacity:1;stroke:none;stroke-width:1;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:.71555553" width="4" height="24" x="-86.262" y="280.908" rx="2" ry="2" transform="rotate(-20)"/></g></svg>
               <figcaption class="nav-text">Recent</figcaption>
             </figure>
        </a>


        <a class="nav-a-more" href="/more">
            <figure knop voor meer opties>
                  <svg class="svg-more" alt="button more" xmlns="http://www.w3.org/2000/svg" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round" class="feather feather-menu"><path d="M3 12h18M3 6h18M3 18h18"/></svg>  
                  <figcaption class="nav-text">More</figcaption>
            </figure>
        </a>
    </nav>
</footer>
```


# Integreren
De site is live gezet met adaptable.io.

# Testen
Ik heb deze sprint mijn best gedaan om op de toegankelijkheid en performance van mijn site te letten. Na een aantal keer testen ben ik uiteindelijk best trots op mijn score.

![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/568893a6-f6bb-4d09-a7dd-f71430a05d4b)
![image](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/8066dd7c-527a-416f-8795-958052512b31)

Ook heb ik de site constant getest om te zien of het responsive was. De mobiele versie en de desktopversie werken beide goed, alleen heb ik wat meer kunnen werken aan de afmetingen die daartussen zitten (tablet bijvoorbeeld).

### SVG tool
Tijdens het maken van de mobiele site, had ik problemen met het importeren van SVG's. Ik vroeg Justus om hulp en hij raadde me aan om de SVG's inline in te laden, in plaats van ze te importeren. Hij gaf als tip de site 'svgomg.net'. Deze site haalt overbodige code weg zodat de SVG's korten worden.

# Oplevering
Op 22 juni hadden we de oplevering bij De Correspondent. Het was een redelijk simpele ochtend die bestond uit vier presentaties en telkens wat individuele feedback. We lieten eerst onze site zien en daarna liepen we even door onze HTML en CSS heen. Ik heb twee belangrijke tips meegenomen uit deze oplevering. De eerste was dat ik op sommige momenten, om hiërarchie te bewaren, gebruik kan maken van een screenreader-only class. Op deze manier kan je meer context creëren voor slechtzienden, zonder te veel tekst in beeld te hebben van je pagina. De tweede tip was het opsplitsen van CSS net als je dat doet bij EJS met partials. De rede daarachter was dat als je met frameworks gaat werken, je nog meer in componenten denkt en dus ook je CSS wilt gaan opsplitsen.

![MicrosoftTeams-image (2)](https://github.com/IvarSchuyt/de-correspondent/assets/112855849/5de945c4-e239-4588-8a43-70f3841a33f5)