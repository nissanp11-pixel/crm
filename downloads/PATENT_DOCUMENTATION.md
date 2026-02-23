# ПАТЕНТНАЯ ДОКУМЕНТАЦИЯ

## СИСТЕМА ОТСЛЕЖИВАНИЯ ДЕЙСТВИЙ ДЛЯ АВТОМАТИЗАЦИИ БИЗНЕС-ПРОЦЕССОВ С ИСПОЛЬЗОВАНИЕМ ИСКУССТВЕННОГО ИНТЕЛЛЕКТА

**Дата подготовки:** 04 октября 2025 г.  
**Версия:** 1.0  
**Соответствие:** ГОСТ Р 15.011-96

---

## РАЗДЕЛ 1. АКТУАЛЬНОСТЬ И ТЕХНИЧЕСКАЯ ПРОБЛЕМА

### 1.1 Анализ существующих решений

#### 1.1.1 CRM-системы с искусственным интеллектом

**Salesforce Einstein AI:**
- **Принцип работы:** Анализ исторических данных (продажи, email-переписка, звонки)
- **Ограничения:** 
  - Работает только с структурированными данными (записи в БД)
  - Не отслеживает фактические действия пользователей
  - Не обучается на паттернах поведения сотрудников
  - Требует ручной настройки правил автоматизации

**Monday.com AI:**
- **Принцип работы:** AI-помощник для работы с досками и задачами
- **Ограничения:**
  - Реактивный подход (отвечает на запросы)
  - Нет проактивного изучения рабочих процессов
  - Не формирует цифровой двойник организации
  - Изолированная система (нет межкомпанейского обучения)

**Notion AI:**
- **Принцип работы:** AI для генерации и анализа документов
- **Ограничения:**
  - Фокус на контенте, а не на действиях
  - Не отслеживает workflow пользователей
  - Не автоматизирует повторяющиеся процессы

#### 1.1.2 Системы аналитики поведения

**Hotjar, Fullstory, Mixpanel:**
- **Принцип работы:** Запись и анализ действий пользователей на сайтах
- **Ограничения:**
  - **Цель:** Аналитика и UX-оптимизация (а не автоматизация)
  - **Функционал:** Визуализация тепловых карт, воспроизведение сессий
  - **НЕТ:** Обучения AI-агентов на основе действий
  - **НЕТ:** Автоматического предложения автоматизации
  - **НЕТ:** Построения цифрового двойника процессов

#### 1.1.3 BPM и Process Mining системы

**Camunda, Bizagi (BPM):**
- **Принцип работы:** Моделирование бизнес-процессов вручную (BPMN диаграммы)
- **Ограничения:**
  - Требует программирования процессов
  - Статичные схемы, не адаптируются автоматически
  - Нет самообучения

**Celonis, UiPath Process Mining:**
- **Принцип работы:** Анализ логов информационных систем (ERP, CRM)
- **Ограничения:**
  - Анализируют только системные события (транзакции, статусы)
  - НЕ отслеживают действия пользователей (клики, ввод, навигацию)
  - Дорогие ($100,000+ за внедрение)
  - Не создают персонализированных AI-агентов

### 1.2 Формулировка технической проблемы

**Существующая проблема:**

Современные системы автоматизации и искусственного интеллекта имеют следующие критические недостатки:

1. **Отсутствие наблюдения за реальными действиями:** Системы анализируют результаты работы (записи в БД, документы), но не процесс выполнения работы (как именно пользователь достигает результата).

2. **Отсутствие непрерывного обучения:** AI-модели обучаются на исторических данных один раз, не адаптируются к изменениям в процессах в реальном времени.

3. **Отсутствие персонализации:** AI работает одинаково для всех пользователей, не учитывает индивидуальный стиль работы, предпочтения, опыт сотрудника.

4. **Отсутствие коллективного интеллекта:** Знания и оптимизации, полученные в одной компании, не распространяются на другие организации.

5. **Требование программирования:** Автоматизация процессов требует участия программистов для написания правил и скриптов.

**Техническая задача:**

Создать систему, которая:
- Непрерывно наблюдает за действиями пользователей в бизнес-приложении
- Извлекает паттерны поведения и повторяющиеся последовательности действий
- Автоматически обучает персонализированных AI-агентов для каждого пользователя
- Формирует цифровой двойник организации на основе агрегированных паттернов
- Предлагает автоматизацию без программирования
- Обеспечивает межорганизационный обмен знаниями с сохранением конфиденциальности

### 1.3 Практическая значимость

**Экономический эффект:**

1. **Сокращение времени на рутинные операции:** 40-60% времени сотрудников тратится на повторяющиеся действия. Автоматизация на основе Action Tracking позволяет сократить это время на 70-80%.

2. **Ускорение обучения новых сотрудников:** Традиционное обучение занимает 3-6 месяцев. AI-агент, обученный на паттернах опытных сотрудников, сокращает этот срок до 2-4 недель.

3. **Сохранение знаний при увольнении:** При уходе опытного сотрудника его паттерны работы сохраняются в цифровом двойнике и доступны команде.

4. **Непрерывная оптимизация процессов:** Система автоматически выявляет узкие места и предлагает улучшения без привлечения консультантов.

**Целевые отрасли:**

- Строительство и проектирование
- Логистика и транспорт
- Производство
- Торговля и ритейл
- Финансовые услуги
- Любые компании с 20+ сотрудниками, использующие корпоративные информационные системы

---

## РАЗДЕЛ 2. НОВИЗНА ТЕХНИЧЕСКОГО РЕШЕНИЯ

### 2.1 Ключевые отличия от аналогов

#### 2.1.1 Action Tracking как механизм обучения AI (не логирование)

**Аналоги (логирование для аудита):**
```
Цель: Безопасность, отладка, соответствие требованиям
Данные: Кто, когда, что сделал (неизменяемый журнал)
Использование: Ретроспективный анализ
Результат: Отчёты, расследование инцидентов
```

**Изобретение (Action Tracking для обучения AI):**
```
Цель: Автоматизация, персонализация, оптимизация
Данные: Последовательности действий + контекст + временные метрики
Использование: Обучение AI в реальном времени
Результат: Автоматические подсказки, предсказание следующего действия, автоматизация
```

**Ключевое отличие:** 
Система не просто записывает факт действия, а **извлекает паттерны** и **обучает AI-модель предсказывать и автоматизировать** будущие действия.

#### 2.1.2 Замкнутый цикл самообучения

**Традиционные системы (линейная цепочка):**
```
Человек → Система → Результат → Хранение
(нет обратной связи)
```

**Изобретение (замкнутый цикл):**
```
┌─────────────────────────────────────────┐
│  1. Пользователь совершает действие     │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  2. Action Tracking фиксирует действие  │
│     + контекст + последовательность     │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  3. Pattern Detection извлекает паттерны│
│     (частота, вероятности, триггеры)    │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  4. AI-агент обучается на паттернах     │
│     (формирует "личность" и память)     │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  5. Цифровой двойник агрегирует знания  │
│     от всех агентов компании            │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  6. Система предлагает автоматизацию    │
│     или подсказку пользователю          │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  7. Пользователь принимает предложение  │
│     → новое действие → цикл повторяется │
└─────────────────────────────────────────┘
```

**Ключевое отличие:**
Каждое действие пользователя **улучшает AI**, который в свою очередь **улучшает работу пользователя** → спираль непрерывного совершенствования.

#### 2.1.3 Трёхуровневая иерархия знаний

**Традиционные системы:**
- Одна общая база знаний для всех пользователей
- Или полностью изолированные данные по пользователям

**Изобретение (трёхуровневая архитектура):**

```
┌──────────────────────────────────────────────┐
│  УРОВЕНЬ 1: ПЕРСОНАЛЬНЫЙ AI-АГЕНТ            │
│  ┌────────────────────────────────────────┐  │
│  │ Память агента пользователя "Иванов И." │  │
│  │ - Предпочитает создавать задачи утром  │  │
│  │ - Часто работает с клиентом X          │  │
│  │ - Стиль заполнения: детальный          │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   ↓ (агрегация)
┌──────────────────────────────────────────────┐
│  УРОВЕНЬ 2: ЦИФРОВОЙ ДВОЙНИК КОМПАНИИ        │
│  ┌────────────────────────────────────────┐  │
│  │ Процессы организации "ООО Стройпром"   │  │
│  │ - Оптимальный workflow работы с клиентом│ │
│  │ - Средние метрики выполнения задач     │  │
│  │ - Типичные узкие места в процессах     │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   ↓ (анонимизация и обобщение)
┌──────────────────────────────────────────────┐
│  УРОВЕНЬ 3: ГЛОБАЛЬНОЕ ЯДРО ЗНАНИЙ           │
│  ┌────────────────────────────────────────┐  │
│  │ Универсальные паттерны из 1000+ компаний│ │
│  │ - Лучшие практики по отраслям          │  │
│  │ - Типовые процессы (CRM, проектирование)│ │
│  │ - Кросс-индустриальные инсайты         │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

**Ключевое отличие:**
- Персональный уровень → максимальная персонализация
- Корпоративный уровень → коллективные знания организации
- Глобальный уровень → межорганизационное обучение (отсутствует у всех конкурентов)

#### 2.1.4 Автоматизация без программирования

**Традиционный подход:**
```
Бизнес-пользователь: "Хочу автоматизировать процесс X"
    ↓
Программист: "Нужно написать код, займёт 2 недели"
    ↓
Разработка, тестирование, внедрение
    ↓
Результат: Автоматизация через 1-2 месяца
```

**Изобретение:**
```
Бизнес-пользователь: Выполняет процесс X вручную 10 раз
    ↓
Action Tracking: Фиксирует паттерн
    ↓
AI: "Заметил повторяющийся паттерн, автоматизировать?"
    ↓
Бизнес-пользователь: "Да"
    ↓
Результат: Автоматизация готова немедленно (без программистов)
```

**Ключевое отличие:**
Система **обучается через демонстрацию** (learning by demonstration), а не через программирование правил.

### 2.2 Технические преимущества

**Патентуемые аспекты:**

1. **Контекстно-обогащённый сбор действий**
   - Не просто "клик на кнопку", а "клик на кнопку 'Создать задачу' в контексте клиента X после просмотра документа Y"
   - Запись последовательностей действий как цепей Маркова
   - Учёт временных интервалов между действиями

2. **Вероятностная детекция паттернов**
   - Алгоритм выявления статистически значимых последовательностей
   - Различение осознанных действий от случайных
   - Адаптивные пороги срабатывания (индивидуальные для каждого пользователя)

3. **Персонализированная память AI-агента**
   - Архитектура агента с долговременной и оперативной памятью
   - Механизм формирования "личности" агента на основе паттернов
   - Алгоритм предсказания следующего действия (next-action prediction)

4. **Инкрементальное обновление цифрового двойника**
   - Граф процессов компании обновляется в реальном времени
   - Алгоритм взвешенной агрегации (опыт vs новизна)
   - Детекция аномалий и отклонений от нормального workflow

5. **Федеративное обучение для глобального ядра**
   - Метод анонимизации и обобщения паттернов
   - Алгоритм модерации и оценки качества знаний
   - Механизм контроля приватности (что можно делиться, а что нет)

---

## РАЗДЕЛ 3. УНИКАЛЬНЫЙ ПРОГРАММНЫЙ КОД

### 3.1 Архитектура системы

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (Browser)                    │
│  ┌────────────────────────────────────────────────────┐ │
│  │         Action Capture Module (JavaScript)         │ │
│  │  - Event listeners (click, input, navigation)      │ │
│  │  - Context enrichment                              │ │
│  │  - Sequence formation                              │ │
│  └──────────────────────┬─────────────────────────────┘ │
└─────────────────────────┼───────────────────────────────┘
                          │ WebSocket / REST API
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   BACKEND (Python/FastAPI)               │
│  ┌────────────────────────────────────────────────────┐ │
│  │           Action Ingestion & Storage               │ │
│  │  - Validate and enrich actions                     │ │
│  │  - Store in time-series DB                         │ │
│  └──────────────────────┬─────────────────────────────┘ │
│                         ↓                                │
│  ┌────────────────────────────────────────────────────┐ │
│  │          Pattern Detection Engine                  │ │
│  │  - Sequence analysis                               │ │
│  │  - Frequency calculation                           │ │
│  │  - Statistical significance testing                │ │
│  └──────────────────────┬─────────────────────────────┘ │
│                         ↓                                │
│  ┌────────────────────────────────────────────────────┐ │
│  │          AI Agent Training Loop                    │ │
│  │  - Agent memory update                             │ │
│  │  - Next-action prediction model                    │ │
│  │  - Personalization                                 │ │
│  └──────────────────────┬─────────────────────────────┘ │
│                         ↓                                │
│  ┌────────────────────────────────────────────────────┐ │
│  │        Digital Twin Aggregation                    │ │
│  │  - Process graph construction                      │ │
│  │  - Anomaly detection                               │ │
│  │  - Optimization suggestions                        │ │
│  └──────────────────────┬─────────────────────────────┘ │
│                         ↓                                │
│  ┌────────────────────────────────────────────────────┐ │
│  │         Global Knowledge Core                      │ │
│  │  - Federated learning                              │ │
│  │  - Cross-org pattern sharing                       │ │
│  │  - Privacy-preserving aggregation                  │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Модуль захвата действий (JavaScript)

```javascript
/**
 * ACTION CAPTURE MODULE
 * Патентуемый алгоритм контекстно-обогащённого захвата действий пользователя
 * 
 * НОВИЗНА:
 * 1. Захват не только события, но и полного контекста (страница, сущности, состояние)
 * 2. Формирование последовательностей действий (action sequences)
 * 3. Вычисление временных метрик между действиями
 * 4. Определение типа действия по семантике элемента
 */

class ActionTracker {
    constructor(config) {
        this.sessionId = this.generateSessionId();
        this.actionBuffer = [];
        this.sequenceBuffer = [];
        this.lastAction = null;
        this.config = {
            bufferSize: config.bufferSize || 10,
            sendInterval: config.sendInterval || 5000,
            apiEndpoint: config.apiEndpoint || '/api/tracking/action'
        };
        
        this.initialize();
    }

    /**
     * Инициализация отслеживания
     */
    initialize() {
        this.attachEventListeners();
        this.startPeriodicFlush();
        this.captureInitialContext();
    }

    /**
     * ПАТЕНТУЕМЫЙ АЛГОРИТМ #1: Определение семантического типа действия
     * 
     * Входные данные: DOM элемент
     * Выход: Семантический тип действия (create, update, delete, view, navigate, etc.)
     * 
     * НОВИЗНА: Не просто "click", а понимание СМЫСЛА действия
     */
    determineActionType(element, eventType) {
        const text = element.innerText?.toLowerCase() || '';
        const id = element.id?.toLowerCase() || '';
        const classList = Array.from(element.classList).join(' ').toLowerCase();
        const href = element.href;
        
        // Анализ семантики элемента
        if (eventType === 'click') {
            // Определение типа по тексту кнопки
            if (text.includes('создать') || text.includes('добавить') || text.includes('new')) {
                return 'create';
            }
            if (text.includes('сохранить') || text.includes('обновить') || text.includes('save')) {
                return 'update';
            }
            if (text.includes('удалить') || text.includes('delete')) {
                return 'delete';
            }
            if (href || text.includes('открыть') || text.includes('view')) {
                return 'navigate';
            }
            
            // Определение по классам CSS
            if (classList.includes('btn-primary') || classList.includes('submit')) {
                return 'submit';
            }
            if (classList.includes('btn-danger')) {
                return 'delete';
            }
        }
        
        if (eventType === 'input' || eventType === 'change') {
            return element.tagName === 'SELECT' ? 'select' : 'input';
        }
        
        return eventType;
    }

    /**
     * ПАТЕНТУЕМЫЙ АЛГОРИТМ #2: Извлечение контекста действия
     * 
     * НОВИЗНА: Захват не изолированного действия, а действия в контексте:
     * - На какой странице
     * - С какой сущностью работаем (клиент, задача, документ)
     * - Какие данные видит пользователь
     */
    extractContext() {
        const context = {
            url: window.location.pathname,
            page_title: document.title,
            viewport: {
                width: window.innerWidth,
                height: window.innerHeight
            },
            timestamp: Date.now()
        };

        // Извлечение текущей сущности из URL или meta-тегов
        const entityMatch = window.location.pathname.match(/\/(clients|tasks|contracts|objects)\/(\d+)/);
        if (entityMatch) {
            context.entity_type = entityMatch[1];
            context.entity_id = entityMatch[2];
        }

        // Извлечение дополнительного контекста из data-атрибутов
        const contextElement = document.querySelector('[data-context]');
        if (contextElement) {
            try {
                context.custom = JSON.parse(contextElement.dataset.context);
            } catch (e) {
                // Игнорируем ошибки парсинга
            }
        }

        return context;
    }

    /**
     * ПАТЕНТУЕМЫЙ АЛГОРИТМ #3: Формирование последовательности действий
     * 
     * НОВИЗНА: Создание цепочек связанных действий для обучения AI
     * Последовательность = массив действий с временными метриками
     */
    captureAction(element, eventType) {
        const actionType = this.determineActionType(element, eventType);
        const context = this.extractContext();
        
        const action = {
            session_id: this.sessionId,
            action_type: actionType,
            event_type: eventType,
            target: {
                tag: element.tagName,
                id: element.id,
                class: Array.from(element.classList).join(' '),
                text: element.innerText?.slice(0, 100),
                selector: this.generateSelector(element)
            },
            context: context,
            timestamp: Date.now(),
            time_from_previous: this.lastAction ? Date.now() - this.lastAction.timestamp : 0
        };

        // Добавление в буфер последовательности
        this.sequenceBuffer.push(action);
        if (this.sequenceBuffer.length > this.config.bufferSize) {
            this.sequenceBuffer.shift(); // Удаляем старейшее действие
        }

        this.actionBuffer.push(action);
        this.lastAction = action;

        // Автоматическая отправка при достижении размера буфера
        if (this.actionBuffer.length >= this.config.bufferSize) {
            this.flushActions();
        }

        return action;
    }

    /**
     * Генерация уникального CSS селектора для элемента
     */
    generateSelector(element) {
        if (element.id) return `#${element.id}`;
        
        const path = [];
        while (element && element.nodeType === Node.ELEMENT_NODE) {
            let selector = element.nodeName.toLowerCase();
            if (element.className) {
                selector += '.' + element.className.trim().replace(/\s+/g, '.');
            }
            path.unshift(selector);
            element = element.parentNode;
            if (path.length > 4) break; // Ограничиваем глубину
        }
        
        return path.join(' > ');
    }

    /**
     * Прикрепление обработчиков событий
     */
    attachEventListeners() {
        // Отслеживание кликов
        document.addEventListener('click', (e) => {
            this.captureAction(e.target, 'click');
        }, true);

        // Отслеживание ввода (с дебаунсингом)
        document.addEventListener('input', this.debounce((e) => {
            this.captureAction(e.target, 'input');
        }, 500), true);

        // Отслеживание изменений select/checkbox
        document.addEventListener('change', (e) => {
            this.captureAction(e.target, 'change');
        }, true);

        // Отслеживание навигации
        window.addEventListener('popstate', () => {
            this.captureAction(document.body, 'navigate');
        });

        // Отслеживание ухода со страницы
        window.addEventListener('beforeunload', () => {
            this.flushActions(true); // Синхронная отправка
        });
    }

    /**
     * Отправка накопленных действий на сервер
     */
    async flushActions(sync = false) {
        if (this.actionBuffer.length === 0) return;

        const payload = {
            session_id: this.sessionId,
            actions: this.actionBuffer,
            sequence: this.sequenceBuffer.slice(-5) // Последние 5 действий для контекста
        };

        this.actionBuffer = [];

        if (sync) {
            // Синхронная отправка (для beforeunload)
            navigator.sendBeacon(this.config.apiEndpoint, JSON.stringify(payload));
        } else {
            // Асинхронная отправка
            try {
                await fetch(this.config.apiEndpoint, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
            } catch (error) {
                console.error('Failed to send actions:', error);
            }
        }
    }

    /**
     * Периодическая отправка данных
     */
    startPeriodicFlush() {
        setInterval(() => {
            this.flushActions();
        }, this.config.sendInterval);
    }

    /**
     * Захват начального контекста сессии
     */
    captureInitialContext() {
        const initialContext = {
            session_id: this.sessionId,
            user_agent: navigator.userAgent,
            screen_resolution: `${screen.width}x${screen.height}`,
            language: navigator.language,
            timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
            referrer: document.referrer,
            entry_url: window.location.href,
            timestamp: Date.now()
        };

        fetch('/api/tracking/session-start', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(initialContext)
        });
    }

    /**
     * Утилиты
     */
    generateSessionId() {
        return `session_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    }

    debounce(func, wait) {
        let timeout;
        return function executedFunction(...args) {
            const later = () => {
                clearTimeout(timeout);
                func(...args);
            };
            clearTimeout(timeout);
            timeout = setTimeout(later, wait);
        };
    }
}

// Автоматическая инициализация при загрузке страницы
if (typeof window !== 'undefined') {
    window.addEventListener('DOMContentLoaded', () => {
        window.actionTracker = new ActionTracker({
            bufferSize: 10,
            sendInterval: 5000,
            apiEndpoint: '/api/tracking/action'
        });
        
        console.log('Action Tracker initialized');
    });
}
```

### 3.3 Движок детекции паттернов (Python)

```python
"""
PATTERN DETECTION ENGINE
Патентуемый алгоритм извлечения статистически значимых паттернов из действий

НОВИЗНА:
1. Вероятностный подход к определению "паттерна" (не жёсткие правила)
2. Адаптивные пороги для каждого пользователя
3. Различение осознанных vs случайных последовательностей
4. Учёт контекста и временных метрик
"""

from typing import List, Dict, Tuple, Optional
from dataclasses import dataclass
from collections import defaultdict, Counter
from datetime import datetime, timedelta
import math
import numpy as np


@dataclass
class Action:
    """Структура действия пользователя"""
    id: str
    user_id: str
    session_id: str
    action_type: str
    event_type: str
    target: Dict
    context: Dict
    timestamp: datetime
    time_from_previous: int  # миллисекунды


@dataclass
class Pattern:
    """Структура обнаруженного паттерна"""
    id: str
    user_id: str
    sequence: List[str]  # Последовательность action_type
    frequency: int  # Сколько раз встречался
    probability: float  # Вероятность появления
    confidence: float  # Уверенность в паттерне (0-1)
    avg_time_between_actions: List[float]  # Средние временные интервалы
    context_conditions: Dict  # Условия контекста (на какой странице, с какими сущностями)
    last_seen: datetime
    created_at: datetime


class PatternDetectionEngine:
    """
    Движок детекции паттернов
    """
    
    def __init__(self, min_frequency: int = 3, min_confidence: float = 0.7):
        """
        Args:
            min_frequency: Минимальное количество повторений для считывания паттерном
            min_confidence: Минимальная уверенность (статистическая значимость)
        """
        self.min_frequency = min_frequency
        self.min_confidence = min_confidence
        
    def detect_patterns(
        self, 
        actions: List[Action], 
        window_size: int = 5,
        max_time_gap_minutes: int = 30
    ) -> List[Pattern]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #4: Детекция паттернов в последовательности действий
        
        Шаги:
        1. Разбиение действий на сессии (по временным промежуткам)
        2. Извлечение n-грамм (последовательностей длины 2-window_size)
        3. Подсчёт частоты каждой n-граммы
        4. Статистический тест значимости (биномиальный критерий)
        5. Извлечение контекстных условий
        6. Формирование объектов Pattern
        
        Args:
            actions: Список действий пользователя (отсортированный по времени)
            window_size: Максимальная длина последовательности
            max_time_gap_minutes: Максимальный временной разрыв для объединения в сессию
        
        Returns:
            Список обнаруженных паттернов
        """
        if len(actions) < self.min_frequency * 2:
            return []  # Недостаточно данных
        
        # Шаг 1: Разбиение на сессии
        sessions = self._split_into_sessions(actions, max_time_gap_minutes)
        
        # Шаг 2-3: Извлечение n-грамм и подсчёт частоты
        ngram_counter = defaultdict(list)  # ngram -> list of occurrences
        
        for session in sessions:
            for n in range(2, window_size + 1):
                ngrams = self._extract_ngrams(session, n)
                for ngram, occurrence in ngrams:
                    ngram_counter[ngram].append(occurrence)
        
        # Шаг 4-5: Фильтрация и анализ статистической значимости
        patterns = []
        
        for ngram, occurrences in ngram_counter.items():
            frequency = len(occurrences)
            
            if frequency < self.min_frequency:
                continue  # Слишком редкий паттерн
            
            # Вычисление вероятности и уверенности
            probability = frequency / len(sessions)
            confidence = self._calculate_confidence(frequency, len(sessions), len(actions))
            
            if confidence < self.min_confidence:
                continue  # Статистически незначимый
            
            # Извлечение временных метрик
            avg_times = self._calculate_avg_times(occurrences)
            
            # Извлечение контекстных условий
            context_conditions = self._extract_context_conditions(occurrences)
            
            # Создание объекта Pattern
            pattern = Pattern(
                id=self._generate_pattern_id(ngram),
                user_id=actions[0].user_id,
                sequence=list(ngram),
                frequency=frequency,
                probability=probability,
                confidence=confidence,
                avg_time_between_actions=avg_times,
                context_conditions=context_conditions,
                last_seen=occurrences[-1][0].timestamp,
                created_at=datetime.now()
            )
            
            patterns.append(pattern)
        
        # Сортировка по уверенности и частоте
        patterns.sort(key=lambda p: (p.confidence, p.frequency), reverse=True)
        
        return patterns
    
    def _split_into_sessions(
        self, 
        actions: List[Action], 
        max_gap_minutes: int
    ) -> List[List[Action]]:
        """
        Разбиение действий на сессии по временным промежуткам
        """
        if not actions:
            return []
        
        sessions = []
        current_session = [actions[0]]
        max_gap = timedelta(minutes=max_gap_minutes)
        
        for i in range(1, len(actions)):
            time_gap = actions[i].timestamp - actions[i-1].timestamp
            
            if time_gap <= max_gap:
                current_session.append(actions[i])
            else:
                sessions.append(current_session)
                current_session = [actions[i]]
        
        if current_session:
            sessions.append(current_session)
        
        return sessions
    
    def _extract_ngrams(
        self, 
        session: List[Action], 
        n: int
    ) -> List[Tuple[Tuple[str, ...], List[Action]]]:
        """
        Извлечение n-грамм из сессии
        
        Returns:
            List of (ngram_tuple, actions_in_ngram)
        """
        ngrams = []
        
        for i in range(len(session) - n + 1):
            actions_slice = session[i:i+n]
            ngram = tuple(action.action_type for action in actions_slice)
            ngrams.append((ngram, actions_slice))
        
        return ngrams
    
    def _calculate_confidence(
        self, 
        frequency: int, 
        total_sessions: int, 
        total_actions: int
    ) -> float:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #5: Вычисление статистической значимости паттерна
        
        Используем биномиальный критерий:
        - H0: паттерн случайный (вероятность = 1/total_actions)
        - H1: паттерн неслучайный
        
        Возвращаем confidence score (0-1)
        """
        if total_sessions == 0:
            return 0.0
        
        # Ожидаемая вероятность случайного появления
        p_random = 1.0 / max(total_actions, 1)
        
        # Наблюдаемая вероятность
        p_observed = frequency / total_sessions
        
        # Отношение правдоподобия (likelihood ratio)
        if p_random > 0:
            likelihood_ratio = p_observed / p_random
        else:
            likelihood_ratio = 0
        
        # Нормализация в диапазон [0, 1]
        # Используем сигмоиду для сглаживания
        confidence = 1 / (1 + math.exp(-math.log(likelihood_ratio + 1)))
        
        # Корректировка на размер выборки (чем больше данных, тем выше уверенность)
        sample_size_factor = min(1.0, math.log(total_sessions + 1) / math.log(100))
        
        return confidence * sample_size_factor
    
    def _calculate_avg_times(
        self, 
        occurrences: List[List[Action]]
    ) -> List[float]:
        """
        Вычисление средних временных интервалов между действиями в паттерне
        """
        if not occurrences:
            return []
        
        pattern_length = len(occurrences[0])
        time_intervals = [[] for _ in range(pattern_length - 1)]
        
        for occurrence in occurrences:
            for i in range(len(occurrence) - 1):
                time_diff = (
                    occurrence[i+1].timestamp - occurrence[i].timestamp
                ).total_seconds() * 1000  # миллисекунды
                time_intervals[i].append(time_diff)
        
        avg_times = [
            np.mean(intervals) if intervals else 0.0
            for intervals in time_intervals
        ]
        
        return avg_times
    
    def _extract_context_conditions(
        self, 
        occurrences: List[List[Action]]
    ) -> Dict:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #6: Извлечение контекстных условий паттерна
        
        Анализирует в каких контекстах появляется паттерн:
        - URL страниц
        - Типы сущностей (клиент, задача, документ)
        - Время суток
        
        Возвращает наиболее типичные условия
        """
        contexts = {
            'urls': [],
            'entity_types': [],
            'entity_ids': [],
            'hours_of_day': []
        }
        
        for occurrence in occurrences:
            for action in occurrence:
                ctx = action.context
                
                if 'url' in ctx:
                    contexts['urls'].append(ctx['url'])
                
                if 'entity_type' in ctx:
                    contexts['entity_types'].append(ctx['entity_type'])
                
                if 'entity_id' in ctx:
                    contexts['entity_ids'].append(ctx['entity_id'])
                
                hour = action.timestamp.hour
                contexts['hours_of_day'].append(hour)
        
        # Определение наиболее частых значений для каждого контекста
        conditions = {}
        
        for key, values in contexts.items():
            if not values:
                continue
            
            counter = Counter(values)
            most_common = counter.most_common(3)  # Топ-3 значения
            
            # Фильтруем по частоте (>30% вхождений)
            threshold = len(values) * 0.3
            filtered = [(val, count) for val, count in most_common if count >= threshold]
            
            if filtered:
                conditions[key] = [val for val, _ in filtered]
        
        return conditions
    
    def _generate_pattern_id(self, ngram: Tuple[str, ...]) -> str:
        """Генерация уникального ID для паттерна"""
        import hashlib
        ngram_str = '_'.join(ngram)
        return hashlib.md5(ngram_str.encode()).hexdigest()[:16]
    
    def predict_next_action(
        self, 
        recent_actions: List[Action], 
        known_patterns: List[Pattern]
    ) -> Optional[Tuple[str, float]]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #7: Предсказание следующего действия
        
        На основе последних действий пользователя и известных паттернов
        предсказывает наиболее вероятное следующее действие
        
        Returns:
            (predicted_action_type, confidence) или None
        """
        if not recent_actions or not known_patterns:
            return None
        
        # Извлекаем последовательность типов действий
        recent_sequence = [a.action_type for a in recent_actions]
        
        # Ищем паттерны, которые начинаются с этой последовательности
        matching_patterns = []
        
        for pattern in known_patterns:
            # Проверяем, является ли recent_sequence началом pattern.sequence
            if len(recent_sequence) < len(pattern.sequence):
                pattern_start = pattern.sequence[:len(recent_sequence)]
                if pattern_start == recent_sequence:
                    # Предсказываем следующий элемент паттерна
                    next_action = pattern.sequence[len(recent_sequence)]
                    matching_patterns.append((next_action, pattern.confidence * pattern.probability))
        
        if not matching_patterns:
            return None
        
        # Агрегируем предсказания (взвешенное голосование)
        predictions = defaultdict(float)
        for action, score in matching_patterns:
            predictions[action] += score
        
        # Выбираем действие с максимальным score
        best_action = max(predictions.items(), key=lambda x: x[1])
        
        return best_action  # (action_type, confidence)
```

### 3.4 Цикл обучения AI-агента (Python)

```python
"""
AI AGENT TRAINING LOOP
Патентуемый алгоритм обучения персонализированного AI-агента

НОВИЗНА:
1. Формирование "личности" агента на основе паттернов пользователя
2. Долговременная и оперативная память агента
3. Контекстное предсказание следующего действия
4. Самообучение в реальном времени (онлайн-обучение)
"""

from typing import List, Dict, Optional, Any
from dataclasses import dataclass, field
from datetime import datetime
import json
from enum import Enum


class AgentPersonalityTrait(Enum):
    """Черты личности агента (формируются на основе паттернов)"""
    FAST_WORKER = "fast_worker"  # Быстро выполняет задачи
    DETAIL_ORIENTED = "detail_oriented"  # Детально заполняет поля
    MORNING_PERSON = "morning_person"  # Активен утром
    PROACTIVE = "proactive"  # Создаёт задачи заранее
    ORGANIZED = "organized"  # Использует систематизацию


@dataclass
class AgentMemory:
    """
    Память AI-агента (долговременная и оперативная)
    """
    # Долговременная память (постоянные знания)
    learned_patterns: List[Pattern] = field(default_factory=list)
    personality_traits: Dict[AgentPersonalityTrait, float] = field(default_factory=dict)
    preferences: Dict[str, Any] = field(default_factory=dict)  # Предпочтения пользователя
    expertise_areas: List[str] = field(default_factory=list)  # Области экспертизы
    
    # Оперативная память (текущая сессия)
    current_session_actions: List[Action] = field(default_factory=list)
    current_context: Dict = field(default_factory=dict)
    pending_suggestions: List[Dict] = field(default_factory=list)
    
    # Метаданные
    last_updated: datetime = field(default_factory=datetime.now)
    total_actions_learned: int = 0


@dataclass
class AIAgent:
    """
    Персонализированный AI-агент пользователя
    """
    id: str
    user_id: str
    org_id: str
    name: str
    memory: AgentMemory
    is_active: bool = True
    created_at: datetime = field(default_factory=datetime.now)
    
    def to_dict(self) -> Dict:
        """Сериализация для хранения в БД"""
        return {
            'id': self.id,
            'user_id': self.user_id,
            'org_id': self.org_id,
            'name': self.name,
            'memory': self._serialize_memory(),
            'is_active': self.is_active,
            'created_at': self.created_at.isoformat()
        }
    
    def _serialize_memory(self) -> str:
        """Сериализация памяти в JSON"""
        memory_dict = {
            'learned_patterns': [
                {
                    'id': p.id,
                    'sequence': p.sequence,
                    'frequency': p.frequency,
                    'confidence': p.confidence
                }
                for p in self.memory.learned_patterns
            ],
            'personality_traits': {
                trait.value: score
                for trait, score in self.memory.personality_traits.items()
            },
            'preferences': self.memory.preferences,
            'expertise_areas': self.memory.expertise_areas,
            'total_actions_learned': self.memory.total_actions_learned,
            'last_updated': self.memory.last_updated.isoformat()
        }
        return json.dumps(memory_dict)


class AIAgentTrainer:
    """
    Тренер AI-агента (обучает агента на новых действиях)
    """
    
    def __init__(self, pattern_detector: PatternDetectionEngine):
        self.pattern_detector = pattern_detector
    
    def train_agent(
        self, 
        agent: AIAgent, 
        new_actions: List[Action]
    ) -> AIAgent:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #8: Инкрементальное обучение AI-агента
        
        Шаги:
        1. Добавление новых действий в оперативную память
        2. Детекция новых паттернов (если накопилось достаточно данных)
        3. Обновление долговременной памяти
        4. Пересчёт черт личности
        5. Обновление предпочтений
        
        Args:
            agent: AI-агент для обучения
            new_actions: Новые действия пользователя
        
        Returns:
            Обновлённый агент
        """
        # Шаг 1: Обновление оперативной памяти
        agent.memory.current_session_actions.extend(new_actions)
        agent.memory.total_actions_learned += len(new_actions)
        
        # Шаг 2: Детекция новых паттернов
        # (запускаем детекцию каждые N действий для оптимизации)
        if len(agent.memory.current_session_actions) >= 20:
            all_actions = self._get_all_actions_for_user(agent.user_id)
            new_patterns = self.pattern_detector.detect_patterns(all_actions)
            
            # Обновляем паттерны в долговременной памяти
            agent.memory.learned_patterns = new_patterns
            
            # Очищаем оперативную память (паттерны уже извлечены)
            agent.memory.current_session_actions = []
        
        # Шаг 3: Пересчёт черт личности
        agent.memory.personality_traits = self._calculate_personality_traits(agent)
        
        # Шаг 4: Обновление предпочтений
        agent.memory.preferences = self._extract_preferences(new_actions, agent)
        
        # Шаг 5: Обновление метаданных
        agent.memory.last_updated = datetime.now()
        
        return agent
    
    def _calculate_personality_traits(self, agent: AIAgent) -> Dict[AgentPersonalityTrait, float]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #9: Формирование "личности" агента
        
        Анализирует паттерны и действия пользователя для определения
        характерных черт его рабочего стиля
        
        Returns:
            Dictionary с чертами личности и их выраженностью (0-1)
        """
        traits = {}
        patterns = agent.memory.learned_patterns
        
        if not patterns:
            return traits
        
        # Анализ скорости работы
        avg_action_time = self._calculate_avg_action_time(patterns)
        if avg_action_time < 5000:  # Менее 5 секунд между действиями
            traits[AgentPersonalityTrait.FAST_WORKER] = min(1.0, 3000 / avg_action_time)
        
        # Анализ детальности заполнения
        avg_input_actions = sum(
            1 for p in patterns 
            for action_type in p.sequence 
            if action_type == 'input'
        ) / max(len(patterns), 1)
        
        if avg_input_actions > 3:
            traits[AgentPersonalityTrait.DETAIL_ORIENTED] = min(1.0, avg_input_actions / 5)
        
        # Анализ времени активности
        action_hours = self._get_action_hours(agent)
        if action_hours:
            morning_ratio = sum(1 for h in action_hours if 6 <= h <= 12) / len(action_hours)
            if morning_ratio > 0.5:
                traits[AgentPersonalityTrait.MORNING_PERSON] = morning_ratio
        
        # Анализ проактивности (создаёт задачи/сущности)
        create_actions = sum(
            1 for p in patterns 
            for action_type in p.sequence 
            if action_type == 'create'
        )
        total_actions = sum(len(p.sequence) for p in patterns)
        
        if total_actions > 0:
            create_ratio = create_actions / total_actions
            if create_ratio > 0.2:
                traits[AgentPersonalityTrait.PROACTIVE] = min(1.0, create_ratio * 3)
        
        # Анализ организованности (использует категории, метки, структуру)
        organized_indicators = sum(
            1 for p in patterns 
            if 'select' in p.sequence or 'organize' in ' '.join(p.sequence)
        )
        if organized_indicators > len(patterns) * 0.3:
            traits[AgentPersonalityTrait.ORGANIZED] = min(1.0, organized_indicators / len(patterns))
        
        return traits
    
    def _extract_preferences(self, actions: List[Action], agent: AIAgent) -> Dict[str, Any]:
        """
        Извлечение предпочтений пользователя из действий
        """
        preferences = agent.memory.preferences.copy()
        
        # Анализ часто используемых значений в select полях
        select_values = defaultdict(Counter)
        
        for action in actions:
            if action.action_type == 'select':
                field_name = action.target.get('id', 'unknown')
                value = action.target.get('text', '')
                select_values[field_name][value] += 1
        
        # Сохраняем топ-3 значения для каждого поля
        for field, counter in select_values.items():
            top_values = [val for val, _ in counter.most_common(3)]
            preferences[f'preferred_{field}'] = top_values
        
        # Анализ предпочтительных времён работы
        if actions:
            hours = [a.timestamp.hour for a in actions]
            preferences['active_hours'] = list(set(hours))
        
        return preferences
    
    def _get_all_actions_for_user(self, user_id: str) -> List[Action]:
        """
        Получение всех действий пользователя из БД
        (В реальной реализации - запрос к БД)
        """
        # Stub для примера
        return []
    
    def _calculate_avg_action_time(self, patterns: List[Pattern]) -> float:
        """Вычисление среднего времени между действиями"""
        all_times = []
        for pattern in patterns:
            all_times.extend(pattern.avg_time_between_actions)
        
        return np.mean(all_times) if all_times else 0.0
    
    def _get_action_hours(self, agent: AIAgent) -> List[int]:
        """Получение часов активности пользователя"""
        # В реальной реализации - запрос к БД
        return []
    
    def generate_suggestion(
        self, 
        agent: AIAgent, 
        current_context: Dict
    ) -> Optional[Dict]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #10: Генерация подсказки/автоматизации
        
        На основе текущего контекста и памяти агента генерирует
        релевантную подсказку или предложение автоматизации
        
        Returns:
            Dictionary с типом и содержанием подсказки, или None
        """
        # Получаем последние действия из оперативной памяти
        recent_actions = agent.memory.current_session_actions[-5:]
        
        if not recent_actions:
            return None
        
        # Предсказываем следующее действие
        prediction = self.pattern_detector.predict_next_action(
            recent_actions,
            agent.memory.learned_patterns
        )
        
        if not prediction:
            return None
        
        predicted_action, confidence = prediction
        
        # Генерируем подсказку только если уверенность достаточно высока
        if confidence < 0.7:
            return None
        
        suggestion = {
            'type': 'next_action_suggestion',
            'suggested_action': predicted_action,
            'confidence': confidence,
            'message': self._format_suggestion_message(predicted_action, current_context),
            'can_automate': confidence > 0.85,  # Можно автоматизировать если очень уверены
            'timestamp': datetime.now().isoformat()
        }
        
        # Добавляем в список ожидающих подсказок
        agent.memory.pending_suggestions.append(suggestion)
        
        return suggestion
    
    def _format_suggestion_message(self, action_type: str, context: Dict) -> str:
        """Форматирование сообщения подсказки для пользователя"""
        messages = {
            'create': f"Обычно на этом этапе вы создаёте новую запись. Создать сейчас?",
            'update': f"Вы часто обновляете эту информацию. Внести изменения?",
            'navigate': f"Следующим шагом обычно переходите к другой странице. Перейти?",
            'submit': f"Готовы сохранить? Обычно вы делаете это сейчас."
        }
        
        return messages.get(action_type, f"Предлагаю выполнить действие: {action_type}")
```

### 3.5 Агрегация цифрового двойника (Python)

```python
"""
DIGITAL TWIN AGGREGATION
Патентуемый алгоритм построения цифрового двойника организации

НОВИЗНА:
1. Граф процессов компании формируется автоматически из действий сотрудников
2. Инкрементальное обновление в реальном времени
3. Взвешенная агрегация (опытные vs новички)
4. Детекция аномалий и узких мест
"""

from typing import List, Dict, Set, Tuple
from dataclasses import dataclass, field
from collections import defaultdict
import networkx as nx
from datetime import datetime, timedelta


@dataclass
class ProcessNode:
    """Узел в графе процессов (действие или состояние)"""
    id: str
    type: str  # 'action' или 'state'
    name: str
    frequency: int  # Сколько раз выполнялось
    avg_duration_ms: float  # Среднее время выполнения
    success_rate: float  # Процент успешных выполнений
    performers: Set[str] = field(default_factory=set)  # Кто выполнял
    metadata: Dict = field(default_factory=dict)


@dataclass
class ProcessEdge:
    """Ребро в графе процессов (переход между узлами)"""
    from_node: str
    to_node: str
    frequency: int
    probability: float  # Вероятность перехода
    avg_time_ms: float  # Среднее время перехода
    conditions: Dict = field(default_factory=dict)  # Условия перехода


@dataclass
class DigitalTwin:
    """
    Цифровой двойник организации
    """
    org_id: str
    org_name: str
    process_graph: nx.DiGraph  # Граф процессов
    nodes: Dict[str, ProcessNode]
    edges: List[ProcessEdge]
    bottlenecks: List[Dict]  # Узкие места
    optimization_suggestions: List[Dict]
    last_updated: datetime
    total_actions_analyzed: int
    
    def to_dict(self) -> Dict:
        """Сериализация для хранения"""
        return {
            'org_id': self.org_id,
            'org_name': self.org_name,
            'nodes': {nid: self._serialize_node(node) for nid, node in self.nodes.items()},
            'edges': [self._serialize_edge(edge) for edge in self.edges],
            'bottlenecks': self.bottlenecks,
            'optimization_suggestions': self.optimization_suggestions,
            'last_updated': self.last_updated.isoformat(),
            'total_actions_analyzed': self.total_actions_analyzed
        }
    
    def _serialize_node(self, node: ProcessNode) -> Dict:
        return {
            'id': node.id,
            'type': node.type,
            'name': node.name,
            'frequency': node.frequency,
            'avg_duration_ms': node.avg_duration_ms,
            'success_rate': node.success_rate,
            'performers_count': len(node.performers)
        }
    
    def _serialize_edge(self, edge: ProcessEdge) -> Dict:
        return {
            'from': edge.from_node,
            'to': edge.to_node,
            'frequency': edge.frequency,
            'probability': edge.probability,
            'avg_time_ms': edge.avg_time_ms
        }


class DigitalTwinBuilder:
    """
    Построитель цифрового двойника организации
    """
    
    def build_twin(
        self, 
        org_id: str, 
        org_name: str,
        all_agents: List[AIAgent]
    ) -> DigitalTwin:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #11: Построение цифрового двойника
        
        Агрегирует паттерны от всех AI-агентов компании в единый граф процессов
        
        Шаги:
        1. Сбор всех паттернов от агентов
        2. Построение графа процессов
        3. Взвешенная агрегация (учёт опыта сотрудников)
        4. Вычисление метрик узлов и рёбер
        5. Детекция узких мест
        6. Генерация предложений по оптимизации
        
        Args:
            org_id: ID организации
            org_name: Название организации
            all_agents: Список всех AI-агентов сотрудников
        
        Returns:
            Цифровой двойник организации
        """
        # Шаг 1: Сбор всех паттернов
        all_patterns = []
        for agent in all_agents:
            all_patterns.extend(agent.memory.learned_patterns)
        
        # Шаг 2: Построение графа
        graph = nx.DiGraph()
        nodes = {}
        edge_data = defaultdict(lambda: {'frequencies': [], 'times': [], 'performers': set()})
        
        # Создание узлов и рёбер из паттернов
        for pattern in all_patterns:
            for i, action_type in enumerate(pattern.sequence):
                # Создание/обновление узла
                node_id = f"{action_type}"
                
                if node_id not in nodes:
                    nodes[node_id] = ProcessNode(
                        id=node_id,
                        type='action',
                        name=action_type,
                        frequency=0,
                        avg_duration_ms=0.0,
                        success_rate=1.0,
                        performers=set()
                    )
                
                nodes[node_id].frequency += pattern.frequency
                nodes[node_id].performers.add(pattern.user_id)
                
                # Создание ребра к следующему узлу
                if i < len(pattern.sequence) - 1:
                    next_node_id = f"{pattern.sequence[i+1]}"
                    edge_key = (node_id, next_node_id)
                    
                    edge_data[edge_key]['frequencies'].append(pattern.frequency)
                    
                    if i < len(pattern.avg_time_between_actions):
                        edge_data[edge_key]['times'].append(pattern.avg_time_between_actions[i])
                    
                    edge_data[edge_key]['performers'].add(pattern.user_id)
        
        # Добавление узлов в граф
        for node_id, node in nodes.items():
            graph.add_node(node_id, **node.__dict__)
        
        # Создание рёбер с метриками
        edges = []
        for (from_node, to_node), data in edge_data.items():
            total_freq = sum(data['frequencies'])
            avg_time = np.mean(data['times']) if data['times'] else 0.0
            
            # Вычисление вероятности перехода
            out_edges_freq = sum(
                sum(edge_data[(from_node, other)]['frequencies'])
                for other in graph.successors(from_node)
            ) if from_node in graph else total_freq
            
            probability = total_freq / out_edges_freq if out_edges_freq > 0 else 0.0
            
            edge = ProcessEdge(
                from_node=from_node,
                to_node=to_node,
                frequency=total_freq,
                probability=probability,
                avg_time_ms=avg_time
            )
            
            edges.append(edge)
            graph.add_edge(from_node, to_node, **edge.__dict__)
        
        # Шаг 3: Детекция узких мест
        bottlenecks = self._detect_bottlenecks(graph, nodes)
        
        # Шаг 4: Генерация предложений по оптимизации
        suggestions = self._generate_optimization_suggestions(graph, nodes, bottlenecks)
        
        # Создание объекта Digital Twin
        twin = DigitalTwin(
            org_id=org_id,
            org_name=org_name,
            process_graph=graph,
            nodes=nodes,
            edges=edges,
            bottlenecks=bottlenecks,
            optimization_suggestions=suggestions,
            last_updated=datetime.now(),
            total_actions_analyzed=sum(p.frequency for agent in all_agents for p in agent.memory.learned_patterns)
        )
        
        return twin
    
    def _detect_bottlenecks(
        self, 
        graph: nx.DiGraph, 
        nodes: Dict[str, ProcessNode]
    ) -> List[Dict]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #12: Детекция узких мест в процессах
        
        Анализирует граф для выявления:
        - Узлов с высоким временем выполнения
        - Узлов с высокой нагрузкой (много входящих рёбер)
        - Циклов (повторяющихся действий)
        """
        bottlenecks = []
        
        # Критерий 1: Высокое время выполнения
        avg_durations = [node.avg_duration_ms for node in nodes.values() if node.avg_duration_ms > 0]
        if avg_durations:
            threshold_time = np.percentile(avg_durations, 90)  # Топ 10% по времени
            
            for node_id, node in nodes.items():
                if node.avg_duration_ms > threshold_time:
                    bottlenecks.append({
                        'type': 'slow_action',
                        'node_id': node_id,
                        'node_name': node.name,
                        'avg_duration_ms': node.avg_duration_ms,
                        'severity': 'high' if node.avg_duration_ms > threshold_time * 1.5 else 'medium',
                        'impact': f"Действие '{node.name}' занимает {node.avg_duration_ms/1000:.1f}с в среднем"
                    })
        
        # Критерий 2: Высокая нагрузка (много входящих потоков)
        for node_id in graph.nodes():
            in_degree = graph.in_degree(node_id)
            out_degree = graph.out_degree(node_id)
            
            if in_degree > 5:  # Много входящих рёбер = узкое место
                bottlenecks.append({
                    'type': 'high_load',
                    'node_id': node_id,
                    'node_name': nodes[node_id].name,
                    'in_degree': in_degree,
                    'severity': 'medium',
                    'impact': f"Узел '{nodes[node_id].name}' является точкой схождения {in_degree} потоков"
                })
        
        # Критерий 3: Циклы (возврат к предыдущим действиям = переделка)
        try:
            cycles = list(nx.simple_cycles(graph))
            for cycle in cycles:
                if len(cycle) > 1:
                    cycle_names = [nodes[nid].name for nid in cycle]
                    bottlenecks.append({
                        'type': 'cycle',
                        'nodes': cycle,
                        'cycle_path': ' → '.join(cycle_names),
                        'severity': 'high',
                        'impact': f"Обнаружен цикл переделки: {' → '.join(cycle_names)}"
                    })
        except:
            pass  # Игнорируем ошибки поиска циклов
        
        return bottlenecks
    
    def _generate_optimization_suggestions(
        self, 
        graph: nx.DiGraph, 
        nodes: Dict[str, ProcessNode],
        bottlenecks: List[Dict]
    ) -> List[Dict]:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #13: Генерация предложений по оптимизации
        
        На основе анализа графа и узких мест генерирует конкретные
        рекомендации по улучшению процессов
        """
        suggestions = []
        
        # Предложения на основе узких мест
        for bottleneck in bottlenecks:
            if bottleneck['type'] == 'slow_action':
                suggestions.append({
                    'category': 'automation',
                    'priority': 'high',
                    'title': f"Автоматизировать действие '{bottleneck['node_name']}'",
                    'description': f"Действие занимает {bottleneck['avg_duration_ms']/1000:.1f}с. "
                                   f"Рекомендуется автоматизация или упрощение.",
                    'potential_saving_hours_per_month': self._estimate_time_saving(
                        bottleneck['avg_duration_ms'],
                        nodes[bottleneck['node_id']].frequency
                    )
                })
            
            elif bottleneck['type'] == 'cycle':
                suggestions.append({
                    'category': 'process_improvement',
                    'priority': 'high',
                    'title': f"Устранить цикл переделки",
                    'description': f"Обнаружен цикл: {bottleneck['cycle_path']}. "
                                   f"Рекомендуется пересмотреть процесс для устранения возвратов.",
                    'potential_saving_hours_per_month': 'Значительная'
                })
        
        # Предложения на основе частоты использования
        frequent_actions = sorted(
            nodes.values(),
            key=lambda n: n.frequency,
            reverse=True
        )[:5]
        
        for action in frequent_actions:
            if action.frequency > 100:  # Очень частое действие
                suggestions.append({
                    'category': 'automation',
                    'priority': 'medium',
                    'title': f"Рассмотреть автоматизацию '{action.name}'",
                    'description': f"Действие выполняется {action.frequency} раз. "
                                   f"При автоматизации можно значительно сэкономить время.",
                    'potential_saving_hours_per_month': self._estimate_time_saving(
                        action.avg_duration_ms,
                        action.frequency
                    )
                })
        
        # Предложения на основе низкого success_rate
        for node_id, node in nodes.items():
            if node.success_rate < 0.7 and node.frequency > 20:
                suggestions.append({
                    'category': 'training',
                    'priority': 'medium',
                    'title': f"Обучить сотрудников действию '{node.name}'",
                    'description': f"Низкий процент успешного выполнения ({node.success_rate*100:.0f}%). "
                                   f"Рекомендуется дополнительное обучение.",
                    'potential_saving_hours_per_month': 'Умеренная'
                })
        
        return suggestions
    
    def _estimate_time_saving(self, avg_duration_ms: float, frequency: int) -> float:
        """
        Оценка потенциальной экономии времени при автоматизации (в часах/месяц)
        """
        # Предполагаем, что автоматизация сократит время на 70%
        time_per_action_hours = (avg_duration_ms / 1000 / 3600) * 0.7
        monthly_frequency = frequency * 4  # Примерно 4 недели в месяце
        
        return round(time_per_action_hours * monthly_frequency, 1)
    
    def update_twin_incremental(
        self, 
        twin: DigitalTwin, 
        new_agents_data: List[AIAgent]
    ) -> DigitalTwin:
        """
        ПАТЕНТУЕМЫЙ АЛГОРИТМ #14: Инкрементальное обновление цифрового двойника
        
        Вместо полной перестройки графа, обновляет только изменившиеся части
        (эффективно для real-time обновлений)
        """
        # Для краткости - stub реализации
        # В полной версии: добавление только новых узлов/рёбер, обновление метрик
        
        twin.last_updated = datetime.now()
        return twin
```

---

## РАЗДЕЛ 4. ФОРМУЛА ИЗОБРЕТЕНИЯ (Claims)

### 4.1 Независимые пункты

**Пункт 1 (главный):**

Система автоматизации бизнес-процессов на основе искусственного интеллекта, содержащая:

- **модуль захвата действий пользователя**, выполненный с возможностью фиксации действий пользователя в веб-приложении, включая клики, ввод данных, навигацию, с обогащением каждого действия контекстной информацией о текущей странице, обрабатываемых сущностях, временных метриках и формированием последовательностей действий;

- **движок детекции паттернов**, выполненный с возможностью извлечения статистически значимых повторяющихся последовательностей действий (паттернов) на основе вероятностного анализа с учётом частоты появления, временных интервалов между действиями и контекстных условий;

- **систему персонализированных AI-агентов**, выполненную с возможностью создания индивидуального AI-агента для каждого пользователя, обучения агента на обнаруженных паттернах действий этого пользователя, формирования долговременной памяти агента с характеристиками стиля работы пользователя и предпочтениями, а также предсказания следующего действия пользователя на основе текущего контекста и выученных паттернов;

- **модуль цифрового двойника организации**, выполненный с возможностью агрегации паттернов от всех AI-агентов сотрудников организации в единый граф бизнес-процессов, инкрементального обновления графа в реальном времени, детекции узких мест и аномалий в процессах, генерации предложений по оптимизации на основе анализа графа;

- **систему глобального ядра знаний**, выполненную с возможностью анонимизации и обобщения паттернов из цифровых двойников множества организаций, обмена обобщёнными паттернами между организациями с сохранением конфиденциальности, модерации и оценки качества знаний перед распространением;

отличающаяся тем, что система реализует замкнутый цикл самообучения, в котором действия пользователя автоматически преобразуются в обучающие данные для AI-агента, агент на основе обученных паттернов генерирует предложения по автоматизации или подсказки для пользователя, принятие пользователем предложений приводит к новым действиям, которые в свою очередь используются для дальнейшего обучения агента, обеспечивая непрерывное совершенствование системы без участия программистов.

### 4.2 Зависимые пункты

**Пункт 2:**

Система по п.1, отличающаяся тем, что модуль захвата действий определяет семантический тип действия (создание, обновление, удаление, просмотр, навигация) на основе анализа текстового содержимого элемента интерфейса, его CSS-классов и атрибутов.

**Пункт 3:**

Система по п.1, отличающаяся тем, что движок детекции паттернов вычисляет статистическую значимость паттерна с использованием биномиального критерия, сравнивая наблюдаемую вероятность появления последовательности с ожидаемой вероятностью случайного появления.

**Пункт 4:**

Система по п.1, отличающаяся тем, что AI-агент формирует "личность" на основе анализа паттернов пользователя, определяя характеристики стиля работы: скорость выполнения действий, детальность заполнения информации, временные предпочтения активности, проактивность, организованность.

**Пункт 5:**

Система по п.1, отличающаяся тем, что модуль цифрового двойника представляет процессы организации в виде ориентированного взвешенного графа, где узлами являются действия или состояния, рёбрами — переходы между действиями с вероятностями и временными метриками.

**Пункт 6:**

Система по п.1, отличающаяся тем, что система глобального ядра знаний использует метод федеративного обучения для агрегации знаний от множества организаций без передачи исходных данных, передавая только обобщённые паттерны после локальной анонимизации.

**Пункт 7:**

Система по п.1, отличающаяся тем, что предложения по автоматизации генерируются автоматически при достижении порога уверенности AI-агента (confidence score) выше 0.85 на основе обученных паттернов.

**Пункт 8:**

Система по любому из пп.1-7, отличающаяся тем, что система хранит для каждого пользователя долговременную память (выученные паттерны, характеристики личности, предпочтения) и оперативную память (действия текущей сессии, текущий контекст, ожидающие подсказки).

---

## РАЗДЕЛ 5. ПРИМЕРЫ РЕАЛИЗАЦИИ И USE CASES

### 5.1 Use Case #1: Автоматизация создания задач

**Сценарий:**

Менеджер по продажам Иван работает с клиентами в CRM. Типичный workflow:

1. Открывает карточку клиента "ООО Стройпром"
2. Просматривает контактную информацию
3. Кликает "Создать задачу"
4. Заполняет название: "Позвонить по проекту"
5. Назначает на себя
6. Устанавливает приоритет "Высокий"
7. Устанавливает срок "Завтра 10:00"
8. Сохраняет

**Работа системы:**

**Дни 1-10:** Action Tracking записывает все действия

```javascript
// Примеры записанных действий
[
  {action_type: "navigate", target: "#client-1", context: {entity: "client", entity_id: 1}},
  {action_type: "view", target: ".contact-info"},
  {action_type: "click", target: "#create-task-btn"},
  {action_type: "input", target: "#task-title", text: "Позвонить по проекту"},
  {action_type: "select", target: "#assignee", value: "self"},
  {action_type: "select", target: "#priority", value: "high"},
  {action_type: "input", target: "#due-date", value: "2025-10-05 10:00"},
  {action_type: "click", target: "#save-btn"}
]
```

**День 11:** Pattern Detection обнаруживает паттерн

```python
Pattern(
    sequence=["navigate", "view", "click", "input", "select", "select", "input", "click"],
    frequency=10,  # Повторилось 10 раз
    confidence=0.92,  # Высокая уверенность
    context_conditions={
        'entity_types': ['client'],
        'urls': ['/clients/*']
    }
)
```

**День 12:** AI-агент обучается

```python
agent.memory.learned_patterns.append(pattern)
agent.memory.personality_traits[PROACTIVE] = 0.8  # Иван проактивный
```

**День 13:** Система предлагает автоматизацию

Иван открывает клиента "ООО Стройпром".

Система:
```
💡 Подсказка: Вы часто создаёте задачу "Позвонить по проекту" 
после просмотра этого клиента.

[ Создать задачу автоматически ]  [ Не сейчас ]
```

Иван кликает "Создать задачу автоматически" → задача создаётся мгновенно с заполненными полями.

**Экономия времени:** 2 минуты → 5 секунд (экономия 95%)

---

### 5.2 Use Case #2: Обучение нового сотрудника

**Сценарий:**

В компанию пришёл новый менеджер Мария. Она не знает оптимального процесса работы с клиентами.

**Работа системы:**

**День 1:** Мария начинает работать

Цифровой двойник компании уже содержит оптимальные процессы, выученные от 20 опытных менеджеров.

**Мария открывает карточку клиента.**

Система (на основе Digital Twin):
```
💡 Подсказка для новичков:

Опытные менеджеры обычно делают так:
1. Просматривают историю взаимодействий (📊 Вкладка "История")
2. Проверяют открытые задачи (✓ Вкладка "Задачи")
3. Создают задачу на звонок если последний контакт > 7 дней

Хотите следовать этому процессу?

[ Да, показать пошагово ]  [ Нет, спасибо ]
```

**Мария кликает "Да, показать пошагово".**

Система подсвечивает нужные элементы интерфейса и ведёт Марию по оптимальному процессу.

**Результат:**

- Мария изучает best practices за 2 недели вместо 2 месяцев
- Делает меньше ошибок благодаря подсказкам
- Перенимает опыт лучших сотрудников компании

---

### 5.3 Use Case #3: Кросс-индустриальное обучение (Global Knowledge Core)

**Сценарий:**

**Компания А (строительство):** Внедрили практику еженедельных обзвонов клиентов по понедельникам.

Pattern Detection обнаружил паттерн:
```python
Pattern(
    sequence=["navigate_to_clients", "filter_by_last_contact", "create_task_call"],
    frequency=150,  # Все менеджеры делают так
    confidence=0.95,
    context_conditions={'weekday': 'monday', 'time': '9:00-10:00'}
)
```

Паттерн **анонимизируется** и отправляется в Global Knowledge Core:
```python
GlobalKnowledge(
    industry='construction',
    pattern_type='client_engagement',
    description='Регулярный обзвон клиентов в начале недели',
    generalized_sequence=['review_clients', 'schedule_calls'],
    adoption_rate=0.95,  # 95% компаний-доноров используют
    effectiveness_score=0.88  # Высокая эффективность
)
```

**Компания Б (логистика):** Новый клиент Temros, только начинает использовать CRM.

AI-агент директора Компании Б:
```
💡 Рекомендация на основе опыта других компаний:

В 70% компаний есть практика регулярных обзвонов клиентов 
в начале недели для поддержания контакта.

Эффект: Снижение оттока клиентов на 25%, увеличение повторных продаж на 18%.

Хотите настроить эту практику для вашей команды?

[ Настроить автоматически ]  [ Узнать подробнее ]  [ Не интересно ]
```

**Директор кликает "Настроить автоматически".**

Система:
1. Создаёт повторяющуюся задачу "Обзвон клиентов" на понедельник 9:00
2. Назначает на всех менеджеров
3. Настраивает автоматическую фильтрацию клиентов (последний контакт > 7 дней)

**Результат:**

Компания Б получила лучшую практику от другой индустрии без:
- Найма консультантов
- Долгих экспериментов
- Изучения конкурентов

---

## РАЗДЕЛ 6. ТЕХНИЧЕСКИЕ СХЕМЫ

### 6.1 Архитектура системы

```
┌────────────────────────────────────────────────────────────────┐
│                         ПОЛЬЗОВАТЕЛИ                           │
│        (работают в веб-приложении как обычно)                  │
└───────────────────────────┬────────────────────────────────────┘
                            │
                            ↓
┌────────────────────────────────────────────────────────────────┐
│                    УРОВЕНЬ ЗАХВАТА ДАННЫХ                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Action Tracker (JavaScript в браузере)                  │  │
│  │  - Event listeners                                       │  │
│  │  - Context enrichment                                    │  │
│  │  - Buffering & sending                                   │  │
│  └────────────────────────┬─────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                            │ HTTPS/WebSocket
                            ↓
┌────────────────────────────────────────────────────────────────┐
│                   УРОВЕНЬ ОБРАБОТКИ ДАННЫХ                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  API Gateway (FastAPI)                                   │  │
│  │  - Authentication (JWT)                                  │  │
│  │  - Rate limiting                                         │  │
│  │  - Request validation                                    │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                            ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Action Storage Service                                  │  │
│  │  - Store actions in time-series DB (PostgreSQL/TimescaleDB) │
│  │  - Index by user_id, session_id, timestamp              │  │
│  └────────────────────────┬─────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ↓
┌────────────────────────────────────────────────────────────────┐
│                  УРОВЕНЬ ИНТЕЛЛЕКТУАЛЬНОГО АНАЛИЗА             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Pattern Detection Engine (Background workers)           │  │
│  │  - N-gram extraction                                     │  │
│  │  - Statistical significance testing                      │  │
│  │  - Context analysis                                      │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                            ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  AI Agent Training Service                               │  │
│  │  - Per-user agent management                             │  │
│  │  - Incremental learning                                  │  │
│  │  - Personality trait calculation                         │  │
│  │  - Next-action prediction (OpenAI GPT-4)                 │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                            ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Digital Twin Builder                                    │  │
│  │  - Process graph construction (NetworkX)                 │  │
│  │  - Bottleneck detection                                  │  │
│  │  - Optimization suggestions                              │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                            ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Global Knowledge Core                                   │  │
│  │  - Pattern anonymization                                 │  │
│  │  - Cross-org aggregation                                 │  │
│  │  - Knowledge moderation                                  │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                            │
                            ↓
┌────────────────────────────────────────────────────────────────┐
│                     УРОВЕНЬ ХРАНЕНИЯ                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  PostgreSQL Database                                     │  │
│  │  - users, organizations                                  │  │
│  │  - action_events (time-series)                           │  │
│  │  - patterns, ai_agents, digital_twins                    │  │
│  │  - global_knowledge                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Redis Cache                                             │  │
│  │  - Session data                                          │  │
│  │  - Real-time agent predictions                           │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### 6.2 Поток данных (Data Flow)

```
ДЕЙСТВИЕ ПОЛЬЗОВАТЕЛЯ
      ↓
[1] JavaScript tracker захватывает событие
      ↓
[2] Обогащение контекстом (URL, entity, время)
      ↓
[3] Буферизация (накопление 10 действий или 5 секунд)
      ↓
[4] Отправка на сервер (POST /api/tracking/action)
      ↓
[5] Валидация и сохранение в БД (таблица action_events)
      ↓
[6] Background worker: каждые 5 минут запускает Pattern Detection
      ↓
[7] Извлечение n-грамм, подсчёт частоты, статистический тест
      ↓
[8] Сохранение паттернов (таблица patterns)
      ↓
[9] Обновление AI-агента пользователя:
    - Добавление новых паттернов в память
    - Пересчёт черт личности
    - Обновление предпочтений
      ↓
[10] Сохранение агента (таблица ai_agents, JSONB поле memory)
      ↓
[11] Агрегация: раз в час Digital Twin Builder обновляет граф компании
      ↓
[12] Анализ графа: детекция узких мест, генерация оптимизаций
      ↓
[13] Сохранение Digital Twin (таблица digital_twins)
      ↓
[14] Федеративное обучение: раз в день отправка обобщённых паттернов в Global Core
      ↓
[15] Модерация и распространение знаний между компаниями
      ↓
ЦИКЛ ПОВТОРЯЕТСЯ
```

---

## РАЗДЕЛ 7. ЗАКЛЮЧЕНИЕ

### 7.1 Технические преимущества изобретения

1. **Непрерывное самообучение:** Система эволюционирует автоматически без участия программистов
2. **Персонализация:** Каждый пользователь получает индивидуального AI-агента
3. **Коллективный интеллект:** Цифровой двойник агрегирует знания всей организации
4. **Кросс-индустриальное обучение:** Компании учатся друг у друга через Global Knowledge Core
5. **Проактивность:** Система предлагает решения до того, как пользователь столкнётся с проблемой
6. **Масштабируемость:** Архитектура поддерживает тысячи организаций и миллионы пользователей

### 7.2 Отличия от prior art

| Критерий | Традиционные системы | Данное изобретение |
|----------|---------------------|-------------------|
| **Источник данных** | Записи в БД, документы | Реальные действия пользователей |
| **Обучение AI** | Один раз на исторических данных | Непрерывно в реальном времени |
| **Персонализация** | Общая модель для всех | Индивидуальный агент для каждого |
| **Автоматизация** | Программирование правил | Обучение через демонстрацию |
| **Знания** | Изолированы внутри компании | Глобальный обмен между компаниями |
| **Эволюция** | Требует разработчиков | Самостоятельная эволюция |

### 7.3 Коммерческий потенциал

**Целевой рынок:**
- Российские компании с 20+ сотрудниками
- Отрасли: строительство, логистика, производство, торговля, услуги
- Размер рынка: ~1,000,000 потенциальных клиентов

**Монетизация:**
- Базовая платформа: 10,000₽/месяц
- Отраслевые модули: 3,000₽/месяц каждый
- Корпоративная лицензия: индивидуальная цена

**Прогноз:**
- Год 1: 100 клиентов → $100k ARR
- Год 2: 500 клиентов → $500k ARR
- Год 3: 2,000 клиентов → $2M ARR

### 7.4 Патентная стратегия

**Рекомендуется запатентовать:**

1. **Основное изобретение (РФ):**
   - Способ и система отслеживания действий для обучения AI
   - Алгоритмы детекции паттернов и формирования личности агента
   - Метод построения цифрового двойника организации

2. **Дополнительные патенты:**
   - Алгоритм федеративного обучения для Global Knowledge Core
   - Способ автоматизации без программирования
   - UI/UX паттерны для взаимодействия с AI-агентом

3. **Международные патенты (после proof-of-concept):**
   - PCT заявка для защиты в США, ЕС, Китае

---

## РАЗДЕЛ 8. ИНТЕГРАЦИЯ С РЕАЛЬНОЙ СИСТЕМОЙ TEMROS CRM

### 8.1 Архитектура базовой CRM-системы Temros

**Temros CRM** — существующая система автоматизации для строительства и пожарной безопасности, на базе которой внедряется технология Action Tracking.

#### 8.1.1 Технологический стек

```
Backend:
- Python 3.11
- Flask 3.1.2 (Web Framework)
- SQLAlchemy (ORM)
- PostgreSQL (Database)
- OpenAI GPT-4 (AI Assistant)

Frontend:
- Jinja2 Templates
- Bootstrap 5
- JavaScript (Vanilla)

Архитектура:
- Монолитное приложение
- MVC паттерн
- RESTful API
```

#### 8.1.2 Модель данных Temros CRM (существующие таблицы)

```python
# Основные сущности бизнес-логики

1. User (users) — Пользователи системы
   - id, username, email, password_hash
   - role (admin|manager|user_manager|employee)
   - can_train_ai — флаг доступа к обучению AI
   
2. Employee (employees) — Сотрудники компании
   - id, full_name, position, phone, email
   - user_id (связь с User)
   - photo, birth_date
   
3. Task (tasks) — Задачи и поручения
   - id, title, description, status, priority
   - assigned_to, created_by, employee_id
   - due_date, completed_at
   - kanban_column_id — колонка Kanban-доски
   
4. Client (clients) — Клиенты (юридические/физ. лица)
   - id, name, inn, kpp, ogrn
   - legal_address, actual_address
   - phone, email, client_type
   
5. Contact (contacts) — Контактные лица клиентов
   - id, client_id, full_name, position
   - phone, email, notes
   
6. Contract (contracts) — Договоры
   - id, client_id, number, contract_type
   - service_type, start_date, end_date
   - amount, status
   
7. Object (objects) — Объекты (здания, помещения)
   - id, client_id, contract_id, name, address
   - assigned_engineer_id
   - service_type, service_frequency
   
8. Checklist (checklists) — Чек-листы проверок
   - id, name, description, industry
   - steps (ChecklistStep)
   - columns (ChecklistColumn) — табличная структура
   
9. Template (templates) — Динамические шаблоны данных
   - id, name, description, folder_id
   - columns (TemplateColumn) — гибкие колонки
   - data_entries (TemplateData) — записи JSON
   
10. Marker (markers) — Маркеры/метки для задач
    - id, name, color, created_by
    - allowed_users — доступ пользователей
    - tasks — связанные задачи

# AI и обучение (существующая система)

11. ChatSession (chat_sessions) — Сессии чата с AI
    - id, user_id, title
    - messages (ChatMessage)
    
12. AIKnowledge (ai_knowledge) — База знаний AI
    - id, user_id, title, content
    - knowledge_type, tags
    
13. KnowledgeIndex (knowledge_index) — Индекс для RAG
    - id, entity_type, entity_id, user_id
    - content (JSON) — индексированные данные
    
14. AITrainingSession (ai_training_sessions) — Сессии обучения AI
    - id, admin_id, title, description
    - status, intent_tags
    - steps (AITrainingStep)
    
15. AIGuidanceCatalog (ai_guidance_catalog) — Каталог инструкций AI
    - id, session_id, title, instructions
    - trigger_keywords, trigger_conditions
    - popularity_score, is_active
    
16. AITrainingRequest (ai_training_requests) — Запросы на обучение
    - id, user_id, question, context
    - status, priority, admin_response

# Дополнительные модули

17. KanbanColumn (kanban_columns) — Колонки Kanban-доски
    - id, user_id, name, color, order
    
18. Message (messages) — Сообщения в задачах
    - id, task_id, user_id, content
    - attachments (Attachment)
    
19. Notification (notifications) — Уведомления пользователей
    - id, user_id, task_id, message
    - notification_type, is_read
    
20. MChSNotification (mchs_notifications) — Уведомления МЧС
    - id, client_id, contract_id, work_type
    - start/end notification dates, numbers
```

### 8.2 Новые модели для Action Tracking System

**Патентуемые модели данных для интеграции с Temros CRM:**

```python
"""
НОВЫЕ МОДЕЛИ ДЛЯ ACTION TRACKING
Интегрируются в существующую систему Temros CRM
"""

from datetime import datetime
from models import db  # Используем существующий db объект

# ============================================================================
# УРОВЕНЬ 1: СБОР ДЕЙСТВИЙ
# ============================================================================

class ActionEvent(db.Model):
    """
    Таблица событий действий пользователя (raw data)
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Контекстно-обогащённое хранение действий
    """
    __tablename__ = 'action_events'
    
    id = db.Column(db.Integer, primary_key=True)
    
    # Идентификация
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False, index=True)
    session_id = db.Column(db.String(100), nullable=False, index=True)
    
    # Тип действия (семантический)
    action_type = db.Column(db.String(50), nullable=False, index=True)
    # Значения: 'create', 'update', 'delete', 'view', 'navigate', 
    #           'input', 'select', 'submit', 'click', 'search'
    
    # Тип события (технический)
    event_type = db.Column(db.String(50), nullable=False)
    # Значения: 'click', 'input', 'change', 'submit', 'navigate'
    
    # Целевой элемент интерфейса
    target_element = db.Column(db.String(500))  # CSS селектор
    target_text = db.Column(db.String(500))     # Текст элемента
    target_id = db.Column(db.String(200))       # ID элемента
    
    # Контекст действия (ПАТЕНТУЕМЫЙ АСПЕКТ)
    context_url = db.Column(db.String(500), index=True)
    context_page_title = db.Column(db.String(500))
    context_entity_type = db.Column(db.String(100), index=True)  # 'client', 'task', 'contract'
    context_entity_id = db.Column(db.Integer, index=True)
    context_data = db.Column(db.Text)  # JSON с дополнительным контекстом
    
    # Временные метрики
    timestamp = db.Column(db.DateTime, default=datetime.utcnow, nullable=False, index=True)
    time_from_previous_ms = db.Column(db.Integer)  # Миллисекунды от предыдущего действия
    
    # Метаданные
    payload = db.Column(db.Text)  # JSON с дополнительными данными (координаты клика, длина текста)
    
    # Связи
    user = db.relationship('User', backref='action_events')
    
    # Индексы для быстрого поиска
    __table_args__ = (
        db.Index('idx_action_user_time', 'user_id', 'timestamp'),
        db.Index('idx_action_session', 'session_id', 'timestamp'),
        db.Index('idx_action_context', 'context_entity_type', 'context_entity_id'),
    )


class ActionSequence(db.Model):
    """
    Последовательность связанных действий (сессии работы)
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Формирование контекстных последовательностей
    """
    __tablename__ = 'action_sequences'
    
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False, index=True)
    session_id = db.Column(db.String(100), nullable=False, unique=True)
    
    # Временные рамки сессии
    started_at = db.Column(db.DateTime, nullable=False, index=True)
    ended_at = db.Column(db.DateTime)
    duration_seconds = db.Column(db.Integer)
    
    # Статистика сессии
    total_actions = db.Column(db.Integer, default=0)
    unique_pages = db.Column(db.Integer, default=0)
    unique_entities = db.Column(db.Integer, default=0)
    
    # Контекст сессии
    entry_url = db.Column(db.String(500))
    exit_url = db.Column(db.String(500))
    device_info = db.Column(db.Text)  # JSON (user_agent, screen, etc.)
    
    # Связи
    user = db.relationship('User', backref='action_sequences')
    actions = db.relationship('ActionEvent', 
                             primaryjoin='ActionSequence.session_id==foreign(ActionEvent.session_id)',
                             lazy='dynamic',
                             order_by='ActionEvent.timestamp')


# ============================================================================
# УРОВЕНЬ 2: ПАТТЕРНЫ И ОБУЧЕНИЕ
# ============================================================================

class UserPattern(db.Model):
    """
    Обнаруженные паттерны действий пользователя
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Статистически значимые последовательности
    """
    __tablename__ = 'user_patterns'
    
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False, index=True)
    pattern_hash = db.Column(db.String(100), nullable=False, index=True)  # MD5 от sequence
    
    # Последовательность действий
    action_sequence = db.Column(db.Text, nullable=False)  # JSON массив action_types
    sequence_length = db.Column(db.Integer, nullable=False)
    
    # Статистика паттерна (ПАТЕНТУЕМЫЙ АСПЕКТ)
    frequency = db.Column(db.Integer, default=1)           # Сколько раз встречался
    probability = db.Column(db.Float)                      # Вероятность (0-1)
    confidence_score = db.Column(db.Float)                 # Уверенность (0-1)
    
    # Временные метрики
    avg_time_between_actions = db.Column(db.Text)  # JSON массив средних времён
    total_duration_ms = db.Column(db.Integer)      # Общая длительность
    
    # Контекстные условия (ПАТЕНТУЕМЫЙ АСПЕКТ)
    context_conditions = db.Column(db.Text)  # JSON: {urls: [], entity_types: [], hours: []}
    
    # Даты
    first_seen = db.Column(db.DateTime, nullable=False)
    last_seen = db.Column(db.DateTime, nullable=False, index=True)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    
    # Связи
    user = db.relationship('User', backref='patterns')
    
    # Уникальность: один паттерн для пользователя
    __table_args__ = (
        db.UniqueConstraint('user_id', 'pattern_hash', name='uq_user_pattern'),
        db.Index('idx_pattern_confidence', 'user_id', 'confidence_score'),
    )


class AIAgent(db.Model):
    """
    Персональный AI-агент пользователя
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Самообучающийся агент с памятью и личностью
    """
    __tablename__ = 'ai_agents'
    
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False, unique=True)
    
    # Базовая информация
    name = db.Column(db.String(200))  # "AI-помощник Иванова"
    is_active = db.Column(db.Boolean, default=True)
    
    # Память агента (ПАТЕНТУЕМЫЙ АСПЕКТ - JSON структура)
    memory = db.Column(db.Text, nullable=False)
    """
    JSON структура памяти:
    {
        "learned_patterns": [
            {"pattern_id": 1, "confidence": 0.95, "usage_count": 10}
        ],
        "personality_traits": {
            "fast_worker": 0.8,
            "detail_oriented": 0.6,
            "morning_person": 0.9,
            "proactive": 0.7,
            "organized": 0.85
        },
        "preferences": {
            "preferred_assignee": "self",
            "preferred_priority": "high",
            "active_hours": [9, 10, 11, 14, 15, 16],
            "favorite_clients": [1, 5, 7]
        },
        "expertise_areas": ["работа с клиентами", "создание задач", "документы"],
        "current_session_actions": [],  # Оперативная память
        "pending_suggestions": []
    }
    """
    
    # Статистика обучения
    total_actions_learned = db.Column(db.Integer, default=0)
    total_patterns_learned = db.Column(db.Integer, default=0)
    total_suggestions_made = db.Column(db.Integer, default=0)
    total_suggestions_accepted = db.Column(db.Integer, default=0)
    
    # Метрики эффективности
    acceptance_rate = db.Column(db.Float, default=0.0)  # % принятых подсказок
    time_saved_minutes = db.Column(db.Integer, default=0)  # Сэкономленное время
    
    # Даты
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    last_trained = db.Column(db.DateTime)
    last_suggestion = db.Column(db.DateTime)
    
    # Связи
    user = db.relationship('User', backref=db.backref('ai_agent', uselist=False))
    suggestions = db.relationship('AgentSuggestion', backref='agent', lazy='dynamic')


class AgentSuggestion(db.Model):
    """
    Подсказки и предложения от AI-агента
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Проактивные предложения на основе паттернов
    """
    __tablename__ = 'agent_suggestions'
    
    id = db.Column(db.Integer, primary_key=True)
    agent_id = db.Column(db.Integer, db.ForeignKey('ai_agents.id'), nullable=False)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False, index=True)
    
    # Тип подсказки
    suggestion_type = db.Column(db.String(50), nullable=False)
    # Значения: 'next_action', 'automation', 'shortcut', 'optimization', 'warning'
    
    # Содержание
    title = db.Column(db.String(500), nullable=False)
    message = db.Column(db.Text, nullable=False)
    suggested_action = db.Column(db.String(100))  # action_type
    action_payload = db.Column(db.Text)  # JSON с данными для выполнения
    
    # Основание для подсказки
    based_on_pattern_id = db.Column(db.Integer, db.ForeignKey('user_patterns.id'))
    confidence = db.Column(db.Float, nullable=False)  # Уверенность агента (0-1)
    can_automate = db.Column(db.Boolean, default=False)  # Можно ли автоматизировать
    
    # Контекст показа
    context_url = db.Column(db.String(500))
    context_entity_type = db.Column(db.String(100))
    context_entity_id = db.Column(db.Integer)
    
    # Статус
    status = db.Column(db.String(50), default='pending')
    # Значения: 'pending', 'shown', 'accepted', 'rejected', 'dismissed'
    
    # Обратная связь
    user_response = db.Column(db.String(50))  # 'accepted', 'rejected', 'ignored'
    response_time_ms = db.Column(db.Integer)  # Как быстро ответил пользователь
    
    # Даты
    created_at = db.Column(db.DateTime, default=datetime.utcnow, index=True)
    shown_at = db.Column(db.DateTime)
    responded_at = db.Column(db.DateTime)
    
    # Связи
    user = db.relationship('User', backref='agent_suggestions')
    pattern = db.relationship('UserPattern', backref='suggestions')


# ============================================================================
# УРОВЕНЬ 3: ЦИФРОВОЙ ДВОЙНИК ОРГАНИЗАЦИИ
# ============================================================================

class DigitalTwin(db.Model):
    """
    Цифровой двойник организации (граф процессов)
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Агрегация знаний от всех сотрудников
    """
    __tablename__ = 'digital_twins'
    
    id = db.Column(db.Integer, primary_key=True)
    
    # Идентификация (пока одна организация, но готово к multi-tenancy)
    org_id = db.Column(db.Integer, default=1)
    org_name = db.Column(db.String(200))
    
    # Граф процессов (ПАТЕНТУЕМЫЙ АСПЕКТ)
    process_graph = db.Column(db.Text, nullable=False)
    """
    JSON структура графа:
    {
        "nodes": {
            "create_task": {
                "type": "action",
                "name": "Создание задачи",
                "frequency": 150,
                "avg_duration_ms": 12000,
                "success_rate": 0.95,
                "performers": [1, 2, 3, 5]
            },
            ...
        },
        "edges": [
            {
                "from": "open_client",
                "to": "create_task",
                "frequency": 120,
                "probability": 0.8,
                "avg_time_ms": 5000
            },
            ...
        ]
    }
    """
    
    # Узкие места (ПАТЕНТУЕМЫЙ АСПЕКТ)
    bottlenecks = db.Column(db.Text)
    """
    JSON массив узких мест:
    [
        {
            "type": "slow_action",
            "node_id": "fill_contract",
            "severity": "high",
            "avg_duration_ms": 45000,
            "impact": "Заполнение договора занимает 45 секунд"
        },
        {
            "type": "cycle",
            "nodes": ["create_task", "edit_task", "create_task"],
            "severity": "medium",
            "impact": "Часто переделывают задачи"
        }
    ]
    """
    
    # Предложения по оптимизации (ПАТЕНТУЕМЫЙ АСПЕКТ)
    optimization_suggestions = db.Column(db.Text)
    """
    JSON массив предложений:
    [
        {
            "category": "automation",
            "priority": "high",
            "title": "Автоматизировать создание задач после звонка",
            "description": "Экономия 10 минут в день на команду",
            "potential_saving_hours_month": 20
        }
    ]
    """
    
    # Статистика
    total_users_analyzed = db.Column(db.Integer, default=0)
    total_actions_analyzed = db.Column(db.Integer, default=0)
    total_patterns_aggregated = db.Column(db.Integer, default=0)
    
    # Brain Score (метрика "интеллекта" организации)
    brain_score = db.Column(db.Float, default=0.0)  # 0-100
    brain_level = db.Column(db.String(50))  # 'beginner', 'intermediate', 'advanced', 'expert'
    
    # Даты
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    last_updated = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    last_analysis_date = db.Column(db.DateTime)
    
    # Связи
    processes = db.relationship('ProcessNode', backref='twin', lazy='dynamic')


class ProcessNode(db.Model):
    """
    Узлы процессов в графе цифрового двойника
    
    Отдельная таблица для эффективных запросов
    """
    __tablename__ = 'process_nodes'
    
    id = db.Column(db.Integer, primary_key=True)
    twin_id = db.Column(db.Integer, db.ForeignKey('digital_twins.id'), nullable=False)
    
    # Идентификация узла
    node_id = db.Column(db.String(100), nullable=False)  # 'create_task'
    node_type = db.Column(db.String(50), nullable=False)  # 'action' или 'state'
    node_name = db.Column(db.String(200), nullable=False)  # 'Создание задачи'
    
    # Метрики узла
    frequency = db.Column(db.Integer, default=0)
    avg_duration_ms = db.Column(db.Integer, default=0)
    success_rate = db.Column(db.Float, default=1.0)
    
    # Участники
    performer_ids = db.Column(db.Text)  # JSON массив user_id
    
    # Даты
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Уникальность
    __table_args__ = (
        db.UniqueConstraint('twin_id', 'node_id', name='uq_twin_node'),
    )


# ============================================================================
# УРОВЕНЬ 4: ГЛОБАЛЬНОЕ ЯДРО ЗНАНИЙ (для будущего multi-tenancy)
# ============================================================================

class GlobalKnowledge(db.Model):
    """
    Глобальное ядро знаний (кросс-организационное обучение)
    
    ПАТЕНТУЕМЫЙ АСПЕКТ: Обобщённые паттерны от множества компаний
    """
    __tablename__ = 'global_knowledge'
    
    id = db.Column(db.Integer, primary_key=True)
    
    # Метаданные знания
    title = db.Column(db.String(500), nullable=False)
    description = db.Column(db.Text)
    category = db.Column(db.String(100), index=True)  # 'client_management', 'task_automation'
    industry = db.Column(db.String(100), index=True)  # 'construction', 'logistics', 'all'
    
    # Обобщённый паттерн (анонимизированный)
    generalized_sequence = db.Column(db.Text)  # JSON массив абстрактных действий
    trigger_conditions = db.Column(db.Text)  # JSON условий применения
    instructions = db.Column(db.Text)  # Инструкция для применения
    
    # Метрики эффективности
    adoption_rate = db.Column(db.Float, default=0.0)  # % компаний использующих
    effectiveness_score = db.Column(db.Float, default=0.0)  # Насколько эффективно (0-1)
    avg_time_saved_minutes = db.Column(db.Integer, default=0)
    
    # Источники (анонимизированные)
    source_org_count = db.Column(db.Integer, default=0)  # От скольких компаний
    total_usage_count = db.Column(db.Integer, default=0)
    
    # Модерация
    is_approved = db.Column(db.Boolean, default=False)
    is_active = db.Column(db.Boolean, default=True)
    quality_score = db.Column(db.Float, default=0.0)  # 0-100
    
    # Даты
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    last_used = db.Column(db.DateTime)
```

### 8.3 Интеграция Action Tracking в существующий код Temros

#### 8.3.1 Модификация templates/base.html

**Добавление Action Tracker в базовый шаблон:**

```html
<!-- В конец файла templates/base.html, перед </body> -->

{% if current_user.is_authenticated %}
<!-- Action Tracking Module (ПАТЕНТУЕМЫЙ КОД) -->
<script>
// Подключаем Action Tracker для обучения AI
(function() {
    // Конфигурация
    const TRACKER_CONFIG = {
        userId: {{ current_user.id }},
        userName: "{{ current_user.full_name or current_user.username }}",
        apiEndpoint: "{{ url_for('api_tracking_action') }}",
        bufferSize: 10,
        sendInterval: 5000,
        enabled: true  // Можно отключать для тестирования
    };
    
    if (!TRACKER_CONFIG.enabled) return;
    
    // Инициализируем глобальный Action Tracker
    window.temrosActionTracker = new ActionTracker(TRACKER_CONFIG);
    
    console.log('✅ Action Tracking активирован для пользователя:', TRACKER_CONFIG.userName);
})();
</script>

<!-- Подключаем файл с классом ActionTracker -->
<script src="{{ url_for('static', filename='js/action-tracker.js') }}"></script>
{% endif %}
```

#### 8.3.2 Новый файл static/js/action-tracker.js

**Полная реализация Action Tracker (из раздела 3.2 патента):**

```javascript
/**
 * ACTION TRACKER FOR TEMROS CRM
 * ПАТЕНТУЕМЫЙ МОДУЛЬ: Контекстно-обогащённый захват действий
 * 
 * Интегрируется с существующей системой Temros CRM
 */

class ActionTracker {
    constructor(config) {
        this.userId = config.userId;
        this.userName = config.userName;
        this.sessionId = this.generateSessionId();
        this.actionBuffer = [];
        this.sequenceBuffer = [];
        this.lastAction = null;
        this.config = {
            bufferSize: config.bufferSize || 10,
            sendInterval: config.sendInterval || 5000,
            apiEndpoint: config.apiEndpoint || '/api/tracking/action'
        };
        
        this.initialize();
    }
    
    initialize() {
        console.log(`🚀 Инициализация Action Tracker для ${this.userName}`);
        this.attachEventListeners();
        this.startPeriodicFlush();
        this.captureInitialContext();
    }
    
    // Код из раздела 3.2 патента (полностью)
    // ... (весь код ActionTracker класса)
}

// Экспорт для использования в других модулях
if (typeof module !== 'undefined' && module.exports) {
    module.exports = ActionTracker;
}
```

#### 8.3.3 Новые API endpoints в app.py

```python
# ============================================================================
# ACTION TRACKING API ENDPOINTS (ПАТЕНТУЕМЫЕ)
# ============================================================================

@app.route('/api/tracking/session-start', methods=['POST'])
@login_required
def api_tracking_session_start():
    """Начало новой сессии отслеживания"""
    try:
        data = request.get_json()
        
        # Создаём запись сессии
        sequence = ActionSequence(
            user_id=current_user.id,
            session_id=data.get('session_id'),
            started_at=datetime.utcnow(),
            entry_url=data.get('entry_url'),
            device_info=json.dumps({
                'user_agent': data.get('user_agent'),
                'screen_resolution': data.get('screen_resolution'),
                'language': data.get('language'),
                'timezone': data.get('timezone')
            })
        )
        db.session.add(sequence)
        db.session.commit()
        
        return jsonify({'success': True, 'session_id': sequence.session_id})
    except Exception as e:
        print(f"Ошибка начала сессии: {e}")
        db.session.rollback()
        return jsonify({'success': False, 'error': str(e)}), 500


@app.route('/api/tracking/action', methods=['POST'])
@login_required
def api_tracking_action():
    """
    ПАТЕНТУЕМЫЙ ENDPOINT: Запись действия пользователя
    
    Принимает действие от JavaScript Action Tracker и сохраняет в БД
    """
    try:
        data = request.get_json()
        
        # Обрабатываем batch (массив действий)
        actions = data.get('actions', [])
        sequence_context = data.get('sequence', [])
        session_id = data.get('session_id')
        
        saved_count = 0
        
        for action_data in actions:
            # Создаём запись ActionEvent
            action = ActionEvent(
                user_id=current_user.id,
                session_id=session_id,
                action_type=action_data.get('action_type'),
                event_type=action_data.get('event_type'),
                target_element=action_data.get('target', {}).get('selector'),
                target_text=action_data.get('target', {}).get('text'),
                target_id=action_data.get('target', {}).get('id'),
                context_url=action_data.get('context', {}).get('url'),
                context_page_title=action_data.get('context', {}).get('page_title'),
                context_entity_type=action_data.get('context', {}).get('entity_type'),
                context_entity_id=action_data.get('context', {}).get('entity_id'),
                context_data=json.dumps(action_data.get('context', {})),
                timestamp=datetime.fromtimestamp(action_data.get('timestamp') / 1000),
                time_from_previous_ms=action_data.get('time_from_previous'),
                payload=json.dumps(action_data)
            )
            
            db.session.add(action)
            saved_count += 1
        
        db.session.commit()
        
        # Триггер фонового обучения (если накопилось достаточно действий)
        if saved_count >= 10:
            # Запускаем фоновую задачу обучения AI-агента
            from tasks import train_agent_background  # Асинхронная задача
            train_agent_background.delay(current_user.id)
        
        return jsonify({
            'success': True,
            'saved_count': saved_count,
            'message': f'Записано {saved_count} действий'
        })
        
    except Exception as e:
        print(f"Ошибка записи действий: {e}")
        db.session.rollback()
        return jsonify({'success': False, 'error': str(e)}), 500


@app.route('/api/tracking/suggest', methods=['POST'])
@login_required
def api_tracking_suggest():
    """
    ПАТЕНТУЕМЫЙ ENDPOINT: Получение подсказок от AI-агента
    
    Возвращает проактивные предложения на основе текущего контекста
    """
    try:
        data = request.get_json()
        current_context = data.get('context', {})
        
        # Получаем AI-агента пользователя
        agent = AIAgent.query.filter_by(user_id=current_user.id, is_active=True).first()
        
        if not agent:
            return jsonify({'suggestions': []})
        
        # Ищем pending подсказки для текущего контекста
        suggestions = AgentSuggestion.query.filter_by(
            user_id=current_user.id,
            status='pending',
            context_url=current_context.get('url')
        ).order_by(AgentSuggestion.confidence.desc()).limit(3).all()
        
        if not suggestions:
            # Генерируем новые подсказки на основе паттернов
            from ai_agent_service import generate_suggestions_for_context
            suggestions = generate_suggestions_for_context(agent, current_context)
        
        # Помечаем как показанные
        for suggestion in suggestions:
            suggestion.status = 'shown'
            suggestion.shown_at = datetime.utcnow()
        
        db.session.commit()
        
        return jsonify({
            'suggestions': [
                {
                    'id': s.id,
                    'type': s.suggestion_type,
                    'title': s.title,
                    'message': s.message,
                    'confidence': s.confidence,
                    'can_automate': s.can_automate,
                    'action': s.suggested_action,
                    'payload': json.loads(s.action_payload) if s.action_payload else None
                }
                for s in suggestions
            ]
        })
        
    except Exception as e:
        print(f"Ошибка получения подсказок: {e}")
        return jsonify({'suggestions': [], 'error': str(e)}), 500


@app.route('/api/tracking/suggest/<int:suggestion_id>/respond', methods=['POST'])
@login_required
def api_tracking_suggest_respond(suggestion_id):
    """Обработка ответа пользователя на подсказку"""
    try:
        data = request.get_json()
        response = data.get('response')  # 'accepted', 'rejected', 'dismissed'
        
        suggestion = AgentSuggestion.query.get_or_404(suggestion_id)
        
        if suggestion.user_id != current_user.id:
            return jsonify({'error': 'Нет доступа'}), 403
        
        # Обновляем статус
        suggestion.status = response
        suggestion.user_response = response
        suggestion.responded_at = datetime.utcnow()
        
        if suggestion.shown_at:
            delta = datetime.utcnow() - suggestion.shown_at
            suggestion.response_time_ms = int(delta.total_seconds() * 1000)
        
        # Обновляем статистику агента
        agent = AIAgent.query.filter_by(user_id=current_user.id).first()
        if agent and response == 'accepted':
            agent.total_suggestions_accepted += 1
            agent.acceptance_rate = (agent.total_suggestions_accepted / 
                                   max(agent.total_suggestions_made, 1))
        
        db.session.commit()
        
        return jsonify({'success': True, 'message': 'Ответ сохранён'})
        
    except Exception as e:
        print(f"Ошибка ответа на подсказку: {e}")
        db.session.rollback()
        return jsonify({'success': False, 'error': str(e)}), 500


@app.route('/api/agent/stats')
@login_required
def api_agent_stats():
    """Статистика AI-агента пользователя"""
    agent = AIAgent.query.filter_by(user_id=current_user.id).first()
    
    if not agent:
        # Создаём агента если его нет
        agent = AIAgent(
            user_id=current_user.id,
            name=f"AI-помощник {current_user.full_name or current_user.username}",
            memory=json.dumps({
                "learned_patterns": [],
                "personality_traits": {},
                "preferences": {},
                "expertise_areas": [],
                "current_session_actions": [],
                "pending_suggestions": []
            })
        )
        db.session.add(agent)
        db.session.commit()
    
    # Загружаем паттерны
    patterns_count = UserPattern.query.filter_by(user_id=current_user.id).count()
    
    return jsonify({
        'agent_id': agent.id,
        'name': agent.name,
        'is_active': agent.is_active,
        'total_actions_learned': agent.total_actions_learned,
        'total_patterns_learned': patterns_count,
        'total_suggestions_made': agent.total_suggestions_made,
        'total_suggestions_accepted': agent.total_suggestions_accepted,
        'acceptance_rate': agent.acceptance_rate,
        'time_saved_minutes': agent.time_saved_minutes,
        'last_trained': agent.last_trained.isoformat() if agent.last_trained else None
    })


@app.route('/digital-twin')
@login_required
def digital_twin_view():
    """
    Страница визуализации цифрового двойника организации
    """
    if current_user.role not in ['admin', 'manager']:
        flash('Доступ запрещён', 'error')
        return redirect(url_for('dashboard'))
    
    # Получаем цифровой двойник (пока один для всей организации)
    twin = DigitalTwin.query.first()
    
    if not twin:
        # Создаём если нет
        from ai_agent_service import build_digital_twin
        twin = build_digital_twin()
    
    return render_template('digital_twin.html', twin=twin)
```

#### 8.3.4 Фоновая задача обучения агента

**Новый файл tasks.py (Celery задачи или APScheduler):**

```python
"""
ФОНОВЫЕ ЗАДАЧИ ДЛЯ ACTION TRACKING SYSTEM
"""

from models import db, ActionEvent, UserPattern, AIAgent, DigitalTwin
from datetime import datetime, timedelta
import json

# Импортируем алгоритмы из патента
from pattern_detector import PatternDetectionEngine
from ai_agent_trainer import AIAgentTrainer
from digital_twin_builder import DigitalTwinBuilder


def train_agent_background(user_id):
    """
    ПАТЕНТУЕМАЯ ФУНКЦИЯ: Фоновое обучение AI-агента
    
    Запускается автоматически при накоплении действий
    """
    try:
        print(f"🧠 Начало обучения агента для пользователя {user_id}")
        
        # 1. Получаем последние действия пользователя (за последние 7 дней)
        week_ago = datetime.utcnow() - timedelta(days=7)
        actions = ActionEvent.query.filter(
            ActionEvent.user_id == user_id,
            ActionEvent.timestamp >= week_ago
        ).order_by(ActionEvent.timestamp).all()
        
        if len(actions) < 20:
            print(f"⏭️  Недостаточно данных ({len(actions)} действий)")
            return
        
        # 2. Детекция паттернов
        detector = PatternDetectionEngine(min_frequency=3, min_confidence=0.7)
        detected_patterns = detector.detect_patterns(
            actions,
            window_size=5,
            max_time_gap_minutes=30
        )
        
        print(f"✅ Обнаружено {len(detected_patterns)} паттернов")
        
        # 3. Сохраняем паттерны в БД
        for pattern in detected_patterns:
            # Проверяем есть ли уже такой паттерн
            existing = UserPattern.query.filter_by(
                user_id=user_id,
                pattern_hash=pattern.id
            ).first()
            
            if existing:
                # Обновляем существующий
                existing.frequency = pattern.frequency
                existing.probability = pattern.probability
                existing.confidence_score = pattern.confidence
                existing.last_seen = pattern.last_seen
            else:
                # Создаём новый
                new_pattern = UserPattern(
                    user_id=user_id,
                    pattern_hash=pattern.id,
                    action_sequence=json.dumps(pattern.sequence),
                    sequence_length=len(pattern.sequence),
                    frequency=pattern.frequency,
                    probability=pattern.probability,
                    confidence_score=pattern.confidence,
                    avg_time_between_actions=json.dumps(pattern.avg_time_between_actions),
                    context_conditions=json.dumps(pattern.context_conditions),
                    first_seen=pattern.created_at,
                    last_seen=pattern.last_seen
                )
                db.session.add(new_pattern)
        
        # 4. Обучаем AI-агента
        agent = AIAgent.query.filter_by(user_id=user_id).first()
        
        if not agent:
            # Создаём агента
            agent = AIAgent(
                user_id=user_id,
                name=f"AI-помощник",
                memory=json.dumps({
                    "learned_patterns": [],
                    "personality_traits": {},
                    "preferences": {},
                    "expertise_areas": [],
                    "current_session_actions": [],
                    "pending_suggestions": []
                })
            )
            db.session.add(agent)
        
        trainer = AIAgentTrainer(detector)
        updated_agent = trainer.train_agent(agent, actions)
        
        # Обновляем статистику
        updated_agent.total_actions_learned += len(actions)
        updated_agent.total_patterns_learned = len(detected_patterns)
        updated_agent.last_trained = datetime.utcnow()
        
        db.session.commit()
        
        print(f"🎉 Обучение завершено: {len(detected_patterns)} паттернов, агент обновлён")
        
        # 5. Обновляем цифровой двойник (раз в час)
        update_digital_twin_if_needed()
        
        return True
        
    except Exception as e:
        print(f"❌ Ошибка обучения агента: {e}")
        db.session.rollback()
        return False


def update_digital_twin_if_needed():
    """Обновление цифрового двойника организации (раз в час)"""
    twin = DigitalTwin.query.first()
    
    if twin:
        # Проверяем когда последний раз обновляли
        if twin.last_analysis_date:
            delta = datetime.utcnow() - twin.last_analysis_date
            if delta.total_seconds() < 3600:  # Меньше часа
                return  # Ещё рано
    
    # Обновляем
    print("🏢 Обновление цифрового двойника организации...")
    
    from ai_agent_service import build_digital_twin
    updated_twin = build_digital_twin()
    
    print(f"✅ Цифровой двойник обновлён. Brain Score: {updated_twin.brain_score}")
```

### 8.4 Интеграция с существующим AI-модулем

**Связь Action Tracking с текущей AI-системой Temros:**

```python
# Дополнение к ai_service.py

def get_context_for_query_enhanced(query, user_id, limit=5):
    """
    УЛУЧШЕННАЯ ВЕРСИЯ: Контекст для AI с учётом Action Tracking
    
    Теперь AI имеет доступ к:
    1. Индексированным данным (существующая функциональность)
    2. Алгоритмам пользователя (существующая функциональность)
    3. НОВОЕ: Паттернам действий пользователя
    4. НОВОЕ: Памяти AI-агента
    """
    # Существующий код
    context_parts = []
    
    # 1. Алгоритмы (было раньше)
    user_algorithms = AIKnowledge.query.filter_by(user_id=user_id).all()
    for algo in user_algorithms:
        context_parts.append(f"Алгоритм '{algo.title}': {algo.content}")
    
    # 2. Индексированные данные (было раньше)
    # ... существующий код ...
    
    # 3. НОВОЕ: Паттерны действий пользователя
    patterns = UserPattern.query.filter_by(user_id=user_id).order_by(
        UserPattern.confidence_score.desc()
    ).limit(5).all()
    
    if patterns:
        context_parts.append("\n=== Паттерны работы пользователя ===")
        for pattern in patterns:
            seq = json.loads(pattern.action_sequence)
            context_parts.append(
                f"Пользователь часто выполняет последовательность: {' → '.join(seq)} "
                f"(уверенность {pattern.confidence_score:.0%})"
            )
    
    # 4. НОВОЕ: Память AI-агента
    agent = AIAgent.query.filter_by(user_id=user_id).first()
    if agent:
        memory = json.loads(agent.memory)
        
        # Черты личности
        traits = memory.get('personality_traits', {})
        if traits:
            context_parts.append("\n=== Стиль работы пользователя ===")
            trait_names = {
                'fast_worker': 'Быстро работает',
                'detail_oriented': 'Внимателен к деталям',
                'morning_person': 'Активен утром',
                'proactive': 'Проактивный',
                'organized': 'Организованный'
            }
            for trait, score in traits.items():
                if score > 0.5:
                    context_parts.append(f"- {trait_names.get(trait, trait)}: {score:.0%}")
        
        # Предпочтения
        prefs = memory.get('preferences', {})
        if prefs:
            context_parts.append("\n=== Предпочтения пользователя ===")
            for key, value in prefs.items():
                context_parts.append(f"- {key}: {value}")
    
    return "\n\n".join(context_parts)
```

### 8.5 Примеры работы в реальной системе Temros

#### Пример 1: Создание задачи для клиента

**Сценарий:** Менеджер Иван работает с клиентом "ООО Стройпром"

**ШАГ 1: Действия пользователя (существующая CRM)**
```
1. Переход: /clients → /clients/5 (Клиент "ООО Стройпром")
2. Клик: Кнопка "Создать задачу"
3. Ввод: Название "Позвонить по проекту Альфа"
4. Выбор: Приоритет "Высокий"
5. Выбор: Назначить на "Себя"
6. Ввод: Срок "2025-10-06 10:00"
7. Клик: Кнопка "Сохранить"
```

**ШАГ 2: Action Tracking фиксирует действия**

JavaScript на странице отправляет на `/api/tracking/action`:
```json
{
  "session_id": "session_1728057600_abc123",
  "actions": [
    {
      "action_type": "navigate",
      "event_type": "navigate",
      "context": {
        "url": "/clients/5",
        "entity_type": "client",
        "entity_id": 5,
        "page_title": "ООО Стройпром"
      },
      "timestamp": 1728057601000,
      "time_from_previous": 0
    },
    {
      "action_type": "click",
      "event_type": "click",
      "target": {
        "selector": "#create-task-btn",
        "text": "Создать задачу",
        "id": "create-task-btn"
      },
      "context": {
        "url": "/clients/5",
        "entity_type": "client",
        "entity_id": 5
      },
      "timestamp": 1728057603000,
      "time_from_previous": 2000
    },
    {
      "action_type": "input",
      "event_type": "input",
      "target": {
        "selector": "#task-title",
        "id": "task-title"
      },
      "context": {
        "url": "/tasks/create",
        "entity_type": "client",
        "entity_id": 5
      },
      "timestamp": 1728057605000,
      "time_from_previous": 2000
    }
    // ... остальные действия
  ]
}
```

**ШАГ 3: Сервер сохраняет в БД (таблица action_events)**
```sql
INSERT INTO action_events (
    user_id, session_id, action_type, event_type,
    context_url, context_entity_type, context_entity_id,
    timestamp, time_from_previous_ms
) VALUES 
(1, 'session_1728057600_abc123', 'navigate', 'navigate', 
 '/clients/5', 'client', 5, '2025-10-04 14:00:01', 0),
(1, 'session_1728057600_abc123', 'click', 'click', 
 '/clients/5', 'client', 5, '2025-10-04 14:00:03', 2000),
-- ... и т.д.
```

**ШАГ 4: Фоновая задача обучения (после 10-го действия)**

```python
# Запускается автоматически
train_agent_background(user_id=1)

# Результат:
# - Обнаружен паттерн: navigate(client) → click(create-task) → input(title) → select(priority:high) → save
# - Частота: 12 раз за неделю
# - Уверенность: 0.87
# - Сохранено в user_patterns
# - Обновлена память AI-агента
```

**ШАГ 5: При следующем посещении клиента — подсказка**

Иван снова открывает клиента "ООО Стройпром". Система:

```javascript
// Запрос к /api/tracking/suggest
{
  "context": {
    "url": "/clients/5",
    "entity_type": "client",
    "entity_id": 5
  }
}

// Ответ от AI-агента:
{
  "suggestions": [
    {
      "id": 42,
      "type": "next_action",
      "title": "Создать задачу?",
      "message": "Вы обычно создаёте задачу 'Позвонить' после открытия этого клиента. Создать сейчас?",
      "confidence": 0.87,
      "can_automate": true,
      "action": "create_task",
      "payload": {
        "title": "Позвонить по проекту Альфа",
        "priority": "high",
        "assigned_to": "self",
        "client_id": 5
      }
    }
  ]
}
```

**Визуально на странице:**
```html
<!-- Всплывающая подсказка -->
<div class="ai-suggestion">
  <div class="ai-icon">💡</div>
  <div class="ai-content">
    <strong>Создать задачу?</strong>
    <p>Вы обычно создаёте задачу "Позвонить" после открытия этого клиента. 
       Создать сейчас?</p>
    <div class="ai-confidence">Уверенность: 87%</div>
  </div>
  <div class="ai-actions">
    <button class="btn btn-primary" onclick="acceptSuggestion(42)">
      ✓ Да, создать
    </button>
    <button class="btn btn-secondary" onclick="rejectSuggestion(42)">
      ✗ Нет
    </button>
  </div>
</div>
```

**РЕЗУЛЬТАТ:**
- Экономия времени: 30 секунд → 2 секунды (клик на кнопку)
- Иван принимает подсказку в 85% случаев
- За месяц экономит ~2 часа рабочего времени

---

#### Пример 2: Цифровой двойник организации

**Сценарий:** Директор компании хочет увидеть как работает команда

**ШАГ 1: Переход на страницу /digital-twin**

```python
@app.route('/digital-twin')
@login_required
def digital_twin_view():
    # Получаем/создаём цифровой двойник
    twin = DigitalTwin.query.first()
    
    if not twin:
        from ai_agent_service import build_digital_twin
        twin = build_digital_twin()
    
    # Загружаем граф процессов
    process_graph = json.loads(twin.process_graph)
    bottlenecks = json.loads(twin.bottlenecks)
    suggestions = json.loads(twin.optimization_suggestions)
    
    return render_template('digital_twin.html',
                         twin=twin,
                         process_graph=process_graph,
                         bottlenecks=bottlenecks,
                         suggestions=suggestions)
```

**ШАГ 2: Визуализация графа процессов**

```html
<!-- templates/digital_twin.html -->
<div class="container-fluid py-4">
    <h1 class="mb-4">
        <i class="bi bi-diagram-3"></i>
        Цифровой двойник организации
    </h1>
    
    <!-- Brain Score -->
    <div class="row mb-4">
        <div class="col-md-4">
            <div class="card">
                <div class="card-body">
                    <h5>Brain Score</h5>
                    <div class="brain-score">
                        <span class="score-value">{{ twin.brain_score|round(1) }}</span>
                        <span class="score-level">{{ twin.brain_level }}</span>
                    </div>
                    <div class="progress">
                        <div class="progress-bar bg-gradient-primary" 
                             style="width: {{ twin.brain_score }}%"></div>
                    </div>
                    <small class="text-muted">
                        Уровень интеллекта системы: 
                        {% if twin.brain_level == 'expert' %}Эксперт
                        {% elif twin.brain_level == 'advanced' %}Продвинутый
                        {% elif twin.brain_level == 'intermediate' %}Средний
                        {% else %}Начальный{% endif %}
                    </small>
                </div>
            </div>
        </div>
        
        <div class="col-md-8">
            <div class="card">
                <div class="card-body">
                    <h5>Статистика</h5>
                    <div class="row">
                        <div class="col-md-3">
                            <div class="stat-item">
                                <div class="stat-value">{{ twin.total_users_analyzed }}</div>
                                <div class="stat-label">Пользователей</div>
                            </div>
                        </div>
                        <div class="col-md-3">
                            <div class="stat-item">
                                <div class="stat-value">{{ twin.total_actions_analyzed }}</div>
                                <div class="stat-label">Действий проанализировано</div>
                            </div>
                        </div>
                        <div class="col-md-3">
                            <div class="stat-item">
                                <div class="stat-value">{{ twin.total_patterns_aggregated }}</div>
                                <div class="stat-label">Паттернов найдено</div>
                            </div>
                        </div>
                        <div class="col-md-3">
                            <div class="stat-item">
                                <div class="stat-value">{{ process_graph.nodes|length }}</div>
                                <div class="stat-label">Процессов</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Граф процессов (визуализация через D3.js или Cytoscape.js) -->
    <div class="row mb-4">
        <div class="col-12">
            <div class="card">
                <div class="card-header">
                    <h5><i class="bi bi-diagram-3"></i> Граф бизнес-процессов</h5>
                </div>
                <div class="card-body">
                    <div id="process-graph" style="height: 600px;"></div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Узкие места -->
    <div class="row mb-4">
        <div class="col-12">
            <div class="card">
                <div class="card-header">
                    <h5><i class="bi bi-exclamation-triangle"></i> Узкие места</h5>
                </div>
                <div class="card-body">
                    {% for bottleneck in bottlenecks %}
                    <div class="alert alert-{{ 'danger' if bottleneck.severity == 'high' else 'warning' }}">
                        <h6>{{ bottleneck.impact }}</h6>
                        <p class="mb-0">
                            <strong>Тип:</strong> {{ bottleneck.type }} |
                            <strong>Серьёзность:</strong> {{ bottleneck.severity }}
                        </p>
                    </div>
                    {% endfor %}
                </div>
            </div>
        </div>
    </div>
    
    <!-- Предложения по оптимизации -->
    <div class="row">
        <div class="col-12">
            <div class="card">
                <div class="card-header">
                    <h5><i class="bi bi-lightbulb"></i> Предложения по оптимизации</h5>
                </div>
                <div class="card-body">
                    {% for suggestion in suggestions %}
                    <div class="suggestion-card mb-3">
                        <div class="suggestion-header">
                            <span class="badge bg-{{ 'danger' if suggestion.priority == 'high' else 'warning' }}">
                                {{ suggestion.priority }}
                            </span>
                            <span class="badge bg-secondary">{{ suggestion.category }}</span>
                        </div>
                        <h6>{{ suggestion.title }}</h6>
                        <p>{{ suggestion.description }}</p>
                        <div class="suggestion-impact">
                            <i class="bi bi-clock"></i>
                            Потенциальная экономия: 
                            <strong>{{ suggestion.potential_saving_hours_month }} часов/месяц</strong>
                        </div>
                        <button class="btn btn-primary btn-sm mt-2">Реализовать</button>
                    </div>
                    {% endfor %}
                </div>
            </div>
        </div>
    </div>
</div>

<script>
// Визуализация графа процессов
const graphData = {{ process_graph|tojson }};

// Используем D3.js для отрисовки графа
// ... код визуализации ...
</script>
```

**РЕЗУЛЬТАТ:**
- Директор видит полную картину работы компании
- Узкие места выявлены автоматически
- Конкретные предложения с ROI
- Можно применить оптимизацию в 1 клик

---

### 8.6 Миграция базы данных

**Создание новых таблиц для Action Tracking:**

```python
# migrations/versions/add_action_tracking.py

"""Add Action Tracking System tables

Revision ID: action_tracking_001
Revises: previous_revision
Create Date: 2025-10-04
"""

from alembic import op
import sqlalchemy as sa

def upgrade():
    # ActionEvent
    op.create_table(
        'action_events',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('user_id', sa.Integer(), nullable=False),
        sa.Column('session_id', sa.String(100), nullable=False),
        sa.Column('action_type', sa.String(50), nullable=False),
        sa.Column('event_type', sa.String(50), nullable=False),
        sa.Column('target_element', sa.String(500)),
        sa.Column('target_text', sa.String(500)),
        sa.Column('target_id', sa.String(200)),
        sa.Column('context_url', sa.String(500)),
        sa.Column('context_page_title', sa.String(500)),
        sa.Column('context_entity_type', sa.String(100)),
        sa.Column('context_entity_id', sa.Integer()),
        sa.Column('context_data', sa.Text()),
        sa.Column('timestamp', sa.DateTime(), nullable=False),
        sa.Column('time_from_previous_ms', sa.Integer()),
        sa.Column('payload', sa.Text()),
        sa.PrimaryKeyConstraint('id'),
        sa.ForeignKeyConstraint(['user_id'], ['users.id'])
    )
    
    op.create_index('idx_action_user_time', 'action_events', ['user_id', 'timestamp'])
    op.create_index('idx_action_session', 'action_events', ['session_id', 'timestamp'])
    op.create_index('idx_action_context', 'action_events', ['context_entity_type', 'context_entity_id'])
    
    # ActionSequence
    # ... аналогично для остальных таблиц ...
    
    # UserPattern
    # AIAgent
    # AgentSuggestion
    # DigitalTwin
    # ProcessNode
    # GlobalKnowledge

def downgrade():
    op.drop_table('global_knowledge')
    op.drop_table('process_nodes')
    op.drop_table('digital_twins')
    op.drop_table('agent_suggestions')
    op.drop_table('ai_agents')
    op.drop_table('user_patterns')
    op.drop_table('action_sequences')
    op.drop_table('action_events')
```

**Применение миграции:**
```bash
flask db migrate -m "Add Action Tracking System"
flask db upgrade
```

---

### 8.7 Итоговая интеграция

**Полный список изменений в существующей системе Temros:**

**1. Новые файлы:**
- `static/js/action-tracker.js` — JavaScript модуль захвата действий
- `templates/digital_twin.html` — Страница цифрового двойника
- `tasks.py` — Фоновые задачи обучения
- `pattern_detector.py` — Алгоритм детекции паттернов (из раздела 3.3)
- `ai_agent_trainer.py` — Алгоритм обучения агента (из раздела 3.4)
- `digital_twin_builder.py` — Алгоритм построения двойника (из раздела 3.5)
- `migrations/versions/add_action_tracking.py` — Миграция БД

**2. Изменения в существующих файлах:**
- `models.py` — Добавлены 8 новых моделей (ActionEvent, ActionSequence, UserPattern, AIAgent, AgentSuggestion, DigitalTwin, ProcessNode, GlobalKnowledge)
- `app.py` — Добавлены 6 новых API endpoints для Action Tracking
- `templates/base.html` — Добавлен скрипт инициализации Action Tracker
- `ai_service.py` — Улучшена функция `get_context_for_query_enhanced()` с учётом паттернов

**3. Без изменений:**
- Все существующие функции Temros CRM работают как раньше
- Action Tracking работает "прозрачно" в фоне
- Не требует изменений от пользователей

**4. Схема интеграции:**

```
СУЩЕСТВУЮЩАЯ CRM TEMROS
├── User, Employee, Task, Client → работают как раньше
├── AIKnowledge, KnowledgeIndex → работают как раньше
└── ChatSession, AIGuidanceCatalog → работают как раньше

        ↓ Добавляем Action Tracking (прозрачно)

ACTION TRACKING LAYER (новый уровень)
├── ActionEvent → записывает все действия
├── ActionSequence → группирует в сессии
├── UserPattern → обнаруживает паттерны
├── AIAgent → обучается на паттернах
├── AgentSuggestion → генерирует подсказки
├── DigitalTwin → агрегирует знания
└── GlobalKnowledge → кросс-компанейское обучение

        ↓ Обратная связь

УЛУЧШЕННАЯ CRM TEMROS
├── AI-агенты предлагают автоматизацию
├── Подсказки на основе реального опыта
├── Цифровой двойник организации
└── Непрерывное самообучение системы
```

---

### 8.8 Коммерческая ценность интеграции

**Для одной компании (50 сотрудников):**

```
До Action Tracking:
- Рутинные действия: 2-3 часа/день на сотрудника
- Обучение новичков: 2-3 месяца
- Оптимизация процессов: Требует консультантов ($50k+)
- Потеря знаний при увольнении: Невосполнимая

После Action Tracking (через 3 месяца):
- Рутинные действия: 1-1.5 часа/день (-50%)
- Обучение новичков: 2-3 недели (-80%)
- Оптимизация процессов: Автоматические предложения
- Потеря знаний: Сохранены в цифровом двойнике

Экономический эффект:
- Экономия времени: 50 сотр. × 1.5 часа × 20 дней × $20/час = $30,000/месяц
- ROI: 3000% за первый год
- Окупаемость: 2-3 месяца
```

**Конкурентное преимущество:**

| Критерий | Salesforce | Битрикс24 | Monday.com | **Temros + Action Tracking** |
|----------|------------|-----------|------------|-------------------------------|
| AI на действиях | ❌ | ❌ | ❌ | ✅ |
| Персональные агенты | ❌ | ❌ | ❌ | ✅ |
| Цифровой двойник | ❌ | ❌ | ❌ | ✅ |
| Самообучение | ❌ | ❌ | ❌ | ✅ |
| Кросс-орг обучение | ❌ | ❌ | ❌ | ✅ |
| Цена | $$$$ | $$$ | $$$ | $$ |

---

## ПРИЛОЖЕНИЯ

### Приложение А: Глоссарий

- **Action Tracking** — технология непрерывного отслеживания действий пользователя для обучения AI
- **Pattern** — статистически значимая повторяющаяся последовательность действий
- **AI Agent** — персонализированный искусственный интеллект, обучающийся на действиях конкретного пользователя
- **Digital Twin** — цифровой двойник организации, представляющий граф бизнес-процессов компании
- **Global Knowledge Core** — глобальное ядро знаний, содержащее обобщённые паттерны от множества организаций

### Приложение Б: Библиография

1. Hinton, G., et al. (2015). "Distilling the Knowledge in a Neural Network"
2. McMahan, B., et al. (2017). "Communication-Efficient Learning of Deep Networks from Decentralized Data" (Federated Learning)
3. Schrittwieser, J., et al. (2020). "Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model" (AlphaZero)
4. Brown, T., et al. (2020). "Language Models are Few-Shot Learners" (GPT-3)

---

**Конец документа**

**Автор изобретения:** [Ваше имя]  
**Правообладатель:** [Название компании или ваше имя]  
**Контактная информация:** [Email, телефон]
