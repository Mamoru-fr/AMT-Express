<style>
.page { break-before: page !important; page-break-before: always !important; break-after: avoid !important; page-break-after: auto !important; height: 0 !important; margin: 0 !important; padding: 0 !important; }
</style>

# Annexe #6 — Infrastructure

> Synthèse de l'architecture réelle, des environnements et des capacités. Les responsabilités de sécurité figurent au § 6 du dossier ; le backup et le rollback au § 9.4.

## Architecture globale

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

*Vercel héberge l'application Next.js ; GitHub Actions valide les changements avant leur déploiement.*

## Couches, environnements et capacités

**Architecture en couches (§ 6.1)** :

| Couche | Responsabilité | Technologie |
|---|---|---|
| Interface | Routes par rôle, formulaires et tableaux de bord | Next.js · React |
| Entrée backend | Authentification, contrôle des données | Server Actions · Better Auth · Zod |
| Contrôle métier | Autorisations et orchestration | Controllers · `verifyRole` |
| Métier / données | Règles métier et accès relationnel | Services · Drizzle ORM · PostgreSQL |

**Environnements** :

| Environnement | Déploiement | Base Neon |
|---|---|---|
| Tests / branches `feature/*` | Local / CI | Branche de test |
| Recette UAT (`development`) | Vercel UAT | Branche `uat` |
| Production (`main`) | Vercel Production | Branche `main` |

**Capacités Neon — Free Tier** :

| Ressource | Quota | Utilisation estimée | Seuil de suivi | Coût estimé si dépassement |
|---|---:|---:|---:|---:|
| Stockage | 500 Mo | ~300 Mo | 80 % | 0,10 €/Go/mois |
| Bande passante | 100 Go/mois | ~50 Go/mois | 50 % | 0,10 €/Go |
| Connexions | 10 000/jour | ~5 000/jour | 50 % | Variable |
| Compute | 3 000 CPU-sec/jour | ~1 500 | 50 % | Variable |
| Branches | 3 | 3 utilisées | 100 % | 0,05 €/branche/jour |

Pooling de connexions, SSL et sauvegardes automatiques sont activés. **Temps moyen de réponse** : environ 50 ms. Vercel, Neon et GitHub restent en Free Tier pour le périmètre actuel.
