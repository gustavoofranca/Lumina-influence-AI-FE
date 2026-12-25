# Lumina Influence AI

Auditoria de marketing de influência para agências, em que cada número diz de onde veio. Quando a plataforma não entrega o dado, o campo fica vazio em vez de receber uma estimativa.

**No ar:** [lumina.gustavofranca.tech](https://lumina.gustavofranca.tech) · **API:** [Lumina-influence-AI-BE](https://github.com/gustavoofranca/Lumina-influence-AI-BE)

![Página inicial do Lumina](src/assets/readme/landing.webp)

TCC de Engenharia de Software de Gustavo Henrique França.

---

## O que faz

- Entrada por e-mail e senha, Google ou Microsoft, com segundo fator (TOTP).
- Painel, listagem e análise individual de criadores, com diagnóstico por IA (Google Gemini).
- Campanhas com comparação entre criadores.
- Relatórios em A4.
- As telas consomem a API real; o que vem de dados de exemplo aparece rotulado na interface.

---

## Stack

- **Vite** + **React 18** (JS, sem TypeScript)
- **Tailwind CSS v3** com paleta customizada
- **React Router** v6
- **react-i18next** (pt-BR padrão, en como fallback)
- **Lucide React** (ícones), **Recharts** (gráficos)
- **clsx** + **tailwind-merge** via helper `cn()`

---

## Comandos

O front precisa da [API](https://github.com/gustavoofranca/Lumina-influence-AI-BE) rodando. O endereço vem de `VITE_API_BASE_URL` (padrão: `http://localhost:5000/api/v1`).

```bash
# Instalar dependências
npm install

# Servidor de desenvolvimento (http://localhost:5173)
npm run dev

# Build de produção em ./dist
npm run build

# Preview local do build
npm run preview

# Testes das regras de campo, com o test runner do Node
npm run test:unit
```

A interface é pensada primeiro para desktop.

---

## Estrutura de pastas

```
src/
├── components/
│   ├── ui/             # design system (Button, Card, Badge, Modal, etc.)
│   ├── icons/          # PlatformIcons (Instagram/TikTok/YouTube)
│   ├── charts/         # AreaStackedChart, DonutChart, RadarChart
│   ├── layout/         # Sidebar, Topbar, RouteTransition
│   ├── auth/           # ProtectedRoute
│   ├── landing/        # seções da landing pública
│   ├── legal/          # privacidade, termos e exclusão de dados
│   ├── dashboard/      # KpiGrid, GrowthCard, etc.
│   ├── influenciadores/ # listagem (filtros, tabela, modal)
│   ├── influenciador/  # análise individual + tabs + sub-cards do diagnóstico
│   ├── campanhas/      # CampanhaCard
│   ├── campanha/       # detalhe + wizard de nova campanha
│   ├── relatorio/      # ReportPreview (A4 light)
│   └── configuracoes/  # 6 seções de configurações
├── pages/              # telas roteadas
├── layouts/            # AppLayout, AuthLayout
├── context/            # AuthContext
├── hooks/              # useApi (loading/erro/dados), useScrollReveal
├── services/           # um módulo por recurso da API (auth, dashboard, influencers, campaigns, reports, agency, team)
├── lib/                # api.js (cliente HTTP + Bearer + refresh), cn(), constants, format
├── i18n/
│   ├── index.js        # configuração do react-i18next
│   └── locales/        # pt.json, en.json
├── App.jsx             # rotas + AnimatedRoutes
├── main.jsx            # entry-point
└── index.css           # tokens CSS + Tailwind layers + animações (float, fade-in, scroll reveal)
```

---

## Rotas

| Rota                              | Descrição                                  |
|-----------------------------------|--------------------------------------------|
| `/`                               | Landing pública                            |
| `/login` `/cadastro` | Entrada por e-mail e senha ou Google            |
| `/entrar/verificacao` `/entrar/ativar-2fa` | Segundo fator (TOTP)               |
| `/conectar/:token`                | Link para o criador conectar a própria conta |
| `/privacidade` `/termos` `/exclusao-de-dados` | Páginas legais             |
| `/verifique-seu-email` `/verificar-email` | Confirmação de e-mail (link recebido por e-mail) |
| `/recuperar-senha` `/redefinir-senha` | Recuperação e troca de senha               |
| `/app/dashboard`                  | Visão geral                                |
| `/app/influenciadores`            | Listagem com filtros                       |
| `/app/influenciadores/:id`        | Análise individual (4 tabs)                |
| `/app/campanhas`                  | Listagem em cards                          |
| `/app/campanhas/nova`             | Wizard de criação (3 passos)               |
| `/app/campanhas/:id`              | Detalhe + benchmarking + radar             |
| `/app/diagnostico`                | Diagnóstico                                |
| `/app/relatorios`                 | Listagem                                   |
| `/app/relatorios/novo`            | Wizard + preview A4 (4 passos)             |
| `/app/configuracoes/:tab`         | 6 sub-páginas (perfil, agencia, integracoes, equipe, plano, preferencias) |
| `/design-system`                  | Showcase interno de componentes            |
| `*`                               | 404 customizado                            |

---

## Paleta oficial (resumo)

| Token       | Hex       | Uso                                            |
| ----------- | --------- | ---------------------------------------------- |
| `primary`   | `#7C3AED` | Violeta — CTAs, destaques, links ativos        |
| `secondary` | `#0EA5E9` | Cyan — dados positivos, gráficos               |
| `tertiary`  | `#F43F5E` | Rosa coral — alertas, perigo, bot detection    |
| `neutral`   | `#0F172A` | Azul-marinho profundo — background base do app |

Escala completa (50–900/950) e tokens semânticos (`bg-base`, `bg-surface`, `text-primary` etc.) em [`tailwind.config.js`](./tailwind.config.js).

**Tipografia:**
- **Bricolage Grotesque** (`font-display`) — headlines, display (600/700/800)
- **Inter** (`font-sans`) — body, labels, UI (400/500/600/700)

---

## Convenções

- **Dois temas.** O escuro é o padrão; o claro deriva dele por uma regra única
  (o fundo do escuro vira a tinta) e a preferência persiste. Ambos verificados
  em contraste AA por teste automatizado.
- **Access token em `sessionStorage`, nunca em `localStorage`.** A sessão
  sobrevive ao F5 e morre com a aba — decisão registrada na
  [ADR-001](https://github.com/gustavoofranca/Lumina-influence-AI-BE/blob/main/docs/adr/0001-jwt-stateless-sem-revogacao.md)
  e travada por teste ponta a ponta. `localStorage` continua vedado: o token não
  é revogável, e persistir entre sessões do navegador alargaria a janela dele.
- **Sem TypeScript** nesta fase.
- **Sem biblioteca de componentes pronta** (Material, Chakra, Antd); a base é Tailwind.
- Toda string visível ao usuário passa por `t('chave')` do `react-i18next`.
- Composição de classes Tailwind sempre via `cn()` (`src/lib/cn.js`).
- Ícones são lucide-react (sem importar de outras libs).

---

## Testes

Suíte ponta a ponta em Playwright, em [`e2e/`](./e2e/), com `package.json`
próprio. Roda contra a aplicação em funcionamento:

```bash
cd e2e && npm install && npm test
```

Cobre a renderização de todas as rotas, login e persistência de sessão, estado
de erro (que nunca deve aparecer como estado vazio), conta social, relatório,
tema, idioma, foco e navegação por teclado, as páginas legais, os três caminhos
de exclusão de dados, contraste WCAG AA nos dois temas — incluindo os rótulos
em SVG — e a semântica que o leitor de tela recebe.

## Segurança do build

O `npm run build` grava uma Content-Security-Policy no `index.html` (ver
`vite.config.js`). Duas proteções dependem do servidor que hospedar o `dist/`
e não podem ir no HTML:

- `Content-Security-Policy: frame-ancestors 'none'` como **cabeçalho** (em
  `<meta>` o navegador ignora essa diretiva);
- HTTPS com HSTS.

## Limites conhecidos

- **Instagram e TikTok** respondem `platform_not_configured`: exigem HTTPS
  público e App Review aprovado. O YouTube está conectado por OAuth real. Ver
  [`docs/meta-app-review.md`](https://github.com/gustavoofranca/Lumina-influence-AI-BE/blob/main/docs/meta-app-review.md).
- **A divisão entre alcance orgânico e pago vem do seed** — nenhuma das
  plataformas concede essa métrica sem programa comercial
  ([ADR-005](https://github.com/gustavoofranca/Lumina-influence-AI-BE/blob/main/docs/adr/0005-alcance-organico-e-pago-vem-do-seed.md)).
- **ROI e CAC são proxies declarados**, não números financeiros medidos
  ([ADR-002](https://github.com/gustavoofranca/Lumina-influence-AI-BE/blob/main/docs/adr/0002-kpis-financeiros-como-proxies.md)).

## Fora do escopo do TCC

- Modelagem de personas e Predictive Layer (decisão deliberada)
- Refinamento fino de responsividade abaixo de 390px
