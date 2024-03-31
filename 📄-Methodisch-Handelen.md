# 4.1.1 Richt projecten efficiënt en effectief in volgens de development-lifecycle en houdt rekening met de beschikbare tijd.
## Amber
### Asana
Binnen FRD maken we gebruik van een programma genaamd Asana. Hier worden eigenlijk alle tickets gemaakt voor de projecten. Het takenbord is onderverdeeld in drie verschillende teams; Custom Team, Accessibility Team en Support Team. Ik zit zelf in het Customs Team. Ik werk aan de nieuwe FRD website aan de blog pagina, dus ik heb daar vooral tickets voor gekregen. Voorheen hadden we niet toegevoegd hoeveel tijd een ticket kost, maar dit hebben we nu wel gedaan om een beter overzicht te krijgen. Ook worden er labels toegevoegd aan de tickets. De labels geven aan of de ticket een hoge prioriteit heeft, wat de effort is (low, medium, high), je progressie en hoeveel uur je eraan besteed.

Wanneer je een ticket af hebt, sleep je je ticket naar 'Waiting for check by Team Lead'. Je gaat dan samen met het Team Lead van Custom Team zitten en laten zien wat je hebt gemaakt, en hoe. Als dit allemaal gecheckt is dan wordt de ticket naar Done gesleept.

<img width="1280" alt="Schermafbeelding 2024-03-15 203904" src="https://github.com/DaanCarst/Bewijslast-FRD-Amber-Daan/assets/112861033/ea402d88-2684-448d-aa61-8e4a9f06b0b7">

### Voltooide tickets
Dit zijn mijn voltooide tickets. Mijn taken zijn misschien niet volledig en op volgorde ingericht volgens de development-lifecycle, maar je ziet wel dat de verschillende fases toch terugkomen. Ik heb niet zelf het ontwerp gemaakt van de nieuwe blog pagina, dus ik moest eigenlijk na de analyse fase (Storyblok documentatie lezen) meteen door naar de bouwfase om de blog pagina omgeving op te starten met Sveltekit & Storyblok.
![image](https://github.com/DaanCarst/Bewijslast-FRD-Amber-Daan/assets/112861033/6da841ae-bea8-4494-9e4c-5c74cf4f36d9)


## Daan
### Asana

Bij FRD maken wij gebruik van Asana. Asana kan je gebruiken om taken uit te delen naar mensen binnen je team, Asana lijkt ook heel erg op github projects dat wij voor school gebruiken. Met asana kan je dan dus makkelijk een bord aan maken en bekijken. Wij houden hier bijvoorbeeld ook gemakkelijk mee bij hoelang wij denken bezig te zijn met een opdracht, wanneer het af zou moeten zijn en hoe hoog de prioriteit. Bij FRD hebben wij nu 3 borden staan voor alle teams, namelijk accessibility, customs en support. Ik ben voornamelijk bezig geweest in het accessibility team, maar ik heb ook meerdere tickets gehad in het customs team. Hieronder heb ik een foto geplaatst van hoe het team bord eruit ziet van het accessibility team. Dit bord gaat niet via de DLC, dus moet ik zelf bij houden in welke fase het zit. In de foto zit dan bijvoorbeeld de ticket dat ik een website moet testen op toegankelijkheid, dit behoort dan natuurlijk in de test fase van dit project. Ook staat hier een ticket over het bespreken van verdere mogelijkheden wat betreft een dashboard, dit hoort dan weer in de analyse fase.
<img width="1280" alt="Schermafbeelding 2024-03-15 203904" src="https://cdn.discordapp.com/attachments/793090681010257933/1219654019824226395/image.png?ex=660c1652&is=65f9a152&hm=032d021da3e677501c8a94da57ee652c8aad0a92d36c6bdc4d818f1871a22568&">

# 4.1.2 Combineert principes, standaarden en best-practices op het gebied van frontend design en development en zet deze flexibel en onderbouwd in om een passende oplossing voor een opdrachtgever te realiseren.
## Amber

## Daan 4.1.2

### Cookiemelding
Een van mijn eerste projecten bij FRD was het maken van een cookie melding, met deze cookie meldingen zou je de cookies op een website aan moeten kunnen zetten, uit moeten kunnen zetten en de instellingen mee aan kunnen passen. Wat ook nog een erg belangrijk punt was is dat deze melding volledig toegankelijk zou moeten zijn.

### Onderzoek
Ik ben begonnen door onderzoek te doen naar de rechten achter cookie meldingen om te kijken waar aan ze zouden moeten voldoen, en om te zien wat ik dan wel en niet zou kunnen doen. Ook ben ik hier gaan kijken naar verschillende regels in de WCAG waar ik op zou moeten letten, zoals 1.4.3 of 1.4.11, deze regels gaan er eigenlijk om dat de contrast moet kloppen en alles leesbaar zou moeten zijn. Wat ook nog belangrijk regels zijn waarop ik moet letten zijn 2.1.1 en 4.1.2, Met deze regels moet je vooral letten op welke HTML je gebruikt en of je een button ook wel echt een button noemt of een checkbox ook echt een checkbox heb genoemd.

In dit onderzoek heb ik ook gekeken naar verschillende manieren om een cookie melding te maken. Dit heb ik vooral gedaan omdat ik dit nog nooit eerder had gedaan en werkelijk waar geen idee heb hoe dit zou moeten en hoelang ik hiermee bezig zou zijn. Dit heb ik vervolgens opgelost door een beetje te testen met chatGPT.

### Ontwerpen
Hierna ben ik de ontwerp fase ingegaan, hierin heb ik 2 versies gemaakt van de cookie melding. Deze versies heb ik gemaakt op basis van andere cookie meldings die gebruikt worden op andere websites van FRD. De cookie melding heb ik dan ook voor beide mobiel en desktop gemaakt.
<img width="1280" alt="Schermafbeelding 2024-03-15 203904" src="https://media.discordapp.net/attachments/793090681010257933/1222538726056394762/image.png?ex=661694e9&is=66041fe9&hm=a1c98ca65a81b145873601c2d791920953c7794fc4a8f30138882be033acfeca&=&format=webp&quality=lossless&width=2880&height=955">
<img width="1280" alt="Schermafbeelding 2024-03-15 203904" src="https://cdn.discordapp.com/attachments/793090681010257933/1222538596913778708/image.png?ex=661694cb&is=66041fcb&hm=7d51c77a94f311bb566b2f036317185c376602a0048303b9fea43a16cd8577fb&">

### Coderen
Met alle code die ik hier heb geschreven, heb ik gecodeerd volgens de code standaarden die wij binnen FRD volgen.

Vervolgens ben ik begonnen met het coderen van die cookie melding. Hier heb ik dan dus vooral gelet op of de melding toegankelijk kan blijven. Hieronder staan dan een paar voorbeelde van hoe ik regels 2.1.1 en 4.1.2 heb toegepast. Dit heb ik dus gedaan door mee te geven wat welke button en wat voor type het input veld is.
```HTML
<label>
   <input type="checkbox" id="analyticsCheckbox"> Enable Analytics
</label>

<button class="accept-deny-button" onclick="acceptCookies()">Alle cookies accepteren</button>
<button class="accept-deny-button" onclick="declineCookies()">Alles afwijzen</button>
<button class="settings-button" onclick="toggleSettings()">Cookie-instellingen</button>
```

Hieronder staat een stukje van de JS die ik gebruikt heb om een daadwerkelijke cookie achtertelaten. Hiervoor heb ik dit nog nooit gedaan dus had ik hier echt nog wel aardig wat moeite mee om dit allemaal werkend te krijgen en dat je daadwerkelijk iets meegeeft aan de browser. wat ook te zien is in deze code is dat de cookie geldig is voor 1 jaar, dit is de maximum tijd dat een cookie geldig mag zijn.
```JS
function setCookie(name, value, days) {
            var expires = "";
            if (days) {
                var date = new Date();
                date.setTime(date.getTime() + (days * 24 * 60 * 60 * 1000));
                expires = "; expires=" + date.toUTCString();
            }
            document.cookie = name + "=" + (value || "") + expires + "; path=/";
        }

        function getCookie(name) {
            var nameEQ = name + "=";
            var ca = document.cookie.split(';');
            for (var i = 0; i < ca.length; i++) {
                var c = ca[i];
                while (c.charAt(0) == ' ') c = c.substring(1, c.length);
                if (c.indexOf(nameEQ) == 0) return c.substring(nameEQ.length, c.length);
            }
            return null;
        }

        function deleteCookie(name) {
            document.cookie = name + '=; Max-Age=-99999999;';
        }

        function checkCookies() {
            var analyticsCookie = getCookie("analytics");
            var preferencesCookie = getCookie("preferences");

            if (analyticsCookie === "enabled") {
                document.getElementById("analyticsCheckbox").checked = true;
            }

            if (preferencesCookie === "enabled") {
                document.getElementById("preferencesCheckbox").checked = true;
            }
        }
```

Hieronder staat een stukje JS van de code voor de instellingen van de cookies, wat hier eigenlijk gebeurd is dat je een setting kan kiezen en de browser door middel van de cookie kan onthouden welke je heb aangeklikt en welke je hebt uit gezet.
```JS
function applySettings() {
            var analyticsCheckbox = document.getElementById('analyticsCheckbox');
            var preferencesCheckbox = document.getElementById('preferencesCheckbox');

            if (analyticsCheckbox.checked) {
                // Code to set analytics cookie
                setCookie("analytics", "enabled", 365);
            } else {
                // Code to remove analytics cookie
                deleteCookie("analytics");
            }

            if (preferencesCheckbox.checked) {
                // Code to set preferences cookie
                setCookie("preferences", "enabled", 365);
            } else {
                // Code to remove preferences cookie
                deleteCookie("preferences");
            }

            closeCookiePopup();
        }
```

# 4.1.3 Bewaakt de belangen van de eindgebruiker bij het realiseren van een oplossing voor een opdrachtgever.
## Amber
### Kiezen juiste framework & headless cms

Mijn stagebedrijf wil een re-design doen van hun huidige website. Dit willen ze doen in een framework en een headless cms, maar ze wisten nog niet welke. Het team had al React & Storyblok in gedachten, maar ik kwam met de suggestie om Sveltekit & Hygraph te gaan kiezen. Hierdoor mocht ik onderzoek gaan doen naar de voordelen en nadelen van React & Sveltekit, en de drie verschillende headless cms; Contentful, Hygraph & Storyblok. Dit heb ik daarna samen doorgenomen met mijn stagebegeleider Robbin. Ik heb hem verteld dat Sveltekit een geschikte keuze is. Future Ready Design is een bedrijf wat toegankelijkheid heel erg belangrijk vindt, en ook andere bedrijven aanmoedigt om dit ook te gaan doen. React heeft een aantal nadelen waardoor ze niet bepaald toegankelijk zijn voor de eindgebruiker. Enkele punten zijn:
- **Het is geen semantisch correcte code:** Alle code die de componenten creëert die naar de browser
worden gerenderd, is geschreven in JavaScript-bestanden. Dit betekent dat hele secties HTML-code worden geschreven in bestanden waar ze niet thuishoren. Alleen de kleinste stukjes HTML zijn
acceptabel in een JavaScript-bestand, wanneer ze worden gebruikt binnen de $.html(); functie van
jQuery of andere functies die de code uitvoeren.

- **Het voldoet niet aan de standaarden:** Een van de meest basis web standaarden is dat alle
websites 70-80% van de inhoud op elke pagina correct moeten laden wanneer JavaScript is
uitgeschakeld. React werkt in JavaScript, wat betekent dat de hele pagina wordt gemaakt via een
front-end taal. Functies zijn beschikbaar om de initiële paginalading op de server uit te voeren en
deze naar de browser te sturen, maar alles wat hierna gebeurt, zal niet werken. Dit betekent dat als
de gebruiker besluit JavaScript uit te schakelen, de site niet correct zal functioneren.

De conclusie is dat React niet past bij en geschikt is voor Future Ready Design, omdat React niet een toegankelijke framework is. FRD wilt juist toegankelijk zijn en dit kunnen ze niet bereiken met React. Dit is de reden waarom ik heb verteld dat Sveltekit een betere keuze is voor FRD.

Het volledig onderzoek over de voordelen en nadelen van Sveltekit & React kun je hier vinden: 
[Sveltekit-&-React-Onderzoek.pdf](https://github.com/DaanCarst/Bewijslast-FRD-Amber-Daan/files/14619446/Sveltekit-.-React-Onderzoek.pdf)



## Daan 4.1.3
### Screenreader tests en gebruikers test met Ihab

Op vrijdag 1 maart heb ik samen met Ihab een gebruikers test gedaan op de nieuwe accessibility pagina van Future Ready Design. Ihab is blind, dus is het voor hem erg lastig om de meeste websites te gebruiken. Daarom zijn wij bij FRD erg druk bezig om websites voor mensen zoals als Ihab beschikbaar te maken. Voor deze website heb ik van tevoren ook veel onderzoek gedaan om oplossingen te vinden op het gebied van screen readers en toegankelijkheid. Ik heb vooral onderzoek gedaan naar verschillende plug-ins waarmee je meetings in kon plannen. Hier heb ik dan gekeken hoe toegankelijk deze zijn en of ze voor ons bruikbaar zijn. Ik heb testen gedaan op bijvoorbeeld cal.com en Calandly, hier kwam ik er dan op uit dat cal.com compleet niet toegankelijk is en dat Calandly op zich te doen is. Uiteindelijk kwam ik er op uit dat HubSpot de beste plug-in heeft wat betreft toegankelijkheid en bruikbaarheid.

Na mijn onderzoek hebben wij dan ook veranderingen gemaakt aan de website en hebben wij de HubSpot plug-in toegevoegd. Vervolgens was het tijd om met Ihab de test te doen en te kijken of hij er ook prima doorheen komt. De conclusie was dat hij prima door de website heen kwam, behalve op sommige momenten dat de website soms wat lang moest laden en dit niet met een screen reader duidelijk werd. De HubSpot plug-in was voor hem uiteindelijk prima te gebruiken en konden we niet tot weinig problemen mee vinden. 

De fouten die uit de test kwamen hebben wij vervolgens toegepast op de website zodat wij de website hebben kunnen releasen op 13 maart.
