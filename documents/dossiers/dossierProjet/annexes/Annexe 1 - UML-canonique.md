<style>
.page { break-before: page !important; page-break-before: always !important; break-after: avoid !important; page-break-after: auto !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
</style>

# Annexe #1 — UML : cas d'utilisation, activité et classes (version A4, 3 pages)

> Les trois diagrammes correspondent au § 5.1 du dossier. Les cas d'utilisation sont dessinés avec des acteurs, une frontière système et des ovales UML.

## Page 1 — Cas d'utilisation

<img src="./Annexe%201%20-%20cas-utilisation.svg" alt="Cas d'utilisation AMT Express : administrateur, chauffeur et client" style="width:100%;height:auto;">

<div class="page"></div>

## Page 2 — Activité : demande d'assignation

Le parcours métier reprend le dossier : la recevabilité vérifie le rôle chauffeur, une course `pending` et libre, l'absence de doublon et le plafond de cinq demandes en attente.

<img src="./Annexe%201%20-%20activite.svg" alt="Diagramme d'activité du parcours d'assignation d'une course" style="width:100%;height:auto;">

*La validation est décrite en § 5.1 et le chemin technique en § 7.3. Les écritures d'approbation sont séquentielles dans le code actuel ; elles ne sont pas exécutées dans une transaction atomique.*

<div class="page"></div>

## Page 3 — Diagramme de classes UML (vue métier)

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}, "classDiagram": {"nodeSpacing": 14, "rankSpacing": 16, "diagramPadding": 4, "classPadding": 4}}}%%
classDiagram
    class User { +id uuid, +role user_role, +email, +banned }
    class Driver { +id uuid, +user_id FK, +available bool, +vehicle_plate }
    class Production { +id uuid, +name }
    class Project { +id uuid, +production_id FK, +name }
    class Ride {
        +id uuid, +project_id FK, +driver_id FK?, +status ride_status, +price
        +isAssignable() bool
        +assignTo(driverId) void
    }
    class RideCustomer { +ride_id FK, +customer_id FK, +rating 1..5 }
    class RideManager { +ride_id FK, +manager_id FK, +created_at }
    class RideOption { +id uuid, +additional_price }
    class RideSelectedOption { +ride_id FK, +option_id FK, +price }
    class AssignmentRequest {
        +ride_id FK, +shift_id FK?, +driver_id FK, +status request_status
        +approve() void
        +reject() void
    }
    class ShiftPlanning { +driver_id FK, +status shift_status }

    User "1" --> "0..1" Driver
    Production "0..1" --> "0..n" Project
    Project "0..1" --> "0..n" Ride
    Driver "0..1" --> "0..n" Ride : assignée à
    Ride "1" --> "1..n" RideCustomer : transporte
    User "1" --> "0..n" RideCustomer : est client
    Ride "1" --> "0..n" RideManager : est créée par
    User "1" --> "0..n" RideManager : crée · est responsable
    Ride "1" --> "0..n" RideSelectedOption : embarque
    RideSelectedOption "0..n" --> "1" RideOption
    Ride "1" --> "0..n" AssignmentRequest : suscite
    AssignmentRequest "0..n" --> "1" Driver : émise par
    ShiftPlanning "0..1" --> "0..n" AssignmentRequest
    Driver "1" --> "0..n" ShiftPlanning : planifie
```

Notation UML : classes, attributs, opérations et multiplicités. Les opérations illustrent les règles implémentées dans les services, pas des méthodes d'entités ORM. Les liens facultatifs vers une production, un projet ou un shift correspondent au schéma ; le minimum d'un client par course exprime la règle métier, non une contrainte SQL. Le MCD Merise est présenté en annexe 14.
