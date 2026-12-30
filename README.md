<p align="center">
  <img src="docs/tela-inicial.png" alt="Tela inicial do Sorteio de Prêmios" width="100%">
</p>

<h1 align="center">Sorteio de Prêmios</h1>

<p align="center">Sorteio ao vivo para eventos internos: monte o evento, sorteie e gere o relatório de ganhadores.</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
  <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

<p align="center">
<a href="https://hmach4do.github.io/sorteio-imperio/"><b>Ver demonstração</b></a> · <a href="#sobre">Sobre</a> · <a href="#funcionalidades">Funcionalidades</a> · <a href="#decisões-técnicas">Decisões técnicas</a> · <a href="#como-rodar">Como rodar</a>
</p>

<br>

## Sobre

Feito para as confraternizações do RH. Roda num notebook ligado ao telão, é controlado por uma pessoa só e não precisa de instalação.

## Funcionalidades

- Lista de participantes colada direto da planilha (nome e cargo)
- Sorteio animado, com modo tela cheia
- Controle de estoque e reserva dos prêmios
- Opção "Passou a vez" quando o ganhador não está presente
- Relatório final de quem ganhou o quê, com exportação em CSV
- Visual responsivo, também no celular

## Decisões técnicas

| Decisão | Motivo |
|---|---|
| Sorteio com `crypto.getRandomValues` | Usa o gerador aleatório seguro do navegador, em vez de `Math.random` |
| Estado salvo no `localStorage` | Recarregar a página não perde o andamento do evento |
| Um único arquivo HTML, sem dependências | Abre em qualquer notebook, sem instalar nada |
| Dados só no navegador | A lista de participantes não é enviada a nenhum servidor |

## Como rodar

Baixe o repositório e abra o `index.html` no navegador.

> Os nomes da demonstração são fictícios.

<br>

<p align="center"><sub>Desenvolvido por <a href="https://github.com/HMach4do">Heleonora Machado</a></sub></p>
