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
| Construcción e integración | 0 (Repetible) |  |  | Cuenta con `Makefile`, `Dockerfile` y workflow mínimo `.github/workflows/ci.yml`, pero `main` aún no está protegida ni bloquea merges con fallos. |
| Entornos y despliegue | -1 (Regresivo) |  |  | No existe despliegue automatizado ni entornos de staging/producción activos; la API solo se levanta localmente (`uvicorn` / `docker-compose.yml`). |
| Gestión de versiones | 0 (Repetible) |  |  | Código versionado en Git y endpoint `/version` (`app/version.py`), pero `APP_VERSION` (`0.1.0`) y `GIT_SHA` (`local`) son valores manuales/por defecto sin artefacto inmutable publicado por commit. |
| Pruebas | 1 (Consistente) |  |  | 30 pruebas automáticas (21 unitarias + 9 de API) ejecutadas en cada cambio por `.github/workflows/ci.yml` con reportes `junit.xml` y `coverage.xml`; faltan *quality gates* y *smoke tests* post-despliegue. |
| Configuración y datos | 0 (Repetible) |  |  | `app/config.py` lee `APP_ENV` y feature flags (`FEATURE_*`) del entorno, pero aún no hay configuración separada por entorno real ni gestión de secretos; estado en memoria (`CartStore`). |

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
- **PR pipeline paralelo e informes JUnit:** <PEGAR_ENLACE_PR_PIPELINE>
- **Run del pipeline (con informes JUnit publicados):** <PEGAR_ENLACE_RUN_ACTIONS>
- **Promesa nueva de la API y pruebas que la protegen:** la API ahora promete devolver en `GET /products/count` el total actualizado del catálogo en formato `{"count": N}` con HTTP `200`. La protegen dos pruebas en distintos niveles de la pirámide: `test_count_products_matches_catalog_length` (`unit`, en `tests/unit/test_products.py`) sobre `count_products()` y `test_products_count_endpoint_returns_total` (`api`, en `tests/api/test_api.py`) sobre el contrato HTTP. Ambas comparan dinámicamente contra la longitud del catálogo en lugar de fijar `4` para evitar pruebas frágiles.
- **Decisión técnica de la semana:** (1) Declarar `@app.get("/products/count")` antes de `@app.get("/products/{product_id}")` en `app/main.py` porque FastAPI evalúa rutas en orden y la ruta dinámica capturaría `"count"` devolviendo `422`. (2) Dividir `.github/workflows/ci.yml` en `lint` → `unit` y `api` en paralelo (publicando `reports/unit.xml` y `reports/api.xml` como artefactos y tablas en `$GITHUB_STEP_SUMMARY`) y cerrar con `commit-stage` (`needs: [unit, api]`) para mantener la compilación única (`agora-<sha>.zip`) sin romper el check obligatorio de la protección de `main`.
- **Un fallo que el pipeline / herramienta detectó y cómo lo leí:** en la fase roja de TDD, `pytest -m unit` falló con `ImportError` (aún no existía `count_products`) y `pytest -m api` devolvió `422` en lugar de `200`, confirmando que `/products/{product_id}` intentaba parsear `"count"` como entero. Además, `flake8 app tests` en local detectó 6 errores PEP 8 (`F811` por imports duplicados en `tests/unit/test_products.py`, `W293` por espacios en una línea en blanco en `app/main.py` y `W292` por falta de salto de línea final en 3 archivos), corregidos antes del commit.
- **Aprendizaje / duda para la sesión:** separar las baterías con marcadores (`-m unit` y `-m api`) permite paralelizar la fase de commit y entregar informes JUnit legibles directamente en el resumen del run; además, diseñar aserciones sin acoplarse a datos exactos del catálogo reduce la fragilidad de las pruebas. Queda como puente a la semana 4 activar un *quality gate* de cobertura para evitar PRs con código sin probar.

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
