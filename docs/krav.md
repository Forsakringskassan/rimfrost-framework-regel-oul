# Krav — rimfrost-framework-regel-oul

Detta ramverk tillhandahåller OUL-uppgiftshantering, prenumeration på OUL-statusnotifieringar
samt persistens av den korrelation som krävs för att avsluta en regelkörning i ett separat
anrop från det som startade den.

Kraven här beskriver endast det som är implementerat i detta ramverk. Ärvda krav från
underliggande ramverk upprepas inte.

## 1. Funktionella krav

### FROUL-FR-01 — OUL-uppgiftshantering

- **FROUL-FR-01.1** Ramverket ska tillhandahålla en operation för att skapa en OUL-uppgift via
  OUL-tjänsten (`createOperativUppgift`).
- **FROUL-FR-01.2** Den skapade OUL-uppgiften ska innehålla regelns namn, beskrivning,
  affärslogiktyp och roll.
- **FROUL-FR-01.3** Den skapade OUL-uppgiften ska innehålla URL till regelns REST-gränssnitt för
  användning av handläggarportalen.
- **FROUL-FR-01.4** Den skapade OUL-uppgiften ska innehålla CloudEvent-attributen från den
  inkommande regelförfrågan, för att möjliggöra korrelation.
- **FROUL-FR-01.5** Den skapade OUL-uppgiften ska ange ett reply-subtopic som OUL använder för
  statusnotifieringar till ramverket.
- **FROUL-FR-01.6** Ramverket ska efter skapandet lagra uppgiftens metadata (uppgifts-ID, OUL:s
  uppgifts-ID) persistent via `RegelCommonData`.
- **FROUL-FR-01.7** Ramverket ska efter skapandet uppdatera handläggningsärendet med
  uppgiftsreferens och uppgiftsspecifikation.
- **FROUL-FR-01.8** Ramverket ska inte inkludera individer i OUL-skapandeförfrågan. OUL hämtar
  individinformation internt vid behov via det `handlaggningId` som uppgiften är knuten till.
- **FROUL-FR-01.9** Ramverket ska tillhandahålla en operation för att avsluta en OUL-uppgift
  (`tryEndOperativUppgift`) med angiven orsak. Operationen ska vara best-effort — fel vid
  avslutning ska loggas men inte kastas vidare.
- **FROUL-FR-01.10** Ramverket ska tillhandahålla en operation för att avsluta en OUL-uppgift
  (`endOperativUppgift`) med angiven orsak. Till skillnad från `tryEndOperativUppgift` ska fel
  vid avslutning kastas vidare som exception, så att anroparen kan hantera felet.
- **FROUL-FR-01.11** Ramverket ska tillhandahålla en operation (`getCorrelationData`) för att
  läsa samtliga lagrade korrelationsdata för en given handläggning som ett samlat värde.
  Operationen returnerar `null` om någon av de tre korrelationsraderna saknas.
- **FROUL-FR-01.12** Ramverket ska tillhandahålla en operation för att ta bort
  tilldelningen av en OUL-uppgift (`tryUnassignOperativUppgift`). Operationen ska vara
  best-effort — fel vid avplockning ska loggas men inte kastas vidare.
- **FROUL-FR-01.13** Ramverket ska tillhandahålla en operation för att ta bort
  tilldelningen av en OUL-uppgift (`unassignOperativUppgift`). Till skillnad från
  `tryUnassignOperativUppgift` ska fel kastas vidare som exception, så att anroparen
  kan hantera felet.
- **FROUL-FR-01.14** Fel som uppstår vid skapande av ny uppgift via OUL-tjänsten (`createOperativUppgift`) ska kastas 
  vidare som exception så att den som anropat OUL-tjänsten kan hantera felet.
- **FROUL-FR-01.15** Ramverket ska tillhandahålla en operation (`updateUppgift`) för att
  uppdatera en uppgifts tillstånd och synkronisera det till handläggningstjänsten. Operationen
  ska lagra den uppdaterade uppgiften i `RegelCommonData` och spegla förändringen via ett
  handläggnings-PUT, utan att konsumenten behöver interagera med lagring eller
  handläggningstjänst direkt.
- **FROUL-FR-01.16** Ramverket ska tillhandahålla en operation (`getOulUppgiftUtforare`) för att
  hämta identiteten på den individ som är tilldelad till en OUL-uppgift. Om uppgiften är tilldelad till någon
  så ska metoden returnera en `Optional` innehållande identiteten, och annars så ska metoden returnera en tom
  `Optional`. Om fel uppstår vid läsning av identiteten så ska felet kastas vidare som exception så att den som 
  anropat tjänsten kan hantera felet.

### FROUL-FR-02 — Hantering av OUL-statusnotifieringar

- **FROUL-FR-02.1** Ramverket ska prenumerera på OUL:s statusnotifieringar via Kafka.
- **FROUL-FR-02.2** Vid statusnotifiering ska ramverket uppdatera uppgiftens version, status,
  utförar-ID och planerad tidsstämpel i den lagrade uppgiften.
- **FROUL-FR-02.3** Ramverket ska synkronisera uppdaterad uppgiftsstatus till handläggningstjänsten.
- **FROUL-FR-02.4** Statusuppdatering ska ske utan att handläggningsärendets egen version
  inkrementeras.
- **FROUL-FR-02.5** Om en OUL-statusnotifiering tas emot för en handläggning utan lagrad
  `RegelCommonData` ska ramverket ignorera notifieringen utan att avsluta uppgiften eller
  skicka ett felmeddelande.
- **FROUL-FR-02.6** En statusnotifiering med `utforarId` satt till `null` ska tolkas som en
  unassign. Ramverket ska lagra `null` som utförar-ID utan att kasta fel.

### FROUL-FR-03 — Persistens av korrelationstillstånd

- **FROUL-FR-03.1** Ramverket ska lagra CloudEvent-attributen från den inkommande regelförfrågan
  persistent för korrelation under hela regelkörningens livscykel.
- **FROUL-FR-03.4** Ramverket ska lagra `RegelCommonData` (uppgifts-ID, OUL:s uppgifts-ID och
  `handlaggningInstanceBaseUrl` från inkommande regelförfrågan) persistent per handläggning.
- **FROUL-FR-03.5** Ramverket ska tillhandahålla en operation för att rensa samtliga lagrade
  korrelationsdata, processroutingdata och uppgiftsmetadata efter avslutad regelkörning.
- **FROUL-FR-03.6** Rensningsoperationerna ska genomföras med bästa möjliga ansträngning —
  fel i enskilda rensningar ska inte hindra övriga rensningar.

### FROUL-FR-04 — Hantering av cancelled-event via Kafka

- **FROUL-FR-04.1** Ramverket ska prenumerera på ett dedikerat Kafka-topic för cancelled-event
  (t.ex. BPMN-timeout), konfigurerat via `kafka.cancelled.topic`. Varje meddelande behandlas som
  att det berörda regelflödet inte kommer att slutföras normalt.
- **FROUL-FR-04.2** Cancelled-event ska följa det befintliga CloudEvent-envelope och innehålla
  de CloudEvent-attribut som krävs för att identifiera den berörda regelinstansen via lagrad
  korrelationsdata.
- **FROUL-FR-04.3** Vid mottagning av en cancelled-event ska ramverket, om ett uppgifts-ID finns
  i lagrad korrelationsdata, försöka avsluta den tillhörande OUL-uppgiften med en angiven
  orsak. Operationen ska vara best-effort — fel ska loggas men inte hindra efterföljande
  städning.
- **FROUL-FR-04.4** Vid mottagning av en cancelled-event ska ramverket rensa samtliga lagrade
  korrelationsdata, processroutingdata och uppgiftsmetadata för den berörda regelinstansen,
  analogt med FROUL-FR-03.5.
- **FROUL-FR-04.5** Ramverket ska tillhandahålla ett gränssnitt (`RegelOulCancelledHandler`) som
  regelimplementationer kan implementera för att utföra regelspecifik städning. Ramverket ska
  anropa detta gränssnitt före sin inbyggda städning (FR-04.3–04.4).
- **FROUL-FR-04.6** Fel i den regelspecifika städningen (FR-04.5) ska vara best-effort — de
  ska loggas men inte hindra den inbyggda städningen från att köras.
- **FROUL-FR-04.7** Om en cancelled-event tas emot för en handläggning utan lagrad
  korrelationsdata ska ramverket ignorera eventet utan att skicka felmeddelande, analogt med
  FROUL-FR-02.5.

### FROUL-FR-05 — Aktivitet och processvy-länk till OUL

- **FROUL-FR-05.1** `OulUppgiftSpec` ska kunna bära `processvyUrl`. `processvyUrl` är valfri.
  `aktivitetId` förblir obligatorisk i `OulUppgiftSpec`, eftersom den kommer från regelanropet
  (där den är obligatorisk) och behövs för uppgiften i handläggningen.
- **FROUL-FR-05.2** När uppgiften skapas ska `aktivitetId` och `processvyUrl` skickas till OUL som
  `process_info.aktivitet_id` och `process_info.processvy_url`, när de finns. En uppgift utan
  `processvyUrl` skapas som vanligt.
- **FROUL-FR-05.3** *(ej testbar — designkrav)* `processvyUrl` ska inte sparas i regelns egen
  databas (`RegelCommonData`). Ingen databasmigrering behövs.

---

## 2. Persistenskrav

### FROUL-PR-01 — Tabeller och namngivning

- **FROUL-PR-01.1** Ramverket kräver tre tabeller i databasen med konfigurerbart prefix:
  `{prefix}_common_data`, `{prefix}_cloud_event_data` och `{prefix}_process_topic_info`.
  Tabellerna skapas av den konsumerande tjänsten via dess egna Flyway-migrationer.
- **FROUL-PR-01.2** Tabellprefixet ska vara konfigurerbart och unikt per regelimplementation
  för att möjliggöra deployment av flera regler i samma databas.
- **FROUL-PR-01.3** Ramverket ska rejecta uppstart om tabellprefixet inte är konfigurerat.

---

## 3. Icke-funktionella krav

### FROUL-NFR-01 — Tillförlitlighet

- **FROUL-NFR-01.1** Optimistisk låsning ska förhindra att samtida anrop mot samma
  handläggningsärende skriver över varandra.

### FROUL-NFR-02 — Observerbarhet

- **FROUL-NFR-02.1** Alla fel i integrationer mot OUL och handläggningstjänsten ska loggas med
  tillräcklig information för felsökning.
- **FROUL-NFR-02.2** Misslyckade rensningsoperationer ska loggas samlat utan att hindra andra
  operationer.
