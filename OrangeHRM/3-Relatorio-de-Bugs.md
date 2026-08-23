# Relatório de Bugs

**Software:** OrangeHRM

**QA responsável:** Artur Alves

**Data:** 23.08.26

---

### 🐞 **Bug 01: Ícone de visualizar senha não aparece**

| **ID**     | **Descrição**                                                                                                                                             |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BUG-001    | O ícone de “ver senha” não aparece mesmo atualizando a página. |

| **Severidade do Bug** | **Prioridade de Correção** | **Status** |
| :-------------------: | :------------------------: | :--------: |
|         Média         |            Alta            |   Aberto   |
 
| **Passo a passo para simular o bug**                             |
| --------------------------------------------------------------   |
| 1. Acessar a página de login                                     |
| 2. Digitar a senha no campo apropriado                           |
| 3. Ícone de visualizar a senha não aparece                       |
| 4. Clicar fora do campo de senha                                 |
| 5. Voltar a clicar no campo e atualizar a página para visualizar |

|                        **Comportamento Esperado**                       |                        **Comportamento Obtido**                        |
| :---------------------------------------------------------------------: | :--------------------------------------------------------------------: |
| O ícone de "ver senha" deve ficar visível. | O ícone não aparece mesmo atualizando a página ou clicando fora do campo da senha. |

| **Ambiente**             |
| ------------------------ |
| Ambiente de homologação. |
| Desktop com Windows 10.  |
|  Chrome  151.0.7922.172  |
| OrangeHRM Demo           |

| **Funcionalidade Afetada** |        **Caso de Teste Relacionado**       |
| :------------------------: | :----------------------------------------: |
| Login / Acesso usuário     | C01-CT01: Login com e-mail e senha válidos |


|                **Evidência(s)**               |
| :-------------------------------------------: |
| [Vídeo](https://jam.dev/c/2eeca38e-23f1-4a66-af2f-804e5b497cf7) |


---
#### Bug 02: Página de login atualiza ao ocorrer erro de autenticação

| **ID**     | **Descrição**                                                                                                          |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| BUG-002    | Ao inserir credenciais incorretas no login, a página é atualizada, o que prejudica a experiência do usuário (UX/UI).    |

| **Severidade do Bug** | **Prioridade de Correção** | **Status** |
| :-------------------: | :------------------------: | :--------: |
|         Baixa         |           Média            |   Aberto   |

| **Passo a passo para simular o bug**                        |
| ----------------------------------------------------------- |
| 1. Acessar a página de login                                |
| 2. Inserir um nome de usuário ou senha inválidos            |
| 3. Clicar no botão "Login"                                  |

|                     **Comportamento Esperado**                      |                   **Comportamento Obtido**                   |
| :-----------------------------------------------------------------: | :-----------------------------------------------------------: |
| Exibir mensagem de erro sem atualizar a página                     | A página é atualizada e apenas então exibe a mensagem de erro |

| **Ambiente**             |
| ------------------------ |
| Ambiente de homologação. |
| Desktop com Windows 10.  |
|  Chrome  151.0.7922.172  |
| OrangeHRM Demo           |

| **Funcionalidade Afetada** |         **Caso de Teste Relacionado**         |
| :------------------------: | :-------------------------------------------: |
|           Login            | C01-CT02: Login com credenciais inválidas     |

|              **Evidência(s)**              |
| :----------------------------------------: |
| [Vídeo](https://jam.dev/c/d74968ef-247d-4709-b191-b3f257f29593) |

---
#### Bug 03: Não há mensagem clara de sucesso ou falha no login

| **ID**     | **Descrição**                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| BUG-003    | O sistema não exibe mensagens de sucesso ou erro de forma clara após login, apenas redireciona ou atualiza a página. |

| **Severidade do Bug** | **Prioridade de Correção** | **Status** |
| :-------------------: | :------------------------: | :--------: |
|         Média          |           Média            |   Aberto   |

| **Passo a passo para simular o bug**              |
| ------------------------------------------------- |
| 1. Acessar a página de login                      |
| 2. Inserir credenciais válidas                    |
| 3. Clicar em "Login"                              |

|                   **Comportamento Esperado**                   |                 **Comportamento Obtido**                  |
| :-------------------------------------------------------------: | :--------------------------------------------------------: |
| Mensagem como "Login realizado com sucesso" deve ser exibida   | Usuário é redirecionado diretamente sem mensagem alguma    |

| **Ambiente**             |
| ------------------------ |
| Ambiente de homologação. |
| Desktop com Windows 10.  |
|  Chrome  151.0.7922.172  |
| OrangeHRM Demo           |

| **Funcionalidade Afetada** |         **Caso de Teste Relacionado**         |
| :------------------------: | :-------------------------------------------: |
|           Login            | C01-CT01: Login com e-mail e senha válidos    |

|               **Evidência(s)**               |
| :------------------------------------------: |
| [Vídeo](https://jam.dev/c/58c3fea5-3db8-4f4b-b6b0-13ca246d5086)  |

---
#### Bug 04: Não é possível aplicar licença maternidade - "No Leave Types with Leave Balance"

| **ID**     | **Descrição**                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| BUG-004    | Ao tentar aplicar uma licença no módulo de férias, nenhuma opção de licença é exibida, impossibilitando a solicitação.        |

| **Severidade do Bug** | **Prioridade de Correção** | **Status** |
| :-------------------: | :------------------------: | :--------: |
|        Alta            |           Alta             |   Aberto   |

| **Passo a passo para simular o bug**                     |
| -------------------------------------------------------- |
| 1. Acessar o menu "Leave"                                |
| 2. Clicar em "Apply"                                     |
| 3. Verificar se aparecem tipos de licença disponíveis    |

|                      **Comportamento Esperado**                       |                        **Comportamento Obtido**                         |
| :-------------------------------------------------------------------: | :----------------------------------------------------------------------: |
| Deve-se exibir uma lista de tipos de licença com saldo disponível     | A mensagem "No Leave Types with Leave Balance" é exibida e nada é listado |

| **Ambiente**             |
| ------------------------ |
| Ambiente de homologação. |
| Desktop com Windows 10.  |
|  Chrome  151.0.7922.172  |
| OrangeHRM Demo           |

| **Funcionalidade Afetada** |               **Caso de Teste Relacionado**               |
| :------------------------: | :-------------------------------------------------------: |
|    Licença maternidade (Leave Module)   | C04-CT01: Aplicar licença maternidade com dados válidos     |

|              **Evidência(s)**              |
| :----------------------------------------: |
| [Vídeo](https://jam.dev/c/1d216245-d4a9-4065-aa35-5257a40255d7) |

---


### 🐞 **Bug 06: Erro de carregamento ao tentar agendar entrevista já agendada**

| **ID**     | **Descrição**                                                                                                                                                        |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BUG-002    | Ao acessar o perfil de um candidato no módulo de Recrutamento e tentar clicar no botão de agendamento de entrevista (já agendada), ocorre um erro de carregamento.   |

| **Severidade do Bug** | **Prioridade de Correção** | **Status** |
| :-------------------: | :------------------------: | :--------: |
|         Alta          |            Alta            |   Aberto   |

| **Passo a passo para simular o bug**                              |
| ----------------------------------------------------------------- |
| 1. Acessar o módulo “Recruitment” (Recrutamento)                  |
| 2. Abrir o perfil de um dos candidatos listados                   |
| 3. Identificar uma entrevista que já está agendada                |
| 4. Clicar no botão para reagendar ou visualizar detalhes da entrevista |
| 5. Observar a falha de carregamento                               |

|                     **Comportamento Esperado**                      |                        **Comportamento Obtido**                        |
| :-----------------------------------------------------------------: | :--------------------------------------------------------------------: |
| O sistema deve carregar as informações da entrevista agendada       | O botão não responde e/ou gera erro de carregamento, impedindo a ação |

| **Ambiente**             |
| ------------------------ |
| Ambiente de homologação. |
| Desktop com Windows 10.  |
|  Chrome  151.0.7922.172  |
| OrangeHRM Demo           |

| **Funcionalidade Afetada** |             **Caso de Teste Relacionado**              |
| :------------------------: | :----------------------------------------------------: |
| Recrutamento de candidatos | C05-CT03: Buscar e interagir com candidatos existentes |

|                    **Evidência(s)**                     |
| :-----------------------------------------------------: |
| [Vídeo](https://jam.dev/c/36cc1c83-0597-418b-a13a-56e160105fdd)      |
