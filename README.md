# 🗂️ Workspace Integrado — Portal de Materiais da Oficina

<p align="center">
  <a href="https://materiaisosm.vercel.app/">
    <img src="https://img.shields.io/badge/Acessar%20Portal-materiaisosm.vercel.app-2148C8?style=for-the-badge&logo=vercel&logoColor=white" alt="Materiais Online" />
  </a>
  <a href="https://forms-oficina.vercel.app/">
    <img src="https://img.shields.io/badge/Inscri%C3%A7%C3%B5es-forms--oficina.vercel.app-0F2D5F?style=for-the-badge" alt="Formulário de Inscrição" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Sem%C3%A2ntico%20Nativo-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Glassmorphism%20%26%20A11y-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+%20Progressivo-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SVG-Ícones%20Inline-FFB13B?style=for-the-badge&logo=svg&logoColor=black" alt="SVG" />
  <img src="https://img.shields.io/badge/Seguran%C3%A7a-CSP%20Estrita-10B981?style=for-the-badge" alt="CSP" />
  <img src="https://img.shields.io/badge/Vercel-Static%20Deploy-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

> Portal estático de acompanhamento prático e download de materiais da oficina **"Workspace Integrado: Organizando Projetos e Alinhando Negócios com o Notion"** (disciplina de **Organização, Sistemas e Métodos — IFBA → UESB**).

---

## 🎯 Sobre o Projeto

Construído em conjunto com o **[Sistema de Inscrições (`FormsOficina`)](https://github.com/jpedro-io/FormsOficina)**, este portal resolve a entrega didática durante e após o encontro presencial: em vez de enviar anexos soltos ou expor os rascunhos internos da equipe no Notion, reúne **os 10 blocos da oficina**, a **ficha prática da empresa fictícia (*Clínica Vida Plena*)** e os atalhos de inscrição e avaliação em uma página rápida, acessível e 100% funcional até com JavaScript desativado.

---

## ✨ Funcionalidades e Decisões de Interface

- 🔟 **Os 10 Blocos Expansíveis (`<details>` / `<summary>`):** cada etapa da oficina abre com clique, toque ou teclado (`Enter` / `Espaço`), apresentando o objetivo em linguagem direta, o que acontece na prática e o entregável final.
- 🪟 **Camada de Vidro (*Glassmorphism*) com Custo Controlado:**
  - *Vidro escuro* nas seções de navegação e índice; *vidro claro* (contraste `16,7:1`) nos textos longos de leitura e materiais;
  - Em telas menores que `900px`, congela a deriva do fundo e reduz o `backdrop-filter` para preservar bateria e fluidez em celulares intermediários.
- ♿ **Acessibilidade Exemplar:** respeita `prefers-reduced-motion`, `prefers-reduced-transparency` e `prefers-contrast: more` (trocando superfícies translúcidas por cores sólidas automaticamente), além de manter contraste mínimo auditado acima da **WCAG AA**.
- 📊 **Barra de Progresso de Leitura & Navegação Reativa:** indica visualmente o avanço pela página, destaca a seção atual com `aria-current` e copia links com confirmação instantânea.
- 🔐 **Zero Coleta de Dados & CSP Máxima:** `form-action 'none'`, `frame-ancestors 'none'` e ausência total de estilos inline no HTML — todas as animações dinâmicas usam apenas variáveis via CSSOM para respeitar `style-src 'self'`.

---

## 🛠️ Linguagens, Ferramentas e Tecnologias Utilizadas

Cada elemento técnico foi desenhado sem bibliotecas externas para alcançar carregamento imediato e zero manutenção:

| Linguagem / Ferramenta | Categoria | Para que foi usada no projeto |
| :--- | :--- | :--- |
| **HTML5 (`<details>`, ARIA, Caminhos Relativos)** | Marcação Semântica | Estrutura completa de página única (`index.html`) usando elementos interativos nativos e caminhos relativos, garantindo que o site funcione igual via `file://`, subdiretório ou domínio raiz. |
| **CSS3 (Custom Properties, Backdrop Filter & Media Queries)** | Estilização & Acessibilidade | Tokens de cor (`#2148C8`, `#17358F`, `#111317`), sistema duplo de vidro sem sombras pesadas, breakpoints em `900px` e `560px` e adaptações automáticas de movimento, transparência e alto contraste (`styles.css`). |
| **JavaScript (ES6+ Progressivo)** | Aprimoramento de UX | Entrada escalonada dos cartões (`IntersectionObserver`), cabeçalho reativo ao rolar, barra superior de leitura, brilho sutil guiado por ponteiro fino em desktops e cópia de link para a área de transferência (`app.js`). |
| **SVG Inline** | Iconografia | Ícones vetoriais ultraleves de download e link externo embutidos diretamente no documento, evitando carregamento de pacotes de fontes de ícones. |
| **PDF Institucional (`materiais/`)** | Recurso Didático | Hospedagem direta da ficha de estudo de caso (`ficha-clinica-vida-plena.pdf`) usada pelos participantes durante a dinâmica prática no Notion. |
| **Vercel (`vercel.json`)** | Segurança & Hospedagem | Entrega global via CDN e injeção declarativa dos cabeçalhos HTTP de segurança (`Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy` e `Permissions-Policy`). |

---

## 🚀 Como Usar e Rodar Localmente

Como o projeto utiliza apenas padrões web nativos com caminhos relativos, não há `npm install` nem etapa de compilação:

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/jpedro-io/MateriaisOsm.git
   cd MateriaisOsm
   ```

2. **Abra diretamente ou sirva por HTTP:**
   - **Modo direto:** dê duplo clique em `index.html` no seu gerenciador de arquivos.
   - **Servidor local (opcional):**
     ```bash
     python3 -m http.server 8000
     # abra http://localhost:8000
     ```

3. **Publicação na Vercel:**  
   Importe o repositório com *Framework Preset: Other*, *Build Command* vazio e *Output Directory: `.`*. O arquivo `vercel.json` aplica automaticamente todas as políticas de segurança.

---

## 📂 Estrutura do Projeto

```text
MateriaisOsm/
├── index.html                           # Página única com abertura, 10 blocos, materiais, avaliação e equipe
├── styles.css                           # Design tokens, camadas de vidro, responsividade e regras de acessibilidade
├── app.js                               # Animações conscientes, barra de leitura, destaque de seção e avisos
├── assets/
│   ├── card-divulgacao.jpg              # Arte oficial de divulgação da oficina (alta resolução + versão 480px)
│   └── ifba-logo-branco.png             # Identidade visual institucional no cabeçalho e favicon
├── materiais/
│   └── ficha-clinica-vida-plena.pdf     # Estudo de caso prático utilizado em sala pelos alunos
└── vercel.json                          # Cabeçalhos rígidos de segurança HTTP (CSP, nosniff, Permissions-Policy)
```

---

## 👤 Autor

Desenvolvido por **João Pedro Campos Rocha** ([`@jpedro-io`](https://github.com/jpedro-io)) · Bacharelado em Sistemas de Informação — **IFBA Campus Vitória da Conquista**.
