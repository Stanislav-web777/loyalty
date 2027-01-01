# Specification Quality Checklist: Новая_лояльность — MVP

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-25
**Feature**: [spec.md](../spec.md)
**Last reviewed**: 2027-01-01 — сверка затронутых требований после DEC-89; результаты первичной проверки 7/16 не повышены, полная проверка не завершена.

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [ ] All mandatory sections completed

## Requirement Completeness

- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Requirements are testable and unambiguous
- [ ] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [ ] All acceptance scenarios are defined
- [ ] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [ ] All functional requirements have clear acceptance criteria
- [ ] User scenarios cover primary flows
- [ ] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- Результат: 7/16. Статус: Draft; к Plan не готова. Это встроенный чек-лист Specify, а не отдельная обязательная проверка `$speckit-checklist`.
- Перенос проверен: UC-01–UC-05 сохранены, включая основные, альтернативные, исключительные сценарии и критерии приёмки. Учтены последующие согласованные дополнения. BR-01–BR-23 сохранены; дополнения BR-24/BR-25 согласованы и внесены в [business-rules.md](../../../docs/business-rules.md) и DEC-25/DEC-26. Состав 11 US утверждён (DEC-37). Последующие решения отражены в DEC-27–DEC-89. UC-06–UC-13 согласованы в описанных границах и дополнены критериями приёмки; BR-26–BR-30 согласованы, включая форматы полей сотрудника. По DEC-79 отдельная отмена исключена: FR-019/020 пересмотрены/исключены, UC-14 исключён, BR-16/17 пересмотрены/исключены, SC-008 актуализирован; исходная история и чек неизменны, статистика не меняется ручной корректировкой. Конституция v2.0.0. DEC-80 определяет обновление карты при открытии и по кнопке «Обновить», без фонового обновления (FR-029, SC-013); DEC-81 определяет блокировку кнопки без индикатора, скрытие устаревших данных при технической ошибке, сохранение ранее полученного QR в авторизованной карте и повтор обновления. US-11 согласован в описанных границах; DEC-82 согласует основной входной маршрут QR-код кофейни → MAX-бот → «Моя карта» → мини-приложение → UC-01 (FR-027, SC-010). DEC-83 согласует исключения входа (отсутствие MAX или авторизации, техническая ошибка и повтор), без регистрации вне MAX. DEC-84 согласует переход к другому клиенту после успеха с очисткой данных покупки и запрет перехода при неизвестном результате (FR-006/013, SC-014). DEC-85 согласует переход до подтверждения и при установленном неуспехе, повтор попытки при известном неуспехе. US-03 согласован в описанных границах. DEC-86 согласует новые параметры для новых операций, отсутствие пересчёта проведённых операций и сохранение порога/срока активного отсчёта (FR-017/025, SC-015). DEC-87 согласует сохранение уже выполненного расчёта при изменении конфигурации (FR-025, SC-016). DEC-88 заменяет DEC-39: при достаточном доступном остатке исполняется ранее рассчитанное списание, при недостаточном полный отказ без автоматического перерасчёта (FR-015, SC-017). DEC-89 согласует целевой отклик основных операций (не более 2 с в 95% случаев, NFR-003, SC-018). Нагрузочный профиль, административные запросы, остальные NFR и сквозной разбор остаются открытыми.
- «All mandatory sections completed»: разделы созданы, но конкретизация NFR и сквозной разбор ещё не завершены.
- «No [NEEDS CLARIFICATION] markers remain»: в этой редакции вопросы собраны в разделе «Очередь дальнейшей проработки», а не заменены предположениями или массовыми inline-маркерами. Пункт не закрыт из-за реальных незакрытых вопросов; их предстоит согласовать итеративно начиная с нагрузочного профиля NFR-003.
- «Requirements are testable and unambiguous» / «Success criteria are measurable» / «All acceptance scenarios are defined» / «Edge cases are identified»: числовые NFR и сквозное покрытие требуют детализации; UC-10–UC-13 согласованы в описанных границах, отдельная отмена исключена DEC-79; отдельные ранее согласованные UC не пересогласовываются без выявленной причины.
- «All functional requirements have clear acceptance criteria» / «User scenarios cover primary flows» / «Feature meets measurable outcomes defined in Success Criteria»: не все сценарии проработаны сквозным образом, количественные цели NFR и полный набор критериев ещё не утверждены. Факт реализации здесь не проверяется.
- Принятые ранее ограничения (серверный расчёт, конфигурационный файл, атомарность, отзыв сессии, MAX как платформа) сохранены. Выбор языка, СУБД, API, механизма сессий, структуры данных, инфраструктуры и иных способов реализации оставлен для Plan.
- После согласования дальнейших сценариев повторно актуализировать спецификацию и данный чек-лист. Подтверждение полноты блокируется нерешёнными вопросами; Clarify, отдельный Checklist и сквозной разбор обязательны до Plan.
