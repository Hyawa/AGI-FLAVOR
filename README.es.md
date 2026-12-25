# AGI FLAVOR

**AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics**

Lucas Richard dos Santos Silva — Diciembre de 2026

Artículo de arquitectura y posicionamiento puesto a disposición para **revisión por pares** en formato PDF.

> **Nota para revisores:** este es un artículo teórico de arquitectura. No se reclaman resultados empíricos; el texto formula hipótesis comprobables (H1–H4), un contrato JSON tipado, un plan de validación y criterios de falsabilidad.

## Preprint para revisión por pares

[`preprint.pdf`](preprint.pdf)

Este repositorio publica únicamente el PDF; las fuentes LaTeX se mantienen localmente y no se versionan, para facilitar el intercambio y la evaluación colaborativa.

## Idiomas

- [English](README.md) (principal)
- [Português](README.pt.md)
- [Español](README.es.md)
- [中文（简体）](README.zh.md)
- [Français](README.fr.md)

## Contenido del artículo

- **Arquitectura (Sección 3):** formulación formal de $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$, con separación entre la deliberación asíncrona (0,5–1 Hz) y el control local (30–50 Hz).
- **Contrato JSON (Sección 4):** interfaz tipada y auditable entre deliberación y acción, con un criterio de éxito integrado.
- **Aprendizaje sin reentrenamiento continuo (Sección 5):** un juez multimodal consolida la experiencia en la memoria episódica, separando el aprendizaje cognitivo del aprendizaje motor.
- **Hipótesis comprobables (Sección 3.2 y Sección 7):** H1 (desacoplamiento), H2 (amortización mediante memoria), H3 (mejora en bucle cerrado) y H4 (seguridad garantizada por el núcleo local).
- **Hoja de ruta de validación (Sección 7):** fases, líneas base, ablaciones, métricas y criterios de falsabilidad.

## Seguridad y credenciales

No se versiona ningún archivo `.env`, clave privada, token ni credencial en este repositorio. El `.gitignore` bloquea explícitamente:

- `.env`, `.env.*` (excepto `.env.example`), `*.env`, `.envrc`
- claves y certificados (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa`, `id_ed25519`, `.ssh/`, `.gnupg/`)
- archivos de credenciales de servicios (`credentials*`, `*secret*`, `service-account*.json`, `.netrc`, `.npmrc`, `.pypirc`, `.aws/credentials`)

## Licencia

Aún no definida. Consulte al autor antes de redistribuir o reutilizar el texto.
