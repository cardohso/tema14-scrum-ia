# Tema 14 · Human–AI teaming no Scrum

Página web interativa sobre o que muda nas responsabilidades, nos eventos e na Definition of Done do Scrum quando agentes de IA escrevem código. A pergunta central é: **quando um agente de IA escreve o código, quem responde por ele?**

Trabalho da unidade de Agile (Assignment 4, turma P2), feito em Scrum ao longo de 3 sprints.

- **Site publicado:** https://human-ai-teaming.netlify.app
- **Backlog (Jira):** https://cardohso.atlassian.net, projeto T1T "Tema 14"

## Equipa

| Pessoa | Responsabilidade no Scrum |
| --- | --- |
| Vasco Duarte | Product Owner |
| João Cardoso | Scrum Master |
| Afonso Lemos | Developer |
| Artur Capelossi | Developer |

O professor faz de Cliente.

## O que tem a página

1. **Percurso em 3 passos:** responsabilidades, eventos e Definition of Done, com o que diz o Scrum Guide 2020 e o que muda com agentes de IA. O Scrum Guide 2020 já não fala em papéis, mas em responsabilidades (*accountabilities*) dentro de uma única Scrum Team.
2. **Estudos reais:** METR 2025 e DORA 2025, com barras e números animados e as limitações.
3. **Simulação:** 5 decisões de um sprint com um agente. Não há respostas certas: cada decisão mexe na qualidade, na velocidade e na confiança, e no fim aparece um perfil.
4. **Quiz "Quem responde?":** 5 situações, com explicação e fonte.
5. **Construtor de Definition of Done:** escolhes os critérios em etiquetas, o texto escreve-se numa janela ao lado e podes copiá-lo.
6. **Referências:** 9 fontes, com ligação para onde cada uma é usada (`referencias.html`).
7. **Chatbot BOTSchool.ai:** responde a perguntas sobre o conteúdo da página.

O mascote **Prompt**, uma janela de terminal com pernas desenhada em SVG, acompanha a página e reage no quiz e na simulação.

Tem modo claro e escuro, uma barra de progresso em forma de sprint board (em cima no topo da página e na lateral ao descer), pode usar-se com o teclado, adapta-se ao telemóvel e respeita a opção de reduzir movimento do sistema.

O estilo visual é inspirado em [joshwcomeau.com](https://www.joshwcomeau.com/), escrito de raiz: não usa código, letra nem desenhos do original.

## Como funciona

- Site estático: só HTML, com CSS e JavaScript no próprio ficheiro. Não há build nem dependências.
- Cada alteração na branch `main` é publicada automaticamente na Netlify.
- O chatbot é carregado pelo script do BOTSchool.ai no fim de `index.html` e `referencias.html`. Só funciona nos domínios que estão na lista do canal do BOTSchool.

| Ficheiro | Conteúdo |
| --- | --- |
| `index.html` | Página principal: percurso, estudos, simulação, quiz e construtor |
| `referencias.html` | Página de referências |

## Ver localmente

```bash
git clone https://github.com/cardohso/tema14-scrum-ia
cd tema14-scrum-ia
python3 -m http.server 8000
```

Depois abre http://localhost:8000. O chatbot não aparece em localhost, porque esse domínio não está na lista do canal.

## Como trabalhamos

- Uma branch por tarefa, com o código do Jira no nome (por exemplo `feature/T1T-12-simulacao-de-decisoes`).
- Cada alteração entra por pull request, e os commits e comentários no código indicam a tarefa (`T1T-xx`).
- Definition of Done: página responsiva e acessível, publicada na Netlify, critérios de aceitação aceites pelo PO, conteúdo verificado por uma pessoa com fonte indicada, e todo o código gerado por IA revisto e compreendido por uma pessoa identificada.

## Uso de IA

Usámos ferramentas de IA neste projeto, por exemplo o Claude Code na integração do chatbot (PR #6), para esconder o badge da Netlify (PR #7), no redesign atual da página e das referências, incluindo texto reescrito e o mascote (PR #10), na simulação sem certo nem errado (PR #11) e neste README. A lista completa das ferramentas, e para que foram usadas, está na declaração de uso de IA do relatório final. A equipa responde por todo o conteúdo e código.
