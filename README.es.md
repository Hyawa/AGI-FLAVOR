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

---

**Nota al pie — Cita:** puedes citar este trabajo en tus propias investigaciones y artículos, siempre que des crédito al autor y hagas referencia a este preprint.

Para citarlo en LaTeX, añade la siguiente entrada a tu archivo `.bib`:

```bibtex
@misc{silva2026agiflavor,
  author       = {Lucas Richard dos Santos Silva},
  title        = {AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics},
  year         = {2026},
  month        = {dec},
  howpublished = {Preprint, https://github.com/Hyawa/AGI-FLAVOR}
}
```

Luego cítalo en el texto con `\cite{silva2026agiflavor}`.
