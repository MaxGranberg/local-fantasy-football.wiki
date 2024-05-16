Här kommer fokus vara på manuella testfall för de delar som är implementerade (UC1, UC2, UC3, UC4, UC5, UC6, UC7, UC8 och UC9). Länk till use cases: https://github.com/MaxGranberg/local-fantasy-football/wiki/Use-Cases

## Manuell testning

| Test | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 | UC7 | UC8 | UC9 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| TC1.1 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.2 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.3 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.4 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.5 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.6 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC1.7 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.1 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.2 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.3 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.4 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.5 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.6 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC2.7 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| TC3.1 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 |
| TC3.2 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 |
| TC3.3 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 | 0 |
| TC4.1 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC4.2 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC4.3 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC4.4 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC4.5 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC4.6 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 | 0 |
| TC5.1 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 |
| TC5.2 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 |
| TC5.3 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 |
| TC5.4 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 | 0 |
| TC6.1 | 0 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 |
| TC6.2 | 0 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 |
| TC6.3 | 0 | 0 | 0 | 0 | 0 | OK | 0 | 0 | 0 |
| TC7.1 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 | 0 |
| TC7.2 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 | 0 |
| TC8.1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 |
| TC8.2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 |
| TC8.3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 |
| TC8.4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK | 0 |
| TC9.1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |
| TC9.2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |
| TC9.3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |
| TC9.4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |
| TC9.5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |
| TC9.6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | OK |


----


### Testfall för UC1: Registrera en ny användare

#### Testfall 1.1: Navigera till registreringssidan

Navigering till registreringssidan, sidan visas korrekt.

Input:

1. Navigera till registreringssidan från startsidan.

Output:

1. Header med applikationens namn visas.
2. Formulär för registrering visas med fält för användarnamn, lösenord och e-postadress.

#### Testfall 1.2: Lyckad registrering med korrekt användarnamn, lösenord och e-postadress

Se till att registrering kan ske med korrekt användarnamn, lösenord och e-postadress.

Input:

1. Ange användarnamn "Kalle".
2. Ange lösenord "bralösenord".
3. Ange e-postadress "kalle@example.com".
4. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Registrering lyckades!" visas.
2. Användaren omdirigeras till inloggningsformuläret.
3. Formulär för inloggning visas med fält för användarnamn och lösenord.

#### Testfall 1.3: Misslyckad registrering med ett redan existerande användarnamn

Se till att registrering inte kan ske med ett redan existerande användarnamn.

Input:

1. Ange användarnamn "Kalle" (som redan finns).
2. Ange lösenord "bralösenord".
3. Ange e-postadress "kalle@example.com".
4. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Användarnamnet används redan." visas.
2. Formulär för registrering visas igen.

#### Testfall 1.4: Misslyckad registrering med felaktigt användarnamnsformat

Se till att registrering inte kan ske med ett felaktigt användarnamnsformat.

Input:

1. Ange användarnamn "@@@@@".
2. Ange lösenord "bralösenord".
3. Ange e-postadress "kalle@example.com".
4. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Felaktigt användarnamnsformat." visas.
2. Formulär för registrering visas igen.

#### Testfall 1.5: Misslyckad registrering med felaktigt lösenordsformat

Se till att registrering inte kan ske med ett felaktigt lösenordsformat.

Input:

1. Ange användarnamn "Kalle".
2. Ange lösenord "lösen".
3. Ange e-postadress "kalle@example.com".
4. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Felaktigt lösenordsformat." visas.
2. Formulär för registrering visas igen.

#### Testfall 1.6: Misslyckad registrering med felaktigt e-mailformat

Se till att registrering inte kan ske med ett felaktigt e-mailformat.

Input:

1. Ange användarnamn "Kalle".
2. Ange lösenord "bralösenord".
3. Ange e-postadress "kalle@exam".
4. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Felaktigt e-mailformat." visas.
2. Formulär för registrering visas igen.

#### Testfall 1.7: Misslyckad registrering med tomma fält

Se till att registrering inte kan ske med tomma fält för användarnamn, lösenord och e-postadress.

Input:

1. Lämna användarnamnsfältet, lösenordsfältet och e-postfältet tomma.
2. Tryck på "Registrera"-knappen.

Output:

1. Meddelande "Fyll i alla fält." visas.
2. Formulär för registrering visas igen.

----

### Testfall för UC2: Autentisera användare

#### Testfall 2.1: Navigera till inloggningssidan

Navigering till inloggningssidan, sidan visas korrekt.

Input:

1. Navigera till startsidan av applikationen.

Output:

1. Header med applikationens namn visas.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

#### Testfall 2.2: Lyckad inloggning med korrekt användarnamn och lösenord

Se till att inloggning kan ske med korrekt användarnamn och lösenord.

Input:

1. Ange användarnamn "Kalle" och lösenord "bralösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning lyckades!" visas.
2. Användaren omdirigeras till huvudsidan och möts av ett välkomstmeddelande.
3. En knapp för att logga ut visas uppe i höra hörnet.

#### Testfall 2.3: Misslyckad inloggning med felaktigt lösenord men existerande användarnamn

Se till att inloggning inte kan ske utan korrekt lösenord.

Input:

1. Ange användarnamn "Kalle" och lösenord "felaktigtlösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning misslyckades. Kontrollera användarnamn och lösenord." visas.
2. Formulär för inloggning visas igen.

#### Testfall 2.4: Misslyckad inloggning med icke-existerande användarnamn

Se till att inloggning inte kan ske med ett icke-existerande användarnamn.

Input:

1. Ange användarnamn "kalle" (notera litet "k") och lösenord "bralösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning misslyckades. Kontrollera användarnamn och lösenord." visas.
2. Formulär för inloggning visas igen.

#### Testfall 2.5: Misslyckad inloggning med tomma fält för användarnamn och lösenord

Se till att inloggning inte kan ske med tomma fält för användarnamn och lösenord.

Input:

1. Lämna användarnamnsfältet och lösenordsfältet tomma.
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Fyll i det här fältet" visas. (Exakt text kan bero på webbläsare som används)
2. Formulär för inloggning visas igen.

#### Testfall 2.6: Inloggad i annat fönster

Se till att vi är inloggade i alla fönster och tabbar i samma webbläsare.

Input:

1. Genomför lyckad inloggning (Testfall 2.2).
2. Öppna en ny tabb i samma webbläsare och navigera till startsidan.

Output:

1. Användaren är fortfarande inloggad.
2. En knapp för att logga ut visas.
3. Inget formulär för inloggning visas.

#### Testfall 2.7: Inloggad efter uppdatering

Se till att vi är inloggade efter att ha uppdaterat sidan.

Input:

1. Genomför lyckad inloggning (Testfall 2.2).
2. Uppdatera sidan.

Output:

1. Sidan laddas om.
2. Användaren är fortfarande inloggad.
3. En knapp för att logga ut visas.
4. Inget formulär för inloggning visas.
5. Ingen feedback visas.

----

### Testfall för UC3: Logga ut en autentiserad användare

#### Testfall 3.1: Lyckad utloggning

Se till att en autentiserad användare kan logga ut framgångsrikt.

Förutsättningar:
1. Användaren är inloggad.

Input:

1. Tryck på "Logga ut"-knappen.

Output:

1. Användaren omdirigeras till startsidan med inloggningsformuläret.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

#### Testfall 3.2: Inloggad i annat fönster efter utloggning i ett fönster

Se till att användaren loggas ut från alla fönster och tabbar i samma webbläsare.

Förutsättningar:
1. Användaren är inloggad i flera fönster eller tabbar i samma webbläsare.

Input:

1. Logga ut från ett av fönstren eller tabbarna (Testfall 3.1).
2. Försök att använda applikationen i ett annat fönster eller tabb.

Output:

1. Användaren omdirigeras till startsidan med inloggningsformuläret i alla fönster och tabbar.
2. Formulär för inloggning visas med fält för användarnamn och lösenord i alla fönster och tabbar.

#### Testfall 3.3: Inloggad efter uppdatering av sidan

Se till att användaren inte är inloggad efter att ha uppdaterat sidan efter utloggning.

Förutsättningar:
1. Användaren har loggat ut (Testfall 3.1).

Input:

1. Uppdatera sidan.

Output:

1. Sidan laddas om.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

----

### Testfall för UC4: Skapa och hantera fantasylag

#### Testfall 4.1: Navigera till "MyTeam"

Se till att en autentiserad användare kan navigera till sidan "MyTeam".

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "MyTeam" från navigationsmenyn.

Output:
1. Sidan "MyTeam" visas.
2. Om användaren inte har ett lag, visas ett formulär för att ange lagets namn.
3. Om användaren redan har ett lag, visas lagets namn och en lista över lagets spelare.

#### Testfall 4.2: Skapa nytt fantasylag med korrekt namn och spelare

Se till att en användare kan skapa ett nytt fantasylag med korrekt namn och spelare.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har inget befintligt lag.

Input:
1. Ange lagets namn "MittFantastiskaLag".
2. Välj exakt 11 spelare, med korrekt antal per position.
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Laget sparades framgångsrikt!" visas.
2. Listan över lagets spelare uppdateras med de valda spelarna.

#### Testfall 4.3: Hantera befintligt fantasylag

Se till att en användare kan hantera ett befintligt fantasylag.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har redan ett lag.

Input:
1. Navigera till "MyTeam" från navigationsmenyn.
2. Ta bort och lägg till spelare för att uppnå exakt 11 spelare totalt.
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Laget sparades framgångsrikt!" visas.
2. Listan över lagets spelare uppdateras med de ändrade spelarna.

#### Testfall 4.4: Misslyckad laghantering med tomt lag

Se till att användaren inte kan spara ett lag utan spelare.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har inget lag.

Input:
1. Ange lagets namn "MittFantastiskaLag".
2. Välj inga spelare.
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Du måste välja exakt 11 spelare." visas.
2. Formulär för att välja spelare visas igen.

#### Testfall 4.5: Misslyckad laghantering med felaktigt antal spelare per position

Se till att användaren inte kan spara ett lag med felaktigt antal spelare per position.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har inget lag.

Input:
1. Ange lagets namn "MittFantastiskaLag".
2. Välj spelare med felaktigt antal per position (t.ex. 2 målvakter, 2 försvarare, 4 mittfältare, 3 anfallare).
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Felaktigt antal spelare per position." visas.
2. Formulär för att välja spelare visas igen.

#### Testfall 4.6: Misslyckad laghantering med tomt lagnamn

Se till att användaren inte kan spara ett lag utan lagnamn.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har inget lag.

Input:
1. Lämna fältet för lagnamn tomt.
2. Välj exakt 11 spelare med korrekt antal per position.
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Du måste ange ett lagnamn." visas.
2. Formulär för att ange lagnamn visas igen.

---

### Testfall för UC5: Ta bort och ersätta spelare från fantasylag

#### Testfall 5.1: Ta bort en spelare från fantasylag

Se till att en användare kan ta bort en spelare från sitt fantasylag.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett befintligt lag.

Input:
1. Navigera till "MyTeam" från navigationsmenyn.
2. Välj en spelare att ta bort.

Output:
1. Systemet tar bort spelaren temporärt och uppdaterar laguppställningen.

#### Testfall 5.2: Ersätta en borttagen spelare med en annan spelare från listan över tillgängliga spelare

Se till att en användare kan ersätta en borttagen spelare med en annan spelare.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett befintligt lag.
3. En spelare har tagits bort från laget (Testfall 5.1).

Input:
1. Välj en ersättningsspelare från listan över tillgängliga spelare.
2. Tryck på "Spara laget"-knappen.

Output:
1. Systemet lägger till ersättningsspelaren temporärt och uppdaterar laguppställningen.
2. Meddelande "Laget uppdaterades framgångsrikt!" visas.
3. Listan över lagets spelare uppdateras med den nya spelaren.

#### Testfall 5.3: Misslyckad borttagning eller ersättning av spelare som bryter mot laguppställningsregler

Se till att en användare inte kan ta bort eller ersätta en spelare om det bryter mot laguppställningsreglerna (t.ex. att försöka ta bort den enda målvakten och ersätta den med en försvarare).

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett lag med exakt en målvakt.

Input:
1. Ta bort den enda målvakten.
2. Försök att ersätta en målvakt med en försvarare.
3. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Du måste ha exakt 1 målvakt i ditt lag." visas.
2. Laguppställningen uppdateras inte.

#### Testfall 5.4: Misslyckad ersättning med en spelare som redan finns i laget

Se till att en användare inte kan lägga till en spelare som redan finns i laget.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett befintligt lag.

Input:
1. Försök att ersätta en spelare med en annan spelare som redan finns i laget.

Output:
1. Meddelande "Denna spelare finns redan i ditt lag." visas.
2. Laguppställningen uppdateras inte.

----

### Testfall för UC6: Spara fantasylag

#### Förutsättningar

Användaren är på "MyTeam" sidan och har gjort ändringar i sitt fantasylag. (UC4 eller UC5)

#### Huvudscenario

#### Testfall 6.1: Lyckad lagring av fantasylag

Se till att en användare kan spara sitt fantasylag när alla krav är uppfyllda.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett lag med exakt 11 spelare, med korrekt antal per position.

Input:
1. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Laget sparades framgångsrikt!" visas.
2. Listan över lagets spelare uppdateras om det behövs.

#### Alternativa scenarier

#### Testfall 6.2: Misslyckad lagring av fantasylag på grund av felaktigt antal spelare per position

Se till att användaren inte kan spara sitt fantasylag om det är fel antal spelare per position.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har gjort ändringar i sitt lag så att det innehåller fel antal spelare per position (ex. 2 målvakter).
3. "Spara laget"-knappen är aktiverad eftersom det finns exakt 11 spelare.

Input:
1. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Felaktigt antal spelare per position." visas.
2. Formulär för att välja spelare visas igen.

#### Testfall 6.3: Misslyckad lagring av fantasylag på grund av tomt lagnamn

Se till att användaren inte kan spara sitt fantasylag utan att ange ett lagnamn.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har gjort ändringar i sitt lag men inte angett ett lagnamn.
3. "Spara laget"-knappen är aktiverad eftersom det finns exakt 11 spelare.

Input:
1. Lämna fältet för lagnamn tomt.
2. Tryck på "Spara laget"-knappen.

Output:
1. Meddelande "Du måste ange ett lagnamn." visas.
2. Formulär för att ange lagnamn visas igen.

----

### Testfall för UC7: Visa lagets poäng och ligaställning

#### Förutsättningar

Användaren har ett sparat fantasylag. (UC4 och UC6)

#### Huvudscenario

#### Testfall 7.1: Navigera till "League Standings"

Se till att en autentiserad användare kan navigera till sidan "League Standings".

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "League Standings" från navigationsmenyn.

Output:
1. Sidan "League Standings" visas.
2. Totalpoängen  och ligaställningen för alla användares fantasylag visas.

#### Testfall 7.2: Visa totalpoäng för användarens fantasylag

Se till att systemet korrekt visar totalpoängen för användarens och andra användares fantasylag.

Förutsättningar:
1. Användaren är autentiserad.
2. Användaren har ett sparat fantasylag.

Input:
1. Navigera till "League Standings" från navigationsmenyn.

Output:
1. Totalpoängen för användarens fantasylag och alla andra användares fantasylag visas.

---

### Testfall för UC8: Visa resultat och spelschema

#### Huvudscenario

#### Testfall 8.1: Navigera till "Results and Fixtures"

Se till att en autentiserad användare kan navigera till sidan "Results and Fixtures".

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "Results and Fixtures" från navigationsmenyn.

Output:
1. Sidan "Results and Fixtures" visas.

#### Testfall 8.2: Visa de senaste resultaten och kommande matcher

Se till att systemet korrekt visar de senaste resultaten och kommande matcher för riktiga lag.

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "Results and Fixtures" från navigationsmenyn.

Output:
1. De senaste resultaten och kommande matcher visas.
2. Ligaställningen för de riktiga lagen visas.

#### Testfall 8.3: Välj ett lag för att se tidigare och kommande matcher

Se till att användaren kan välja ett lag och se alla tidigare och kommande matcher för det laget.

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "Results and Fixtures" från navigationsmenyn.
2. Välj ett lag från listan.

Output:
1. En lista med alla tidigare och kommande matcher för det valda laget visas.

#### Testfall 8.4: Klicka på resultat, matcher eller lag för att se mer information

Se till att användaren kan klicka på resultat, matcher eller lag för att se mer information på vastergotland.svenskfotboll.se.

Förutsättningar:
1. Användaren är autentiserad.

Input:
1. Navigera till "Results and Fixtures" från navigationsmenyn.
2. Klicka på ett resultat, en match eller ett lag.

Output:
1. Användaren omdirigeras till relevant sida på vastergotland.svenskfotboll.se för mer information.

----

### Testfall för UC9: Hantera poäng för spelare (Admin)

#### Förutsättningar

Användaren är autentiserad som administratör.

#### Huvudscenario

#### Testfall 9.1: Navigera till "Admin Dashboard"

Se till att en autentiserad administratör kan navigera till sidan "Admin Dashboard".

Förutsättningar:
1. Användaren är autentiserad som administratör.

Input:
1. Navigera till "Admin Dashboard" från navigationsmenyn.

Output:
1. Sidan "Admin Dashboard" visas.

#### Testfall 9.2: Visa de senaste matchresultaten med länkar

Se till att systemet korrekt visar de senaste matchresultaten med länkar till matchinformation på vastergotland.svenskfotboll.se.

Förutsättningar:
1. Användaren är autentiserad som administratör.

Input:
1. Navigera till "Admin Dashboard" från navigationsmenyn.

Output:
1. En lista med de senaste matchresultaten visas korrekt.
2. Varje matchresultat innehåller en länk till matchinformation på vastergotland.svenskfotboll.se.

#### Testfall 9.3: Välja en match och visa spelarinformation

Se till att en administratör kan välja en match och se spelarinformation och prestationer från matchen.

Förutsättningar:
1. Användaren är autentiserad som administratör.

Input:
1. Navigera till "Admin Dashboard" från navigationsmenyn.
2. Välj en match från listan.

Output:
1. Information från den valda matchen visas på vastergotland.svenskfotboll.se.

#### Testfall 9.4: Välja ett lag och visa spelarna

Se till att en administratör kan välja ett lag och se en lista över spelarna i det laget.

Förutsättningar:
1. Användaren är autentiserad som administratör.

Input:
1. Navigera till "Admin Dashboard" från navigationsmenyn.
2. Välj ett lag från listan över tillgängliga lag.

Output:
1. En lista över spelarna i det valda laget visas korrekt.

#### Testfall 9.5: Ange och spara poäng för spelare

Se till att en administratör kan ange och spara poäng för spelare.

Förutsättningar:
1. Användaren är autentiserad som administratör.
2. Administratören har valt ett lag och ser en lista över spelarna.

Input:
1. Ange poäng för spelare som har tjänat poäng.
2. Tryck på "Spara poäng"-knappen.

Output:
1. Meddelande "Poängen sparades framgångsrikt!" visas.
2. Systemet uppdaterar poängen för alla användares fantasylag som innehåller de uppdaterade spelarna.
