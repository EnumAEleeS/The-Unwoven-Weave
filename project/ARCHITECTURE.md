# Architecture Overview

**Scope:** Public, high-level description  
**Purpose:** Explain the engineering approach without exposing private implementation details.

## Русская версия

### Архитектурный подход

Loom of Echo развивается как набор связанных игровых подсистем. Каждая подсистема отвечает за ограниченную область поведения, а взаимодействие между ними определяется согласованными интерфейсами и правилами состояния.

Цель такого подхода — не усложнять прототип преждевременно, а сохранять возможность постепенно расширять игровые системы без необходимости переписывать весь игровой цикл.

### Основные области

| Область | Назначение |
|---|---|
| Интерфейс | Представление состояния игры и взаимодействие игрока с системами |
| Персонаж | Создание, параметры и развитие персонажа |
| Подготовка | Настройка игрового подхода перед экспедицией |
| Исследование | Структура экспедиции и переходы между игровыми ситуациями |
| Столкновения | Управление ходом и результатами тактических ситуаций |
| Данные и конфигурация | Отделение игровых данных от поведения систем |
| Проверка | Тестирование отдельных правил и интеграций |

Это функциональное представление. Оно не является схемой внутренних модулей, зависимостей или точных контрактов реализации.

### Принципы проектирования

- **Разделение ответственности:** системы не должны дублировать владение одним и тем же состоянием.
- **Явные границы:** взаимодействие подсистем должно быть предсказуемым и проверяемым.
- **Постепенное расширение:** новые возможности добавляются после стабилизации базового поведения.
- **Проверяемость:** важные правила должны иметь тестируемые результаты.
- **Документирование решений:** изменения фиксируются так, чтобы сохранялась связь между дизайном и реализацией.

### Ограничения публичного описания

В репозитории не публикуются внутренние схемы данных, точные формулы, алгоритмы разрешения эффектов, скрытые правила баланса, полный перечень модулей и технические детали, раскрывающие устройство закрытой реализации.

---

## English Version

### Architectural Approach

Loom of Echo is developed as a set of connected gameplay subsystems. Each subsystem owns a bounded area of behavior, while interactions are governed by explicit interfaces and state rules.

The goal is not to over-engineer the prototype, but to preserve the ability to expand gameplay systems gradually without rewriting the entire gameplay loop.

### Main Areas

| Area | Responsibility |
|---|---|
| Interface | Presenting game state and player interaction |
| Character | Character creation, attributes, and progression |
| Preparation | Configuring a gameplay approach before an expedition |
| Exploration | Expedition structure and transitions between gameplay situations |
| Encounters | Managing the flow and outcomes of tactical situations |
| Data and configuration | Separating game data from system behavior |
| Validation | Testing individual rules and integrations |

This is a functional overview, not a map of internal modules, dependencies, or implementation contracts.

### Design Principles

- **Separation of responsibilities:** systems should not duplicate ownership of the same state.
- **Explicit boundaries:** subsystem interactions should be predictable and testable.
- **Incremental expansion:** new capabilities follow stabilization of the foundation.
- **Verifiability:** important rules should produce testable outcomes.
- **Decision records:** changes should preserve the connection between design and implementation.

### Public Disclosure Boundary

This repository does not publish internal data schemas, exact formulas, effect-resolution algorithms, hidden balance rules, the complete module inventory, or technical details that expose the private implementation.
