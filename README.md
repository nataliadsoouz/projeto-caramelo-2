# 🐾 Projeto Caramelo

### 🌍 Plataforma ONG — Experiência Prática I  
**Curso:** Análise e Desenvolvimento de Sistemas  
**Instituição:** Cruzeiro do Sul Virtual (UNIFRAN)  
**Ano:** 2025  

---

## 💛 Sobre o Projeto

O **Projeto Caramelo** é uma plataforma web desenvolvida como parte da *Experiência Prática I* do curso de ADS.  
Seu objetivo é representar uma **ONG fictícia** dedicada ao **resgate de animais abandonados** e **apoio a famílias em vulnerabilidade social**, destacando boas práticas de acessibilidade, semântica e organização de código.

---

## 🧩 Estrutura do Projeto

O site é composto por 8 páginas interligadas:

| Página | Função |
|--------|---------|
| **index.html** | Página inicial com missão, visão e valores da ONG |
| **sobre.html** | História e equipe do Projeto Caramelo |
| **projetos.html** | Descrição dos projetos sociais |
| **voluntariado.html** | Formulário de cadastro de voluntários |
| **doacoes.html** | Formulário de doação e barra de progresso |
| **transparencia.html** | Gráficos e relatórios de transparência |
| **contato.html** | Formulário de contato e localização |
| **blog.html** | Publicações e notícias da ONG |

---

## ⚙️ Tecnologias Utilizadas

- **HTML5**  
- **CSS3**  
- **JavaScript** (gráficos e máscaras de formulário)  
- **W3C Validator** (validação sem erros)  
- **GitHub Pages** (publicação)

---

## 🧠 Requisitos Atendidos

✅ Estrutura semântica e acessível (`header`, `main`, `footer`, `aria-label`, `role`)  
✅ Formulários com validação e máscaras  
✅ Elementos multimídia (`audio`, `video`, `canvas`)  
✅ Gráficos em `<canvas>` (pizza, linha e barras)  
✅ Responsividade e organização de pastas  
✅ README e link público no GitHub  

---

## 👩🏽‍💻 Autoria

**Desenvolvido por:** Natália Santos de Souza  
**Projeto fictício:** *Projeto Caramelo — Amor que transforma vidas*  
**Data:** Outubro de 2025
---

## 🎨 Entrega II – Estilização e Leiautes (CSS3)

Esta versão do projeto (*Projeto Caramelo 2*) evolui a Entrega I com foco em **estilização avançada, leiautes responsivos e componentes de interface**, conforme solicitado na disciplina.

### ✅ Sistema de Design
- Criação de um **design system** com variáveis CSS (`:root`) para:
  - Paleta com **8+ cores** (primárias, secundárias, neutras, feedback).
  - Escala tipográfica com **múltiplos tamanhos** (`--fs-xs` até `--fs-3xl`).
  - Sistema de espaçamento modular (**8px, 16px, 24px, 32px, 48px, 64px**).
- Unificação visual com uso de `font-family` base e ajustes em `body`, títulos e componentes.

### ✅ Leiautes Responsivos (Grid + Flexbox)
- **Cabeçalho** utilizando Flexbox para alinhar marca, menu e botão hambúrguer.
- Criação de `main.layout-padrao` com **CSS Grid** para organizar os cards por página.
- Implementação de um **grid customizado de 12 colunas** (`.grid-12` + utilitários `.col-span-*`).
- Definição de **5 breakpoints** principais para responsividade:
  - `480px`, `640px`, `768px`, `1024px`, `1280px`.

### ✅ Navegação Sofisticada
- Menu principal atualizado com:
  - **Botão hambúrguer** para navegação mobile (`.nav-toggle`).
  - **Submenu dropdown** `"A ONG"` com links para *Sobre*, *Projetos* e *Voluntariado*.
- Estados de foco e hover aprimorados para acessibilidade (WCAG).

### ✅ Componentes de Interface
- **Cards responsivos** para projetos, seções informativas e listagens.
- **Botões** com estados visuais de `hover`, `focus`, `active` e `disabled`.
- **Formulários estilizados** com feedback de validação visual usando pseudo-classes `:valid` e `:invalid`.
- Implementação de componentes de **feedback**:
  - `alert` informativo no formulário de contato.
  - `toast` simulando envio de mensagem no contato.
  - `modal` acessível na página de doações explicando o uso dos recursos.

>
