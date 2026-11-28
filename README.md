# Portfólio Profissional — Luís Otávio Ramos Arruda

> Site estático responsivo construído do zero com **HTML5, CSS3 e JavaScript vanilla**. Design system próprio, tema escuro/claro automático, animações suaves e código modular — sem frameworks, sem templates genéricos.

---

## 👨‍💻 Sobre Mim

**Estudante de Engenharia da Computação** — 2º semestre na **Faculdade Galileu** (Pardinho, SP).

Buscando **primeira oportunidade profissional** na área de tecnologia para aplicar conhecimentos, aprender com profissionais experientes e contribuir com dedicação, organização e vontade constante de evolução.

**Foco de interesse:**
- Suporte Técnico & Help Desk
- Infraestrutura de TI
- Redes de Computadores
- Segurança da Informação

**Localização:** Pardinho – SP | Disponível para presencial (região), remoto ou híbrido | Início imediato

---

## 🛠️ Conhecimentos Técnicos

| Categoria | Habilidades | Nível |
|-----------|-------------|-------|
| **Suporte e Infraestrutura** | Instalação/configuração Windows, Formatação, Diagnóstico HW/SW, Help Desk, Gerenciamento de usuários/permissões | Domínio / Aprendizado |
| **Redes** | IPv4/Endereçamento, DNS, TCP/UDP, Conceitos de redes, Sub-redes, Configuração roteadores/switches (Cisco Packet Tracer) | Domínio / Aprendizado |
| **Linux** | Terminal (ls, cd, cp, mv, rm), Navegação/permissões, Gerenciamento de pacotes (apt/dnf), Shell scripting, Systemd | Domínio / Aprendizado |
| **Programação** | Python (básico-intermediário), Git/GitHub, SQL/MySQL, Lógica/Algoritmos, HTML/CSS/JS (básico), Estruturas de dados | Domínio / Aprendizado |
| **Segurança da Informação** | Fundamentos (CIA), Criptografia básica, Auth/AuthZ, OWASP, Hardening, LGPD | Domínio / Aprendizado |
| **Ferramentas e Metodologias** | VS Code, Virtualização (VirtualBox/VMware), Docker (básico), Ágil (Scrum/Kanban), Documentação (Markdown/Notion), Inglês técnico | Domínio / Aprendizado |

> **Legenda:** 🟢 **Domínio consolidado** — Uso confortável no dia a dia | 🟡 **Em aprendizado** — Estudando ativamente, aplicação supervisionada

---

## 📁 Projetos

| Projeto | Descrição | Tecnologias | Status |
|---------|-----------|-------------|--------|
| **Automação de Tarefas com Python** | Scripts para rotinas administrativas: organização de arquivos, backup automatizado, relatórios CSV/Excel, notificações por e-mail | Python, pandas, openpyxl, smtplib, schedule | 🟡 Em desenvolvimento |
| **Laboratório de Redes — Cisco Packet Tracer** | Topologias simuladas: VLANs, roteamento inter-VLAN, DHCP, NAT, ACLs, VPN. Documentação com diagramas | Cisco Packet Tracer, IPv4, VLAN, OSPF, DHCP, NAT | 🟡 Em desenvolvimento |
| **Ambiente Linux para Estudos** | VM Ubuntu Server: hardening, SSH com chaves, UFW, fail2ban, monitoramento (htop/glances), scripts de manutenção | Ubuntu Server, Bash, SSH, UFW, fail2ban, systemd | 🔵 Planejado |
| **Checklist de Suporte Técnico** | Web app (HTML/CSS/JS) para técnicos: checklist de diagnóstico, base de conhecimento, registro de atendimentos, PDF | HTML, CSS, JavaScript, localStorage, jsPDF | 🔵 Planejado |
| **Portfólio Profissional (Este Site)** | Site estático responsivo: design system próprio, tema escuro/claro, animações, código modular | HTML5, CSS3, JavaScript ES6+, CSS Variables, Intersection Observer | 🟢 Concluído |

---

## 🎓 Formação Acadêmica

**Engenharia da Computação** — Faculdade Galileu  
📍 2º semestre — Pardinho, SP | 2024 — Atualmente | Em andamento

**Destaques curriculares:**
- Lógica de programação e algoritmos
- Arquitetura e organização de computadores
- Sistemas operacionais
- Fundamentos de redes de computadores
- Matemática para computação (cálculo, álgebra linear, matemática discreta)
- Física aplicada à computação

---

## 📫 Contato

| Canal | Link |
|-------|------|
| **E-mail** | luisotavio.arruda@email.com |
| **Telefone** | +55 (14) 99999-9999 |
| **WhatsApp** | [Clique para conversar](https://wa.me/5514999999999) |
| **GitHub** | [github.com/seuusuario](https://github.com/seuusuario) |
| **LinkedIn** | [linkedin.com/in/seuusuario](https://linkedin.com/in/seuusuario) |

> **Cargos de interesse:** Analista de TI Júnior, Técnico de Suporte, Assistente de TI, Help Desk, Analista de Infraestrutura Júnior, Suporte de Redes

---

## 🚀 Tecnologias do Projeto

- **HTML5** semântico e acessível (ARIA, landmarks, meta tags)
- **CSS3** moderno: Custom Properties (variáveis), Grid/Flexbox, `clamp()`, `aspect-ratio`, `@media (prefers-color-scheme)`, `@media (prefers-reduced-motion)`
- **JavaScript ES6+** vanilla: IIFE, `IntersectionObserver`, `fetch`, `FormData`, módulos CSS-in-JS para animações
- **Design System** próprio: tokens de cor, tipografia, espaçamento, sombras, bordas, transições
- **Tema escuro/claro** automático (respeita `prefers-color-scheme`) + toggle manual via `data-theme`
- **Animações** performáticas: `transform`/`opacity`, `will-change`, respecta `prefers-reduced-motion`
- **Acessibilidade**: foco visível, contraste AA+, navegação por teclado, ARIA labels, `lang="pt-BR"`
- **SEO básico**: meta description, Open Graph ready, semantic HTML
- **Google Fonts**: Space Grotesk (display) + Inter (body) + JetBrains Mono (code)
- **Formspree** para formulário de contato (sem backend)

---

## 📂 Estrutura do Projeto

```
portfolio/
├── index.html      # Estrutura semântica + SEO + acessibilidade
├── styles.css      # Design system completo (tokens, reset, components, layout, animations)
├── config.js       # Dados do portfólio (fácil edição — single source of truth)
├── script.js       # Módulos: nav mobile, scroll reveal, contadores, formulário, render dinâmico
└── README.md       # Este arquivo
```

---

## ▶️ Como Rodar Localmente

> **Importante:** Não abra `index.html` direto no browser (`file://`). Use um servidor local para evitar erros de CORS/fontes/JS.

### Opção 1: VS Code + Live Server (recomendado)
1. Instale a extensão **"Live Server"** (Ritwick Dey)
2. Botão direito no `index.html` → **Open with Live Server**
3. Abre em `http://127.0.0.1:5500`

### Opção 2: Python
```bash
cd portfolio
python -m http.server 8000
# Acesse http://localhost:8000
```

### Opção 3: Node.js
```bash
cd portfolio
npx serve
# ou: npx http-server
```

### Opção 4: PHP
```bash
cd portfolio
php -S localhost:8000
```

---

## ✏️ Como Personalizar

Tudo editável em **`config.js`** — não precisa tocar no HTML/CSS/JS:

```javascript
// 1. Dados pessoais
profile: { name, shortName, title, subtitle, location, education, status, bio }

// 2. Contatos (inclui Formspree ID para o formulário)
contact: { email, phone, whatsapp, github, linkedin, formspreeId }

// 3. Conhecimentos (categorias + skills + nível + progresso %)
conhecimentos: [ { category, icon, skills: [{ name, level, progress }] } ]

// 4. Projetos
projetos: [ { id, name, description, technologies[], objective, image, github, status } ]

// 5. Formação
formacao: [ { period, course, institution, details, status, highlights[] } ]

// 6. Configurações do site
site: { favicon, themeColor, language }
```

**Ícones disponíveis para categorias:** `monitor`, `network`, `terminal`, `code`, `shield`, `tools`

**Status de projeto:** `em-desenvolvimento` | `planejado` | `concluido`

---

## ♿ Acessibilidade & Qualidade

- ✅ HTML semântico (`header`, `nav`, `main`, `section`, `article`, `footer`, `time`, `address`)
- ✅ ARIA labels/roles onde necessário
- ✅ Navegação 100% por teclado (Skip links, focus visible, Escape para fechar menu)
- ✅ Contraste WCAG AA em ambos os temas
- ✅ `prefers-reduced-motion` respeitado (animações desativadas)
- ✅ `prefers-color-scheme` detectado automaticamente
- ✅ Imagens com `loading="lazy"` e `alt` apropriados
- ✅ Formulário com validação nativa + feedback visual
- ✅ Meta viewport correta (`viewport-fit=cover` para notches)

---

## 📄 Licença

MIT License — Sinta-se à vontade para usar como base para seu próprio portfólio.  
**Créditos apreciados** (link para este repo ou menção ao autor).

---

## 🤝 Conecte-se

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/seuusuario)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/seuusuario)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:luisotavio.arruda@email.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5514999999999)

---

> **Desenvolvido com ❤️ e café** — Código limpo, sem dependências, feito para durar.  
> **Última atualização:** Novembro 2025