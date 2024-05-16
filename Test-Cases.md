Här kommer fokus vara på manuella testfall för de delar som är implementerade (UC1, UC2, UC3, UC4, UC5, UC6, UC7 & UC8).

## Manuell testning

| Test | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 | UC7 | UC8 | UC9 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|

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


