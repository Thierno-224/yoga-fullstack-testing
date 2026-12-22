# Yoga App — Stratégie de tests full-stack

Application de gestion de sessions de yoga, issue d'un projet OpenClassrooms. Les utilisateurs consultent les sessions et s'y inscrivent ; les administrateurs gèrent les sessions. Le projet met l'accent sur les tests à plusieurs niveaux, leur couverture et la séparation des environnements.

## Technologies

| Partie | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5.5, Maven, Spring Security, JPA |
| Frontend | Angular 19, TypeScript, RxJS, Angular Material |
| Base de données | MySQL en développement ; H2 pour les profils de test |
| Tests backend | JUnit, Mockito, Spring Boot Test, JaCoCo |
| Tests frontend | Jest, Angular TestBed |
| End-to-end | Cypress, Istanbul / NYC |

## Architecture

```mermaid
flowchart LR
  A["Angular"] -->|API REST| B["Spring Boot"]
  B --> C["MySQL (dev)"]
  B --> D["H2 (test / E2E)"]
```

- [Documentation backend](back/README.md) : installation, profils, base de données, API et couverture.
- [Documentation frontend](front/README.md) : installation, tests Jest, Cypress et couverture E2E.

## Démarrage local

Prérequis : JDK 21, Maven, Docker/Compose, Node.js et npm. Créer `back/.env` depuis `back/.env.example`, renseigner des identifiants de développement locaux, puis charger les variables comme indiqué dans le README backend. Ne pas réutiliser d’anciennes valeurs versionnées.

Dans un premier terminal, suivre la configuration de la base décrite dans le [README backend](back/README.md), puis démarrer l'API :

```bash
cd back
mvn spring-boot:run
```

Dans un second terminal :

```bash
cd front
npm ci
npm start
```

Frontend : [localhost:4200](http://localhost:4200) ; API : [localhost:8080](http://localhost:8080).

## Exécution des tests

| Niveau | Dossier | Commande |
| --- | --- | --- |
| Backend | `back/` | `mvn clean verify` |
| Frontend | `front/` | `npm test -- --coverage --runInBand` |
| E2E | `front/` | `npm run e2e:ci` puis `npm run e2e:coverage` |

Pour les E2E, démarrer au préalable le backend avec le profil `e2e` et une variable `E2E_JWT_SECRET` dédiée ; suivre les instructions dans la documentation backend. Les scénarios sont dans `front/cypress/e2e/`.

Les rapports JaCoCo sont générés sous `back/target/site/jacoco/`. Les rapports Jest et NYC sont générés sous `front/coverage/`.

Les tests de services, de contrôleurs, de sécurité, de composants et les parcours Cypress sont présents dans le dépôt. La présence des fichiers ne garantit pas un taux de réussite ou de couverture : exécuter les commandes pour obtenir les résultats de la révision actuelle.

## Sécurité

Cette application est un projet pédagogique local. Les comptes de démonstration et les secrets de test ne doivent pas être utilisés dans un environnement partagé ou de production.

Projet pédagogique — Thierno Mawiatou Bah.
