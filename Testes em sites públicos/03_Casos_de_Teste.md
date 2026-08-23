# Casos de Teste — Sites Públicos

> Escopo: testes manuais de interface, comportamento e fluxo real, sem API e sem integração.

## Resumo

| Site | Casos | PASS | FAIL |
|---|---:|---:|---:|
| Mercado Livre | 2 | 1 | 1 |
| Amazon Brasil | 4 | 3 | 1 |
| LinkedIn | 6 | 6 | 0 |
| Magazine Luiza | 6 | 6 | 0 |

## Mercado Livre

- **Site:** https://www.mercadolivre.com.br/
- **Objetivo:** Validar busca, relevância dos resultados, filtros e ordenação.

### CT-ML-BUSCA-001 — Validar busca de notebook com filtros e ordenação por menor preço

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-ML-BUSCA-001` |
| Módulo / funcionalidade | Busca e filtros |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Navegador aberto; conexão com a internet; site do Mercado Livre disponível; nenhum filtro aplicado. |
| Massa / dados de teste | Termo: notebook; filtro de marca: qualquer marca disponível; faixa de preço: qualquer faixa disponível; ordenação: Menor preço. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Acessar a página inicial do Mercado Livre. | A página deve carregar e exibir o campo de busca. | Página e campo de busca carregados. | **PASS** |
| 2 | Digitar notebook no campo de busca e executar a pesquisa. | O sistema deve apresentar resultados relacionados a notebooks. | A pesquisa retornou notebooks. | **PASS** |
| 3 | Avaliar os primeiros resultados exibidos. | A maioria dos itens deve ser relevante ao termo pesquisado. | Os resultados foram considerados relevantes. | **PASS** |
| 4 | Aplicar filtros de marca e preço. | A listagem deve ser atualizada de acordo com os filtros escolhidos. | A listagem foi atualizada conforme os filtros. | **PASS** |
| 5 | Selecionar a ordenação Menor preço. | Os produtos devem ser exibidos do menor para o maior preço, respeitando os filtros. | A lista foi ordenada do menor para o maior preço. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-ML-BUSCA-002 — Validar busca com termo inexistente

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-ML-BUSCA-002` |
| Módulo / funcionalidade | Busca |
| Severidade | Baixa |
| Prioridade | Baixa |
| Pré-condições | Navegador aberto; conexão com a internet; site do Mercado Livre disponível. |
| Massa / dados de teste | Termo executado: dasfasfafadf.
| Status final | **FAIL** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Acessar o Mercado Livre e localizar o campo de busca. | O campo de busca deve estar disponível. | Campo de busca disponível. | **PASS** |
| 2 | Pesquisar pelo termo dasfasfafadf. | O sistema deve informar que não encontrou resultados ou identificar claramente que está sugerindo itens alternativos. | A página retornou produtos aleatórios, sem indicação clara registrada de que eram sugestões alternativas. | **FAIL** |

**Evidência:**(https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

## Amazon Brasil

- **Site:** https://www.amazon.com.br/
- **Objetivo:** Validar elementos visuais, consistência, carregamento e dropdown de conta.

### CT-AMZ-UI-001 — Validar barra de busca, menu e acesso ao login

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-AMZ-UI-001` |
| Módulo / funcionalidade | Cabeçalho e navegação |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Navegador aberto; conexão com a internet; página inicial da Amazon Brasil acessível. |
| Massa / dados de teste | Não aplicável. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Acessar a página inicial da Amazon Brasil. | A página deve carregar com barra de busca, menu de navegação e opção de login visíveis. | Os elementos foram exibidos e funcionaram conforme esperado. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-AMZ-UI-002 — Validar alinhamentos, espaçamentos e contraste dos elementos

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-AMZ-UI-002` |
| Módulo / funcionalidade | Interface visual |
| Severidade | Baixa |
| Prioridade | Média |
| Pré-condições | Página inicial da Amazon Brasil carregada completamente. |
| Massa / dados de teste | Resolução, zoom e versão do navegador não informados. |
| Status final | **FAIL** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Inspecionar visualmente produtos, textos, imagens, espaçamentos e contraste na página. | Os componentes devem estar alinhados, legíveis, com espaçamento consistente e contraste adequado. | Foram observados produtos desalinhados. | **FAIL** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)


### CT-AMZ-UI-004 — Validar dropdown de Contas e Listas ao passar o mouse

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-AMZ-UI-004` |
| Módulo / funcionalidade | Menu de conta |
| Severidade | Média |
| Prioridade | Média |
| Pré-condições | Página inicial da Amazon Brasil aberta em dispositivo com mouse. |
| Massa / dados de teste | Não aplicável. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Posicionar o mouse sobre Contas e Listas. | O dropdown deve aparecer, permanecer legível e permitir acesso às opções exibidas. | O dropdown foi exibido corretamente. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

## LinkedIn

- **Site:** https://www.linkedin.com/
- **Objetivo:** Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.

### CT-LI-CAD-001 — Validar abertura do formulário Criar conta

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-001` |
| Módulo / funcionalidade | Cadastro |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Usuário não autenticado; navegador aberto na página inicial do LinkedIn. |
| Massa / dados de teste | Não aplicável. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Selecionar a opção Criar conta. | O formulário de cadastro deve ser exibido com seus campos e ações. | O formulário de cadastro foi aberto. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-LI-CAD-002 — Validar e-mail em formato inválido no cadastro

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-002` |
| Módulo / funcionalidade | Validação de e-mail |
| Severidade | Média |
| Prioridade | Alta |
| Pré-condições | Formulário Criar conta aberto. |
| Massa / dados de teste | E-mail inválido: usuario.teste (sem @ e domínio). |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Preencher o e-mail inválido e acionar Continuar. | O sistema deve impedir o avanço e exibir mensagem clara de formato inválido. | Foi exibida mensagem de formato inválido. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-LI-CAD-003 — Validar envio do cadastro com campos vazios

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-003` |
| Módulo / funcionalidade | Validação de obrigatoriedade |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Formulário Criar conta aberto. |
| Massa / dados de teste | Todos os campos vazios. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Manter os campos vazios e clicar em Continuar. | O sistema deve impedir o avanço e informar os campos obrigatórios. | As mensagens de campos obrigatórios foram apresentadas. | **PASS** |

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-LI-CAD-004 — Validar combinações inválidas de senha

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-004` |
| Módulo / funcionalidade | Validação de senha |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Formulário Criar conta aberto; e-mail em formato aceito. |
| Massa / dados de teste | Conjunto A: senha curta; conjunto B: senha sem números; conjunto C: senha sem letras. |
| Status final | **PASS** |



### CT-LI-CAD-005 — Validar comportamento do botão Continuar

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-005` |
| Módulo / funcionalidade | Fluxo de cadastro |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Formulário Criar conta aberto. |
| Massa / dados de teste | Variação com dados inválidos e/ou incompletos. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Preencher dados inválidos ou incompletos e clicar em Continuar. | O avanço deve ocorrer somente quando as validações anteriores forem atendidas. | O botão respeitou as validações anteriores. | **PASS** |

**Evidência:** Resultado registrado na planilha fornecida. Evidência individual não disponibilizada.

### CT-LI-CAD-006 — Validar opção Continuar com o Google

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-LI-CAD-006` |
| Módulo / funcionalidade | Cadastro com provedor externo |
| Severidade | Média |
| Prioridade | Média |
| Pré-condições | Formulário Criar conta aberto; não concluir autenticação externa. |
| Massa / dados de teste | Não inserir credenciais do Google. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Selecionar Continuar com o Google. | A interface de autenticação do Google deve ser apresentada, sem que seja necessário concluir o cadastro. | A interface do Google foi apresentada. | **PASS** |

**Evidência:** Resultado registrado na planilha fornecida. Evidência individual não disponibilizada.

## Magazine Luiza

- **Site:** https://www.magazineluiza.com.br/
- **Objetivo:** Validar comportamento, mensagens e controles do formulário de login.

### CT-MAG-LOGIN-001 — Validar login com e-mail válido e senha incorreta

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-001` |
| Módulo / funcionalidade | Autenticação |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Tela de login aberta; utilizar conta de teste autorizada, sem expor dados pessoais. |
| Massa / dados de teste | E-mail válido de teste; senha incorreta. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Preencher e-mail válido, informar senha incorreta e clicar em Entrar. | O sistema deve negar o acesso e apresentar mensagem genérica, sem revelar qual credencial está incorreta. | O acesso foi negado e a mensagem de erro foi apresentada. | **PASS** |


### CT-MAG-LOGIN-002 — Validar login com e-mail sem arroba

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-002` |
| Módulo / funcionalidade | Validação de e-mail |
| Severidade | Média |
| Prioridade | Alta |
| Pré-condições | Tela de login aberta. |
| Massa / dados de teste | E-mail: usuarioteste.com. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Informar o e-mail sem @ e tentar prosseguir. | O sistema deve impedir o avanço e informar que o e-mail é inválido. | Foi exibida mensagem de e-mail inválido. | **PASS** |

### CT-MAG-LOGIN-003 — Validar login com senha vazia

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-003` |
| Módulo / funcionalidade | Validação de obrigatoriedade |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Tela de login aberta; e-mail preenchido em formato válido. |
| Massa / dados de teste | E-mail válido de teste; senha vazia. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Preencher o e-mail, deixar a senha vazia e tentar entrar. | O sistema deve impedir o envio e informar que a senha é obrigatória. | Foi exibida mensagem solicitando a senha. | **PASS** |


### CT-MAG-LOGIN-004 — Validar login com e-mail vazio

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-004` |
| Módulo / funcionalidade | Validação de obrigatoriedade |
| Severidade | Alta |
| Prioridade | Alta |
| Pré-condições | Tela de login aberta. |
| Massa / dados de teste | E-mail vazio; senha preenchida ou vazia. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Deixar o e-mail vazio e tentar prosseguir. | O sistema deve impedir o avanço e informar que o e-mail é obrigatório. | Foi exibida mensagem solicitando o e-mail. | **PASS** |


### CT-MAG-LOGIN-005 — Validar controle Mostrar senha

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-005` |
| Módulo / funcionalidade | Campo de senha |
| Severidade | Média |
| Prioridade | Média |
| Pré-condições | Tela de login aberta; campo senha preenchido. |
| Massa / dados de teste | Senha de teste não sensível: Teste123. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Observar o campo antes de acionar Mostrar senha. | A senha deve estar mascarada. | A senha permaneceu mascarada inicialmente. | **PASS** |
| 2 | Acionar Mostrar senha. | A senha deve ficar visível e o controle deve permitir mascará-la novamente. | A senha foi exibida conforme esperado. | **PASS** |


### CT-MAG-LOGIN-006 — Validar limite mínimo de caracteres da senha

| Campo | Preenchimento |
|---|---|
| ID do caso | `CT-MAG-LOGIN-006` |
| Módulo / funcionalidade | Validação de senha |
| Severidade | Média |
| Prioridade | Média |
| Pré-condições | Tela de login aberta; e-mail em formato válido. |
| Massa / dados de teste | Senhas abaixo, no limite e acima do mínimo informado pela interface. |
| Status final | **PASS** |

#### Passos para execução

| Passo | Ação | Resultado esperado | Resultado obtido | Status |
|---:|---|---|---|:---:|
| 1 | Testar senhas nos limites definidos pela interface. | O sistema deve rejeitar valores abaixo do mínimo e aceitar o limite mínimo quando os demais requisitos forem atendidos. | O limite mínimo foi tratado corretamente. | **PASS** |
