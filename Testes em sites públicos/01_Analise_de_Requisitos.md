**Análise de Requisitos**

Exercícios práticos de testes manuais — Mercado Livre, Amazon, LinkedIn e Magazine Luiza

| Data de elaboração  | 23/08/2026                                                                         |
|---------------------|------------------------------------------------------------------------------------|
| Escopo              | Testes manuais de interface, comportamento e fluxo real, sem API e sem integração. |
| Status do documento | Consolidado a partir das evidências fornecidas                                     |

# 1. Visão geral

Este documento transforma o enunciado da atividade e os registros de execução fornecidos em requisitos testáveis. O foco é exclusivamente a camada visível ao usuário: interface, mensagens, comportamento e continuidade do fluxo.

| Premissa central: Os sites são públicos e sujeitos a mudanças, personalização, testes A/B e variações por dispositivo. Por isso, resultados visuais devem registrar data, navegador, resolução e evidência da tela. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 2. Escopo funcional

| **Site**       | **URL**                           | **Objetivo**                                                                                 | **Casos** |
|----------------|-----------------------------------|----------------------------------------------------------------------------------------------|-----------|
| Mercado Livre  | https://www.mercadolivre.com.br/  | Validar busca, relevância dos resultados, filtros e ordenação.                               | 2         |
| Amazon Brasil  | https://www.amazon.com.br/        | Validar elementos visuais, consistência, carregamento e dropdown de conta.                   | 4         |
| LinkedIn       | https://www.linkedin.com/         | Validar comportamento e mensagens do formulário de cadastro sem concluir a criação de conta. | 6         |
| Magazine Luiza | https://www.magazineluiza.com.br/ | Validar comportamento, mensagens e controles do formulário de login.                         | 6         |

# 3. Requisitos e critérios de aceite

## Mercado Livre

| **ID**    | **Requisito**                                  | **Critério de aceite**                                                            | **Cobertura**   |
|-----------|------------------------------------------------|-----------------------------------------------------------------------------------|-----------------|
| RF-ML-001 | Permitir pesquisa por palavra-chave.           | Ao pesquisar notebook, exibir resultados majoritariamente relacionados ao termo.  | CT-ML-BUSCA-001 |
| RF-ML-002 | Tratar pesquisa sem correspondência relevante. | Informar ausência de resultados ou identificar claramente sugestões alternativas. | CT-ML-BUSCA-002 |
| RF-ML-003 | Aplicar filtros de marca e preço.              | Atualizar a listagem conforme os filtros selecionados.                            | CT-ML-BUSCA-001 |
| RF-ML-004 | Ordenar produtos pelo menor preço.             | Exibir valores em ordem crescente, preservando os filtros.                        | CT-ML-BUSCA-001 |

## Amazon Brasil

| **ID**      | **Requisito**                            | **Critério de aceite**                                                              | **Cobertura** |
|-------------|------------------------------------------|-------------------------------------------------------------------------------------|---------------|
| RF-AMZ-001  | Exibir cabeçalho e navegação essenciais. | Busca, menu e acesso ao login devem estar visíveis e utilizáveis.                   | CT-AMZ-UI-001 |
| RNF-AMZ-002 | Manter consistência visual.              | Elementos devem permanecer alinhados, legíveis, espaçados e com contraste adequado. | CT-AMZ-UI-002 |
| RNF-AMZ-003 | Carregar conteúdo promocional.           | Banners e carrosséis devem carregar sem imagens quebradas ou controles ausentes.    | CT-AMZ-UI-003 |
| RF-AMZ-004  | Exibir dropdown de conta por hover.      | Ao passar o mouse em Contas e Listas, apresentar o menu correspondente.             | CT-AMZ-UI-004 |

## LinkedIn

| **ID**    | **Requisito**                   | **Critério de aceite**                                                          | **Cobertura** |
|-----------|---------------------------------|---------------------------------------------------------------------------------|---------------|
| RF-LI-001 | Abrir o formulário de cadastro. | Criar conta deve apresentar campos e ações do cadastro.                         | CT-LI-CAD-001 |
| RF-LI-002 | Validar formato de e-mail.      | E-mail inválido deve impedir avanço e gerar mensagem clara.                     | CT-LI-CAD-002 |
| RF-LI-003 | Validar campos obrigatórios.    | Campos vazios devem ser identificados e o avanço bloqueado.                     | CT-LI-CAD-003 |
| RF-LI-004 | Aplicar política de senha.      | Combinações inválidas devem seguir a política comunicada pela interface.        | CT-LI-CAD-004 |
| RF-LI-005 | Controlar o avanço no cadastro. | Continuar só deve avançar quando as validações forem atendidas.                 | CT-LI-CAD-005 |
| RF-LI-006 | Oferecer cadastro com Google.   | A ação deve abrir a interface do provedor sem concluir a conta automaticamente. | CT-LI-CAD-006 |

## Magazine Luiza

| **ID**     | **Requisito**                      | **Critério de aceite**                                                                 | **Cobertura**    |
|------------|------------------------------------|----------------------------------------------------------------------------------------|------------------|
| RF-MAG-001 | Negar acesso com senha incorreta.  | Exibir mensagem genérica e manter o usuário não autenticado.                           | CT-MAG-LOGIN-001 |
| RF-MAG-002 | Validar formato do e-mail.         | E-mail sem @ deve ser rejeitado com orientação clara.                                  | CT-MAG-LOGIN-002 |
| RF-MAG-003 | Exigir senha.                      | Senha vazia deve bloquear o envio e gerar mensagem.                                    | CT-MAG-LOGIN-003 |
| RF-MAG-004 | Exigir e-mail.                     | E-mail vazio deve bloquear o avanço e gerar mensagem.                                  | CT-MAG-LOGIN-004 |
| RF-MAG-005 | Permitir exibir e ocultar a senha. | O controle deve alternar entre conteúdo mascarado e visível.                           | CT-MAG-LOGIN-005 |
| RF-MAG-006 | Aplicar limite mínimo de senha.    | Valores abaixo do mínimo devem ser rejeitados; o limite deve ser aceito quando válido. | CT-MAG-LOGIN-006 |

# 4. Requisitos não funcionais gerais

| **ID**      | **Categoria**       | **Critério**                                                                                |
|-------------|---------------------|---------------------------------------------------------------------------------------------|
| RNF-GER-001 | Usabilidade         | Mensagens devem ser claras, próximas ao campo e indicar como corrigir a entrada.            |
| RNF-GER-002 | Consistência        | Componentes semelhantes devem manter padrões de alinhamento, cor, tipografia e espaçamento. |
| RNF-GER-003 | Responsividade      | A interface não deve apresentar sobreposição ou corte no ambiente testado.                  |
| RNF-GER-004 | Segurança percebida | Senhas devem iniciar mascaradas e mensagens de login não devem expor credenciais válidas.   |
| RNF-GER-005 | Feedback            | Toda ação do usuário deve produzir retorno visual compreensível em tempo razoável.          |

# 5. Restrições, riscos e lacunas

| **Tema**     | **Registro**                                                                                             |
|--------------|----------------------------------------------------------------------------------------------------------|
| Ambiente     | Sites públicos de produção; versões de navegador, sistema operacional, zoom e resolução não informadas.  |
| Evidências   | Foram fornecidos registros em planilha, mas não os prints individuais das páginas testadas.              |
| Dados        | O teste negativo do Mercado Livre foi executado com dasfasfafadf, enquanto o enunciado sugeria abcd1234. |
| Volatilidade | Conteúdo, banners, filtros e regras podem variar por sessão, região, cookies, login e testes A/B.        |
| Privacidade  | Não utilizar credenciais pessoais reais em documentação; mascarar e-mails, senhas e dados de conta.      |

# 6. Critério de conclusão

A atividade será considerada documentada quando todos os casos tiverem resultado esperado, resultado obtido, status e referência de evidência; falhas devem possuir bug report correspondente. A aprovação final fica condicionada à inclusão dos prints reais das telas.
