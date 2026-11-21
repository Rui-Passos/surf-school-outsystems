# Registo de progresso

| Data | Fase | O que fiz | O que correu mal | Dúvidas |
|---|---|---|---|---|
| 2026-11-15 | Setup + modelo de dados + Fase 1 | Criei a app `SurfSchool` (Reactive Web, O11) no personal environment. Modelo de dados completo: entities `LessonType`, `Instructor`, `Student`, `Session`, `Booking` e static entities `LessonLevel`, `SessionStatus`, `BookingStatus`. Ecrãs de lista e detalhe para tipos de aula e instrutores. | Estava enferrujado em OutSystems; várias publicações seguidas até acertar. | Delete Rules das relações ainda por decidir. |
| 2026-11-17 | Fase 1 | Ecrãs `Sessions` e `SessionDetail`. Server Action `SessionCreateOrUpdate`: impede sessões com data no passado (exceção com mensagem) e atribui o estado inicial às sessões novas. Documentação inicial no GitHub. | — | Validação da data também no cliente, não só no servidor. |
| 2026-11-21 | Fase 1 | Recuperei o módulo: tinha ficado em "Independent Modules" (a app aparecia vazia no Service Studio). Encontrei-o no Service Center e voltei a associá-lo à app com "Move to…". Passei a guardar o `.oml` no GitHub em `export/`. | O módulo ficou sem app associada, provavelmente depois de apagar/recriar a app ou mover o módulo. | — |

**Próximo:** página inicial (Home) com resumo do dia; filtros e paginação na lista de sessões; `Capacity` pré-preenchida com o `DefaultCapacity` do tipo de aula.
