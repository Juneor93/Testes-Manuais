**DOCUMENTO 6 DE 6**

**Relatório Final de Testes**

Resultado consolidado da execução manual nos quatro sites públicos

| Data de elaboração  | 23/08/2026                                                                         |
|---------------------|------------------------------------------------------------------------------------|
| Escopo              | Testes manuais de interface, comportamento e fluxo real, sem API e sem integração. |
| Status do documento | Execução concluída                                     |

# 1. Resumo executivo

Foram formalizados 18 casos de teste, contendo 21 pontos de verificação. Dezesseis casos passaram e dois falharam, resultando em 88,89% de aprovação por caso. Não houve casos bloqueados no detalhamento fornecido.

| **Indicador**         | **Quantidade** | **Resultado**    |
|-----------------------|----------------|------------------|
| Casos planejados      | 18             | 100,00%          |
| Casos executados      | 18             | 100,00%          |
| Casos aprovados       | 16             | 88,89%           |
| Casos reprovados      | 2              | 11,11%           |
| Casos bloqueados      | 0              | 0,00%            |
| Pontos de verificação | 21             | 19 PASS / 2 FAIL |

# 2. Resultado por site

| **Site**       | **Executados** | **PASS** | **FAIL** | **Bloqueados** | **% PASS** | **Observação**             |
|----------------|----------------|----------|----------|----------------|------------|----------------------------|
| Mercado Livre  | 2              | 1        | 1        | 0              | 50,00%     | Falha na busca inexistente |
| Amazon Brasil  | 4              | 3        | 1        | 0              | 75,00%     | Desalinhamento visual      |
| LinkedIn       | 6              | 6        | 0        | 0              | 100,00%    | Sem falhas registradas     |
| Magazine Luiza | 6              | 6        | 0        | 0              | 100,00%    | Sem falhas registradas     |
| Total          | 18             | 16       | 2        | 0              | 88,89%     | 2 bugs/desvios registrados |

# 3. Resultado detalhado

| **ID**           | **Site**       | **Caso**                                                          | **Prioridade** | **Status** |
|------------------|----------------|-------------------------------------------------------------------|----------------|------------|
| CT-ML-BUSCA-001  | Mercado Livre  | Validar busca de notebook com filtros e ordenação por menor preço | Alta           | PASS       |
| CT-ML-BUSCA-002  | Mercado Livre  | Validar busca com termo inexistente                               | Baixa          | FAIL       |
| CT-AMZ-UI-001    | Amazon Brasil  | Validar barra de busca, menu e acesso ao login                    | Alta           | PASS       |
| CT-AMZ-UI-002    | Amazon Brasil  | Validar alinhamentos, espaçamentos e contraste dos elementos      | Média          | FAIL       |
| CT-AMZ-UI-003    | Amazon Brasil  | Validar carregamento de banners e carrosséis                      | Média          | PASS       |
| CT-AMZ-UI-004    | Amazon Brasil  | Validar dropdown de Contas e Listas ao passar o mouse             | Média          | PASS       |
| CT-LI-CAD-001    | LinkedIn       | Validar abertura do formulário Criar conta                        | Alta           | PASS       |
| CT-LI-CAD-002    | LinkedIn       | Validar e-mail em formato inválido no cadastro                    | Alta           | PASS       |
| CT-LI-CAD-003    | LinkedIn       | Validar envio do cadastro com campos vazios                       | Alta           | PASS       |
| CT-LI-CAD-004    | LinkedIn       | Validar combinações inválidas de senha                            | Alta           | PASS       |
| CT-LI-CAD-005    | LinkedIn       | Validar comportamento do botão Continuar                          | Alta           | PASS       |
| CT-LI-CAD-006    | LinkedIn       | Validar opção Continuar com o Google                              | Média          | PASS       |
| CT-MAG-LOGIN-001 | Magazine Luiza | Validar login com e-mail válido e senha incorreta                 | Alta           | PASS       |
| CT-MAG-LOGIN-002 | Magazine Luiza | Validar login com e-mail sem arroba                               | Alta           | PASS       |
| CT-MAG-LOGIN-003 | Magazine Luiza | Validar login com senha vazia                                     | Alta           | PASS       |
| CT-MAG-LOGIN-004 | Magazine Luiza | Validar login com e-mail vazio                                    | Alta           | PASS       |
| CT-MAG-LOGIN-005 | Magazine Luiza | Validar controle Mostrar senha                                    | Média          | PASS       |
| CT-MAG-LOGIN-006 | Magazine Luiza | Validar limite mínimo de caracteres da senha                      | Média          | PASS       |

# 4. Defeitos e impacto

| **Bug**     | **Severidade** | **Prioridade** | **Impacto/encaminhamento**                                                                           |
|-------------|----------------|----------------|------------------------------------------------------------------------------------------------------|
| BUG-ML-001  | Baixa          | Baixa          | Busca inexistente apresenta produtos aleatórios; confirmar se a sugestão deveria estar identificada. |
| BUG-AMZ-001 | Baixa          | Média          | Produtos desalinhados; reprodução depende de navegador, resolução e zoom.                            |

# 5. Divergências e limitações

| **Tema**      | **Limitação/decisão**                                                                                                                                                              |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Totais        | O quadro antigo exibe 13 testes, 6 aprovados, 4 falhos e 3 bloqueados; esses números não correspondem às linhas detalhadas. Este relatório usa 18 casos formais e 21 verificações. |
| Mercado Livre | O enunciado sugere abcd1234, mas a execução registrada utilizou dasfasfafadf.                                                                                                      |
| Evidências    | Não foram fornecidos prints individuais das páginas dos sites; apenas capturas das planilhas de execução e resumo.                                                                 |
| Ambiente      | Data de execução, navegador, versão, sistema, resolução e zoom não foram informados.                                                                                               |
| Resultados    | Os comportamentos aprovados foram consolidados conforme os registros fornecidos e não foram reexecutados neste trabalho documental.                                                |

# 6. Conclusão

| Resultado: A execução apresenta aprovação parcial com 2 falhas. O LinkedIn e o Magazine Luiza não possuem falhas registradas; Mercado Livre e Amazon precisam de reteste direcionado. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|


# 7. Evidências recebidas

Link das evidências (https://jam.dev/c/c0e100f6-fda0-4407-81ef-deedc1ed3051)
