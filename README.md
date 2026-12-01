# Jira: JQL básico, filtros salvos e dashboards

Laboratório 2 da minha trilha prática de estudos em **Atlassian: Jira + Confluence**.

## Objetivo

Aprender a utilizar a **Jira Query Language (JQL)** para realizar pesquisas personalizadas, filtrar work items de acordo com diferentes critérios e salvar consultas para reutilização.

O laboratório também tem como objetivo criar um dashboard com gadgets para visualizar e acompanhar o andamento das atividades do projeto LAB.

## Arquitetura

![Arquitetura](prints/Arquitetura.png)

## O que foi realizado

1. Acessei a busca de work items e alternei para o modo avançado (JQL).
2. Executei consultas utilizando a sintaxe básica da JQL.
3. Criei uma consulta para identificar work items que ainda não foram concluídos.
4. Realizei uma pesquisa de itens recentes, ordenando os resultados por prioridade.
5. Salvei uma consulta como filtro para facilitar futuras pesquisas.
6. Criei um dashboard e adicionei dois gadgets para visualizar informações do projeto Jira: Primeiro Projeto, Work Itens e Subtarefas.
7. Organizei e salvei as consultas JQL em um arquivo de texto para documentação e consulta futura.

## Consultas JQL

As consultas utilizadas durante o laboratório foram organizadas para demonstrar diferentes formas de pesquisa no Jira.

**Todos os itens do projeto, mais novos primeiro**
project = Jira: Primeiro Projeto, Work Itens e Subtarefas ORDER BY created DESC

**Itens em aberto (base do filtro Todos Chamados Abertos)**
project = Jira: Primeiro Projeto, Work Itens e Subtarefas AND statusCategory != Done ORDER BY created DESC

**Itens da última semana por prioridade**
project = Jira: Primeiro Projeto, Work Itens e Subtarefas AND created >= -7d ORDER BY priority DESC, created ASC

## Evidências do laboratório

Os prints abaixo registram as principais etapas e configurações realizadas durante o exercício.

### Busca 01 utilizando JQL

![Consulta JQL 01](prints/jqlfiltro1.png)

### Busca 02 utilizando JQL

![Consulta JQL 02](prints/jqlfiltro2.png)

### Busca 03 utilizando JQL

![Consulta JQL 03](prints/jqlfiltro3.png)

### Filtro salvo

![Filtro Salvo](prints/filtronovo.png)

### Dashboard do projeto LAB

![Dashboard](prints/Dashboard.png)

## O que aprendi

- Utilizar JQL para realizar pesquisas personalizadas no Jira.
- Aplicar condições e critérios para localizar work items específicos.
- Utilizar ordenação para organizar os resultados de uma consulta.
- Salvar filtros para reutilizar pesquisas sem precisar reconstruir as consultas.
- Criar dashboards e configurar gadgets para centralizar informações do projeto.
- Utilizar dashboards como ferramenta de acompanhamento e visualização do progresso das atividades.

## Área de conhecimento

**Atlassian Jira —** gerenciamento de work items, JQL, filtros salvos e dashboards.

## Limpeza e gerenciamento de recursos

O laboratório foi realizado utilizando o plano **Atlassian Free**, sem custos adicionais.
