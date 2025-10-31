# ONG Exemplo — Plataforma Web

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/seuusuario/plataforma-ong/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Accessibility](https://img.shields.io/badge/WCAG-2.1%20AA-brightgreen.svg)](https://www.w3.org/WAI/WCAG21/quickref/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/seuusuario/plataforma-ong/actions)

Plataforma web acessível e otimizada para ONGs, desenvolvida com foco em usabilidade, Single Page Application (SPA), validação avançada de formulários e conformidade com WCAG 2.1 Nível AA. Permite gerenciamento de atividades, divulgação de projetos, captação de recursos e engajamento de voluntários.

## 📋 Visão Geral

Este projeto é uma entrega acadêmica que demonstra habilidades em desenvolvimento web moderno, incluindo HTML5 semântico, CSS3 responsivo, JavaScript modular, acessibilidade, otimização para produção e controle de versão profissional. A plataforma simula um ambiente real de ONG, com funcionalidades como SPA, validação de dados e modo escuro.

### Funcionalidades Principais
- **SPA Básico:** Navegação dinâmica sem recarregar páginas (usando History API).
- **Validação Avançada:** Verificação de consistência em formulários (CPF, e-mail) com avisos visuais e mensagens específicas.
- **Acessibilidade WCAG 2.1 AA:** Navegação por teclado, alto contraste, modo escuro, suporte a leitores de tela.
- **Otimização para Produção:** CSS/JS/HTML minificados, imagens comprimidas (WebP).
- **Componentes Reutilizáveis:** Cards, botões, modals e toasts via templates JavaScript.
- **Responsividade:** Grid customizado de 12 colunas com 5+ breakpoints.

## 🚀 Instalação e Uso

### Pré-requisitos
- Navegador moderno (Chrome, Firefox, Edge).
- Git instalado.
- Servidor local (ex.: Live Server no VS Code) para SPA.

### Instalação
1. Clone o repositório: `git clone https://github.com/seuusuario/plataforma-ong.git`.
2. Entre na pasta: `cd plataforma-ong`.
3. Abra `index.html` em um servidor local (SPA requer servidor para evitar CORS).

### Uso
- Navegue pelas páginas via menu (SPA carrega conteúdo dinamicamente).
- Preencha formulários com validação em tempo real (ex.: CPF deve ser válido).
- Ative modo escuro/alto contraste via toggle no header.
- Teste acessibilidade com ferramentas como WAVE ou NVDA.

## 🛠️ Tecnologias Utilizadas
- **Frontend:** HTML5, CSS3 (modular), JavaScript (ES6+).
- **Ferramentas:** Git/GitHub (GitFlow), CSSNano (minificação), Terser (JS), TinyPNG (imagens).
- **Acessibilidade:** WCAG 2.1 AA (contrast checker, ARIA).
- **Outros:** SPA com History API, templates JS para reutilização.

## ♿ Acessibilidade (WCAG 2.1 Nível AA)
- **Navegação por Teclado:** Todos os componentes (botões, links, formulários) são acessíveis via Tab/Enter/Escape.
- **Estrutura Semântica:** HTML5 com roles ARIA (ex.: `role="main"`, `aria-labelledby`).
- **Contraste:** Mínimo 4.5:1 para texto normal (validado com ferramentas como Contrast Checker).
- **Leitores de Tela:** Suporte completo (NVDA, JAWS) com labels descritivos.
- **Alto Contraste/Modo Escuro:** Toggle acessível no header, com estilos alternativos que mantêm legibilidade.

## 📦 Otimização para Produção
- **Minificação:** CSS/JS/HTML minificados usando CSSNano/Terser/HTMLMinifier (versões minificadas incluídas).
- **Compressão de Imagens:** Convertidas para WebP (redução de 50%+ em tamanho), otimizadas com TinyPNG.
- **Performance:** Lazy loading em imagens, código modular para carregamento eficiente.

## 📝 Contribuição
1. Fork o repositório.
2. Crie uma branch feature: `git flow feature start minha-feature`.
3. Commit suas mudanças: `git commit -m "feat: descrição"`.
4. Push e crie um PR para `develop`.
5. Aguarde revisão e mesclagem.

## 📄 Licença
Este projeto é de uso acadêmico. Licença MIT. Todos os direitos reservados à equipe desenvolvedora.

## 👥 Autor
Desenvolvido por IsabellaVytoria como parte da disciplina de Desenvolvimento Web Integrado (Entrega Final).

## 🔗 Links
- [Repositório GitHub](https://github.com/seuusuario/plataforma-ong)
- [Demo Online](https://seuusuario.github.io/plataforma-ong) (se hospedado)
- [Documentação WCAG](https://www.w3.org/WAI/WCAG21/quickref/)