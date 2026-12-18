# Guia de Memória e Contexto para IAs — Christian Mulato Dev Blog (`AGENTS.md`)

> **Destinado a:** Todas as IAs, assistentes de código e agentes autônomos (Antigravity, Cursor, Copilot, Claude Code, Gemini).  
> **Repositório:** `caracore-personal`  
> **Domínio Oficial:** `https://personal.caracore.com.br/`  
> **Data de Atualização:** 15/12/2026
> **Total de Artigos:** 278 artigos canônicos no feed (283 HTML em `docs/articles/`: 278 canônicos + 5 páginas de redirecionamento noindex — as 4 de 2027 e a de `2026_12_16_a_armadilha_do_placar.html`, trocada de data para 17/12 em 17/12/2026 —, listadas em `SKIP_NAMES` de `update_feed.py` e `update_sitemap.py`). Acervo de março de 2024 a março de 2029.
> **Status de Produção:** Ativo em `https://personal.caracore.com.br/`. SEO com JSON-LD alinhado ao guia mestre, publicado em 19/11/2026 (commit `3a847a3`); medido em 15/12/2026: feed com 278 itens e sitemap com 285 URLs. Este documento e `GUARDRAILS.md` (raiz) são a **fonte única** de governança — ver §8.

---

## 1. Visão Geral e Identidade do Blog

O **Christian Mulato Dev Blog** é o espaço editorial e técnico de Christian Mulato (Engenheiro Construtor e Arquiteto de Software). O blog não é um agregador genérico de tutoriais, mas um acervo denso de:
* **Realismo de Engenharia & Fiction-Based Technical Insights:** Ensaios que conectam lições históricas da computação corporativa com a transição atual para IA, silício e economia programável.
* **Soberania Digital e Offline-First:** Foco em persistência local, robustez de dados, transações ACID, resiliência de memória e questionamento de dependências excessivas de nuvem.
* **FinOps e Eficiência de Negócio:** Análise crítica de custos de computação, tokens, juros globais, modelos de receita por resultado e sustentabilidade de carreira técnica.

---

## 2. Estrutura de Arquivos e Pastas

```
caracore-personal/
├── docs/
│   ├── index.html            # Página inicial (revista digital: Destaques, Últimos, Séries, Leituras e Arquivo)
│   ├── ciclo-ativo.html      # Visualização exclusiva da janela do Ciclo Ativo oficial (2026-2029)
│   ├── feed.xml              # Feed RSS 2.0 completo com CDATA, enclosures exatos e RFC-822 (gerado via script)
│   ├── sitemap.xml           # Mapa do site para indexação de motores de busca
│   ├── robots.txt            # Permite rastreamento e anuncia o sitemap canônico
│   ├── CNAME                 # personal.caracore.com.br
│   ├── articles/
│   │   ├── YYYY_MM_DD_slug.html  # Artigos publicados (278 canônicos + 4 redirecionamentos noindex)
│   │   └── assets/
│   │       ├── css/          # main.css (revista digital responsiva), article.css, highlight.css
│   │       ├── js/           # main.js (clonagem editorial, fallback de imagens, filtros), article.js, analytics.js
│   │       └── img/          # Imagens hero PNG originais e derivados WebP otimizados (_IMAGE_001.webp)
│   └── editorial/            # Páginas institucionais (linha editorial, manifesto, sobre o autor)
├── update_feed.py            # Script oficial em Python para validar e regenerar docs/feed.xml atomicamente
├── update_sitemap.py         # Script oficial em Python para regenerar docs/sitemap.xml
├── linkedin_rss_auto.py      # Publica artigos alterados ou agendados por data editorial
├── linkedin_published.json   # Ledger com histórico de artigos já postados no LinkedIn
├── test_update_feed.py       # Testes automatizados de integridade, MIME, bytes e atomismo do RSS
├── test_linkedin_rss_auto.py # Testes automatizados de filtro de publicação do LinkedIn
├── README.md                 # Visão geral do repositório e esteira
├── .github/
│   └── workflows/
│       ├── publish-linkedin.yml # Workflow de testes e publicação no LinkedIn via GitHub Actions
│       └── site-health.yml      # Validação de saúde do site (testes, feed, sitemap, metadados) em push/PR, dispatch e cron semanal (0 6 * * 1)
├── GUARDRAILS.md              # Contrato compartilhado anti-lock-in e de segurança — leia com este documento
└── AGENTS.md                  # Este documento — fonte única de memória e regras para IAs
```

O deploy do GitHub Pages é feito pelo workflow automático **"pages build and deployment"** do GitHub, que **não tem arquivo no repositório** — os únicos arquivos de workflow reais são os dois acima (a alegação anterior a um `pages-build-deployment.yml` no repo estava errada; corrigida em 15/12/2026). Não existem pastas `.agents/`, `.cursor/`, `.qoder/`, `.cline/` nem `copilot-instructions.md`: a governança vive só na raiz (AGENTS.md + GUARDRAILS.md), por §8 e GUARDRAILS.md §8.

---

## 3. Padrão Obrigatório para Novos Artigos

Ao redigir e publicar novos artigos ou séries, toda IA **DEVE** seguir rigorosamente estes cinco passos:

### Passo 1: Nomenclatura e Cabeçalho do Artigo
* **Nome do arquivo:** `docs/articles/YYYY_MM_DD_nome_do_artigo.html`
* **Metadados:**
  - `<link rel="canonical" href="https://personal.caracore.com.br/articles/YYYY_MM_DD_nome_do_artigo.html" />`
  - `<meta property="og:url" content="https://personal.caracore.com.br/articles/YYYY_MM_DD_nome_do_artigo.html" />`
  - `<meta property="og:image" content="https://personal.caracore.com.br/articles/assets/img/YYYY_MM_DD_IMAGE_001.png" />`
  - `<meta name="author" content="Christian Mulato">`
  - Open Graph e Twitter Card devem ter título, descrição e imagem coerentes com a página; a descrição deve ter entre 150 e 250 caracteres.
  - Mantenha exatamente um `<meta property="article:published_time">` e um bloco JSON-LD.
  - O bloco JSON-LD usa `@graph`: um `WebPage` com `@id` `<canonical>#webpage`, `url` igual ao canonical, `name` igual ao `<title>`, `description` igual à meta description, `inLanguage` igual ao `lang` do HTML, `isPartOf` `https://personal.caracore.com.br/#website` e `publisher` `https://personal.caracore.com.br/editorial/sobre-o-autor.html#person`.
  - O artigo também declara um `BlogPosting` com `@id` `<canonical>#blogposting`, datas iguais ao nome do arquivo e à meta `article:published_time`, e `mainEntityOfPage` referenciando o `WebPage`. Autor e publisher referenciam a entidade `Person` declarada em `editorial/sobre-o-autor.html`; nunca duplique o bloco JSON-LD.

### Passo 2: Imagem Hero 16:9 (Paisagem) e Otimização WebP
* **Padrão visual:** Foto/render editorial cinematográfico, estilo realista de alta sobriedade, iluminação técnica, sem rostos humanos identificáveis e sem marcas comerciais terceiras.
* **Preservação de Formatos:** O arquivo PNG original de alta resolução (`YYYY_MM_DD_IMAGE_001.png`) deve ser mantido em `assets/img/` para compartilhamento social (`og:image`). Para o HTML e exibição rápida, deve-se gerar a versão WebP otimizada (`YYYY_MM_DD_IMAGE_001.webp`) com largura máxima de 960px:
  ```powershell
  ffmpeg -i YYYY_MM_DD_IMAGE_001.png -vf "scale='min(960,iw)':-2" -c:v libwebp -quality 78 -compression_level 6 YYYY_MM_DD_IMAGE_001.webp
  ```
* **Markup no artigo:**
  ```html
  <figure class="hero-image-frame">
      <img src="assets/img/YYYY_MM_DD_IMAGE_001.webp" alt="Descrição do tema" class="hero-image" />
      <figcaption class="hero-image-caption">Legenda descritiva com tom editorial e técnico.</figcaption>
  </figure>
  ```

### Passo 3: Dicionário Verde de Termos (`.chalkboard`) — **REGRA OBRIGATÓRIA**
Todo artigo técnico ou ensaio deve conter, antes da assinatura do autor, um quadro de lousa verde com termos técnicos e de negócios explicados em linguagem acessível para leigos e tomadores de decisão:

```html
<h2>Dicionário de Termos Técnicos e Negócios (para leigos)</h2>
<p>Conceitos fundamentais e jargões abordados no artigo explicados de forma simples e direta:</p>
<div class="chalkboard">
    <dl>
        <dt><strong>Termo Técnico ou Conceito</strong></dt>
        <dd>Explicação clara, sem jargões desnecessários, com foco no impacto de negócio e na compreensão de pessoas leigas.</dd>
        
        <dt><strong>Outro Conceito</strong></dt>
        <dd>Definição prática e contextualizada com o tema do artigo.</dd>
    </dl>
</div>
```

Regras do glossário (unificadas da memória editorial em 15/12/2026):
* Termos em **ordem alfabética estrita (A-Z)**. Divergência declarada: artigos de out–dez/2026 (ex.: 17/12) usam ordem conceitual, não alfabética; até decisão do dono, artigos novos seguem A-Z.
* Leis e metodologias fundamentais da computação citadas no glossário (Amdahl, Conway, Gunther/USL, Brewer/CAP, Fowler/Strangler Fig etc.) trazem obrigatoriamente contexto histórico com autoria e data exata de criação.
* O `.chalkboard` também serve para tabelas ASCII, checklists de maturidade técnica e diagramas.

### Passo 4: Assinatura e Navegação no Rodapé
```html
<hr style="margin: 2.5rem 0 1.5rem 0;">
<p><em><strong>Nota:</strong> Descrição do tipo de ensaio (Fiction-Based Technical Insights & Engineering Realism).</em></p>

<div class="author-signature">
    <p><strong>Christian Mulato</strong><br>
    Engenheiro Construtor</p>
    <p>&copy; YYYY Christian Mulato. Todos os direitos reservados.</p>
</div>
```
E no `<footer class="site-footer">`:
* Link para a página inicial do blog e o copyright. O ano do copyright corresponde ao ano de publicação do arquivo (ex.: `2026` ou `2027`).
* A ida e a volta entre episódios, e o índice da série, ficam **uma vez** no corpo, depois da nota. Não repetir essa navegação no rodapé.
* Séries anteriores podem conservar o rodapé antigo. Não reabrir esses HTML só para mover links.

**Variantes de assinatura** (as duas formas coexistem no acervo; unificado em 15/12/2026):
* **Padrão para artigos novos:** `author-signature` no formato acima — é o que os artigos mais recentes usam (10/12 «Depois do debate»). Exceção registrada em 17/12/2026 por decisão do dono: «A armadilha do placar» migrou para o cartão temático com assinatura **Cidadão Global**, e a linha `&copy;` passou ao `site-footer` como no artigo-espelho.
* **Cartão temático `post-footer`** com avatar `assets/img/foto_chri.jpg` e classe `author-avatar`, por série: assinatura técnica («Christian Mulato — Arquiteto de Software e Engenheiro de Sistemas»), assinatura crítica/geopolítica («Cidadão Global», ex.: «O Efeito Borboleta do Dinheiro» e, desde 17/12/2026, «A armadilha do placar») e assinatura de auditoria («Christian Mulato Autodidata», ex.: «Auditor de Sistemas»). Usando o cartão `post-footer`, não adicionar um segundo bloco `author-signature`.

### Passo 5: Atualização dos Índices, Testes e Regeneração do Feed
1. **`docs/index.html`:** Adicionar o card na respectiva seção mensal de `#arquivo`, respeitando a **ordem cronológica decrescente**. As seções de Destaques e Últimos Artigos são alimentadas dinamicamente pelo JavaScript a partir do acervo (filtrando apenas artigos com data menor ou igual a hoje).
2. **`docs/ciclo-ativo.html`:** Adicionar o link do artigo no mês correspondente do Ciclo Ativo.
3. **Executar Testes de Regressão e Regeneração:**
   ```powershell
   & "D:\onedrive\dev\.venv\Scripts\python.exe" -m unittest test_update_feed test_linkedin_rss_auto -v
   & "D:\onedrive\dev\.venv\Scripts\python.exe" "D:\onedrive\dev\caracore-personal\update_feed.py"
   & "D:\onedrive\dev\.venv\Scripts\python.exe" "D:\onedrive\dev\caracore-personal\update_sitemap.py"
   & "D:\onedrive\dev\.venv\Scripts\python.exe" "D:\onedrive\dev\caracore-personal\tools\validate_social_metadata.py"
   ```

---

## 3.1 Arquitetura da Página Inicial (Revista Digital Moderna)

A página inicial (`docs/index.html`) foi reprojetada com estética de revista digital e alta densidade visual:

1. **Seções Principais:**
   * **Destaques (`#destaques` / `#featuredGrid`):** Exibe os 3 artigos mais recentes em formato editorial widescreen, com imagem de destaque ocupando 65–75% do card e efeito suave de gradiente.
   * **Diretriz do Ciclo Editorial (2026–2027):** Manifesto institucional posicionado como respiro de leitura entre os destaques e os últimos artigos.
   * **Últimos Artigos (`#ultimos-artigos` / `#latestGrid`):** Grade responsiva com 6 artigos recentes.
   * **Séries (`#series`):** Mosaico visual com as seis principais séries editoriais, fornecendo links diretos que filtram a categoria e rolam a tela suavemente para o acervo.
   * **Leituras Essenciais (`#mais-lidos` / `#popularGrid`):** Curadoria editorial fixa representativa de séries fundamentais (*Horizonte do Essencial*, *Do RPA ao Silício*, *Além do Hype*), rotulada com precisão sem inventar métricas falsas de cliques.
   * **Arquivo Geral (`#arquivo`):** Catálogo cronológico completo com todo o acervo (281 cards medidos em 15/12/2026; o número muda a cada artigo novo), filtro dinâmico por categoria/série e busca textual.

2. **Regra Temporal Obrigatória (Data Limite de Destaques e Últimos):**
   * Os **Destaques** e **Últimos Artigos** selecionam **estritamente artigos com data no nome do arquivo menor ou igual à data de hoje no fuso `America/Sao_Paulo`** (`YYYY-MM-DD <= today`).
   * Artigos com datas futuras (ex.: séries e lições de 2027, 2028 e 2029) **permanecem integralmente preservados no Arquivo (`#arquivo`), nas páginas de séries e nos resultados de busca**, mas não ocupam os slots de capa contemporânea da revista digital.

3. **Estratégia de Performance e Resiliência de Imagens:**
   * **Imagens WebP Primárias:** A home carrega versões WebP de 960px com `loading="lazy"` e `decoding="async"`. O primeiro card de destaque e o logotipo usam `loading="eager"` e `fetchpriority="high"`.
   * **Fallback Progressivo:** Caso o navegador ou rede falhe ao carregar o WebP, o evento `error` tenta automaticamente o PNG original (`.src.replace(/\.webp$/, '.png')`). Se o PNG também falhar, a imagem é removida com segurança e o card aplica a classe `.article-card--no-cover`. Todos os clones gerados herdam essa resiliência.
   * **Renderização Eficiente do Arquivo:** O CSS aplica `content-visibility: auto` e `contain-intrinsic-block-size: auto 2000px` nas seções mensais de `#arquivo`, garantindo que os cards do acervo não bloqueiem a thread principal do navegador.

4. **Resolução da Capa dos Cards — artigo antes da data (regra obrigatória):**
   * Os cards da home não trazem `<img>` no HTML: `docs/articles/assets/js/main.js` cria a capa derivando o nome do arquivo do artigo. A ordem de resolução é **`coverByArticle[slug]` → `coverFallbacks[data]` → `<data>_IMAGE_001`**.
   * Quando **dois ou mais artigos dividem a mesma data** e cada um tem imagem própria (`_IMAGE_002`, `_003`…), todos precisam de entrada em `coverByArticle`. A regra por data sozinha manda todos para o `_IMAGE_001` e repete a mesma capa na home — foi o defeito corrigido em 15/11/2026 (trilogia de 14/11 com 001–004 e os dois pares de 23/04 e 30/04; commit `98f57d8`).
   * Regra de ouro: **a capa do card deve ser a mesma imagem que o artigo usa como hero**. Ao publicar um artigo novo que divide data com outro, inclua a linha em `coverByArticle` antes de commitar.

### Padrão obrigatório para citações de artigos internos
Quando um artigo citar outro texto do próprio blog, a referência deve seguir sempre este formato:

```html
<h2>Fontes e referências</h2>
<ul>
  <li><strong>Artigo relacionado:</strong> <a href="2025_09_28_hub_local_de_integracao_para_pequenas_cidades.html">Hub local de integração para pequenas cidades</a> — visão inicial e contexto conceitual do tema.</li>
</ul>
```

Regras:
- Usar o título legível do artigo em vez do nome do arquivo bruto.
- Manter a palavra `Fonte`, `Artigo relacionado` ou `Referência` em negrito na mesma linha.
- Evitar URLs em texto puro e evitar nomes de arquivo sem contexto.
- Quando houver mais de uma referência, manter a lista em ordem de relevância e com a mesma estrutura em todos os artigos.

---

## 4. Séries Temáticas Registradas no Acervo

| Período | Série | Foco Temático |
|---|---|---|
| **Out/2026** | **O Efeito Borboleta do Dinheiro** | Trilogia: política monetária chinesa, quebra do oligopólio automotivo brasileiro e a bateria sobre rodas (V2G, tarifa binômica). Calendário 10, 13 e 18/10/2026. |
| **Nov/2026** | **A Evolução Cíclica da TI** | Trilogia do servidor clássico (JSF/JSP) ao fim do CRUD e à web para agentes autônomos. |
| **Nov/2026** | **O Silêncio na Escala** | Dois episódios (02 e 26/11): gravidade institucional, silêncio operacional e o atalho de engenharia que a ata não registra. A instituição não é nomeada. |
| **Jan-Mar/2029** | **Economia Programável** | Pós-graduação de 2029: Drex, CBDCs, tokenização de ativos reais (RWA), BIS e BRICS Pay. |
| **Jan-Mar/2028** | **Auditor de Sistemas** | Pós-graduação de 2028: Governança de TI (COBIT/CRISC), perícia forense (ISO 27037) e compliance fiscal. |
| **Nov-Dez/2027** | **Blindagem de Sistemas** | Pós-graduação de 2027: Engenharia de riscos, resiliência de memória com Rust, mitigação na JVM e eBPF. |
| **Out-Nov/2027** | **A Ilusão da Interface** | Crítica sobre petrodólar, desindustrialização e economia da atenção. |
| **Jul-Set/2027** | **Do Silício ao Chão de Fábrica** | Soberania de dados híbrida e telemetria offline-first na indústria real. |
| **Mai-Jun/2027** | **Além do Hype** | Análise matemática e financeira entre monolitos modulares e microsserviços. |
| **Mai-Jul/2027** | **O Novo Tabuleiro do Mundo** | Geopolítica de IA, data centers locais e soberania energética. |
| **Set-Nov/2026** | **Do RPA ao Silício** | Automação cognitiva, sistemas operacionais e geopolítica do silício. |
| **Out-Dez/2026** | **A Ilusão Informatizada** | Crítica sobre tokens, excesso de conteúdo e vácuo de responsabilidade. |
| **Ago-Set/2026** | **Recolocação Java** | Testes práticos de arquitetura e decisões de engenharia sob pressão. |
| **Jun-Ago/2026** | **Horizonte do Essencial** | Hardware local, sustentabilidade de código e limites de escala. |
| **Abr-Jul/2026** | **Protocolo de Lucerna** | Segurança corporativa em legados e conformidade técnica. |

### Slugs das séries (filtro `index.html` e nomes de ficheiro)

| Série | Índice / chamada | Slug filtro (`index.html`) | Slug ficheiros |
|-------|------------------|----------------------------|----------------|
| Brasil, SDK e Soberania | `2026_02_15_serie_brasil_sdk_soberania_index.html` | `serie-brasil-sdk` | `serie_brasil_sdk_soberania_epNN` |
| Depois do debate | `2026_10_06_serie_depois_do_debate_carreira_index.html` | `serie-debate-carreira` | `serie_depois_do_debate_carreira_*` |
| O Efeito Borboleta do Dinheiro | `2026_10_10_serie_o_efeito_borboleta_do_dinheiro_chamada.html` | `serie-efeito-borboleta` | `o_efeito_borboleta_do_dinheiro_parte_*` |
| A Ilusão Informatizada | `2026_09_30_serie_ilusao_informatizada_index.html` | `serie-ilusao-informatizada` | `serie_ilusao_informatizada_epNN` / epílogo |
| O Mito da Eficiência | `2026_12_15_serie_mito_eficiencia_ia_silicio_index.html` | `serie-mito-eficiencia` | `serie_mito_eficiencia_ia_silicio_epNN` |
| Protocolo de Lucerna | `2026_04_20_serie_protocolo_lucerna_index.html` | `serie-lucerna` | `protocolo_lucerna_epNN` |
| Recolocação Java | `2026_08_10_serie_recolocacao_java_teste_pratico_index.html` | `serie-recolocacao-java` | `serie_recolocacao_java_teste_pratico_epNN` |
| Horizonte do Essencial | `2026_06_05_serie_horizonte_essencial_chamada.html` | `serie-horizonte-essencial` | `horizonte_essencial_epNN` |
| As Redes Invisíveis | `2027_02_12_serie_redes_invisiveis_index.html` | `serie-redes-invisiveis` | `serie_redes_invisiveis_epNN` |
| O Novo Tabuleiro do Mundo | `2027_05_02_serie_novo_tabuleiro_index.html` | `serie-novo-tabuleiro` | `serie_novo_tabuleiro_epNN` |
| Além do Hype | `2027_05_05_serie_alem_hype_monolitos_microservicos_index.html` | `serie-alem-hype` | `serie_alem_hype_monolitos_microservicos_epNN` |

O filtro casa via `includes()` em `docs/articles/assets/js/main.js` (`categoryFilter` + `data-category-slug`); série nova exige `<option>` novo no filtro e no cartão do artigo.

### Série O Mito da Eficiência (dez/2026 – jan/2027)

* Título: *O Mito da Eficiência — IA, Silício e a Realidade Além da Nuvem*. 5 artigos (~8 min): hardware/VRAM → legado → bancos vetoriais → Jevons → sidecar/Alice.
* Cronograma: índice 15/12; ep01 22/12; ep02 29/12/2026; ep03 05/01; ep04 12/01; ep05 19/01/2027.
* Hero do índice e `og:image`: reutiliza `2026_12_22_IMAGE_001.png` (exceção de índice). PNG por episódio: data do HTML → `YYYY_MM_DD_IMAGE_001.png`.
* **Não** citar ficheiros internos de prompts na chamada pública da série.

### Artigos avulsos agendados (janeiro/2027)

* **24/01/2027** `2027_01_24_a_mesa_dos_gigantes.html` — conto avulso: *A Mesa dos Gigantes: O Conto dos Não Convidados na Era dos Ativos* (realismo fantástico/sátira sobre abismo geracional, moradia e geopolítica). Hero: `2027_01_24_IMAGE_001.png`. Slugs: `ia mercado carreira`.
* **30/01/2027** `2027_01_30_a_paciencia_da_semeadura.html` — artigo avulso: *A Paciência da Semeadura: O Tempo Real da Engenharia contra o Imediatismo da IA* (ritmo de maturação de software vs imediatismo). Hero: `2027_01_30_IMAGE_001.png`. Slugs: `desenvolvimento carreira ia`.

### Linha editorial AutoCAD → IA (avulsos)

* 03/07/2025 `2025_07_03_da_prancheta_ao_prompt_o_futuro_da_criacao_de_softwares_com_inteligencia_artificial.html` (origem: prancheta → prompt; arquiteto vs digitador) e 02/06/2026 `2026_06_02_do_autocad_a_inteligencia_artificial_o_programador_esta_se_tornando_um_novo_tipo_de_projetista.html` (aprofundamento: faculdade 1994, nexialismo, commodity de código, 5 competências, cobrança por resultado). O HTML de 02/06 tem nota no topo com link relativo para jul/2025.
* Temas próximos (não duplicar sem necessidade): `2026_05_08_o_pendulo_da_tecnologia_...` (RAD/CASE, curadoria de soluções) e a série **Depois do debate** (IA e carreira).

### Série O Efeito Borboleta do Dinheiro (10–18/10/2026)

Integrada e publicada em produção em 12/10/2026. Quatro HTML publicados.

| Peça | Arquivo | Data |
|---|---|---|
| Chamada | `2026_10_10_serie_o_efeito_borboleta_do_dinheiro_chamada.html` | 10/10 |
| Parte 1 | `2026_10_10_o_efeito_borboleta_do_dinheiro_parte_1_da_canetada_em_pequim_a_tomada_da_sua_casa.html` | 10/10 |
| Parte 2 | `2026_10_13_o_efeito_borboleta_do_dinheiro_parte_2_a_invasao_silenciosa_e_a_quebra_do_oligopolio_no_brasil.html` | 13/10 |
| Parte 3 | `2026_10_18_o_efeito_borboleta_do_dinheiro_parte_3_a_bateria_sobre_rodas_e_o_contra_ataque_do_sistema.html` | 18/10 |

- Filtro da home: `serie-efeito-borboleta`.
- Assinatura visível: cartão `post-footer` só com **Cidadão Global**. Sem segundo bloco `author-signature` e sem cargo nesse cartão.
- Navegação no corpo, depois da nota: Parte 1 segue para a Parte 2; a Parte 2 liga a Parte 1 e a Parte 3; a Parte 3 volta para a Parte 2. O índice fica na nota. O `site-footer` fica com Início do blog e o copyright.
- Capas PNG 2752×1536 e versões WebP otimizadas: `2026_10_10_IMAGE_001.webp` (chamada e Parte 1), `2026_10_13_IMAGE_001.webp`, `2026_10_18_IMAGE_001.webp`.
- Home e ciclo ativo, no dia 10/10, listam a Parte 1 e depois a chamada. O feed, no empate de data, lista a chamada primeiro.
- O rascunho `docs/articles/2026_10_10_artigo_novo.txt` fica fora do índice, do feed e do sitemap.

### Série O Silêncio na Escala (02 e 26/11/2026)

Integrada e publicada em produção em 12/10/2026. Três HTML publicados.

| Peça | Arquivo | Data | Capa |
|---|---|---|---|
| Chamada | `2026_11_02_serie_o_silencio_na_escala_chamada.html` | 02/11 | `2026_11_02_IMAGE_001.png` / `.webp` |
| Episódio 1 | `2026_11_02_o_silencio_na_escala_ep01.html` | 02/11 | a mesma capa da chamada |
| Episódio 2 | `2026_11_26_o_silencio_na_escala_ep02.html` | 26/11 | `2026_11_26_IMAGE_001.png` / `.webp` |

- Filtro da home: `serie-silencio-escala`.
- Assinatura: `author-signature` com Christian Mulato, Engenheiro Construtor. O `site-footer` fica com Início do blog e o copyright.
- Navegação no corpo, depois da nota: o episódio 1 aponta o episódio 2; o episódio 2 volta ao episódio 1. O índice fica na nota e na chamada.
- Capas PNG 2752×1536 e versões WebP 960px.
- Home e ciclo ativo, no dia 02/11, listam o episódio 1 e depois a chamada no `#arquivo`. Como as datas são de novembro/2026, elas aparecem nos destaques apenas quando a data real for atingida.
- O rascunho `docs/articles/2026_11_02_artigo.txt` fica fora do índice, do feed e do sitemap. Não publicar nome de instituição, salário nem contrato.
- O episódio 2 referencia, em **Fontes e referências**, o artigo de 10/09/2026 *Desmistificando a Inteligência Artificial nas Corporações*. A série é o relato de campo daquele desenho (modelo de um lado, execução local do outro, MCP no meio).

---

## 5. Estado Operacional Atual (atualizado em 15/12/2026)

- Aplicação LinkedIn: **«Blog Dev»**, registrada em 10/11/2026. Divergência não verificada: registros anteriores (12/10/2026) nomeiam **«Christian Mulato's Blog»**; conferir no portal de desenvolvedores do LinkedIn antes de alterar qualquer um dos nomes.
- Produtos LinkedIn provisionados: **Share on LinkedIn** e **Sign In with LinkedIn using OpenID Connect**.
- Escopos autorizados: `openid`, `profile`, `email` e `w_member_social` (este com validade de 60 dias).
- Secrets de repositório configurados no GitHub: `LINKEDIN_ACCESS_TOKEN` e `PERSON_URN`. Nunca registrar seus valores nesta memória, em commits ou em logs. O URN do app é pairwise por app: o URN de outro app Cara Core não serve aqui e retorna 403 silencioso se trocado.
- Workflows validados com sucesso no GitHub Actions:
  * **Publicar artigo no LinkedIn (`publish-linkedin.yml`):** Executa a suíte de testes (`test_update_feed` e `test_linkedin_rss_auto`), atualiza feed/sitemap e publica artigos alterados ou previstos para a data editorial do dia.
  * **Saúde do site (`site-health.yml`):** Valida o site em push/PR que tocam `docs/**` ou os scripts, em `workflow_dispatch` e no cron semanal (`0 6 * * 1`).
  * **Deploy do Pages:** workflow automático do GitHub ("pages build and deployment"), sem arquivo no repositório.
- Testes automatizados locais:
  * `python -m unittest test_update_feed test_linkedin_rss_auto -v` (22 testes passando, medido em 15/12/2026; o registro anterior de 23 testes em 14/11/2026 está vencido).
- O `LINKEDIN_ACCESS_TOKEN` tem validade limitada (~2 meses). O token gerado em 10/11/2026 expira **~09/01/2027** — renovar até **05/01/2027** (gerador: https://www.linkedin.com/developers/tools/oauth/token-generator, marcar os escopos). Quando expirar, gerar novo token e substituir somente o Secret no GitHub.
- O `PERSON_URN` normalmente permanece estável para o mesmo perfil.

### Publicações verificadas em 14/11/2026

O GitHub Pages respondeu HTTP 200 para os dois artigos, e os logs dos workflows confirmam publicação no LinkedIn com `DRY_RUN=false`:

| Artigo | Data editorial | Workflow | LinkedIn |
|---|---:|---:|---|
| [Ato I (1990–2012): A Era dos Fundamentos](https://personal.caracore.com.br/articles/2026_11_19_serie_evolucao_ciclica_ti_ato01_passado.html) | 19/11/2026 | `43594621070` | `urn:li:share:7527345675974635520` |
| [Ato II (2010–2024): A Nuvem e a Ilusão das Camadas](https://personal.caracore.com.br/articles/2026_11_23_serie_evolucao_ciclica_ti_ato02_presente.html) | 23/11/2026 | `43594730483` | `urn:li:share:7527346023921479680` |

Por solicitação do dono, os dois posts foram publicados antecipadamente em 14/11, antes das datas editoriais do blog. O workflow publica imediatamente; não agenda publicações.

**Conferência do ledger:** estas entradas estavam registradas antes como publicadas, mas o dono confirmou que ainda não haviam sido lançadas. A execução antiga `34722217279` (12/09) era `DRY_RUN=true` para outro artigo, portanto não comprovava essas publicações. Os dois lançamentos foram feitos com `force=true` e `DRY_RUN=false`; o ledger foi então atualizado pelo workflow. Para confirmar lançamentos futuros, conferir no log a linha `Artigo publicado no LinkedIn` e o URN; não confiar isoladamente em entradas legadas sem essa evidência.

### Agenda LinkedIn ativa a partir de 14/11/2026

O workflow `publish-linkedin.yml` (`39bfebb`) está ativo em `master`, com publicação agendada às 07h30 `America/Sao_Paulo`. A seleção compara a data editorial do nome do arquivo com a data local e só aceita datas entre 15/11 e 31/12/2026; pushes não publicam antes do dia editorial. O horário de início pode atrasar por fila do GitHub Actions.

| Data editorial | Arquivo | Estado |
|---|---|---|
| 16/11/2026 | `2026_11_16_serie_evolucao_ciclica_ti_chamada.html` | Agendado |
| 19/11/2026 | `2026_11_19_serie_evolucao_ciclica_ti_ato01_passado.html` | Já publicado antecipadamente em 14/11 |
| 23/11/2026 | `2026_11_23_serie_evolucao_ciclica_ti_ato02_presente.html` | Já publicado antecipadamente em 14/11 |
| 26/11/2026 | `2026_11_26_o_silencio_na_escala_ep02.html` | Mantido fora da agenda por decisão do dono; ledger indica publicação anterior, mas a evidência do post não foi confirmada |
| 27/11/2026 | `2026_11_27_serie_evolucao_ciclica_ti_ato03_futuro.html` | Agendado |
| 30/11/2026 | `2026_11_30_serie_ilusao_informatizada_ep04.html` | Agendado |
| 05/12/2026 | `2026_12_05_serie_ilusao_informatizada_epilogo.html` | Agendado |
| 10/12/2026 | `2026_12_10_serie_depois_do_debate_carreira_conclusao.html` | Agendado |
| 15/12/2026 | `2026_12_15_serie_mito_eficiencia_ia_silicio_index.html` | Agendado |
| 17/12/2026 | `2026_12_17_a_armadilha_do_placar.html` | Artigo **renomeado e re-datado de 16/12 para 17/12/2026** (capas `_IMAGE_001` incluídas); a URL velha `2026_12_16_a_armadilha_do_placar.html` ficou como página de redirecionamento noindex, em `SKIP_NAMES`. **Publicado na esteira em 17/12 às 23:58:08Z** por `workflow_dispatch` (c3a4478, run `completed/success`, sem `force`): `urn:li:share:7539479073337712640`, copy = título + meta description + card com capa da `og:image` (0 falhas de upload no log). **Troca registrada pelo dono na mesma noite (medido ~21:11 BRT de 17/12): o post da esteira foi EXCLUÍDO e a copy curada de `linkedin_2026_12_17_a_armadilha_do_placar.md` (2.372/3.000 caracteres) foi PUBLICADA À MÃO com o link no primeiro comentário.** Prova pública desta leitura: perfil via `curl -L` com UA de navegador deu **0** ocorrências de "armadilha"/"placar" e nenhuma `DiscussionForumPosting` — vale a ressalva de instrumento da casa (visão de visitante sai por cache/login-wall; 0 = não visível a este instrumento; prova definitiva é o perfil logado do dono). O `urn:li:share:7539479073337712640` fica no registro como id de post **morto**. **A entrada em `linkedin_published.json` (:190) é mantida de propósito** — o post que ela registrava foi excluído, mas a linha continua como guarda de autopublicação (push em `docs/articles/**` sai "Ja publicado; ignorando"); republicar pela esteira só com `workflow_dispatch` e `force=true`. Registro datado de 16/12 mantido: o post manual anunciado às 22h34 BRT não se confirmou (leituras de 22h41/22h46 deram 0 ocorrências). O dia 17 segue fora dos crons do workflow (12: 5, 10, 15, 22, 29) — não alterar o cron para incluir este artigo |
| 22/12/2026 | `2026_12_22_serie_mito_eficiencia_ia_silicio_ep01.html` | Agendado |
| 29/12/2026 | `2026_12_29_serie_mito_eficiencia_ia_silicio_ep02.html` | Agendado |

As oito páginas agendadas responderam HTTP 200. Marcações antigas de 12/09 para esses oito artigos foram removidas de `linkedin_published.json`, para não bloquearem os posts; o ledger é atualizado após publicação bem-sucedida. Ato I e Ato II têm publicação confirmada pelos Actions `43594621070` e `43594730483` e URNs registrados acima.

### Republicações registradas (trilogia A Engenharia do Choque Controlado)

Os quatro artigos foram antecipados para 14/11/2026, com imagens, e publicados no LinkedIn no mesmo dia. O dono determinou que sejam **relançados nas datas editoriais originais**, em abril e maio de 2027. O registro fica em `linkedin_republicacoes.json` (data → arquivos) e é a **única** exceção ao bloqueio de datas fora da janela de 2026: no modo agendado, o script publica os artigos do dia **e** os relançamentos registrados, ignorando o ledger somente para eles.

| Data | Artigo | Estado |
|---|---|---|
| 20/04/2027 | `2026_11_14_serie_engenharia_urgencia_chamada.html` | Relançamento registrado |
| 26/04/2027 | `2026_11_14_serie_engenharia_urgencia_ep01.html` | Relançamento registrado |
| 06/05/2027 | `2026_11_14_serie_engenharia_urgencia_ep02.html` | Relançamento registrado |
| 16/05/2027 | `2026_11_14_serie_engenharia_urgencia_ep03.html` | Relançamento registrado |

O workflow `publish-linkedin.yml` ganhou os crons `30 7 20,26 4 *` e `30 7 6,16 5 *` (07h30 `America/Sao_Paulo`). Os endereços antigos (`2027_04_20_*`, `2027_04_26_*`, `2027_05_06_*`, `2027_05_16_*`) são páginas de redirecionamento para os atuais, então links antigos continuam válidos.

**Pré-requisito na data:** o `LINKEDIN_ACCESS_TOKEN` vale cerca de 2 meses. Se estiver vencido em 2027, o relançamento falha e precisa ser feito à mão com `workflow_dispatch` (`force=true`, `dry_run=false`) depois de renovar o Secret. A imagem de capa é a mesma dos artigos (`2026_11_14_IMAGE_001..004.png`).

**Segundo pré-requisito:** o GitHub desativa workflow agendado depois de 60 dias sem atividade no repositório. Como há publicações previstas para dezembro/2026, a agenda chega viva a abril/2027; se o repositório ficar parado mais de 60 dias antes de uma data, reativar em Actions → "Publicar artigo no LinkedIn" → "Enable workflow" e conferir com `workflow_dispatch` (`dry_run=true`).

## 6. Automação de Publicação no LinkedIn

1. O workflow `.github/workflows/publish-linkedin.yml` é acionado por `push` nas branches `master` ou `main` quando houver alteração em `docs/articles/**`, por `workflow_dispatch` e pelas datas do calendário de 2026.
2. Às 07h30 `America/Sao_Paulo`, o modo agendado seleciona os artigos cuja data no nome corresponde ao dia atual. O código bloqueia datas fora de 15/11–31/12/2026, exceto os relançamentos registrados em `linkedin_republicacoes.json`; o início do job pode atrasar na fila.
3. Em pushes, `linkedin_rss_auto.py` usa `GITHUB_BEFORE` e `GITHUB_SHA` para identificar arquivos adicionados ou modificados e não publica antecipadamente artigos dentro da janela agendada. `workflow_dispatch` é imediato, não é uma ferramenta de agendamento.
4. **Filtro de Segurança:** O script ignora expressamente arquivos dentro de `docs/articles/assets/` (como `README.html`), garantindo que apenas artigos reais na raiz de `docs/articles/` sejam avaliados.
5. O script aceita Markdown com frontmatter YAML e também os artigos HTML existentes. Para Markdown, a extensão `.md` é convertida para `.html` na URL pública.
6. O histórico fica em `linkedin_published.json`. Entradas existentes são ignoradas salvo `force=true` ou relançamento registrado para o dia; registros só são gravados após publicação real, não em `DRY_RUN`.
7. A publicação usa `POST https://api.linkedin.com/rest/posts`, o escopo `w_member_social` e uma chave de idempotência derivada do commit e da URL (`X-RestLi-Idempotency-Key`, header `LinkedIn-Version: 202601`).
8. **Imagem do card:** o `og:image` do artigo sobe pela Images API do LinkedIn (`initializeUpload` → PUT) e vira `thumbnail` do post; falha de upload não bloqueia a publicação. O log registra o `urn:li:share` do post (`x-restli-id`) para validação externa.
9. **Regras da API:** sem URL solta no texto do post (o markdown do LinkedIn corrompe `_` — ver `escape_linkedin_text` no script); o token é write-only (GET de posts é bloqueado); tokens e URN só como Secret do repositório — nunca em chat, argv, commits ou arquivos versionados.
10. **`workflow_dispatch` publica na hora** (não agenda); `dry_run` tem padrão `true` e `force=true` ignora o ledger — só usar com autorização do dono e depois de conferir o histórico em `linkedin_published.json`.

## 7. Checklist de Verificação para IAs

Antes de finalizar qualquer tarefa no blog, valide os itens:
- [ ] O artigo possui data no formato `YYYY_MM_DD_*.html`.
- [ ] A imagem 16:9 está associada em `assets/img/`:
  - PNG original em `assets/img/YYYY_MM_DD_IMAGE_001.png` para `og:image`.
  - Derivado WebP otimizado gerado com FFmpeg em `assets/img/YYYY_MM_DD_IMAGE_001.webp` e referenciado no `<figure>`.
- [ ] O **Dicionário Verde (`.chalkboard`)** está presente com termos e definições para pessoas leigas.
- [ ] A navegação da série existe uma vez, no corpo. O `site-footer` leva ao início do blog.
- [ ] O `docs/index.html` e `docs/ciclo-ativo.html` foram atualizados na ordem cronológica decrescente.
- [ ] Os testes automatizados foram executados e passaram com sucesso:
  ```powershell
  python -m unittest test_update_feed test_linkedin_rss_auto -v
  ```
- [ ] O `python update_feed.py` e `python update_sitemap.py` foram executados e `docs/feed.xml` / `docs/sitemap.xml` foram atualizados com sucesso.
- [ ] `python tools/validate_social_metadata.py` passou para todas as URLs do sitemap, sem JSON-LD duplicado, IDs sem nó correspondente ou divergência entre canonical e WebPage.
- [ ] As regras temporais da home foram respeitadas (apenas artigos `<= hoje` nos destaques e últimos dinâmicos).
- [ ] Se o artigo novo divide a data com outro e usa imagem própria (`_IMAGE_002+`), há entrada em `coverByArticle` no `main.js` e a capa do card confere com o hero do artigo.

---

## 8. Governança agnóstica de ferramenta (anti-lock-in)

1. **Fonte única:** este `AGENTS.md` e o `GUARDRAILS.md` na raiz concentram todas as regras de governança, editoriais, do pipeline do LinkedIn e de validação. Qualquer IA (Cursor, Copilot, Claude, Gemini, Qoder, Antigravity ou outra) colabora lendo apenas estes dois arquivos da raiz.
2. **Proibido** criar ou manter regras em pastas ocultas ou proprietárias de ferramentas (`.agents/`, `.cursor/`, `.qoder/`, `.cline/`, `.github/copilot-instructions.md` ou similares). Em 15/12/2026, `.agents/AGENTS.md` e os três `.cursor/rules/*.mdc` foram mesclados neste documento e removidos do repositório.
3. Se um agente encontrar conteúdo de governança fora da raiz, **mesclar na raiz e remover** o arquivo duplicado; em caso de conflito de conteúdo, reportar ao dono do negócio em vez de reescrever sozinho.
4. **Git:** proibido `git add .` e `git add -A`; só caminhos explícitos entram no lote. Proibido `git reset --hard`, `git clean`, `--force` e reescrita de história publicada. Push, tags e releases só por pedido explícito do dono (detalhes em `GUARDRAILS.md`).
5. Higiene de entrega: UTF-8 sem BOM, sem `U+FFFD`, `git diff --check` aprovado e mensagem de commit em ASCII puro.

### Gates de validação obrigatórios antes de finalizar qualquer lote

```powershell
& "D:\onedrive\dev\.venv\Scripts\python.exe" -m unittest test_update_feed test_linkedin_rss_auto -v
& "D:\onedrive\dev\.venv\Scripts\python.exe" "D:\onedrive\dev\caracore-personal\tools\validate_social_metadata.py"
git diff --check
```

## 9. Regras de publicação, datas e colisões

1. **Intervalo entre publicações:** mínimo de **10 dias** entre artigos da mesma série ou postagens subsequentes, para espaçamento editorial.
2. **Restrição de início de mês:** proibido publicar artigos nos **primeiros 5 dias de qualquer mês** — período reservado para as redes sociais do autor.
3. **Página de índice/chamada:** publicada exatamente **10 dias antes do Episódio 1**, contendo a grade descritiva de todos os episódios programados.
4. **Isolamento de linha do tempo (prevenção de colisões):** séries concorrentes no mesmo mês rodam em dias diferentes da semana. «Além do Hype» ocupa quintas-feiras e «O Novo Tabuleiro do Mundo» quartas-feiras.

## 10. Tom editorial e ênfases no texto

1. **Estilo narrativo:** tom sênior, sóbrio e técnico. Jargões de negócios modernos e siglas corporativas ("cognitivo", "mindset") ficam fora do corpo principal; preferir termos clássicos consagrados do português. Siglas e leis específicas ficam na lousa do glossário.
2. **Ênfase:** não usar asteriscos de markdown (`**`) em HTML; usar sempre `<strong>`.
3. **Ironia e mentoria (ajuste de rota 2027):** a acidez irônica e sarcástica contra tecnocracia, "teatro ágil" corporativo e economia especulativa de fumaça só se volta a níveis sistêmicos e estruturais; com novos desenvolvedores em início de carreira a postura é sempre de **mentoria e proteção**.
4. **Emojis:** proibidos emojis decorativos ou infantilizados em títulos, kichers e corpo dos artigos.
5. **Assinatura:** conforme as variantes do Passo 4 (padrão `author-signature` nos artigos novos; cartões `post-footer` temáticos por série).

## 11. Ativos e marcação dos artigos (`docs/articles/`)

* **Caminhos (relativos ao `.html` do artigo):** CSS em `assets/css/` (`main.css`, `article.css`, `highlight.css`), JS em `assets/js/` (`main.js`, `article.js`), imagens em `assets/img/`. Folhas e scripts novos nascem nesses diretórios, nunca ao lado do HTML.
* **Marcação:** `<link rel="stylesheet" href="assets/css/...">` e `<script src="assets/js/...">`; `og:image` absoluto para `personal.caracore.com.br` alinhado ao hero; links internos **relativos**; canonical/og:url **absolutos**.
* **Imagens complementares e diagramas** (não-hero) usam o container nativo do blog, sem classes ad-hoc nem CSS inline:
  ```html
  <div class="image-container">
      <img src="assets/img/YYYY_MM_DD_IMAGE_NNN.png" alt="[Descrição]" />
      <p class="image-caption">[Legenda em itálico]</p>
  </div>
  ```
* **Nomenclatura de imagens:** `YYYY_MM_DD_IMAGE_NNN.png` (data = prefixo do HTML; `001` = hero = `og:image`; `002+` complementares). Imagens compartilhadas: `foto_chri.jpg`, `favicon.ico`. Guia completo em `docs/articles/assets/img/README.html`.
* **Evitar:** CSS/JS/imagens soltos na pasta `articles/`; blocos grandes de `<style>`/`<script>` inline (exceções mínimas, ex.: grelha de episódios no índice de série); referências a ficheiros internos de produção (prompts, rascunhos) em páginas públicas.
* Rascunhos `.txt` em `docs/articles/` ficam fora do índice, do feed e do sitemap.

## 12. Restrições do feed RSS e syndication (`update_feed.py`)

1. **URLs absolutas e validação estrita:** nada relativo no `feed.xml`; links e recursos locais são validados na geração para evitar links quebrados.
2. **Enclosure e media:content com tamanho exato:** o feed extrai a `hero-image` do artigo e injeta `<enclosure url="..." length="BYTES" type="MIME" />` e `<media:content ... fileSize="BYTES" />` com os bytes reais do disco e o MIME correto (`image/webp` ou `image/png`).
3. **Autoria Dublin Core:** namespace `xmlns:dc` e `<dc:creator><![CDATA[Christian Mulato]]></dc:creator>` em todos os itens.
4. **RFC-822:** `<pubDate>` clássico por post; `<lastBuildDate>` do canal registra a execução real em UTC.
5. **Geração atômica:** conteúdo em `<![CDATA[ ... ]]>`, XML validado com `xml.etree.ElementTree` antes de substituir `docs/feed.xml`; em erro, o feed anterior permanece intacto.
6. Os 4 redirecionamentos noindex de 2027 (`2027_04_20_*` a `2027_05_16_*`, Engenharia de Urgência) ficam fora do feed, do sitemap e do validador via `SKIP_NAMES`.

## 13. Diretrizes por série

### Auditor de Sistemas (pós-graduação 2028)

1. O post principal desconstrói o incidente com analogias do cotidiano e do mundo físico, sem jargão jurídico ou latim tributário.
2. O material de apoio (2 dias depois) traduz e aprofunda os termos jurídicos reais (*preços de transferência*, acórdãos do CARF, cadeia de custódia forense), como ponte entre a engenharia e a lei.
3. Norte da série: mostrar que as evidências geradas por sistemas de software são o motor das defesas fiscais e contratuais.
4. Dicionário `.chalkboard` obrigatório nos episódios principais e nos materiais de apoio.
5. Os materiais de apoio trazem dois exercícios práticos para resolver com a IA do navegador.

### Do RPA ao Silício (a grande transformação)

1. Ficção com fundo de verdade: limitações de hardware (TSMC, ASML, Snapdragon) e amarras de infraestrutura nacional (SAP, SPED) vividas pela lente dramática de personagens (Ana, arquiteta de sistemas; Rafael, analista tributário).
2. Micro-cenas e metáforas no lugar de listas e manuais: o leitor deve sentir o "Thermal Throttling", a restrição do "Walled Garden" e o impacto da "Diretriz 79".
3. Dicionário `.chalkboard` obrigatório no final, com jargões, estrangeirismos e gírias corporativas decodificados (Xinchuang, Edge AI, Splinternet).

## 14. Evitando câmaras de eco (diretrizes de evolução editorial)

1. **Não regurgitar hypes:** cada post decodifica o backend (incentivos econômicos, física do hardware, infraestrutura de poder) em vez de repetir senso comum.
2. **Frameworks são interfaces:** os conceitos do blog («A Ilusão da Interface», «Coronelismo Digital», «Programador Auditor») são lentes temporárias, não verdades absolutas; os textos se autoquestionam e expõem limites.
3. **Contraste sem superioridade:** ao justapor visões (Adulto vs Jovem, Analógico vs Digital), nenhum lado é pintado como certo; o valor está na tensão e no diálogo.
4. **Teste do chão de fábrica:** todo texto filosófico mantém âncora no mundo físico da engenharia — o código compila, as métricas são reais e os boletos da infraestrutura fazem sentido econômico.
5. **Maturidade crítica vs niilismo:** a acidez com lobbies e mercados especulativos serve ao estudo, à mentoria e à soberania pessoal e técnica; o blog é laboratório de perguntas, não de desesperança.
6. **Respeito ao legado:** textos novos dialogam com o acervo, conectando-se às séries anteriores.
7. **Assinatura da gravidade:** o tom pesado das séries valida o estado de sítio constante do profissional de TI real (incidentes, dívida técnica, auditorias).
8. **Filtro da densidade:** jargões reais (Transfer Pricing, Xinchuang, eBPF) funcionam como filtro intencional; o blog não nivel por baixo para ganho de audiência.
9. **Longo prazo:** a comunidade de pares se constrói em 3 a 10 anos; rejeitam-se engajamento vazio e polemismo barato.
