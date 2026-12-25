# AGI FLAVOR

**AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics**

Lucas Richard dos Santos Silva — Dezembro de 2026

Artigo de arquitetura e posicionamento disponibilizado para **revisão por pares** em formato PDF.

> **Nota para revisores:** este é um artigo teórico de arquitetura. Nenhum resultado empírico é reivindicado; o texto formula hipóteses testáveis (H1–H4), um contrato JSON tipado, um plano de validação e critérios de falsificação.

## Preprint para revisão por pares

[`preprint.pdf`](preprint.pdf)

O repositório publica apenas o PDF — as fontes LaTeX são mantidas localmente e não são versionadas, para facilitar o compartilhamento e a avaliação colaborativa.

## Idiomas

- [English](README.md) (principal)
- [Português](README.pt.md)
- [Español](README.es.md)
- [中文（简体）](README.zh.md)
- [Français](README.fr.md)

## Conteúdo do artigo

- **Arquitetura (Seção 3):** formulação formal de $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$, separando a deliberação assíncrona (0,5–1 Hz) do controle local (30–50 Hz).
- **Contrato JSON (Seção 4):** interface tipada e auditável entre deliberação e ação, com critério de sucesso embutido.
- **Aprendizado sem retreino contínuo (Seção 5):** um juiz multimodal consolida a experiência na memória episódica, separando aprendizado cognitivo de aprendizado motor.
- **Hipóteses testáveis (Seção 3.2 e Seção 7):** H1 (desacoplamento), H2 (amortização via memória), H3 (melhoria em malha fechada) e H4 (segurança garantida pelo kernel local).
- **Roadmap de validação (Seção 7):** fases, baselines, ablations, métricas e critérios de falsificação.

## Segurança e credenciais

Nenhum arquivo `.env`, chave privada, token ou credencial é versionado neste repositório. O `.gitignore` bloqueia explicitamente:

- `.env`, `.env.*` (com exceção de `.env.example`), `*.env`, `.envrc`
- chaves e certificados (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa`, `id_ed25519`, `.ssh/`, `.gnupg/`)
- arquivos de credenciais de serviços (`credentials*`, `*secret*`, `service-account*.json`, `.netrc`, `.npmrc`, `.pypirc`, `.aws/credentials`)

## Licença

Ainda não definida. Consulte o autor antes de redistribuir ou reutilizar o texto.
