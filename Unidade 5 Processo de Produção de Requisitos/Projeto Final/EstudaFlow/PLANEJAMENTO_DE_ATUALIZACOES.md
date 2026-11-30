# EstudaFlow — Estado Atual e Planejamento de Atualizações

**Documento complementar ao Documento de Requisitos (CEUB)**  
**Projeto:** EstudaFlow — Sistema de Organização de Estudos  
**Data:** novembro de 2026

---

## 1. Objetivo deste documento

Este documento complementa o Documento de Requisitos do EstudaFlow. Seu objetivo é registrar o que foi identificado no protótipo atual e organizar, de forma clara, o que ainda precisa ser desenvolvido ou aprimorado nas próximas atualizações do sistema.

A análise considera o documento de requisitos do projeto e o código-fonte `index.html` disponível nesta pasta. A existência de uma tela ou botão não é tratada automaticamente como prova de que a funcionalidade está integrada a um banco de dados ou pronta para uso com contas reais.

## 2. Funcionalidades presentes no protótipo

O protótipo atual apresenta uma interface web responsiva, com visualizações para computador e celular. Foram identificados os seguintes recursos:

| Recurso | O que existe no protótipo |
|---|---|
| Tela inicial e acesso | Tela de entrada com opção de acesso com senha ou modo livre. O fluxo é demonstrativo e não realiza autenticação real em servidor. |
| Painel | Área inicial com resumos e indicadores preenchidos a partir dos dados de exemplo do código. |
| Tarefas | Lista de tarefas de exemplo; permite adicionar, marcar como concluída e excluir tarefas durante a execução da página. |
| Cronograma semanal | Exibe blocos de horários de segunda a sexta; permite adicionar blocos e alternar sua marcação de concluído. |
| Disciplinas | Exibe matérias de exemplo com ícones, horas e indicadores de progresso. Os dados são definidos no próprio código. |
| Perfil | Permite alterar informações exibidas no perfil durante a sessão. |
| Pomodoro | Temporizador funcional na interface, com períodos de foco e pausa, iniciar, pausar e reiniciar. |
| Flashcards | Exibe cartões de exemplo, permite revelar respostas e avançar pelos cartões. Os botões de avaliação avançam a revisão, mas ainda não implementam um algoritmo completo de repetição espaçada. |
| Aparência | Possui modo escuro; a preferência é armazenada no navegador por meio de `localStorage`. |
| Responsividade | Possui organização de telas para computador e celular dentro da mesma aplicação web. |

## 3. Limitações identificadas no código atual

A análise do código mostra que o protótipo ainda depende de dados definidos diretamente no JavaScript. As tarefas, o cronograma, as disciplinas, o perfil e os flashcards são carregados de exemplos presentes no próprio arquivo.

Até o momento da análise deste código:

- Não foi identificada conexão com banco de dados.
- Não foi identificada integração com back-end ou API própria.
- Não foi identificada autenticação real de usuários no servidor.
- As alterações de tarefas, cronograma e perfil permanecem no estado da página e não são gravadas de forma permanente.
- O único uso identificado de `localStorage` é para guardar a preferência do modo escuro.
- As disciplinas e seus indicadores são dados de exemplo exibidos na interface.
- O cronograma apresentado é semanal e demonstrativo; não equivale a um calendário acadêmico completo com datas reais.
- Não foi identificada rotina de lembretes ou notificações automáticas.
- Não foi identificada edição completa de tarefas já cadastradas.
- Os flashcards são exemplos fixos; a avaliação atual não calcula intervalos de revisão.
- O perfil inicial contém informações de demonstração e não representa uma conta cadastrada.

Portanto, o protótipo demonstra a navegação e parte das interações planejadas, mas ainda não deve ser descrito como um sistema completo com persistência e autenticação reais.

## 4. Funcionalidades que serão adicionadas nas próximas atualizações

Os itens abaixo representam o planejamento de desenvolvimento. Eles não devem ser considerados implementados até que sejam desenvolvidos e testados.

### 4.1 Cadastro, login e controle de acesso

- Implementar cadastro real de estudantes.
- Implementar autenticação e encerramento de sessão.
- Validar os dados de acesso no servidor.
- Garantir que cada estudante visualize e altere somente os próprios dados.
- Implementar o controle de senha de forma segura.

### 4.2 Disciplinas e atividades acadêmicas

- Implementar cadastro, edição e exclusão de disciplinas.
- Permitir associar tarefas, trabalhos e provas às disciplinas.
- Implementar cadastro, edição e exclusão de tarefas, trabalhos e provas.
- Registrar informações necessárias, como título, descrição, disciplina, tipo e prazo.
- Implementar os estados de atividade previstos no projeto: pendente, concluída e não realizada.
- Identificar atividades atrasadas com base nas datas cadastradas.

### 4.3 Calendário, painel e lembretes

- Evoluir o cronograma semanal para um calendário acadêmico com datas reais.
- Apresentar tarefas, trabalhos e provas no calendário.
- Atualizar o painel com informações reais cadastradas pelo estudante.
- Implementar filtros e busca por disciplina, tipo, situação e período.
- Desenvolver lembretes para prazos próximos e atividades atrasadas.

### 4.4 Salvamento e integração de dados

- Implementar o back-end e a integração com banco de dados, conforme a arquitetura definida no documento de requisitos.
- Utilizar PHP e MySQL, tecnologias previstas no documento original.
- Salvar permanentemente as informações de cada estudante.
- Permitir que os dados da mesma conta sejam acessados em diferentes dispositivos.
- Proteger credenciais e informações pessoais.

### 4.5 Melhorias das ferramentas de estudo

O protótipo já apresenta Pomodoro e flashcards. Nas próximas atualizações, esses recursos deverão ser aprimorados:

- **Pomodoro:** registrar sessões concluídas e histórico de tempo de foco.
- **Flashcards:** permitir criar e editar cartões e baralhos, associá-los às disciplinas e implementar a lógica de repetição espaçada.
- **Metas de estudo:** permitir definir metas e acompanhar o progresso com dados salvos.
- **Indicadores:** calcular estatísticas com base nas tarefas e sessões realmente registradas.

Essas melhorias acompanham a evolução prevista no documento de requisitos, que posiciona ferramentas de produtividade e indicadores como recursos de versões futuras.

## 5. Organização sugerida das atualizações

A sequência abaixo organiza o desenvolvimento por dependência e prioridade. É um planejamento, não um registro de entregas já concluídas.

| Atualização | O que será desenvolvido |
|---|---|
| 1 — Estrutura e acesso | Back-end, banco de dados, cadastro, login, logout e persistência. |
| 2 — Organização acadêmica | Cadastro e gerenciamento de disciplinas, tarefas, trabalhos e provas; edição, exclusão e controle de status. |
| 3 — Planejamento | Calendário com datas reais, painel atualizado, filtros, busca e lembretes. |
| 4 — Ferramentas de estudo | Histórico do Pomodoro, flashcards com repetição espaçada, metas e indicadores baseados em dados reais. |
| 5 — Validação e publicação | Testes integrados, correções, documentação técnica, manual do usuário e implantação em ambiente compatível com o back-end. |

A ordem poderá ser ajustada conforme o andamento do desenvolvimento e os resultados dos testes.

## 6. Tecnologias e publicação

O código do protótipo analisado utiliza HTML, CSS/Tailwind e JavaScript. O documento de requisitos prevê PHP e MySQL para a implementação do back-end e do banco de dados.

A página publicada do protótipo é:

https://fe-lip-pe.github.io/EstudaFlow-/

A publicação da interface não comprova, por si só, a existência de back-end, banco de dados ou autenticação real. A integração deverá ser desenvolvida e publicada em ambiente que ofereça suporte às tecnologias previstas.

## 7. Critérios para considerar uma atualização concluída

Uma funcionalidade deverá ser considerada concluída somente depois de:

1. Estar implementada e integrada ao restante do sistema.
2. Ter seus dados salvos corretamente, quando aplicável.
3. Ter sido testada em situações de uso válidas e inválidas.
4. Ter sido verificada nas visualizações de computador e celular, quando aplicável.
5. Ter sua documentação atualizada para refletir o comportamento real.

## 8. Considerações finais

O EstudaFlow já possui um protótipo navegável que demonstra sua proposta de organização de estudos e apresenta interações para tarefas, cronograma, disciplinas, perfil, Pomodoro, flashcards e modo escuro.

As próximas atualizações terão como foco transformar os dados demonstrativos em informações persistentes, implementar o acesso real dos estudantes e completar as funcionalidades acadêmicas previstas no documento de requisitos. Depois disso, deverão ser aprimoradas as ferramentas de produtividade que já aparecem no protótipo.

Este documento registra o que existe no código analisado e o que está planejado para as próximas versões. A inclusão de uma funcionalidade nesta seção não significa que ela já esteja implementada.

## 9. Referências utilizadas

- **EstudaFlow — Documento de Requisitos (CEUB).** Documento do projeto disponível na pasta Projeto Final deste repositório.
- **Código-fonte do protótipo.** Arquivo `index.html` presente nesta pasta.
- **Repositório original do sistema:** https://github.com/fe-lip-pe/EstudaFlow-
- **Protótipo publicado:** https://fe-lip-pe.github.io/EstudaFlow-/
