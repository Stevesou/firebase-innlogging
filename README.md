# Hundeapp med Firebase


1. Om prosjektet

Dette prosjektet handler om å utvikle en nettside for en hundeklubb. Målet er å lage en nettside der brukere kan registrere seg, logge inn og få tilgang til sin egen brukerkonto.

Prosjektet er utviklet med HTML, CSS og main.ts, og Firebase brukes til autentisering og lagring av data.

2. Teknologier

Prosjektet bruker følgende teknologier:

HTML: Brukes til å bygge strukturen på nettsiden.

CSS: Brukes til design, layout og styling.

main.ts: Brukes til funksjonalitet og interaksjon på nettsiden.

Firebase Authentication: Brukes til registrering, innlogging og utlogging av brukere.

Cloud Firestore: Brukes til å lagre og hente data.

3. Implementert funksjonalitet

3.1 Registrering av brukere

Brukere kan opprette en konto på nettsiden ved å bruke e-postadresse og passord. Firebase Authentication håndterer registreringen og opprettelsen av brukerkontoen.

3.2 Innlogging

Brukere kan logge inn med e-postadresse og passord. Firebase kontrollerer brukeropplysningene og gir tilgang dersom innloggingen er vellykket.

3.3 Innlogging med Google

Nettsiden støtter også innlogging med Google. Dette gjør det mulig for brukere å logge inn med Google-kontoen sin uten å opprette et eget passord på nettsiden.

3.4 Utlogging

Brukere kan logge ut av kontoen sin. Firebase Authentication avslutter den aktive innloggingsøkten.

3.5 Vise innlogget bruker

Når en bruker logger inn, vises brukerens e-postadresse på nettsiden. Dette gjør det mulig å se hvilken konto som er aktiv.

4. Firebase

Firebase er koblet til nettsiden og brukes til å håndtere brukere og data.

Firebase Authentication håndterer registrering, innlogging, Google-innlogging og utlogging.

Cloud Firestore brukes som database for å lagre og hente informasjon fra nettsiden.

5. Testing

Jeg har testet autentiseringsfunksjonene for å kontrollere at de fungerer som forventet.

Testingen omfatter:

Registrering med e-postadresse og passord.

Innlogging med registrert konto.

Utlogging fra nettsiden.

Innlogging med Googlinnlogging.e.

Kontroll av at riktig e-postadresse vises etter 
Alle funksjonene som er implementert i prosjektet, fungerer 100 % som forventet og er testet uten problemer.
