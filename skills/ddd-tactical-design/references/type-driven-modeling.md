# Типовое моделирование

Функциональное/типовое моделирование предметной области (по Скотту Влашину). Идея: моделировать домен **типами и функциями** так, чтобы **невалидные состояния было невозможно выразить** (make illegal states unrepresentable), а сигнатуры функций не лгали. Код = документация = исполняемая спецификация; типы всегда в синхроне с реализацией. Примеры на Rust: F#-размеченные объединения (discriminated unions) → `enum`; обёртки-однослойники → newtype (`struct Wrap(...)`); `Result`/`Option` — как в F#; оператор `?` — аналог `bind`.

## Содержание
- [Тип как множество значений](#тип-как-множество-значений)
- [AND-типы и OR-типы (алгебраические типы)](#and-типы-и-or-типы-алгебраические-типы)
- [Newtype-обёртки для объектов-значений](#newtype-обёртки-для-объектов-значений)
- [Ограниченные значения: smart constructor](#ограниченные-значения-smart-constructor)
- [Инварианты в типах: NonEmptyList](#инварианты-в-типах-nonemptylist)
- [Make illegal states unrepresentable](#make-illegal-states-unrepresentable)
- [Состояния как enum вместо флагов (state machine)](#состояния-как-enum-вместо-флагов-state-machine)
- [Workflow как функция Command → Events](#workflow-как-функция-command--events)
- [Зависимости как параметры-функции](#зависимости-как-параметры-функции)
- [Тотальные функции](#тотальные-функции)
- [Railway-Oriented Programming](#railway-oriented-programming)
- [Эффекты в сигнатуре](#эффекты-в-сигнатуре)
- [DTO на границе](#dto-на-границе)
- [Чек-лист](#чек-лист)

---

## Тип как множество значений

В типовом моделировании **тип — это имя для множества возможных значений**. Не класс: нет поведения, нет наследования; функция описывается сигнатурой `вход -> выход`, значения неизменяемы. Проектирование = описание множеств (типов) и всюду определённых отображений между ними (функций). Существительные домена → типы, глаголы → функции. Составные типы строятся из меньших ровно двумя способами — «И» (AND) и «ИЛИ» (OR), теми же, что и в текстовом описании домена, поэтому типы почти дословно повторяют спецификацию и читаются экспертом.

---

## AND-типы и OR-типы (алгебраические типы)

**AND-тип (product type, «произведение»)** — нужны все поля сразу. В Rust — `struct`. Документируется как `A И B И C`.

```rust
struct FruitSalad { apple: AppleVariety, banana: BananaVariety, cherries: CherryVariety }
```

**OR-тип (sum type, choice type, «сумма»)** — выбор одного из вариантов. В F# — размеченное объединение (discriminated union), в Rust — `enum`. **Главный инструмент моделирования.** Документируется как `A ИЛИ B ИЛИ C`.

```rust
enum OrderQuantity {
    Unit(UnitQuantity),
    Kilogram(KilogramQuantity),
}
// Деконструкция — только через match; компилятор требует покрыть все варианты:
fn describe(q: &OrderQuantity) -> String {
    match q {
        OrderQuantity::Unit(u) => format!("{} шт.", u.value()),
        OrderQuantity::Kilogram(k) => format!("{} кг", k.value()),
    }
}
```

Варианты `enum` — не подклассы: `Unit` и `Kilogram` не самостоятельные типы, а случаи одного `OrderQuantity`. Компилятор предупреждает о непокрытых вариантах в `match` — набор возможностей всегда явный и полный.

---

## Newtype-обёртки для объектов-значений

Оборачивай примитивы (`String`, `i64`) в доменный тип с именем из единого языка. В Rust — newtype (кортежный struct с одним полем).

```rust
struct CustomerId(i64);
struct OrderId(i64);
```

Дают **compile-time safety**: `OrderId` невозможно перепутать с `CustomerId`, хотя оба обёрнуты вокруг `i64` — попытка передать одно вместо другого не компилируется. Голый `i64` такой защиты не даёт. Обёртки практически бесплатны; сначала моделируй просто, оптимизируй потом. Числовую type-safety единиц измерения (кг ≠ метры, валюты) выражают тем же приёмом — отдельный newtype на единицу (`struct Kilograms(f64)`), а не голый `f64`.

---

## Ограниченные значения: smart constructor

Реальные значения почти всегда ограничены (диапазон, формат). Гарантируй невозможность создать невалидное значение: **приватное поле + функция-конструктор `create`, возвращающая `Result`**. После создания значение неизменяемо → проверять больше никогда не нужно, никакого защитного кода (defensive coding) вниз по стеку.

```rust
mod unit_quantity {
    // Поле приватное: снаружи модуля нельзя сконструировать напрямую.
    pub struct UnitQuantity(u32);

    impl UnitQuantity {
        pub fn create(qty: u32) -> Result<UnitQuantity, String> {
            if qty < 1 {
                Err("UnitQuantity не может быть меньше 1".into())
            } else if qty > 1000 {
                Err("UnitQuantity не может быть больше 1000".into())
            } else {
                Ok(UnitQuantity(qty))
            }
        }
        pub fn value(&self) -> u32 { self.0 } // распаковка
    }
}
```

Даёт: `UnitQuantity` **всегда** в диапазоне 1..=1000; невалидное состояние невыразимо; меньше тестов (инвариант проверяется один раз, при создании).

---

## Инварианты в типах: NonEmptyList

Если инвариант выразим типом — вырази его. Правило «в заказе всегда ≥1 строки» кодируется типом, который по конструкции не может быть пустым:

```rust
struct NonEmptyList<T> { first: T, rest: Vec<T> }
struct Order { order_lines: NonEmptyList<OrderLine> }
```

Инвариант «непустоты» теперь enforced компилятором — «пустой заказ» не существует в системе типов, unit-тесты на это не нужны.

---

## Make illegal states unrepresentable

Ключевой приём. **Флаги и опциональные поля, допускающие невалидные комбинации, заменяй choice-типами и отдельными типами.** Невалидные ситуации перестают существовать в коде — это «compile-time unit tests».

**Verified/Unverified email — отдельными типами.** Флаг `is_verified: bool` плох: неясно, когда сбрасывать; можно случайно выставить `true` — брешь в безопасности.

```rust
struct EmailAddress(String);
struct VerifiedEmailAddress(String); // приватное поле; создаёт ТОЛЬКО сервис верификации

enum CustomerEmail {
    Unverified(EmailAddress),
    Verified(VerifiedEmailAddress),
}
// Правило в сигнатуре: письмо сброса пароля — только на проверенный адрес.
// Verified нельзя подделать, т.к. VerifiedEmailAddress не сконструировать вне сервиса.
fn send_password_reset(_email: &VerifiedEmailAddress) { /* ... */ }
```

**«Email ИЛИ адрес, минимум один».** Два `Option`-поля плохи: оба могут оказаться `None`. Choice-тип кодирует ровно три валидных случая:

```rust
enum ContactInfo {
    EmailOnly(EmailContactInfo),
    AddrOnly(PostalContactInfo),
    EmailAndAddr(EmailContactInfo, PostalContactInfo),
}
```

**Validated/Unvalidated.** Два разных типа: `ValidatedAddress` с приватным полем создаёт только сервис валидации. Тогда `ValidatedOrder` физически не может содержать непроверенный адрес. Тип = документация; невалидные ситуации не выражаются.

---

## Состояния как enum вместо флагов (state machine)

Документ/сущность проходит жизненный цикл. **Отдельный тип на каждое состояние** + верхнеуровневый `enum`. Убирает опциональные поля и код с условиями; каждое состояние несёт ровно свои данные.

```rust
// ПЛОХО: { is_validated: bool, is_priced: bool, amount_to_bill: Option<Money> }
//   — неявные состояния, невалидные комбинации флагов возможны.
struct UnvalidatedOrder { /* сырые строки */ }
struct ValidatedOrder { order_id: OrderId, lines: NonEmptyList<ValidatedOrderLine> }
struct PricedOrder { order_id: OrderId, lines: NonEmptyList<PricedOrderLine>, amount: Money }

enum Order {
    Unvalidated(UnvalidatedOrder),
    Validated(ValidatedOrder),
    Priced(PricedOrder),
}
```

Переход состояния — функция `State -> ... -> State` через `match`. У каждого состояния своё разрешённое поведение (правило в типе); все состояния документированы; добавление нового (`Refunded`) не ломает существующие. Приём форсирует продумать все крайние случаи (что если verify уже verified? remove из empty?).

```rust
enum ShoppingCart {
    Empty,
    Active(ActiveCart),
    Paid(PaidCart),
}
fn add_item(cart: ShoppingCart, item: Item) -> ShoppingCart {
    match cart {
        ShoppingCart::Empty => ShoppingCart::Active(ActiveCart::with(item)),
        ShoppingCart::Active(mut c) => { c.push(item); ShoppingCart::Active(c) }
        ShoppingCart::Paid(_) => cart, // в оплаченную корзину добавлять нельзя
    }
}
```

---

## Workflow как функция Command → Events

Бизнес-процесс моделируется как функция: бизнес-событие триггерит **команду (command)** (повелительное наклонение: «сделай это»), команда запускает workflow, на выходе — список **событий (events)**. Идеально ложится на функциональный стиль: `workflow: Command -> Events`.

```rust
type PlaceOrder = fn(UnvalidatedOrder) -> Result<Vec<PlaceOrderEvent>, PlaceOrderError>;
```

Workflow всегда внутри одного ограниченного контекста, не сквозной. Функция workflow **не публикует** события — она их **возвращает**; публикация — на краю. Много выходов «И» → struct-событий; «ИЛИ» → choice-тип. Не каждое событие имеет команду — бывают по расписанию (`MonthEndClose`, `OutOfStock`). Архитектурно: домен в центре (Onion / луковичная архитектура), зависимости направлены внутрь, **ввод-вывод только по краям** (I/O at the edges), середина чистая (persistence ignorance). Увязка с портами и адаптерами — см. навык ddd-heuristics и architecture-patterns.

---

## Зависимости как параметры-функции

Зависимость (сервис, каталог) моделируется **функциональным типом** — минимальным «интерфейсом» ровно нужной формы. Не тащи тяжёлый `IProductCatalog`, возьми конкретную функцию. Это **функциональный DI** через частичное применение (partial application).

```rust
type CheckProductExists = fn(&ProductCode) -> bool;
type GetProductPrice = fn(&ProductCode) -> Price;

// Зависимости — первыми в параметрах (удобно для частичного применения).
fn validate_order(
    check_product: impl Fn(&ProductCode) -> bool, // зависимость
    order: UnvalidatedOrder,                        // вход
) -> Result<ValidatedOrder, ValidationError> {
    /* ... */
}
```

В Rust зависимость-функцию берут как `impl Fn(...) -> ...` (или `Box<dyn Fn>`). Guideline: в **публичном API** зависимости скрыты (`place_order(order) -> Result<...>`), во **внутренних шагах** — явные параметры. Сборка происходит в **composition root** близко к точке входа (`main`): там реальные сервисы «запекаются» в workflow. Тестируемость: зависимости — простые stub-функции прямо в тесте, без mock-библиотек. Слишком много зависимостей → функция делает слишком много (сигнал к дроблению).

---

## Тотальные функции

**Тотальная функция (total function)** — у каждого входа определён выход, без исключений. Сигнатура не должна лгать. `fn divide(a: i32, b: i32) -> i32` с паникой при `b == 0` — ложь. Чинят двумя способами:

- **Ограничить вход:** `fn divide(a: i32, b: NonZeroI32) -> i32` — ноль просто не входит в множество допустимых значений.
- **Расширить выход:** `fn divide(a: i32, b: i32) -> Option<i32>` — `None` для неопределённого случая.

Даёт: сигнатура = полная документация всех входов и выходов; предсказуемость; отсутствие скрытых паник.

---

## Railway-Oriented Programming

Обработка ошибок как композиция функций над `Result`. **Domain errors (доменные ошибки)** — ожидаемая часть бизнеса (неизвестный код товара, нет на складе) → моделируй в типах, обсуждай с экспертом. **Panics** — неизвестное состояние (OOM) → исключение/паника, ловить наверху. Доменные ошибки — choice-тип, отдельный вариант на каждый вид:

```rust
enum PlaceOrderError {
    Validation(ValidationError),
    Pricing(PricingError),
    RemoteService(RemoteServiceError),
}
```

«Switch»-функция имеет форму `A -> Result<B, E>` (рельса раздваивается: успех/ошибка). Проблема стыковки two-track выхода с one-track входом решается адаптерами `map`/`and_then`/`map_err`. В Rust это методы `Result` плюс оператор `?` — прямой аналог `bind`: он «распаковывает» `Ok` и работает со значением, а на `Err` немедленно выходит из функции.

```rust
fn place_order(unvalidated: UnvalidatedOrder) -> Result<Vec<PlaceOrderEvent>, PlaceOrderError> {
    // and_then == bind: цепочка switch-функций "в серию"
    let validated = validate_order(unvalidated)
        .map_err(PlaceOrderError::Validation)?;      // ? == bind, приведение ошибки через map_err
    let priced = price_order(validated)
        .map_err(PlaceOrderError::Pricing)?;
    let acknowledged = acknowledge_order(priced);     // one-track шаг → без ?
    Ok(create_events(acknowledged))                   // map: обычное значение → Ok
}
```

Правила:
- На **success-track** тип может меняться пошагово; на **error-track** — единый тип вдоль всего пайплайна (разнородные ошибки приводи через `map_err` к общему choice-типу). `map` — one-track функция к успеху; `and_then` — стыковка switch-функции; `map_err` — тип ошибки. Happy-path чистый: без вложенных `if`/`match`, ошибка «проскакивает» мимо остальных шагов.
- Валидация списка (`Vec<Result<T, E>>` → `Result<Vec<T>, E>`) — `collect::<Result<Vec<_>, _>>()`; первая ошибка обрывает. Собрать **все** ошибки — отдельный приём (аппликативы; в Rust — свёртка с накоплением `Vec<E>`). Побочный эффект «в проходе» без разрыва — `Result::inspect` (аналог `tee`).

---

## Эффекты в сигнатуре

«Эффект» — то, что функция делает помимо основного выхода (может упасть, асинхронна, пишет в БД). **Делай эффекты явными в типе.** `Result<T, E>` документирует возможную ошибку; `async fn` / возврат `Future` — асинхронность. Возврат `()` (unit) в сигнатуре — сигнал о side-effect:

```rust
// SaveCustomer: эффект записи — виден по возврату Result<(), _>
type SaveCustomer = fn(&Customer) -> Result<(), DbError>;
// Валидация с эффектом ошибки И асинхронности:
async fn validate_order(o: UnvalidatedOrder) -> Result<ValidatedOrder, Vec<ValidationError>>;
```

`Result` и `async` «заразны»: появившись в шаге, всплывают вверх до верхнего уровня. Чистые доменные функции возвращают решение значением (choice-тип), а не выполняют I/O:

```rust
enum InvoicePaymentResult { FullyPaid, PartiallyPaid(Invoice) }
// Чистая, легко тестируется; обработчик на краю: load из БД -> apply -> match -> запись/событие.
fn apply_payment(unpaid: Invoice, payment: Payment) -> InvoicePaymentResult { /* ... */ }
```

«Сэндвич»: I/O → чистое ядро → I/O. Repository как единый интерфейс с кучей методов не обязателен — можно определить отдельную функцию под каждый нужный доступ.

---

## DTO на границе

Доменные типы (глубокие enum, ограниченные значения) **не сериализуй напрямую.** На границе контекста конвертируй в **DTO (data transfer object)** — плоский тип из примитивов — и сериализуй его. DTO — часть контракта между контекстами; меняй осторожно, формат контролируй вручную (не отдавай авто-магии библиотеки).

```
Domain -> from_domain -> DTO -> serialize -> JSON        // всегда успешно
JSON -> deserialize -> DTO -> to_domain: Result -> Domain // валидация ЗДЕСЬ
```

```rust
mod dto {
    pub struct Person { pub first: String, pub last: String } // все поля — примитивы

    impl Person {
        // from_domain не может упасть — домен уже валиден.
        pub fn from_domain(p: &domain::Person) -> Person {
            Person { first: p.first.value(), last: p.last.value() }
        }
        // to_domain возвращает Result — валидация примитивов в доменные типы.
        pub fn to_domain(self) -> Result<domain::Person, String> {
            let first = String50::create(self.first)?;
            let last = String50::create(self.last)?;
            Ok(domain::Person { first, last })
        }
    }
}
```

Пайплайн с сериализацией по краям: `json -> deserialize -> dto.to_domain() -> workflow -> dto.from_domain() -> serialize`. DTO-модуль держит обе функции (домен не знает о DTO). Правила перевода: newtype → примитив; `Option` → nullable; `Vec` → массив; choice-тип → тег + поле на вариант. Версионируй DTO — контракт нельзя ломать; несовместимость моделей между контекстами лечится ACL (см. communication-patterns).

---

## Чек-лист

- Существительные → типы (AND=struct, OR=enum); глаголы → функции.
- Примитивы → newtype (compile-time safety); ограниченные значения → приватное поле + `create -> Result` (валидация один раз).
- Инварианты выражай типами (`NonEmptyList`); флаги с невалидными комбинациями → choice-типы (make illegal states unrepresentable).
- Состояния сущности → enum состояний, не булевы флаги; переходы — функции через match.
- Workflow = `Command -> Result<Events, Error>`; события возвращай, не публикуй; I/O по краям; зависимости — `impl Fn` из composition root.
- Функции тотальные; эффекты (`Result`, `async`, `()`) — в сигнатуре; ошибки — `?`/`map`/`and_then`/`map_err` с error-track единого типа.
- На границе — DTO; валидация в `to_domain`; `from_domain` не падает.
