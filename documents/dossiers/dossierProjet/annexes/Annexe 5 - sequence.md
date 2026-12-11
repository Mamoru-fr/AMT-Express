<style>
.page { break-before: page !important; page-break-before: always !important; break-after: avoid !important; page-break-after: auto !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
</style>

# Annexe #5 — Séquence d'assignation (version A4, 2 pages)

> Diagrammes établis à partir du code courant. Le parcours passe par les Server Actions, les Controllers, les Services et PostgreSQL.

## Page 1 — Soumission par le chauffeur

Fichiers concernés : `driverDashboardActions.ts`, `DriverDashboardController` et `DriverDashboardService`.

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

Le service vérifie le plafond de cinq demandes en attente, l'existence et la disponibilité de la course, puis l'absence d'une demande préalable. Ce chemin n'insère pas de notification.

<div class="page"></div>

## Page 2 — Décision de l'administrateur

Fichiers concernés : `ridesManagementActions.ts`, `RidesManagementController` et `RidesManagementService`.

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

Le refus utilise `rejectAssignmentRequest` et met la demande au statut `rejected`. Les trois écritures d'approbation sont séquentielles ; le code actuel n'utilise pas `db.transaction` et n'ajoute ni journal d'audit ni notification dans cette méthode.
