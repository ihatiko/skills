# Scott Wlaschin — Domain Modeling Made Functional (дистиллят)

Ядро навыка **функционального/типового моделирования [F]**. Идея книги: моделировать домен
типами и функциями так, чтобы **невалидные состояния было невозможно выразить** («make illegal
states unrepresentable»), а сигнатуры функций не лгали. Код = документация = исполняемая спека.

Теги: **[F]** функциональное/типовое моделирование (основной вес), **[S]** стратегический DDD,
**[T]** тактический DDD, **[A]** архитектура.

---

## Часть 0. Стратегия и архитектура (кратко)

### Business events / Event Storming [S]
- Суть: домен понимается через **бизнес-события** (в прошедшем времени, факт), а не через данные.
  Событие → команда → workflow → новые события.
- Как: воркшоп со всеми стейкхолдерами, стикеры на стене, timeline. Расширять цепочку событий до
  границ системы, ловить пробелы в требованиях. Reporting/read-models — тоже часть домена.
- Даёт: общую модель домена, находит пропущенные требования и связи между командами.

### Command → Events как форма workflow [S][F]
- Событие триггерит **команду** (в повелительном наклонении: «Do this»), команда запускает workflow,
  на выходе — список событий. Это идеально ложится на ФП: workflow = функция `Command -> Events`.
- Не каждое событие имеет команду (бывают по расписанию: `MonthEndClose`, `OutOfStock`).

### Subdomains → Bounded Contexts, Ubiquitous Language, Context Map [S]
- Домен = «то, в чём эксперт эксперт». Разбить проблемное пространство на subdomains → в решении
  им соответствуют **bounded contexts** (автономные подсистемы с чёткой границей).
- Core / supportive / generic домены — приоритизировать core.
- **Ubiquitous Language**: имена в коде = слова эксперта (`Order`, `OrderQuantity`), НЕ `OrderFactory`,
  `OrderManager`, `OrderHelper`. У каждого контекста свой диалект (одно слово ≠ одно значение везде).
- Отношения контекстов [S]: Shared Kernel, Customer/Supplier (Consumer-Driven Contract), Conformist,
  **Anti-Corruption Layer (ACL)** — транслятор между чужим и своим языком.

### Функциональная архитектура: Onion + I/O на краях [A]
- **Onion Architecture**: домен в центре, зависимости направлены внутрь. Вместо DI-контейнера —
  передача зависимостей как параметров функций.
- **Keep I/O at the edges**: домен чистый; чтение/запись БД, рандом, мутации — только по краям
  (начало/конец workflow). Сочетается с **persistence ignorance**.
- Workflow всегда внутри одного контекста, не сквозной. Функция workflow не *публикует* события — она
  их *возвращает*. Избегать внутренних domain events (скрытые зависимости) — вместо этого дописывать
  шаг в конец пайплайна.
- **Trust boundary**: на входе контекста — валидация (input gate/ACL), внутри всё доверенное; output
  gate «теряет» приватные данные (напр. номер карты не уходит в shipping).
- DTO ↔ domain types на границе, сериализация в JSON/XML.

---

## Часть 1. Основы типов [F]

### Тип = множество значений [F]
- Суть: в ФП **тип — это просто имя для множества возможных значений** входа/выхода функции. Не класс:
  нет поведения, нет наследования. Функция описывается сигнатурой `input -> output`.
- Values (не «variables»): неизменяемы, без поведения. Функции — тоже values (things), их можно
  передавать/возвращать.
- F#: `let add1 x = x + 1` // `int -> int`; `let add x y = x + y` // `int -> int -> int`.
  Типы выводятся; generic — `'a`.

### AND-типы = records (product types) [F]
- Суть: комбинация «И» — нужны все поля сразу. Документируется как `A AND B AND C`.
```fsharp
type FruitSalad = { Apple: AppleVariety; Banana: BananaVariety; Cherries: CherryVariety }
// конструирование и деконструкция одинаковым синтаксисом:
let p = {First="Alex"; Last="Adams"}
let {First=f; Last=l} = p        // или p.First
```
- Даёт: сгруппированные, обязательные данные; structural equality из коробки.

### OR-типы = discriminated unions (sum / choice types) [F]
- Суть: комбинация «ИЛИ» — выбор одного из вариантов. **Главный инструмент моделирования.** Тег
  нужен, чтобы различать варианты (даже с одинаковым внутренним типом).
```fsharp
type FruitSnack =
    | Apple  of AppleVariety
    | Banana of BananaVariety
    | Cherries of CherryVariety
// enum-подобный (без данных):
type Currency = EUR | USD
// деконструкция — только через match:
let printQty q =
    match q with
    | UnitQuantity u     -> printfn "%i units" u
    | KilogramQuantity k -> printfn "%g kg" k
```
- Cases — не подклассы: `UnitQuantity` и `KilogramQuantity` — не типы, а варианты `OrderQuantity`.
- Даёт: явный набор возможностей; компилятор предупреждает о непокрытых case в match.

### Алгебраическая система типов [F]
- Любой составной тип строится из меньших через AND (product) и OR (sum). Ровно те же AND/OR, что и в
  текстовой документации домена → типы почти дословно повторяют спеку и читаются экспертом.

### Simple types = single-case union (обёртки для value objects) [F]
- Суть: оборачивать примитивы (`string`, `int`) в доменный тип с именем из Ubiquitous Language.
```fsharp
type CustomerId = CustomerId of int
type OrderId    = OrderId of int
type WidgetCode = WidgetCode of string
let cid = CustomerId 42                 // конструктор = имя case
let (CustomerId inner) = cid            // деконструкция; часто прямо в параметре
let processCustomerId (CustomerId inner) = ...
```
- Даёт: **нельзя перепутать `OrderId` с `CustomerId`** (compile error), хотя оба — `int`. Тип-safety.
- Перф: обёртки чуть медленнее; варианты — type alias (без safety), `[<Struct>]`, или коллекция целиком
  `UnitQuantities of int[]` (data-oriented). Сначала моделируй просто, потом оптимизируй.

### Моделирование Option, Result, unit, коллекций [F]
- **Нет null** для records/unions. Отсутствие значения — `Option`:
```fsharp
type Option<'a> = Some of 'a | None
type PersonalName = { FirstName:string; MiddleInitial: string option; LastName:string }
```
- Ошибки — `Result` (см. railway):
```fsharp
type Result<'Success,'Failure> = Ok of 'Success | Error of 'Failure
```
- **unit** `()` — «нет значимого выхода». `unit` в сигнатуре = сигнал о side-effect
  (`SaveCustomer = Customer -> unit`, `NextRandom = unit -> int`).
- Коллекции: в домене всегда `list` (иммутабельный): `Lines : OrderLine list`.
- Организация файлов: типы раньше функций; простые типы выше сложных (F# требует объявления до
  использования). Для набросков — `module rec` / `and`, но в проде — правильный dependency order.

---

## Часть 2. Моделирование домена типами [F]

### Паттерны домена → типы [F]
- Simple values → simple types (не `int`/`string`, а `OrderId`/`ProductCode`).
- Combinations (AND) → records. Choices (OR) → choice types. Workflows → функции.
- Неизвестный тип-плейсхолдер: `type Undefined = exn` → `type CustomerInfo = Undefined` (компилируется,
  но при попытке написать функцию заставит уточнить).

### Workflow как функция; сложные входы/выходы [F]
```fsharp
type ValidateOrder = UnvalidatedOrder -> ValidatedOrder
```
- Много выходов И → record (`PlaceOrderEvents`). Много выходов ИЛИ → choice type.
- Много входов И → отдельные параметры (для partial application/DI) ИЛИ record (если связаны).
  Зависимость (напр. `ProductCatalog`) → отдельный параметр.

### Документирование эффектов в сигнатуре [F]
- «Эффект» = то, что функция делает помимо основного выхода. **Делать эффекты явными в типе.**
```fsharp
type ValidateOrder = UnvalidatedOrder -> Result<ValidatedOrder, ValidationError list>  // error effect
type ValidateOrder = UnvalidatedOrder -> Async<Result<ValidatedOrder, ValidationError list>> // + async
// алиасы, чтобы не уродовать сигнатуры:
type AsyncResult<'s,'f> = Async<Result<'s,'f>>
```
- `Result`/`Async` «заразны»: как только появились в шаге, всплывают вверх до top-level.

### Value Objects vs Entities [T]
- **Value Object**: без идентичности, взаимозаменяем; равенство по всем полям (structural). Обязан быть
  иммутабельным (изменил часть — это другой объект). Примеры: имя, адрес, деньги, `WidgetCode`.
  В F# structural equality бесплатно.
- **Entity**: устойчивая идентичность при изменении данных; равенство по id/key. Есть жизненный цикл.
  Примеры: order, customer, invoice.
```fsharp
type Contact = { ContactId: ContactId; PhoneNumber: PhoneNumber; EmailAddress: EmailAddress }
// равенство только по id — override Equals/GetHashCode + [<CustomEquality;NoComparison>]
// ЛУЧШЕ: [<NoEquality;NoComparison>] — запретить сравнение целиком, сравнивать .ContactId явно
```
- Id в choice-Entity хранить «внутри» каждого case (весь id доступен при match), а не «снаружи».
- Иммутабельность + Entity: изменение = копия с `with`, id сохраняется:
  `let updated = {initialPerson with Name="Joe"}`. Изменение обязано быть в сигнатуре:
  `UpdateName = Person -> Name -> Person` (а не `-> unit`).

### Aggregates [T]
- Суть: коллекция связанных Entities как единое целое; **top-level Entity = aggregate root**. Aggregate —
  **consistency boundary** и **атомарная единица персистентности/транзакции/передачи**.
- Все изменения — через корень (иммутабельность делает это неизбежным: правка `OrderLine` требует
  копии `Order`). Корень «знает», как сохранить консистентность (напр. пересчитать `AmountToBill`).
- **Ссылки между агрегатами — по id, не по объекту**: `Order` хранит `CustomerId`, а не `Customer`
  (иначе изменение клиента = изменение заказа). Разные агрегаты независимы.
- Одна транзакция = один агрегат. Список Customers — не агрегат (нет корня/границы).

---

## Часть 3. Целостность и «illegal states unrepresentable» [F] (ядро)

### Constrained values через smart constructor [F]
- Суть: реальные значения почти всегда ограничены (диапазон, формат). Гарантировать невозможность
  создать невалидное значение: **private конструктор + `create`-функция, возвращающая `Result`**. После
  создания данные иммутабельны → проверять больше никогда не нужно, никакого defensive coding.
```fsharp
type UnitQuantity = private UnitQuantity of int   // приватный конструктор
module UnitQuantity =                              // модуль с именем типа
    let create qty : Result<UnitQuantity,string> =
        if qty < 1     then Error "UnitQuantity can not be negative"
        elif qty > 1000 then Error "UnitQuantity can not be more than 1000"
        else Ok (UnitQuantity qty)
    let value (UnitQuantity qty) = qty             // распаковка (приватный конструктор ломает pattern-match извне)
```
- Даёт: `UnitQuantity` **всегда** 1..1000; невалидное состояние невыразимо; меньше тестов.

### Units of measure (числовая type-safety) [F]
```fsharp
[<Measure>] type kg
[<Measure>] type m
let fiveKilos = 5.0<kg>
// fiveKilos = fiveMeters  // compile error
type KilogramQuantity = KilogramQuantity of decimal<kg>
```
- Даёт: нельзя перепутать кг/метры, секунды/мс, x/y, валюты. Zero-cost (только компилятор).

### Инварианты через типы: NonEmptyList [F]
- Суть: если инвариант выразим типом — выразить (напр. «в заказе всегда ≥1 строки»).
```fsharp
type NonEmptyList<'a> = { First: 'a; Rest: 'a list }   // не может быть пустым по конструкции
type Order = { OrderLines : NonEmptyList<OrderLine> }
```
- Даёт: инвариант enforced компилятором, без unit-тестов.

### Make illegal states unrepresentable [F] — ключевой приём
**Флаги/опции, допускающие невалидные комбинации, заменять choice-типами и отдельными типами.**

- Verified/Unverified email:
```fsharp
// ПЛОХО: type CustomerEmail = { EmailAddress: EmailAddress; IsVerified: bool }
//   — неясно когда сбрасывать флаг; можно случайно выставить true; security breach.
type CustomerEmail =
    | Unverified of EmailAddress
    | Verified   of VerifiedEmailAddress   // ОТДЕЛЬНЫЙ тип с приватным конструктором
// VerifiedEmailAddress создаёт ТОЛЬКО сервис верификации → Verified нельзя подделать.
type SendPasswordResetEmail = VerifiedEmailAddress -> ...  // правило в сигнатуре
```
- «Нужен email ИЛИ адрес» (минимум один):
```fsharp
// ПЛОХО: оба option → могут быть оба None (нарушает правило)
type BothContactMethods = { Email: EmailContactInfo; Address: PostalContactInfo }
type ContactInfo =
    | EmailOnly    of EmailContactInfo
    | AddrOnly     of PostalContactInfo
    | EmailAndAddr of BothContactMethods   // ровно 3 валидных случая
```
- Validated/Unvalidated address: два разных типа, `ValidatedAddress` с приватным конструктором,
  создаётся только сервисом валидации → `ValidatedOrder` физически не может содержать непроверенный адрес.
- Даёт: «compile-time unit tests»; невалидные ситуации не существуют в коде; тип = документация.

### Consistency [T]
- Внутри агрегата: считать производное из сырого (сумма строк) или пересчитывать в корне при изменении;
  сохранять агрегат атомарно.
- Между контекстами/агрегатами: **eventual consistency** через сообщения/события (не two-phase commit).
  Варианты при потере сообщения: ничего (списать), reconciliation (переслать), compensating action
  (откат/refund). Guideline: **одна транзакция — один агрегат**. Если транзакция сама по себе имеет id
  (перевод денег) — моделировать её как отдельную Entity (`MoneyTransfer`).
- Общие ограничения для нескольких агрегатов — через общий тип (`NonNegativeMoney`) или общие
  валидационные функции (плюс ФП: функции не привязаны к объекту).

---

## Часть 4. Workflow как пайплайн; состояния [F]

### Order как набор состояний (вместо флагов) [F]
- Суть: документ/entity проходит жизненный цикл. **Отдельный тип на каждое состояние** + top-level
  choice. Убирает опциональные поля и conditional-код.
```fsharp
// ПЛОХО: { IsValidated:bool; IsPriced:bool; AmountToBill: decimal option } — неявные состояния, опции.
type ValidatedOrder = { OrderId:OrderId; CustomerInfo:CustomerInfo; ShippingAddress:Address
                        BillingAddress:Address; OrderLines: ValidatedOrderLine list }
type PricedOrder    = { (* ...как Validated + *) OrderLines: PricedOrderLine list; AmountToBill: BillingAmount }
type Order =
    | Unvalidated of UnvalidatedOrder
    | Validated   of ValidatedOrder
    | Priced      of PricedOrder
```
- Новое состояние (напр. `RefundedOrder`) добавляется, не ломая существующее.

### State machines [F]
- Простые бизнес-машины (несколько состояний, несколько переходов): состояние → тип, весь набор →
  choice; переход → функция `State -> ... -> State` через match.
```fsharp
type ShoppingCart =
    | EmptyCart
    | ActiveCart of ActiveCartData
    | PaidCart   of PaidCartData
let addItem cart item =
    match cart with
    | EmptyCart -> ActiveCart {UnpaidItems=[item]}
    | ActiveCart {UnpaidItems=xs} -> ActiveCart {UnpaidItems = item::xs}
    | PaidCart _ -> cart
```
- Даёт: у каждого состояния своё разрешённое поведение (правило в типе); все состояния документированы;
  форсирует обдумать все edge cases (что если verify уже verified? remove из empty?).

### Зависимости как параметры-функции [F]
- Суть: зависимость (сервис, каталог) моделируется **функциональным типом** — минимальный «интерфейс».
  Не тащить тяжёлый `IProductCatalog`, а взять ровно нужную функцию.
```fsharp
type CheckProductCodeExists = ProductCode -> bool
type CheckAddressExists = UnvalidatedAddress -> AsyncResult<CheckedAddress,AddressValidationError>
type GetProductPrice = ProductCode -> Price
type ValidateOrder =
    CheckProductCodeExists          // зависимость
     -> CheckAddressExists          // зависимость
     -> UnvalidatedOrder            // вход
     -> AsyncResult<ValidatedOrder,ValidationError list>  // выход
```
- Зависимости — первыми в параметрах (удобно для partial application). Guideline: в **публичном API**
  зависимости скрыты (`PlaceOrder -> AsyncResult<...>`), во **внутренних шагах** — явные.

### Long-running workflows / Sagas [S][A]
- Медленные шаги (человек, другой отдел) → сохранять состояние в storage между шагами, разбить на
  мини-workflow, связанные событиями. State machine — каркас: load state → transition → save state.
  Много состояний → Process Manager.

---

## Часть 5. Функции и композиция [F]

### Functions are things; HOF; currying; partial application [F]
- Функции — first-class: вход/выход/параметр. HOF — функции над функциями.
- **Currying**: любая многопараметрическая функция = серия одно-параметрических; в F# все функции
  каррированы.
- **Partial application**: подставить часть аргументов → новая функция с «запечёнными» параметрами.
  Это **функциональный DI**.
```fsharp
let sayGreeting greeting name = printfn "%s %s" greeting name  // string -> string -> unit
let sayHello = sayGreeting "Hello"                             // string -> unit
```

### Total functions [F]
- Суть: у каждого входа — определённый выход, без исключений. Сигнатура не должна лгать.
- `twelveDividedBy : int -> int` с `failwith` для 0 — ложь. Чинить двумя способами:
  - **ограничить вход**: `NonZeroInteger -> int` (0 просто не входит в множество);
  - **расширить выход**: `int -> int option` (None для undefined).
- Даёт: сигнатура = полная документация всех входов/выходов; предсказуемость.

### Композиция и piping [F]
- Композиция: выход одной = вход другой; информация о промежуточном скрыта.
```fsharp
let add1ThenSquare x = x |> add1 |> square    // |> — pipe
```
- Приложение целиком строится композицией: low-level → service → workflow → controller/dispatcher.
- Проблема несовпадения «форм»: `int` vs `Option<int>`, list, Result, Async. Решение — привести обе
  стороны к общему («наименьшему общему кратному») типу: `5 |> add1 |> Some |> printOption`.

### Function types направляют реализацию [F]
- Реализовать шаг как value с аннотацией типа + лямбда — ошибки локализуются в теле функции:
```fsharp
let validateOrder : ValidateOrder =
    fun checkProductCodeExists checkAddressExists unvalidatedOrder -> ...
```

### Adapter functions / lifting [F]
- Преобразовать функцию из одной «формы» в другую («function transformer»).
```fsharp
// предикат -> passthrough (вернуть вход, если ок):
let predicateToPassthru errorMsg f x = if f x then x else failwith errorMsg
```
- «Lifting» разнородных значений к общему типу: события `OrderPlaced`/`AcknowledgmentSent`/
  `BillableOrderPlaced` → общий `PlaceOrderEvent`; опции/значения → `list` (`List.singleton`,
  `listOfOption`) → единый `PlaceOrderEvent list`.

### Functional dependency injection / composition root [F]
- Зависимости передаются явными параметрами сверху вниз до самого нижнего helper'а. На вершине —
  **composition root** (близко к entry point: `main`, `Application_Start`), собирает сервисы и
  partial-application'ом печёт их в workflow.
```fsharp
let placeOrder checkProductExists checkAddressExists getProductPrice
               createOrderAcknowledgmentLetter sendOrderAcknowledgment : PlaceOrderWorkflow =
    fun unvalidatedOrder -> ...
```
- Слишком много зависимостей → возможно функция делает слишком много; либо группировать в record; либо
  предварительно «печь» сложные зависимости (endpoint/credentials) в дочернюю функцию до передачи —
  промежуточные функции не должны знать о них.
- Тестируемость: зависимости — простые stub-функции прямо в тесте, без mock-библиотек. Функции
  stateless, чистые, side-effects в параметрах.

---

## Часть 6. Работа с ошибками — Railway-Oriented Programming [F] (ядро)

### Классификация ошибок [F]
- **Domain errors** — ожидаемая часть бизнеса (invalid product code, out of stock) → моделировать в
  типах, обсуждать с экспертом. **Panics** — неизвестное состояние (OOM, divide-by-zero) → exception,
  ловить на верхнем уровне. **Infrastructure errors** (timeout, auth) → по ситуации, часто как domain.
- Domain errors — choice type, отдельный case на вид ошибки:
```fsharp
type PlaceOrderError =
    | Validation of ValidationError
    | Pricing    of PricingError
    | RemoteService of RemoteServiceError
```
- Даёт: явная документация «что может пойти не так»; компилятор ловит непокрытые case; ошибки — тоже
  Ubiquitous Language.

### Two-track model / switch functions [F]
- «Switch»-функция: `'a -> Result<'b,'e>` (рельса раздваивается: success/failure). Проблема: two-track
  выход не стыкуется с one-track входом следующего шага. Решение — адаптеры **bind** и **map**.

### bind, map, mapError, tee, sequence [F]
```fsharp
// bind (flatMap): switch-функцию -> two-track. Цепочка switch-функций "в серию".
let bind switchFn twoTrackInput =
    match twoTrackInput with
    | Ok success  -> switchFn success
    | Error failure -> Error failure

// map: one-track функцию -> two-track (успех оборачивается в Ok).
let map f aResult =
    match aResult with
    | Ok success -> Ok (f success)
    | Error failure -> Error failure

// mapError: преобразовать тип ошибки (error-track должен быть ОДНОГО типа вдоль всего пайплайна).
let mapError f aResult =
    match aResult with
    | Ok success -> Ok success
    | Error failure -> Error (f failure)
```
- Использование:
```fsharp
let placeOrder unvalidatedOrder =
    unvalidatedOrder
    |> validateOrder |> Result.mapError PlaceOrderError.Validation   // первый — без bind
    |> Result.bind (priceOrder >> Result.mapError PlaceOrderError.Pricing)
    |> Result.map acknowledgeOrder     // one-track → map
    |> Result.map createEvents
```
- На success-track тип может меняться пошагово; на error-track — единый тип (приводить через `mapError`
  к общему choice-типу).
- **tee** — dead-end/fire-and-forget функция (logging, запись в БД) в пайплайн:
```fsharp
let tee f x = f x; x                 // ('a -> unit) -> ('a -> 'a)
let adaptDeadEnd f = Result.map (tee f)
```
- **Exception → Result** адаптер (для чужого кода): `try Ok(serviceFn x) with :? TimeoutException as ex -> Error {...}`.
- **sequence**: `Result<'a> list -> Result<'a list>` (список результатов → результат списка; первая
  ошибка обрывает). Нужно при валидации строк заказа через `List.map ... |> Result.sequence`.
```fsharp
let prepend firstR restR =
    match firstR, restR with
    | Ok first, Ok rest -> Ok (first::rest)
    | Error e, _ -> Error e
    | _, Error e -> Error e
let sequence xs = List.foldBack prepend xs (Ok [])
```
- Даёт: happy-path остаётся чистым (нет вложенных if/try), ошибка проскакивает мимо остальных шагов.
- Сохранить ВСЕ ошибки (не первую) — **applicatives** (композиция «параллельно»); детали за скобками.

### Computation expressions (result / asyncResult) [F]
- Суть: прячут `bind` за синтаксисом; `let!` = «распаковать Result и работать со значением напрямую».
```fsharp
let placeOrder unvalidatedOrder = result {
    let! validatedOrder = validateOrder unvalidatedOrder |> Result.mapError PlaceOrderError.Validation
    let! pricedOrder    = priceOrder validatedOrder     |> Result.mapError PlaceOrderError.Pricing
    let  ackOption      = acknowledgeOrder pricedOrder      // без Result — обычный let
    let  events         = createEvents pricedOrder ackOption
    return events
}
// builder: member Return(x)=Ok x; member Bind(x,f)=Result.bind f x
```
- Композируемы (result внутри result). Для `Async<Result<...>>` — `asyncResult { ... }`. Тип ошибки
  внутри блока должен совпадать (всё равно `mapError`).

### Monad (без мистики) [F]
- Монада = (1) структура данных (`Result`), (2) `return`/`pure` (тут `Ok`) + `bind`/`flatMap`,
  (3) законы. Монадная функция = «switch»-функция. Applicative — комбинирует значения параллельно.

---

## Часть 7. Сериализация и DTO [F][A]

### Persistence vs Serialization; DTO на границе [F]
- Persistence — состояние переживает процесс. Serialization — доменный тип → сериализуемое представление.
- **Domain types не сериализовать напрямую** (глубокие choice/constrained). Конвертировать в **DTO** —
  плоский тип из примитивов — и сериализовать его. DTO — часть **контракта** между контекстами
  (менять осторожно; контролировать формат вручную, не отдавать библиотеке auto-magic).
```fsharp
Domain -> (fromDomain) -> DTO -> serialize -> JSON     // всегда успешно
JSON -> deserialize -> DTO -> (toDomain: Result) -> Domain   // валидация здесь
```
- Пайплайн workflow с сериализацией по краям:
  `json |> deserialize |> dtoToDomain |> workflow |> dtoFromDomain |> serialize`.

### fromDomain / toDomain [F]
```fsharp
module Dto =
  type Person = { First:string; Last:string; Birthdate:DateTime }   // все поля примитивы
  module Person =
    let fromDomain (p:Domain.Person) : Dto.Person =                 // без Result — не может упасть
        { First = String50.value p.First; Last = String50.value p.Last
          Birthdate = Birthdate.value p.Birthdate }
    let toDomain (dto:Dto.Person) : Result<Domain.Person,string> = result {
        let! first = String50.create "First" dto.First
        let! last  = String50.create "Last"  dto.Last
        let! bd    = Birthdate.create dto.Birthdate
        return { First=first; Last=last; Birthdate=bd } }
```
- DTO-модуль держит обе функции (домен не знает о DTO). Обёртка JSON-сериализатора конвертирует
  exception → Result. Deserialize: `mapError` к общему `DtoError`, затем `result {}`.

### Перевод доменных типов в DTO (шпаргалка) [F]
- Single-case union → нижележащий примитив (`ProductCode of string` → `string`).
- Option → `null` (ref) / `Nullable<int>` (value).
- Record → record, каждое поле → DTO-эквивалент. List/seq/set → массив.
- Map → массив key-value записей ИЛИ два параллельных массива.
- Enum-подобный union → .NET enum (int) [обрабатывать неизвестное значение] или string.
- Tuple → специальный record.
- Choice type → record с полем-`Tag` (или bit-флаги) + поле на каждый case, ненужные = null.
  Десериализация: match по Tag, проверять что данные не null.
- Generics — если сериализатор поддерживает; иначе конкретный тип на каждый случай.
- Версионирование DTO: поддерживать несколько версий (контракт нельзя ломать).

---

## Часть 8. Persistence [F][A]

### Push persistence to the edges [F]
- Домен-функции чистые: не грузят и не пишут БД, а **возвращают решение** как choice type; I/O — по краям
  («sandwich»: I/O → pure → I/O).
```fsharp
type InvoicePaymentResult = FullyPaid | PartiallyPaid of Invoice
let applyPayment unpaidInvoice payment : InvoicePaymentResult =   // чистая, легко тестируется
    let updated = unpaidInvoice |> applyPayment payment
    if isFullyPaid updated then FullyPaid else PartiallyPaid updated
// command handler на краю: load из БД -> applyPayment -> match -> запись в БД / событие
```
- Если решение зависит от чтения в середине — «layer cake» из pure/I/O; либо разбить на мини-workflow.
- **Repository pattern не нужен** — вместо одного интерфейса с кучей методов определяется отдельная
  функция под каждый нужный доступ к I/O.

### CQS / CQRS [F][A]
- **CQS**: функции, возвращающие данные, без side-effects; функции с side-effects возвращают `unit`
  («asking a question should not change the answer»).
```fsharp
type InsertData = Data -> DbResult<Unit>
type ReadData   = Query -> DbResult<Data>
type UpdateData = Data -> DbResult<Unit>
type DeleteData = Key  -> DbResult<Unit>
// DbResult<'a> = AsyncResult<'a,DbError>; DbConnection скрыт partial application.
```
- **CQRS**: не переиспользовать один тип для чтения и записи (read возвращает денормализованное/
  вычисленное/несколько сущностей; write — только ссылки по id). Разные типы → разные модули
  (read model / write model) → эволюционируют независимо. Можно и разные хранилища (write оптим. под
  запись, read — под запросы; read eventually consistent).
- **Event Sourcing** (часто с CQRS): персистить не состояние, а события изменений; текущее состояние —
  реплей событий («accountants don't use erasers»).

### Bounded context владеет своим хранилищем [S]
- Контекст владеет своей схемой, меняет когда угодно; никто не лезет в его БД напрямую (только public
  API/копия). Иначе — скрытая связанность через общие данные.
- Reporting/BI — отдельный домен: копировать данные из контекстов (подписка на события или ETL),
  своя multidimensional БД («cube»); формальная доменная модель почти не нужна.

### Реляционные БД [F][A]
- ФП-модели хорошо ложатся на реляционки (данные отдельно от поведения). Table ≈ коллекция records;
  SELECT/WHERE ≈ map/filter. Но БД хранит примитивы → распаковывать доменные типы.
- Choice types → «все case в одной таблице» (флаги + nullable-колонки) ИЛИ «case на таблицу» (child
  таблицы, больше NOT NULL-ограничений).
- Вложенные типы: Entity → отдельная таблица (FK на родителя); Value Object → inline в родителя.
- Читать — как из ненадёжного источника: `toDomain` возвращает `Result` (валидация полей) либо
  `panicOnError`. Тип-провайдеры (напр. FSharp.Data.SqlClient) проверяют SQL в compile-time.
- Транзакция = один агрегат; консистентность и атомарность персистентности связаны.

---

## Часть 9. Эволюция дизайна с типами [F]

Общий принцип: **добавил поле/поменял зависимость в типе → компилятор выдаёт ошибки, которые ведут
за руку** через все места, требующие правки. После устранения ошибок — уверенность в корректности.
Новую фичу почти всегда добавляют **новым сегментом пайплайна**, не трогая стабильный код.

- **Change 1 — shipping charges**: новый шаг `AddShippingInfoToOrder : PricedOrder -> PricedOrderWithShippingInfo`,
  вставлен между Price и Acknowledge. Новый тип состояния (`PricedOrderWithShippingInfo`) вместо поля в
  `PricedOrder` → нельзя перепутать порядок шагов, нет «дефолтного значения — бага». Категоризация через
  active patterns отделяет классификацию от бизнес-логики.
- Сегменты пайплайна также добавляют logging/metrics/audit, authorization (уводит на failure-track),
  динамически по конфигу.
- **Change 2 — VIP**: **хранить вход бизнес-правила («customer is VIP»), а не выход («free shipping»)** —
  правила поменяются, модель нет. Не флаг `IsVip`, не состояние клиента, а ортогональный choice
  `VipStatus = Normal | Vip` (легко добавить `LoyaltyCardStatus` рядом). Free shipping — новый сегмент.
- **Change 3 — promotion codes**: `PromotionCode of string` (тип, не голый string). Ветвление цены → не
  option, а самодокументирующий `PricingMethod = Standard | Promotion of PromotionCode`; зависимость
  меняется на «factory» `GetPricingFunction = PricingMethod -> GetProductPrice`. Скидка в заказе →
  `PricedOrderLine` становится choice `Product of ... | Comment of CommentLine` (shipping/billing не
  знают о промо). Показывает: **держать `ValidatedOrderLine` и `PricedOrderLine` раздельно** окупается.
  Контракт с downstream ломать нельзя → **consumer-driven contract**: узкий `ShippableOrderPlaced`
  (только products+qty+address) — меньше данных, реже меняется. Печать заказа — отдать PDF/HTML,
  shipping не знает содержимого. Усложнение цен → выделить Pricing в отдельный bounded context.
- **Change 4 — business hours constraint**: трансформер функции (adapter), сохраняющий сигнатуру →
  plug-in совместим:
```fsharp
let businessHoursOnly getHour onError onSuccess =
    if isBusinessHour (getHour()) then onSuccess() else onError()
// новый case ошибки: PlaceOrderError.OutsideBusinessHours; getHour инжектится для тестов
```

---

## Итоговые практики книги [F]
- Развить общее понимание домена (Event Storming, Ubiquitous Language) до низкоуровневого дизайна.
- Разбить решение на автономные decoupled bounded contexts; workflow = отдельный пайплайн с явными
  вход/выход.
- До кода — захватить требования типами: существительные → алгебраические типы (AND/OR), глаголы →
  функции. Типы = документация, всегда в синхроне с кодом.
- **Захватывать ограничения и бизнес-правила в типах — «make illegal states unrepresentable».**
- Функции — **pure** и **total** (каждый вход → явный документированный выход, эффекты в сигнатуре, без
  скрытых зависимостей).
- Реализация: композиция мелких функций; параметризация зависимостей (и отложенных решений); partial
  application для DI; функции-трансформеры (`bind` — адаптер switch→two-track); «lifting» к общему типу.
