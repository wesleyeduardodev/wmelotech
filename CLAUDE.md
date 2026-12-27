# CLAUDE.md — WMelo Tech Website

## Projeto
Site institucional (landing page) da empresa **WMelo Tech** (W E DE O MELO - TECNOLOGIA ME).
Arquivo único `index.html` na raiz, sem build, publicado no **Cloudflare Pages** (projeto `wmelotech`, grátis) com domínio próprio na Cloudflare.

---

## Dados da Empresa

| Campo | Valor |
|---|---|
| **Razão Social** | W E DE O MELO - TECNOLOGIA ME |
| **Nome Fantasia** | WMelo Tech |
| **CNPJ** | 65.736.086/0001-60 |
| **Natureza Jurídica** | Empresário Individual (EI) |
| **Porte** | ME - Microempresa |
| **Regime Tributário** | Simples Nacional |
| **Início das Atividades** | 13/03/2026 |
| **Sede** | Rua da Mangueira, S/N, Centro, Santa Luzia - MA, CEP 65.390-000 |
| **Titular** | Wesley Eduardo de Oliveira Melo |
| **Telefone** | (98) 98165-0805 |
| **E-mail** | contato@wmelotech.com.br (Cloudflare Email Routing → Gmail pessoal) |
| **WhatsApp** | https://wa.me/5598981650805 |
| **LinkedIn (fundador)** | https://www.linkedin.com/in/wesley-eduardo-8a1066169/ |

---

## CNAEs Registrados

1. **6201-5/01** — Desenvolvimento de programas de computador sob encomenda (principal)
2. **6204-0/00** — Consultoria em tecnologia da informação
3. **6202-3/00** — Desenvolvimento e licenciamento de programas customizáveis
4. **6209-1/00** — Suporte técnico, manutenção e outros serviços em TI
5. **9511-8/00** — Reparação e manutenção de computadores e de equipamentos periféricos
6. **6311-9/00** — Tratamento de dados, hospedagem e atividades relacionadas
7. **8599-6/03** — Treinamento em informática

---

## Posicionamento estratégico

**Não é só "mais uma dev shop".** A WMelo Tech tem um nicho claro que deve transparecer no site:

1. **Sistemas de missão crítica em produção** — passagens por CVC Corp (maior grupo de viagens da AL), Caixa Econômica via Globalweb (FGTS / Saque-Aniversário, milhões de usuários), Neogrid (fiscal nacional).
2. **Integrações financeiras** — especialidade do fundador: PIX, BolePix, boletos, APIs bancárias (Santander, Bradesco), gateways, sistemas de pagamento.
3. **IA aplicada com prova concreta** — Argonaut (Claude/OpenAI/Gemini + ArgoCD), ConstVision (pgvector + arquitetura pra NLQ), publicação acadêmica em IA (Computer on The Beach 2021), minicurso de IA ministrado no IFMA.
4. **Arquitetura sênior** — Java/Spring Boot, microsserviços, observabilidade, DevOps, segurança (OAuth2, JWT, cache distribuído).

O site deve **vender essa combinação rara**, não competir como dev genérico.

---

## Objetivo do Site

Landing page institucional para apresentar a empresa, serviços e captar clientes B2B. **Não é e-commerce, não é blog, não é SaaS.** É uma página única de apresentação profissional, otimizada para conversão (WhatsApp + e-mail).

---

## Stack & Decisões Técnicas

- **HTML/CSS/JS puro** — arquivo único `index.html`, sem framework, sem build step
- **Fonts**: Outfit (display/headings) + JetBrains Mono (code/labels)
- **Estilo visual**: Dark mode, tech moderno
- **Cor accent**: `#00d4aa` (verde-tech)
- **Background**: `#0a0a0f` (quase preto com tom azulado)
- **Responsivo**: Mobile-first com breakpoints em 900px e 600px
- **Animações**: Scroll reveal (IntersectionObserver), typing effect no code block, orbs flutuantes, hover effects
- **Sem dependências externas** (exceto Google Fonts)
- **Logo**: SVG inline (vector, sem fundo, escala perfeita) + `logo.png` na raiz para OG image / sharing
- **Deploy**: Cloudflare Pages, projeto `wmelotech` (push na `main` publica sozinho em ~1 min). O build copia **só** `index.html`, `logo.png`, `project-logos/`, `robots.txt` e `sitemap.xml` para `publico/` (o `CLAUDE.md`, o `README.md` e o `plans/` não vão para o ar). **Arquivo público novo na raiz? Incluir no build command** (painel → Workers & Pages → wmelotech → Settings → Build).
- **DNS**: Cloudflare (nameservers `corey.ns.cloudflare.com` + `jade.ns.cloudflare.com`)
- **E-mail**: Cloudflare Email Routing — `contato@wmelotech.com.br` → forward pro Gmail pessoal

---

## Seções do Site (estado atual — 27/05/2026)

1. **Navegação** — Logo SVG inline + links âncora + CTA "Fale Conosco" (fixo no topo, blur ao scroll)
2. **Hero** — Badge "disponível para projetos", título com accent/outline, descrição, botões (WhatsApp + Serviços), stats (15+ anos, 7 projetos, 4 passagens corporativas)
3. **Sobre** — Code window animado com dados da empresa + texto descritivo + tags de tecnologias
4. **Serviços** — 6 cards representando os CNAEs (Dev Sob Medida / Integrações Financeiras / Consultoria TI / Cloud & DevOps / IA / Treinamentos)
5. **IA & Automação** — 4 serviços de IA com ícone + faixa de provas (Claude no Mês em Ordem, artigo 2021, minicurso IFMA); sem cards de projeto, para não repetir a seção Projetos
6. **Projetos** — Placar Eleição em destaque (largura toda, com números, selo que muda sozinho com a data da apuração) + 9 cases em 3x3 (os mais fortes primeiro; Argonaut e IA4Devs no fim). No celular (≤600 px) só os 4 primeiros aparecem, sem as etiquetas de tecnologia; o botão "Ver todos os projetos" abre o resto
7. **Trajetória** — Timeline com 6 marcos de uma linha cada: CVC Corp → Globalweb (Caixa/FGTS) → Neogrid → Mentor Construção → IFMA (bacharel + pesquisa em IA) → Início autodidata (2011-2018)
8. **Contato** — CTA box com WhatsApp, e-mail, telefone e localização
9. **Footer** — Copyright + CNPJ + links âncora

---

## Perfil Profissional do Wesley (para textos do site)

- Senior Software Engineer com 15+ anos no mercado
- Especialista em **Java/Spring Boot**, microsserviços, PostgreSQL
- Forte em **integrações bancárias**: Santander, Bradesco, PIX, BolePix, Paymee
- Trabalha atualmente com sistemas financeiros na **CVC Corp** (maior grupo de viagens da AL) — desde fev/2024
- **Experiência didática**: ministrou minicurso de IA no IFMA — Instituto Federal do Maranhão
- Stack principal: Java, Spring Boot, React, React Native, PostgreSQL, Kubernetes, Docker, ArgoCD
- **Publicação acadêmica em IA**: análise de sentimentos com SVM/Naive Bayes/redes neurais (Computer on The Beach 2021)
- Localizado em Santa Luzia, Maranhão

---

## Portfólio de Projetos Reais (referência para cards do site)

| Projeto | URL | Stack | Tipo |
|---|---|---|---|
| ConstVision | constvision.com.br | Java 25, Spring Boot 4, React 19, PostgreSQL/pgvector | SaaS multi-tenant para construção civil |
| F. Galvão Engenharia | fgalvaoeng.com.br | Next.js 16, Prisma 6, Auth.js v5, AWS S3 | Portfólio + admin |
| DevQuote | wesley.devquote.com.br | React/TS + Spring Boot, JWT, RBAC 4 níveis | Gestão de tarefas/faturamento |
| Argonaut | argonaut-six.vercel.app | Next.js 16, Claude/OpenAI/Gemini API, ArgoCD, AES-256 | Chat IA + DevOps |
| Mês em Ordem | www.mesemordem.com.br | Java 25, Spring Boot 4, React 19, PostgreSQL, Spring AI, Open Finance (Pluggy) | Planejamento financeiro do mês (substituiu o PlanFin em 14/10/2026) |
| Achei Pedreiro | achei-pedreiro-site-production.up.railway.app | Spring Boot, PostgreSQL, mobile | Marketplace |
| Placar Eleição | placareleicao.com.br | Cloudflare Workers + Durable Objects, R2 + CDN, React/TS, API do TSE | Apuração em tempo real do 2º turno 2026 (produto próprio; destaque em largura toda no topo dos Projetos, `project-card--destaque`) |

**Em manutenção:** Argonaut e IA4Devs estão fora do ar e ficam no fim da grade de Projetos com `data-manutencao="Nome"`:
o clique mostra o aviso "Nome está em manutenção" em vez de abrir a página de erro. Quando voltarem, é só tirar o atributo.

**Tamanho e espaços:** seções com 4rem em cima/embaixo (3rem no celular); no celular o topo não ocupa a tela inteira.
O site tem ~16 telas de celular (390 px) e ~11 no computador (1366×768); antes eram 24 e 12,7. Medir de novo ao
acrescentar seção. A janela de código do "Sobre" reserva a altura do texto completo (não corta nem pula ao digitar).

---

## Tecnologias para Tags/Skills no Site

Java, Spring Boot, React, React Native, PostgreSQL, Kubernetes, Docker, ArgoCD, APIs Bancárias, PIX, Boletos, Microsserviços, IA, Claude API, RAG, pgvector, Python, Git

---

## Contabilidade

- **Contador**: Henrique de Sousa Bueno — HB Contabilidade
- **CRC**: MA-015729/O-4
- **Contato contador**: (99) 98102-5333 | contato.hbcont@gmail.com
- **Honorários**: R$ 190,00/mês

---

## Paleta de Cores (CSS Variables)

```css
--bg-primary: #0a0a0f;
--bg-secondary: #12121a;
--bg-card: #16161f;
--bg-card-hover: #1c1c28;
--accent: #00d4aa;
--accent-glow: rgba(0, 212, 170, 0.15);
--accent-dim: rgba(0, 212, 170, 0.6);
--text-primary: #e8e8ef;
--text-secondary: #8888a0;
--text-muted: #55556a;
--border: rgba(255,255,255,0.06);
--border-accent: rgba(0, 212, 170, 0.2);
```

---

## Regras de Estilo

- NUNCA usar fontes genéricas (Arial, Inter, Roboto)
- NUNCA usar gradientes roxos clichê
- Manter o dark mode consistente em todo o site
- Priorizar animações CSS puras (performance)
- Todo texto visível deve ser em português (pt-BR)
- Labels de seção usam formato `// nome da seção` em mono
- Cards com hover que eleva (translateY) e borda accent
- Logo na nav: SVG inline, nunca PNG (mantém nitidez retina + tema)

---

## Domínio & Infraestrutura

| Item | Status |
|---|---|
| Domínio `wmelotech.com.br` registrado no Registro.br | ✅ |
| Domínio na Cloudflare (nameservers configurados) | ⏳ Aguardando propagação |
| Site no Cloudflare Pages (`wmelotech.pages.dev`) | ✅ Ativo desde 09/11/2026 (saiu do Railway) |
| Domínio `wmelotech.com.br` + `www` (CNAME → `wmelotech.pages.dev`, nuvem laranja) | ✅ Ativo |
| Cloudflare Email Routing (`contato@wmelotech.com.br`) | ⏳ Aguardando zona Active |
| Gmail "Send mail as" configurado | ❌ Pendente (depois do Email Routing) |

---

## TODO / Roadmap

### Prioridade 1 — Posicionamento (próxima onda do site)
- [ ] **Seção dedicada "IA & Automação"** — destacar Argonaut, ConstVision NLQ, publicação acadêmica, docência IFMA
- [ ] **Promover Integrações Financeiras** como serviço-bandeira (reordenar)
- [ ] **Seção "Por que WMelo Tech"** com 3-4 diferenciais (sistemas críticos, IA aplicada, integrações financeiras, sr engineering)
- [ ] **Seção "Como Trabalhamos"** (processo: Descoberta → Spec → Sprint → Entrega → Suporte)
- [ ] **Logos de empresas onde Wesley atuou** (CVC, Caixa via Globalweb, Neogrid, Mentor) como prova social honesta

### Prioridade 2 — SEO técnico
- [x] `sitemap.xml` (atualizar o `lastmod` quando o site mudar)
- [x] `robots.txt`
- [ ] Schema.org `Service` em cada serviço
- [ ] Schema `FAQPage` (se criar FAQ)
- [ ] Google Analytics ou Plausible

### Prioridade 3 — Conversão
- [ ] Form de contato simples (nome / e-mail / mensagem)
- [ ] FAQ (preço, prazo, manutenção, processo)

### Prioridade 4 — Assets visuais
- [ ] Favicon de alta resolução (gerar quadrado a partir do icon do logo)
- [ ] `apple-touch-icon` (180x180)
- [ ] Versão da logo com fundo transparente (para outros usos)

### Prioridade 5 — Deploy & operação
- [x] SSL ativo (Cloudflare Pages)
- [ ] Configurar Gmail "Send mail as" → responder saindo como `contato@wmelotech.com.br`
- [ ] Validar OG image no [opengraph.dev](https://opengraph.dev) após propagação

### Concluído ✅
- [x] Hero, Sobre, Serviços, Contato, Footer iniciais
- [x] Seção Projetos (substituindo depoimentos placeholder)
- [x] Seção Trajetória (timeline com 5 marcos do LinkedIn)
- [x] JSON-LD LocalBusiness + sameAs LinkedIn do fundador
- [x] Open Graph + Twitter Card
- [x] Logo SVG inline na navegação (substituindo PNG)
- [x] Stats reais (15+ anos / 7 projetos / 4 passagens corporativas)
- [x] E-mail trocado pra `contato@wmelotech.com.br`
- [x] Domínio registrado e nameservers apontados pra Cloudflare
- [x] Email Routing configurado na Cloudflare (regra criada, aguardando ativação)

---

## Como trabalhar neste repo

- **Português do Brasil**, sempre, em respostas, commits e PRs. Nome de código fica como está.
- **Discordar com evidência:** se o que o Wesley afirma ou pede parece errado, dizer e mostrar o motivo antes de fazer. Não concordar só para agradar.
- **Direto e simples:** resposta curta, sem textão. Texto longo só quando for mesmo necessário ler tudo.
- **Fazer o recomendado sem perguntar:** seguir até o fim pelo caminho que recomendaria, inclusive nos ajustes que o próprio pedido puxar, e contar no resumo o que foi decidido. Parar só para push ou mudança em produção, para o que não dá para desfazer, para o que o projeto manda confirmar e para o que só o Wesley sabe ou decide (negócio, gosto, gasto). Se precisar perguntar ou pedir algo a ele, uma recomendação só, um passo por vez.
- **Texto para colar em outro lugar** (WhatsApp, PR, card, e-mail): texto puro, sem `>`, sem bloco de código e sem markdown.
- **GitHub só pelo `gh`**, nunca por WebFetch nem navegador: os repositórios são privados. Abrir, comentar ou mesclar PR só quando o Wesley pedir. Falhou por autenticação: pedir para ele rodar `! gh auth login`.
- **Commit local pode; push só com a autorização do Wesley, a cada vez** (push na `main` publica o site).
- Editar `index.html` direto — arquivo único, sem build
- Para testar local: abrir `index.html` no browser (ou usar `python -m http.server` na raiz)
- Para deploy: `git push` na branch `main` — o Cloudflare Pages publica sozinho. O e-mail no HTML aparece "protegido" no código-fonte (Email Obfuscation da Cloudflare, contra spam); no navegador fica normal.
- Logo em PNG (`logo.png`) é usada como OG image — manter na raiz, committed no git
- Manter o tom do CSS: NUNCA introduzir frameworks ou bibliotecas — o diferencial é a leveza
