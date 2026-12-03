---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code leva o GitHub Copilot ao editor de código que você já usa. No Visual Studio Code e no GitHub Codespaces, você usará o modo de agente do Copilot Chat, conectará ferramentas externas pelo MCP e usará agentes personalizados — tudo sem sair do IDE, onde o Copilot tem acesso aos seus arquivos, ao terminal e aos problemas.

Você começará adicionando instruções personalizadas e observando o Copilot segui-las; depois, usará o modo de agente para desenvolver uma funcionalidade de filtragem na interface, na camada de dados e nos testes. Em seguida, conectará o servidor Playwright MCP e deixará o Copilot controlar um navegador para testar a funcionalidade antes de abrir um pull request. Por fim, você revisará e usará um agente personalizado para tarefas de acessibilidade e, depois, acompanhará, orientará e iterará nas alterações do Copilot — tudo sem sair do editor.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-----------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e Codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione e verifique instruções personalizadas no VS Code |
| [2. Modo de agente][ex2] | Geração de código | Desenvolva uma funcionalidade de filtragem com o modo de agente |
| [3. MCP com o Playwright][ex3] | Ferramentas externas | Teste a funcionalidade em um navegador com o servidor Playwright MCP |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revise e use agentes personalizados |
| [5. Gerenciamento de agentes][ex5] | Monitoramento | Acompanhe e oriente sessões de agentes |
| [6. Iteração][ex6] | Revisão | Revise localmente o trabalho do Copilot e escolha os próximos passos |
| [Opcional: integre o Foundry][foundry-toolkit] | Agentes de IA | Prepare um modelo, implante um agente e conecte-o ao site em três módulos com o VS Code e o Foundry Toolkit |

## Pré-requisitos

Antes de participar deste workshop, confira se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Não tem um plano pago? Estudantes com status verificado podem usar o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui o agente, o MCP, a revisão de código e os recursos do Copilot CLI usados neste workshop — assim, você pode concluir todos os percursos com ele.

[callout-student-plan-education]: https://github.com/education/students

## Comece

**[Comece pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
