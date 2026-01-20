<img width="959" height="443" alt="Image" src="https://github.com/user-attachments/assets/bdc078c0-d27b-43ab-8dd4-d73244fd1682" />

<img width="958" height="191" alt="Image" src="https://github.com/user-attachments/assets/ad51788a-5831-4253-89f5-7cbef91a5e75" />
Lighthouse Accessibility Audit – Resultaten

Lighthouse Accessibility Test – Resultaten

Ik heb een Lighthouse test gedaan voor accessibility en hierbij mijn bevindingen:

Score: 91% ✅

De meeste audits zijn goed, maar er zijn een paar verbeterpunten die de toegankelijkheid van de website kunnen verhogen. Hieronder staat een overzicht van de problemen en de goede uitkomsten.

1 Probleem: Select-elementen hebben geen label
Beschrijving:

De <select>-dropdowns in het productformulier hebben geen gekoppeld <label>.
Screenreaders hebben labels nodig om uit te leggen wat elke dropdown doet.

Gevolg voor gebruikers:

Mensen die een screenreader gebruiken, begrijpen niet wat ze moeten kiezen.
Dit kan leiden tot verwarring of verkeerde keuzes bij formulieren.

Oplossing in code:
Voeg een <label> toe met een for dat verwijst naar het id van het select-element:

<label for="size">Kies maat:</label>
<select id="size" name="size">
  <option>S</option>
  <option>M</option>
  <option>L</option>
  <option>XL</option>
  <option>2XL</option>
</select>


Alternatief: Gebruik aria-label als je geen zichtbaar label wilt:

<select aria-label="Kies maat">
  <option>S</option>
  <option>M</option>
  <option>L</option>
  <option>XL</option>
  <option>2XL</option>
</select>

2️⃣ Probleem: Contrastproblemen bij knoppen (a.round-black-btn)

Beschrijving:
De tekstkleur van de knop heeft onvoldoende contrast met de achtergrondkleur.
Lighthouse geeft dit aan als een toegankelijkheidsprobleem.

Gevolg voor gebruikers:
Slechtziende gebruikers of mensen met kleurenblindheid kunnen de tekst op de knop moeilijk of helemaal niet lezen.
Dit verlaagt de algemene gebruiksvriendelijkheid van de website.

Oplossing in code:
Pas de CSS aan zodat de knop voldoende contrast heeft (minimaal 4.5:1 voor normale tekst):

a.round-black-btn {
    background-color: #000; /* zwart */
    color: #fff; /* wit, voldoende contrast */
    padding: 10px 20px;
    border-radius: 4px;
    text-decoration: none;
    display: inline-block;
}

Passed Audits / Goede uitkomsten

Headings are structured properly: De koppen (h1, h2, etc.) zijn correct en logisch gebruikt.
Image elements have alt attributes: Alle afbeeldingen hebben een alternatieve tekst.
Buttons have discernible text: Knoppen bevatten duidelijke tekst of labels voor screenreader-gebruikers.
Links have discernible text: Alle links hebben tekst die duidelijk maakt waar ze naartoe leiden.

Wat dit betekent:

Screenreader-gebruikers kunnen de pagina beter begrijpen.
De gebruikerservaring en toegankelijkheid zijn verbeterd.