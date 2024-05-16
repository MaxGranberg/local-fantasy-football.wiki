Här kommer fokus vara på manuella testfall för de delar som är implementerade (UC1, UC2, UC3, UC4, UC5, UC6, UC7 & UC8).

## Manuell testning

| Test | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 | UC7 | UC8 | UC9 |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|

----


### Testfall för UC1: Autentisera användare

#### Testfall 1.1: Navigera till inloggningssidan

Navigering till inloggningssidan, sidan visas korrekt.

Input:

1. Navigera till startsidan av applikationen.

Output:

1. Header med applikationens namn visas.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

#### Testfall 1.2: Lyckad inloggning med korrekt användarnamn och lösenord

Se till att inloggning kan ske med korrekt användarnamn och lösenord.

Input:

1. Ange användarnamn "Kalle" och lösenord "bralösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning lyckades!" visas.
2. Användaren omdirigeras till huvudsidan och möts av ett välkomstmeddelande.
3. En knapp för att logga ut visas uppe i höra hörnet.

#### Testfall 1.3: Misslyckad inloggning med felaktigt lösenord men existerande användarnamn

Se till att inloggning inte kan ske utan korrekt lösenord.

Input:

1. Ange användarnamn "Kalle" och lösenord "felaktigtlösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning misslyckades. Kontrollera användarnamn och lösenord." visas.
2. Formulär för inloggning visas igen.

#### Testfall 1.4: Misslyckad inloggning med icke-existerande användarnamn

Se till att inloggning inte kan ske med ett icke-existerande användarnamn.

Input:

1. Ange användarnamn "kalle" (notera litet "k") och lösenord "bralösenord".
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Inloggning misslyckades. Kontrollera användarnamn och lösenord." visas.
2. Formulär för inloggning visas igen.

#### Testfall 1.5: Misslyckad inloggning med tomma fält för användarnamn och lösenord

Se till att inloggning inte kan ske med tomma fält för användarnamn och lösenord.

Input:

1. Lämna användarnamnsfältet och lösenordsfältet tomma.
2. Tryck på "Logga in"-knappen.

Output:

1. Meddelande "Fyll i det här fältet" visas. (Exakt text kan bero på webbläsare som används)
2. Formulär för inloggning visas igen.

#### Testfall 1.6: Inloggad i annat fönster

Se till att vi är inloggade i alla fönster och tabbar i samma webbläsare.

Input:

1. Genomför lyckad inloggning (Testfall 1.2).
2. Öppna en ny tabb i samma webbläsare och navigera till startsidan.

Output:

1. Användaren är fortfarande inloggad.
2. En knapp för att logga ut visas.
3. Inget formulär för inloggning visas.

#### Testfall 1.7: Inloggad efter uppdatering

Se till att vi är inloggade efter att ha uppdaterat sidan.

Input:

1. Genomför lyckad inloggning (Testfall 1.2).
2. Uppdatera sidan.

Output:

1. Sidan laddas om.
2. Användaren är fortfarande inloggad.
3. En knapp för att logga ut visas.
4. Inget formulär för inloggning visas.
5. Ingen feedback visas.

----

### Testfall för UC2: Logga ut en autentiserad användare

#### Testfall 2.1: Lyckad utloggning

Se till att en autentiserad användare kan logga ut framgångsrikt.

Förutsättningar:
1. Användaren är inloggad.

Input:

1. Tryck på "Logga ut"-knappen.

Output:

1. Användaren omdirigeras till startsidan med inloggningsformuläret.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

#### Testfall 2.2: Inloggad i annat fönster efter utloggning i ett fönster

Se till att användaren loggas ut från alla fönster och tabbar i samma webbläsare.

Förutsättningar:
1. Användaren är inloggad i flera fönster eller tabbar i samma webbläsare.

Input:

1. Logga ut från ett av fönstren eller tabbarna (Testfall 2.1).
2. Försök att använda applikationen i ett annat fönster eller tabb.

Output:

1. Användaren omdirigeras till startsidan med inloggningsformuläret i alla fönster och tabbar.
2. Formulär för inloggning visas med fält för användarnamn och lösenord i alla fönster och tabbar.

#### Testfall 2.3: Inloggad efter uppdatering av sidan

Se till att användaren inte är inloggad efter att ha uppdaterat sidan efter utloggning.

Förutsättningar:
1. Användaren har loggat ut (Testfall 2.1).

Input:

1. Uppdatera sidan.

Output:

1. Sidan laddas om.
2. Formulär för inloggning visas med fält för användarnamn och lösenord.

