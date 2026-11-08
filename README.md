# OrtoBase · Gestão de clínicas odontológicas

**Agenda clínica, prontuário eletrônico com odontograma e operação multi-tenant em uma plataforma SaaS.**

O OrtoBase organiza a rotina de clínicas e consultórios odontológicos. Conecta o trabalho da recepção e do dentista — agendamento, evolução clínica por face dentária, anamnese, planos de tratamento e controle financeiro — à jornada do paciente, que confirma consultas e assina documentos pelo celular, e à administração central das clínicas assinantes.

[Produto](#o-produto) · [Minha contribuição](#minha-contribuição-e-uso-de-ia) · [Arquitetura](#arquitetura) · [Execução local](#executar-localmente) · [Demonstração](#roteiro-de-demonstração) · [Documentação](#documentação)

![Controle de acesso e perfis da plataforma](controledeacesso.png)

*Registro da estrutura de perfis e permissões previsto para a operação da plataforma.*

## O problema

Na rotina de um consultório odontológico, o atendimento depende de informações que costumam ficar separadas: a disponibilidade na agenda do dentista, o histórico clínico do paciente, as condições registradas em cada dente, os orçamentos aprovados e a situação dos pagamentos. Quando esses registros não conversam entre si, a recepção e o profissional perdem rastreabilidade entre o que foi planejado, o que foi executado em cadeira e o que foi recebido.

O OrtoBase reúne esses fluxos em um único ambiente e estrutura a operação no modelo SaaS: cada clínica (*tenant*) mantém seus pacientes, profissionais, prontuários e lançamentos isolados, enquanto a administração central gerencia planos, períodos de avaliação (*trial*), status de assinatura e auditoria.

## O produto

| Experiência | Recursos presentes no projeto |
| --- | --- |
| **Jornada pública e paciente** | Cadastro de clínica, confirmação pública de agendamento, recuperação de senha e assinatura manuscrita pelo celular |
| **Painel da clínica** | Dashboard, agenda interativa, pacientes, dentistas, prontuário eletrônico (anamnese, odontograma, planos de tratamento e anexos), catálogo de procedimentos, financeiro, usuários e auditoria |
| **Super Admin** | Indicadores globais da plataforma, gestão de clínicas (*tenants*), controle de planos e vencimentos, usuários globais e trilha de auditoria |

### Fluxos principais

- **Agenda e atendimento:** marcação e acompanhamento de consultas por dentista (`SCHEDULED`, `CONFIRMED`, `COMPLETED`, `CANCELED`, `NO_SHOW`), duração, observações e vínculo com procedimentos.
- **Prontuário eletrônico (EHR):** ficha de anamnese, planos de tratamento com itens e descontos, anexos clínicos (exames e PDFs) e odontograma interativo por dente e face (`V`, `L`, `P`, `M`, `D`, `O`, `I`, `ALL`).
- **Assinatura digital no celular:** geração de link e QR Code para que o paciente assine a anamnese ou o plano de tratamento diretamente na tela do smartphone, gravando imagem e carimbo de data/hora no prontuário.
- **Financeiro:** registro de pagamentos vinculados às consultas (`PIX`, `CREDIT_CARD`, `DEBIT_CARD`, `CASH`), controle de parcelamento, descontos e estornos (`PENDING`, `PAID`, `REFUNDED`).
- **Acesso, planos e rastreabilidade:** separação por papéis (`SUPER_ADMIN`, `ADMIN`, `DENTIST`, `RECEPTIONIST`), bloqueio temporário após tentativas inválidas de login, suspensão de conta inadimplente e logs de auditoria.

## Decisões de engenharia

| Desafio | Abordagem | Evidência no código |
| --- | --- | --- |
| Isolar dados entre clínicas no modelo SaaS | Vinculação das entidades operacionais e clínicas ao `tenantId` com restrições compostas no banco (como unicidade de CPF por clínica) | [Esquema Prisma](backend/prisma/schema.prisma) e [controller de tenants](backend/src/controllers/tenantController.ts) |
| Evitar estados conflitantes no odontograma | Restrição única por paciente, número do dente e face (`@@unique([patientId, toothNumber, face])`) aliada a legendas customizáveis por clínica | [Controller de prontuário](backend/src/controllers/ehrController.ts) e [componente do odontograma](frontend/src/components/ehr/OdontogramTab.tsx) |
| Coletar assinatura do paciente sem hardware dedicado | Modal com QR Code no desktop e rota pública para desenho em canvas no celular, persistindo a assinatura na anamnese ou no plano de tratamento | [Modal de assinatura](frontend/src/components/ehr/SignatureModal.tsx) e [tela mobile](frontend/src/pages/MobileSign.tsx) |
| Controlar acesso por função e situação da assinatura | Middleware de autenticação JWT, validação de perfil, bloqueio por tentativas de login e redirecionamento para tela de conta suspensa | [Middleware de autenticação](backend/src/middlewares/authMiddleware.ts) e [controller de autenticação](backend/src/controllers/authController.ts) |
| Relacionar agenda, procedimentos e caixa | Consultas conectadas aos procedimentos clínicos e aos lançamentos financeiros, permitindo acompanhar produção e recebimentos | [Controller de consultas](backend/src/controllers/appointmentController.ts) e [controller financeiro](backend/src/controllers/financeController.ts) |
| Rastrear operações administrativas e clínicas | Registro de eventos em tabela de auditoria com consulta dedicada no painel da clínica e no Super Admin | [Controller de auditoria](backend/src/controllers/auditController.ts) e [administração global](backend/src/controllers/superAdminController.ts) |

Esses pontos permitem percorrer situações concretas da operação: um paciente com CPF já cadastrado em outra clínica, a atualização de uma face específica no odontograma, a assinatura remota de um orçamento ou o bloqueio de uma clínica com assinatura vencida.

## Minha contribuição e uso de IA

No OrtoBase, utilizei IA como apoio para estruturar um sistema SaaS odontológico cobrindo desde a recepção até o prontuário clínico e a administração de múltiplos clientes. Meu trabalho concentrou-se em definir o modelo de domínio, validar as regras de negócio de cada perfil de usuário e integrar os fluxos entre interface e API.

- **Construção:** decompor o domínio odontológico em módulos (agenda, prontuário, odontograma, orçamentos, financeiro e administração SaaS), usando IA para acelerar a escrita de componentes, rotas e esquemas de dados.
- **Decisões:** definir como representar o estado clínico por dente/face, como isolar os dados de cada clínica pelo `tenantId` e como viabilizar a assinatura de termos pelo celular sem depender de leitores externos.
- **Validação:** revisar fluxos de autenticação, permissões entre recepção, dentista e administrador, persistência de arquivos e consistência entre agendamentos e lançamentos financeiros.

Um exemplo prático é o prontuário eletrônico: não basta anexar um texto livre ao paciente; o dentista precisa marcar condições por face dentária, montar um plano de tratamento com valores por item e colher a assinatura do paciente antes da execução.

## Arquitetura

```mermaid
flowchart LR
    Clinica[Recepção, Dentista e Admin] --> Painel[Frontend React + TypeScript]
    SuperAdmin[Super Admin] --> Painel
    Paciente[Paciente no celular] --> Painel
    Painel --> API[API Node.js + Express + TypeScript]
    API --> Prisma[Prisma ORM]
    Prisma --> Banco[(PostgreSQL)]
    API --> Arquivos[(Uploads de exames e assinaturas)]
    API --> Swagger[Documentação Swagger /api-docs]
```

O backend concentra autenticação, controle de acesso por clínica, regras de agendamento, prontuário, faturamento e administração global. O frontend em React reúne os layouts da clínica, a visão de Super Admin e as páginas públicas de confirmação e assinatura.

**Persistência:** o projeto utiliza PostgreSQL gerenciado via Prisma ORM, enquanto documentos anexados (PDFs e imagens) e assinaturas colhidas em canvas são armazenados no diretório `backend/uploads`. Em ambiente de implantação, tanto o banco quanto o volume de uploads exigem armazenamento persistente e rotina de backup.

| Camada | Tecnologias |
| --- | --- |
| Interface | React 19, TypeScript, Vite, Chakra UI, FullCalendar, Recharts, Framer Motion, QRCode e Signature Canvas |
| API | Node.js, Express 5 e TypeScript |
| Dados | PostgreSQL e Prisma ORM |
| Segurança e arquivos | JWT, bcrypt, Helmet, express-rate-limit, CORS, Multer e validação de CPF |
| Documentação da API | Swagger (`swagger-jsdoc` e `swagger-ui-express`) |
| Contêineres | Docker, Docker Compose e Nginx |

```text
backend/
  prisma/
    schema.prisma        Modelagem multi-tenant, clínica e financeira
    migrations/          Histórico de migrações SQL
  src/
    controllers/         Regras de negócio de agenda, EHR, financeiro e SaaS
    middlewares/         Autenticação JWT, upload (Multer) e tratamento de erros
    routes/              Rotas da API REST
    utils/               Validação de CPF e erros padronizados
    swagger.ts           Configuração da documentação OpenAPI
  uploads/               Anexos clínicos e imagens de assinaturas
frontend/
  src/
    components/ehr/      Odontograma, anamnese, planos de tratamento, anexos e modal de assinatura
    layouts/             Layouts do painel da clínica e do Super Admin
    pages/               Agenda, dashboard, pacientes, dentistas, procedimentos, financeiro e auditoria
    pages/public/        Confirmação de consulta, cadastro, recuperação de senha e conta suspensa
    pages/super-admin/   Gestão global de clínicas, planos, usuários e auditoria
    utils/               Cliente HTTP, máscaras e validadores
```

## Executar localmente

### 1. Instalar as dependências

Utilize Node.js 20+ e uma instância do PostgreSQL ativa. Os comandos abaixo partem da raiz do repositório.

```bash
git clone https://github.com/Felipecoder07/ortobase-saas.git
cd ortobase-saas
npm install --prefix backend
npm install --prefix frontend
```

### 2. Configurar o ambiente do backend

Crie o arquivo `backend/.env` informando a conexão com o banco PostgreSQL e as chaves de autenticação:

```dotenv
PORT=3000
DATABASE_URL="postgresql://usuario:senha@localhost:5432/ortobase?schema=public"
JWT_SECRET="SUBSTITUA_POR_UMA_CHAVE_SECRETA_FORTE"
SUPER_ADMIN_EMAIL="superadmin@ortobase.com"
SUPER_ADMIN_PASSWORD="SUBSTITUA_POR_UMA_SENHA_EXCLUSIVA"
```

Gere o cliente do Prisma e aplique as migrações no banco:

```bash
cd backend
npx prisma generate
npx prisma migrate deploy
```

### 3. Iniciar as aplicações

Em dois terminais separados:

```bash
# Terminal 1 — Backend
cd backend
npm run dev
```

```bash
# Terminal 2 — Frontend
cd frontend
npm run dev
```

| Serviço | Endereço local padrão |
| --- | --- |
| Aplicação web (Clínica e Super Admin) | http://localhost:5173 |
| API | http://localhost:3000 |
| Documentação Swagger | http://localhost:3000/api-docs |

Ao iniciar, o servidor verifica e cria automaticamente o usuário `SUPER_ADMIN` inicial caso ainda não exista na base. Para popular dados de demonstração, utilize os scripts de *seed* em `backend/` (`seed.ts` e `seedData.ts`).

### Alternativa com Docker Compose

O repositório inclui `docker-compose.yml` para subir o backend e o frontend (servido via Nginx):

```bash
docker compose up --build
```

## Roteiro de demonstração

Uma apresentação objetiva do sistema pode seguir cinco etapas:

1. **Multi-tenancy e Super Admin:** acessar o painel de Super Admin (`/super-admin`), demonstrar o controle de clínicas cadastradas, planos (`FREE`, `PRO`, `ENTERPRISE`) e logs globais.
2. **Recepção e agenda:** entrar com perfil da clínica, abrir o calendário no FullCalendar, agendar uma consulta vinculando paciente, dentista e procedimento, e mostrar a página pública de confirmação.
3. **Prontuário e odontograma:** abrir o perfil do paciente, registrar condições nas faces dos dentes no odontograma visual e preencher a anamnese.
4. **Orçamento e assinatura no celular:** criar um plano de tratamento, abrir o modal de assinatura com QR Code e assinar na tela mobile (`/mobile-sign/...`), exibindo o documento assinado no prontuário.
5. **Financeiro e auditoria:** registrar o pagamento da consulta no módulo financeiro e conferir o histórico das ações na tela de auditoria.

## Estado e próximos passos

O repositório reúne a aplicação web completa (painel da clínica, prontuário eletrônico e Super Admin), a API REST documentada via Swagger e o planejamento modular de evolução do produto.

Os próximos passos previstos no roteiro do projeto incluem a integração direta com o bot de atendimento via WhatsApp documentado nos artefatos do repositório, o armazenamento de anexos em nuvem (S3/R2) e a ampliação da suíte de testes automatizados para os fluxos financeiros e clínicos.

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [Módulos de produção](modulos_producao.md) | Escopo funcional por etapas (M1 a M9), regras de negócio e critérios de aceite |
| [Especificação complementar](doc.md) | Detalhamento técnico e fluxos operacionais da plataforma |
| [Evolução da agenda](changelog_agenda.md) | Registro das alterações e comportamentos implementados na agenda |
| [Documentação do Bot Odontológico](Documentacao_Bot_Clinica_Odontologica.pdf) | Requisitos e fluxos de triagem e atendimento automatizado |

---

Projeto do [Felipe · Felipecoder07](https://github.com/Felipecoder07).
