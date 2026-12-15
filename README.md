# Eduka

Plataforma SaaS de gestão escolar. Uma única instalação atende várias escolas: cada uma tem seus próprios dados, isolados das demais, e cada pessoa entra com um perfil que define o que ela vê e faz no sistema.

O Eduka junta numa só ferramenta o que a escola costuma controlar em planilhas e sistemas separados: o cadastro de alunos e professores, a vida acadêmica das turmas (horários, chamada, avaliações e notas) e o financeiro (cobranças, pagamentos por PIX ou boleto, despesas e relatórios).

🌐 **Aplicação no ar:** https://edukasystem.onrender.com

📄 Requisitos: [`Artefatos/visão-requisitos/`](Artefatos/visão-requisitos/) · 🎬 [Vídeo de apresentação](Divulgacao/Video/) · 📊 [Slides](Divulgacao/Apresentacao/) · 📘 [E-book](Divulgacao/Eduka_e-book.pdf)

## Equipe

**Alunos**

* Ítalo Eduardo Carneiro da Silva
* Guilherme Augusto Martins de Carvalho
* Vinícius Matos Oliveira Rocha
* João Victor Vial Leite Soares
* Gabriel Felício Dias

**Professores responsáveis**

* Ian Guelman
* Rafael Henriques Nogueira Diniz

## O que cada perfil faz

| Perfil | Quem é | O que faz no sistema |
|---|---|---|
| **Super admin** | Equipe do Eduka | Cadastra as escolas e seus usuários e cobra das escolas a fatura mensal da plataforma. Não vê os dados internos de nenhuma escola. |
| **Master** | Diretor(a) da escola | Gerencia a equipe, ativa o recebimento de pagamentos online, paga a fatura do Eduka e acompanha o registro de atividades. |
| **Secretaria** | Secretaria escolar | Cadastra alunos e professores, monta períodos letivos, cursos, disciplinas e turmas, faz matrículas e aloca professores. |
| **Financeiro** | Setor financeiro | Lança cobranças (mensalidades, material, passeios), registra despesas e gera relatórios, exportáveis em CSV ou Excel. |
| **Professor** | Professores | Vê suas turmas e horários, faz a chamada e lança avaliações e notas. |
| **Aluno** | Alunos | Consulta boletim e frequência e paga suas cobranças por PIX ou boleto. |

Os pagamentos passam pelo [Asaas](https://www.asaas.com/) (ambiente Sandbox): cada escola tem sua conta de recebimento, e a baixa da cobrança é automática quando o Asaas confirma o pagamento.

**Segurança.** O login usa senha com verificação em duas etapas (código por e-mail). A escola do usuário vem sempre do token, nunca da requisição, então uma escola não consegue ler dados de outra. Nome, CPF, nascimento, contato e endereço das pessoas são cifrados (AES-256-GCM) antes de chegar ao banco, e as senhas são guardadas só como hash BCrypt.

## Tecnologias

* **Backend:** Java 21, Spring Boot 4, Spring Security (JWT), Spring Data JPA, Flyway
* **Frontend:** React 19, TypeScript, Vite, React Router
* **Banco:** PostgreSQL 16
* **Testes:** JUnit, Mockito e Testcontainers no backend; Vitest e Testing Library no frontend
* **Infraestrutura:** Docker Compose

## Estrutura do repositório

```
Artefatos/   documentação: requisitos, casos de uso, arquitetura e DER
Divulgacao/  vídeo, slides e e-book da apresentação final
Codigo/
  backend/   API REST em Spring Boot
  frontend/  aplicação React, organizada por perfil em src/roles/
  postgres/  scripts de inicialização e dados de exemplo do banco
  docker-compose.yml
```

## Como rodar localmente

### Com Docker (recomendado)

Com Docker não é preciso instalar Java, Maven nem Node: tudo é compilado dentro dos containers.

**Pré-requisitos**

* [Git](https://git-scm.com/downloads)
* Docker com Compose v2 (comando `docker compose`, com espaço): [Docker Desktop](https://www.docker.com/products/docker-desktop/) no Windows e macOS, ou Docker Engine com `docker-compose-plugin` no Linux. Confira com `docker compose version`.
* Portas livres: `5173` (frontend), `8080` (backend), `5432` (Postgres) e `5050` (pgAdmin)

**Passo a passo**

1. Clone o repositório:

   ```bash
   git clone https://github.com/ICEI-PUC-Minas-PMGES-TI/pmg-es-2026-2-ti3-9577100-eduka.git
   cd pmg-es-2026-2-ti3-9577100-eduka
   ```

2. Crie o `.env` a partir do exemplo (no PowerShell: `Copy-Item .env.example .env`):

   ```bash
   cp .env.example .env
   ```

   Os valores do exemplo já funcionam para rodar localmente.

3. Suba tudo, a partir da raiz do repositório:

   ```bash
   docker compose -f Codigo/docker-compose.yml --env-file .env up --build
   ```

   A primeira subida leva alguns minutos. O sistema está pronto quando o backend escreve `Started BackendApplication` no log.

4. Abra http://localhost:5173/login e entre com a diretora da escola de exemplo: `helena.duarte@mock.eduka.com.br`, senha `Eduka-mock123`.

   Depois da senha, o sistema pede um código de 6 dígitos. Localmente nenhum e-mail é enviado: o código aparece no log do backend.

   ```bash
   docker compose -f Codigo/docker-compose.yml --env-file .env logs backend | grep "Codigo de verificacao"
   ```

   > **Dica:** para pular o código e entrar em qualquer conta com um clique em http://localhost:5173/login/dev, coloque `LOGIN_VERIFICACAO_HABILITADA=false` no `.env` e reinicie o backend com `docker compose -f Codigo/docker-compose.yml --env-file .env up -d backend`.

**Comandos úteis**

| Para | Comando |
|---|---|
| Rodar em segundo plano | acrescente `-d` ao `up` |
| Ver o log do backend | `docker compose -f Codigo/docker-compose.yml --env-file .env logs -f backend` |
| Aplicar uma mudança de código | `docker compose -f Codigo/docker-compose.yml --env-file .env up -d --build backend` (ou `frontend`) |
| Parar | `docker compose -f Codigo/docker-compose.yml --env-file .env down` |
| Parar e apagar o banco (recomeçar do zero) | `docker compose -f Codigo/docker-compose.yml --env-file .env down -v` |

### Endereços

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:5173 (escolas em `/login`, super admin em `/login/admin`) |
| Backend | http://localhost:8080/health |
| Documentação da API (Swagger) | http://localhost:8080/swagger-ui.html |
| pgAdmin | http://localhost:5050 (login `PGADMIN_EMAIL` / `PGADMIN_PASSWORD` do `.env`; o servidor do Eduka já vem cadastrado e pede a senha `POSTGRES_PASSWORD`) |
| Postgres | `localhost:5432` (credenciais do `.env`) |

No Swagger, para testar uma rota protegida, faça o login por `POST /login` e `POST /login/codigo`, copie o `accessToken` e cole no botão **Authorize**.

### Contas de teste

O banco já sobe com dados de exemplo. O principal é o **Colégio Ipê Amarelo**, uma escola fictícia com cerca de um ano de uso: 50 alunos com responsáveis, 8 professores, 5 turmas ativas e dois semestres anteriores encerrados, grade de horários, chamadas, avaliações com notas, mensalidades pagas, atrasadas e em aberto, despesas e faturas do Eduka. As datas acompanham o dia em que o banco foi criado.

| Perfil | Login | Senha |
|---|---|---|
| Master (diretora) | `helena.duarte@mock.eduka.com.br` | `Eduka-mock123` |
| Secretaria | `patricia.andrade@mock.eduka.com.br` | `Eduka-mock123` |
| Financeiro | `marcos.teixeira@mock.eduka.com.br` | `Eduka-mock123` |
| Professora (Matemática) | `ana.ribeiro@mock.eduka.com.br` | `Eduka-mock123` |
| Alunos | `nome.sobrenome@mock.eduka.com.br` (lista em `/alunos`) | `Eduka-mock123` |
| Super admin | `admin@eduka.com.br` | `Eduka-admin123` |

Os outros professores são `carlos.moreira` (Português), `juliana.pereira` (Ciências e Biologia), `fernando.rocha` (Física e Química), `luciana.santos` (História), `ricardo.cardoso` (Geografia), `beatriz.lima` (Inglês) e `thiago.mendes` (Educação Física), todos `@mock.eduka.com.br`.

Também existe a **Escola Dev**, mais simples, com um usuário de cada perfil (`master`, `secretaria`, `financeiro`, `professor` e `aluno`, todos `@dev.eduka.com.br`, senha `Eduka-dev123`).

<details>
<summary>Dados para testar "Ativar recebimentos" (master)</summary>

A conta de recebimento do Colégio Ipê Amarelo começa desativada. Estes dados passam na validação do formulário: razão social `Colégio Ipê Amarelo Ltda`, e-mail `financeiro@mock.eduka.com.br`, celular `(31) 98876-4500`, empresa limitada, faturamento mensal `85000`, endereço `Rua dos Timbiras`, `1560`, `Funcionários`, CEP `30140-061`, banco `001`, agência `1234`, conta `56789`, dígito `0`, conta corrente.

</details>

Os dados de exemplo são criados uma vez só, quando o banco está vazio. Para não criá-los, use `MOCK_DATA=false` no `.env`; para recriá-los, apague o banco com `down -v` e suba de novo.

### Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `port is already allocated` / `address already in use` | Outro programa usa a porta. Pare-o ou, para o Postgres e o pgAdmin, troque `POSTGRES_PORT` e `PGADMIN_PORT` no `.env`. |
| Avisos `The "POSTGRES_DB" variable is not set` | O comando foi rodado sem `--env-file .env` ou fora da raiz do repositório. |
| Backend encerra com erro em `PII_ENCRYPTION_KEY` ou `JWT_SECRET` | A chave do `.env` foi alterada para um valor inválido. Volte para a do `.env.example`. |
| pgAdmin não abre logo depois do `up` | Ele leva cerca de meio minuto para iniciar. Espere e recarregue. |
| A escola de exemplo não aparece ou está com dados antigos | Recrie o banco: `down -v` e suba de novo. |

### Sem Docker

Precisa de Java 21, Node 20+ e um Postgres em `localhost:5432`. O jeito mais simples é subir só o banco pelo Docker:

```bash
docker compose -f Codigo/docker-compose.yml --env-file .env up postgres
```

Com as variáveis do `.env` carregadas no ambiente, rode o backend a partir de `Codigo/backend/`:

```bash
./mvnw spring-boot:run
```

E o frontend a partir de `Codigo/frontend/`:

```bash
npm install
npm run dev
```

## Testes

Backend, a partir de `Codigo/backend/`:

```bash
./mvnw test
```

Os testes de integração rodam contra um Postgres de verdade, criado pelo Testcontainers num container descartável: basta o Docker estar ligado. Sem Docker, eles são pulados e os demais rodam normalmente.

Frontend, a partir de `Codigo/frontend/`:

```bash
npm test
```
