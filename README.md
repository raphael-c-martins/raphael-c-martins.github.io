# Currículo Virtual & Portfólio Tecnológico — Raphael C. Martins

Site do currículo pessoal e portfólio de engenharia de software e infraestrutura, construído sob rigorosos padrões de performance (Zero Dependências externas no client-side), acessibilidade e design de alta densidade.

## 🔗 Acesso Online
> **Deploy:** [https://raphael-c-martins.github.io/](https://raphael-c-martins.github.io/)

---

## 🏛️ Filosofia de Construção & Arquitetura

O projeto foi inteiramente construído em **Vanilla Puro (HTML5 + CSS3 + JavaScript)**:
1. **Zero Frameworks Client-Side:** Nenhuma biblioteca pesada de frontend (React, Vue, jQuery) no client. Toda a navegação, filtros dinâmicos e modais rodam no motor nativo do navegador.
2. **Identidade Visual Dual-Theme (Light & Dark):** Design limpo, sóbrio e profissional com tema Claro por padrão e suporte a Dark Mode com alternância fluida via *View Transitions API*. Alto contraste, superfícies sólidas, tipografia refinada (*Plus Jakarta Sans*, *Inter* e *JetBrains Mono*) e toques em azul ardósia e ouro nobre.
3. **Filtros Dinâmicos por Categoria:** Sistema instantâneo de abas na seção de projetos (`Todos`, `Web Applications`, `QA & Automação`, `Desktop & Mídia`, `Infra & Hardening`).
4. **Lightbox Modal Nativo com Carrossel:** Visualização de certificados e telas de projetos com paginação por setas, clique externo e atalhos de teclado (`ESC`, `←`, `→`).
5. **Responsividade Mobile-First:** Suporte completo à área segura de iPhones (Dynamic Island / Notch via `env(safe-area-inset-top)`), menu hambúrguer com transição suave, expansores de texto e botão flutuante arrastável (Draggable FAB) com snap magnético lateral para não obstruir conteúdos.
6. **Toast System:** Notificações visuais nativas para feedback de ações do usuário.
7. **Currículo Integrado (PDF):** Ação direta na Hero Section para visualização e download imediato do currículo completo em PDF via leitor nativo do navegador, com simetria bilateral de CTAs.

---

## 🎯 Posicionamento Profissional

- **Suporte Técnico & HelpDesk:** Atendimento a incidentes críticos, totens NextQS, parque de impressão, controle de chamados via GLPI e suporte presencial/remoto a usuários.
- **Infraestrutura, Redes & Servidores:** Windows Server, Active Directory (GPOs customizadas, distribuição de CA raiz), DNS interno, proxy reverso Nginx/Caddy com HTTPS (certificado SAN e HSTS), virtualização bare-metal com Proxmox VE e Hyper-V (réplica/failover/migração), serviços Windows (`NSSM`) e Linux (`systemd`), RAID 1 / iDRAC / Intel RST, CIFS/`autofs`, Tailscale (VPN mesh), Uranium Backup (RPO), switches, roteamento e nobreaks.
- **Garantia de Qualidade (QA) & Confiabilidade:** Automação de testes ponta a ponta (E2E) com Playwright, planos e cenários de testes, triagem e ciclo de vida de bugs (P0/P1/P2), testes de regressão e telemetria de rede/console.
- **Automação & Desenvolvimento sob Demanda:** Desenvolvimento de bots, utilitários em Python, automações para clientes, scripts PowerShell/Batch, websites e ferramentas web modernas com FastAPI, React e Next.js.
- **IA Agêntica, DevTools & APIs:** Engenharia de agentes e pair programming com Anti-Gravity e Claude Code, servidores MCP (Model Context Protocol), criação de Skills e Workflows autônomos, Git/GitHub e consumo de APIs REST.
- **Cibersegurança Defensiva:** Kaspersky EDR, conformidade LGPD, políticas de MFA, hardening de estações de trabalho e estratégias de backup resilientes.

---

## 📦 Projetos Exibidos na Vitrine (17 Aplicações)

| Projeto | Categoria | Tecnologias Principais | Status |
|---|---|---|---|
| **Suíte de Ferramentas Web** | Ferramenta Corporativa | React, FastAPI, BitLocker, WinRM/DPAPI, CIFS/`autofs`, Active Directory (GPOs), Proxmox VE, 390+ Testes | Projeto Privado 🔒 (13 Telas) |
| **Otimizador de Windows 10/11 (v15.1.4)** | Infra & Hardening | C# / .NET 4.8 WPF, Hardening SMB & UAC, Zero Telemetria, Dry-Run, VSS & Rollback (-Undo) | Open Source 📦 (4 Telas Demo) |
| **Controle de Selos Eletrônicos** | Ferramenta Corporativa | FastAPI, PostgreSQL 16, Caddy HTTPS, CIFS `ro`, XML/LGPD, Backup 3-2-1 AES-256-GCM | Projeto Privado 🔒 (4 Telas Demo) |
| **Ecossistema Interno Actum** | Infra & Parceria | Parceria com supervisão de TI — DNS, Nginx HTTPS/GPO CA, NSSM, Hyper-V, RAID/iDRAC, Uranium Backup, Gitleaks | Interno (Parceria) 🔒 |
| **PromoBot — Automação 24/7** | Linux & Automação | Ubuntu Server (Proxmox VE), `systemd`, Tailscale VPN, Deploy/Rollback Shell, Anti-SSRF, 780+ Testes | Produção 24/7 🔒 |
| **How To Complete Dex** | Web Application | React 19, TypeScript (strict), Kanto/Hoenn, Login Google, Zustand, Supabase/Neon | [Online 🟢](https://how-to-complete-dex.vercel.app) |
| **Media Studio** | Web Application | Python, FastAPI, SSE, yt-dlp, PyAV/OpenCV, Desfoque de placa, `.HEIC`/EXIF, Playwright E2E | Open Source 📦 (4 Telas) |
| **BugSync Bot** | QA & Confiabilidade | Python, discord.py, Google Sheets API, Apps Script Webhooks | Projeto Privado 🔒 |
| **DevPad** | Web Application | Next.js 16.4.2, TypeScript, Prisma ORM, Supabase RLS, TipTap, Arquivamento & Lembretes | Projeto Privado 🔒 (4 Telas) |
| **Finance App & Investment Hub** | Web Application | Next.js App Router, TypeScript, Zustand, APIs Real-Time | Projeto Privado 🔒 (4 Telas) |
| **I Love Security** | Cibersegurança & Privacidade | Python, FastAPI, PDF/A, AES-256, BigTIFF 4 GB, IA Local (Zero Leak), HTTPS/GPO | Open Source 📦 (4 Telas) |
| **Relíquias Itaboraí — Motor Hub** | Web Application | Vanilla JS, Supabase BaaS, Blog/Fórum & Extensão Instagram | Em Desenvolvimento 🚧 |
| **RMS Marcenaria e Reformas** | Landing Page Comercial | React 19, Vite, Tailwind CSS v4, Lucide React, WhatsApp | Em Desenvolvimento 🚧 |
| **Interactive Anniversary Template** | UI & Animação 3D | HTML5, CSS 3D Animations, Volume & Player Mobile, Motion Tokens | [Online 🟢](https://interactive-anniversary-template.netlify.app/) |
| **Corcel-Visualizer-3D** | Web App Local | FastAPI, SQLite, WebGL PBR 3D, Pranchas 78 regiões, Magic Bytes & SHA-256 | Projeto Privado 🔒 (3 Telas Demo) |
| **PKHunt Auxiliar** | Web App Local | Python, FastAPI, SQLite FTS5, Crawler de Wiki Pública, Pydantic Estrito | Projeto Privado 🔒 (1 Tela Demo) |
| **Bot Auxiliar Relíquias** | Automação & Agentes | OpenBot Multi-Agente (4 agentes), MCP Canva/Notion, CI Gitleaks | Projeto Privado 🔒 |

---

## 🗂️ Estrutura do Repositório

```text
/
├── index.html          # Estrutura semântica (W3C, SEO, Open Graph e Acessibilidade)
├── docs/
│   └── Curriculo-Raphael-C-Martins.pdf # Documento de currículo completo em PDF
├── css/
│   └── style.css       # Design System Dual-Theme, grid responsivo e microinterações
├── js/
│   └── main.js         # Theme Manager (View Transitions), filtros dinâmicos e Lightbox Modal
├── imgs/
│   ├── foto-rosto.jpg  # Fotografia de perfil profissional (Alta Resolução 3:4 Portrait)
│   ├── certificados/   # Diplomas em imagem (.jpg e .png) e sub-certificados modulares
│   └── projetos/       # Capturas de tela organizadas em subpastas por projeto
├── LICENSE             # Termos de Todos os Direitos Reservados (All Rights Reserved)
├── README.md           # Manual de operação e síntese do projeto
└── HISTORICO.md        # Diário de bordo e decisões arquiteturais
```

---

## 🚀 Status e Deploy
- **Ambiente:** GitHub Pages na raiz (`https://raphael-c-martins.github.io/`).
- **Validação:** Auditado via Playwright MCP em viewport Full HD (1920x1080) e Mobile (390x844), com 0 erros de JavaScript no console.
