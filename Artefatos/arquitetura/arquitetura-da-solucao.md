# Arquitetura da Solução — Eduka

Mapeamento da arquitetura do Eduka, plataforma SaaS multi-tenant de gestão escolar.
Os diagramas seguem a notação [C4 Model](https://c4model.com) (contexto, containers e componentes)
e estão em Mermaid, renderizado nativamente pelo GitHub.

> Este documento descreve a arquitetura **como implementada** no código deste repositório.
> Itens ainda não implementados estão marcados como *planejado*.

---

## 1. Visão geral

O Eduka é uma aplicação web de três camadas físicas, empacotada em containers Docker:

| Camada | Tecnologia | Onde fica |
|---|---|---|
| Cliente | SPA React 19 + TypeScript, build com Vite | `Codigo/frontend/` |
| Aplicação | API REST stateless, Spring Boot 4 / Java 21 | `Codigo/backend/` |
| Dados | PostgreSQL 16, migrações versionadas com Flyway | `Codigo/backend/src/main/resources/db/migration/` |

Duas características definem a arquitetura:

1. **Multi-tenant com isolamento lógico.** Uma única instância da aplicação e um único banco
   atendem todas as escolas. A separação é por coluna `escola_id` nas tabelas de negócio, validada
   em tempo de execução (ver [§5](#5-isolamento-multi-tenant)).
2. **API stateless autenticada por JWT.** Não há sessão nem cookie no servidor; toda requisição
   carrega o próprio contexto de autenticação no header `Authorization`.

---

## 2. Diagrama de contexto (C4 — Nível 1)

Quem usa o sistema e com o que ele conversa.

```mermaid
flowchart TB
    subgraph atores[" "]
        direction LR
        SA["<b>Super Admin</b><br/>Administra a plataforma<br/>e cadastra escolas"]
        MA["<b>Master / Secretaria / Financeiro</b><br/>Gestão da própria escola"]
        PR["<b>Professor</b><br/>Turmas e alunos"]
        AL["<b>Aluno</b><br/>Consulta acadêmica<br/>e financeira"]
    end

    EDUKA["<b>Eduka</b><br/>Plataforma SaaS de gestão escolar<br/>multi-tenant, com dados isolados<br/>por escola e acesso por perfil"]

    SA --> EDUKA
    MA --> EDUKA
    PR --> EDUKA
    AL --> EDUKA

    EDUKA -->|"código do login e<br/>acesso inicial (API HTTP)"| BREVO["<b>Brevo</b><br/>E-mail transacional"]
    EDUKA -->|"cobranças por PIX e boleto,<br/>contas das escolas (API HTTP)"| GATE["<b>Asaas</b><br/>Gateway de pagamento"]
    GATE -->|"webhook: pagamento<br/>confirmado, estorno"| EDUKA

    style EDUKA fill:#1f6feb,stroke:#0d3d8f,color:#fff
    style BREVO fill:#2da44e,stroke:#116329,color:#fff
    style GATE fill:#2da44e,stroke:#116329,color:#fff
    style atores fill:none,stroke:none
```

São duas integrações externas. O **Brevo** envia os e-mails: o código de 6 dígitos da verificação
em duas etapas do login, o acesso inicial de quem a escola cadastra e as notificações de cobrança.
O backend fala com ele por trás da interface `EmailSender`; sem `BREVO_API_KEY` (o padrão em dev),
o `LogEmailSender` só escreve o e-mail no log. O **Asaas** é o gateway de pagamento: cria a conta
de recebimento de cada escola, emite as cobranças por PIX e boleto e avisa o Eduka pelo webhook
`/webhooks/asaas` quando um pagamento é confirmado ou estornado. O backend fala com ele por trás
da interface `PaymentProvider`, e duas rotinas reprocessam avisos e reconciliam o que o webhook
não resolveu (ver a superfície da API, na seção 4).

---

## 3. Diagrama de containers (C4 — Nível 2)

### 3.1 Ambiente de produção

Ponto único de entrada: um Nginx na porta 80 serve o frontend compilado e faz proxy das chamadas
de API. Frontend, backend e banco não publicam portas para o host.

```mermaid
flowchart TB
    USER(["Navegador do usuário"])

    subgraph host["Host Docker — docker-compose.prod.yml"]
        NGINX["<b>nginx</b><br/>nginx:alpine · porta 80<br/><i>ponto único de entrada</i>"]

        subgraph interna["Rede interna do Compose (sem porta publicada)"]
            FRONT["<b>frontend</b><br/>Nginx servindo o bundle estático<br/>gerado por <code>npm run build</code>"]
            BACK["<b>backend</b><br/>Spring Boot · Java 21 · porta 8080<br/>perfil <code>prod</code>"]
            DB[("<b>postgres</b><br/>PostgreSQL 16<br/>volume <code>postgres_data</code>")]
        end
    end

    USER -->|"HTTP :80"| NGINX
    NGINX -->|"<code>/</code> → proxy_pass"| FRONT
    NGINX -->|"<code>/api/</code> → proxy_pass :8080"| BACK
    BACK -->|"JDBC · usuário restrito<br/><code>DB_APP_USER</code>"| DB

    style NGINX fill:#1f6feb,stroke:#0d3d8f,color:#fff
    style BACK fill:#2da44e,stroke:#116329,color:#fff
    style FRONT fill:#8250df,stroke:#4c2889,color:#fff
    style DB fill:#bf5b04,stroke:#7a3a00,color:#fff
```

Como front e API são servidos na **mesma origem**, o CORS em produção fica vazio: nenhuma origem
externa é aceita. O roteamento do React Router funciona porque o Nginx do container `frontend`
faz `try_files ... /index.html`.

### 3.2 Ambiente de desenvolvimento

Sem Nginx: cada serviço publica sua porta e o Vite chama o backend diretamente, com o CORS
liberando `http://localhost:5173`.

```mermaid
flowchart TB
    DEV(["Navegador do desenvolvedor"])

    subgraph compose["docker-compose.yml"]
        FRONTD["<b>frontend</b><br/>Vite dev server<br/>:5173"]
        BACKD["<b>backend</b><br/>Spring Boot<br/>:8080"]
        DBD[("<b>postgres</b><br/>PostgreSQL 16<br/>:5432")]
        PGA["<b>pgadmin</b><br/>Interface web do banco<br/>:5050 · <i>só em dev</i>"]
    end

    DEV --> FRONTD
    DEV -->|"fetch direto<br/>CORS: localhost:5173"| BACKD
    DEV --> PGA
    BACKD --> DBD
    PGA --> DBD

    style BACKD fill:#2da44e,stroke:#116329,color:#fff
    style FRONTD fill:#8250df,stroke:#4c2889,color:#fff
    style DBD fill:#bf5b04,stroke:#7a3a00,color:#fff
    style PGA fill:#eee,stroke:#999,color:#333
```

O container Postgres executa `Codigo/postgres/init/01-create-app-role.sh` na primeira subida,
criando o role restrito `DB_APP_USER` — o backend **nunca** conecta como superuser.

Também só em dev, o serviço `mock` espera o backend aplicar as migrations, carrega as escolas de
exemplo de `Codigo/postgres/mock/mock.sql` e encerra. O super admin de dev e a "Escola Dev",
com um usuário de cada perfil, são criados pelo `DevDataSeeder` do backend (perfil `dev`), via JPA,
para que os dados pessoais passem pela criptografia. O `DevAcademicoSeeder` monta nessa escola
uma estrutura acadêmica de exemplo (período letivo, cursos, disciplinas e turmas).

---

## 4. Componentes do backend (C4 — Nível 3)

Arquitetura em camadas clássica: `controller` → `service` → `repository` → banco. O pacote
`security` é transversal e o `exception` padroniza todas as respostas de erro.

```mermaid
flowchart TB
    REQ(["Requisição HTTP"])

    subgraph sec["security — filtro transversal"]
        CHAIN["<b>SecurityFilterChain</b><br/>stateless · CSRF off · CORS<br/>público: <code>/health</code>, <code>/login</code>, <code>/login/codigo</code>,<br/><code>/primeiro-acesso</code>, <code>OPTIONS</code> e Swagger (fora de prod)"]
        VALID["<b>AccessTokenValidator</b><br/>exige access token (recusa refresh)"]
        CONV["<b>PerfilAuthenticationConverter</b><br/>perfil do token → <code>ROLE_*</code>"]
        ROTAS["<b>RotasPorPerfil</b><br/>quais perfis entram em cada módulo"]
        ISO["<b>IsolamentoEscola</b><br/><code>exigirAcesso()</code> · <code>escolaIdAtual()</code>"]
        TEN["<b>EscolaTenantIdentifierResolver</b><br/>filtro <code>@TenantId</code> do Hibernate"]
        PII["<b>PiiCryptoService</b><br/>AES-256-GCM dos dados pessoais"]
    end

    subgraph ctrl["controller — @RestController"]
        AUTHC["AuthController<br/><code>/login</code> · <code>/login/codigo</code> · <code>/primeiro-acesso</code>"]
        CADC["Cadastros<br/><code>/escolas</code> · <code>/usuarios/secretarias</code><br/><code>/alunos</code> · <code>/professores</code>"]
        ACADC["Acadêmico<br/><code>/academico/secretaria</code> · alocações<br/><code>/matriculas</code>"]
        FINC["Financeiro<br/><code>/cobrancas</code> · <code>/despesas</code>"]
        PORTC["Portais<br/><code>/portal/professor</code> (turmas, avaliações, notas, aulas e chamada)<br/><code>/portal/aluno</code>"]
        DASHC["DashboardController<br/><code>/dashboard</code>"]
        HLTC["HealthController<br/><code>GET /health</code>"]
    end

    subgraph svc["service — regra de negócio"]
        AUTHS["AuthService · VerificacaoLoginService<br/>UsuarioService · AcessoService"]
        CADS["EscolaService · SecretariaService<br/>AlunoService · ProfessorService"]
        ACADS["AcademicoSecretariaService<br/>AlocacaoProfessorService · HorarioTurmaService<br/>MatriculaTurmaService · AvaliacaoService · AulaService"]
        PORTS["PortalProfessorService · PortalAlunoService<br/>DashboardService"]
    end

    subgraph repo["repository — Spring Data JPA"]
        REPOS["Um repository por entidade<br/>(Escola, Usuario, Pessoa, Aluno, Professor,<br/>Turma, MatriculaTurma, Avaliacao, Nota...)"]
    end

    MAIL["<b>email</b><br/>EmailSender → Brevo ou log<br/>enviado depois do commit"]
    DB[("PostgreSQL<br/>schema versionado por Flyway")]
    ERR["<b>ApiExceptionHandler</b><br/>RFC 9457 · <code>application/problem+json</code><br/>401 · 403 · 404 · 409 · 400 · 500"]

    REQ --> CHAIN --> VALID --> CONV --> ROTAS --> ctrl
    ctrl --> svc
    svc --> ISO
    svc --> repo --> DB
    svc -.-> MAIL
    repo -.-> TEN
    repo -.-> PII
    ctrl -.-> ERR
    sec -.-> ERR

    style sec fill:#fff4e5,stroke:#bf5b04
    style ERR fill:#ffe9e9,stroke:#cf222e
    style DB fill:#bf5b04,stroke:#7a3a00,color:#fff
```

### Superfície da API hoje

A documentação interativa fica no Swagger UI (`/swagger-ui.html`, desligado em produção). Cada
rota lista as respostas possíveis: 401 sem token, 403 de perfil e 400 de corpo inválido entram em
todas as que se aplicam, e as rotas do financeiro listam também os erros próprios com o `codigo`
que a tela trata (ex.: `409 COBRANCA_JA_PAGA`). Todo erro tem o mesmo corpo, o esquema `Erro`
(ProblemDetail). As tabelas abaixo resumem as rotas por módulo.

**Listagens paginadas.** Toda listagem que cresce tem um `GET .../pagina` ao lado do `GET` da
lista inteira, com a mesma resposta em todas: `{conteudo, pagina, tamanho, totalElementos,
totalPaginas}`. `pagina` começa em 0, `tamanho` vai de 1 a 100 (padrão 20) e `ordenarPor` só
aceita os campos de `Ordenacao` (400 nos demais). As que alimentam cards e abas trazem também um
`resumo` (`PaginaComResumoResponse`), que conta a escola inteira sem a busca nem o filtro de
situação, para os números não mudarem enquanto o usuário digita. Alunos, professores e matrículas
filtram e ordenam em memória, porque o nome é cifrado (decisão 11); as demais, no banco. No
frontend, `useListaPaginada` (`hooks/usePaginacao.ts`) e o componente `Paginacao` atendem a
todas.

**Acesso e plataforma**

| Método | Rota | Perfis autorizados |
|---|---|---|
| `GET` | `/health` (consulta o banco: 200 `UP`, 503 `DOWN`) | público |
| `POST` | `/login` (com a verificação ligada, devolve só a `verificacao` pendente) | público |
| `POST` | `/login/codigo` (confere o código de 6 dígitos e devolve os tokens) | público |
| `POST` | `/login/codigo/reenvio` (troca o código; 429 se pedir cedo demais ou passar do limite de envios) | público |
| `POST` | `/login/renovacao` (troca o refresh token por um novo par de tokens antes de o access vencer; 401 `SESSAO_EXPIRADA` se o refresh venceu ou foi invalidado) | público (refresh token) |
| `POST` | `/senha/recuperacao` (envia por e-mail um código para redefinir a senha) | público |
| `POST` | `/senha/redefinicao` (define a senha nova com o código recebido) | público |
| `POST` | `/primeiro-acesso` (troca a senha provisória pela definitiva) | público |
| `GET` | `/privacidade/aviso` (aviso de privacidade em vigor, com versão, resumo e texto completo, e `aceitoEm` do usuário logado; nulo enquanto não aceitou) | qualquer perfil logado |
| `POST` | `/privacidade/aceite` (grava o aceite da versão em vigor com a data; repetir devolve o mesmo; 400 se a versão enviada não é a em vigor) | qualquer perfil logado |
| `GET` | `/escolas` · `/escolas/{id}` | `SUPER_ADMIN` |
| `POST` | `/escolas` | `SUPER_ADMIN` |
| `PUT` | `/escolas/{id}` | `SUPER_ADMIN` |
| `PATCH` | `/escolas/{id}/ativar` · `/suspender` | `SUPER_ADMIN` |
| `GET` · `POST` | `/escolas/{id}/faturas` (faturas da plataforma da escola; competência única por escola) | `SUPER_ADMIN` |
| `GET` | `/escolas/{id}/faturas/pagina?status&pagina&tamanho&ordenarPor&direcao` (`status`: uma ou mais situações separadas por vírgula, ex.: `PENDENTE,EM_ATRASO` para as em aberto, inclusive a vencida que a rotina diária ainda não marcou; `ordenarPor`: `COMPETENCIA`, padrão decrescente, `VENCIMENTO` ou `VALOR`) | `SUPER_ADMIN` |
| `PATCH` | `/escolas/{id}/faturas/{faturaId}/cancelar` | `SUPER_ADMIN` |
| `GET` | `/escolas/{id}/faturas/{faturaId}/comprovante` | `SUPER_ADMIN` |
| `GET` | `/config-pagamento/faturas` (só as da escola do token) · `/config-pagamento/faturas/pagina` (mesmos parâmetros da do `SUPER_ADMIN`) · `/config-pagamento/faturas/{id}` (uma fatura, com a situação do pagamento: a tela de pagamento consulta só ela enquanto espera o PIX ou o boleto; 404 se é de outra escola) | `MASTER` |
| `GET` | `/auditoria/pagina?usuarioId&de&ate&entidade&operacao&pagina&tamanho&direcao` (o `LOG_AUDITORIA` da escola do token, da mais recente para a mais antiga; `de` e `ate` inclusivos, no fuso da escola; 400 se o período está invertido) | `MASTER` |
| `POST` | `/config-pagamento/faturas/{id}/pagar` (PIX ou boleto na conta-pai do Eduka; 202 enquanto gera) | `MASTER` |
| `GET` | `/config-pagamento/faturas/{id}/comprovante` | `MASTER` |
| `GET` | `/config-pagamento/conta` (conta de recebimento da escola do token; `NAO_INICIADA` antes da ativação; nunca traz a chave nem os dados bancários) | `MASTER` |
| `POST` | `/config-pagamento/conta/ativar` (cria a conta filha no Asaas com o CNPJ da escola; em `NAO_INICIADA`, `ERRO_CRIACAO` ou `VERIFICACAO_PENDENTE`; sem resposta do Asaas fica `VERIFICACAO_PENDENTE` e a próxima ativação procura pelo CNPJ antes de criar; 409 `ATIVACAO_EM_ANDAMENTO` ou `CONTA_JA_CRIADA`) | `MASTER` |
| `POST` | `/config-pagamento/conta/sincronizar` (lê a situação da conta no Asaas; uma rotina faz o mesmo a cada 15 min para as que aguardam aprovação) | `MASTER` |
| `POST` | `/config-pagamento/conta/sandbox/aprovar` (só no perfil `dev`: aprova a conta filha no Sandbox do Asaas; 202; 409 `SANDBOX_INDISPONIVEL` fora do Sandbox) | `MASTER` |
| `POST` | `/cobrancas/{id}/sandbox/confirmar-pagamento` (só no perfil `dev`: simula no Sandbox o pagamento da cobrança emitida, que chega pelo webhook; 202; 409 `SANDBOX_INDISPONIVEL`) | `MASTER`, `FINANCEIRO` |
| `POST` | `/portal/aluno/cobrancas/{id}/sandbox/pagar` (perfis `dev` e `demo`: o aluno paga no Sandbox a própria cobrança depois de gerar o PIX ou o boleto; o backend consulta o Asaas e grava o pagamento sem esperar o webhook; 202; 404 cobrança de outro aluno; 409 `SANDBOX_INDISPONIVEL`) | `ALUNO` |
| `POST` | `/config-pagamento/faturas/{id}/sandbox/pagar` (perfis `dev` e `demo`: o MASTER paga no Sandbox a fatura do Eduka depois de gerar o PIX ou o boleto; o valor cai na conta-pai e o backend grava o pagamento sem esperar o webhook; 202; 404 fatura de outra escola; 409 `COBRANCA_NAO_PAGAVEL` ou `SANDBOX_INDISPONIVEL`) | `MASTER` |
| `GET` | `/usuarios/secretarias` · `/usuarios/secretarias/{id}` | `MASTER` |
| `POST` | `/usuarios/secretarias` | `MASTER` |
| `PUT` | `/usuarios/secretarias/{id}` | `MASTER` |
| `DELETE` | `/usuarios/secretarias/{id}` (inativa) | `MASTER` |
| `PATCH` | `/usuarios/secretarias/{id}/ativar` | `MASTER` |

**Alunos e professores**

| Método | Rota | Perfis autorizados |
|---|---|---|
| `GET` | `/alunos` · `/alunos/{id}` (o professor vê só os alunos das próprias turmas, em `/portal/professor`) | `MASTER`, `SECRETARIA`, `FINANCEIRO` |
| `GET` | `/alunos/pagina?busca&situacao&pagina&tamanho&ordenarPor&direcao` (`busca`: parte do nome ou da matrícula; `situacao`: `MATRICULADO`, `TRANCADO`, `SEM_TURMA` ou `ANONIMIZADO`; `ordenarPor`: `NOME` ou `MATRICULA`; `resumo`: total e quantidade por situação) | `MASTER`, `SECRETARIA`, `FINANCEIRO` |
| `POST` | `/alunos` | `MASTER`, `SECRETARIA` |
| `PUT` | `/alunos/{id}` (responsáveis não mudam; 409 se a matrícula ou o e-mail já estão em uso) | `MASTER`, `SECRETARIA` |
| `POST` | `/alunos/{id}/primeiro-acesso` (reenvia o e-mail) | `MASTER`, `SECRETARIA` |
| `GET` | `/professores` · `/professores/{id}` | `MASTER`, `SECRETARIA` |
| `GET` | `/professores/pagina?nome&ativo&pagina&tamanho&ordenarPor&direcao` (`ordenarPor`: `NOME` ou `DATA_ADMISSAO`; `resumo`: total, ativos e sem vínculo informado) | `MASTER`, `SECRETARIA` |
| `POST` | `/professores` | `MASTER`, `SECRETARIA` |
| `PUT` | `/professores/{id}` | `MASTER`, `SECRETARIA` |
| `PATCH` | `/professores/{id}/inativar` (afastamento: licença etc.) | `MASTER`, `SECRETARIA` |
| `PATCH` | `/professores/{id}/ativar` | `MASTER`, `SECRETARIA` |
| `DELETE` | `/professores/{id}` (saída da escola: exclui; 409 se já tem histórico) | `MASTER`, `SECRETARIA` |
| `POST` | `/professores/{id}/primeiro-acesso` (reenvia o e-mail) | `MASTER`, `SECRETARIA` |

**Estrutura acadêmica, alocação e matrícula**

| Método | Rota | Perfis autorizados |
|---|---|---|
| `GET` | `/academico/secretaria/{periodos-letivos, cursos, disciplinas, turmas}` | `MASTER`, `SECRETARIA`, `FINANCEIRO`, `PROFESSOR` |
| `GET` | `/academico/secretaria/turmas/pagina?periodoLetivoId&cursoId&ativa&busca&pagina&tamanho&ordenarPor&direcao` (`busca`: parte do nome ou do código; `ordenarPor`: `NOME` ou `CODIGO`) | `MASTER`, `SECRETARIA`, `FINANCEIRO`, `PROFESSOR` |
| `POST` | `/academico/secretaria/{periodos-letivos, cursos, disciplinas, turmas}` | `MASTER`, `SECRETARIA` |
| `PUT` | `/academico/secretaria/{...}/{id}` | `MASTER`, `SECRETARIA` |
| `DELETE` | `/academico/secretaria/{...}/{id}` (409 se o registro está em uso) | `MASTER`, `SECRETARIA` |
| `GET` | `/professores/{professorId}/alocacoes` · `/turmas/{turmaId}/alocacoes` | `MASTER`, `SECRETARIA` |
| `POST` | `/professores/{professorId}/alocacoes` (disciplina da grade da turma; 409 se já tem professor) | `MASTER`, `SECRETARIA` |
| `DELETE` | `/professores/{professorId}/alocacoes/{alocacaoId}` (leva junto os horários dessa disciplina na grade semanal da turma, `HORARIO_TURMA` em cascata) | `MASTER`, `SECRETARIA` |
| `GET` | `/turmas/{turmaId}/horario` (grade semanal da turma, de segunda a sábado e por hora, com disciplina e professor) | `MASTER`, `SECRETARIA` |
| `POST` | `/turmas/{turmaId}/horario` (alocação da própria turma, dia e horas; 400 se a alocação é de outra turma ou o início não vem antes do fim; 409 `HORARIO_TURMA_CONFLITANTE` ou `HORARIO_PROFESSOR_CONFLITANTE` se sobrepõe outra aula da turma ou do professor no dia, e aulas que só se encostam não conflitam) | `MASTER`, `SECRETARIA` |
| `PUT` | `/turmas/{turmaId}/horario/{horarioId}` (muda dia e horas; mesmas regras e 409) | `MASTER`, `SECRETARIA` |
| `DELETE` | `/turmas/{turmaId}/horario/{horarioId}` | `MASTER`, `SECRETARIA` |
| `GET` | `/matriculas?turmaId` · `/matriculas/{id}` | `MASTER`, `SECRETARIA`, `FINANCEIRO` |
| `GET` | `/matriculas/pagina?turmaId&alunoId&status&pagina&tamanho&ordenarPor&direcao` (`ordenarPor`: `ALUNO`, pelo nome, ou `DATA_MATRICULA`; o `resumo` conta a turma ou o aluno sem o filtro de `status`: `total`, `porSituacao` e, só na consulta por turma, `paraMatricular`, os alunos nem anonimizados nem inativos ainda sem registro nela) | `MASTER`, `SECRETARIA`, `FINANCEIRO` |
| `POST` | `/matriculas` (409 se a turma está sem vagas ou o aluno já está nela) | `MASTER`, `SECRETARIA` |
| `PATCH` | `/matriculas/{id}` (trancar, reativar, transferir, concluir, cancelar ou editar a observação) | `MASTER`, `SECRETARIA` |

**Financeiro**

| Método | Rota | Perfis autorizados |
|---|---|---|
| `GET` | `/cobrancas?alunoId&status&vencimentoDe&vencimentoAte` · `/cobrancas/{id}` | `MASTER`, `FINANCEIRO` |
| `GET` | `/cobrancas/pagina?alunoId&periodoLetivoId&status&nome&vencimentoDe&vencimentoAte&pagina&tamanho` (paginada pelo vencimento, `tamanho` até 100; `nome` é parte do nome do aluno; `totaisPorStatus` traz quantidade e valor de cada situação com os mesmos filtros, menos o de situação e o `nome`) | `MASTER`, `FINANCEIRO` |
| `POST` | `/cobrancas` (aluno, descrição, valor e vencimento; `tipo` opcional, `OUTRO` por padrão; matrícula e responsável opcionais, mas têm de ser do aluno; sem matrícula, vale a única `ATIVA` do aluno, se houver só uma) | `MASTER`, `FINANCEIRO` |
| `PUT` | `/cobrancas/{id}` (400 se a cobrança já foi paga ou cancelada; 409 `COBRANCA_NAO_EDITAVEL` depois que alguém clicou em Pagar, porque a cobrança já está no Asaas: aí só cancelando e lançando outra; a situação acompanha o novo vencimento) | `MASTER`, `FINANCEIRO` |
| `PATCH` | `/cobrancas/{id}/cancelar` (a cobrança fica no histórico como `CANCELADA`; se já foi emitida, é removida antes no Asaas, fora de transação; 409 `COBRANCA_JA_PAGA` se já foi paga, aqui ou no Asaas, e nesse caso o pagamento achado fica registrado; 409 `PAGAMENTO_EM_PROCESSAMENTO` enquanto o pagamento está sendo gerado) | `MASTER`, `FINANCEIRO` |
| `PATCH` | `/cobrancas/{id}/pagar` (baixa manual, UC12: o pagamento recebido fora do Eduka, com `valorPago`, que pode diferir do valor da cobrança, `dataPagamento`, até hoje no fuso da escola, e `forma`: `DINHEIRO`, `PIX`, `TRANSFERENCIA`, `CARTAO` ou `BOLETO`. Os três ficam na própria `COBRANCA` (V49), e não em `PAGAMENTO_COBRANCA`, que é só do provedor. O dia vira o `PAGA_EM`, por onde o painel e os relatórios contam o recebido: hoje, o momento da baixa; dia passado, a meia-noite dele. Se o aluno já gerou PIX ou boleto, a cobrança é removida antes no Asaas; 400 se já foi paga ou cancelada ou se o dia é futuro; 409 `COBRANCA_JA_PAGA` se o Asaas já recebeu; 409 `PAGAMENTO_EM_PROCESSAMENTO`) | `MASTER`, `FINANCEIRO` |
| `GET` | `/cobrancas/{id}/comprovante` (comprovante do pagamento online montado pelo Eduka: a escola como beneficiária, o pagador com CPF mascarado, valor, data, forma e código da transação; 404 `COMPROVANTE_INDISPONIVEL` enquanto não há pagamento online registrado, inclusive na baixa manual) | `MASTER`, `FINANCEIRO` |
| `GET` | `/despesas?situacao&categoriaId&vencimentoDe&vencimentoAte` · `/despesas/{id}` (ordenado pelo vencimento) | `MASTER`, `FINANCEIRO` |
| `GET` | `/despesas/pagina?situacao&categoriaId&vencimentoDe&vencimentoAte&pagina&tamanho&ordenarPor&direcao` (`situacao` aceita mais de uma: `situacao=A_PAGAR&situacao=PAGA` deixa as canceladas de fora; `ordenarPor`: `VENCIMENTO`, `VALOR` ou `DESCRICAO`; `resumo`: quantidade e soma de cada situação com o período e a categoria, sem o filtro de situação) | `MASTER`, `FINANCEIRO` |
| `POST` | `/despesas` (descrição, categoria, valor e vencimento; `paga: true` lança já como `PAGA`; 404 se a categoria não for da escola) | `MASTER`, `FINANCEIRO` |
| `PUT` | `/despesas/{id}` (substitui descrição, categoria, valor e vencimento; a paga também é editada; 400 se foi cancelada) | `MASTER`, `FINANCEIRO` |
| `PATCH` | `/despesas/{id}` (`situacao`: `A_PAGAR` → `PAGA` ou `CANCELADA`, `PAGA` → `A_PAGAR`; `CANCELADA` é final; 400 se a mudança não é permitida) | `MASTER`, `FINANCEIRO` |
| `GET` | `/categorias-despesa` (pelo nome; a escola sem nenhuma recebe as padrão na primeira consulta) | `MASTER`, `FINANCEIRO` |
| `POST` | `/categorias-despesa` (409 se o nome já existe na escola, sem diferenciar maiúsculas) | `MASTER`, `FINANCEIRO` |
| `POST` | `/webhooks/asaas` (avisos do Asaas; sem JWT, exige o token do webhook no header `Asaas-Access-Token`) | público (token do webhook) |

Webhook do gateway: o aviso é gravado em `EVENTO_PROVEDOR` antes de ser aplicado, e o id do aviso
é único, então o mesmo aviso chegando de novo responde 200 sem efeito. O pagamento confirmado
(`PAYMENT_RECEIVED`/`PAYMENT_CONFIRMED`) grava `PAGAMENTO_COBRANCA` com origem `ONLINE` e marca a
cobrança como `PAGA` na mesma transação, desde que a conta que mandou o aviso seja a conta de
recebimento da escola da cobrança. Um segundo aviso do mesmo pagamento não cria outro registro: só
completa a data de crédito e o valor líquido. Pagamento de cobrança `CANCELADA` a marca como `PAGA`
(o dinheiro entrou) e fica sinalizado na auditoria. A criação confirmada (`PAYMENT_CREATED`) tira de `EMITINDO` a cobrança cuja
resposta de criação se perdeu; a remoção no provedor (`PAYMENT_DELETED`) leva a cobrança em
`EMITINDO` para `FALHA_EMISSAO` e cancela a emitida em aberto. Aviso sem id ou sem tipo responde 400.
Se a aplicação falhar, o aviso fica em `ERRO` para nova tentativa e o webhook continua respondendo 200.
Estorno e contestação feitos no Asaas ficam registrados na auditoria, sem mudar a situação da cobrança; o
estorno também desconta o valor devolvido do recebido (ver Auditoria, abaixo).

Duas rotinas cobrem o que o webhook não resolveu. Rodam sem usuário e chamam o Asaas fora de
transação, pelo `PaymentRoutingService`. Uma falha num item não para os outros. Uma falha geral (o banco
fora do ar, por exemplo) sobe para o agendador do Spring, que a registra no log, e a execução seguinte
tenta de novo. A primeira execução espera um intervalo depois da subida.

| Rotina | Intervalo | O que faz |
|---|---|---|
| `EventoProvedorRotina` (`app.pagamento.eventos.*`) | 5 min | Reaplica os avisos de `EVENTO_PROVEDOR` em `RECEBIDO`, `PROCESSANDO` ou `ERRO` recebidos há mais de 1 min (para não disputar com o webhook), os mais antigos primeiro, até 50 por vez. O aviso é aplicado pelo mesmo caminho do webhook, com a trava do registro, então nunca vale duas vezes. Cada tentativa soma em `TENTATIVAS`; com 10, o aviso fica em `ERRO` para análise manual. |
| `ReconciliacaoRotina` (`app.pagamento.reconciliacao.*`) | 1 min | Procura no Asaas, pela referência, as cobranças (`EDK-B-<id>`, na conta da escola) e faturas (`EDK-A-<id>`, na conta-pai) que estão em `EMITINDO` há mais de 5 min, porque a resposta da criação e o aviso `PAYMENT_CREATED` se perderam. Até 50 de cada por vez. |

A reconciliação grava o mesmo resultado que o aviso gravaria:

| Achado no Asaas | Resultado no Eduka |
|---|---|
| A cobrança, em aberto | `EMITIDA` com o id do Asaas, como no `PAYMENT_CREATED` |
| A cobrança, já paga | `EMITIDA` e `PAGA`, com `PAGAMENTO_COBRANCA` `ONLINE` sem evento, auditoria `CONFIRMAR_PAGAMENTO` e e-mail de confirmação, como no `PAYMENT_RECEIVED` |
| Nada (o Asaas omite as removidas) | `FALHA_EMISSAO`, como no `PAYMENT_DELETED`; o próximo Pagar emite de novo |

Se o aviso chegou antes, a cobrança já saiu de `EMITINDO` e a reconciliação não muda nada. O
pagamento também não duplica, porque `PAGAMENTO_COBRANCA` tem uma linha por cobrança. Se o Asaas
não responder, ou se a conta-pai não estiver configurada, a cobrança continua em `EMITINDO` para a
execução seguinte.

Fatura da plataforma (Fluxo A, `FATURA_PLATAFORMA`): o Super Admin lança a fatura da escola e o MASTER paga com
PIX ou boleto numa cobrança da **conta-pai** do Eduka (referência `EDK-A-<id>`, a escola como pagadora). O aviso
de pagamento com essa referência marca a própria fatura como `PAGA`; aviso de fatura vindo da conta de uma escola
é ignorado. Faturas nunca entram nos painéis da escola.

Situação da cobrança (`StatusCobranca`): `PENDENTE` pode passar para `EM_ATRASO`, `PAGA` ou
`CANCELADA`; `EM_ATRASO` pode voltar para `PENDENTE` (vencimento adiado) ou passar para `PAGA` ou
`CANCELADA`; `PAGA` e `CANCELADA` são finais. Uma rotina diária (`CobrancaAtrasoRotina`, 00:05 de
`America/Sao_Paulo`, cron em `app.cobranca.atraso.cron`) grava `EM_ATRASO` nas pendentes vencidas
de todas as escolas. Até ela rodar, a leitura já mostra a pendente vencida como em atraso.

Auditoria: criar, editar e cancelar uma cobrança gravam uma linha em `LOG_AUDITORIA` com o
usuário e a escola do token, a operação, a entidade (`COBRANCA`), o id do registro e a data/hora
(`AuditoriaService`). O log é gravado na mesma transação da operação: se ela falha, o log não
fica; operação recusada (400, 404) ou só de leitura não gera log. A rotina de atraso não tem autor
e não é auditada.

Despesas (`DESPESA`, `CATEGORIA_DESPESA`, V31): registro interno da escola, sem passar pelo Asaas.
Cada escola tem as próprias categorias; a que ainda não tem nenhuma recebe as padrão (Salários,
Contas, Materiais, Consertos, Limpeza e Outros) na primeira consulta. Situação (`SituacaoDespesa`):
`A_PAGAR` pode passar para `PAGA` ou `CANCELADA`; `PAGA` volta para `A_PAGAR` (pagamento marcado
por engano); `CANCELADA` é final e a despesa continua no histórico. Criar, editar e mudar a situação
gravam em `LOG_AUDITORIA` com a entidade `DESPESA`: pagar é `PAGAR`, voltar para a pagar é
`ESTORNAR` e cancelar é `CANCELAR`.

O que vem do Asaas chega sem usuário e é auditado com `ORIGEM = PROVEDOR`, sem autor e com a escola
do próprio registro (`AuditoriaService.registrarDoProvedor`). Linha de usuário continua exigindo
autor (restrição no banco, V32). O que entra no log (V32, V33 e V34):

| Origem | Entidade | Operação | Quando |
|---|---|---|---|
| Usuário (`MASTER`) | `CONTA_RECEBIMENTO` | `ATIVAR` | pedido de ativação aceito (pedido recusado antes de reservar não gera log) |
| Asaas | `CONTA_RECEBIMENTO` | `ALTERAR_SITUACAO` | a situação da conta mudou, pelo aviso ou pelo Sincronizar (botão ou rotina); a mesma situação de novo não gera log |
| Asaas | `COBRANCA`, `FATURA_PLATAFORMA` | `CONFIRMAR_PAGAMENTO` | pagamento confirmado, pelo aviso ou pelo pagamento achado ao cancelar |
| Asaas | `COBRANCA`, `FATURA_PLATAFORMA` | `PAGO_APOS_CANCELAR` | pagamento de cobrança ou fatura já cancelada, que volta a `PAGA`, para a escola resolver com o pagador |
| Asaas | `COBRANCA`, `FATURA_PLATAFORMA` | `CANCELAR` | removida no Asaas e cancelada pelo aviso |
| Asaas | `COBRANCA`, `FATURA_PLATAFORMA` | `ESTORNAR` | estorno total ou parcial (`PAYMENT_REFUNDED`, `PAYMENT_PARTIALLY_REFUNDED`) |
| Asaas | `COBRANCA`, `FATURA_PLATAFORMA` | `CONTESTAR` | contestação em qualquer etapa (`PAYMENT_CHARGEBACK_REQUESTED`, `PAYMENT_CHARGEBACK_DISPUTE`, `PAYMENT_AWAITING_CHARGEBACK_REVERSAL`) |

A situação da cobrança ou da fatura não muda com estorno ou contestação. Contestação e estorno de fatura da
plataforma **só são auditados**. O estorno de cobrança também registra o valor devolvido (decisão do grupo, 05/11):
uma linha em `ESTORNO_COBRANCA`, com a data do aviso, e a soma em `PAGAMENTO_COBRANCA.VALOR_ESTORNADO`. A cobrança
fica encerrada em `PAGA`; para cobrar de novo, a escola lança outra.

O aviso traz o total já devolvido (`payment.refunds`, só os `DONE`; no `PAYMENT_REFUNDED` sem nenhum, o valor da
cobrança), e o Eduka grava só a diferença para o que já registrou, com o pagamento travado. Assim, aviso repetido, fora
de ordem ou simultâneo não desconta em dobro, e o total nunca passa do valor pago. Se o aviso não diz o valor ou a
cobrança não tem pagamento registrado, o estorno fica só na auditoria. Estorno em andamento ou negado não é estorno e
chega como aviso sem efeito.

O webhook da conta filha assina esses eventos ao ser criado junto com a conta
(`AsaasAdapter.EVENTOS_WEBHOOK`). Conta filha criada antes da inclusão de estorno e contestação, e o
webhook da conta-pai (faturas, configurado à parte), precisam ter os eventos acrescentados no Asaas;
sem isso, esses avisos não chegam.

**Portais e dashboards**

| Método | Rota | Perfis autorizados |
|---|---|---|
| `GET` | `/portal/professor/turmas` (turmas e disciplinas em que dá aula) | `PROFESSOR` |
| `GET` | `/portal/professor/dashboard` (turmas, alunos, próximas avaliações e notas pendentes) | `PROFESSOR` |
| `GET` | `/portal/professor/avaliacoes?turmaId&disciplinaId` · `/portal/professor/avaliacoes/{id}` | `PROFESSOR` (só turma/disciplina alocada a ele) |
| `POST` | `/portal/professor/avaliacoes` (prova, trabalho ou tarefa) | `PROFESSOR` |
| `PUT` | `/portal/professor/avaliacoes/{id}` (400 se o novo valor fica abaixo de uma nota lançada) | `PROFESSOR` |
| `DELETE` | `/portal/professor/avaliacoes/{id}` (409 se já tem nota) | `PROFESSOR` |
| `GET` | `/portal/professor/avaliacoes/{id}/notas` (alunos ativos da turma com a nota) | `PROFESSOR` |
| `PUT` | `/portal/professor/avaliacoes/{id}/notas` (lança em lote; nota nula apaga) | `PROFESSOR` |
| `GET` | `/portal/professor/aulas?turmaId&disciplinaId&pagina&tamanho&direcao` (aulas da disciplina na turma em páginas, da mais recente para a mais antiga, com os totais de presentes e faltas; 404 se não for alocada a ele) · `/portal/professor/aulas/chamada?turmaId&disciplinaId&data` (quem entra na chamada do dia e as aulas já registradas nele; `data` padrão hoje; 400 se futura) · `/portal/professor/aulas/{id}` (a aula com a chamada completa) | `PROFESSOR` (só turma/disciplina alocada a ele) |
| `POST` | `/portal/professor/aulas` (registra data, conteúdo e a chamada presente/falta; 400 se a data é futura, se algum aluno com matrícula ativa na turma, feita até o dia da aula, ficou fora da lista, ou se há aluno sem matrícula ativa ou matriculado depois do dia da aula) | `PROFESSOR` |
| `PUT` | `/portal/professor/aulas/{id}` (corrige conteúdo e chamada, mesmas regras; a data não muda) | `PROFESSOR` |
| `DELETE` | `/portal/professor/aulas/{id}` (exclui a aula e a chamada dela, para desfazer data errada ou registro em duplicidade; 204, ou 404 se for de outro professor ou outra escola) | `PROFESSOR` |
| `GET` | `/portal/aluno/me` (dados do próprio aluno, pelo token) | `ALUNO` |
| `GET` | `/portal/aluno/turmas` (turmas do aluno, com a grade e os professores) | `ALUNO` |
| `GET` | `/portal/aluno/boletim` (notas por turma e disciplina, com os totais de pontos e a frequência: aulas, faltas, presença e alerta acima de 25% de faltas; nula em disciplina sem aula. Tudo vem também por bimestre, calculado pelas datas do período letivo: o período anual tem quatro; o semestral, dois, e o que começa a partir de julho fica com o 3º e o 4º. A tela junta as turmas do mesmo ano num boletim só) | `ALUNO` |
| `GET` | `/portal/aluno/avaliacoes` (agenda de provas, trabalhos e tarefas das turmas ativas) | `ALUNO` |
| `GET` | `/portal/aluno/cobrancas/{id}` (uma cobrança do próprio aluno com `situacaoPagamento`, forma, `pagamento` (valor, data e forma, quando já pago online) e `acoes`: `PAGAR` em aberto, `VER_COMPROVANTE` quando paga com pagamento registrado; 404 se for de outro aluno) | `ALUNO` |
| `GET` | `/portal/aluno/cobrancas/{id}/comprovante` (o mesmo comprovante da gestão, sem nenhuma URL do Asaas; 404 `COMPROVANTE_INDISPONIVEL` antes da confirmação; 404 se for de outro aluno) | `ALUNO` |
| `POST` | `/portal/aluno/cobrancas/{id}/pagar` (`forma` `PIX` ou `BOLETO`; cria ou reaproveita a cobrança na conta filha da escola e devolve QR Code e copia e cola ou linha digitável; trocar a forma altera a mesma cobrança; 202 `PROCESSANDO` se o provedor não respondeu; erros com `codigo`) | `ALUNO` |
| `GET` | `/dashboard/escola` (pessoas, estrutura, ocupação de vagas e aproveitamento) | `MASTER` |
| `GET` | `/dashboard/secretaria` (matrículas por situação, vagas e ocupação por turma) | `MASTER`, `SECRETARIA` |
| `GET` | `/dashboard/financeiro` (recebido no mês, falta receber, alunos em atraso e inadimplência, despesas a pagar, entradas e saídas dos 6 últimos meses, cobranças que vencem na semana, últimos pagamentos e últimas ações do `LOG_AUDITORIA`; serve o Início do financeiro e o do `MASTER`) | `MASTER`, `FINANCEIRO` |
| `GET` | `/relatorios/financeiro?de&ate` (relatório do período, no máximo 24 meses. Pelo dia em que o dinheiro se moveu: recebido sem os estornos do período, estornado, despesas pagas, saldo, formas de pagamento e receitas e despesas por mês. Pelo vencimento, sem as canceladas: despesas lançadas, inadimplência e resumo por curso, tipo e mês) | `MASTER`, `FINANCEIRO` |
| `GET` | `/relatorios/financeiro/exportar?de&ate&conjuntos&separador` (CSV com uma seção para cada conjunto em `conjuntos`: `COBRANCAS`, `PAGAMENTOS`, com os estornos em valor negativo, e `DESPESAS`; `separador` `PONTO_E_VIRGULA`, o padrão, ou `VIRGULA`; o nome do arquivo traz o período) | `MASTER`, `FINANCEIRO` |
| `GET` | `/relatorios/financeiro/planilha?de&ate` (planilha `.xlsx` editável com a identidade da escola: nome, documento e contato no topo de cada aba e o nome dela no arquivo; aba `Resumo` com os números da tela e abas `Cobranças`, `Pagamentos` e `Despesas` com as mesmas linhas do CSV, como tabelas do Excel com filtro, listas suspensas e totais por fórmula) | `MASTER`, `FINANCEIRO` |

Qualquer rota não listada como pública exige `Authorization: Bearer <access token>` e responde
`401` sem ele. Perfil sem permissão recebe `403`.

A autorização tem duas camadas. `RotasPorPerfil`, aplicada no filter chain, define quais perfis
entram em cada módulo pelo prefixo da rota (`/escolas`, `/alunos`, `/cobrancas`...). Módulos que
ainda não têm controller já estão na lista, de modo que o endpoint nasce protegido. Dentro do
módulo, o controller refina por ação com `@PreAuthorize` e as constantes de `Perfis`
(ex.: `/alunos` é lido por três perfis, mas só `MASTER` e `SECRETARIA` cadastram).

O teste `MatrizDeAcessoTest` guarda o contrato: lista cada endpoint com os perfis autorizados e falha se
um endpoint novo não entrar na lista ou se o que o código libera for diferente dela.

---

## 5. Isolamento multi-tenant

O ponto arquitetural mais sensível do sistema. A regra é uma só:

> **A escola do usuário vem do token, nunca de parâmetro da requisição.**

```mermaid
sequenceDiagram
    participant U as Navegador
    participant N as Nginx
    participant F as SecurityFilterChain
    participant C as Controller
    participant S as Service
    participant I as IsolamentoEscola
    participant D as PostgreSQL

    U->>N: GET /api/alunos/{id}<br/>Authorization: Bearer ...
    N->>F: proxy → backend:8080
    F->>F: valida assinatura HS256,<br/>expiração e tipo (access token)
    F->>F: perfil do token → ROLE_*
    F->>C: requisição autenticada
    C->>C: @PreAuthorize(hasAnyRole(...))
    C->>S: buscarPorId(id)
    S->>I: escolaIdAtual()
    I-->>S: escola do token
    S->>D: SELECT ... WHERE id = ? AND escola_id = ?
    alt aluno de outra escola (ou inexistente)
        D-->>S: nenhuma linha
        S-->>U: 404 · problem+json
    else mesma escola
        D-->>S: Aluno + Pessoa (decifrada pelo PessoaCryptoConverter ao carregar)
        S-->>C: AlunoResponse
        C-->>U: 200 · JSON
    end
```

O isolamento tem duas camadas:

1. **Services.** Consultas filtram por `IsolamentoEscola.escolaIdAtual()` em vez de aceitar um
   `escolaId` do cliente. Quando o recurso é carregado por outro caminho,
   `IsolamentoEscola.exigirAcesso(escolaIdDoRecurso)` responde `403` se ele for de outra escola.
2. **Persistência.** Entidades com o campo de escola anotado com `@TenantId` (hoje `Aluno`,
   `Professor`, `AlocacaoProfessor`, `MatriculaTurma`, `Avaliacao`, `Nota`, `Aula` e `Frequencia`)
   recebem `escola_id = <escola do token>` automaticamente do Hibernate em toda consulta, e o
   campo é preenchido sozinho no insert. O tenant vem do `EscolaTenantIdentifierResolver`. Sem
   escola no contexto (login, subida da aplicação, `SUPER_ADMIN`), ele devolve um id que não
   corresponde a nenhuma escola, então as consultas voltam vazias: o isolamento é fechado por
   padrão.

`SUPER_ADMIN` administra a plataforma, não uma instituição: não pertence a nenhuma escola.
Por isso só acessa o cadastro das escolas (`/escolas`, `/planos`) e os usuários vinculados a
elas (`/usuarios`); os módulos de negócio (acadêmico, financeiro, relatórios) o barram com `403`.

**Dados pessoais.** Nome, CPF, data de nascimento, e-mail, telefone e endereço ficam na tabela
`PESSOA`, em colunas `BYTEA` cifradas com AES-256-GCM pela aplicação (`PessoaCryptoConverter` e
`PiiCryptoService`). A chave `PII_ENCRYPTION_KEY` fica só na JVM: o Postgres nunca vê texto puro
nem a chave. Alunos e seus responsáveis apontam para registros de `PESSOA`.

**Perfis de acesso** (`PerfilUsuario`): `SUPER_ADMIN`, `MASTER`, `SECRETARIA`, `FINANCEIRO`,
`PROFESSOR`, `ALUNO`.

---

## 6. Arquitetura do frontend

Organização por **papel de usuário** (`roles/`), e não por tipo de arquivo: cada perfil tem suas
próprias páginas, layouts, componentes e rotas, o que mantém os painéis independentes conforme
novos perfis forem entrando. O que é usado por mais de um perfil fica nas pastas compartilhadas.

```mermaid
flowchart TB
    MAIN["<b>main.tsx</b> → <b>App.tsx</b>"]
    ROUTER["<b>routes/router.tsx</b><br/>createBrowserRouter · react-router"]

    PUB["<b>Telas públicas</b><br/>Home <code>/</code> · Login <code>/login</code> · LoginDev (só dev)<br/>LoginAdmin <code>/login/admin</code> (em super_admin/)"]
    GUARD["<b>RotaProtegida</b><br/>sem sessão → login<br/>outro perfil → área do próprio perfil"]

    subgraph roles["roles/ — um módulo por perfil"]
        SAD["<b>super_admin/</b><br/>escolas · faturas da escola<br/>faturas da plataforma"]
        MAS["<b>master/</b><br/>início · recebimentos · plano e faturas"]
        SEC["<b>secretaria/</b><br/>início · alunos · professores<br/>acadêmico · alocação · matrículas"]
        PROF["<b>professor/</b><br/>início · turmas · avaliações · notas · chamada"]
        ALU["<b>aluno/</b><br/>boletim (com provas e tarefas) · pagamentos · meus dados"]
        FIN["<b>financeiro/</b><br/>início · cobranças · nova cobrança<br/>despesas · relatórios · alunos (consulta)"]
    end

    subgraph shared["Compartilhado"]
        COMP["<b>components/</b><br/>PainelLayout · Modal · ModalCadastro<br/>ModalDetalhes · ConfirmarExclusao<br/>StatCards · Dashboard · Paginacao<br/>Button · campos"]
        HOOKS["<b>hooks/</b><br/>useCarregamento · useDetalhe<br/>usePaginacao · useListaPaginada<br/>useTermoAdiado · usePopoverFlutuante"]
        SRV["<b>services/</b><br/>um service por recurso da API"]
        TYPES["<b>types/</b> · <b>utils/</b> · <b>styles/</b>"]
    end

    API["<b>services/api.ts</b><br/>injeta <code>Bearer</code> do localStorage<br/>traduz erro HTTP → <code>ApiError</code><br/>base: <code>:8080</code> em dev, <code>/api</code> em prod"]

    MAIN --> ROUTER
    ROUTER --> PUB
    ROUTER --> GUARD --> roles
    PUB -->|"authService.autenticar"| SRV
    roles --> COMP
    roles --> HOOKS
    roles --> SRV
    SRV --> API
    API -->|"fetch"| BACK(["API Eduka"])

    style SEC fill:#8250df,stroke:#4c2889,color:#fff
    style PROF fill:#8250df,stroke:#4c2889,color:#fff
    style FIN fill:#8250df,stroke:#4c2889,color:#fff
    style API fill:#ddf4ff,stroke:#1f6feb
```

Toda tela logada usa o mesmo esqueleto: o `PainelLayout` (marca, título, "Ajuda", "Sair" e o menu
flutuante do perfil), o `StatCards` para os números do topo e o `Modal` para todo diálogo de
cadastro, detalhe ou confirmação. Assim os perfis divergem só no conteúdo, não na aparência.

O `apiRequest` centraliza autenticação, headers e tratamento de erro — nenhuma tela chama `fetch`
diretamente. O login da escola passa pela verificação em duas etapas (`POST /login` e depois
`POST /login/codigo` com o código recebido por e-mail) e, na primeira entrada, pela troca da senha
provisória (`POST /primeiro-acesso`). Com os tokens em mãos, o `authService` grava o access token no `localStorage` (chave
`eduka.accessToken`) e leva o usuário para a área do próprio perfil. O id e o perfil do usuário
são sempre lidos das claims do token, e não de um valor salvo à parte; só o login (e-mail) fica
guardado separadamente. O `RotaProtegida` é só conveniência de navegação: quem garante o acesso é o
backend.

A interface usa apenas tema claro, no estilo "liquid glass" do protótipo, com cores, fontes (Nunito
nos títulos, Figtree no texto) e animações definidas como variáveis em `styles/global.css`. Detalhes em
[`Codigo/frontend/README.md`](../../Codigo/frontend/README.md).

---

## 7. Modelo de dados

O detalhamento das entidades e relacionamentos está no **DER**:
[`Artefatos/der/der_multitenant_escola.jpeg`](../der/der_multitenant_escola.jpeg).

O schema é versionado por migrações Flyway, aplicadas na subida do backend
(`spring.jpa.hibernate.ddl-auto=validate` — o Hibernate valida, nunca altera o schema):

| Migração | O que faz |
|---|---|
| `V1__criar_estrutura_perfis.sql` | Estrutura inicial: escolas, usuários e perfis |
| `V2__renomear_empresa_para_escola.sql` | Renomeia o conceito de "empresa" para "escola" |
| `V3__tornar_escola_id_opcional.sql` | Torna `escola_id` opcional para `SUPER_ADMIN` |
| `V4__adiciona_versao_escola.sql` | Coluna de versão (bloqueio otimista em Escola) |
| `V5__criar_alunos.sql` | Tabela de alunos |
| `V6__adiciona_plano_escola.sql` | Plano da escola (`BASICO`, `AVANCADO`, `ENTERPRISE`) |
| `V7__detalha_endereco_e_assinatura_escola.sql` | Endereço em campos, vigência da assinatura, limite de usuários e módulos habilitados (`ESCOLA_MODULO`) |
| `V8__descarta_pessoa_antiga.sql` | Remove a tabela `PESSOA` original, que não cifrava os dados |
| `V9__recria_pessoa_cifrada.sql` | Recria `PESSOA` com os dados pessoais em `BYTEA` cifrado |
| `V10__liga_alunos_a_pessoa.sql` | Aluno passa a apontar para `PESSOA`; responsáveis em `ALUNO_RESPONSAVEL` |
| `V11__criar_professor.sql` | Tabela `PROFESSOR`, ligada a `PESSOA` (dados pessoais cifrados) |
| `V12__acesso_inicial_usuario.sql` | Senha provisória em `USUARIO` (flag + validade) e `PROFESSOR.USUARIO_ID` |
| `V13__adiciona_vinculo_professor.sql` | `PROFESSOR.VINCULO` (regime e carga horária: CLT 40h, horista...) |
| `V14__criar_estrutura_academica.sql` | `periodo_letivo`, `curso`, `disciplina`, `turma` e a grade da turma (`turma_disciplina`) |
| `V15__criar_alocacao_professor.sql` | `ALOCACAO_PROFESSOR`: um professor por disciplina de cada turma |
| `V16__adiciona_usuario_ao_aluno.sql` | `ALUNOS.USUARIO_ID`: login do aluno, criado junto com o cadastro |
| `V17__criar_verificacao_login.sql` | `VERIFICACAO_LOGIN`: código da verificação em duas etapas (só o hash) |
| `V18__criar_matricula_turma.sql` | `MATRICULA_TURMA`: aluno na turma, com situação (ativa, trancada, cancelada, concluída) |
| `V19__criar_avaliacao_e_nota.sql` | `AVALIACAO` (prova, trabalho, tarefa) e `NOTA` de cada aluno |
| `V20__criar_cobranca.sql` | `COBRANCA`: cobrança de um aluno, com matrícula e responsável opcionais, valor, vencimento e situação (pendente, paga, cancelada) |
| `V21__cobranca_em_atraso.sql` | `COBRANCA.STATUS` passa a aceitar `EM_ATRASO`; marca as pendentes já vencidas e cria o índice da rotina diária |
| `V22__criar_log_auditoria.sql` | `LOG_AUDITORIA`: quem criou, editou, cancelou ou estornou cobrança, pagamento ou despesa, com escola, registro afetado e data/hora |
| `V23__criar_responsavel.sql` | `RESPONSAVEL` (legal ou financeiro) dos alunos, separado da `PESSOA` |
| `V24__avisos_de_cobranca.sql` | Baixa manual do pagamento (`PAGA_EM`) e controle do lembrete de vencimento |
| `V25__criar_conta_recebimento_escola.sql` | `CONTA_RECEBIMENTO_ESCOLA`: a conta filha da escola no Asaas, sem guardar dados bancários |
| `V26__integrar_cobranca_ao_provedor.sql` | Situação da cobrança no provedor e os clientes (pagadores) no Asaas |
| `V27__criar_evento_e_pagamento.sql` | `EVENTO_PROVEDOR` (caixa de entrada dos avisos do webhook) e `PAGAMENTO_COBRANCA` |
| `V28__origem_do_pagamento.sql` | Origem do pagamento: `ONLINE` (provedor) ou `MANUAL` |
| `V29__criar_notificacao.sql` | `NOTIFICACAO`: fila de e-mails gravada na transação da operação, com novas tentativas |
| `V30__criar_fatura_plataforma.sql` | `FATURA_PLATAFORMA`: o que a escola paga ao Eduka (Fluxo A) |
| `V31__criar_despesa.sql` | `DESPESA` e `CATEGORIA_DESPESA`, com as categorias padrão de cada escola |
| `V32__auditoria_do_provedor.sql` | Auditoria do que vem do provedor, sem usuário (origem `PROVEDOR`) |
| `V33__auditoria_pago_apos_cancelar.sql` | Sinaliza na auditoria o pagamento que chegou depois do cancelamento |
| `V34__auditoria_conta_e_asaas.sql` | Auditoria da ativação da conta da escola e do que vem do Asaas |
| `V35__criar_aula_e_frequencia.sql` | `AULA` e `FREQUENCIA`: a chamada do professor em cada aula |
| `V36__criar_horario_turma.sql` | `HORARIO_TURMA`: a grade semanal da turma |
| `V37__criar_solicitacao_correcao.sql` | `SOLICITACAO_CORRECAO`: pedido do aluno para a secretaria corrigir os dados dele |
| `V38__rascunho_de_notas.sql` | `NOTAS_PUBLICADAS`: o professor guarda as notas sem publicar |
| `V39__encerrar_periodo_e_abrir_matriculas.sql` | Encerramento do período letivo e abertura de matrículas |
| `V40__tipo_da_cobranca.sql` | `COBRANCA.TIPO`: mensalidade, matrícula, material ou outro; agrupa o resumo por tipo dos relatórios. As cobranças existentes recebem o tipo pelo início da descrição |
| `V41__estorno_de_cobranca.sql` | `ESTORNO_COBRANCA`: uma linha por estorno, com valor e data; `PAGAMENTO_COBRANCA.VALOR_ESTORNADO`: a soma |
| `V42__registra_ultimo_acesso_usuario.sql` | `USUARIO.ULTIMO_ACESSO_EM`: último login concluído, para o uso de cada escola no Painel de Escolas |

---

## 8. Decisões arquiteturais

| # | Decisão | Motivação |
|---|---|---|
| 1 | **Multi-tenant com banco único e isolamento por `escola_id`** | Custo operacional e complexidade de migração muito menores do que um banco por escola; o isolamento é garantido em código por `IsolamentoEscola` e coberto por testes de autorização. |
| 2 | **API stateless com JWT (HS256)** em vez de sessão | Escala horizontalmente sem estado compartilhado; elimina CSRF (sem cookie) e simplifica o deploy. Custo: revogação de token não é imediata. |
| 3 | **`JWT_SECRET` obrigatório, mínimo de 32 bytes** | A aplicação se recusa a subir sem ele. Evita que o sistema entre no ar com chave default conhecida. |
| 4 | **Perfil `prod` sem nenhum valor default** | Variável faltando derruba a subida com `Could not resolve placeholder`, em vez de subir com credencial `changeme`. |
| 5 | **Nginx como ponto único de entrada em produção** | Front e API na mesma origem: CORS deixa de ser necessário e só a porta 80 fica exposta. |
| 6 | **Role de banco restrito (`DB_APP_USER`)** | O backend nunca conecta como superuser do Postgres; o role é criado no bootstrap do container. |
| 7 | **Migrações Flyway + `ddl-auto=validate`** | Schema é versionado e revisável; o Hibernate não altera o banco automaticamente. |
| 8 | **Senhas em BCrypt (custo 12) com prefixo de algoritmo** | O prefixo `{bcrypt}` permite trocar o algoritmo no futuro sem invalidar senhas existentes — hashes antigos são regravados no próximo login. |
| 9 | **Erros em formato único (RFC 9457)** | Todo erro — de filtro de segurança ou de controller — tem o mesmo corpo `{status, title, detail}`; em prod, sem stack trace ou nome de exceção. |
| 10 | **Frontend organizado por papel de usuário** | Cada perfil evolui de forma independente, sem acoplar telas de contextos diferentes. |
| 11 | **Dados pessoais cifrados na aplicação (AES-256-GCM)** | Atende à LGPD mesmo com acesso indevido ao banco ou a um backup: sem a `PII_ENCRYPTION_KEY`, que nunca sai da JVM, os dados pessoais são ilegíveis. Custo: não dá para filtrar por esses campos no SQL. |
| 12 | **Isolamento também no Hibernate (`@TenantId`)** | O filtro por escola deixa de depender de cada service lembrar dele; sem escola no contexto, a consulta volta vazia. |
| 13 | **Autorização por módulo (`RotasPorPerfil`) antes do controller** | Um endpoint novo dentro de um prefixo existente já nasce protegido pelo perfil do módulo. |
| 14 | **Relatórios financeiros contam o dinheiro pelo dia em que ele se moveu** | Saldo e gráfico usam recebido e despesas pagas, como o Início, para os dois não divergirem; as despesas lançadas ficam só no card delas (decisão do grupo, 05/11). |
| 15 | **Estorno não muda a situação da cobrança** | A cobrança estornada fica encerrada em `PAGA` e o valor sai do recebido no período do estorno. Evita reemitir no provedor e funciona igual para estorno parcial; cobrar de novo é uma cobrança nova (decisão do grupo, 05/11). |

---

## 9. Requisitos não funcionais atendidos pela arquitetura

| RNF | Como a arquitetura atende |
|---|---|
| Autenticação | JWT HS256 com verificação em duas etapas por e-mail; rotas protegidas por padrão, só `/health`, `/login`, `/login/codigo`, `/login/codigo/reenvio`, `/login/renovacao`, `/senha/recuperacao`, `/senha/redefinicao`, `/primeiro-acesso` e o webhook `/webhooks/asaas` (que exige o token do webhook) são públicas |
| Autorização por perfil | `@PreAuthorize` sobre `ROLE_*` derivado do claim de perfil |
| Isolamento entre escolas | `IsolamentoEscola` nos services e `@TenantId` no Hibernate; escola vem do token |
| Confidencialidade de senha | BCrypt custo 12; a coluna `senha_hash` nunca recebe texto puro |
| Confidencialidade de dados pessoais | `PESSOA` cifrada com AES-256-GCM pela aplicação; o banco nunca vê a chave |
| Auditoria (RNF05, RF22, RNF17) | Toda escrita da escola grava autor, operação, entidade, registro e data/hora em `LOG_AUDITORIA`, na mesma transação: financeiro, cadastros (alunos, professores, equipe, responsáveis), matrículas, avaliações e notas, estrutura acadêmica (período, curso, disciplina, turma), alocações e horário, aulas e correções da chamada (uma linha por aluno corrigido), categorias de despesa e pedidos de correção. O id numérico de período, curso, disciplina e turma vai no `REGISTRO_ID` como UUID (`AuditoriaService.idNumerico`). O que vem do Asaas entra sem autor, com origem `PROVEDOR` |
| Retenção de dados pessoais (RNF05, LGPD) | Aluno inativo há 5 anos (`app.lgpd.retencao.anos`) é anonimizado pela rotina diária, com as mesmas travas da anonimização manual e com origem `SISTEMA` no `LOG_AUDITORIA`; ver [política de retenção](politica-de-retencao-lgpd.md) |
| Não vazamento de informação | Login inexistente, senha errada e usuário inativo devolvem a mesma mensagem |
| Portabilidade de ambiente | Todo o stack sobe por Docker Compose, em dev e em prod |

---

## 10. Pontos em aberto

* **TLS.** Hoje o Nginx de produção escuta em HTTP (porta 80). Certificado e redirecionamento
  para HTTPS ainda não estão configurados.
* **TLS no banco.** `DB_SSLMODE` está preparado como parâmetro, mas o padrão é `disable`;
  o alvo em produção é `verify-full`.
* **Auditoria de operações novas.** O registro de atividades tem consulta paginada
  (`GET /auditoria/pagina`, só `MASTER`) e tela (`/master/atividades`, IU28). Toda operação
  financeira nova deve chamar `AuditoriaService.registrar` em criar, editar, cancelar e estornar.
* **`@TenantId` nas demais entidades.** As entidades de negócio têm o filtro automático do
  Hibernate: as acadêmicas (`Aluno`, `Responsavel`, `Professor`, `AlocacaoProfessor`, `HorarioTurma`,
  `MatriculaTurma`, `Avaliacao`, `Nota`, `Aula`, `Frequencia`, `SolicitacaoCorrecao`) e as
  financeiras (`Cobranca`, `PagamentoCobranca`, `EstornoCobranca`, `Despesa`, `CategoriaDespesa`,
  `ContaRecebimentoEscola`, `ClienteProvedor`, `EventoProvedor`, `FaturaPlataforma`,
  `Notificacao`, `LogAuditoria`). As tabelas da estrutura
  acadêmica (`PeriodoLetivo`, `Curso`, `Disciplina`, `Turma`) filtram pela escola só nos services;
  as próximas entidades de negócio devem usar `@TenantId`. `Pessoa` é exceção proposital:
  o `SUPER_ADMIN` cria pessoas em nome de outras escolas, o que o filtro não expressa. Por isso
  toda leitura de `Pessoa` passa pelos métodos escopados por escola do `PessoaRepository`
  (`findByIdAndEscolaId`, `findAllByIdInAndEscolaId`), nunca por `findById` puro.
