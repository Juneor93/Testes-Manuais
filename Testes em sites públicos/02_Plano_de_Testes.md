**Plano de Testes**

Estratégia de execução manual para quatro sites públicos

| Data de elaboração  | 23/08/2026                                                                         |
|---------------------|------------------------------------------------------------------------------------|
| Escopo              | Testes manuais de interface, comportamento e fluxo real, sem API e sem integração. |
| Status do documento | Planejamento consolidado                                                           |

# 1. Objetivo

Planejar a validação manual das funções de busca, interface, cadastro e login, garantindo rastreabilidade entre requisito, caso, execução, evidência e defeito.

# 2. Escopo

| **Classificação** | **Descrição**                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------------|
| Incluído          | Busca e filtros do Mercado Livre; consistência visual da Amazon; cadastro do LinkedIn; login do Magazine Luiza. |
| Excluído          | APIs, integrações, banco de dados, automação, carga, segurança ofensiva, criação efetiva de conta e compras.    |
| Tipo              | Testes funcionais manuais, negativos, exploratórios orientados, UI e validação de formulários.                  |

# 3. Estratégia e cobertura

| **Produto**    | **Cobertura**                               | **Casos** | **Abordagem**                          |
|----------------|---------------------------------------------|-----------|----------------------------------------|
| Mercado Livre  | Busca, relevância, filtros e ordenação      | 2         | 1 positivo + 1 negativo                |
| Amazon Brasil  | Cabeçalho, consistência, banners e dropdown | 4         | Checklist funcional e visual           |
| LinkedIn       | Cadastro e validações                       | 6         | Cenários negativos e controles         |
| Magazine Luiza | Login e validações                          | 6         | Cenários negativos e controle de senha |
| Total          | Quatro fluxos                               | 18        | 21 pontos de verificação               |

# 4. Ambiente e configuração

| **Item**            | **Definição**                                                                                     |
|---------------------|---------------------------------------------------------------------------------------------------|
| Ambiente            | Produção pública/externa                                                                          |
| Sistema operacional | Não informado; registrar na próxima execução                                                      |
| Navegador e versão  | Não informados; registrar na próxima execução                                                     |
| Resolução e zoom    | Não informados; necessários para reproduzir inconsistências de UI                                 |
| Conectividade       | Internet estável                                                                                  |
| Sessão              | Preferencialmente anônima para reduzir personalização; registrar cookies e login quando aplicável |

# 5. Critérios de entrada e saída

| **Critério** | **Condição**                                                                                                                                    |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Entrada      | URLs disponíveis; enunciado revisado; dados de teste definidos; navegador e resolução registrados; pasta de evidências criada.                  |
| Saída        | 18 casos executados; status atribuído; falhas registradas; evidências nomeadas; relatório final reconciliado com os casos.                      |
| Suspensão    | Site indisponível, CAPTCHA persistente, bloqueio por segurança, alteração estrutural do fluxo ou falta de autorização para usar conta de teste. |
| Retomada     | Restabelecimento do site ou definição de novo ambiente/dado, com repetição do caso afetado.                                                     |

# 6. Dados e segurança

| **Uso**           | **Massa/controle**                                                                              |
|-------------------|-------------------------------------------------------------------------------------------------|
| Busca positiva    | notebook                                                                                        |
| Busca negativa    | abcd1234 no roteiro; dasfasfafadf na execução registrada                                        |
| E-mails inválidos | usuario.teste e usuarioteste.com                                                                |
| Senhas            | Somente massas fictícias e não sensíveis; nunca reutilizar senha pessoal                        |
| Conta válida      | Utilizar apenas conta de teste autorizada quando o cenário exigir e-mail previamente cadastrado |

# 7. Ordem de execução

| **Ordem** | **Atividade**         | **Saída**                                                                       |
|-----------|-----------------------|---------------------------------------------------------------------------------|
| 1         | Preparar ambiente     | Registrar SO, navegador, versão, resolução, zoom, horário e condição da sessão. |
| 2         | Executar smoke visual | Confirmar que a página e o fluxo-alvo estão acessíveis.                         |
| 3         | Executar casos        | Seguir passos, sem alterar o resultado esperado após observar o resultado real. |
| 4         | Capturar evidências   | Registrar tela inteira e detalhe da mensagem/elemento, sem dados pessoais.      |
| 5         | Registrar defeitos    | Vincular bug ao caso, requisito e evidência correspondente.                     |
| 6         | Consolidar relatório  | Reconciliar totais e emitir conclusão por site.                                 |

# 8. Gestão de defeitos

| **Severidade** | **Aplicação**                                                                                                              |
|----------------|----------------------------------------------------------------------------------------------------------------------------|
| Crítica        | Impede o uso do site ou causa risco grave; não observada nesta execução.                                                   |
| Alta           | Bloqueia fluxo principal sem alternativa; não observada nesta execução.                                                    |
| Média          | Afeta uso ou compreensão, mas existe continuidade; reavaliar o desalinhamento da Amazon conforme extensão.                 |
| Baixa          | Impacto visual ou comportamento alternativo com baixo prejuízo; caso da busca inexistente requer confirmação do requisito. |

# 9. Padrão de evidências

| Nome sugerido: \[ID_DO_CASO\]\_\[PASS-FAIL\]\_\[AAAA-MM-DD\]\_\[PASSO\].png — exemplo: CT-AMZ-UI-002_FAIL_2026-08-23_P1.png |
|-----------------------------------------------------------------------------------------------------------------------------|

Cada evidência deve mostrar a URL ou contexto da página, o elemento testado, o resultado observado e, quando possível, data/hora. Dados pessoais devem ser ocultados.

# 10. Responsabilidades

| **Papel**                  | **Responsabilidade**                                                                                    |
|----------------------------|---------------------------------------------------------------------------------------------------------|
| Analista de QA             | Preparar dados, executar casos, capturar evidências, abrir defeitos e consolidar o relatório.           |
| Revisor/Instrutor          | Confirmar critérios esperados, validar classificação dos defeitos e aceitar a entrega.                  |
| Responsável pelo requisito | Esclarecer comportamentos ambíguos, especialmente sugestões em busca sem resultado e política de senha. |
