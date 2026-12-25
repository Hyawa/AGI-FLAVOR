# AGI FLAVOR

**AGI FLAVOR : Une architecture cognitive hybride pour la robotique humanoïde domestique à usage général**

Lucas Richard dos Santos Silva — Décembre 2026

Article d'architecture et de position mis à disposition pour **évaluation par les pairs** au format PDF.

> **Note aux évaluateurs :** il s'agit d'un article théorique sur une architecture. Aucun résultat empirique n'est revendiqué ; le texte formule des hypothèses testables (H1–H4), un contrat JSON typé, un plan de validation et des critères de réfutation.

## Prépublication pour évaluation par les pairs

[`preprint.pdf`](preprint.pdf)

Ce dépôt ne publie que le PDF : les sources LaTeX restent en local et ne sont pas versionnées, afin de simplifier le partage et l'évaluation collaborative.

## Langues

- [English](README.md) (principal)
- [Português](README.pt.md)
- [Español](README.es.md)
- [中文（简体）](README.zh.md)
- [Français](README.fr.md)

## Contenu de l'article

- **Architecture (section 3) :** formulation formelle de $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$, avec séparation entre délibération asynchrone (0,5–1 Hz) et contrôle local (30–50 Hz).
- **Contrat JSON (section 4) :** interface typée et auditable entre délibération et action, avec un critère de succès intégré.
- **Apprentissage sans réentraînement continu (section 5) :** un juge multimodal consolide l'expérience en mémoire épisodique, en distinguant apprentissage cognitif et apprentissage moteur.
- **Hypothèses testables (section 3.2 et section 7) :** H1 (découplage), H2 (amortissement par la mémoire), H3 (amélioration en boucle fermée), H4 (sécurité garantie par le noyau local).
- **Feuille de route de validation (section 7) :** phases, références, ablations, métriques et critères de réfutation.

## Sécurité et identifiants

Aucun fichier `.env`, clé privée, jeton ou identifiant n'est versionné dans ce dépôt. Le `.gitignore` bloque explicitement :

- `.env`, `.env.*` (sauf `.env.example`), `*.env`, `.envrc`
- clés et certificats (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa`, `id_ed25519`, `.ssh/`, `.gnupg/`)
- fichiers d'identifiants de services (`credentials*`, `*secret*`, `service-account*.json`, `.netrc`, `.npmrc`, `.pypirc`, `.aws/credentials`)

## Licence

Pas encore définie. Veuillez contacter l'auteur avant toute redistribution ou réutilisation du texte.
