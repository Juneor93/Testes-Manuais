# Cenários de Teste em Gherkin

> Especificação comportamental complementar aos casos de teste manuais.

## Mercado Livre

### CT-ML-BUSCA-001 — Validar busca de notebook com filtros e ordenação por menor preço


Funcionalidade: Mercado Livre — Validar busca, relevância dos resultados, filtros e ordenação.
  Como uma pessoa usuária do site
  Eu quero validar busca e filtros
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar busca de notebook com filtros e ordenação por menor preço
    Dado que navegador aberto; conexão com a internet; site do Mercado Livre disponível; nenhum filtro aplicado.
    E que a massa de teste é: Termo: notebook; filtro de marca: qualquer marca disponível; faixa de preço: qualquer faixa disponível; ordenação: Menor preço.
    Quando acessar a página inicial do Mercado Livre.
    E digitar notebook no campo de busca e executar a pesquisa.
    E avaliar os primeiros resultados exibidos.
    E aplicar filtros de marca e preço.
    E selecionar a ordenação Menor preço.
    Então a página deve carregar e exibir o campo de busca.
    E o sistema deve apresentar resultados relacionados a notebooks.
    E a maioria dos itens deve ser relevante ao termo pesquisado.
    E a listagem deve ser atualizada de acordo com os filtros escolhidos.
    E os produtos devem ser exibidos do menor para o maior preço, respeitando os filtros.
```

**Resultado registrado:** PASS  
**Evidência:** Resultado registrado na planilha fornecida. Print da página do site não disponibilizado no material recebido.

### CT-ML-BUSCA-002 — Validar busca com termo inexistente

```gherkin
# language: pt
Funcionalidade: Mercado Livre — Validar busca, relevância dos resultados, filtros e ordenação.
  Como uma pessoa usuária do site
  Eu quero validar busca
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar busca com termo inexistente
    Dado que navegador aberto; conexão com a internet; site do Mercado Livre disponível.
    E que a massa de teste é: Termo executado: dasfasfafadf. Observação: o enunciado original sugeria abcd1234.
    Quando acessar o Mercado Livre e localizar o campo de busca.
    E pesquisar pelo termo dasfasfafadf.
    Então o campo de busca deve estar disponível.
    E o sistema deve informar que não encontrou resultados ou identificar claramente que está sugerindo itens alternativos.
```

**Resultado registrado:** FAIL  
**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)


## Amazon Brasil

### CT-AMZ-UI-001 — Validar barra de busca, menu e acesso ao login

```gherkin
# language: pt
Funcionalidade: Amazon Brasil — Validar elementos visuais, consistência, carregamento e dropdown de conta.
  Como uma pessoa usuária do site
  Eu quero validar cabeçalho e navegação
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar barra de busca, menu e acesso ao login
    Dado que navegador aberto; conexão com a internet; página inicial da Amazon Brasil acessível.
    E que a massa de teste é: Não aplicável.
    Quando acessar a página inicial da Amazon Brasil.
    Então a página deve carregar com barra de busca, menu de navegação e opção de login visíveis.
```

**Resultado registrado:** PASS  


### CT-AMZ-UI-002 — Validar alinhamentos, espaçamentos e contraste dos elementos

```gherkin
# language: pt
Funcionalidade: Amazon Brasil — Validar elementos visuais, consistência, carregamento e dropdown de conta.
  Como uma pessoa usuária do site
  Eu quero validar interface visual
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar alinhamentos, espaçamentos e contraste dos elementos
    Dado que página inicial da Amazon Brasil carregada completamente.
    E que a massa de teste é: Resolução, zoom e versão do navegador não informados.
    Quando inspecionar visualmente produtos, textos, imagens, espaçamentos e contraste na página.
    Então os componentes devem estar alinhados, legíveis, com espaçamento consistente e contraste adequado.
```

**Resultado registrado:** FAIL  
**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

### CT-AMZ-UI-003 — Validar carregamento de banners e carrosséis

```gherkin
# language: pt
Funcionalidade: Amazon Brasil — Validar elementos visuais, consistência, carregamento e dropdown de conta.
  Como uma pessoa usuária do site
  Eu quero validar banners e carrosséis
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar carregamento de banners e carrosséis
    Dado que página inicial da Amazon Brasil aberta; conexão estável.
    E que a massa de teste é: Não aplicável.
    Quando aguardar o carregamento da página e observar banners e carrosséis.
    Então imagens e controles devem carregar sem áreas quebradas ou erros visíveis.
```

**Resultado registrado:** PASS  


### CT-AMZ-UI-004 — Validar dropdown de Contas e Listas ao passar o mouse

```gherkin
# language: pt
Funcionalidade: Amazon Brasil — Validar elementos visuais, consistência, carregamento e dropdown de conta.
  Como uma pessoa usuária do site
  Eu quero validar menu de conta
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar dropdown de Contas e Listas ao passar o mouse
    Dado que página inicial da Amazon Brasil aberta em dispositivo com mouse.
    E que a massa de teste é: Não aplicável.
    Quando posicionar o mouse sobre Contas e Listas.
    Então o dropdown deve aparecer, permanecer legível e permitir acesso às opções exibidas.
```

**Resultado registrado:** PASS  


## LinkedIn

### CT-LI-CAD-001 — Validar abertura do formulário Criar conta

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar cadastro
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar abertura do formulário Criar conta
    Dado que usuário não autenticado; navegador aberto na página inicial do LinkedIn.
    E que a massa de teste é: Não aplicável.
    Quando selecionar a opção Criar conta.
    Então o formulário de cadastro deve ser exibido com seus campos e ações.
```

**Resultado registrado:** PASS  

### CT-LI-CAD-002 — Validar e-mail em formato inválido no cadastro

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar validação de e-mail
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar e-mail em formato inválido no cadastro
    Dado que formulário Criar conta aberto.
    E que a massa de teste é: E-mail inválido: usuario.teste (sem @ e domínio).
    Quando preencher o e-mail inválido e acionar Continuar.
    Então o sistema deve impedir o avanço e exibir mensagem clara de formato inválido.
```

**Resultado registrado:** PASS  

### CT-LI-CAD-003 — Validar envio do cadastro com campos vazios

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar validação de obrigatoriedade
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar envio do cadastro com campos vazios
    Dado que formulário Criar conta aberto.
    E que a massa de teste é: Todos os campos vazios.
    Quando manter os campos vazios e clicar em Continuar.
    Então o sistema deve impedir o avanço e informar os campos obrigatórios.
```

**Resultado registrado:** PASS  

### CT-LI-CAD-004 — Validar combinações inválidas de senha

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar validação de senha
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar combinações inválidas de senha
    Dado que formulário Criar conta aberto; e-mail em formato aceito.
    E que a massa de teste é: Conjunto A: senha curta; conjunto B: senha sem números; conjunto C: senha sem letras.
    Quando informar uma senha abaixo do tamanho mínimo e tentar continuar.
    E informar uma senha sem números e tentar continuar.
    E informar uma senha sem letras e tentar continuar.
    Então o sistema deve impedir o avanço e informar o requisito mínimo aplicável.
    E o comportamento deve seguir a política de senha apresentada ao usuário.
    E o comportamento deve seguir a política de senha apresentada ao usuário.
```

**Resultado registrado:** PASS  

### CT-LI-CAD-005 — Validar comportamento do botão Continuar

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar fluxo de cadastro
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar comportamento do botão Continuar
    Dado que formulário Criar conta aberto.
    E que a massa de teste é: Variação com dados inválidos e/ou incompletos.
    Quando preencher dados inválidos ou incompletos e clicar em Continuar.
    Então o avanço deve ocorrer somente quando as validações anteriores forem atendidas.
```

**Resultado registrado:** PASS  

### CT-LI-CAD-006 — Validar opção Continuar com o Google

```gherkin
# language: pt
Funcionalidade: LinkedIn — Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta.
  Como uma pessoa usuária do site
  Eu quero validar cadastro com provedor externo
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar opção Continuar com o Google
    Dado que formulário Criar conta aberto; não concluir autenticação externa.
    E que a massa de teste é: Não inserir credenciais do Google.
    Quando selecionar Continuar com o Google.
    Então a interface de autenticação do Google deve ser apresentada, sem que seja necessário concluir o cadastro.
```

**Resultado registrado:** PASS  


## Magazine Luiza

### CT-MAG-LOGIN-001 — Validar login com e-mail válido e senha incorreta

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar autenticação
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar login com e-mail válido e senha incorreta
    Dado que tela de login aberta; utilizar conta de teste autorizada, sem expor dados pessoais.
    E que a massa de teste é: E-mail válido de teste; senha incorreta.
    Quando preencher e-mail válido, informar senha incorreta e clicar em Entrar.
    Então o sistema deve negar o acesso e apresentar mensagem genérica, sem revelar qual credencial está incorreta.
```

**Resultado registrado:** PASS  

### CT-MAG-LOGIN-002 — Validar login com e-mail sem arroba

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar validação de e-mail
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar login com e-mail sem arroba
    Dado que tela de login aberta.
    E que a massa de teste é: E-mail: usuarioteste.com.
    Quando informar o e-mail sem @ e tentar prosseguir.
    Então o sistema deve impedir o avanço e informar que o e-mail é inválido.
```

**Resultado registrado:** PASS  

### CT-MAG-LOGIN-003 — Validar login com senha vazia

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar validação de obrigatoriedade
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar login com senha vazia
    Dado que tela de login aberta; e-mail preenchido em formato válido.
    E que a massa de teste é: E-mail válido de teste; senha vazia.
    Quando preencher o e-mail, deixar a senha vazia e tentar entrar.
    Então o sistema deve impedir o envio e informar que a senha é obrigatória.
```

**Resultado registrado:** PASS  

### CT-MAG-LOGIN-004 — Validar login com e-mail vazio

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar validação de obrigatoriedade
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar login com e-mail vazio
    Dado que tela de login aberta.
    E que a massa de teste é: E-mail vazio; senha preenchida ou vazia.
    Quando deixar o e-mail vazio e tentar prosseguir.
    Então o sistema deve impedir o avanço e informar que o e-mail é obrigatório.
```

**Resultado registrado:** PASS  

### CT-MAG-LOGIN-005 — Validar controle Mostrar senha

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar campo de senha
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar controle Mostrar senha
    Dado que tela de login aberta; campo senha preenchido.
    E que a massa de teste é: Senha de teste não sensível: Teste123.
    Quando observar o campo antes de acionar Mostrar senha.
    E acionar Mostrar senha.
    Então a senha deve estar mascarada.
    E a senha deve ficar visível e o controle deve permitir mascará-la novamente.
```

**Resultado registrado:** PASS  

### CT-MAG-LOGIN-006 — Validar limite mínimo de caracteres da senha

```gherkin
# language: pt
Funcionalidade: Magazine Luiza — Validar comportamento, mensagens e controles do formulário de login.
  Como uma pessoa usuária do site
  Eu quero validar validação de senha
  Para confirmar que o comportamento visível atende ao esperado

  Cenário: Validar limite mínimo de caracteres da senha
    Dado que tela de login aberta; e-mail em formato válido.
    E que a massa de teste é: Senhas abaixo, no limite e acima do mínimo informado pela interface.
    Quando testar senhas nos limites definidos pela interface.
    Então o sistema deve rejeitar valores abaixo do mínimo e aceitar o limite mínimo quando os demais requisitos forem atendidos.
```

**Resultado registrado:** PASS  


