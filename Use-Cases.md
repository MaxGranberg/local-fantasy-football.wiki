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