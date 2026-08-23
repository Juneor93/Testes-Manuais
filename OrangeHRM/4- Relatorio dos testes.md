**Relatório Final de Execução de Testes - OrangeHRM Demo**

**Sistema testado:** OrangeHRM (versão demo)
**Responsável:** Artur Alves
**Data de execução:** 20 a 23 de Agosto de 2026
**Ambiente:**

* Sistema operacional: Windows 10
* Navegador: Chrome 151.0.7922.172
* URL: [https://opensource-demo.orangehrmlive.com]

---

## 📊 **Resumo da Execução**

| Total de Casos de Teste | Casos Passaram | Casos Falharam | Bugs Registrados |
| ----------------------- | -------------- | -------------- | ---------------- |
| 27                      | 22             | 5              | 5                |

---

## 🔍 **Cobertura por Módulo**

| Código RF | Módulo                   | Casos Testados | Casos Passaram | Bugs encontrados | Bug(s) Associado(s)       |
| --------- | ------------------------ | -------------- | -------------- | -------------- | ------------------------- |
| RF01      | Login                    | 3              | 3              | 2              | BUG-001, BUG-002, BUG-003 |
| RF02      | Dashboard                | 3              | 3              | 0              | -                         |
| RF04      | Férias (Leave)           | 3              | 2              | 1              | BUG-004                   |
| RF05      | Recrutamento             | 3              | 2              | 1              | BUG-005                   |
| RF06      | Administração (Admin)    | 3              | 3              | 0              | -                         |
| RF07      | Controle de Ponto (Time) | 3              | 3              | 0              | -                         |
| RF08      | Relatórios               | 3              | N/A            | 0              | -                         |
| RF09      | Diretório                | 3              | 3              | 0              | -                         |
| RF10      | Manutenção               | 3              | 2              | 1              | (Mesmo que BUG-001)       |

---

## 🐞 **Resumo dos Bugs Reportados**

| ID      | Título                                                                         | Severidade | Status |
| ------- | ------------------------------------------------------------------------------ | ---------- | ------ |
| BUG-001 | Ícone de visualizar senha desaparece ao clicar fora do campo                   | Média      | Aberto |
| BUG-002 | Página de login atualiza ao ocorrer erro de autenticação                       | Baixa      | Aberto |
| BUG-003 | Não há mensagem clara de sucesso ou falha no login                             | Média      | Aberto |
| BUG-004 | Não é possível tirar licença maternidade - "No Leave Types with Leave Balance" | Alta       | Aberto |
| BUG-005 | Erro de carregamento ao tentar agendar entrevista já agendada                  | Alta       | Aberto |

---

## 📈 **Gráfico de Resultado**

**Casos por status:**

* ✅ Passaram: 22
* ❌ Falharam: 5

**Severidade dos bugs:**

* 🟥 Alta: 2
* 🟨 Média: 2
* 🟩 Baixa: 1

---

## 📁 **Evidências e Documentos**

* ✔️ [Plano de Testes (Markdown)]
* ✔️ [Casos de Teste (Planilha ou Markdown)]
* 🐛 [Relatório de Bugs com Evidências em Vídeo]
* 📹 Evidências em vídeo hospedadas no [Jam.dev]

---

## ✅ **Conclusão**

A execução dos testes manuais no OrangeHRM demonstrou **boa estabilidade geral**, mas **apresentou falhas críticas** nos módulos de **Login**, **Recrutamento**, e **Férias**, que impactam diretamente a **experiência do usuário** e **processos-chave** do sistema.
