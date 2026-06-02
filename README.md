# William Weiss — Agente Comercial Santander PJ

Landing page institucional para William Weiss, Agente Comercial Santander especializado em abertura de Contas PJ para MEIs e microempresas na Grande Florianópolis.

---

## Sobre o projeto

Site desenvolvido com foco em conversão, credibilidade e experiência do usuário. O objetivo é apresentar os serviços do William de forma clara, profissional e confiável — convertendo visitantes em clientes via WhatsApp.

---

## Stack

- **HTML5** semântico
- **CSS3** — variáveis, grid, flexbox, animações, responsividade
- **JavaScript** vanilla — sem frameworks ou dependências externas
- **Google Fonts** — Cormorant Garamond + Manrope
- **Google Analytics 4** — rastreamento de tráfego e comportamento (ID: `G-WSV58JJ3FM`)

---

## Estrutura do projeto

```
william-weiss/
├── index.html                  # Página principal
├── README.md                   # Documentação
├── package.json                # Configuração do projeto
├── .gitignore                  # Arquivos ignorados pelo Git
└── assets/
    ├── css/
    │   └── style.css           # Estilos globais
    ├── js/
    │   └── script.js           # Comportamentos e interações
    ├── images/
    │   ├── logoWW.png          # Logo William Weiss
    │   ├── logoS.png           # Logo Santander
    │   └── FotoWW.png          # Foto do consultor
    └── favicon/
        ├── favicon.ico         # Ícone multi-resolução
        ├── favicon-32x32.png   # Ícone 32px
        └── apple-touch-icon.png # Ícone iOS 180px
```

---

## Funcionalidades

- Design responsivo (mobile-first)
- Navbar com co-branding e menu hamburguer funcional
- Hero com card premium e animações de reveal
- Seções: Soluções, Benefícios, Processo, Diferenciais, Sobre, Depoimentos, FAQ
- Botão WhatsApp flutuante
- FAQ com acordeão
- Footer institucional completo
- Favicon personalizado

---

## Como usar

Não requer build ou instalação. Basta abrir o `index.html` em um navegador ou publicar os arquivos em qualquer hospedagem estática (GitHub Pages, Netlify, Vercel, etc.).

```bash
# Clonar o repositório
git clone https://github.com/gweissrs/william-weiss.git

# Abrir no navegador
open index.html
```

---

## Decisões técnicas

- **Sem frameworks** — mantém performance máxima e zero dependências
- **CSS puro com variáveis** — sistema de design consistente e fácil de manter
- **IntersectionObserver** — animações de reveal sem impacto na performance
- **mix-blend-mode** — tratamento de logos com fundo preto sem edição de imagem
- **Cormorant Garamond + Manrope** — combinação editorial premium com legibilidade digital
- **Google Analytics 4 via gtag.js** — script assíncrono no `<head>` para não bloquear renderização

---

## Contato

**William Weiss** — Agente Comercial Santander PJ  
📍 Grande Florianópolis, SC  
💬 [WhatsApp](https://wa.link/vmlz0o)  
📸 [Instagram](https://www.instagram.com/solucoes.financeiras.pj)  
💼 [LinkedIn](https://www.linkedin.com/in/william-rodrigues-weiss/)
