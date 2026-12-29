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
- **Fonts**: Outfit (display/headings) + JetBrains Mono (code/labels), guardadas em `project-logos/fontes/` (essa pasta o build já copia). Um arquivo por fonte atende todos os pesos. Não voltar a carregar do Google Fonts: atrasava a abertura no celular
- **Estilo visual**: Dark mode, tech moderno
- **Cor accent**: `#00d4aa` (verde-tech)
- **Background**: `#0a0a0f` (quase preto com tom azulado)
- **Responsivo**: Mobile-first com breakpoints em 900px e 600px
- **Animações**: Entrada suave ao rolar (IntersectionObserver) e hover; respeita "reduzir movimento" do aparelho
- **Sem dependências externas**: a página não busca nada em outro servidor
- **Logo**: SVG inline (vector, sem fundo, escala perfeita) + `logo.png` na raiz (README); a imagem de compartilhamento é `project-logos/og.png`
- **Deploy**: Cloudflare Pages, projeto `wmelotech` (push na `main` publica sozinho em ~1 min). O build copia **só** `index.html`, `logo.png`, `project-logos/`, `robots.txt` e `sitemap.xml` para `publico/` (o `CLAUDE.md`, o `README.md` e o `plans/` não vão para o ar). **Arquivo público novo na raiz? Incluir no build command** (painel → Workers & Pages → wmelotech → Settings → Build).
- **DNS**: Cloudflare (nameservers `corey.ns.cloudflare.com` + `jade.ns.cloudflare.com`)
- **E-mail**: Cloudflare Email Routing — `contato@wmelotech.com.br` → forward pro Gmail pessoal

---

## Seções do Site (estado atual)

1. **Navegação** — logo SVG inline + links âncora + "Fale conosco"
2. **Topo** — "Sistemas e aplicativos sob medida, do PIX à inteligência artificial", WhatsApp + Ver projetos, celular com a IA atendendo no WhatsApp na frente do painel do ConstVision, e 3 números (15+ anos, 24 horas de IA no WhatsApp, ~50 mil visitas em um dia no Placar Eleição)
3. **Projetos** — 4 cases grandes, do mais forte para o menos: ConstVision, Mentor Construção, IA no WhatsApp, Placar Eleição + "Outros projetos" com 3
4. **Serviços** — 2 destaques com botão próprio (PIX/bancos e IA no WhatsApp) + 6 serviços
5. **Como trabalhamos** — 5 passos (Conversa, Proposta, Construção, Entrega, Suporte)
6. **Sobre** — quem constrói + experiência do Wesley em 5 marcos (com o aviso de que CVC, Caixa e Neogrid não são clientes) + uma linha de tecnologias para quem é da área
7. **Contato** — 4 opções ("Um sistema novo", "Um aplicativo"...), cada uma abre o WhatsApp com a mensagem pronta; telefone e e-mail clicáveis
8. **Rodapé** (CNPJ) e **botão fixo do WhatsApp** no celular (até 900 px): some no topo e no contato, onde já há botão

**O celular vem primeiro:** a maioria dos acessos é por ele. Conferir toda mudança em 320, 360, 390 e 412 px: sem rolagem
lateral, área de toque de 44 px ou mais e texto das telas legível.

**O que não pode aparecer:** CVC, Caixa e Neogrid como clientes; o nome da ferramenta usada na IA do WhatsApp; oferta do
sistema da Shammah a outras igrejas; número, depoimento ou promessa (orçamento grátis, prazo de resposta) sem confirmação.

**Textos:** escrever para o dono de empresa, não para programador. Dizer o benefício, sem jargão ("RAG", "deploy",
"sprint") e sem frase defensiva ("não é hype"). Tecnologia só na linha "Para quem é da área". Ícones em SVG (`<symbol>`
no início do `body`), nunca emoji. Texto com contraste mínimo de 4,5.

**Telas dos projetos:** as do topo, do ConstVision, da Mentor e da IA no WhatsApp são desenhadas em HTML/CSS dentro do
`index.html` (nítidas e legíveis no celular), sempre com dados fictícios e o aviso de ilustrativa. Só o Placar usa imagem:
`placar.webp` e, no celular, `placar-celular.webp` (mapa maior, legenda em HTML). Não usar as capturas da Mentor na Google
Play: mostram dados de pessoas. As outras imagens de `project-logos/telas/` estão guardadas, fora da página.

---

## Perfil Profissional do Wesley (para textos do site)

- Senior Software Engineer: programa desde 2011 (15+ anos) e trabalha na área desde 2019. No site, dizer "15+ anos desenvolvendo software", nunca "no mercado"
- Especialista em **Java/Spring Boot**, microsserviços, PostgreSQL
- Forte em **integrações bancárias**: Santander, Bradesco, PIX, BolePix, Paymee
- Trabalha atualmente com sistemas financeiros na **CVC Corp** (maior grupo de viagens da AL) — desde fev/2024
- **Experiência didática**: ministrou minicurso de IA no IFMA — Instituto Federal do Maranhão
- Stack principal: Java, Spring Boot, React, React Native, PostgreSQL, Kubernetes, Docker, ArgoCD
- **Publicação acadêmica em IA**: classificação de tweets depressivos com SVM e Naive Bayes, 94% de acurácia (Computer on The Beach 2021)
- Localizado em Santa Luzia, Maranhão

---

## Portfólio de Projetos Reais (referência para cards do site)

| Projeto | URL | Stack | Tipo |
|---|---|---|---|
| Placar Eleição | placareleicao.com.br | Cloudflare Workers + Durable Objects, R2 + CDN, React/TS, API do TSE | Apuração do 2º turno 2026 em tempo real (encerrada; hoje mostra o resultado e as gravações). Produto próprio, case grande. Números: `placareleicao/docs/estado-atual.md` |
| Mês em Ordem | www.mesemordem.com.br | Java 25, Spring Boot 4, React 19, PostgreSQL, Spring AI, Open Finance (Pluggy) | Planejamento financeiro do mês. Open Finance e assistente de IA são liberados por pessoa |
| ConstVision | constvision.com.br | Java 25, Spring Boot 4, React 19, React Native, PostgreSQL/pgvector, Claude | SaaS multi-tenant para construção civil, com app na App Store e no Google Play |
| Mentor Construção | mentorconstrucao.com.br | Java 25, Quarkus, JSF/PrimeFaces, Spring Boot, PostgreSQL | Gestão de obras; desenvolvimento original (2019-2021) e evolução contínua |
| Igreja Batista Shammah | igrejabatistashammah.com.br | Java 25, Spring Boot 4, React 19, React Native (Expo), PostgreSQL, k3s | App e web exclusivos da igreja, trabalho voluntário, em homologação. Não oferecer para outras igrejas |
| Vynclo | vynclo.com.br | Java 25, Spring Boot 4, Angular, WebSocket, PostgreSQL | SaaS de atendimento por tickets; o Wesley atuou no projeto |
| DevQuote | wesley.devquote.com.br | React/TS + Spring Boot, 3 perfis de acesso, GitHub e ClickUp | Gestão de orçamentos, entregas e faturamento |
| Code Finances | www.codefinances.com.br | PostgreSQL | Gestão financeira pessoal |
| F. Galvão Engenharia | fgalvaoeng.com.br | Next.js 16, Prisma 6, Auth.js v5, AWS S3 | Portfólio + admin |
| Argonaut | argonaut-six.vercel.app | Next.js 16, Claude/OpenAI/Gemini API, ArgoCD, AES-256 | Chat IA + DevOps (fora do ar) |

Cases grandes: ConstVision e Mentor (os maiores), IA no WhatsApp (em uso nos dois) e Placar Eleição. Em "Outros projetos":
Mês em Ordem, Igreja Shammah e Fernanda Galvão (F. Galvão).

**Fora do site:** Argonaut (fora do ar), DevQuote e Code Finances (o link cai em uma tela de login que não ajuda a vender) e
Vynclo (falta o Wesley confirmar o papel dele). Os logos continuam em `project-logos/`.

**Imagem de compartilhamento:** `project-logos/og.png` (1200x630, fundo escuro), usada no Open Graph e no JSON-LD. Fica
nessa pasta porque o build já a copia. Logo de projeto: SVG ou PNG de até 160 px, que o card mostra em 40 px.

**Tamanho e espaços:** seções com 5,5rem em cima/embaixo (3,5rem no celular). O site tem ~13 telas de celular (390 px)
e ~9 no computador (1366×768). Medir de novo ao acrescentar seção.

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
--text-secondary: #a9a9bd;
--text-muted: #8c8ca3;
--border: rgba(255,255,255,0.08);
--border-accent: rgba(0, 212, 170, 0.25);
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
- [x] IA no WhatsApp como case e como serviço em destaque
- [x] Integrações financeiras como serviço em destaque
- [x] Seção "Como trabalhamos"
- [ ] Depoimento de cliente e foto do Wesley (dependem dele)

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

- Regras gerais de trabalho: vêm do plugin `wmelo-ai`, no início da sessão. Se não vieram, avisar o Wesley antes de começar: falta instalar o plugin nesta máquina.
- Editar `index.html` direto — arquivo único, sem build
- Para testar local: abrir `index.html` no browser (ou usar `python -m http.server` na raiz)
- Para deploy: `git push` na branch `main` — o Cloudflare Pages publica sozinho. O e-mail no HTML aparece "protegido" no código-fonte (Email Obfuscation da Cloudflare, contra spam); no navegador fica normal.
- `logo.png` na raiz é a original em alta, usada no README; a imagem de compartilhamento é gerada dela (`project-logos/og.png`)
- Manter o tom do CSS: NUNCA introduzir frameworks ou bibliotecas — o diferencial é a leveza
