# Identity & Access Management – Praktijkproject

User Administration, Access Control & Microsoft Entra ID

## 1. Project

Ik heb een toegangsbeheerproject uitgewerkt voor een fictief logistiek bedrijf.

Het doel is ervoor te zorgen dat medewerkers alleen toegang krijgen tot de applicaties en gegevens die ze nodig hebben voor hun functie.

**Belangrijk:** Dit is een theoretische oefening. Ik beschikte niet over een echte Microsoft Entra ID-tenant. Ik heb het ontwerp en de bijbehorende controles uitgewerkt met fictieve gegevens.

## 2. Situatie

Een logistiek bedrijf gebruikt verschillende systemen:

- Microsoft 365
- CargoWise
- Warehouse Management System (WMS)
- Webex
- Finance ERP

Medewerkers hebben verschillende toegangsrechten afhankelijk van hun functie.

Een magazijnmedewerker heeft bijvoorbeeld toegang nodig tot het WMS, terwijl een finance-medewerker toegang nodig heeft tot het financiële systeem.

## 3. Rollen en toegangsrechten

| Functie | Microsoft 365 | CargoWise | WMS | Finance |
|---|---|---|---|---|
| Magazijnmedewerker | Ja | Ja | Ja | Nee |
| Supervisor | Ja | Ja | Ja | Nee |
| Finance medewerker | Ja | Nee | Nee | Ja |
| IT-support | Ja | Lezen | Lezen | Nee |
| HR-medewerker | Ja | Nee | Nee | Nee |
| Externe medewerker | Beperkt | Ja | Ja | Nee |

Toegang wordt zoveel mogelijk via beveiligingsgroepen geregeld in plaats van individuele rechten.

## 4. Gebruikersbeheer (Joiner-Mover-Leaver)

**Nieuwe medewerker (Joiner)**
- Gebruikersaccount aanmaken.
- Juiste beveiligingsgroepen toewijzen.
- Benodigde applicatietoegang controleren.
- MFA instellen volgens het bedrijfsbeleid.

**Functiewijziging (Mover)**
- Bestaande rechten controleren.
- Oude toegangsrechten verwijderen.
- Nieuwe rechten toekennen.
- Wijzigingen registreren.

**Uitdiensttreding (Leaver)**
- Account blokkeren.
- Actieve sessies intrekken waar mogelijk.
- Toegang tot applicaties beëindigen.
- Groepslidmaatschappen controleren en verwijderen.
- Uitvoering registreren.

## 5. Access Review

Ik heb een eenvoudige kwartaalcontrole uitgewerkt om na te gaan of medewerkers nog de juiste toegangsrechten hebben.

Bijvoorbeeld:
- Heeft de magazijnmedewerker nog toegang nodig tot het WMS?
- Heeft de finance-medewerker nog toegang tot Finance ERP?
- Heeft een externe medewerker nog een actief contract?

De reviewer beslist of toegang behouden of verwijderd wordt. De beslissing wordt bijgehouden in een access-reviewbestand.

## 6. Risico's en maatregelen

| Risico | Maatregel |
|---|---|
| Account blijft actief na vertrek | Account tijdig blokkeren |
| Te veel toegangsrechten | Werken met beveiligingsgroepen |
| Gedeelde accounts | Persoonlijke accounts en MFA |
| Verouderde toegangsrechten | Kwartaalcontrole |
| Externe medewerker behoudt toegang | Einddatum en toegangscontrole |
| Onbevoegde toegang tot Finance | Afzonderlijke goedkeuring |

## 7. Projectbestanden

- `medewerkers.csv` – fictieve gebruikers.
- `applicaties.csv` – overzicht van applicaties.
- `access-matrix.csv` – wie krijgt toegang tot welke applicatie.
- `access-review.csv` – controle van toegangsrechten.
- `lifecycle.md` – procedure voor nieuwe medewerkers, functiewijzigingen en uitdiensttreding.

## 8. Reflectie

**Wat ik heb geleerd en aangetoond:**
- Gebruikers en toegangsrechten logisch structureren.
- Beveiligingsgroepen en rollen begrijpen.
- Een Joiner-Mover-Leaverproces uitwerken.
- Toegangsrechten controleren en risico's herkennen.
- IAM-processen duidelijk documenteren.

**Wat ik nog praktisch wil leren:**
- Gebruikers en groepen aanmaken in Microsoft Entra ID.
- Rechten toekennen via het Entra-portaal.
- Auditlogs raadplegen.
- Een access review uitvoeren in een echte tenant.

**Eerlijke positionering**

Dit project is een ontwerp- en oefenproject. Het toont dat ik begrijp hoe gebruikersbeheer en toegangscontrole werken. Ik heb nog geen praktische ervaring met het beheren van een productieomgeving of een echte Entra-tenant.

Mijn volgende stap is deze kennis toepassen in een echte IT-omgeving.