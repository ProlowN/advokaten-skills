# Underhåll

## inkomstdeklaration – varje år

Skatteverket publicerar materialet för nästa deklaration i januari–mars.

1. Hämta Skatteuträkningsbroschyren (SKV 425) för det nya inkomståret. Den innehåller en kopia av blanketten och årets nyheter.
2. Läs sidan "Innehållet i deklarationen" på skatteverket.se och jämför punkterna med förra årets blankett.
3. Skapa `skills/inkomstdeklaration/references/inkomstar-ÅÅÅÅ.md` från förra årets fil. Uppdatera punkter, datum, belopp och nyheter. Behåll förra årets fil för den som deklarerar sent eller ändrar en tidigare deklaration.
4. Kontrollera reglerna i områdesfilerna mot Skatteverkets sidor.
5. Testa i e-tjänsten när den öppnar (vanligtvis i mitten av mars).

## Kända ändringar för inkomstår 2026 (deklarationen 2027)

Enligt Skatteverkets sidor i oktober 2026. Kontrollera igen innan årsfilen skrivs.

- Resor till och från arbetet: beloppsgränsen höjs från 11 000 till 15 000 kronor.
- Ränteutgifter för lån utan säkerhet: inget avdrag alls (punkt 8.8 försvinner troligen).
- Traktamente i Sverige: hel dag 300 kr, halv dag 150 kr, natt 150 kr, efter tre månader 210 kr, avdrag efter tre månader utan traktamente 90 kr. Logi utan kvitto 150 kr per natt.
- Tillfälligt arbete: måltider första månaden 150 kr per dag, logi utan kvitto 150 kr per natt.
- Dubbel bosättning: måltider första månaden 90 kr per dag.
- Kostförmån lunch eller middag: 124 kr.
- Direktavdrag för arbetsredskap: högst 29 600 kr.
- Pensionssparande utan pensionsrätt: högst 592 000 kr.
- God man, kostnadsersättning utan underlag: högst 1 184 kr.
- Deklarationsplikt: inkomst 25 042 kr eller mer.
- Förmånsbil som är laddhybrid: från 1 juli 2026 kan avdrag för tjänsteresor medges även om arbetsgivaren tillhandahåller laddning vid arbetsplatsen.

Källor: Skatteverkets sidor om resor till och från arbetet, traktamente, avdragslexikon (A, D, P, R, T), kostnadsersättning och sälja tjänster.

## kryptoskatt – varje år

Belopp, datum och blankettens år står i `skills/kryptoskatt/references/inkomstar-ÅÅÅÅ.md`. Månadskontroll och logg står i `skills/kryptoskatt/references/UNDERHALL.md`. Reglerna i de andra filerna ändras när Skatteverket ändrar sin vägledning, inte bara vid årsskiftet.

1. Skapa `skills/kryptoskatt/references/inkomstar-ÅÅÅÅ.md` från förra årets fil. Hämta datum från sidan Datum för deklarationen. Behåll förra årets fil.
2. Ladda ner bilaga K4 (SKV 2104) för det nya inkomståret. Jämför avsnitt D med `references/k4-avsnitt-d.md`: rubrik, kolumner, antal rader, hela kronor, och att summa vinst går till punkt 7.5 och hela summa förlust till punkt 8.4. Skriv blankettens märkning, till exempel SKV 2104 28 sv web 01, i årsfilen.
3. Läs sidan Kryptovalutor. Kontrollera listan över händelser, genomsnittsmetoden, att schablonmetoden fortfarande inte får användas, förenklad redovisning och exemplen. Kontrollera rättslig vägledning, Särskilt om kryptotillgångar, särskilt avsnittet om transaktionsavgifter.
4. Kontrollera Belopp och procent för året: 30 procent på överskott av kapital, 70 procent av förlusten, skattereduktion vid underskott och avdraget för ränteutgifter utan säkerhet.
5. Läs frågorna om FTX, Celsius och Mt. Gox på kryptosidan. Uppdatera årsfilen om det finns nya datum, kurser eller belopp.
6. Jämför sista dagen på kryptosidan med sidan Datum för deklarationen. I oktober 2026 stod 2 maj på kryptosidan och 4 maj på datumssidan. Använd datumssidan.
7. Kontrolluppgift KU94: den första rapporteringen avser kalenderåret 2026 och ska lämnas senast 1 april 2027. Inför deklarationen 2027: ta reda på om uppgifterna syns för privatpersonen och hur de förhåller sig till K4. Kontrolluppgiften är sammanlagda transaktioner, inte en färdig kapitalvinst. Användaren ska fortfarande kunna visa omkostnadsbeloppet.

## bouppteckning – minst två gånger om året

Det som ändras oftast står i `skills/bouppteckning/references/aktuellt-2026.md`.

1. Läs Skatteverkets sida Bouppteckning och blankettsidan för SKV 4600. Har e-tjänsten för digital inlämning lanserats (enligt Skatteverket tidigast 2027)? Lägg då till den i arbetsgången.
2. Har blanketten SKV 4600, Tilläggsbouppteckning (SKV 4578) eller broschyren SKV 461 fått en ny utgåva? Uppdatera `references/blankett-skv-4600.md` efter rubrikerna i den nya utgåvan och ta bort undantagen för de gamla begreppen.
3. Kontrollera adressen, kötiden och listan över vanliga missar.
4. Kontrollera 20 kap. ärvdabalken på riksdagen.se mot lagrummen i skillen. Döp om filen när den gås igenom, till exempel till `aktuellt-2027.md`, och uppdatera hänvisningarna.

## reklamation – varje år

Belopp och avgifter står i `skills/reklamation/references/belopp-ÅÅÅÅ.md`.

1. Prisbasbeloppet för nästa år beslutas på hösten. Skapa en ny årsfil med prisbasbeloppet, gränsen för förenklat tvistemål (hälften av prisbasbeloppet), domstolsavgifterna och Kronofogdens avgift. Behåll förra årets fil.
2. Kontrollera ARN:s avgift och värdegränser i förordningen (2015:739) och på arn.se.
3. Konsumentkreditlagen (2026:1011) gäller från 20 november 2026. Kreditavtal som ingicks före det datumet följer fortfarande lagen (2010:1846). Kontrollera att `references/andra-vagar.md` skiljer på avtal före och från det datumet.
4. Kontrollera Konsumentverkets och ARN:s sidor som skillen hänvisar till. Sidor flyttar ibland.

### Kontroll 2 januari 2027

- Ny årsfil `belopp-2027.md`. Prisbasbelopp 59 600 kr enligt förordningen (2026:1779). Förenklat tvistemål högst 29 800 kr. Levande djur: mer än 5 960 kr.
- ARN:s avgift 150 kr och värdegränserna från 1 augusti 2025 var oförändrade. Domstolsavgifterna 900 kr och 2 800 kr, tilläggsavgifterna 600 kr och 2 500 kr, och Kronofogdens avgift 300 kr var oförändrade. Domstol.se angav småmålsgränsen 29 800 kr för 2027.
- `belopp-2026.md` ligger kvar. Skillen väljer årsfil efter när anmälan eller talan görs, och efter köpåret för levande djur.

## andrahandsuthyrning – varje år och när praxis kommer

Belopp och datum står i `skills/andrahandsuthyrning/references/belopp-ÅÅÅÅ.md`.

1. Prisbasbeloppet för nästa år: räkna om taket för avgiften för andrahandsupplåtelse (10 % av prisbasbeloppet). Skapa en ny årsfil och uppdatera hänvisningarna. Behåll förra årets fil för uthyrning och deklaration som gäller det året.
2. Kontrollera Skatteverkets sida Hyra ut privatbostad: schablonavdraget, avdragen per typ av bostad och momsgränsen. Skatt på ett inkomstår räknas med det årets årsfil, även när deklarationen lämnas året efter.
3. Läs domstol.se:s sidor om privatuthyrning och bostadsrätt. I oktober 2026 och den 2 januari 2027 beskrev flera av dem fortfarande lagen (2012:978). När de är uppdaterade: hänvisa till dem i stället för till propositionen där det går, och ta bort varningarna.
4. Följ hyresnämndernas och Svea hovrätts beslut om vad som är en väsentligt högre hyra enligt privatuthyrningslagen och om tidigare andrahandsupplåtelser i bostadsrätt. Lägg till vägledningen i `references/hyra.md` och `references/bostadsratt.md`.
5. Införs regler om deposition: uppdatera `references/kontrakt.md` och `references/andrahandshyresgast.md`.

### Kontroll 2 januari 2027

- Ny årsfil `belopp-2027.md`. Prisbasbelopp 59 600 kr. Högsta avgift för andrahandsupplåtelse 5 960 kr per år, 496,67 kr per kalendermånad.
- Schablonavdraget 40 000 kr, avdraget 20 % och skatten 30 % var oförändrade. Momsgränsen 120 000 kr stod kvar i 18 kap. 4 § mervärdesskattelagen och på Skatteverkets sida.
- Inkomstår 2026 deklareras 2027. Sista dag utan anstånd 3 maj 2027. `belopp-2026.md` ligger kvar för det.
- Datum för deklarationen av inkomståret 2027 var inte publicerade.
- Domstol.se: Hyra ut bostadsrätt i andra hand (uppdaterad 21 mars 2023) och Hyra ut egen bostad – privatuthyrningslagen (uppdaterad 25 april 2023) beskrev fortfarande den gamla lagen. Översiktssidan säger att övriga sidor uppdateras från början av 2027.
- Ingen ny vägledning från hyresnämnd eller Svea hovrätt om väsentligt högre hyra enligt privatuthyrningslagen lades in. Inga nya regler om deposition var införda. Propositionen 2025/26:187 säger att utredningens förslag om deposition bereds vidare.
