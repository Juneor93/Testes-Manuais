**Testes manuais - OrangeHRM**

**Identificação**

* **Nome do Projeto**: OrangeHRM 
* **Versão Avaliada**: Demo pública
* **Ambiente de Testes**: https://opensource-demo.orangehrmlive.com/web/index.php/dashboard/index
* **Tipo de Teste**: Teste Funcional Manual
* **Data do Documento**: 23/08/2026
* **Responsável**: Artur Alves

---

**Objetivo**

Realizar a verificação manual dos principais requisitos funcionais do sistema OrangeHRM Demo com foco em validação dos fluxos e comportamento esperado com a integridade das funcionalidades disponíveis na interface web.

---

**O que foi testado**

* Autenticação de usuário
* Dashboard inicial
* Gestão de funcionários (PIM)
* Férias (Leave)
* Recrutamento
* Administração (Admin)
* Controle de ponto (Time)
* Diretório e relatórios


**Ferramentas Utilizadas**

* Navegador Google Chrome / Firefox
* Google Sheets ou Excel (registro de casos e evidências)
* Captura de tela (Lightshot)

---

**Técnicas de Teste**

* Testes funcionais
* Testes negativos
* Testes exploratórios

---

**Critérios de Aceitação**

* Todos os casos de teste devem passar com sucesso, conforme o resultado esperado.
* Nenhuma falha crítica deve estar presente em funcionalidades principais.
* Mensagens de erro e validações devem ser consistentes.

---

 **Critérios de Saída**

* Todos os testes do escopo foram executados.
* Falhas foram registradas, analisadas e reexecutadas quando necessário.
* Documentação de evidências de sucesso e falhas está completa.

---

**Cronograma Estimado**

| Atividade                   | Data Início | Data Fim   |
| --------------------------- | ----------- | ---------- |
| Planejamento de Testes      | 20/08/2026  | 20/08/2026 |
| Criação de Casos de Teste   | 20/08/2026  | 21/08/2026 |
| Execução dos Testes Manuais | 21/08/2026  | 23/08/2026 |
| Registro e Report de Bugs   | 21/08/2026  | 23/08/2026 |
| Encerramento e Evidências   | 23/08/2026  | 23/08/2026 |

---

**Módulos a Serem Testados**

| Código RF | Módulo                   | Prioridade |
| --------- | ------------------------ | ---------- |
| RF01      | Login                    | Alta       |
| RF02      | Dashboard                | Média      |
| RF03      | PIM - Funcionários       | Alta       |
| RF04      | Férias (Leave)           | Alta       |
| RF05      | Recrutamento             | Média      |
| RF06      | Administração (Admin)    | Alta       |
| RF07      | Controle de Ponto (Time) | Média      |
| RF08      | Relatórios               | Média      |
| RF09      | Diretório                | Baixa      |
| RF10      | Manutenção               | Baixa      |

---

**Gestão de Defeitos**

* Bugs serão documentados com:

  * Título
  * Descrição
  * Passos para reproduzir
  * Evidência (print ou vídeo)
  * Gravidade (Crítica, Alta, Média, Baixa)
* Ferramenta sugerida: Google Sheets ou Jira (para simulação)

---

### 📌 11. **Riscos Identificados**

| Risco                                  | Impacto | Mitigação                        |
| -------------------------------------- | ------- | -------------------------------- |
| Sistema fora do ar                     | Alto    | Tentar novamente após intervalo  |
| Dados da demo não sendo persistentes   | Médio   | Refazer cenários se necessário   |
| Testes limitados à conta "Admin" única | Médio   | Documentar esse limite no escopo |

---

**Entregáveis**

* Plano de Testes (.md ou .pdf)
* Casos de Teste (.md ou planilha)
* Evidências de Execução (prints organizados por RF)
* Registro de Bugs (se houver)
* Relatório Final de Execução
