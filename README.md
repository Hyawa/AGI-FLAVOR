# AGI FLAVOR

**AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics**

Lucas Richard dos Santos Silva — December 2026

Artigo de arquitetura/posicionamento para revisão por pares. Propõe uma arquitetura cognitiva híbrida para robótica humanóide doméstica em que a "inteligência geral" é uma propriedade *do sistema* (um "AGI flavor"), e não de um único modelo: uma camada deliberativa lenta (System 2), uma camada sensomotora rápida (System 1), memória episódica vetorial, um juiz multimodal e um kernel local de segurança.

> **Nota para revisores:** este é um artigo teórico de arquitetura. Nenhum resultado empírico é reivindicado; o texto formula hipóteses testáveis (H1–H4), um contrato JSON tipado, um plano de validação e critérios de falsificação.

## PDF para revisão por pares

A versão compilada e pronta para envio à revisão por pares está em:

[`AGI_FLAVOR_Hybrid_Cognitive_Architecture_for_Domestic_Humanoid_Robotics_2026.pdf`](AGI_FLAVOR_Hybrid_Cognitive_Architecture_for_Domestic_Humanoid_Robotics_2026.pdf)

## Estrutura do repositório

| Arquivo | Descrição |
| --- | --- |
| `AGI_FLAVOR_Hybrid_Cognitive_Architecture_for_Domestic_Humanoid_Robotics_2026.pdf` | Versão PDF do artigo (para submissão/revisão por pares) |
| `main.tex` | Fonte LaTeX do artigo |
| `referencias.bib` | Bibliografia BibTeX |
| `README.md` | Esta documentação |
| `.gitignore` | Regras para manter segredos, credenciais e artefatos de build fora do Git |

## Conteúdo do artigo

- **Arquitetura (Seção 3):** formulação formal de $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$, com separação entre deliberação assíncrona (0,5–1 Hz) e controle local (30–50 Hz).
- **Contrato JSON (Seção 4):** interface tipada e auditável entre deliberação e ação, com critério de sucesso embutido.
- **Aprendizado sem retreino contínuo (Seção 5):** juiz multimodal que consolida experiência na memória episódica, separando aprendizado cognitivo de aprendizado motor.
- **Hipóteses testáveis (Seção 3.2 e Seção 7):** H1 (desacoplamento), H2 (amortização por memória), H3 (melhoria em malha fechada) e H4 (segurança garantida pelo kernel local).
- **Roadmap de validação (Seção 7):** fases, baselines, ablations, métricas e critérios de falsificação.

## Como compilar o PDF

É necessário ter uma distribuição TeX com `pdflatex` e `bibtex` (ex.: TeX Live ou MiKTeX):

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Os arquivos gerados (`*.aux`, `*.bbl`, `*.blg`, `*.log`, etc.) são ignorados pelo `.gitignore` e não devem ser versionados.

## Segurança e credenciais

Nenhum arquivo `.env`, chave privada, token ou credencial é versionado neste repositório. O `.gitignore` bloqueia explicitamente:

- `.env`, `.env.*` (com exceção de `.env.example`), `*.env`, `.envrc`
- chaves e certificados (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa`, `id_ed25519`, `.ssh/`, `.gnupg/`)
- arquivos de credenciais de serviços (`credentials*`, `*secret*`, `service-account*.json`, `.netrc`, `.npmrc`, `.pypirc`, `.aws/credentials`)

Antes de cada commit, verifique o que será enviado:

```bash
git status --short
git diff --cached --name-only
```

Se você adicionar código de validação no futuro, use variáveis de ambiente (carregadas de um `.env` local ignorado) e forneça apenas um `.env.example` com chaves sem valores reais.

## Licença

Ainda não definida. Consulte o autor antes de redistribuir ou reutilizar o texto.
