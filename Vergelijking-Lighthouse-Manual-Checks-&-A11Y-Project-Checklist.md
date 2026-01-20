**Vergelijking Lighthouse Manual Checks & A11Y Project Checklist**

Ik heb de handmatige checks uit het Lighthouse Accessibility rapport vergeleken met de A11Y Project checklist. Beide lijsten controleren grotendeels dezelfde toegankelijkheidsprincipes, maar zijn anders opgebouwd.

Lighthouse formuleert de controles vooral technisch, bijvoorbeeld met termen als “accessible names”, “ARIA roles” en “tabindex”. De A11Y Project checklist is meer thematisch ingedeeld, zoals Content, Images, Headings, Forms en Keyboard. Hierdoor is de A11Y checklist makkelijker te begrijpen voor ontwerpers en developers.

Hoewel de formulering verschilt, komen de onderwerpen grotendeels overeen. Zo controleert Lighthouse of knoppen een toegankelijke naam hebben, terwijl de A11Y checklist controleert of knoppen duidelijke en beschrijvende tekst bevatten. Dit betekent in de praktijk hetzelfde, maar wordt anders benoemd.

Handmatige tests
Test 1: Headings

Doel van de test
Het doel van deze test is om te controleren of de headings op de website logisch zijn opgebouwd, zodat screenreadergebruikers makkelijk door de pagina kunnen navigeren.

Werkwijze
Ik heb de website geopend in Google Chrome en een screenreader gebruikt. Met de toetsen H en Shift + H heb ik genavigeerd tussen de headings. Ik heb gecontroleerd welk niveau elke heading had en of de volgorde logisch was.

Observaties
De titel “POEDERBAAS Skipully - Heren - Arctic 2.0 - Zwart” werd aangekondigd als heading niveau 1.
De sectie “Specificatie” werd aangekondigd als heading niveau 2.
De sectie “Adres & openingstijden” werd aangekondigd als heading niveau 3.

Dit laat zien dat er drie verschillende heading-niveaus worden gebruikt op de website.

Conclusie
De headings zijn logisch opgebouwd en volgen een duidelijke hiërarchie. Dit maakt de pagina goed navigeerbaar voor screenreadergebruikers.

Test 2: Forms (labels bij invoervelden)

Doel van de test
Het doel van deze test is om te controleren of alle formuliervelden een gekoppeld label hebben, zodat screenreaders kunnen uitleggen wat de gebruiker moet invullen.

Werkwijze
Ik heb de formulieren op de pagina bekeken en gecontroleerd of elk inputveld een bijbehorend <label> element heeft. Daarnaast heb ik Lighthouse gebruikt om te controleren of er fouten werden gemeld.

Observaties
Bij sommige <select>-elementen ontbrak een gekoppeld label. Hierdoor was voor screenreadergebruikers niet duidelijk wat de dropdown precies deed.

Conclusie
Niet alle formuliervelden zijn correct gelabeld. Dit kan verwarrend zijn voor gebruikers die een screenreader gebruiken en moet worden verbeterd.

Test 3: Contrast

Doel van de test
Het doel van deze test is om te controleren of de tekst voldoende contrast heeft met de achtergrond, zodat deze goed leesbaar is voor slechtziende gebruikers en mensen met kleurenblindheid.

Werkwijze
Ik heb de Lighthouse Accessibility test gebruikt om contrastproblemen te detecteren. Daarnaast heb ik visueel gekeken of knoppen en teksten goed leesbaar zijn.

Observaties
De knop met de class .round-black-btn had onvoldoende contrast tussen tekst en achtergrond. Hierdoor was de tekst minder goed leesbaar.

Conclusie
Het contrast is op sommige plekken onvoldoende en moet worden aangepast om de leesbaarheid te verbeteren.

Test 4: Afbeeldingen (alt-teksten)
Doel van de test
Het doel van deze test is om te controleren of alle afbeeldingen een alt-attribuut hebben, zodat screenreaders kunnen beschrijven wat er te zien is.

Werkwijze
Ik heb de HTML-code bekeken en gecontroleerd of alle <img>-elementen een alt-attribuut hebben.

Observaties
De meeste afbeeldingen hadden een alt-tekst. Deze beschreef wat er op de afbeelding te zien is.

Conclusie
De afbeeldingen zijn grotendeels correct voorzien van alt-teksten, wat de toegankelijkheid verbetert.

Samenvatting

De handmatige checks van Lighthouse en de A11Y Project checklist komen inhoudelijk grotendeels overeen, maar zijn anders georganiseerd. Lighthouse richt zich meer op technische details, terwijl de A11Y checklist deze onderverdeelt in duidelijke categorieën zoals Headings, Forms en Images.

Uit mijn handmatige tests blijkt dat:

De headingstructuur goed is opgebouwd.
Niet alle formuliervelden correct gelabeld zijn.
Het kleurcontrast op sommige plekken onvoldoende is.
De meeste afbeeldingen correcte alt-teksten hebben.