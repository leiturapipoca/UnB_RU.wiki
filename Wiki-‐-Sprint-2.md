# UnB_RU — Sistema de Controle de Acesso e Gestão do Restaurante Universitário

### Integrantes do Grupo
| Nome Completo | Matrícula | GitHub |
| :--- | :--- | :--- |
| Artur Nunes de Souza | 241002485 | `@NunesArtur06` |
| Filipe Nobre Nunes | 242023523 | `@NunesFilipeNobre` |
| Guilherme Silva Cavalcante | 242001508 | `@leiturapipoca` |
| Rafael Mileo Moreira Krauss Guimarães | 242020763 | `@RafaelMkrauss` |

---

## 1. Papéis da Equipe (Scrum)

* **Product Owner (PO):** Artur N. — Responsável pela definição e priorização do Product Backlog, detalhamento dos critérios de aceitação em Gherkin (`.feature`) e validação das entregas junto às regras de negócio do Restaurante Universitário.
* **Scrum Master (SM):** Rafael Mileo — Responsável por facilitar as cerimônias da Sprint, remover impedimentos técnicos (configuração de ambiente Rails/PostgreSQL, integração de branches e pipelines de teste) e acompanhar o fluxo de entregas e métricas.
* **Development Team:** Todos os integrantes do grupo atuando na implementação full-stack (Ruby on Rails + PostgreSQL) e na escrita de testes automatizados (Cucumber e RSpec).

---

## 2. Funcionalidades, Regras de Negócio e Story Points (Velocity)

A estimativa utiliza a escala de Fibonacci para atribuição de **Story Points (SP)**, servindo de base para o cálculo da métrica **Velocity** ao final da Sprint.
### Resumo do Backlog da Sprint 2

| ID | História de Usuário / Funcionalidade | Tipo | Responsável | Story Points (SP) | Status |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **US01** | Validação de Entrada na Catraca (#6) | MVP | Artur | 5 | Concluído |
| **US02** | Histórico Local da Catraca (Modo Offline) (#7) | MVP | Artur | 3 | Concluído |
| **US03** | Exportação em PDF do Relatório de Operação (#12) | MVP / Relatórios | Artur | 3 | Concluído |
| **US04** | Gestão de Turnos e Time-frames (#17) | Bônus | Artur | 5 | Concluído |
| **US05** | Recarga de Saldo (#2) & Inscrição FastPass (#14) | Core | Filipe | 10 | Concluído |
| **US06** | Relatório Global de Acessos (#9) & PDF Histórico (#11) | Core | Filipe | 8 | Concluído |
| **US07** | Cadastro de Usuários (#1) & Extrato/Histórico (#3) | Core | Guilherme | 5 | Concluído |
| **US08** | Cardápio Atual (#10) & Notificação de Sorteio (#15) | Core | Guilherme | 5 | Concluído |
| **US09** | Autenticação do Funcionário (#4) & Config. Ponto (#5) | Core | Rafael | 6 | Concluído |
| **US10** | Gestão de Restaurantes (#8) & Validação Rigorosa (#16) | Core | Rafael | 8 | Concluído |

**Velocity Planejado:** 58 pontos  
**Velocity Entregue (Sprint 2):** 58 pontos

---

### Detalhamento das Funcionalidades e Regras de Negócio

#### US01 — Validação de Entrada na Catraca (MVP)
* **Descrição:** Permitir que o operador valide a entrada do estudante na catraca via matrícula/identificação, verificando janela de turno, existência do cadastro, saldo disponível e unicidade de refeição.
* **Regras de Negócio:**
  * **RN01.1:** O acesso só pode ocorrer dentro de um turno ativo (`hora_inicio` a `hora_fim`). Fora da janela, a catraca permanece bloqueada (`"Fora do horário de atendimento"`).
  * **RN01.2:** Identificações inexistentes bloqueiam a catraca sem debitar valores (`"Usuário não encontrado"`).
  * **RN01.3:** O saldo do estudante deve ser maior ou igual ao valor da tarifa correspondente ao seu `GrupoTarifario` e ao `tipo_refeicao` vigente (`"Saldo insuficiente"`).
  * **RN01.4:** Cada estudante pode realizar no máximo **uma refeição liberada por turno e por dia** (garantido por índice único e trigger `fn_acesso_debitar()` no PostgreSQL; tentativas repetidas exibem `"Entrada já registrada"`).
  * **RN01.5:** Quando validado, o sistema registra o acesso como `LIBERADO`, debita automaticamente a tarifa no banco de dados e comanda a abertura da catraca.

#### US02 — Histórico Local da Catraca (Modo Offline)
* **Descrição:** Garantir a continuidade da operação da catraca em caso de queda de conexão com o servidor principal, armazenando validações localmente para sincronização posterior.
* **Regras de Negócio:**
  * **RN02.1:** Em modo offline, as entradas validadas ficam armazenadas temporariamente na fila local (`session[:historico_local]`) sem gravação imediata no banco central.
  * **RN02.2:** Falhas de leitura da identificação bloqueiam o registro local (`"Falha na leitura"`).
  * **RN02.3:** Ao restabelecer a conexão, o operador aciona a sincronização (`POST /acessos/sincronizar`), persistindo os registros pendentes no PostgreSQL com o timestamp `sincronizado_em` preenchido e limpando a fila local.

#### US03 — Exportação em PDF do Relatório de Operação
* **Descrição:** Permitir que o gestor exporte um documento PDF contendo o consolidado operacional de acessos filtrados por período e turno.
* **Regras de Negócio:**
  * **RN03.1:** Funcionalidade restrita a funcionários com perfil `GESTOR` (`OPERADOR` ou usuários não autenticados são redirecionados).
  * **RN03.2:** O relatório deve permitir filtragem por intervalo de datas e tipo de refeição, gerando o arquivo em formato `application/pdf` (via gem `prawn`) com resumo de entradas liberadas, bloqueadas e arrecadação.
  * **RN03.3:** Caso não existam movimentações no período selecionado, o sistema não gera arquivo vazio e alerta o gestor.

#### US04 — Gestão de Turnos e Time-frames (Bônus)
* **Descrição:** Permitir que o gestor configure as janelas de horário de funcionamento de cada refeição (`CAFE_DA_MANHA`, `ALMOCO`, `JANTAR`) por campus.
* **Regras de Negócio:**
  * **RN04.1:** Acesso exclusivo para usuários com perfil `GESTOR`.
  * **RN04.2:** A `hora_fim` deve ser estritamente posterior à `hora_inicio`.
  * **RN04.3:** Não é permitido cadastrar turnos com intervalos de horário sobrepostos no mesmo campus (`"Conflito de horário com turno existente"`), admitindo-se apenas turnos adjacentes sem interseção.
  * **RN04.4:** Os valores de `tipo_refeicao` seguem o domínio `refeicao` do PostgreSQL (`CAFE_DA_MANHA`, `ALMOCO`, `JANTAR`).

#### US05 — Fluxo FastPass (Inscrição, Sorteio, Notificação e Validação Rigorosa)
* **Descrição:** Gerenciar o agendamento prioritário de refeições, notificação dos contemplados e validação de chegada na catraca dedicada.
* **Regras de Negócio:**
  * **RN05.1:** Estudantes podem se inscrever nas janelas de FastPass habilitadas para o turno respeitando a cota de vagas.
  * **RN05.2:** Estudantes sorteados recebem notificação via e-mail (`FastpassMailer` / `NotificadorFastpass`).
  * **RN05.3:** Na catraca FastPass, o sistema valida se o estudante chegou dentro da janela agendada respeitando os limites de `antecedencia_min` e `tolerancia_atraso_min` do turno. Fora desse intervalo, a entrada é bloqueada.

#### US06 — Gestão de Estudantes, Extrato e Histórico de Refeições
* **Descrição:** Permitir o cadastro de estudantes e a consulta de saldo, extrato financeiro e histórico de acessos realizados.
* **Regras de Negócio:**
  * **RN06.1:** Todo estudante deve estar vinculado a um `GrupoTarifario` para determinação automática do valor da refeição.
  * **RN06.2:** O extrato reflete todas as movimentações financeiras e débitos gerados pelas triggers de acesso, mantendo os registros de acesso imutáveis no banco.

#### US07 & US08 — Gestão de Cardápio e Relatório Global
* **Descrição:** Disponibilizar a visualização do cardápio por refeição/dia e a consolidação global de movimentações do restaurante.
* **Regras de Negócio:**
  * **RN07.1:** O cardápio é organizado por data e tipo de refeição (`CAFE_DA_MANHA`, `ALMOCO`, `JANTAR`).
  * **RN08.1:** Os relatórios consolidados agregam os registros persistidos na tabela `acessos` sem permitir alteração ou exclusão de histórico.

---

## 3. Fluxo de Trabalho Git e Governança

### Padrão de Commits
O grupo utiliza mensagens descritivas no modo imperativo, seguindo a convenção de prefixos semânticos (inspirada no *Conventional Commits*) em português ou inglês:
* `feat:` — Implementação de nova funcionalidade (ex.: `feat: adiciona validacao de entrada na catraca`)
* `test:` — Criação ou ajuste de testes automatizados RSpec e Cucumber (ex.: `test: rspec das models de cardapio, extrato e sorteio`)
* `fix:` — Correção de bugs, validações ou compatibilidade com constraints do banco (ex.: `fix: ajusta enum tipo_refeicao no model Turno`)
* `docs:` / `refactor:` — Atualização de documentação ou refatoração sem alteração de comportamento.

### Política de Branching
* **`main`:** Branch principal de produção, contendo apenas versões estáveis e validadas ao término de cada Sprint.
* **`sprint_1` / `sprint_2`:** Branches de integração da Sprint corrente, onde todas as funcionalidades desenvolvidas pelo time são consolidadas e testadas em conjunto antes do merge final para a `main`.
* **Branches de Feature (opcional para tarefas isoladas):** Criadas a partir da branch da Sprint (`sprint_2`) no formato `feat/nome-da-funcionalidade` e integradas via *Pull Request* ou `git pull --rebase`.

### Política de Revisão e Qualidade (Definition of Done)
Para que uma funcionalidade seja considerada concluída e integrada à branch da Sprint, ela deve atender aos seguintes critérios:
1. **BDD (Cucumber):** Todos os cenários escritos em Gherkin (`features/*.feature`) devem executar e passar integralmente (`bundle exec cucumber`).
2. **TDD / Testes Unitários e de Integração (RSpec):** Cobertura de models e controllers (`spec/models/*_spec.rb` e `spec/controllers/*_spec.rb`) executando sem falhas (`bundle exec rspec`).
3. **Integridade com o Banco (PostgreSQL):** Respeito às constraints, domínios (`public.refeicao`) e triggers definidas em `db/structure.sql`.
4. **Revisão de Integração:** Sincronização com a branch da Sprint (`git pull --rebase origin sprint_2`) garantindo ausência de conflitos e aprovação por pelo menos outro integrante da equipe antes do merge na `main`.