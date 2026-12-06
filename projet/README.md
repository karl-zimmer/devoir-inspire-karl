# Mémo cybersécurité INSPIRE

![Capture du mémo](docs/capture.png)

## Le problème

Les membres d'INSPIRE manipulent des données sensibles (clients, études, intervenants) avec Gmail, Drive et l'intranet, sans être formés aux risques numériques. Ce mémo rassemble en 5 minutes de lecture les bons réflexes et la marche à suivre en cas d'incident, avec des sources officielles (cybermalveillance.gouv.fr, ANSSI, Google).

**Pour qui ?** Tous les membres, en particulier les nouveaux arrivants.

## Lancer le projet

```bash
cd projet
docker compose up
```

Puis ouvrir http://localhost:8080 (dans Codespaces : onglet **Ports**, icône globe).

## Technique

Page statique en HTML et CSS, servie par nginx dans un conteneur Docker. Maquette : [docs/maquette.png](docs/maquette.png).

## Améliorations possibles

- Héberger la police Geist dans le conteneur plutôt que sur Google Fonts (vie privée des visiteurs).
- Masquer la version de nginx (`server_tokens off;`) et ajouter des en-têtes de sécurité HTTP.
- Ajouter un quiz interactif en JavaScript.