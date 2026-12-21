# Bitácora del proyecto Tienda Ágora

> Este archivo es **tuyo**: complétalo en tu fork. Una entrada por semana, enlazando evidencia (PR, runs, capturas).

## Equipo

| Integrante | Usuario de GitHub | Rol en la semana actual |
|---|---|---|
| Israel Meneses | `@eztlicoatl91` | Desarrollo, Integración y QA (individual) |

- Modalidad: individual
- Fork: https://github.com/eztlicoatl91/eiec-tienda-agora-202611
- Nube: Azure for Students (pendiente de alta) · AWS Educate (pendiente de alta)

## Diagnóstico de madurez

Evaluación inicial según el modelo de madurez de [docs/proyecto/rubrica-formativa.md](docs/proyecto/rubrica-formativa.md) (escala de `-1` Regresivo a `3` Optimizado):

| Dimensión | Nivel sem 1 | Nivel sem 4 | Nivel sem 8 | Evidencia |
|---|---|---|---|---|
| Construcción e integración | 0 (Repetible) | 1 (Consistente) |  | Sem 1: `Makefile`, `Dockerfile` y CI mínimo sin protección en `main`. Sem 4: `main` protegida (exige PR y checks obligatorios `commit-stage` + `coverage-gate`, bloquea *force push*) y CI paralelo (`lint` → `unit`/`api` → `commit-stage`) con feedback < 2 min (`#2`, `#4`, `#7`, `#9`). |
| Entornos y despliegue | -1 (Regresivo) | -1 (Regresivo) |  | Sin cambios en Bloque I: aún no existe despliegue automatizado ni entornos de staging/producción activos; la API solo se levanta localmente (se aborda en Bloque II). |
| Gestión de versiones | 0 (Repetible) | 1 (Consistente) |  | Sem 1: `APP_VERSION` y `GIT_SHA` manuales sin artefacto por commit. Sem 4: compilación única en CI generando artefacto `paquete-<sha>` (`agora-<sha>.zip`) trazable a cada commit (`#4`, `#7`). |
| Pruebas | 1 (Consistente) | 2 (Gestionado cuantitativamente) |  | Sem 1: 30 pruebas automáticas sin *quality gates*. Sem 4: 37 pruebas (`unit` + `api` en paralelo) con informes JUnit en `$GITHUB_STEP_SUMMARY`, *quality gate* obligatorio en `main` (`coverage-gate`: cobertura ≥ 95 %, actualmente 100 % en `app/`, + Ruff estricto) y análisis continuo en SonarQube Cloud (`#6`, `#7`, `#9`). |
| Configuración y datos | 0 (Repetible) | 0 (Repetible) |  | Sin cambios en Bloque I: `app/config.py` lee `APP_ENV` y `FEATURE_*` del entorno local y el estado sigue en memoria (`CartStore`); gestión de secretos y entornos reales queda para Bloque II. |

---

## Plantilla de entrada semanal

```markdown
### Semana N · AAAA-MM-DD
- Nivel alcanzado: base / intermedio / avanzado
- PR: <enlace>
- Run del pipeline: <enlace>
- Decisión técnica de la semana: qué decidimos, qué alternativa descartamos y por qué
- Un fallo que el pipeline nos detectó y cómo lo leímos
- Aprendizaje / duda para la sesión
```

## Semana 1

### Semana 1 · 2026-12-01
- **Nivel alcanzado:** intermedio (entorno local, diagnóstico de madurez, PR de registro y laboratorio de `git bisect`)
- **PR:** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/1
- **Run del pipeline:** *(agregar enlace al run en verde de `CI - fase de commit` en Actions)*
- **Decisión técnica de la semana:** Configurar entorno local en Windows con `.venv` aislado y usar ramas por semana (`semana-01/registro`) con Pull Request hacia `main` dentro del fork, descartando trabajar directamente sobre `main` para entrenar el flujo profesional desde el día 1.
- **Un fallo que el pipeline / herramienta detectó y cómo lo leímos:** En el laboratorio de `git bisect` (`scripts/lab_bisect.sh`), partiendo de `v1.0` (bueno) hasta `HEAD` (roto), la búsqueda binaria encontró el error en **3 pasos**:
  - **Commit culpable:** `"Refactoriza el cálculo del subtotal"` (modificó `precios.py` aplicando `(1 - descuento)` dos veces).
  - **Por qué su mensaje no ayudaba:** El mensaje describe una refactorización aparentemente inocua, sin mencionar ningún cambio en la lógica de descuentos; leer `git log` manualmente no delataba el error.
  - **Qué pasaría con un solo commit gigante:** `git bisect` solo señalaría ese bloque masivo y tocaría depurar a mano cientos de líneas/archivos. Con commits pequeños y atómicos, el diff culpable tiene solo 3 líneas y la causa es inmediata.
- **Aprendizaje / duda para la sesión:** Aunque el proyecto ya tiene pruebas y CI básico, todavía carece de protección en `main`, artefacto inmutable y despliegue automatizado; además, versionar scripts y configuración junto al código permite que el repositorio sea la única fuente de verdad.

## Semana 2

### Semana 2 · 2026-12-05
- **Nivel alcanzado:** intermedio
- **Protección de `main`:** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/settings/rules (exige PR, check `commit-stage` y bloquea *force push*)
- **PR rojo (cerrado):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/2
- **PR verde — producto y prueba (fusionado):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/3
- **PR compilación única (fusionado):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/4
- **Flujo de ramas elegido y por qué:** GitHub Flow (ramas cortas desde `main` por cada cambio → Pull Request con check `commit-stage` obligatorio → fusión a `main`). Se descartó Gitflow porque añade ramas permanentes (`develop`, `release`) innecesarias para un servicio pequeño y trabajo individual orientado a entrega continua.
- **Fallo que el pipeline detectó y cómo lo leí:** En el PR rojo (`#2`), al cambiar `/health` en `app/main.py`, el check `commit-stage` falló y GitHub deshabilitó el botón de merge. En el log de Actions, `Error: Process completed with exit code 1.` solo indica el paso fallido; la causa real estaba arriba en el reporte de `pytest` (`FAILED tests/api/test_api.py::test_health_endpoint_returns_ok`, donde `assert response.json() == {"status": "ok"}` falló al recibir `{"status": "falla"}`). Además, antes del PR verde (`#3`), correr `flake8` en local detectó 3 errores PEP 8 (`E302`, `E303`, `W292`) en `tests/unit/test_products.py` que se corrigieron antes de subir el código.
- **Aprendizaje / duda para la sesión:** Proteger `main` en la plataforma evita fusiones rotas de forma automática; verificar siempre que el PR apunte al propio fork y no al repo padre; leer la causa real en los logs de pruebas por encima del `exit code 1`; y aplicar compilación única para que GitHub Actions genere y publique automáticamente el artefacto `paquete-<sha>` solo cuando el pipeline pasa en verde.

## Semana 3

### Semana 3 · 2026-12-09
- **Nivel alcanzado:** intermedio
- **PR historia H1 (`GET /products/count`):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/6
- **PR pipeline paralelo e informes JUnit:** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/7
- **Run del pipeline (con informes JUnit publicados):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/actions/runs/48455473602
- **Promesa nueva de la API y pruebas que la protegen:** la API ahora promete devolver en `GET /products/count` el total actualizado del catálogo en formato `{"count": N}` con HTTP `200`. La protegen dos pruebas en distintos niveles de la pirámide: `test_count_products_matches_catalog_length` (`unit`, en `tests/unit/test_products.py`) sobre `count_products()` y `test_products_count_endpoint_returns_total` (`api`, en `tests/api/test_api.py`) sobre el contrato HTTP. Ambas comparan dinámicamente contra la longitud del catálogo en lugar de fijar `4` para evitar pruebas frágiles.
- **Decisión técnica de la semana:** (1) Declarar `@app.get("/products/count")` antes de `@app.get("/products/{product_id}")` en `app/main.py` porque FastAPI evalúa rutas en orden y la ruta dinámica capturaría `"count"` devolviendo `422`. (2) Dividir `.github/workflows/ci.yml` en `lint` → `unit` y `api` en paralelo (publicando `reports/unit.xml` y `reports/api.xml` como artefactos y tablas en `$GITHUB_STEP_SUMMARY`) y cerrar con `commit-stage` (`needs: [unit, api]`) para mantener la compilación única (`agora-<sha>.zip`) sin romper el check obligatorio de la protección de `main`.
- **Un fallo que el pipeline / herramienta detectó y cómo lo leí:** en la fase roja de TDD, `pytest -m unit` falló con `ImportError` (aún no existía `count_products`) y `pytest -m api` devolvió `422` en lugar de `200`, confirmando que `/products/{product_id}` intentaba parsear `"count"` como entero. Además, `flake8 app tests` en local detectó 6 errores PEP 8 (`F811` por imports duplicados en `tests/unit/test_products.py`, `W293` por espacios en una línea en blanco en `app/main.py` y `W292` por falta de salto de línea final en 3 archivos), corregidos antes del commit.
- **Aprendizaje / duda para la sesión:** separar las baterías con marcadores (`-m unit` y `-m api`) permite paralelizar la fase de commit y entregar informes JUnit legibles directamente en el resumen del run; además, diseñar aserciones sin acoplarse a datos exactos del catálogo reduce la fragilidad de las pruebas. Queda como puente a la semana 4 activar un *quality gate* de cobertura para evitar PRs con código sin probar.

## Semana 4 · Retrospectiva del bloque I

### Semana 4 · 2026-12-15 (actualizado 2026-12-21)
- **Nivel alcanzado:** avanzado (`Quality gate` obligatorio en `main` con cobertura al 100 %, `.github/CODEOWNERS`, Ruff en `pyproject.toml` y análisis en **SonarQube Cloud** vía GitHub Actions)
- **PR quality gate, pruebas, CODEOWNERS y Ruff:** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/pull/9
- **Workflow `Quality gate` (ejecuciones y tabla de cobertura):** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/actions/workflows/quality.yml
- **Panel de SonarQube Cloud:** https://sonarcloud.io/project/overview?id=eztlicoatl91_eiec-tienda-agora-202611
- **Protección de `main` actualizada:** https://github.com/eztlicoatl91/eiec-tienda-agora-202611/settings/rules (`commit-stage` y `coverage-gate` como *required status checks*)
- **Cobertura antes y después:**
  - **Antes:** `app/main.py` al **88 %** (7 líneas sin cubrir a propósito: `70`, `82–85` y `105–106`) y **95 % total** (`126/133` sentencias, 33 pruebas).
  - **Después:** `app/main.py` al **100 %** y **100 % total** (`134/134` sentencias en CI, 37 pruebas) tras agregar en `tests/api/test_api.py` las pruebas `test_product_detail_returns_product_when_found`, `test_get_cart_returns_items`, `test_get_missing_cart_returns_404` y `test_get_total_for_missing_cart_returns_404`.
- **Decisiones técnicas de la semana:**
  1. Fijar `COVERAGE_MIN: "95"` en `.github/workflows/quality.yml` (en lugar del `90` por defecto de la plantilla o un `100` rígido): eleva el listón tras llegar al 100 % sin volver frágil el pipeline ante código defensivo futuro.
  2. Incorporar **Ruff** (`ruff==0.17.7`, reglas `E, F, W, I, B, UP` + `ruff format --check`) configurado en `pyproject.toml` con `line-length = 110` para alinearlo con `.flake8`. Al escanear el repositorio salieron **0 avisos** con esta configuración coherente, siguiendo el enfoque del Tema 6.5 de acordar reglas alcanzables antes de convertirlas en puerta bloqueante.
  3. Crear `.github/CODEOWNERS` asignando `.github/`, `app/cart.py` y `app/main.py` a `@eztlicoatl91`. En modalidad individual se mantuvo `Required approvals = 0` en la regla de `main` para no autobloquear los merges, dejando `CODEOWNERS` validado por GitHub y listo para revisión entre pares.
  4. Integrar **SonarQube Cloud** (plan gratuito para repositorios públicos) completando `sonar-project.properties` (`sonar.organization=eztlicoatl91`, `sonar.projectKey=eztlicoatl91_eiec-tienda-agora-202611`), guardando `SONAR_TOKEN` en *Actions secrets*, desactivando *Automatic Analysis* para evitar conflictos con el escáner CI, añadiendo `push: branches: [main]` en `quality.yml` y sumando `coverage-gate` al ruleset de `main`.
- **Un fallo que el pipeline / herramienta detectó y cómo lo leí:** al probar en local la nueva prueba `test_get_cart_returns_items`, `pytest` falló con `AssertionError` (`1 failed, 36 passed`) porque `carts.items(cart_id)` en `app/cart.py` devuelve cada línea enriquecida con `name` y `subtotal`, y la prueba inicial solo esperaba `product_id` y `quantity`. Se ajustó la aserción al contrato real (`cart_id`, `product_id`, `quantity`, `subtotal == 25.0` y presencia de `name`) sin acoplarla al nombre literal del producto. Además, en la configuración inicial de SonarQube Cloud el dashboard mostraba 1.2k líneas sin cobertura por tener activo *Automatic Analysis*; al desactivarlo y ejecutar el análisis desde GitHub Actions con `coverage.xml`, pasó a analizar correctamente `app/` con la cobertura real.
- **Retrospectiva del bloque I (semanas 1 a 4):**
  - **Qué mejoró:** el repositorio pasó de un CI mínimo sin protección a un flujo completo con GitHub Flow, `main` protegida (`commit-stage` + `coverage-gate`), pipeline paralelo con informes JUnit, compilación única (`paquete-<sha>`), 100 % de cobertura en `app/`, *quality gate* con Ruff, `CODEOWNERS` y análisis estático continuo en SonarQube Cloud.
  - **Qué duele:** recordar siempre cambiar el *base repository* al fork propio al abrir PRs (GitHub propone el repositorio padre por defecto) y trabajar en modalidad individual, lo que reduce la revisión cruzada real por otra persona.
  - **Qué sigue (bloque II):** llevar el pipeline a Jenkins (Semana 5), publicar imagen Docker inmutable en GHCR y configurar GitLab CI (Semana 6), y automatizar despliegues a nube con staging, aprobaciones y rollback (Semana 7).
- **Reflexión (Tema 6):**
  - *¿Debe fusionarse un PR que pasa las pruebas pero baja la cobertura?* **A favor:** ante un *hotfix* crítico en producción, puede convenir fusionar para restaurar el servicio rápido y abrir de inmediato una tarea para reponer las pruebas. **En contra:** normalizar excepciones degrada el *quality gate* y deja lógica nueva sin protección ante regresiones; por defecto el PR debe bloquearse hasta cubrir el código nuevo.
  - *Métrica fácil de "engañar":* la cobertura de líneas (se puede alcanzar 100 % ejecutando rutas con pruebas sin aserciones útiles), generando una falsa sensación de calidad mientras se cuelan errores de negocio.

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
