# Escola de Surf — App de marcação de aulas (OutSystems)

Aplicação de gestão e marcação de aulas para uma escola de surf fictícia, desenvolvida em **OutSystems** para consolidar modelo de dados, lógica de negócio, roles e integrações.

> **Estado:** em desenvolvimento — Fase 1 (back-office) concluída; Fase 2 (reservas) em curso. Ver [O que já está feito](#o-que-já-está-feito) e [Roadmap](#roadmap).
> Projeto irmão: site de reservas para o mesmo domínio em React + TypeScript + Supabase.

**Plataforma:** OutSystems 11 (O11) — Service Studio / Service Center
**Arquitetura atual:** um só módulo Reactive Web, `SurfSchool`, com entities, lógica e UI.
**Arquitetura planeada (Fase 6):** módulos por camada — `SurfSchool_Core` (entities e lógica), `SurfSchool_IS` (integrações REST), `SurfSchool` (UI).

---

## O que já está feito

- **Modelo de dados completo** — 5 entities e 3 static entities (ver abaixo).
- **Back-office (Admin):** ecrãs de lista e detalhe para tipos de aula (`LessonTypes` / `LessonTypeDetail`), instrutores (`Instructors` / `InstructorDetail`) e sessões (`Sessions` / `SessionDetail`).
- **Server Action `SessionCreateOrUpdate`:** não deixa gravar sessões com data no passado (lança exceção com mensagem) e atribui o estado inicial às sessões novas.

- **Página inicial (Home)** — ecrã por defeito com três contadores (sessões hoje, próximos 7 dias, instrutores ativos) em cartões, a lista das 5 próximas sessões (Aggregate com joins a `LessonType` e `Instructor`, ordenado por data, Max Records 5) com link para o detalhe e "Ver todas".
- **Lista de sessões** — ordenada por data, com filtros opcionais por instrutor (dropdown) e "a partir de" uma data, combinados, e paginação no servidor (Max Records + Start Index; volta à página 1 quando os filtros mudam).

- **Regras de capacidade (no servidor, `SessionCreateOrUpdate`)** — a capacidade de uma sessão tem de ser pelo menos 1 e não pode passar a capacidade máxima do tipo de aula (`LessonType.MaxCapacity`); proteção para tipo de aula inexistente (`GetLessonTypeById.List.Empty`). Cada violação lança uma `BusinessException` com mensagem própria.
- **Detalhe da sessão** — tipos de aula ordenados por nível (join a `LessonLevel`, ordenação por `LessonLevel.Order`) e capacidade pré-preenchida ao escolher o tipo (`ListIndexOf` + verificação do -1).
- **Apagar sessão (Server Action `SessionDelete`)** — só apaga sessões futuras e sem reservas. Por ordem: sessão inexistente → sessão que já aconteceu → sessão com reservas; cada caso lança uma `BusinessException` com mensagem própria. O botão Apagar (só visível em sessões já gravadas) trata a exceção com um Exception Handler e mostra a mensagem ao utilizador.
- **Cálculo do preço (Server Action `CalculatePrice`)** — recebe o tipo de aula, o número de pessoas, o número de crianças (menores de 12 anos no dia da aula) e se há aluguer de prancha; vai buscar o preço à base de dados (nunca o recebe do ecrã). Valida os inputs antes de consultar a base de dados. Testada com seis casos (quatro cálculos e dois erros) num ecrã de teste (`TestCalculatePrice`).
- **Alunos** — ecrãs `Students` / `StudentDetail` (gerados a partir da entity), lista com o nível do aluno; três alunos de teste, um de cada nível, ligados a utilizadores existentes.
- **Reservas (Server Action `Booking_Create`, construída, por testar)** — por ordem: sessão inexistente → sessão não agendada (só `Agendada` é aceite) → sessão já começada → aluno inexistente → nível do aluno abaixo do da aula → aluno já com reserva ativa (Confirmada ou em lista de espera) nesta sessão → lugares insuficientes (soma das pessoas das reservas confirmadas + nova reserva > capacidade; a mensagem indica os lugares livres) → preço calculado com o `CalculatePrice` → `CreateBooking` (Confirmada, `CreatedOn`, `TotalPrice`) → devolve o `BookingId`. Valida tudo antes de gravar; se algo falhar, a transação é desfeita (rollback).

Interface toda em português (menu, ecrãs, títulos, níveis). A regra "sem datas no passado" aplica-se só a sessões novas, para permitir corrigir sessões que já aconteceram.

---

## Funcionalidades (objetivo final)

| Role | O que vai poder fazer |
|---|---|
| **Aluno** | Ver sessões disponíveis, filtrar por data e nível, reservar, cancelar e consultar as suas reservas |
| **Instrutor** | Ver as suas sessões do dia/semana e marcar presenças |
| **Admin** | Gerir tipos de aula, instrutores e sessões; consultar ocupação e receita |

Neste momento só existe a parte de gestão do Admin (Fase 1). Roles e áreas do aluno e do instrutor chegam na Fase 3.

---

## Modelo de dados

```mermaid
erDiagram
    LessonLevel ||--o{ LessonType : "nível"
    LessonLevel ||--o{ Student : "nível"
    LessonType ||--o{ Session : "tipo"
    Instructor ||--o{ Session : "dá"
    SessionStatus ||--o{ Session : "estado"
    Session ||--o{ Booking : "tem"
    Student ||--o{ Booking : "faz"
    BookingStatus ||--o{ Booking : "estado"

    LessonType {
        id LessonLevelId FK
        text Name
        text Description
        int DurationMinutes
        currency PricePerPerson
        int MaxCapacity
        bool IsActive
    }
    Instructor {
        text Name
        email Email
        phone Phone
        id UserId FK
        bool IsActive
    }
    Student {
        id UserId FK
        id LessonLevelId FK
        text Name
        phone Phone
        date BirthDate
    }
    Session {
        id LessonTypeId FK
        id InstructorId FK
        id SessionStatusId FK
        datetime StartDateTime
        int Capacity
        text Notes
    }
    Booking {
        id SessionId FK
        id StudentId FK
        id BookingStatusId FK
        int NumPeople
        int NumChildren
        bool BoardRental
        currency TotalPrice
        datetime CreatedOn
        datetime CancelledOn
        bool Attended
    }
```

**Static Entities:** `LessonLevel` (Iniciação, Intermédio, Avançado — com atributo `Order` para comparar níveis), `SessionStatus` (Agendada, Cancelada, Concluída), `BookingStatus` (Confirmada, Cancelada, ListaEspera).

### Decisões de modelação

- **`IsActive` em vez de apagar** — instrutores e tipos de aula inativos deixam de aparecer para novas marcações, mas o histórico de sessões e reservas mantém-se íntegro.
- **`TotalPrice` guardado na reserva** — o preço fica fixado no momento da marcação; alterações futuras de preço não mudam reservas já feitas nem os relatórios de receita.
- **Delete Rules: Protect** em `Booking.SessionId`, `Session.InstructorId` e `Session.LessonTypeId`. São dados com histórico e dinheiro associado: com Delete, apagar uma sessão apagava as reservas (e a receita); com Ignore, ficavam reservas órfãs. Em vez de apagar, instrutores e tipos de aula desativam-se e sessões com reservas cancelam-se. O Protect é a rede de segurança na base de dados; a `SessionDelete` verifica antes, para dar uma mensagem clara em vez de um erro técnico.
- **Sessões passadas não se apagam** — mesmo sem reservas, contam para o histórico de ocupação (lugares oferecidos vs. ocupados).
- **Desconto de criança por número de crianças (`Booking.NumChildren`)** — uma reserva pode ser para um grupo misto (por exemplo, uma festa de aniversário), por isso o cliente indica quantos participantes têm menos de 12 anos no dia da aula. A idade é declarada, não calculada; registar cada participante (nome e data de nascimento) fica como possível evolução. Pacotes de aniversário resolvem-se criando um tipo de aula com preço próprio, sem código.
- **Preço numa ação separada** — o mesmo `CalculatePrice` serve para mostrar o preço no ecrã antes de confirmar e para gravar o `TotalPrice` na reserva (uma só fórmula), e pode ser testado sem criar reservas.

---

## Regras de negócio (planeado — Fase 2)

A lógica de reservas vai ficar em Server Actions (`Booking_Create`, `Booking_Cancel`). As violações de regra vão lançar uma **User Exception** com mensagem clara, tratada no ecrã, sem gravar nada.

1. **Capacidade** — a soma de pessoas das reservas confirmadas mais a nova reserva não pode exceder a capacidade da sessão.
2. **Sem duplicados** — um aluno não pode ter duas reservas ativas na mesma sessão.
3. **Nível** — um aluno não pode reservar uma aula de nível superior ao seu (comparação por `LessonLevel.Order`).
4. **Sobreposição de instrutor** — um instrutor não pode ter sessões sobrepostas (`novoInício < fimExistente E novoFim > inícioExistente`).
5. **Preço** — `CalculatePrice` ✔ feito: preço base × adultos + preço base × 0,85 × crianças (menores de 12 anos no dia da aula; o desconto aplica-se só à aula) + 10 € por pessoa com aluguer de prancha. Recusa menos de 1 pessoa, crianças fora do intervalo 0…pessoas e tipo de aula inexistente.
6. **Cancelamento** — só até 24 h antes do início; regista `CancelledOn`.
7. **Sessão cancelada pelo admin** — cancela automaticamente todas as reservas dessa sessão.

### Segurança (planeado — Fase 3)

- Permissões por role em cada ecrã **e** verificação de role na lógica de servidor (esconder botões não chega).
- Os dados do aluno vão ser sempre filtrados pelo utilizador autenticado (`GetUserId()`), para que não seja possível aceder a reservas de outros alterando parâmetros no URL.

---

## Integrações e processos automáticos (planeado — Fase 5)

- **REST (consumo):** previsão de ondulação (Open-Meteo Marine) no detalhe da sessão, com tratamento de falha da API.
- **REST (exposição):** `GET /sessions/available?date=...` — sessões com lugares livres.
- **Timer diário:** marca sessões passadas como Concluídas e cancela sessões com menos de 2 pessoas a 24 h do início.
- **Lista de espera:** quando há um cancelamento, a primeira reserva em espera passa a Confirmada, se couber.

---

## Roadmap

- [x] **Fase 1** — Back-office (CRUD) para tipos de aula, instrutores e sessões
  - [x] Modelo de dados
  - [x] Listas e detalhes de tipos de aula, instrutores e sessões
  - [x] Validação de data no passado no servidor
  - [x] Página inicial (Home): contadores do dia/semana/instrutores e lista das próximas sessões
  - [x] Home: links para o detalhe da sessão e "Ver todas"
  - [x] Filtros por data e instrutor + paginação na lista de sessões
  - [x] Capacidade pré-preenchida a partir do tipo de aula
  - [x] Regras de capacidade mínima/máxima no servidor
  - [x] Textos do ecrã todos em português
  - [x] Botão Voltar nos ecrãs de detalhe (sessão, instrutor, tipo de aula)
- [ ] **Fase 2** — Regras de negócio de reserva e cancelamento
  - [ ] Desativar (soft delete) instrutores e tipos de aula; listas e dropdowns só com ativos
  - [x] Delete Rules decididas (Protect nas três relações)
  - [x] Apagar sessão só se for futura e não tiver reservas (`SessionDelete` + botão Apagar)
  - [ ] Sessão com reservas: cancelar (e cancelar as reservas) — regra 7
  - [x] Cálculo do preço (`CalculatePrice`, atributo `Booking.NumChildren`) testado com seis casos
  - [x] Ecrãs de alunos e alunos de teste (um por nível)
  - [ ] `Booking_Create` — [x] sessão disponível, [x] aluno, [x] nível, [x] duplicados, [x] capacidade, [x] preço e gravação, [ ] ecrã de teste e testes de cada regra
  - [ ] Editar uma sessão futura para uma data passada — decidir e validar
- [ ] **Fase 3** — Utilizadores, roles e áreas do aluno e do instrutor
- [ ] **Fase 4** — Block reutilizável `SessionCard` e dashboard de ocupação/receita
- [ ] **Fase 5** — Integrações REST, Timer e lista de espera
- [ ] **Fase 6** — Revisão de qualidade, separação Core / UI, debugging e logs

**Extras (acabamentos, depois das fases principais)**
- [ ] Paginação em português ("1 to 5 of 8 items" vem da OutSystems UI)
- [ ] Versão PT/EN com a funcionalidade Multilingual do O11 (textos do ecrã; dados como nomes de tipos de aula exigem tabela de traduções)
- [ ] Modo noturno / diurno (variáveis de cor do tema + botão de alternância)

---

## Estrutura do repositório

```
├── README.md
├── docs/
│   └── progresso.md        # registo de progresso por fase
├── screenshots/            # ecrãs da app, modelo de dados, lógica
└── export/
    └── SurfSchool.oml      # export do módulo (abrir no Service Studio O11)
```

> O código OutSystems é visual e versionado pela própria plataforma. Este repositório documenta o projeto e guarda os exports e as capturas de ecrã. O `.oml` é substituído a cada atualização; as versões anteriores ficam no histórico do Git.

---

## Autor

**Rui Passos** — OutSystems Associate Developer (O11)
[LinkedIn](https://www.linkedin.com/in/rui-passos/) · [GitHub](https://github.com/Rui-Passos)
