## The Wall – OpenShift

The Wall är en Flask-applikation som använder PostgreSQL för att lagra meddelanden.

## Förberedelser

Innan installationen behöver du tillgång till OpenShift-projektet, oc CLI och en fungerande StorageClass för databasens lagring.
Podman eller Docker behövs om webbimagen ska byggas och publiceras på nytt.

## Applikationens filer

Följande filer finns i katalogen app/:
- app.py – Flask-applikationens kod, inklusive databasanslutningar och routes.
- Containerfile – beskriver hur containerimagen byggs.
- requirements.txt – innehåller applikationens Python-beroenden.
- start.sh – initierar databasen och startar Gunicorn.

## 1. Projektinformation

- OpenShift-projekt: student-jacob-lagstrom-lerniastudent-se
- Repository: https://github.com/Jalag96/the-wall
- Upstream: https://github.com/jonasbjork/the-wall
- Webbimage: docker.io/jalag004/the-wall:v2
- Databasimage: quay.io/kurs/postgresql:16

## 2. Förutsättningar

För att installera applikationen behövs:
- Tillgång till OpenShift-projektet och behörighet att använda projektet.
- oc CLI installerat.
- En aktiv inloggning till OpenShift.
- En fungerande StorageClass för databasens lagring.
- Podman eller Docker om webbimagen ska byggas på nytt.

## 3. Konfiguration

Databasens inställningar finns i manifests/wall-configmap.yaml.

Databasens användarnamn och lösenord lagras i en Secret. Logga först in på OpenShift och välj rätt projekt:
oc project "ditt-project"


Skapa sedan Secret innan installationen:
oc create secret generic wall-secret \
  --from-literal=DB_USER=walluser \
  --from-literal=DB_PASSWORD='DITT_LÖSENORD' \
  --dry-run=client -o yaml | oc apply -f -

Ersätt DITT_LÖSENORD med ett eget lösenord. Samma databasuppgifter måste användas vid konfigureringen av PostgreSQL.
Om Secret redan finns uppdateras den med de nya värdena. 
Publicera aldrig lösenordet i Git eller i projektets dokumentation.
Se till att lösenordet inte skrivs ut eller delas i dokumentation.

## 4. Bygg containerimagen

Gå till app-katalogen:
cd ~/the-wall/app

Bygg och publicera imagen:
podman build -t docker.io/jalag004/the-wall:v2 -f Containerfile .
podman login docker.io
podman push docker.io/jalag004/the-wall:v2 (*Skapa gärna en ny tagg, ex v3*)


Gå tillbaka till projektets rotkatalog:
cd ~/the-wall


## 5. Installera The Wall

Kontrollera att du står i projektets rotkatalog.

Gör installationsskriptet körbart:
chmod +x scripts/deploy.sh

Starta installationen:
./scripts/deploy.sh

Skriptet skapar eller uppdaterar applikationens resurser. Om databasens PVC saknas skapas en ny tom volym. Finns den redan används den befintliga volymen.

## 6. Kontrollera installationen

Kontrollera att applikationens resurser har startat:
oc get pods
oc get deployments
oc get services
oc get routes
oc get pvc
oc get hpa

Applikationens adress visas med:
oc get route wall

Öppna adressen via HTTPS för att kontrollera att webbapplikationen fungerar eller använd curl:
curl -i https://DIN-ROUTE/

Kontrollera även applikationens health-endpoint: curl -i https://DIN-ROUTE/health
Ett fungerande svar ska ge HTTP 200 OK.

## 7. Backup

Skapa en databasbackup med:

./scripts/backup-db.sh

Backupfilerna sparas lokalt i katalogen backups/.

Backupfilerna skyddas inte automatiskt om den lokala maskinen eller katalogen går förlorad. Kopiera därför backupfilerna till en separat och säker lagringsplats.

## 7.1. Återställa en backupdatabas

Om databasen behöver återställas kan en tidigare SQL-backup importeras med PostgreSQL-kommandot psql.

Återställningen omfattar hela databasen, inklusive tabellstruktur, meddelanden och ID-sekvens. Måldatabasen måste finnas och vara tom innan importen genomförs.

### Steg 1 – Gå till backupkatalogen

cd ~/the-wall/backups

### Steg 2 – Kontrollera tillgängliga backupfiler

ls -lh

Välj den backupfil du vill återställa.

### Steg 3 – Importera backupen

Ersätt BACKUPFIL.sql med namnet på backupfilen:

oc exec -i deployment/wall-db -- \
  psql -v ON_ERROR_STOP=1 -U walluser -d walldb < BACKUPFIL.sql

Kommandot skickar SQL-backupen till PostgreSQL och avbryter importen om ett SQL-fel uppstår.

### Steg 4 – Verifiera återställningen

Kontrollera att tabellen finns:

oc exec deployment/wall-db -- \
  psql -U walluser -d walldb -c '\dt'

Kontrollera antalet återställda meddelanden:

oc exec deployment/wall-db -- \
  psql -U walluser -d walldb -c 'SELECT COUNT(*) FROM messages;'

Skapa även ett nytt testmeddelande och kontrollera att PostgreSQL automatiskt tilldelar nästa ID.

  Observera:
- Måldatabasen ska vara tom och sakna befintliga tabeller innan importen.
- Kontrollera alltid att du väljer rätt backupfil och måldatabas.
- Importera inte backupen ovanpå befintliga tabeller.
- ID-sekvensen återställs från SQL-backupen. Manuell synkronisering med `setval()` ska normalt inte behövas.
- Backupfiler ska förvaras på en separat och säker plats.

## 7.2. Byta databaslösenord

Om databasens lösenord ska bytas behöver det uppdateras på två ställen: i Kubernetes Secret och i PostgreSQL.

1. Uppdatera Secret:

oc create secret generic wall-secret \
--from-literal=DB_USER=walluser \
--from-literal=DB_PASSWORD='LÖSENORD' \
--dry-run=client -o yaml | oc apply -f -


Detta uppdaterar lösenordet i wall-secret. Webbapplikationen använder värdet för att ansluta till databasen.

2. Ändra lösenordet i PostgreSQL:

Öppna en shell-session i databaspodden:
oc exec -it deployment/wall-db -- bash

Anslut till PostgreSQL med miljövariablerna:
psql -U "$POSTGRESQL_USER" -d "$POSTGRESQL_DATABASE"

Alternativt kan användarnamn och databas anges direkt:
psql -U walluser -d walldb

När du är inne i PostgreSQL kör du:
ALTER ROLE walluser WITH PASSWORD 'LÖSENORD';

Använd samma lösenord som du angav i Secret.

3. Starta om webbapplikationen:

Avsluta PostgreSQL-sessionen och shell-sessionen. Kör sedan:
oc rollout restart deployment/wall-web

Detta gör att de nya webb-Poddarna läser in de uppdaterade Secret-värdena vid start.

Verifiera att applikationen fungerar efter lösenordsbytet genom att testa webbapplikationen och kontrollera att ett nytt meddelande kan sparas.

Hur fungerar det?
- Kubernetes Secret lagrar lösenordet som webbapplikationen använder.
- PostgreSQL har sitt eget lösenord för databasanvändaren.
- Båda måste ha samma lösenord för att anslutningen ska fungera.
- När webbapplikationen startas om läser de nya Podarna in de uppdaterade Secret-värdena.

## 8. Ta bort installationen

Kör:./scripts/remove-deploy.sh

Skriptet skapar först en databasbackup och tar sedan bort applikationens resurser, inklusive PVC:n.

Observera! När PVC:n tas bort försvinner även databasens lagrade data. StorageClass gp3-csi använder reclaimPolicy: Delete.

Om du vill starta med en helt ny databas behöver en ny PVC skapas. Kontrollera även om wall-secret finns kvar innan du kör installationen igen:
oc get secret wall-secret

Om Secret saknas behöver den skapas igen enligt avsnitt 3.

Därefter kan installationen startas på nytt:
./scripts/deploy.sh

En ny PVC innebär en tom databas. Läs avsnitt 7.1 och 7.2 för att förstå hur sparade meddelanden kan återställas från en tidigare backup.

## 9. Manifest

Alla manifestfiler finns i katalogen manifests/:
- wall-configmap.yaml – databasinställningar.
- wall-secret.yaml – lokala databasuppgifter, ska inte publiceras.
- wall-pvc.yaml – databaslagring.
- wall-db-deployment.yaml – PostgreSQL.
- wall-db-service.yaml – databasens Service.
- wall-db-networkpolicy.yaml – begränsar trafik till databasen.
- wall-web-deployment.yaml – webbapplikationen.
- wall-web-service.yaml – webbens Service.
- wall-web-hpa.yaml – automatisk skalning.
- wall-route.yaml – extern HTTPS-adress.
