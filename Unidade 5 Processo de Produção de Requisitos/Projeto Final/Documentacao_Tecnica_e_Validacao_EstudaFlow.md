# EstudaFlow — Documentação Técnica, Análise do MVP e Relatório de Verificação

**Data da análise:** 30/11/2026  
**Arquivo analisado:** `index.html` — repositório [EstudaFlow-](https://github.com/fe-lip-pe/EstudaFlow-)  
**Finalidade:** registrar o que o código disponível comprova, corrigir divergências da documentação anterior e organizar as próximas validações.

> **Situação da versão analisada:** protótipo web interativo/front-end demonstrativo. O código acessível não comprova back-end, banco de dados ou autenticação real.

## 1. Apresentação e objetivo

O EstudaFlow apresenta uma interface para apoiar a organização da rotina de estudos, reunindo painel, tarefas, disciplinas, cronograma, temporizador Pomodoro, flashcards, perfil e preferências visuais.

Esta documentação foi atualizada com base no arquivo-fonte disponível e nos documentos acadêmicos fornecidos. Ela não atribui ao projeto recursos que não foram encontrados no código.

## 2. Estrutura e tecnologias identificadas

| Elemento | Evidência | Conclusão |
|---|---|---|
| Estrutura | Um arquivo `index.html` no repositório analisado | Aplicação concentrada em um único arquivo |
| Marcação e estilos | HTML e CSS no próprio documento | Interface e estilos incorporados |
| Interatividade | JavaScript incorporado | Estado e ações controlados no navegador |
| Estilização | Tailwind CSS carregado por CDN | Depende de conexão para carregar a biblioteca |
| Fontes | Google Fonts por CDN | Fontes externas, com fallback possível |
| Armazenamento | `localStorage`, chave `estudaflow_dark` | Persistência encontrada apenas para a preferência de tema |
| Servidor/API | Não foram encontrados PHP, chamadas `fetch` ou XHR | Back-end não comprovado |
| Banco de dados | Não há integração MySQL no código | Banco de dados não comprovado |

Visual Studio Code e GitHub podem ser ferramentas utilizadas no processo de desenvolvimento, mas não são componentes executados pela aplicação.

## 3. Funcionalidades identificadas

| Funcionalidade | Comportamento encontrado | Limite observado |
|---|---|---|
| Tela inicial/entrada | Permite informar nome/e-mail e escolher modo com ou sem senha | Fluxo local demonstrativo; não autentica em servidor |
| Painel | Exibe resumo e informações de exemplo | Parte dos indicadores começa com valores fixos |
| Tarefas/metas | Adicionar, marcar como concluída e excluir | Estado em memória; persistência acadêmica não encontrada |
| Disciplinas | Exibe cartões e indicadores predefinidos | Dados fixos; CRUD completo não comprovado |
| Cronograma | Adicionar blocos por dia/horário e marcá-los | Persistência após recarregar não encontrada |
| Pomodoro | Temporizador com foco/pausa, iniciar, pausar e reiniciar | Código presente; execução prática em navegador pendente |
| Flashcards | Cartões predefinidos, revelar resposta e avançar | Não foi identificada criação/edição de cartões ou SRS persistente |
| Perfil | Alterar nome, e-mail, curso, meta e opção de senha | Estado em memória; não representa conta segura |
| Tema | Alternar claro/escuro | Preferência salva em `localStorage` |
| Visualização | Modos desktop, mobile e lado a lado | Responsividade precisa de teste prático |

## 4. Correções necessárias na documentação anterior

| Afirmação anterior | Situação verificada | Correção |
|---|---|---|
| Back-end PHP implementado | PHP não aparece no repositório analisado | Não apresentar PHP como tecnologia implementada |
| Banco MySQL implementado | Não há conexão, schema SQL ou chamadas a servidor | Não afirmar que existe banco |
| Cadastro/login seguro | Existe uma tela de entrada simulada | Descrever como demonstração, não autenticação real |
| Persistência de tarefas e perfil | Não foi encontrada gravação desses dados | Informar que as alterações não têm persistência confirmada |
| Pomodoro e flashcards fora do escopo | Ambos aparecem como interações no front-end | Descrever como recursos demonstrativos presentes no protótipo |
| Deploy e disponibilidade | O código-fonte não comprova hospedagem ou monitoramento | Informar URL somente após confirmação separada |
| Testes concluídos | Não foram fornecidas evidências de testes funcionais em navegador | Registrar somente verificações efetivamente realizadas |

## 5. Arquitetura atual

A arquitetura comprovada é uma aplicação front-end executada no navegador:

1. HTML organiza a interface.
2. CSS incorporado e classes Tailwind definem a apresentação.
3. JavaScript mantém o estado temporário e atualiza os elementos da página.
4. Tailwind CSS e Google Fonts são carregados de serviços externos.

Não há evidência de camada de servidor, API, autenticação remota ou banco de dados. Diagramas que mostrem navegador → PHP → MySQL não representam a implementação atual; devem ser marcados como arquitetura planejada/futura ou substituídos por um diagrama do front-end.

## 6. Requisitos e rastreabilidade recomendada

| Grupo | Requisito/expectativa | Situação |
|---|---|---|
| Interface | Exibir painel e navegação | Presente no front-end |
| Tarefas | Adicionar, concluir e excluir | Interações presentes; persistência não comprovada |
| Disciplinas | Exibir disciplinas | Presente com dados fixos; CRUD não comprovado |
| Cronograma | Adicionar e marcar blocos | Interações presentes; persistência não comprovada |
| Foco | Controlar Pomodoro | Código presente; teste em navegador pendente |
| Revisão | Exibir/revelar flashcards | Código presente com conjunto predefinido; SRS completo não comprovado |
| Conta | Autenticação individual segura | Não implementada/comprovada |
| Dados | Salvar informações entre sessões | Não implementado/comprovado |
| Segurança | Proteger dados e senhas no servidor | Requer arquitetura de servidor |

## 7. Verificações realizadas

As verificações abaixo foram feitas por inspeção estática do arquivo `index.html` e análise do JavaScript. Elas não substituem testes manuais em navegador nem testes de aceitação.

| ID | Verificação | Resultado | Observação |
|---|---|---|---|
| V01 | Sintaxe dos blocos JavaScript | Aprovado na verificação estática | Os dois blocos JavaScript não vazios passaram pela validação sintática, sem execução |
| V02 | IDs duplicados no HTML | Aprovado na verificação estática | Foram identificados 85 atributos `id`, sem duplicações |
| V03 | Busca por PHP, MySQL e chamadas fetch/XHR | Não encontrados | Não há evidência desses componentes no arquivo |
| V04 | Inspeção de persistência | Parcial | A única chave `localStorage` encontrada é `estudaflow_dark` |
| V05 | Login, tarefas, cronograma, Pomodoro e flashcards em navegador | Pendente | Exige abrir a aplicação e executar os fluxos |
| V06 | Responsividade em celular/tablet e navegadores | Pendente | Exige teste em diferentes resoluções e navegadores |
| V07 | Deploy e funcionamento externo | Pendente | Exige acesso e validação da URL publicada |

**Importante:** não foi executado teste funcional interativo em navegador nesta revisão. Portanto, não se declara que todos os botões ou fluxos passaram.

## 8. Plano de testes funcionais pendentes

| ID | Procedimento | Resultado esperado | Status |
|---|---|---|---|
| T01 | Abrir a página inicial em navegador atualizado | Tela inicial carregada sem erros visíveis | Não executado |
| T02 | Entrar pelo modo livre com nome de teste | Painel demonstrativo aberto | Não executado |
| T03 | Adicionar tarefa e marcá-la como concluída | Tarefa aparece e muda de status | Não executado |
| T04 | Excluir uma tarefa | Tarefa deixa de aparecer | Não executado |
| T05 | Adicionar bloco ao cronograma | Bloco aparece no dia/horário escolhido | Não executado |
| T06 | Iniciar, pausar e reiniciar Pomodoro | Contador responde aos comandos | Não executado |
| T07 | Abrir flashcard e revelar resposta | Resposta aparece e navegação funciona | Não executado |
| T08 | Alternar tema e recarregar | Tema permanece salvo | Não executado |
| T09 | Alterar perfil e recarregar | Verificar persistência; código indica que não é gravado | Não executado |
| T10 | Recarregar após adicionar tarefa/bloco | Verificar persistência; código indica que os dados em memória são perdidos | Não executado |
| T11 | Testar celular, tablet e desktop | Conteúdo sem cortes ou sobreposição | Não executado |
| T12 | Verificar console e carregamento sem internet | Identificar erros e dependência das CDNs | Não executado |

## 9. Segurança, privacidade e limitações

- A tela de entrada não deve ser apresentada como proteção de conta: os dados de usuário e senha ficam em variáveis JavaScript no navegador.
- Não há autenticação de servidor, hash de senha, sessão protegida ou isolamento de dados entre usuários.
- Há conteúdo digitado pelo usuário que é incorporado à interface por renderização HTML dinâmica. Antes de uso com dados reais, é necessário validar e escapar esse conteúdo.
- A aplicação depende de Tailwind CSS e Google Fonts via CDN; sem internet, a aparência pode ser afetada.
- Não inserir dados pessoais reais ou senhas de uso cotidiano nesta versão demonstrativa.

## 10. Melhorias prioritárias

1. Separar HTML, CSS e JavaScript em arquivos organizados.
2. Implementar persistência real caso faça parte do objetivo do produto.
3. Se houver contas, criar back-end e banco com autenticação segura, autorização por usuário e armazenamento protegido de senhas.
4. Definir se Pomodoro e flashcards fazem parte do MVP e manter a mesma decisão nos requisitos, protótipos e apresentação.
5. Adicionar estados vazios, mensagens de sucesso/erro e validação de campos.
6. Escapar e validar dados do usuário antes de inseri-los no HTML.
7. Realizar testes manuais em navegador, resoluções diferentes e registrar capturas de tela.
8. Atualizar diagramas para representar a arquitetura realmente entregue; marcar PHP/MySQL como planejados se ainda não estiverem implementados.

## 11. Conclusão

O material disponível comprova uma interface front-end interativa com tarefas, cronograma, Pomodoro, flashcards, perfil e tema visual. A verificação estática confirmou a sintaxe dos blocos JavaScript não vazios e não identificou IDs HTML duplicados. Também confirmou que o repositório analisado contém somente `index.html` e que a persistência encontrada se limita à preferência de tema.

Ainda não é correto declarar o EstudaFlow como sistema completo com autenticação, banco de dados e persistência das informações acadêmicas. Os testes funcionais em navegador, a validação de responsividade e a confirmação do deploy continuam pendentes.

## 12. Materiais consultados

- [Repositório original do código](https://github.com/fe-lip-pe/EstudaFlow-)
- [Repositório acadêmico](https://github.com/fe-lip-pe/Engenharia-de-Requisitos-2026)
- Arquivo analisado: `index.html`, branch `main`.
- Documentos de referência: Documento de Requisitos (CEUB), rascunho do projeto e Catálogo de Diagramas e Protótipo.
