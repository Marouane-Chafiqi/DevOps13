# Lab 13 Git : Maîtriser les Registres Docker — Docker Hub et GHCR

Dépôt : `https://github.com/lahsainiyassine/lab13-git`

Application `mon-app-devops` packagée (`Dockerfile` + `index.html`), script complet Docker Hub & GHCR (`scripts/publish-registries.sh` : `login`, `tag` semver, `push`, `rmi`, `pull`), et publication automatisée vers `ghcr.io` via `.github/workflows/ghcr-publish.yml`.

## Commandes principales

```bash
bash -n scripts/publish-registries.sh
docker build -t mon-app:dev .
docker tag mon-app:dev ghcr.io/lahsainiyassine/mon-app-devops:1.0.0
```

## Captures d'écran d'exécution

<img width="1280" height="820" alt="01-app-mon-app-devops" src="https://github.com/user-attachments/assets/af054cc6-b211-4b90-b67e-4400ac883808" />
<img width="983" height="399" alt="03-script-dockerhub-et-ghcr" src="https://github.com/user-attachments/assets/9eb45e4b-1718-4420-b49b-8a35545aee78" />
<img width="983" height="399" alt="02-workflow-ghcr-automatise" src="https://github.com/user-attachments/assets/75ae6a4b-f8cf-4c28-bb3e-1a134113f9ad" />
