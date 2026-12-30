<div align="center">

# 🎁 Sorteio de Prêmios

**Sorteio de prêmios ao vivo para eventos internos: monte o evento, sorteie com emoção e gere o relatório no final.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

**[🔗 Ver demonstração](https://hmach4do.github.io/sorteio-imperio/)**

<img src="docs/sorteio.png" alt="Tela inicial do sorteio" width="90%">

</div>

## 📑 Índice
- [Sobre](#-sobre)
- [Funcionalidades](#-funcionalidades)
- [Como funciona](#-como-funciona)
- [Tecnologias](#-tecnologias)
- [Como rodar](#-como-rodar)

## 💡 Sobre
Feito para as confraternizações do RH: roda num notebook ligado ao telão, é controlado por uma pessoa só e não precisa de internet nem de instalação.

## ✨ Funcionalidades
- 📋 Cola a lista de participantes direto da planilha (nome e cargo)
- 🎰 Sorteio animado, com modo tela cheia para o telão
- 📦 Controle de estoque e reserva dos prêmios
- 🔁 Botão **"Passou a vez"** para quando o ganhador não está presente
- 📊 Relatório completo de quem ganhou o quê
- 📱 Visual no estilo iOS, responsivo para celular

## 🔄 Como funciona
```mermaid
flowchart LR
  A[Cadastrar evento<br/>e participantes] --> B[Cadastrar prêmios]
  B --> C[Sortear ao vivo]
  C -->|ausente| D[Passou a vez]
  D --> C
  C --> E[Relatório final]
```

## 🛠️ Tecnologias
HTML, CSS e JavaScript puros, num único arquivo e **sem dependências**. Publicado no GitHub Pages.

## 🚀 Como rodar
Baixe o repositório e abra o `index.html` no navegador. Só isso.

> ℹ️ Os nomes de participantes da demonstração são fictícios.

---

<div align="center">

Feito por **[Heleonora Machado](https://github.com/HMach4do)**

</div>
