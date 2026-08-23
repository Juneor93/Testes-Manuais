**Relatório de Bugs**

Desvios identificados durante a execução manual

| Data de elaboração  | 23/08/2026                                                                         |
|---------------------|------------------------------------------------------------------------------------|
| Escopo              | Testes manuais de interface, comportamento e fluxo real, sem API e sem integração. |
| Status do documento | 2 registros abertos;                                                               |

# 1. Resumo

| **ID**      | **Site**      | **Título**                                    | **Severidade** | **Prioridade** | **Status**                  |
|-------------|---------------|-----------------------------------------------|----------------|----------------|-----------------------------|
| BUG-ML-001  | Mercado Livre | Busca inexistente retorna produtos aleatórios | Baixa          | Baixa          | Aberto — validar requisito  |
| BUG-AMZ-001 | Amazon Brasil | Produtos desalinhados na interface            | Baixa          | Média          | Aberto — evidência pendente |

# 2.1 BUG-ML-001 — Busca por termo inexistente retorna produtos aleatórios

| **Campo**        | **Registro**                                                                              |
|------------------|-------------------------------------------------------------------------------------------|
| Site             | Mercado Livre                                                                             |
| Caso relacionado | CT-ML-BUSCA-002                                                                           |
| Tipo             | Funcional / comportamento de busca                                                        |
| Severidade       | Baixa                                                                                     |
| Prioridade       | Baixa                                                                                     |
| Ambiente         | Site público de produção; navegador, versão, resolução e data de execução não informados. |

**Pré-condições:** Página inicial acessível e campo de busca disponível.

**Massa de teste:** dasfasfafadf; o roteiro original sugeria abcd1234.

**Passos para reproduzir:** 1. Acessar mercadolivre.com.br. 2. Informar dasfasfafadf na busca. 3. Executar a pesquisa. 4. Observar a listagem.

**Resultado esperado:** Informar ausência de resultados ou sinalizar claramente que os itens exibidos são sugestões alternativas.

**Resultado encontrado:** Foram exibidos produtos aleatórios, sem indicação clara registrada de que eram sugestões.

**Impacto:** Pode causar confusão sobre a relação entre a consulta e os itens apresentados.

**Observação de triagem:** Classificar como possível bug até confirmar o comportamento esperado do produto; e-commerces podem apresentar recomendações de forma intencional.

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

# 2.2 BUG-AMZ-001 — Produtos aparecem desalinhados na interface

| **Campo**        | **Registro**                                                                                    |
|------------------|-------------------------------------------------------------------------------------------------|
| Site             | Amazon Brasil                                                                                   |
| Caso relacionado | CT-AMZ-UI-002                                                                                   |
| Tipo             | UI / consistência visual                                                                        |
| Severidade       | Baixa                                                                                           |
| Prioridade       | Média                                                                                           |
| Ambiente         | Site público de produção; navegador, versão, resolução, zoom e data de execução não informados. |

**Pré-condições:** Página inicial carregada completamente.

**Massa de teste:** Não aplicável.

**Passos para reproduzir:** 1. Acessar amazon.com.br. 2. Aguardar o carregamento. 3. Inspecionar cards de produtos, imagens, textos e espaçamentos.

**Resultado esperado:** Cards e produtos devem manter alinhamento e espaçamento consistentes, sem cortes ou sobreposições.

**Resultado encontrado:** O registro de execução informa produtos desalinhados.

**Impacto:** Prejudica a consistência visual e pode afetar a leitura e comparação dos produtos.

**Observação de triagem:** Reproduzir registrando resolução, zoom, navegador, área exata e extensão do desalinhamento antes da triagem definitiva.

**Evidência:** (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)

# 3. Pendências para reteste

| **Bug**     | **Ação necessária**                                                                                     |
|-------------|---------------------------------------------------------------------------------------------------------|
| BUG-ML-001  | Reexecutar com abcd1234 e dasfasfafadf; capturar a mensagem e verificar se sugestões são identificadas. |
| BUG-AMZ-001 | Reexecutar com resolução e zoom registrados; capturar visão geral e detalhe dos cards desalinhados.     |
