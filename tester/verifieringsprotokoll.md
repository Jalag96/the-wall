
# Verifieringsprotokoll – The Wall

**Projekt:** The Wall  
**Namespace:** student-jacob-lagstrom-lerniastudent-se  
**Repository:** https://github.com/Jalag96/the-wall  
**Senast uppdaterad:** 2026-11-28

## 1. Syfte

Detta dokument sammanfattar verifieringen av projektets funktionella krav (A–H) och tester (V1–V11).

Syftet är att ge en överblick över vilka delar av applikationen som har testats och verifierats. Detaljerade testresultat, kommandon och terminalutskrifter finns sparade i respektive bevismapp under tester/bevis/.

Status anges som:

- **Prövad** – testet har genomförts med förväntat resultat.
- **Underkänd** – testet har inte uppnått förväntat resultat.
- **Ej testad** – testet har inte genomförts.

---

## 2. Sammanfattning av funktionella krav

| Krav | Område | Status |
|---|---|---|
| A | Container image och reproducerbar deployment | Prövad |
| B | Route, TLS och nätverksisolering | Prövad |
| C | Konfiguration, secrets och säkerhet | Prövad |
| D | Persistent storage och databas | Prövad |
| E | Probes, resurser och autoskalning | Prövad |
| F | Versionshantering, rollout och rollback | Prövad |
| G | Incidenthantering | Prövad |
| H | Runbook och återskapande av miljön | Prövad |

---

## 3. Sammanfattning av verifieringstester

| Test | Område | Status |
|---|---|---|
| V1 | Bygge och uppstart | Prövad |
| V2 | Containerkonfiguration | Prövad |
| V3 | Databas och persistens | Prövad |
| V4 | Nätverk och kommunikation | Prövad |
| V5 | Säkerhet och behörigheter | Prövad |
| V6 | Probes och resurshantering | Prövad |
| V7 | Autoskalning | Prövad |
| V8 | Belastningstest | Prövad |
| V9 | Felsökning och återställning | Prövad |
| V10 | Persistens efter omstart och återskapande | Prövad |
| V11 | Backup och fullständig databasåterställning | Prövad |

---

## 4. Kompletterande information om verifieringen

### 4.1 Route, TLS och nätverksisolering

Applikationen har verifierats via HTTPS. HTTP-trafik omdirigeras till HTTPS.

NetworkPolicy har verifierats genom tester av tillåten och blockerad trafik till databasen.

### 4.2 Databas och persistent lagring

Databasens funktion och persistens har verifierats. Sparade meddelanden finns kvar efter att databaspodden ersatts och applikationens resurser återskapats med den befintliga PVC:n.

### 4.3 Probes och autoskalning

Applikationens startup-, readiness- och liveness-probes har verifierats. Resursförfrågningar, resursbegränsningar och HPA har testats.

### 4.4 Felsökning och återställning

Felsökningsmoment och rollback har genomförts. Miljön har även återskapats med en ny tom persistent volym.

### 4.5 Backup och databasåterställning

En fullständig PostgreSQL-backup har skapats med pg_dump genom projektets backupskript.

Backupen har importerats till en separat tom testdatabas med psql. Tabellstrukturen och 13 befintliga meddelanden återställdes. Ett nytt meddelande kunde därefter skapas med automatiskt tilldelat ID 14, vilket verifierade att ID-sekvensen fungerade efter återställningen.

---

## 5. Bevis och dokumentation

Detaljerade testresultat och tillhörande terminalutskrifter finns i projektets beviskatalog:

tester/bevis/

Ytterligare dokumentation finns i:

- README.md – projektöversikt, installation och användning.
- drift/runbook.md – driftsättning, underhåll, felsökning och återställning.
- manifests/ – Kubernetes- och OpenShift-manifest.
- scripts/ – automatiserade skript för driftsättning, backup, belastningstest och borttagning.

---

## 6. Slutsats

Samtliga funktionella krav A–H och verifieringstester V1–V11 har genomförts med godkänt resultat.

Verifieringen visar att The Wall kan byggas, driftsättas, användas, felsökas och återskapas i OKD-miljön. Databasens persistens samt backup och fullständig återställning har också verifierats.

Projektets dokumentation och sparade testbevis ger underlag för att förstå, driftsätta och underhålla lösningen.

