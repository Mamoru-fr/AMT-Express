<style>
body { page: wide; }
@page wide { size: A4 landscape; }
.page-landscape-start { page: wide !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
.page-landscape-start ~ * { page: wide !important; }
.relation-map-start ~ pre .mermaid svg { max-width: 100% !important; max-height: 13cm !important; width: auto !important; height: auto !important; }
</style>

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
