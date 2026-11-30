# EstudaFlow — Documentação consolidada e corrigida

**Instituição:** Centro Universitário de Brasília (CEUB)  
**Curso:** Engenharia de Software  
**Disciplina:** Engenharia de Requisitos  
**Projeto:** EstudaFlow — Sistema de Organização de Estudos  
**Autor:** Felipe Roosevelt Duarte  
**Matrícula:** preencher com o número correto  
**Data da revisão:** 30 de novembro de 2026

> **Nota de integridade:** esta documentação separa o que foi observado no código-fonte do que representa proposta, requisito ou evolução futura. A inspeção foi feita sobre o arquivo `index.html` do repositório original. Não foram inventados resultados de entrevistas, testes com usuários, banco de dados, autenticação, hospedagem ou funcionalidades de servidor.

---

## Sumário

1. Apresentação do projeto
2. Objetivos e público-alvo
3. Escopo e situação atual
4. Requisitos e funcionalidades
5. Regras de negócio e limitações
6. Arquitetura e tecnologias verificadas
7. Interface e recursos encontrados
8. Modelagem e dados
9. Organização e desenvolvimento
10. Testes e resultados da inspeção
11. Segurança, privacidade e limitações
12. Publicação, manutenção e próximos passos
13. Conclusão
14. Referências e repositórios

---

## 1. Apresentação do projeto

O EstudaFlow é um protótipo de aplicação web voltado à organização da rotina de estudos. A proposta é reunir em uma interface recursos que ajudem o estudante a visualizar tarefas, organizar horários e acompanhar atividades de estudo.

A versão de código analisada está concentrada em um único arquivo HTML, que contém a estrutura da página, estilos e scripts JavaScript. O arquivo carrega Tailwind CSS e fontes do Google Fonts por CDN. Não foi encontrada uma aplicação de servidor separada.

Este documento descreve o projeto com base no código disponível e mantém os requisitos de evolução identificados como propostas, sem afirmar que já estejam implementados.

## 2. Objetivos e público-alvo

### 2.1 Objetivo geral

Apresentar uma ferramenta web que auxilie estudantes a organizar atividades e horários de estudo em uma interface centralizada.

### 2.2 Objetivos específicos

- Apresentar um painel com informações da rotina de estudos.
- Permitir interação com tarefas/metas de estudo demonstrativas.
- Exibir e editar blocos de cronograma semanal.
- Oferecer um temporizador de foco no formato Pomodoro.
- Disponibilizar flashcards para revisão.
- Permitir ajustes básicos de perfil e aparência da interface.

Esses objetivos descrevem o que o protótipo busca oferecer. A presença de elementos na interface não significa que os dados estejam conectados a uma conta ou salvos em um servidor.

### 2.3 Público-alvo

Estudantes que desejam visualizar e organizar atividades de estudo, tarefas e horários em uma interface web.

As personas com nomes, idades e rotinas específicas foram retiradas desta versão porque não há evidência de entrevistas ou validação que comprove que representem usuários reais. Caso sejam exigidas pela disciplina, podem ser incluídas novamente como **personas hipotéticas**, identificadas expressamente como perfis fictícios de apoio ao projeto.

## 3. Escopo e situação atual

### 3.1 O que foi encontrado no código

| Recurso | Evidência no arquivo analisado | Situação |
|---|---|---|
| Tela inicial e apresentação do sistema | Seções HTML da tela de boas-vindas | Encontrado |
| Interface de acesso com senha opcional | Controles de login e acesso livre | Interface encontrada; autenticação real não comprovada |
| Painel | Componentes de painel e contadores | Encontrado |
| Tarefas/metas | Formulários e funções JavaScript para adicionar e renderizar tarefas | Interação prevista no código |
| Cronograma semanal | Formulário e funções para blocos de horário | Interação prevista no código |
| Pomodoro | Interface e lógica associada ao temporizador | Encontrado no código |
| Flashcards | Componentes e contadores de revisão | Encontrado no código |
| Perfil | Campos e funções de configuração | Interface encontrada |
| Tema claro/escuro | Funções de alternância e uso de `localStorage` | Persistência da preferência de tema encontrada |
| Banco de dados remoto | Nenhuma integração identificada | Não encontrado |
| API ou back-end | Nenhuma chamada `fetch`, `XMLHttpRequest` ou arquivo PHP identificado | Não encontrado |
| Autenticação segura por servidor | Nenhum serviço de autenticação ou sessão de servidor identificado | Não encontrado |

### 3.2 Limites do que está implementado

O repositório original analisado contém somente `index.html`. Não foram encontrados arquivos PHP, scripts SQL, esquema MySQL, controladores, modelos, rotas de API ou configuração de servidor.

As tarefas, o cronograma e outras informações demonstrativas são mantidos no estado JavaScript da página. A inspeção encontrou uso de `localStorage` para a preferência de tema (`estudaflow_dark`), mas não encontrou persistência equivalente para tarefas, perfil ou cronograma.

A tela de acesso oferece opções com senha e sem senha, mas isso não equivale a cadastro de usuário, validação de credenciais em servidor, controle de sessão ou proteção de dados pessoais.

### 3.3 Recursos fora da implementação comprovada

Não devem ser descritos como concluídos: contas individuais com autenticação real, recuperação de senha por e-mail, sincronização entre dispositivos, banco de dados, isolamento de dados por estudante, notificações externas ou operação com múltiplos usuários.

A definição do MVP e a priorização final das entregas ficam **em aberto para decisão posterior**.

## 4. Requisitos e funcionalidades

Os itens desta seção descrevem o comportamento desejado do produto. A coluna de situação evita confundir especificação com implementação.

| ID | Requisito proposto | Situação verificada |
|---|---|---|
| RF01 | Exibir uma tela inicial de apresentação do EstudaFlow | Encontrado |
| RF02 | Permitir entrar na interface por meio da opção de acesso livre | Interface encontrada; não representa autenticação |
| RF03 | Exibir um painel com resumo da rotina de estudos | Encontrado no HTML |
| RF04 | Adicionar e visualizar tarefas/metas de estudo | Há formulário e funções JavaScript; teste funcional em navegador pendente |
| RF05 | Marcar tarefas como concluídas | Há estado e controles relacionados; teste funcional em navegador pendente |
| RF06 | Exibir cronograma semanal | Encontrado no HTML |
| RF07 | Adicionar blocos ao cronograma | Há formulário e função JavaScript; teste funcional em navegador pendente |
| RF08 | Utilizar temporizador Pomodoro | Interface e código relacionados encontrados; teste funcional em navegador pendente |
| RF09 | Consultar e interagir com flashcards | Interface e código relacionados encontrados; teste funcional em navegador pendente |
| RF10 | Alterar informações básicas do perfil | Interface e função de configuração encontradas; persistência não comprovada |
| RF11 | Alternar entre tema claro e escuro | Encontrado; preferência gravada no armazenamento local do navegador |
| RF12 | Manter dados do usuário disponíveis em diferentes sessões e dispositivos | Não implementado/comprovado no código analisado |
| RF13 | Recuperar senha por e-mail | Não encontrado |

**Observação:** os requisitos RF12 e RF13 ficam registrados como necessidades futuras, não como funcionalidades entregues.

## 5. Regras de negócio e limitações

As regras abaixo são recomendações para uma evolução do sistema. Não devem ser apresentadas como regras já garantidas por um back-end.

- RN01 — Se houver cadastro real, cada conta deverá possuir um identificador próprio.
- RN02 — Senhas deverão ser armazenadas por mecanismo apropriado de hash no servidor; nunca em texto puro.
- RN03 — Em uma versão com contas, cada estudante deverá acessar somente seus próprios dados.
- RN04 — Uma tarefa deverá possuir título e, quando aplicável, prazo e estado.
- RN05 — O estado de conclusão deverá ser atualizado de forma consistente na interface.
- RN06 — Alterações que precisem sobreviver ao fechamento do navegador exigirão persistência apropriada.
- RN07 — A exclusão de dados deverá solicitar confirmação quando houver risco de perda acidental.

No código atual, não há banco de dados nem autenticação de servidor que permitam afirmar que RN01, RN02 e RN03 estejam implementadas.

## 6. Arquitetura e tecnologias verificadas

### 6.1 Arquitetura observada

A arquitetura atualmente observada é a de uma página web executada no navegador:

```text
Estudante
   |
   v
Navegador
   |
   v
index.html
   |-- Estrutura HTML
   |-- Estilos CSS
   |-- JavaScript (estado e interações)
   |-- Tailwind CSS via CDN
   |-- Google Fonts via CDN
   |
   +-- localStorage: preferência de tema
```

Não foi identificado servidor PHP, API ou banco de dados conectado ao protótipo.

### 6.2 Tecnologias identificadas

| Tecnologia/recurso | Uso observado |
|---|---|
| HTML5 | Estrutura da página |
| CSS | Estilização incorporada ao arquivo |
| JavaScript | Interações, estado da interface e renderização |
| Tailwind CSS | Carregado por CDN |
| Google Fonts | Fontes Inter e Plus Jakarta Sans carregadas externamente |
| localStorage | Armazenamento da preferência de tema |
| GitHub | Hospedagem do repositório e histórico de código |

PHP, MySQL, Postman, MySQL Workbench, Figma, Draw.io e Trello não foram comprovados como parte da implementação examinada. Só devem aparecer como ferramentas utilizadas se houver evidência de uso no desenvolvimento; caso contrário, devem ser removidos da lista de tecnologias utilizadas ou identificados como ferramentas planejadas.

## 7. Interface e recursos encontrados

O arquivo apresenta uma interface com adaptação de classes para diferentes larguras de tela, menu e visualizações destinadas a computador e celular. A inspeção do HTML confirma a existência de componentes visuais, mas não substitui testes em dispositivos reais.

Entre os componentes encontrados estão:

- Tela de boas-vindas com apresentação do produto.
- Opção de acesso com senha e opção de acesso livre.
- Painel com resumo e metas.
- Área de cronograma semanal.
- Temporizador Pomodoro.
- Área de flashcards.
- Área de perfil e configurações.
- Alternância entre tema claro e escuro.

As informações de demonstração e os nomes exibidos na interface não devem ser interpretados como dados reais de usuários.

## 8. Modelagem e dados

### 8.1 Modelo de dados atualmente observado

Não foi encontrado esquema de banco de dados, arquivo SQL ou conexão com MySQL. Portanto, não existe evidência suficiente para apresentar um diagrama entidade-relacionamento como se representasse um banco implementado.

O estado da aplicação é mantido em JavaScript. A única persistência local identificada foi a preferência de tema.

### 8.2 Modelo conceitual sugerido para evolução

Se o projeto futuramente receber persistência e contas individuais, um modelo conceitual possível será:

- **Estudante:** identificação e dados de conta.
- **Disciplina:** nome e informações de organização.
- **Atividade:** título, descrição, prazo e estado.
- **Bloco de cronograma:** dia, horário e atividade relacionada.
- **Flashcard:** pergunta, resposta e dados de revisão.

Esse modelo é uma proposta de projeto, não uma descrição do banco atual. A implementação deverá definir chaves, relacionamentos, validações e política de exclusão antes de se afirmar que existe um banco funcional.

## 9. Organização e desenvolvimento

### 9.1 Estrutura real do repositório original

A árvore consultada na branch principal contém:

```text
EstudaFlow-/
└── index.html
```

A estrutura de diretórios com `public/`, `app/`, `controllers/`, `models/` e `database/` foi removida desta documentação porque não corresponde ao repositório analisado.

### 9.2 Repositórios

- Repositório original do código: https://github.com/fe-lip-pe/EstudaFlow-
- Repositório acadêmico/documentação: https://github.com/fe-lip-pe/Engenharia-de-Requisitos-2026

A cópia do arquivo na pasta acadêmica é uma cópia de documentação/entrega. Alterações no repositório original não são sincronizadas automaticamente com a cópia.

### 9.3 Metodologia

Não há evidência suficiente no código-fonte para confirmar execução de sprints, reuniões diárias, retrospectivas ou uso efetivo de um quadro Kanban. Por isso, esta documentação não afirma que Scrum ou Kanban foram executados. Se houver registros reais do Trello ou de planejamento, eles podem ser anexados como evidência.

## 10. Testes e resultados da inspeção

### 10.1 Escopo dos testes realizados

Foi feita uma inspeção estática do arquivo `index.html` obtido do repositório original. A verificação não executou a aplicação em navegador, não simulou usuários e não mediu desempenho.

### 10.2 Resultados

| ID | Verificação | Resultado |
|---|---|---|
| T01 | Conferir arquivos presentes na branch principal | Aprovado: foi encontrado somente `index.html` |
| T02 | Verificar presença de PHP e integração MySQL no arquivo | Não encontrados |
| T03 | Verificar chamadas de API por `fetch` ou `XMLHttpRequest` | Não encontradas |
| T04 | Verificar uso de armazenamento local | Encontrado uso de `localStorage` para o tema |
| T05 | Compilar sintaticamente os blocos JavaScript inline, sem executá-los | Aprovado: os dois blocos não vazios passaram |
| T06 | Verificar duplicação de atributos `id` | Aprovado: 85 IDs examinados, sem duplicações |
| T07 | Confirmar persistência de tarefas, perfil e cronograma | Não comprovada |
| T08 | Testar todos os fluxos de interação em navegador | Pendente |
| T09 | Testar responsividade em celular, tablet e desktop | Pendente |
| T10 | Verificar erros no console e comportamento em navegadores diferentes | Pendente |
| T11 | Testar acessibilidade com teclado e leitor de tela | Pendente |
| T12 | Verificar segurança de autenticação e proteção de dados | Não aplicável à implementação atual sem servidor; necessário antes de criar contas reais |

### 10.3 Casos de teste funcionais para execução posterior

Os casos a seguir são um roteiro de teste, não resultados já aprovados.

| Caso | Procedimento | Resultado esperado |
|---|---|---|
| CT01 | Abrir a página inicial | A tela deve carregar sem elementos quebrados |
| CT02 | Selecionar acesso livre | A interface principal deve ser exibida |
| CT03 | Alternar tema claro/escuro | As cores da interface devem mudar |
| CT04 | Recarregar a página após mudar o tema | A preferência de tema deve ser recuperada, se o navegador permitir armazenamento local |
| CT05 | Adicionar uma tarefa | A nova tarefa deve aparecer na lista e nos contadores correspondentes |
| CT06 | Marcar uma tarefa como concluída | O estado e os contadores devem ser atualizados |
| CT07 | Adicionar um bloco ao cronograma | O bloco deve aparecer no dia e horário selecionados |
| CT08 | Usar o temporizador Pomodoro | O contador deve iniciar, pausar e concluir o ciclo conforme os controles apresentados |
| CT09 | Interagir com flashcards | A pergunta/resposta deve alternar conforme a interação prevista |
| CT10 | Alterar dados de perfil | A interface deve refletir a alteração durante a sessão |
| CT11 | Recarregar a página e verificar tarefas/perfil/cronograma | Registrar se os dados são perdidos; o código analisado não comprova persistência |
| CT12 | Redimensionar a janela para larguras móveis e desktop | Não deve haver sobreposição ou conteúdo inacessível |

**Limite dos resultados:** somente T01 a T06 foram verificados por inspeção estática. CT01 a CT12 e T08 a T11 precisam de execução real em navegador ou ambiente apropriado antes de receberem status de aprovado.

## 11. Segurança, privacidade e limitações

O protótipo analisado não apresenta integração com servidor ou banco de dados. A tela de acesso com senha opcional é uma interface demonstrativa e não deve ser usada para coletar senhas reais ou dados pessoais sensíveis.

Antes de oferecer contas reais, será necessário implementar, no mínimo:

- autenticação no servidor;
- armazenamento de senhas com hash apropriado;
- validação de dados no servidor;
- controle de acesso por usuário;
- proteção de sessão;
- comunicação HTTPS em ambiente publicado;
- política de privacidade e tratamento adequado de dados pessoais;
- mecanismos de backup, recuperação e exclusão de dados.

Não se declara conformidade com a LGPD apenas pela existência de uma tela ou pela descrição de uma regra. A conformidade depende de implementação e práticas reais de tratamento de dados.

## 12. Publicação, manutenção e próximos passos

### 12.1 Publicação

O README do repositório informa um endereço GitHub Pages para o projeto. Esta revisão não realizou uma auditoria de disponibilidade, não mediu o funcionamento do endereço e não confirma que todas as funções estejam operacionais em produção.

Endereço informado no README: https://fe-lip-pe.github.io/EstudaFlow-/

### 12.2 Manutenção recomendada

- Corrigir defeitos identificados durante testes funcionais.
- Manter o código e a documentação versionados.
- Verificar se as bibliotecas externas continuam disponíveis.
- Repetir os testes após alterações.
- Registrar mudanças relevantes no histórico do GitHub.

### 12.3 Pendências que dependem de informação ou ação do autor

1. Preencher a matrícula correta na capa.
2. Confirmar se o endereço publicado continua acessível e se corresponde à versão atual.
3. Executar os casos de teste funcionais em navegador e registrar evidências.
4. Adicionar capturas reais de tela, se forem exigidas na entrega.
5. Anexar evidências do quadro Kanban ou remover a afirmação de uso, caso não tenha sido utilizado.
6. Confirmar com o professor quais artefatos são obrigatórios para a entrega da disciplina.
7. Definir o MVP em etapa posterior, sem antecipar essa decisão nesta documentação.

## 13. Conclusão

A análise confirmou que o EstudaFlow possui um protótipo front-end concentrado em um arquivo HTML, com estilos e interações JavaScript. Foram encontrados componentes de painel, tarefas, cronograma, Pomodoro, flashcards, perfil e tema claro/escuro.

Também foram identificados limites importantes: não foi encontrada integração com PHP, MySQL ou API; a interface de acesso não comprova autenticação real; e a persistência identificada se limita à preferência de tema. Os testes realizados nesta revisão foram estáticos e não substituem a validação funcional em navegador.

A documentação foi ajustada para apresentar esses fatos sem atribuir ao sistema recursos que não foram comprovados. Os requisitos de evolução foram mantidos como propostas, e a definição do MVP permanece em aberto.

## 14. Referências e repositórios

- Repositório do código-fonte EstudaFlow: https://github.com/fe-lip-pe/EstudaFlow-
- Repositório acadêmico de Engenharia de Requisitos: https://github.com/fe-lip-pe/Engenharia-de-Requisitos-2026
- MDN Web Docs — HTML: https://developer.mozilla.org/pt-BR/docs/Web/HTML
- MDN Web Docs — CSS: https://developer.mozilla.org/pt-BR/docs/Web/CSS
- MDN Web Docs — JavaScript: https://developer.mozilla.org/pt-BR/docs/Web/JavaScript
- Tailwind CSS — documentação: https://tailwindcss.com/docs

**Nota sobre referências:** as referências técnicas acima servem como documentação das tecnologias identificadas. Não foram incluídas referências a entrevistas, questionários, ferramentas ou atividades que não tenham evidência apresentada.
