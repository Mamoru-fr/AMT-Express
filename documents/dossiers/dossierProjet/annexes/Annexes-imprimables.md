<style>
body { page: portrait; }
.page { break-before: page !important; page-break-before: always !important; break-after: avoid !important; page-break-after: auto !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
@page wide { size: A4 landscape; }
@page portrait { size: A4 portrait; }
.page-landscape-start { page: wide !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
.page-landscape-start ~ * { page: wide !important; }
.relation-map-start ~ pre .mermaid svg { max-width: 100% !important; max-height: 13cm !important; width: auto !important; height: auto !important; }
.relation-map-end ~ pre .mermaid svg { max-height: none !important; width: 100% !important; height: auto !important; }
.page-landscape-end.page-landscape-end { page: portrait !important; break-before: page !important; page-break-before: always !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
.page-landscape-end ~ * { page: portrait !important; }
.page-landscape-end ~ pre .mermaid svg { max-height: none !important; width: 100% !important; height: auto !important; }
.agenda-scan { display: block; width: auto; max-width: 100%; max-height: 23cm; margin: 0 auto; break-inside: avoid !important; page-break-inside: avoid !important; break-after: avoid !important; page-break-after: avoid !important; }
.comparison-start.comparison-start, .comparison-start ~ * { page: wide !important; }
.comparison-start { break-before: page; height: 0; margin: 0; padding: 0; }
.comparison-start ~ pre .mermaid svg { width: 100% !important; height: auto !important; max-height: 5.2cm !important; }
.comparison-end.comparison-end, .comparison-end ~ * { page: portrait !important; }
.comparison-end { break-before: page; height: 0; margin: 0; padding: 0; }
.comparison-end ~ pre .mermaid svg { max-height: none !important; }
</style>

## Annexe 1 — UML : cas d'utilisation et activité

### Page 1 — Cas d'utilisation

Le dossier renvoie explicitement à cette annexe pour les acteurs et fonctions du § 5.1.

<img src="./Annexe%201%20-%20cas-utilisation.svg" alt="Cas d'utilisation AMT Express : administrateur, chauffeur et client" style="width:100%;height:auto;">

<div class="page"></div>

### Page 2 — Activité : demande d'assignation

La recevabilité vérifie le rôle chauffeur, une course `pending` et libre, l'absence de doublon et le plafond de cinq demandes en attente.

<img src="./Annexe%201%20-%20activite.svg" alt="Diagramme d'activité du parcours d'assignation d'une course" style="width:100%;height:auto;">

*Les écritures d'approbation sont séquentielles dans le code actuel ; elles ne sont pas exécutées dans une transaction atomique (voir § 7.3).*

<div class="page"></div>

### Page 3 — Diagramme de classes UML (vue métier)

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "classDiagram": {"nodeSpacing": 22, "rankSpacing": 24, "diagramPadding": 6, "classPadding": 6}}}%%
classDiagram
    class User { +id uuid, +role user_role, +email }
    class Driver { +user_id FK, +available }
    class Production { +id uuid, +name }
    class Project { +production_id FK }
    class Ride {
        +project_id FK, +driver_id FK?, +status ride_status, +price
        +isAssignable() bool
        +assignTo(driverId) void
    }
    class RideCustomer { +ride_id FK, +customer_id FK, +rating }
    class AssignmentRequest {
        +ride_id FK, +driver_id FK, +status request_status
        +approve() void
        +reject() void
    }
    class ShiftPlanning { +driver_id FK, +start_time, +end_time }

    User "1" --> "0..1" Driver
    Production "0..1" --> "0..n" Project
    Project "0..1" --> "0..n" Ride
    Driver "0..1" --> "0..n" Ride : assignée à
    Ride "1" --> "1..n" RideCustomer : transporte
    User "1" --> "0..n" RideCustomer : est client
    Ride "1" --> "0..n" AssignmentRequest : suscite
    AssignmentRequest "0..n" --> "1" Driver : émise par
    ShiftPlanning "0..1" --> "0..n" AssignmentRequest
    Driver "1" --> "0..n" ShiftPlanning : planifie
```

Notation UML : classes, attributs, opérations et multiplicités. Les opérations illustrent les règles implémentées dans les services, pas des méthodes d'entités ORM. Les liens facultatifs vers une production, un projet ou un shift correspondent au schéma ; le minimum d'un client par course exprime la règle métier, non une contrainte SQL. Le MCD Merise est présenté en annexe 14 ; l'ERD physique est en annexe 2.

<div class="page-landscape-start"></div>

## Annexe 2 — ERD relationnel (19 tables)

### Carte relationnelle complète des 19 tables

<div class="relation-map-start"></div>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 26, "padding": 10}, "themeVariables": {"fontSize": "24px"}}}%%
flowchart LR
    subgraph identity["Identités et comptes"]
        direction TB
        verification["verification"]
        users["users"]
        drivers["drivers"]
        notifications["notifications"]
        notification_preferences["notification_<br/>preferences"]
        activity_logs["activity_logs"]
        session["session"]
        account["account"]
    end
    subgraph operations["Production et courses"]
        direction TB
        productions["productions"]
        projects["projects"]
        rides["rides"]
        shift_planning["shift_<br/>planning"]
    end
    subgraph ride_data["Données des courses"]
        direction TB
        ride_customers["ride_<br/>customers"]
        ride_managers["ride_<br/>managers"]
        assignment_requests["assignment_<br/>requests"]
        ride_options["ride_options"]
        ride_selected_options["ride_selected_<br/>options"]
    end
    subgraph billing["Facturation"]
        direction TB
        invoices["invoices"]
        invoice_items["invoice_items"]
    end

    users -->|"1 : 0..1"| drivers
    users -->|"1 : 0..n"| ride_customers
    users -->|"1 : 0..n"| ride_managers
    users -->|"1 : 0..n"| notifications
    users -->|"1 : 0..n"| notification_preferences
    users -->|"1 : 0..n"| activity_logs
    users -->|"1 : 0..n"| session
    users -->|"1 : 0..n"| account
    productions -->|"0..1 : 0..n"| projects
    drivers -->|"0..1 : 0..n"| rides
    drivers -->|"1 : 0..n"| shift_planning
    drivers -->|"1 : 0..n"| assignment_requests
    projects -->|"0..1 : 0..n"| rides
    projects -->|"0..1 : 0..n"| shift_planning
    rides -->|"1 : 0..n"| ride_customers
    rides -->|"1 : 0..n"| ride_selected_options
    rides -->|"1 : 0..n"| ride_managers
    rides -->|"1 : 0..n"| assignment_requests
    ride_options -->|"1 : 0..n"| ride_selected_options
    shift_planning -->|"0..1 : 0..n"| assignment_requests
    invoices -->|"1 : 0..n"| invoice_items
    rides -->|"0..1 : 0..n"| invoice_items
    shift_planning -->|"0..1 : 0..n"| invoice_items

    classDef table fill:#f4edff,stroke:#a78bfa,color:#111,font-size:44px;
    class verification,users,drivers,notifications,notification_preferences,activity_logs,session,account,productions,projects,rides,shift_planning,ride_customers,ride_managers,assignment_requests,ride_options,ride_selected_options,invoices,invoice_items table;
    linkStyle default font-size:34px;
```

<div class="relation-map-end"></div>

`verification` est incluse sans relation : le schéma ne lui déclare aucune clé étrangère. Lecture d'un lien A → B : le premier intervalle indique le nombre de A par B, le second le nombre de B par A. Les attributs détaillés figurent dans le dictionnaire de données.

<div class="page-landscape-end"></div>

## Annexe 2 bis — Dictionnaire de données (synthèse)

Structure vérifiée dans `amt-express/lib/db/schema.ts`. Le dictionnaire exhaustif des tables techniques reste dans le dépôt.

| Table | Champs et contraintes clés | Règle métier |
|---|---|---|
| `rides` | `id` PK, départ, destination, horaire, statut, prix, `driver_id`, `project_id` FK | Statuts `pending`, `assigned`, `completed`, `cancelled` ; départ futur validé par Zod |
| `ride_customers` | `ride_id` + `customer_id` FK, note, commentaire | La notation 1–5 est portée par cette table |
| `ride_managers` | `ride_id` + `manager_id` FK, date de création | Traçabilité du responsable de chaque course |
| `assignment_requests` | course, chauffeur, shift facultatif, statut, date | `pending`, `approved`, `rejected` ; chauffeur référencé |
| `shift_planning` | chauffeur, début, fin, statut, projet | `planned`, `active`, `completed`, `cancelled` |
| `ride_selected_options` | course, option, prix | Le prix de l'option est figé au moment du choix |
| `users` | `id` PK, email unique, rôle, bannissement, position chauffeur | Rôles `admin`, `driver`, `customer` vérifiés par `verifyRole` |

**Point de vigilance documenté** : certaines clés étrangères `NOT NULL` déclarent `ON DELETE SET NULL`, combinaison qui échouerait à l'exécution ; la contrainte effective reste `NOT NULL, FK`.

<div class="page"></div>

## Annexe 3 — Aperçu des interfaces

Captures représentatives. Les maquettes détaillées et leurs libellés sont conservés dans `Annexe 3 - maquettes.html`.

<div style="text-align:center;">
<strong>Administration — tableau de bord</strong><br>
<img src="../captures/Dashboard%20-%20KPI.png" style="width:96%;height:auto;">
</div>

<table style="width:100%; table-layout:fixed; border-collapse:collapse; margin-top:10px;">
<tr>
<td style="width:50%; text-align:center; vertical-align:top;"><strong>Client</strong><br><img src="../captures/InterfaceClientFR.png" style="width:90%;max-height:12.5cm;object-fit:contain;"></td>
<td style="width:50%; text-align:center; vertical-align:top;"><strong>Chauffeur</strong><br><img src="../captures/InterfaceDriver.png" style="width:90%;max-height:12.5cm;object-fit:contain;"></td>
</tr>
</table>

<div class="page"></div>

## Annexe 4 — Planning de développement

Vue par quinzaine : toutes les phases partagent la même grille de calendrier. Les dates exactes figurent dans les libellés ; le détail tâche par tâche est conservé dans `Annexe 4 - gantt.md`.

<table style="width:100%; table-layout:fixed; border-collapse:collapse; font-size:9pt; text-align:center;">
<thead>
<tr>
<th rowspan="2" style="width:24%; border:1px solid #999; padding:5px; text-align:left;">Phase / dates</th>
<th colspan="2" style="border:1px solid #999; padding:5px;">Juillet</th>
<th colspan="2" style="border:1px solid #999; padding:5px;">Août</th>
<th colspan="2" style="border:1px solid #999; padding:5px;">Septembre</th>
<th colspan="2" style="border:1px solid #999; padding:5px;">Octobre</th>
<th colspan="2" style="border:1px solid #999; padding:5px;">Novembre</th>
</tr>
<tr>
<th style="border:1px solid #999; padding:4px;">1–15</th><th style="border:1px solid #999; padding:4px;">16–31</th>
<th style="border:1px solid #999; padding:4px;">1–15</th><th style="border:1px solid #999; padding:4px;">16–31</th>
<th style="border:1px solid #999; padding:4px;">1–15</th><th style="border:1px solid #999; padding:4px;">16–30</th>
<th style="border:1px solid #999; padding:4px;">1–15</th><th style="border:1px solid #999; padding:4px;">16–31</th>
<th style="border:1px solid #999; padding:4px;">1–15</th><th style="border:1px solid #999; padding:4px;">16–30</th>
</tr>
</thead>
<tbody>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>Conception</strong><br>01/07–24/07</td>
<td style="background:#176B87; border:1px solid white;">&nbsp;</td><td style="background:#176B87; border:1px solid white;">&nbsp;</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>Backend</strong><br>25/07–10/09</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="background:#176B87; border:1px solid white;">&nbsp;</td>
<td style="background:#176B87; border:1px solid white;">&nbsp;</td><td style="background:#176B87; border:1px solid white;">&nbsp;</td><td style="background:#176B87; border:1px solid white;">&nbsp;</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>Frontend</strong><br>07/08–20/09</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
<td style="background:#F4A259; border:1px solid white;">&nbsp;</td><td style="background:#F4A259; border:1px solid white;">&nbsp;</td>
<td style="background:#F4A259; border:1px solid white;">&nbsp;</td><td style="background:#F4A259; border:1px solid white;">&nbsp;</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>Fonctionnalités métier</strong><br>05/09–02/10</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
<td style="background:#5B8C5A; border:1px solid white;">&nbsp;</td><td style="background:#5B8C5A; border:1px solid white;">&nbsp;</td><td style="background:#5B8C5A; border:1px solid white;">&nbsp;</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>DevOps & qualité</strong><br>20/08–30/09</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
<td style="background:#8B6BA8; border:1px solid white;">&nbsp;</td><td style="background:#8B6BA8; border:1px solid white;">&nbsp;</td><td style="background:#8B6BA8; border:1px solid white;">&nbsp;</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
<tr>
<td style="border:1px solid #999; padding:5px; text-align:left;"><strong>Finalisation</strong><br>02/10–02/11</td>
<td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
<td style="background:#C26D5A; border:1px solid white;">&nbsp;</td><td style="background:#C26D5A; border:1px solid white;">&nbsp;</td><td style="background:#C26D5A; border:1px solid white;">&nbsp;</td><td style="border:1px solid #ddd;">&nbsp;</td>
</tr>
</tbody>
</table>

**Jalons** :

| Date | Jalon | Date | Jalon |
|---|---|---|---|
| 07/08 | Authentification et rôles | 22/09 | CI/CD opérationnelle |
| 03/09 | Frontend admin | 25/09 | MVP en UAT |
| 05/09 | Backend complet | 01/10 | MVP en production |
| 10/09 | Frontend chauffeur/client | 30/10 | Documentation finale |

Développement à temps partiel, environ 15–20 h/semaine.

<div class="page"></div>

## Annexe 5 — Séquence : soumission d'une demande chauffeur (1/2)

Parcours réel dans `driverDashboardActions.ts`, `DriverDashboardController` et `DriverDashboardService`.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}, "sequence": {"diagramMarginX": 12, "diagramMarginY": 12, "actorMargin": 25, "messageMargin": 18}}}%%
sequenceDiagram
    participant D as Chauffeur
    participant SA as Server Action
    participant C as Driver Controller
    participant S as Driver Service
    participant DB as PostgreSQL

    D->>SA: requestRideAssignment(rideId)
    SA->>SA: requireRole('driver') · validateRideId
    SA->>C: requestRideAssignment(rideId)
    C->>C: verifyRole('driver') · validation Zod
    C->>S: getDriverForUser(user.id)
    S->>DB: lire le profil chauffeur
    S-->>C: driver.id
    C->>S: requestRideAssignment(driver.id, rideId)
    S->>DB: compter les demandes pending
    S->>DB: vérifier course pending et non assignée
    S->>DB: vérifier l'absence de doublon
    alt Plafond atteint ou règle non satisfaite
        S-->>C: erreur explicite
        C-->>SA: ActionResponse.error
        SA-->>D: refus de la demande
    else Demande recevable
        S->>DB: INSERT assignment_requests (pending)
        S-->>C: succès
        C-->>SA: ActionResponse.success
        SA-->>D: demande enregistrée
    end
```

*Aucune notification n'est créée par ce chemin de code.*

<div class="page"></div>

## Annexe 5 — Séquence : décision administrative (2/2)

Parcours réel dans `ridesManagementActions.ts`, `RidesManagementController` et `RidesManagementService`.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}, "sequence": {"diagramMarginX": 12, "diagramMarginY": 12, "actorMargin": 25, "messageMargin": 18}}}%%
sequenceDiagram
    participant A as Admin
    participant SA as Server Action
    participant C as Rides Management Controller
    participant S as Rides Management Service
    participant DB as PostgreSQL

    A->>SA: approveAssignmentRequest(requestId)
    SA->>SA: requireRole('admin')
    SA->>C: approveAssignmentRequest(requestId)
    C->>C: verifyRole('admin') · vérifier requestId
    C->>S: approveAssignmentRequest(requestId)
    S->>DB: lire la demande et vérifier pending
    S->>DB: lire la course et vérifier pending
    alt Demande ou course non disponible
        S-->>C: erreur explicite
        C-->>SA: ActionResponse.error
        SA-->>A: approbation refusée
    else Approbation possible
        S->>DB: UPDATE rides · chauffeur, assigned
        S->>DB: UPDATE demande · approved
        S->>DB: UPDATE demandes concurrentes · rejected
        S-->>C: succès
        C-->>SA: ActionResponse.success
        SA-->>A: course assignée
    end
```

*Le refus passe par `rejectAssignmentRequest` et met la demande en `rejected`. Les trois écritures d'approbation sont séquentielles, sans `db.transaction`, journal d'audit ni notification dans cette méthode.*

<div class="page"></div>

## Annexe 6 — Infrastructure

### Architecture globale

**Architecture et livraison** :

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}, "flowchart": {"nodeSpacing": 16, "rankSpacing": 22, "padding": 6}}}%%
flowchart TB
    subgraph APP["Exécution de l'application"]
        direction LR
        U[Admin · Chauffeur · Client] --> W[Next.js · interfaces]
        W --> A[Server Actions]
        A --> C[Controllers]
        C --> S[Services métier]
        S --> O[Drizzle ORM]
        O --> D[(Neon PostgreSQL)]
    end
    subgraph DELIVERY["Livraison"]
        direction LR
        G[GitHub] --> CI[GitHub Actions · build · tests] --> V[Vercel · hébergement]
    end
```

*Vercel héberge l'application Next.js ; GitHub Actions valide les changements avant leur déploiement. Les détails d'implémentation et de sécurité sont en § 6 du dossier.*

### Couches, environnements et capacités

| Couche | Responsabilité | Technologie |
|---|---|---|
| Interface | Routes par rôle, formulaires et tableaux de bord | Next.js · React |
| Entrée backend | Authentification, contrôle des données | Server Actions · Better Auth · Zod |
| Contrôle métier | Autorisations et orchestration | Controllers · `verifyRole` |
| Métier / données | Règles métier et accès relationnel | Services · Drizzle ORM · PostgreSQL |

| Environnement | Déploiement | Base Neon |
|---|---|---|
| Tests / branches `feature/*` | Local / CI | Branche de test |
| Recette UAT (`development`) | Vercel UAT | Branche `uat` |
| Production (`main`) | Vercel Production | Branche `main` |

**Capacités Neon — Free Tier** :

| Ressource Neon | Quota Free Tier | Utilisation estimée | Seuil de suivi |
|---|---:|---:|---:|
| Stockage | 500 Mo | ~300 Mo | 80 % |
| Bande passante | 100 Go/mois | ~50 Go/mois | 50 % |
| Connexions | 10 000/jour | ~5 000/jour | 50 % |
| Compute | 3 000 CPU-sec/jour | ~1 500 | 50 % |
| Branches | 3 | 3 utilisées | 100 % |

Pooling de connexions, SSL et sauvegardes automatiques sont activés. **Temps de réponse moyen** : environ 50 ms. Vercel, Neon et GitHub sont utilisés en Free Tier pour le périmètre actuel.

<div class="page"></div>

## Annexes 7 à 9 — Preuves de suivi, CI et tests

<table style="width:100%; border-collapse:collapse;">
<tr><td><strong>Annexe 7 — Board GitHub Projects</strong><br><img src="./Annexe%207%20-%20Board%20GitHub.png" width="100%"></td></tr>
<tr><td><strong>Annexe 8 — Pipeline CI verte</strong><br><img src="./Annexe%208%20-%20Pipeline%20CI%20Verte.png" width="100%"></td></tr>
<tr><td><strong>Annexe 9 — Résultat de `pnpm test`</strong><br><img src="./Annexe%209%20-%20PnpmTest.png" width="100%"></td></tr>
</table>

<div class="page"></div>

## Annexe 10 — Registre des vulnérabilités internes

Vulnérabilités confirmées et corrigées dans le code (juillet–novembre 2026), alignées sur OWASP. Les alertes de dépendances sont présentées en annexe 12.

| Date | ID | Vulnérabilité | Composant | Risque | Statut |
|---|---|---|---|---|---|
| 10/09 | AUDIT-001 | Filtrage `customerId` absent | `RidesManagementActions.ts` | Critique | Corrigé |
| 12/09 | AUDIT-002 | Chauffeurs voyant toutes les courses | `DriverDashboardService.ts` | Élevé | Corrigé |
| 15/09 | AUDIT-003 | Détails techniques dans les erreurs | Server Actions | Moyen | Corrigé |
| 20/09 | AUDIT-004 | Validation d'import CSV manquante | Import CSV | Élevé | Corrigé |
| 02/10 | AUDIT-005 | Hiérarchie des rôles non vérifiée | `roleMiddleware.ts` | Moyen | Corrigé |
| 05/10 | AUDIT-006 | Sessions non invalidées au logout | Better Auth | Élevé | Corrigé |
| 15/10 | AUDIT-007 | Protection CSRF incomplète | Formulaires | Moyen | Corrigé |

**Bilan** : 7 vulnérabilités corrigées et testées (244 tests) ; corrections revues le 16/10/2026 ; aucune exploitation connue en production.

<div class="page"></div>

## Annexe 11 — Extraits de code commentés

**Contrôle des rôles côté serveur** — extrait de `lib/middleware/roleMiddleware.ts` :

```ts
const { session, user, isAdmin, isDriver, isCustomer } = await getSessionWithRole();
if (!session) {
    return { success: false, error: 'Authentication required', code: ErrorCodes.UNAUTHORIZED };
}
const hasAccess =
    requiredRole === 'customer' ? (isCustomer || isDriver || isAdmin) :
    requiredRole === 'driver' ? isDriver :
    requiredRole === 'admin' ? isAdmin : false;
if (!hasAccess) {
    return { success: false, error: 'Role access denied', code: ErrorCodes.FORBIDDEN };
}
return { success: true, data: { session, user } };
```

La décision est prise côté serveur : une session absente produit `UNAUTHORIZED`, un rôle insuffisant `FORBIDDEN`.

**Transaction ACID** — création cohérente de la production et du projet générique :

```ts
const genericProjectId = `${productionId}-general`;
await db.transaction(async (tx) => {
    await tx.insert(productions).values({ id: productionId, name: productionName });
    await tx.insert(projects).values({
        id: genericProjectId, isGeneric: true, productionId,
    });
});
```

La transaction garantit la création des deux enregistrements ou leur annulation conjointe. L'import global, lui, n'est pas transactionnel : le backup préalable reste nécessaire.

<div class="page"></div>

## Annexe 12 — Veille sur trois vulnérabilités de dépendances

État relevé le 30/10/2026 sur les versions déclarées dans `package.json` ; les versions effectivement installées sont vérifiables avec `pnpm ls zod better-auth next`.

| Dépendance / alerte | Risque et exposition | Décision documentée |
|---|---|---|
| `zod` — CVE-2023-54404 / GHSA-mrhx-c7xc-m3w5 (élevé) | Tableau volumineux sans plafond : accumulation d'erreurs et risque de déni de service, notamment lors d'un import CSV. Plage affectée : `< 4.6.6`; projet déclaré `^4.3.5`. | `4.6.6` corrige le problème ; alerte conservée comme point de suivi au § 10. |
| `better-auth` — GHSA-965c-763c-88jm (critique, CVSS 9.1) | Réutilisation de l'état OAuth comme jeton Magic Link ; dépend des flux effectivement activés. Projet déclaré `^1.4.10`, dans la plage affectée. | Correctif annoncé : `1.7.7`; vérifier l'exposition des flux avant de conclure à l'exploitabilité. |
| `next` — CVE-2026-64642 (élevé) | Contournement conditionnel du middleware avec Turbopack et configuration i18n concernée. Projet épinglé `16.1.1`. | i18next est utilisé, pas `config.i18n`; l'autorisation reste vérifiée dans les Server Actions. Correctif annoncé : `16.2.11`. |

**Méthode** : lire l'alerte, établir la plage affectée, vérifier la configuration réellement utilisée, décider et conserver les sources vérifiables. Références détaillées dans `Annexe 12 - veille-vulnerabilites.md`.

<div class="comparison-start"></div>

## Annexe 13 — Processus manuel et processus avec AMT Express

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 24, "rankSpacing": 28, "padding": 10}}}%%
flowchart LR
    subgraph AVANT["Processus manuel"]
        A1[Tickets papier] --> A2[Dispatch téléphonique] --> A3[Factures Excel] --> A4((Erreurs · retards<br/>inactivité))
    end
    subgraph APRES["Avec AMT Express"]
        B1[Course créée<br/>dans l'application] --> B2[Assignation validée<br/>et tracée] --> B3[KPI · export CSV] --> B4((Visibilité<br/>fiabilité))
    end
    AVANT ==> APRES
```

Le fonctionnement initial mobilisait environ 10 h/semaine en ressaisie et pouvait laisser jusqu'à 20 % de temps d'inactivité chauffeur. Le MVP centralise la création, l'assignation et le suivi des courses.

## Annexe 14 — Modèle conceptuel de données (Merise)

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 22, "padding": 10}}}%%
flowchart LR
    PROD[PRODUCTION] -- "(0,n) contient (0,1)" --> PROJ[PROJECT]
    PROJ -- "(0,n) concerne (0,1)" --> RIDE[RIDE]
    USER[USER] -- "(0,1) est-aussi (1,1)" --> DRV[DRIVER]
    DRV -- "(0,n) est-assignée-à (0,1)" --> RIDE
    DRV -- "(0,n) émet (1,1)" --> AR[ASSIGNMENT_REQUEST]
    RIDE -- "(0,n) reçoit (1,1)" --> AR
    RIDE -- "(1,n) transporte (0,n)<br/>ride_customers" --> USER
    RIDE -- "(0,n) créée par (0,n)<br/>ride_managers" --> USER
    RIDE -- "(0,n) embarque (0,n)<br/>ride_selected_options" --> ROPT[RIDE_OPTION]
    DRV -- "(0,n) planifie (1,1)" --> SHP[SHIFT_PLANNING]
    USER -- "(0,n) reçoit (1,1)" --> NT[NOTIFICATION]
    classDef default font-size:24px;
    linkStyle default font-size:22px;
```

Les tables techniques d'authentification, le journal d'audit et la facturation ne figurent pas dans ce MCD. L'ERD des 19 tables est en annexe 2 ; le dictionnaire du cœur métier est en annexe 2 bis.

<div class="comparison-end"></div>

## Annexe 15 — Registre des traitements RGPD (synthèse)

Responsable : Alexis SANTOS, pour le compte d'AMT CGS GROUPE. Personnes concernées : administrateurs, chauffeurs et clients. Aucun DPO désigné pour ce traitement de petite ampleur.

| Traitement | Données principales | Base légale | Conservation |
|---|---|---|---|
| Comptes et rôles | Nom, email, mot de passe haché, rôle, bannissement | Contrat | Vie du compte + 6 mois |
| Courses | Trajets, horaires, prix, statut, notes, avis | Contrat | Vie du compte + 6 mois |
| Chauffeurs | Véhicule, disponibilité, position horodatée | Contrat ; intérêt légitime pour la position | Vie du profil + archivage |
| Facturation (module non livré) | Montants, taxes, échéances, statut | Contrat ; obligation légale comptable | 10 ans |
| Notifications | Messages, lecture, préférences email/push | Contrat | Vie du compte |
| Journal d'audit | Utilisateur, action, détails, horodatage | Intérêt légitime (sécurité) | 6 mois |
| Sessions | Jeton, expiration, IP, user-agent | Intérêt légitime (sécurité) | Durée de la session |

**Hébergement et transferts** : Neon, AWS `eu-west-2` (Londres, Royaume-Uni, décision d'adéquation) ; fonctions Vercel par défaut à Washington (`iad1`, États-Unis, Data Privacy Framework). Détails et destinataires dans le registre complet.

<div class="page"></div>

## Annexe 16 — Personas détaillés

<table style="border-top:3px solid #176B87; border-collapse:collapse; width:100%; font-family:'Segoe UI',Arial,sans-serif; margin:14px 0 0;">
<tr>
<td style="width:180px; vertical-align:top; padding:9px 16px 4px 0; border-right:1px solid #e3e5e9;">
<div style="font-family:Georgia,'Times New Roman',serif; font-size:32px; font-weight:bold; line-height:1; color:#176B87; margin-bottom:5px;">M</div>
<p style="margin:0; font-weight:700; font-size:11.5px;">Marc</p>
<p style="margin:0 0 12px; color:#6a6f78; font-size:11px;">55 ans</p>
<p style="margin:0 0 8px; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Métier</span>Manager de flotte — VTC, Île-de-France</p>
<p style="margin:0; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Rôle applicatif</span><b style="color:#176B87;">Administrateur</b></p>
</td>
<td style="vertical-align:top; padding:9px 0 2px 18px;">
<p style="margin:0 0 12px; font-family:Georgia,serif; font-size:15px; font-style:italic;">« Mon agenda fait cinq kilos. C'est ma mémoire, mais je ne peux pas la chercher. »</p>
<p style="margin:0 0 14px; font-size:11.5px; color:#3c4048; line-height:1.4;">Trente cinq ans de transport de personnes. Il dirige sa flotte depuis la voiture : les courses du lendemain sont notées à la main dans un agenda papier qu'il trimballe partout, les chauffeurs sont coordonnés au téléphone. Le moindre mail utile finit imprimé et glissé quelque part dans ces cinq kilos — où il ne le retrouvera pas.</p>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Objectifs</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0; position:relative;">— Savoir en continu qui roule pour qui, sans ressaisie</li>
<li style="margin:2px 0;">— Couvrir les pics de demande sans recrutement permanent</li>
<li style="margin:2px 0;">— Supprimer la double écriture papier puis Excel</li>
</ul>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Frustrations</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Recopier le soir ce qu'il a écrit la journée</li>
<li style="margin:2px 0;">— Chauffeurs injoignables, courses perdues en route</li>
<li style="margin:2px 0;">— Perdre un document dans un agenda de cinq kilos</li>
</ul>
<p style="margin:0 0 12px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Usage</span>Papier et téléphone d'abord ; « Excel ?, c'est Nathalie » ; desktop contraint</p>
<p style="border-top:1px solid #e3e5e9; padding-top:9px; margin-top:4px; font-size:11px; color:#3c4048;"><b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Ce que le MVP change</b> — une seule saisie des courses (création, assignation, validation), tableaux de bord KPI en un coup d'œil, import CSV de l'existant papier. <b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Au backlog :</b> notifications push des annulations et changements.</p>
</td>
</tr>
</table>

<table style="border-top:3px solid #176B87; border-collapse:collapse; width:100%; font-family:'Segoe UI',Arial,sans-serif; margin:14px 0 0;">
<tr>
<td style="width:180px; vertical-align:top; padding:9px 16px 4px 0; border-right:1px solid #e3e5e9;">
<div style="font-family:Georgia,'Times New Roman',serif; font-size:32px; font-weight:bold; line-height:1; color:#176B87; margin-bottom:5px;">N</div>
<p style="margin:0; font-weight:700; font-size:11.5px;">Nathalie</p>
<p style="margin:0 0 12px; color:#6a6f78; font-size:11px;">47 ans</p>
<p style="margin:0 0 8px; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Métier</span>Secrétaire administrative — PME de transport</p>
<p style="margin:0; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Rôle applicatif</span><b style="color:#176B87;">Administrateur</b></p>
</td>
<td style="vertical-align:top; padding:9px 0 2px 18px;">
<p style="margin:0 0 12px; font-family:Georgia,serif; font-size:15px; font-style:italic;">« Le matin, je recopie l'agenda dans Excel. L'après-midi, je relance tout le monde. »</p>
<p style="margin:0 0 14px; font-size:11.5px; color:#3c4048; line-height:1.4;">Vingt ans d'administratif transport. Elle est la mémoire numérique de l'entreprise : chaque matin, l'agenda papier de Marc devient un tableur Excel ; chaque après-midi, elle court derrière les chauffeurs pour savoir où ils en sont, et derrière les clients pour les impayés. Les tickets de courses s'égarent ; sans ticket, pas de facture juste.</p>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Objectifs</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Une seule saisie, au bon endroit, par la bonne personne</li>
<li style="margin:2px 0;">— Envoyer des factures exactes et à temps</li>
<li style="margin:2px 0;">— Des impayés tenus à jour sans relances manuelles</li>
</ul>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Frustrations</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— La ressaisie permanente : agenda papier, Excel, relances</li>
<li style="margin:2px 0;">— Tickets de courses égarés, factures incomplètes</li>
<li style="margin:2px 0;">— Environ 20 % de retards de paiement à courir après</li>
</ul>
<p style="margin:0 0 12px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Usage</span>Desktop uniquement, Excel solide, imprimante indispensable</p>
<p style="border-top:1px solid #e3e5e9; padding-top:9px; margin-top:4px; font-size:11px; color:#3c4048;"><b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Ce que le MVP change</b> — chaque course est saisie et tracée une fois pour toutes, avec son historique : la matière première de la facture existe enfin au bon endroit. <b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Au backlog :</b> facturation automatisée avec relances D+14 / D+21 / D+30, archivage OCR des tickets.</p>
</td>
</tr>
</table>

<table style="border-top:3px solid #C77B30; border-collapse:collapse; width:100%; font-family:'Segoe UI',Arial,sans-serif; margin:14px 0 0;">
<tr>
<td style="width:180px; vertical-align:top; padding:9px 16px 4px 0; border-right:1px solid #e3e5e9;">
<div style="font-family:Georgia,'Times New Roman',serif; font-size:32px; font-weight:bold; line-height:1; color:#C77B30; margin-bottom:5px;">D</div>
<p style="margin:0; font-weight:700; font-size:11.5px;">Djamel</p>
<p style="margin:0 0 12px; color:#6a6f78; font-size:11px;">39 ans</p>
<p style="margin:0 0 8px; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Métier</span>Chauffeur VTC indépendant</p>
<p style="margin:0; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Rôle applicatif</span><b style="color:#C77B30;">Chauffeur</b></p>
</td>
<td style="vertical-align:top; padding:9px 0 2px 18px;">
<p style="margin:0 0 12px; font-family:Georgia,serif; font-size:15px; font-style:italic;">« C'est le dispatch qui me dit où aller. Le client, je le découvre en montant. »</p>
<p style="margin:0 0 14px; font-size:11.5px; color:#3c4048; line-height:1.4;">Indépendant depuis huit ans, payé à la course. Il vit dans sa voiture, entre deux applications de navigation, et son seul canal d'information est le dispatch : pour tout — une course, une adresse, un changement. Chaque information en retard, c'est une course manquée ; chaque intermédiaire, c'est une communication floue avec le client.</p>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Objectifs</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Ne manquer aucune course par manque d'information</li>
<li style="margin:2px 0;">— Savoir à quoi il roule : prix et distance avant de dire oui</li>
<li style="margin:2px 0;">— Garder la main sur son planning, en autonomie</li>
</ul>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Frustrations</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Apprendre une course après qu'elle est partie ailleurs</li>
<li style="margin:2px 0;">— Aucun canal direct avec le client le jour J</li>
<li style="margin:2px 0;">— Appeler le dispatch pour chaque détail</li>
</ul>
<p style="margin:0 0 12px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Usage</span>100 % smartphone ; mobile-first non négociable</p>
<p style="border-top:1px solid #e3e5e9; padding-top:9px; margin-top:4px; font-size:11px; color:#3c4048;"><b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Ce que le MVP change</b> — les courses disponibles s'affichent avec prix et distance ; il demande celles qu'il veut (plafond de 5 demandes) et pilote ses plannings de shifts. <b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Au backlog :</b> notifications temps réel et chat direct avec le client.</p>
</td>
</tr>
</table>



<table style="border-top:3px solid #55606E; border-collapse:collapse; width:100%; font-family:'Segoe UI',Arial,sans-serif; margin:14px 0 0;">
<tr>
<td style="width:180px; vertical-align:top; padding:9px 16px 4px 0; border-right:1px solid #e3e5e9;">
<div style="font-family:Georgia,'Times New Roman',serif; font-size:32px; font-weight:bold; line-height:1; color:#55606E; margin-bottom:5px;">J</div>
<p style="margin:0; font-weight:700; font-size:11.5px;">Jean-Michel</p>
<p style="margin:0 0 12px; color:#6a6f78; font-size:11px;">62 ans</p>
<p style="margin:0 0 8px; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Profil</span>Client classique — usager régulier</p>
<p style="margin:0; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Rôle applicatif</span><b style="color:#55606E;">Client</b></p>
</td>
<td style="vertical-align:top; padding:9px 0 2px 18px;">
<p style="margin:0 0 12px; font-family:Georgia,serif; font-size:15px; font-style:italic;">« Le prix, je le connais. Ce que j'aimerais savoir, c'est si ma course est prise, et quand mon taxi arrive. »</p>
<p style="margin:0 0 14px; font-size:11.5px; color:#3c4048; line-height:1.4;">Retraité fidèle : une course hebdomadaire pour ses rendez-vous, des déplacements en semaine. La tarification, préfectorale, est claire, avec peu de frais annexes — ce n'est pas son sujet. Son sujet, c'est le silence : une fois la course demandée par téléphone, il ne sait plus rien jusqu'à l'arrivée du véhicule, et doit appeler la société pour avoir des nouvelles.</p>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Objectifs</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Enregistrer une course vite, sans décrire dix fois le trajet</li>
<li style="margin:2px 0;">— Être averti quand sa course est assignée</li>
<li style="margin:2px 0;">— Savoir où en est son chauffeur, sans appeler</li>
</ul>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Frustrations</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Le silence entre la réservation et l'arrivée</li>
<li style="margin:2px 0;">— Appeler la société pour chaque information</li>
<li style="margin:2px 0;">— Répéter ses trajets habituels à chaque réservation</li>
</ul>
<p style="margin:0 0 12px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Usage</span>Smartphone simple, grosses polices ; la PWA installée « comme une app »</p>
<p style="border-top:1px solid #e3e5e9; padding-top:9px; margin-top:4px; font-size:11px; color:#3c4048;"><b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Ce que le MVP change</b> — réservation rapide au prix verrouillé, statut de la course et historique consultables, notation du service. <b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Au backlog :</b> notifications d'assignation et suivi GPS du chauffeur en temps réel — la fonctionnalité qu'il attend le plus.</p>
</td>
</tr>
</table>

<table style="border-top:3px solid #55606E; border-collapse:collapse; width:100%; font-family:'Segoe UI',Arial,sans-serif; margin:14px 0 0;">
<tr>
<td style="width:180px; vertical-align:top; padding:9px 16px 4px 0; border-right:1px solid #e3e5e9;">
<div style="font-family:Georgia,'Times New Roman',serif; font-size:32px; font-weight:bold; line-height:1; color:#55606E; margin-bottom:5px;">C</div>
<p style="margin:0; font-weight:700; font-size:11.5px;">Claire</p>
<p style="margin:0 0 12px; color:#6a6f78; font-size:11px;">41 ans</p>
<p style="margin:0 0 8px; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Profil</span>Assistante de direction — cliente corporate</p>
<p style="margin:0; font-size:11px;"><span style="display:block; font-size:9.5px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; margin-bottom:1px;">Rôle applicatif</span><b style="color:#55606E;">Client</b></p>
</td>
<td style="vertical-align:top; padding:9px 0 2px 18px;">
<p style="margin:0 0 12px; font-family:Georgia,serif; font-size:15px; font-style:italic;">« Une course, c'est dix-huit e-mails. Il me faudrait juste un écran. »</p>
<p style="margin:0 0 14px; font-size:11.5px; color:#3c4048; line-height:1.4;">Elle organise les déplacements des cadres de sa société : réservations par e-mail, confirmations, relances, changements de dernière minute, puis la chasse à la facture en fin de mois pour justifier chaque dépense. Toute l'information vit dans une messagerie, dispersée entre dix-huit messages, au lieu de vivre avec la course elle-même.</p>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Objectifs</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Voir le statut des courses en direct, sur un seul écran</li>
<li style="margin:2px 0;">— Réserver pour plusieurs collaborateurs sans échanges en série</li>
<li style="margin:2px 0;">— Recevoir la facture plus vite, juste et justifiable</li>
</ul>
<p style="margin:0 0 10px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Frustrations</span></p>
<ul style="margin:0 0 12px; padding-left:124px; list-style:none; font-size:11.5px; color:#3c4048;">
<li style="margin:2px 0;">— Le statut d'une course ne s'obtient qu'en écrivant</li>
<li style="margin:2px 0;">— Retards découverts après coup, en cascades</li>
<li style="margin:2px 0;">— Factures tardives ou erronées à concilier chaque mois</li>
</ul>
<p style="margin:0 0 12px; font-size:11.5px;"><span style="display:inline-block; font-size:10px; letter-spacing:1.8px; text-transform:uppercase; color:#9aa0a8; min-width:110px;">Usage</span>Très digitale : ordinateur pro et smartphone, Outlook ouvert en permanence</p>
<p style="border-top:1px solid #e3e5e9; padding-top:9px; margin-top:4px; font-size:11px; color:#3c4048;"><b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Ce que le MVP change</b> — réservations, statuts et historique de toutes les courses dans une interface unique, avec notation. <b style="letter-spacing:1.2px; text-transform:uppercase; font-size:10.5px;">Au backlog :</b> réservations groupées, notifications de statut, chat chauffeur, facturation consolidée.</p>
</td>
</tr>
</table>

> **Lecture transversale.** Deux lignes de force se dégagent de ces cinq portraits. D'abord, **l'information vit avec la course** : aujourd'hui dispersée (agenda papier, Excel, messagerie, appels), elle doit naître, circuler et rester au même endroit — le produit. Ensuite, **chaque acteur voit la vérité de son côté** : Marc pilote, Nathalie saisit et facture, Djamel choisit, Jean-Michel est rassuré, Claire surveille — c'est la justification profonde des trois espaces cloisonnés de l'application (admin, chauffeur, client) et de la granularité à trois rôles assumée au §3.2.

<div class="page"></div>

## Annexe 17 — Exemple d'agenda papier (page 1/2)

<img class="agenda-scan" src="./Annexe%2017%20-%20Scan%20-%20page%201.png">

<div class="page"></div>

## Annexe 17 — Exemple d'agenda papier (page 2/2)

<img class="agenda-scan" src="./Annexe%2017%20-%20Scan%20-%20page%202.png">
