_This section is written in swedish since it is part of a school assignment with a report written in swedish. In the report we must show in detail our testing and process of creating the application. Since this will be included in the report i decided to write it in swedish here as well to save some time._


# Användarfall - UseCases

## UC1 Autentisera användare

### Huvudscenario

1. Börjar när en användare vill autentisera sig.
2. Systemet frågar efter användarnamn och lösenord.
3. Användaren tillhandahåller användarnamn och lösenord.
4. Systemet autentiserar användaren och presenterar att autentiseringen lyckades.

### Alternativa scenarier

* 4a. Användaren kunde inte autentiseras.
  1. Systemet presenterar ett felmeddelande.
  2. Steg 2 i huvudscenario.

## UC2 Logga ut en autentiserad användare

### Förutsättningar

En användare är autentiserad. UC1

### Huvudscenario

1. Börjar när en användare inte längre vill vara inloggad.
2. Systemet presenterar ett val för utloggning.
3. Användaren berättar för systemet att han vill logga ut.
4. Systemet loggar ut användaren och tar tillbaka den till startsidan.

## UC3 Registrera en ny användare

### Huvudscenario

1. Börjar när en användare vill skapa inloggningsuppgifter.
2. Systemet frågar efter användarnamn, lösenord och e-mail.
3. Användaren tillhandahåller användarnamn, lösenord och en e-postadress.
4. Systemet sparar uppgifterna och tar tillbaka användaren till inloggningsformuläret.

### Alternativa scenarier

* 4a. Uppgifterna kunde inte registreras (användarnamnet används redan, felaktigt användarnamnsformat, felaktigt lösenordsformat, felaktigt e-mailformat).
* Systemet presenterar ett felmeddelande.
* Steg 2 i huvudscenario.

## UC4 Skapa och hantera fantasylag

### Huvudscenario

1. Börjar när en autentiserad användare vill skapa ett nytt fantasylag eller hantera ett befintligt.
2. Användaren navigerar till "MyTeam" från navigationsmenyn.
3. Systemet frågar efter lagets namn om det inte redan finns.
4. Användaren tillhandahåller lagets namn om det inte redan finns.
5. Systemet sparar lagets namn temporärt om det inte redan finns.
6. Systemet presenterar en lista över tillgängliga spelare uppdelade efter position och lag.
7. Användaren väljer spelare till sitt fantasylag (exakt 11 spelare totalt, med korrekt antal per position).
8. Användaren sparar laget.
9. Systemet kontrollerar att laget uppfyller alla krav (t.ex. exakt 11 spelare, korrekt antal spelare per position).
10. Systemet sparar laget och presenterar ett meddelande om att det lyckades.

### Alternativa scenarier

* 10a. Laget kunde inte sparas (lagets namn är inte ifyllt, ej exakt 11 spelare, fel antal spelare på en position).
  1. Systemet presenterar ett felmeddelande.
  2. Steg 3 i huvudscenario.

## UC5 Ta bort och ersätta spelare från fantasylag

### Förutsättningar

Användaren är på "MyTeam" sidan och har ett fantasylag. UC4

### Huvudscenario

1. Börjar när en användare vill ta bort en spelare från sitt fantasylag.
2. Systemet presenterar laguppställningen.
3. Användaren väljer en spelare att ta bort.
4. Systemet tar bort spelaren från laget temporärt och uppdaterar laguppställningen.
5. Användaren väljer en ersättningsspelare från listan över tillgängliga spelare.
6. Systemet lägger till ersättningsspelaren till laget temporärt och uppdaterar laguppställningen.
7. Användaren sparar laget.
8. Systemet sparar laget och presenterar ett meddelande om att det lyckades.

### Alternativa scenarier

* 4a. Spelaren kunde inte tas bort (ex. spelaren är den enda målvakten och användaren försöker ersätta med en spelare som har en annan position, laget har inte minst antal spelare i den positionen).
  1. Systemet presenterar ett felmeddelande.
  2. Steg 2 i huvudscenario.
* 6a. Ersättningsspelaren kunde inte läggas till (laget har redan maximalt antal spelare i den positionen, spelaren är redan i laget).
  1. Systemet presenterar ett felmeddelande.
  2. Steg 5 i huvudscenario.

## UC6 Spara fantasylag

### Förutsättningar

Användaren är på "MyTeam" sidan och har gjort ändringar i sitt fantasylag. UC4 eller UC5

### Huvudscenario

1. Börjar när en användare vill spara sitt fantasylag.
2. Systemet kontrollerar att laget uppfyller alla krav (t.ex. exakt 11 spelare, korrekt antal spelare per position).
3. Systemet sparar laget och presenterar ett meddelande om att det lyckades.

### Alternativa scenarier

* 2a. Laget uppfyller inte alla krav.
  1. Systemet presenterar ett felmeddelande med detaljer om vad som saknas eller är felaktigt.
  2. Användaren korrigerar laget.
  3. Steg 1 i huvudscenario.

## UC7 Visa lagets poäng och ligaställning

### Förutsättningar

Användaren har ett sparat fantasylag. UC4 och UC6

### Huvudscenario

1. Börjar när en användare vill se poängen för sitt fantasylag och ligaställningen.
2. Användaren navigerar till "League Standings" från navigationsmenyn.
3. Systemet hämtar poäng för alla fantasylag i ligan.
4. Systemet presenterar totalpoängen för laget samt ligaställningen med alla fantasylag.

## UC8 Visa resultat och spelschema

### Huvudscenario

1. Börjar när en användare vill se de senaste resultaten och kommande matcher för riktiga lag.
2. Användaren navigerar till "Results and Fixtures" från navigationsmenyn.
3. Systemet presenterar kommande matcher och ligaställningen för de riktiga lagen.
4. Användaren kan välja ett lag från en lista för att se alla tidigare resultat och kommande matcher för det laget.
5. Användaren kan klicka på resultat, matcher eller lag för att se mer information på vastergotland.svenskfotboll.se.

## UC9 Hantera poäng för spelare (Admin)

### Förutsättningar

Användaren är autentiserad som administratör.

### Huvudscenario

1. Börjar när en administratör vill uppdatera poängen för spelare baserat på deras verkliga prestationer.
2. Administratören navigerar till "Admin Dashboard" från navigationsmenyn.
3. Systemet presenterar de senaste matchresultaten med länkar till matchinformation på vastergotland.svenskfotboll.se.
4. Administratören väljer en match och ser spelarinformation och prestationer från matchen.
5. Administratören navigerar tillbaka till applikationen & admin kontrollpanelen och väljer ett lag från en lista.
6. Systemet presenterar en lista över spelarna i det valda laget.
7. Administratören anger poäng för spelare som har tjänat poäng.
8. Administratören bekräftar och sparar poängen.
9. Systemet uppdaterar poängen för alla användares fantasylag som innehåller de uppdaterade spelarna och presenterar ett meddelande om att uppdateringen lyckades.
