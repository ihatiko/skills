# Хранилища (Repositories)

Суть: хранилище имитирует коллекцию всех агрегатов одного типа в памяти, скрывая механизм хранения. Клиент работает с доменной моделью, а не с БД. **Одно Repository на корень агрегата** — глобальный доступ нужен именно к корням.

Про агрегаты и правило «1 транзакция = 1 агрегат» — см. файл aggregates навыка. Про раннее присваивание ID и `next_identity` — см. файл building-blocks.

## Содержание
- [Правила](#правила)
- [Два стиля](#два-стиля)
- [Чек-лист](#чек-лист)
- [Repository ≠ DAO](#repository--dao)
- [In-Memory для тестов](#in-memory-для-тестов)
- [Пример на Rust](#пример-на-rust)

---

## Правила

- Repository — **только для корней агрегатов**; не давай Repository внутренним частям агрегата (доступ к ним — через корень).
- **Интерфейс (trait) — в доменном слое** рядом с агрегатом; **реализация — в infrastructure** (инверсия зависимостей, DIP). Домен не зависит от БД; при портах-и-адаптерах инфраструктура зависит от абстракций домена.
- Интерфейс — в терминах домена и коллекции: `find`, `find_by...`, `add`, `remove`. Язык коллекции, не SQL. Технология хранения скрыта.
- Возвращает **доменные объекты** (агрегаты), а не «голые строки»/DTO. Детали БД не протекают в интерфейс.
- Сложные критерии выборки — через Specification (см. файл building-blocks).
- Может использовать Factory для реконструкции извлечённых объектов (см. файл building-blocks).

---

## Два стиля

**Ориентированное на коллекцию (collection-oriented)** — ведёт себя как `Set`/`HashSet`:
- методы `add()`, `remove()` — БЕЗ `save()`;
- после `add` изменения объекта отслеживаются неявно (в стиле Hibernate copy-on-read/write); повторно сохранять не нужно;
- «чистый», предпочтительный стиль, когда механизм хранения умеет неявное отслеживание изменений.

**Ориентированное на хранение (persistence-oriented)** — когда неявного отслеживания нет (NoSQL: MongoDB, Riak, key-value; а также многие явные ORM/SQL-обёртки в Rust):
- методы `save()`, `save_all()` — вызывать И при создании, И при модификации (как `Map::insert`);
- каждый `save` — отдельная логическая транзакция.

В Rust из-за отсутствия неявного change-tracking на практике почти всегда используется **persistence-oriented** стиль: загрузил → изменил → явно сохранил.

---

## Чек-лист

- `next_identity()` — генерация ID корня (обычно UUID) в Repository, для раннего присваивания.
- Finder'ы: `xxx_of_id(tenant, id)` (один агрегат), коллекционные (`all_products_of_tenant`, `overlapping_calendar_entries`). Возвращают агрегат/`Option`/коллекцию, не `bool`.
- `add`/`save` возвращают `()` (или `Result<()>`), не `bool` — `true` был бы двусмысленным (относится к commit БД).
- `save_all`/`remove_all` — только для удобства; исключай, если нельзя менять несколько агрегатов за транзакцию; при NoSQL батчи собирай в один сетевой вызов.
- **Удаление — логическое**: часто НЕ удалять физически, а помечать «отключён/удалён», либо вовсе не давать методов удаления. Persistence управляется Repository, а не каскадами ORM.
- **Инкапсулируй исключения инфраструктуры** — маппь ошибки БД (нарушение ограничения и т.п.) в доменные/`Result`, не давай им течь наружу.
- **Мультиарендность** — раздельные таблицы/пространства имён по `tenant_id`; finder'ы принимают `tenant`.
- Оптимизация тяжёлых инвариантов — агрегатный запрос (`SELECT SUM(...)`) вместо загрузки всех дочерних объектов (BOTE-прикидка, см. файл aggregates).

---

## Repository ≠ DAO

- **DAO** — про данные и CRUD-операции над строками/таблицами; интерфейс близок к БД.
- **Repository** — про коллекцию агрегатов и доменную модель; интерфейс на Едином языке, возвращает агрегаты, инкапсулирует критерии.
- Анти-паттерн: Repository как обобщённый generic-DAO без доменных запросов; возврат DTO/строк вместо агрегатов; протечка деталей хранилища в интерфейс. Бизнес-логику не класть в хранимые процедуры (противоречит DDD).

В строгом ФП-стиле от единого «интерфейса с кучей методов» иногда отказываются в пользу отдельной функции-зависимости под каждый нужный доступ к I/O (`type LoadOrder = OrderId -> Async<Order>`). Это то же самое разбиение по потребности — см. навык ddd-heuristics.

---

## In-Memory для тестов

Два уровня тестирования:
1. тесты самого Repository против реального хранилища (`save` → `find` → сравнить);
2. тесты клиентов Repository (Application Service) — через **In-Memory реализацию** (`HashMap` по id агрегата): быстро, без БД/схемы; можно считать вызовы `save()` для проверки координации.

---

## Пример на Rust

Trait в домене (persistence-oriented стиль как основной для Rust), реализация — в infrastructure, In-Memory — для тестов.

```rust
// --- ДОМЕННЫЙ СЛОЙ: trait рядом с агрегатом Order ---
#[async_trait::async_trait]
pub trait OrderRepository: Send + Sync {
    fn next_identity(&self) -> OrderId;                                 // генерация ID корня

    async fn order_of_id(&self, tenant: &TenantId, id: &OrderId)        // finder: один
        -> Result<Option<Order>, RepoError>;

    async fn orders_of_customer(&self, tenant: &TenantId, cid: &CustomerId) // finder: коллекция
        -> Result<Vec<Order>, RepoError>;

    async fn save(&self, order: &Order) -> Result<(), RepoError>;       // И создание, И модификация

    async fn remove(&self, order: &Order) -> Result<(), RepoError>;     // обычно логическое удаление
}

// --- INFRASTRUCTURE: реализация под конкретное хранилище ---
pub struct PostgresOrderRepository { pool: sqlx::PgPool }

#[async_trait::async_trait]
impl OrderRepository for PostgresOrderRepository {
    fn next_identity(&self) -> OrderId { OrderId::new(uuid::Uuid::new_v4()) }

    async fn save(&self, order: &Order) -> Result<(), RepoError> {
        // оптимистичный параллелизм: UPDATE ... WHERE version = @expected
        // ошибки БД маппятся в RepoError, не текут наружу как sqlx::Error
        // ...
        Ok(())
    }
    // order_of_id / orders_of_customer / remove — аналогично; весь SQL инкапсулирован здесь
}

// --- ТЕСТЫ: In-Memory реализация того же trait ---
pub struct InMemoryOrderRepository {
    store: std::sync::Mutex<std::collections::HashMap<OrderId, Order>>,
}
#[async_trait::async_trait]
impl OrderRepository for InMemoryOrderRepository {
    fn next_identity(&self) -> OrderId { OrderId::new(uuid::Uuid::new_v4()) }
    async fn save(&self, order: &Order) -> Result<(), RepoError> {
        self.store.lock().unwrap().insert(order.id().clone(), order.clone());
        Ok(())
    }
    async fn order_of_id(&self, _t: &TenantId, id: &OrderId)
        -> Result<Option<Order>, RepoError>
    {
        Ok(self.store.lock().unwrap().get(id).cloned())
    }
    // orders_of_customer / remove — тривиально поверх того же HashMap
}
```

Суть двух стилей в коде: collection-oriented опустил бы `save` (изменения после `order_of_id` фиксировались бы автоматически на commit); persistence-oriented (показан) требует явного `save(&order)` и при создании, и после каждой модификации.
