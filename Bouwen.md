# Bouwen

Ik ben begonnen met het opzetten van een sveltekit project. Dit heb ik al vaker gedaan dus hier waren geen problemen. Sveltekit is een component based framework dus ik wou zo goed mogelijk mijn components opsplitsen. Ik heb daarom een mapje gemaakt met detailcomponents voor componenten alleen bestemd voor de detailpage en ditzelfde heb ik gedaan voor de aanmeld pagina.

### Voorbeeld
<img width="204" alt="Schermafbeelding 2023-01-26 om 23 35 00" src="https://user-images.githubusercontent.com/90189750/214966115-65a387e5-123f-455a-a45a-3cfaed75f2d2.png">

# Prismic 

Voor de sessioncards en de detailpage heb ik gebruikt gemaakt van data afkomstig uit prismic. Ik heb een PrismicClient.js bestand aangemaakt waarin ik de repo ophaal en in mijn page.js fetch ik de data van de session. 

## Voorbeeld

### PrismicClient.js
<img width="374" alt="Schermafbeelding 2023-01-26 om 23 46 22" src="https://user-images.githubusercontent.com/90189750/214967856-73bdc6f1-095c-4410-9eb7-4992c60b3933.png">


### Page.js
<img width="337" alt="Schermafbeelding 2023-01-26 om 23 45 20" src="https://user-images.githubusercontent.com/90189750/214967719-6303c183-12f1-4db6-b4e1-e1dab6ac01e0.png">

Vervolgens render ik de data voor de sessioncards in mijn +page.svelte.

### Voorbeeld 
<img width="322" alt="Schermafbeelding 2023-01-26 om 23 47 38" src="https://user-images.githubusercontent.com/90189750/214968043-db35972f-7490-4775-969d-fd3a3ef5ced0.png">

De data uid verwijst naar de uid van een session wat ervoor zorgt dat je naar de juiste detailpagina doorverwezen word. 


# Detailpagina 

Voor de detailpagina heb ik een mapje gemaakt genaamd UID. Hierin heb ik een page.js en een +page.svelte. In de page.js fetch ik de session met de juiste uid. 

## Voorbeeld 
<img width="351" alt="Schermafbeelding 2023-01-26 om 23 52 39" src="https://user-images.githubusercontent.com/90189750/214968748-a43c71e9-59b1-4c55-8ae2-876e26422ba9.png">

Dit render ik vervolgens weer in de +page.svelte

## Voorbeeld
<img width="319" alt="Schermafbeelding 2023-01-26 om 23 53 36" src="https://user-images.githubusercontent.com/90189750/214968875-9c30e64a-4455-49c7-9f97-423a9f6884e8.png">

# Aanmeld formulier 

Omdat ik ervoor wou zorgen dat mensen zich zouden kunnen aanmelden voor een we love web sessie heb ik een formulier gemaakt. Hiervoor heb ik formspree.io gebruikt. Je combineert dan dit met je gemaakte formulier. Wanneer iemand zich dan aanmeld krijg ik een email gestuurd met de aanmelding en dit is dan ook weer te zien in formspree. In Formspree kan ik dan zien wie zich heeft aangemeld met een emailadres en welke we love web sessie bijgewoond gaat worden.

Dit is natuurlijk een tijdelijke oplossing. Ik zou graag gebruik willen maken van een cms zoals hygraph waar dit beter gemanaged kan worden. 

# Greensock


Ik heb een klein beetje gebruik gemaakt van gsap om een loader te maken met een transition aan het begin van mijn pagina. Het was erg prettig werken met gsap omdat het makkelijk te leren is en snel toe te passen is. 

## Voorbeeld loader
<img width="295" alt="Schermafbeelding 2023-01-27 om 00 02 30" src="https://user-images.githubusercontent.com/90189750/214970085-7dc3f885-3dba-4987-aa8a-94a4674aa49f.png">




