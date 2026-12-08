# CI/CD Tools and Practices - Proyecto final

Proyecto final del curso **CI/CD Tools and Practices** (IBM Skills Network / Coursera).

El servicio es una API REST en **Flask** que maneja contadores de visitas. El repositorio incluye su pipeline de integración continua en **GitHub Actions** y un pipeline de despliegue continuo en **Tekton** sobre **OpenShift**.

## Objetivo

- Proyecto final del curso de CI/CD: demostrar un **pipeline completo** sobre un servicio chico.
- **CI** con GitHub Actions (lint con flake8 y tests con pytest y cobertura) y **CD** con Tekton en OpenShift (clonado, tests, build de la imagen y despliegue).

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/health` | Estado del servicio |
| GET | `/` | Información del servicio |
| GET | `/counters` | Lista todos los contadores |
| POST | `/counters/<name>` | Crea un contador |
| GET | `/counters/<name>` | Lee un contador |
| PUT | `/counters/<name>` | Incrementa un contador |
| DELETE | `/counters/<name>` | Borra un contador |

## Correr en local

Requiere Python 3.10 o superior.

```bash
git clone https://github.com/facundogirardi/ci-cd-final-project.git
cd ci-cd-final-project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Tests con cobertura
pytest

# Lint
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics

# Levantar el servicio en http://localhost:8000
gunicorn --bind 0.0.0.0:8000 service:app
```

Con Docker:

```bash
docker build -t counter-service .
docker run --rm -p 8000:8000 counter-service
```

## Pipelines

### CI: GitHub Actions

[.github/workflows/workflow.yml](.github/workflows/workflow.yml) corre en cada push y pull request a `main`:

1. Instala las dependencias en un contenedor `python:3.12-slim`
2. Lint con **flake8**
3. Tests unitarios con **pytest** y cobertura

### CD: Tekton + OpenShift

[.tekton/tasks.yml](.tekton/tasks.yml) define el pipeline `cleanup → git-clone → flake8 + tests → buildah → deploy`, que construye la imagen y la despliega en OpenShift con `oc`. Las capturas `oc-pipelines-*.png` muestran la ejecución en el laboratorio del curso.

## Actualizacion 2026

* Flask 3.1, Werkzeug 3.1, gunicorn 27, python-dotenv 1.2, flake8 7, pylint 4, black 26 y coverage 7.17
* **nose** (sin mantenimiento e incompatible con Python 3.10+) se reemplazó por **pytest** + **pytest-cov**. La configuración está en `setup.cfg`
* El workflow de GitHub Actions usa `python:3.12-slim` y `actions/checkout@v4`, y mide la cobertura del paquete correcto (`service`)
* La imagen Docker pasó a `python:3.12-slim`

> **Nota:** el pipeline de Tekton referencia la tarea `nose` y `bin/setup.sh` instala Python 3.9: los dos dependen del laboratorio del curso y no se modificaron. Para volver a ejecutarlos en ese entorno hay que usar las versiones originales de `requirements.txt`, que siguen en el historial de git.

## Flujo de trabajo con Git

- `main` es la rama estable: siempre compila y pasa los tests.
- Cada cambio se hace en una rama corta que sale de `main`, con un prefijo según el tipo: `feat/`, `fix/`, `docs/` o `chore/`.
- Los commits son chicos y describen qué cambia y por qué (por ejemplo, `fix: redondeo de importes negativos`).
- Se abre un Pull Request contra `main`. GitHub Actions corre lint con `flake8` y los tests con `pytest` y cobertura. Se mergea solo con el CI en verde.

```bash
git switch main && git pull
git switch -c feat/mi-cambio
# cambios + tests; antes de subir, lo mismo que corre el CI:
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics
pytest
git add -A && git commit -m "feat: descripción del cambio"
git push -u origin feat/mi-cambio
gh pr create --fill
```

## Licencia

Apache License 2.0. Ver [LICENSE](LICENSE).

Plantilla original: Skills Network · © IBM Corporation 2023.

<!-- portfolio:start -->
---

### Más proyectos

Este repo forma parte de mi portfolio de **Go, Cloud (GCP), Python e IA aplicada a la modernización mainframe**.

| Proyecto | Qué hace | Stack |
|---|---|---|
| [legacy2go-ai](https://github.com/facundogirardi/legacy2go-ai) | Traduce Natural, COBOL y JCL a Go idiomático usando Claude | Go · IA |
| [mainframe-mcp](https://github.com/facundogirardi/mainframe-mcp) | Servidor MCP para que agentes de IA analicen JCL de z/OS | Python · MCP |
| [recordlayout-web](https://github.com/facundogirardi/recordlayout-web) | Diseños de registro COBOL/Natural en la web ([demo](https://recordlayout-web-copognmqpa-uc.a.run.app/#ejemplo=MOVIM.cbl)) | Go · TypeScript · Cloud Run |
| [recordlayout](https://github.com/facundogirardi/recordlayout) | CLI de diseños de registro a JSON/CSV con totales | Go |
| [gcp-mainframe-ingest](https://github.com/facundogirardi/gcp-mainframe-ingest) | Pipeline serverless GCS → Eventarc → Cloud Run → BigQuery con Terraform | Go · GCP |
| [go-scraper](https://github.com/facundogirardi/go-scraper) | Crawler concurrente con CLI y versión web en tiempo real ([demo](https://go-scraper-web-copognmqpa-uc.a.run.app)) | Go · TypeScript · Cloud Run |
| [mfconv](https://github.com/facundogirardi/mfconv) | Conversor de archivos mainframe (EBCDIC, COMP-3) a CSV/JSONL | Rust |
| [go-para-natural](https://github.com/facundogirardi/go-para-natural) | Curso de Go para programadores Natural/ADABAS | Go |

[Perfil de GitHub](https://github.com/facundogirardi) · [CV](https://storage.googleapis.com/cv-facundo-2026/CV-Facundo-Girardi.pdf) · [LinkedIn](https://www.linkedin.com/in/facundo-girardi/)
<!-- portfolio:end -->
