# 4.5.1 Blijft op de hoogte van internationale ontwikkelingen in het vakgebied, omarmt verandering en maakt zelfstandig keuzes over eigen ontwikkeling.
## Crelo Ipon beurs
Op donderdag 29 feb zijn we langs geweest op de Ipon beurs in Utrecht. Dit is een beurs waar allemaal start-ups en bedrijven langs komen om nieuwe ontwikkelingen te laten zien wat betreft scholen en opleidingen. Future Ready Design stond hier ook voor hun project genaamd Crelo. Crelo is een programma gemaakt door FRD waarmee ouders, docenten & kinderen gemakkelijk met elkaar kunnen communiceren, ook is het hier mogelijk om de voortgang van de kinderen te bekijken.

Op deze beurs hebben we rondgekeken bij andere bedrijven wat hun allemaal hebben gemaakt en willen laten zien. Hier waren veel verschillende bedrijven die allemaal verschillende dingen hebben gemaakt zoals programma's dat games zoals Minecraft gebruikt om kinderen te leren over vakken zoals maatschappijkunde, geschiedenis & economie. Hier waren dan ook veel bedrijven die websites en apps hebben gemaakt. Magister was een van de bedrijven die hier met een stand stonden. Magister is een bedrijf waar scholen roosters kunnen plaatsen en docenten cijfers voor de studenten kunnen plaatsen. Zij hebben hier bijvoorbeeld nieuwe functies laten zien, ook hebben ze laten zien waar ze nu mee bezig zijn.

## Daan 4.5.1
### bevindingen van FRD
Ik heb tot nu toe erg veel geleerd bij FRD, ik heb ondere andere geleerd hoe je bepaalde dingen zou kunnen coderen in wordpress. Wordpress wordt erg veel gebruikt bij allemaal verschillende bedrijven, met wordpress kan je namelijk zonder al te veel verstand van websites een simpele pagina opzetten. In wordpress kan je dan ook custom code toepassen. Ik heb dan van Yunus van FRD meerdere dingen geleerd van hoe je custom elementen/pagina's kan maken met wordpress tot hoe je specefieke elementen kunt aanpassen met simpele CSS code.

### Zelf gevonden  bevindingen
Ik heb voor FRD ook veel speciale dingen zelf moeten uitzoeken, ik heb onder andere heel veel onderzoek gedaan naar cookie meldingen. Ik heb dan gekeken hoe andere websites hier aan voldoen, wat de WCAG richtlijnen zijn waar ik op moet letten en hoe ik het daad werkelijk werkend kan maken.

Ook heb ik heel veel andere dingen uitegezocht. Amber heeft bijvoorbeeld veel moeten werken met storyblok, ik heb hier dan vaak over haar schouder bij mee gekeken. Zelf heb ik dan ook wat onderzoek gedaan naar Storyblok omdat de kans groot is dat ik er ook mee moet gaan werken. Ik heb dan onderzocht waarom mensen ervoor hebben gekozen om met storyblok te werken en waar dit goed voor is.

### mailings lijsten en artikelen
Er zijn meerdere mailings lijsten waar ik op geabonneerd ben zoals CSS Weekly, HTML5 weekly, JS weekly, web design weekly, frontend newsletter & web tools weekly. De meeste mails die ik hier dan van krijg met de nieuwe functies of trucjes lees ik dan door. Het komt niet heel vaak voor dat ik hier iets ook echt van gebruik, maar op z'n tijd komt er wel iets voorbij wat ik denk dat nuttig kan zijn voor bijvoorbeeld FRD.

# 4.5.2 Maakt zelfstandig nieuwe materie eigen, gebruikt dit bij beroepstaken, deelt ervaring met belanghebbenden en leert van anderen.
## Amber
## Daan 4.5.2
### Cookiemelding
Een van mijn eerste projecten bij FRD was het maken van een cookie melding, met deze cookie meldingen zou je de cookies op een website aan moeten kunnen zetten, uit moeten kunnen zetten en de instellingen mee aan kunnen passen. Wat ook nog een erg belangrijk punt was is dat deze melding volledig toegankelijk zou moeten zijn.

### Onderzoek
Ik ben begonnen door onderzoek te doen naar de rechten achter cookie meldingen om te kijken waar aan ze zouden moeten voldoen, en om te zien wat ik dan wel en niet zou kunnen doen. Ook ben ik hier gaan kijken naar verschillende regels in de WCAG waar ik op zou moeten letten, zoals 1.4.3 of 1.4.11, deze regels gaan er eigenlijk om dat de contrast moet kloppen en alles leesbaar zou moeten zijn. Wat ook nog belangrijk regels zijn waarop ik moet letten zijn 2.1.1 en 4.1.2, Met deze regels moet je vooral letten op welke HTML je gebruikt en of je een button ook wel echt een button noemt of een checkbox ook echt een checkbox heb genoemd.

In dit onderzoek heb ik ook gekeken naar verschillende manieren om een cookie melding te maken. Dit heb ik vooral gedaan omdat ik dit nog nooit eerder had gedaan en werkelijk waar geen idee heb hoe dit zou moeten en hoelang ik hiermee bezig zou zijn. Dit heb ik vervolgens opgelost door een beetje te testen met chatGPT.

### Coderen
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
### Delen met de andere developers
Vervolgens heb ik mijn nieuwe bevindingen gedeeld binnen mijn team, Dit heb ik gedaan door regelmatig een check in te doen zodat ik heb kunnen laten zien wat ik heb gedaan, en nog belangrijker hoe ik het heb gedaan. Hun hebben mij hier vervolgens met hun kennis feedback mee kunnen geven, hiermee ben ik dan vervolgens verder gegaan en heb dit toegepast.

# 4.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen, maakt dit bespreekbaar en schakelt zelfstandig hulp in waar nodig.
## Amber
## Daan 4.5.3
### Javascript cookie melding
Op het begin van mijn stage ben ik bezig geweest met het maken van een cookie melding voor FRD. Met deze cookie melding had ik nog wat moeite met het fixen van de javascript, gellukig hebben wij iemand bij FRD die hier erg goed in is. Hij heeft mij kunnen helpen met het afmaken van de cookie melding.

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

Hieronder staat een stukje JS van de code voor de instellingen van de cookies, wat hier eigenlijk gebeurd is dat je een setting kan kiezen en de browser door middel van de cookie kan onthouden welke je heb aangeklikt en welke je hebt uit gezet. Dit is handig als je bijvoorbeeld alleen google analytics accepteert en niks anders.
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


