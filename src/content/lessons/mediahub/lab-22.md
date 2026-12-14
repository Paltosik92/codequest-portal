---
title: "Оформление заказа"
description: "Практическая работа №22 по созданию игрового магазина PixelPort. Оформление заказа."
slug: "mediahub/lab-22"
courseId: "mediahub"
number: 22
order: 220
status: "published"
demo: false
---

![Корзина с промокодом → «Оформить заказ» → игры в библиотеке игрока](/materials/mediahub/assets/screenshots/lab22-checkout.gif)

> **Сегодня ты сделаешь:** кнопка «Оформить заказ», которая с №11 только обещала «Скоро!», наконец заработает. Корзина отправит заказ на сервер, сервер сам посчитает сумму, запомнит, по какой цене куплена каждая игра, и не продаст одну игру дважды. Купленные игры появятся в библиотеке — у каждого игрока своей. Ты узнаешь, что такое **транзакция** и почему сервер никогда не верит цене из браузера.

## Тикет PIX-022

![Аня и Гоша смотрят, как нажатие кнопки «Купить» проходит через браузер, сервер и базу](/materials/mediahub/assets/tickets/pix-022.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> У нас есть витрина, отзывы, админка со скидками — а купить ничего нельзя! Главная кнопка магазина пишет «Скоро». Хочу: нажал «Оформить заказ» — игры в библиотеке, корзина пуста. Библиотека у каждого игрока своя, а не две игры, нарисованные для красоты. Если игра уже куплена — второй раз её не продаём. И важно: если завтра поставим скидку, в истории должна остаться цена, за которую игрок реально купил.

**Критерии приёмки**

- [ ] `POST /api/orders` с телом `{ playerId, gameIds, promoCode }` создаёт заказ: 201 и заказ с суммой, посчитанной сервером.
- [ ] Пустая корзина, неизвестный игрок, несуществующая игра, неизвестный промокод — 400 с ошибками по полям.
- [ ] Игра, которая у игрока уже есть, — 409 с понятным объяснением; заказ не создаётся целиком.
- [ ] В строке заказа хранится цена на момент покупки: изменение скидки её не меняет.
- [ ] `GET /api/players/{id}/library` — купленные игры игрока с ценой и датой покупки.
- [ ] Купленную игру нельзя удалить из каталога (409), и база тоже этого не даёт.
- [ ] «Оформить заказ» в корзине: при успехе — «Заказ №… оформлен», корзина пуста; при ошибке — сообщение сервера.
- [ ] Библиотека показывает игры выбранного игрока и обновляется при смене игрока.

## Что понадобится

Продолжай проект из №21. В первом терминале Git Bash перейди в `server` и задай `PGPASSWORD` по шагу 5 работы №18. Оставь сервер остановленным до применения миграции. Второй терминал открой в корне репозитория с `package.json`.

**Сценарий занятия.** Сначала оформим заказ через REST Client за Nova и посмотрим, какие записи появились в базе. Затем оформим другой заказ через корзину за игрока с пустой библиотекой. Данные предыдущих работ сохранятся. В этом проекте покупка учебная, подключения к платёжной системе нет.

## Шаг 1. Что такое заказ

Nova покупает Orbital Echo и Lantern Valley за один раз. Номер заказа, дата и покупатель общие, а игры и их цены различаются. Поэтому одну покупку из двух игр запишем в три строки двух таблиц.

| Таблица | Строка — это | Столбцы |
| --- | --- | --- |
| `orders` | один заказ | `id`, `player_id`, `created_at`, `promo_code`, `total` |
| `order_lines` | одна игра в заказе | `order_id`, `game_id`, `price` |

Тот же приём, что в №17 со связью игр и тегов: `order_lines` связывает заказы и игры «многие ко многим». Но здесь в связующей таблице есть **своя информация** — `price`.

### Самостоятельно. Что попадёт в заказ

В корзине Orbital Echo за 1299 ₽ и Lantern Valley за 599 ₽. Nova применила `PIXEL10`. По правилу из №11 скидка по промокоду округляется вниз. Запиши две цены в `order_lines` и итог в `orders`. Должна ли сумма цен в библиотеке совпасть с итогом?

<details>
<summary>Сверить расчёт</summary>

| Что сохраняем или вычисляем | Значение |
| --- | --- |
| Цена первой игры на момент покупки | 1299 ₽ |
| Цена второй игры на момент покупки | 599 ₽ |
| Сумма до промокода | 1898 ₽ |
| Скидка по промокоду | `1898 * 10 / 100` с отбрасыванием дробной части, 189 ₽ |
| Итог заказа | 1709 ₽ |

В строке хранится цена игры с её собственной скидкой на момент оформления. Промокод применяется к заказу целиком. Поэтому сумма двух цен в библиотеке на 189 ₽ больше итога заказа.

</details>

Завтра администратор может снизить цену Lantern Valley до 299 ₽. В каталоге изменится `games.final_price`, а в строке старого заказа останется `order_lines.price = 599`. В опыте 3 сравним оба значения.

В запросе браузер передаёт номер игрока, номера игр и промокод. Сервер сам получает цены из базы и рассчитывает итог. В шаге 6 проверим, что случится, если вручную добавить в JSON поле `total`.

## Шаг 2. Сущности и миграция

Создай `server/Data/Order.cs`:

```csharp
namespace PixelPort.Api.Data;

// Заказ: кто, когда и сколько заплатил
public class Order
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; }
    public string? PromoCode { get; set; }
    public int Total { get; set; }

    public int PlayerId { get; set; }
    public Player Player { get; set; } = null!;

    public List<OrderLine> Lines { get; set; } = [];
}
```

И `server/Data/OrderLine.cs`:

```csharp
namespace PixelPort.Api.Data;

// Строка заказа: какая игра и по какой цене её купили
public class OrderLine
{
    public int OrderId { get; set; }
    public Order Order { get; set; } = null!;

    public int GameId { get; set; }
    public Game Game { get; set; } = null!;

    // Цена на момент покупки: скидка завтра изменится, а заплачено было столько
    public int Price { get; set; }
}
```

В `server/Data/PixelPortDb.cs` рядом с `DbSet<Review>` добавь два набора. Оставь существующие свойства на месте.

```csharp
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderLine> OrderLines => Set<OrderLine>();
```

А в конец `OnModelCreating`, после блока `model.Entity<Review>(…)`:

```csharp
        model.Entity<Order>(order =>
        {
            order.Property(o => o.CreatedAt).HasDefaultValueSql("now()");
            order.Property(o => o.PromoCode).HasMaxLength(20);
            order.ToTable(table => table.HasCheckConstraint("ck_orders_total", "total >= 0"));
        });

        model.Entity<OrderLine>(line =>
        {
            // Одна игра — одна строка заказа: составной первичный ключ
            line.HasKey(l => new { l.OrderId, l.GameId });

            // Купленную игру удалить нельзя: она в чьей-то библиотеке
            line.HasOne(l => l.Game)
                .WithMany()
                .OnDelete(DeleteBehavior.Restrict);
        });
```

- **Составной ключ** `HasKey(l => new { l.OrderId, l.GameId })`. У строки заказа нет своего `Id`: её однозначно определяет пара «заказ + игра». Заодно одна игра не попадёт в один заказ дважды.
- **`WithMany()` без аргумента.** Связь есть, но список строк заказа у класса `Game` нам не нужен — игре незачем знать, кто её покупал.
- **`Restrict`** — урок №18 и №21: по умолчанию EF Core поставил бы каскад, и удаление игры молча стёрло бы её из чужих покупок.

В терминале 1 из папки `server` выполни `dotnet ef dbcontext info` и сверь имя базы со своей `pixelport_app_<код>`. Затем создай и примени миграцию. Если `AddOrders` уже создана при предыдущем прохождении, проверь `dotnet ef migrations list` и не создавай её повторно.

```bash
dotnet ef migrations add AddOrders
dotnet ef database update
```

> ✅ **Контрольная точка 1.** В `psql` подключись к своей базе приложения, как в шаге 8 работы №18. Выполни `\d order_lines`. Найди составной ключ `pk_order_lines` и два внешних ключа. Для связи с `orders` ожидается `ON DELETE CASCADE`, а для связи с `games` — `ON DELETE RESTRICT`.

Объясни разницу на одном примере. Если удалить заказ, его строки потеряют смысл. А если удалить игру из каталога, строка уже оформленного заказа должна сохраниться. Поэтому база отклонит удаление такой игры.

## Шаг 3. Эндпоинт заказа

В `server/GameDtos.cs` после `NewReview` добавь четыре записи. При чтении сравни `NewOrder` с `OrderInfo`. Какие поля появятся только после обработки запроса сервером?

```csharp
// Заказ: кто покупает и что. Цены клиент не присылает — их знает только сервер
public record NewOrder(int PlayerId, int[]? GameIds, string? PromoCode);

public record OrderLineInfo(int GameId, string Title, int Price);

public record OrderInfo(
    int Id,
    DateTime CreatedAt,
    string Player,
    List<OrderLineInfo> Games,
    int Subtotal,
    int Discount,
    int Total);

// Игра в библиотеке игрока
public record LibraryItem(int GameId, string Slug, string Title, int Price, DateTime PurchasedAt, int OrderId);
```

Создай `server/OrderEndpoints.cs`. Внутри `MapOrderEndpoints` найди четыре пронумерованных блока. Проследи путь заказа Nova с `gameIds: [1, 6]`. Обрати внимание, в каких ветках метод завершится до создания объекта `Order`.

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api.Data;

namespace PixelPort.Api;

public static class OrderEndpoints
{
    // Промокоды живут на сервере: список в браузере — только подсказка покупателю
    private static readonly Dictionary<string, int> PromoCodes = new()
    {
        ["PIXEL10"] = 10,
        ["WINTER25"] = 25,
    };

    public static void MapOrderEndpoints(this WebApplication app)
    {
        var api = app.MapGroup("/api");

        api.MapPost("/orders", async (PixelPortDb db, NewOrder input) =>
        {
            // 1. Проверяем запрос: кто покупает, что и с каким промокодом
            var errors = new Dictionary<string, string[]>();

            Player? player = await db.Players.FindAsync(input.PlayerId);
            if (player is null)
            {
                errors["playerId"] = [$"Игрока с id {input.PlayerId} нет"];
            }

            int[] gameIds = (input.GameIds ?? []).Distinct().ToArray();
            List<Game> games = await db.Games.Where(game => gameIds.Contains(game.Id)).ToListAsync();
            if (gameIds.Length == 0)
            {
                errors["gameIds"] = ["Корзина пуста"];
            }
            else if (games.Count < gameIds.Length)
            {
                IEnumerable<int> missing = gameIds.Except(games.Select(game => game.Id));
                errors["gameIds"] = [$"Этих игр нет в каталоге: {string.Join(", ", missing)}"];
            }

            string promoCode = input.PromoCode?.Trim().ToUpperInvariant() ?? "";
            int promoPercent = 0;
            if (promoCode != "" && !PromoCodes.TryGetValue(promoCode, out promoPercent))
            {
                errors["promoCode"] = [$"Промокода «{promoCode}» нет"];
            }

            if (errors.Count > 0)
            {
                return Results.ValidationProblem(errors);
            }

            // 2. Одну игру дважды не продаём
            List<string> owned = await db.OrderLines
                .Where(line => line.Order.PlayerId == player!.Id && gameIds.Contains(line.GameId))
                .Select(line => line.Game.Title)
                .ToListAsync();
            if (owned.Count > 0)
            {
                return Results.Problem(
                    statusCode: StatusCodes.Status409Conflict,
                    title: "Игра уже куплена",
                    detail: $"У {player!.Nickname} уже есть: {string.Join(", ", owned)}. Убери из корзины то, что уже куплено.");
            }

            // 3. Цены берём из базы, а не от клиента — и запоминаем в строках заказа
            var order = new Order
            {
                Player = player!,
                CreatedAt = DateTime.UtcNow,
                PromoCode = promoCode == "" ? null : promoCode,
                Lines = games.Select(game => new OrderLine { Game = game, Price = game.FinalPrice }).ToList(),
            };
            int subtotal = order.Lines.Sum(line => line.Price);
            order.Total = subtotal - subtotal * promoPercent / 100;

            // 4. Заказ и все его строки — одной транзакцией: либо всё, либо ничего
            db.Orders.Add(order);
            await db.SaveChangesAsync();

            return Results.Created($"/api/orders/{order.Id}", ToInfo(order));
        });

        api.MapGet("/players/{id:int}/library", async (PixelPortDb db, int id) =>
        {
            if (!await db.Players.AnyAsync(player => player.Id == id))
            {
                return Results.Problem(
                    statusCode: StatusCodes.Status404NotFound,
                    title: "Игрок не найден",
                    detail: $"Игрока с id {id} нет");
            }

            List<LibraryItem> library = await db.OrderLines
                .Where(line => line.Order.PlayerId == id)
                .OrderByDescending(line => line.Order.CreatedAt)
                .Select(line => new LibraryItem(
                    line.GameId, line.Game.Slug, line.Game.Title,
                    line.Price, line.Order.CreatedAt, line.OrderId))
                .ToListAsync();
            return Results.Ok(library);
        });
    }

    private static OrderInfo ToInfo(Order order)
    {
        List<OrderLineInfo> games = order.Lines
            .Select(line => new OrderLineInfo(line.GameId, line.Game.Title, line.Price))
            .ToList();
        int subtotal = games.Sum(game => game.Price);
        return new OrderInfo(
            order.Id, order.CreatedAt, order.Player.Nickname,
            games, subtotal, subtotal - order.Total, order.Total);
    }
}
```

Разберём `POST /api/orders` по пронумерованным комментариям.

1. **Проверки** — как в №19 и №20: собираем все ошибки в словарь и отвечаем одним `ValidationProblem`. `Distinct()` убирает повторы: если в запросе `[3, 3]`, купим одну игру. Игры загружаем одним запросом `Where(game => gameIds.Contains(game.Id))` — в SQL это `WHERE id = ANY (…)`. Если нашлось меньше, чем просили, `Except` покажет, каких нет.
2. **Повторная покупка.** Сервер ищет совпадения с предыдущими заказами игрока. Если Nova уже купила игру 6 и прислала `[6, 3]`, ответ будет 409. Весь запрос завершится до создания заказа, поэтому игра 3 тоже не попадёт в библиотеку. Это отдельная проверка от `Distinct()`, который убирает повторения внутри одного запроса.
3. **Цены из базы.** `Price = game.FinalPrice` — цена со скидкой прямо сейчас, она и записывается в строку. Скидка промокода считается от суммы, округление вниз — так же, как в корзине (`calculateTotals` из №11).
4. **Сохранение.** Один `Add` для заказа — и EF Core сам добавит все строки из `Lines`. Об этом — следующий шаг.

Промокоды из `cart.ts` нужны для предварительного расчёта на экране. Сервер проверяет код по собственному словарю. Сравни, как обрабатывается `pixel10` в обоих местах. Если клиент и сервер получили разные суммы, подтверждение заказа должно показать `total` из ответа сервера.

`GET /api/players/{id}/library` собирает библиотеку из строк заказов: игра, цена из строки, дата из заказа. Обрати внимание на `line.Order.CreatedAt` и `line.Game.Title` внутри `Select`: EF Core сам сделает `JOIN` трёх таблиц.

В `server/Program.cs` после `app.MapAdminEndpoints();` и перед `app.Run();` добавь `app.MapOrderEndpoints();`. В `src` пока ничего не меняй. Сначала опробуем маршруты отдельно от формы.

## Шаг 4. Транзакция: всё или ничего

Для заказа из двух игр нужно записать одну строку в `orders` и две в `order_lines`. Представь, что первая вставка прошла, а последняя нарушила внешний ключ. Без общей транзакции в истории мог бы остаться заказ с неверным составом.

**Транзакция** позволяет зафиксировать все изменения вместе или отменить их при сбое. Ниже показана схема выполнения. Строки с многоточиями не нужно вводить в `psql`.

```sql
BEGIN;
INSERT INTO orders …;
INSERT INTO order_lines …;
INSERT INTO order_lines …;
COMMIT;   -- всё прошло: изменения видят все
-- или ROLLBACK; — что-то сломалось: базы как будто никто не трогал
```

В этом проекте EF Core сохраняет заказ и его строки в PostgreSQL одним вызовом `SaveChangesAsync`. По умолчанию изменения одного такого вызова применяются атомарно. Если одна вставка завершится ошибкой, остальные изменения этого сохранения откатятся.

Если разделить запись между двумя вызовами без общей транзакции, первый может успеть зафиксировать заказ до сбоя второго. В опытах 1 и 2 сравним оба варианта.

**Граница этой гарантии.** Проверка предыдущих покупок выполняется до сохранения. Два одновременных запроса могут успеть пройти её. Составной ключ `(order_id, game_id)` не запрещает одинаковую игру в двух разных заказах. Эту ситуацию разберём в опыте 4.

## Шаг 5. Купленную игру не удалить

Внешний ключ с `Restrict` не даст базе удалить купленную игру, но пользователь получит 500. Нужно понятное объяснение, как с отзывами. В `AdminEndpoints.cs` в `DELETE` после проверки отзывов, перед `db.Games.Remove(game);`, добавь:

```csharp
            int purchases = await db.OrderLines.CountAsync(line => line.GameId == id);
            if (purchases > 0)
            {
                return Results.Problem(
                    statusCode: StatusCodes.Status409Conflict,
                    title: "Игру нельзя удалить",
                    detail: $"Игру «{game.Title}» уже купили ({purchases}). Купленная игра остаётся в библиотеках игроков.");
            }
```

Когда у игры есть и отзывы, и покупки, первой сработает проверка отзывов. Чтобы увидеть новое сообщение о покупке, в конце работы возьмём игру без отзывов.

## Шаг 6. Проверяем в .http

Запусти `dotnet watch` из `server`. В `server/pixelport.http` перед запросом `### Файлы сервера наружу не отдаются` вставь блок ниже. Для исходных данных Nova имеет номер 1, BearPaw — 2. Сверь их через `GET /api/players` из №19. Если номера отличаются, поправь их в телах запросов и пути библиотеки.

До первой отправки заказа проверь цены через `GET /api/games/1`, `/api/games/6` и `/api/games/3`. В расчётах ниже использованы 1299, 599 и 599 ₽. Если в №21 у Neon Circuit осталась скидка 75%, её цена будет 374 ₽. Верни исходные 60% через админку для сравнения с примером.

```http
### Заказ: Nova покупает Orbital Echo и Lantern Valley с промокодом → 201
POST {{host}}/api/orders
Content-Type: application/json

{ "playerId": 1, "gameIds": [1, 6], "promoCode": "pixel10" }

### Ещё раз Lantern Valley → 409
POST {{host}}/api/orders
Content-Type: application/json

{ "playerId": 1, "gameIds": [6, 3] }

### Пустая корзина и чужой промокод → 400 с двумя ошибками
POST {{host}}/api/orders
Content-Type: application/json

{ "playerId": 1, "gameIds": [], "promoCode": "FREE" }

### Лишнее поле total → 201, итог сервер вычисляет по базе
POST {{host}}/api/orders
Content-Type: application/json

{ "playerId": 2, "gameIds": [3], "total": 1 }

### Библиотека Nova → 200, две игры
GET {{host}}/api/players/1/library

### Библиотека несуществующего игрока → 404
GET {{host}}/api/players/99/library
```

### Контрольная точка 2. Сравни заказ и библиотеку

Выполни запросы по одному. На первом прохождении ожидаются статусы **201, 409, 400, 201, 200, 404**. Перед каждым `POST` предскажи, изменится ли библиотека.

- Для первого заказа сверь `subtotal = 1898`, `discount = 189` и `total = 1709` с расчётом из шага 1. Запиши фактический номер заказа из `id`. Номера могут идти с пропусками.
- Во втором запросе игрок уже купил Lantern Valley. Открой библиотеку Nova. Там должны остаться две игры из первого заказа. Neon Circuit в неё не добавилась.
- В ответе 400 на третий запрос найди два ключа в `errors` — `gameIds` и `promoCode`.
- В четвёртом запросе передано `"total": 1`. Такого свойства в `NewOrder` нет. Сравни итог BearPaw с `finalPrice` из `GET /api/games/3`.

**Проверь сохранённые строки.** В `psql` в своей базе приложения сначала выполни команду ниже. Когда клиент попросит номер, введи только число из поля `id` первого заказа, затем выполни запрос SELECT.

```text
\prompt 'Номер заказа: ' order_id
```

```sql
SELECT o.id, g.title, l.price, o.total
FROM orders AS o
JOIN order_lines AS l ON l.order_id = o.id
JOIN games AS g ON g.id = l.game_id
WHERE o.id = :order_id
ORDER BY g.title;
```

У двух строк одно значение `total`. Если сложить эти два одинаковых значения, получится двойная сумма. Для подсчёта стоимости отдельных игр смотри на `l.price`.

**Сохрани покупки для следующего шага.** При повторном прохождении уже купленные игры дадут 409. Это ожидаемо. Для проверки формы выбери через `GET /api/players` третьего игрока и запроси его библиотеку по `GET /api/players/{id}/library`, заменив `{id}` номером. Запомни ник игрока, для которого вернулся пустой массив `[]`. Если у всех есть покупки, выбери игрока, у которого ещё нет игр 1, 6 и 3, и запиши исходное количество. Сбрасывать базу не нужно.

## Шаг 7. Корзина оформляет заказ

В терминале 2 из корня проекта запусти `npm run watch`. В конец `src/models.ts` добавь типы ниже. Сопоставь их с записями в `GameDtos.cs`. Для отправки нужен `NewOrder`, а для сообщения об успехе — `Order`.

```ts
// Заказ: кто и что покупает. Цен здесь нет — их знает сервер
export interface NewOrder {
  playerId: number;
  gameIds: number[];
  promoCode: string;
}

export interface OrderLine {
  gameId: number;
  title: string;
  price: number;
}

export interface Order {
  id: number;
  createdAt: string;
  player: string;
  games: OrderLine[];
  subtotal: number;
  discount: number;
  total: number;
}

export interface LibraryItem {
  gameId: number;
  slug: string;
  title: string;
  price: number;
  purchasedAt: string;
  orderId: number;
}
```

В `api.ts` в импорт типов добавь `LibraryItem`, `NewOrder` и `Order`. Комментарий `// ===== Игроки и отзывы: только с сервером =====` поменяй на `// ===== Игроки, отзывы, заказы: только с сервером =====` и после `fetchReviews` добавь:

```ts
export async function fetchLibrary(playerId: number): Promise<LibraryItem[]> {
  return getJson<LibraryItem[]>(`${API_BASE}/players/${playerId}/library`);
}
```

А в самый конец файла:

```ts
export function postOrder(input: NewOrder): Promise<ApiResult<Order>> {
  return sendJson<Order>("POST", `${API_BASE}/orders`, input);
}
```

`sendJson` из №21 пригодился сразу: новый запрос — три строки.

**Разметка.** В `cart.html` после блока `#cart-empty` (перед `</main>`) добавь:

```html
    <div class="empty-state" id="order-done" hidden>
      <h2 id="order-done-title">Заказ оформлен</h2>
      <p id="order-done-text"></p>
      <a class="button" href="library.html">В библиотеку</a>
    </div>
```

**Логика.** В `main.ts`:

1. В первой строке импортируй ещё тип `Order`; из `./api.js` — ещё `postOrder`; из `./player.js` — ещё `getCurrentPlayer`.
2. В разделе «Страница корзины» после `checkoutButton` добавь `const orderDone = document.querySelector<HTMLDivElement>("#order-done");`, а после `let promoPercent = 0;` — `let promoCode = "";`.
3. Внутри обработчика `promoForm` сохрани существующие присваивания `promoPercent`. В ветке `percent === undefined` добавь `promoCode = "";`, а в `else` — `promoCode = promoInput?.value.trim() ?? "";`. Так в заказ попадёт только применённый код. Текст, который покупатель просто набрал в поле, ещё не применён.
4. Замени старый обработчик `checkoutButton?.addEventListener("click", …)` из №11 целиком, от первой строки до закрывающего `});`. Ниже сразу две функции и подключение кнопки. Не оставляй прежнее сообщение «Скоро!».

```ts
function showOrderDone(order: Order): void {
  setText("#order-done-title", `Заказ №${order.id} оформлен`);
  setText(
    "#order-done-text",
    `${order.player}, игр в заказе: ${order.games.length}, оплачено ${formatPrice(order.total)}. Они уже в твоей библиотеке.`,
  );
  if (cartEmpty !== null) {
    cartEmpty.hidden = true;
  }
  if (orderDone !== null) {
    orderDone.hidden = false;
  }
}
```

Теперь добавь ниже `checkout`. Сначала найди место, где собирается тело запроса. Затем найди `return` при неудаче и строку `cart.clear()`. Почему их порядок важен для покупателя?

```ts
async function checkout(): Promise<void> {
  const player = getCurrentPlayer();
  if (!USE_API || player === undefined) {
    setText("#checkout-message", "Заказы принимает сервер магазина: открой корзину на localhost:5080.");
    return;
  }

  // Отправляем только что купить. Сколько это стоит, сервер посчитает сам
  const gameIds = getCartGames(games, cart).map((game) => game.id);
  setText("#checkout-message", "Оформляем заказ…");
  if (checkoutButton !== null) {
    checkoutButton.disabled = true;
  }

  let result;
  try {
    result = await postOrder({ playerId: player.id, gameIds, promoCode });
  } catch (error) {
    setText("#checkout-message", error instanceof Error ? error.message : "Не удалось оформить заказ");
    return;
  } finally {
    if (checkoutButton !== null) {
      checkoutButton.disabled = false;
    }
  }

  if (!result.ok) {
    // 400 — ошибки по полям, 409 — объяснение в detail
    setText("#checkout-message", Object.values(result.errors).flat().join(" ") || result.message);
    return;
  }

  cart.clear();
  saveIds("cart", cart);
  updateCartCount();
  promoPercent = 0;
  promoCode = "";
  setText("#checkout-message", "");
  renderCart();
  showOrderDone(result.data);
}

checkoutButton?.addEventListener("click", checkout);
```

- **`getCartGames(games, cart)`, а не `[...cart]`.** Помнишь опыт 5 из №21: в `localStorage` может лежать номер удалённой игры. Отправляем только то, что корзина реально показывает, иначе сервер ответит 400 «Этих игр нет в каталоге».
- **Кнопка блокируется на время запроса.** В `finally` кнопка снова становится доступной, даже если сеть оборвалась. Отдельный запрос из другой вкладки эта блокировка не остановит.
- **Сообщение об ошибке.** У 400 текст лежит в `errors` по полям — склеиваем их в одну строку. У 409 полей нет, и `||` берёт `result.message` (это `detail` из ответа).
- **Корзину очищаем только после успеха.** При ответе 409 пользователь должен иметь возможность убрать уже купленную игру и повторить заказ. После ответа 201 сохраняем пустое множество, обнуляем промокод и показываем данные заказа.

## Шаг 8. Библиотека с сервера

В `library.html` замени секцию «Купленные игры» целиком, от открывающего `<section>` до соответствующего `</section>`. Сохрани соседний раздел «Желаемое» из №12. Обе секции нужны на странице.

```html
    <section>
      <h2 id="library-title">Купленные игры</h2>
      <ul class="library-list" id="library-list"></ul>
      <div class="empty-state" id="library-empty" hidden>
        <p>Здесь пока пусто. Положи игру в корзину и оформи заказ — она появится в библиотеке.</p>
        <a class="button" href="index.html#catalog">В каталог</a>
      </div>
      <p class="library-offline" id="library-offline" hidden>
        Покупки хранятся на сервере магазина: библиотеку видно, когда магазин работает со своим сервером.
      </p>
    </section>
```

Создай `src/library.ts`. Проследи, откуда берутся имя в заголовке, цена игры и дата покупки. Затем найди проверку `#library-list`. Благодаря ей общую функцию запуска можно вызывать и на других страницах.

```ts
import type { LibraryItem } from "./models.js";
import { fetchLibrary } from "./api.js";
import { getCurrentPlayer } from "./player.js";
import { formatPrice } from "./price.js";
import { setText, useFallbackImage } from "./dom.js";

function createLibraryItem(item: LibraryItem): HTMLLIElement {
  const li = document.createElement("li");

  const cover = document.createElement("img");
  cover.src = `img/${item.slug}.png`;
  cover.alt = "";
  cover.width = 80;
  cover.height = 107;
  useFallbackImage(cover);

  const link = document.createElement("a");
  link.href = `game.html?id=${item.gameId}`;
  link.textContent = item.title;

  const date = new Date(item.purchasedAt).toLocaleDateString("ru-RU");
  li.append(cover, link, ` — куплено ${date} за ${formatPrice(item.price)}`);
  return li;
}

async function renderLibrary(): Promise<void> {
  const list = document.querySelector<HTMLUListElement>("#library-list");
  const empty = document.querySelector<HTMLElement>("#library-empty");
  const player = getCurrentPlayer();
  if (list === null || player === undefined) {
    return;
  }

  const items = await fetchLibrary(player.id);
  list.replaceChildren(...items.map(createLibraryItem));
  setText("#library-title", `Купленные игры: ${player.nickname} (${items.length})`);
  if (empty !== null) {
    empty.hidden = items.length > 0;
  }
}

export async function setupLibrary(): Promise<void> {
  if (document.querySelector("#library-list") === null) {
    return;
  }
  await renderLibrary();
  // Сменили игрока — показываем его библиотеку
  document.addEventListener("playerchange", renderLibrary);
}

export function showLibraryOffline(): void {
  const offline = document.querySelector<HTMLElement>("#library-offline");
  if (offline !== null) {
    offline.hidden = false;
  }
}
```

`playerchange` — событие, которое с №19 посылает переключатель «Играю как…». Отзывы на него уже подписаны, теперь и библиотека: выбрал другого игрока — увидел его игры.

В `src/main.ts` добавь `import { setupLibrary, showLibraryOffline } from "./library.js";`. Внутри `start` замени существующий блок `if (USE_API) … else …` с переключателем игрока и админкой следующим фрагментом. Дальнейшую загрузку каталога оставь на месте.

```ts
    if (USE_API) {
      await setupPlayerSwitch();
      await setupAdminForm();
      await setupLibrary();
    } else {
      showAdminOffline();
      showLibraryOffline();
    }
```

`setupLibrary` — после `setupPlayerSwitch`: библиотеке нужен текущий игрок.

В `css/styles.css` после правила `.remove-button` добавь:

```css
.library-list {
  display: grid;
  gap: 12px;
  padding: 0;
  list-style: none;
}
```

Сохрани файлы и дождись успешной сборки во втором терминале. Открой `http://localhost:5080/library.html`, затем **Network → Fetch/XHR**. Переключись между Nova и BearPaw. Найди два разных номера игрока в адресах запросов. Для первого прохождения ожидаются две игры у Nova и одна у BearPaw.

### Контрольная точка 3. Покупка через браузер
1. Выбери игрока с пустой библиотекой из шага 6. В шапке проверь ник. Убери из корзины лишние игры. В текущей версии библиотека связана с игроком, а корзина хранится по коду студента из №11 и при смене игрока не очищается.
2. Добавь Orbital Echo и Lantern Valley. Примени `PIXEL10` и нажми «Оформить заказ». В Network найди `POST /api/orders`. Во вкладке Payload проверь `playerId`, `gameIds` и `promoCode`. В ответе 201 сравни номер заказа и итог 1709 ₽ с сообщением на странице. Счётчик корзины должен стать равным 0.
3. Перейди по ссылке «В библиотеку». Появились две игры по 1299 ₽ и 599 ₽. Объясни, почему их цены в сумме дают 1898 ₽ при итоге заказа 1709 ₽.
4. Переключись на BearPaw, затем вернись к своему игроку. Список должен обновиться без F5.
5. Положи в корзину Lantern Valley и Neon Circuit. Повторная покупка Lantern Valley даст 409. Проверь, что корзина сохранила обе игры, а Neon Circuit не добавилась в библиотеку.
6. Открой витрину через Live Server. Если корзина пуста, сначала добавь игру. При оформлении должна появиться подсказка про сервер. На странице библиотеки в этом режиме видно пояснение.

### Самостоятельно. Как различить два конфликта

В админке на порту 5080 создай отдельную пробную игру со свободным адресом, например `order-demo`. Убедись на её странице, что отзывов нет. Убери из корзины игры предыдущего опыта и купи только пробную игру. Теперь попробуй удалить её через админку.

<details>
<summary>Какой ответ ожидается</summary>

В Network у запроса `DELETE` должен быть статус 409. В `detail` указано, что игру купили. У Neon Circuit тот же статус мог бы появиться из-за отзывов ещё до проверки покупок. Пробная игра останется в библиотеке.

</details>

![Повторная покупка: сервер объясняет, что не так](/materials/mediahub/assets/screenshots/lab22-conflict.webp)

## 🔧 Сломай нарочно

**Опыт 1. Сбой посередине.** В `OrderEndpoints.cs` прямо перед `db.Orders.Add(order);` добавь строку с несуществующей игрой:

```csharp
            order.Lines.Add(new OrderLine { GameId = 999, Price = 0 });
```

В терминале сервера дождись применения правок. В `psql` выполни `SELECT COUNT(*) FROM orders;` и запиши число. Выбери свободную пару игрока и игры через запрос библиотеки. В `pixelport.http` отправь `POST /api/orders`, например с телом `{ "playerId": 4, "gameIds": [2] }`. Если получен 409, эта игра уже куплена и выполнение до опыта не дошло. Выбери другую пару. При добавлении строки с несуществующей игрой ожидается 500.

```text
23503: insert or update on table "order_lines" violates foreign key constraint "fk_order_lines_games_game_id"
```

Снова посчитай заказы — **столько же**. `INSERT` в `orders` успел выполниться, но строка заказа не прошла, и база откатила всю транзакцию. Строку с 999 пока не убирай.

**Опыт 2. Два сохранения.** Строки `db.Orders.Add(order);` и `await db.SaveChangesAsync();` замени на:

```csharp
            List<OrderLine> lines = order.Lines;
            order.Lines = [];
            db.Orders.Add(order);
            await db.SaveChangesAsync(); // сначала заказ
            order.Lines = lines;
            await db.SaveChangesAsync(); // потом строки
```

После применения правок повтори запрос с той же парой. Снова ожидается 500, но число заказов выросло на один. Первое сохранение успело зафиксировать заказ, второе завершилось ошибкой. В `psql` выполни `SELECT id, player_id, total FROM orders WHERE id NOT IN (SELECT order_id FROM order_lines) ORDER BY id DESC;`. Запиши номер только что созданного заказа без строк и проверь номер игрока и сумму.

А теперь первой строкой этого куска добавь

```csharp
            await using var transaction = await db.Database.BeginTransactionAsync();
```

и после второго `SaveChangesAsync` — `await transaction.CommitAsync();`. Ещё раз — 500, но новой «сироты» нет: оба сохранения внутри одной **явной** транзакции, а без `CommitAsync` она откатывается. Так делают, когда без нескольких сохранений не обойтись.

Верни код шага 3. Убери строку с номером 999 и явную транзакцию, восстанови один вызов `db.Orders.Add(order);` и один `await db.SaveChangesAsync();`. В `psql` сверь `SELECT current_database(), current_user;`. Для очистки в своей базе укажи номер пробного заказа, записанный выше. Условие дополнительно проверяет, что у него нет строк.

```text
\prompt 'Номер пробного заказа без строк: ' test_order_id
```

```sql
DELETE FROM orders AS o
WHERE o.id = :test_order_id
  AND NOT EXISTS (SELECT 1 FROM order_lines AS l WHERE l.order_id = o.id)
RETURNING o.id;
```

Должен вернуться только указанный номер. Если получено `DELETE 0`, сначала выясни, есть ли у заказа строки.

**Опыт 3. Скидка после покупки.** Открой библиотеку Nova и запиши цену Lantern Valley. В админке запомни исходную скидку и временно установи 50%. При исходной цене 599 ₽ витрина покажет 299 ₽. Обнови библиотеку. В ней сохранилась цена строки заказа 599 ₽. В запросе библиотеки замени `line.Price` на `line.Game.FinalPrice`, дождись перезапуска и обнови страницу. Теперь цена старой покупки меняется вместе с каталогом. Объясни ошибку, верни `line.Price` и исходную скидку.

**Опыт 4. Два заказа сразу.** На `localhost:5080` открой консоль DevTools и выполни (CaptainWhiskers покупает Hollow Bell двумя запросами одновременно):

```js
const order = () => fetch("api/orders", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ playerId: 4, gameIds: [9] }),
}).then((response) => response.status);
await Promise.all([order(), order()]);
```

Часто ответ — `[201, 201]`: оба запроса проверили «а нет ли уже?», оба увидели «нет», и оба купили. Открой библиотеку CaptainWhiskers — Hollow Bell там **дважды**. Если вышло `[201, 409]`, попробуй с другой игрой ещё пару раз. Блокировка кнопки защищает от двойного клика, но не от двух вкладок или скрипта. Проверка в коде — это вежливость, а гарантию даёт только база: уникальный индекс, как у отзывов в №19. Как его поставить — квест ★★.

## Дополнительные квесты

### ★ Сколько потрачено

Под заголовком библиотеки покажи «Стоимость игр до промокодов: N ₽». Посчитай сумму `item.price` через `reduce`, как в корзине. Для Nova сравни её с `total` первого заказа. Объясни, каких данных не хватает в `LibraryItem` для расчёта фактических расходов и почему один заказ с двумя играми нужно учитывать один раз.

### ★★ Купить дважды нельзя — даже одновременно

Сделай так, чтобы опыт 4 перестал работать. Уникальный индекс должен лежать на одной таблице, а игрок хранится в `orders`, игра — в `order_lines`. Добавь в `OrderLine` поле `PlayerId` (копия покупателя из заказа), уникальный индекс `(PlayerId, GameId)`, новую миграцию. При сохранении поймай `DbUpdateException`, у которого внутри `PostgresException` с кодом `23505`, и верни 409. Проверь: опыт 4 даёт `[201, 409]`, а «сирот» в `orders` нет — объясни почему.

### ★★★ Чек заказа

После оформления покажи чек: страница `order.html?id=…` с номером заказа, датой и временем, игроком, списком игр с ценами, суммой, скидкой по промокоду и итогом. Понадобится `GET /api/orders/{id}` (нет такого заказа — 404) и `ToInfo` из шага 3. Загрузить заказ вместе с игроком и играми помогут `Include` и `ThenInclude` — найди их в документации EF Core. В корзине после успешного заказа — ссылка «Открыть чек», в библиотеке у каждой игры — ссылка на её заказ (`orderId` в ответе уже есть). Дату со временем выведи через `toLocaleString("ru-RU")`.

## Вопросы к защите

1. Почему в запросе заказа нет цен и суммы? Что было бы, если бы сервер их принимал?
2. Зачем хранить цену в `order_lines`, если она есть в `games`? Покажи на опыте 3.
3. Что такое транзакция? Где она в нашем коде, если мы не писали `BEGIN`?
4. Что показали опыты 1 и 2? Когда нужна явная транзакция `BeginTransactionAsync`?
5. Почему при 409 Neon Circuit тоже не куплен, хотя его у Nova не было?
6. Что за ключ у `order_lines`? Почему у строки заказа нет своего `Id`?
7. Почему у внешнего ключа на `orders` каскад, а на `games` — `Restrict`?
8. Почему корзина отправляет `getCartGames(…)`, а не всё, что лежит в `localStorage`?
9. Почему блокировки кнопки недостаточно, чтобы не продать игру дважды (опыт 4)?

## Если не получилось

- **Первый заказ в браузере возвращает 409.** Сверь выбранного игрока с `playerId` в Payload и проверь его библиотеку. Покупки из REST Client уже сохранены.
- **В корзине есть скидка, а в заказе её нет.** Проверь значение `promoCode` после нажатия «Применить» и в отправленном JSON.
- **При ошибке пропадают игры из корзины.** Найди `return` после `if (!result.ok)`. Он должен завершать обработку до `cart.clear()`.
- **У всех игроков один список.** Проверь подписку на `playerchange` и вызов `getCurrentPlayer()` внутри `renderLibrary`.
- **При удалении купленной игры сообщение только об отзывах.** Проверь порядок условий в `AdminEndpoints.cs` и воспроизведи опыт на игре без отзывов.

## Сдача

Покажи заказ, его строки в базе и библиотеку покупателя. Объясни разницу между ценой игры сегодня и ценой в истории заказа. Верни изменения из опытов. Останови обе команды `watch` через Ctrl+C. В первом терминале выполни `unset PGPASSWORD`. Команды ниже выполняй во втором терминале из корня проекта. При ошибке сборки исправь её до коммита.

```bash
npm run build
git add server src js cart.html library.html css/styles.css
git status
git commit -m "Add checkout with server-side orders and player library"
git push
```

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `HasKey(l => new { l.OrderId, l.GameId })` | Составной первичный ключ |
| `HasOne(…).WithMany()` | Связь без обратного списка |
| `Where(game => ids.Contains(game.Id))` | `WHERE id = ANY (…)`: много записей одним запросом |
| `ids.Distinct()`, `a.Except(b)` | Убрать повторы; что есть в `a`, но нет в `b` |
| `dict.TryGetValue(key, out value)` | Найти в словаре без исключения |
| `SaveChangesAsync()` | Все изменения — одной транзакцией |
| `db.Database.BeginTransactionAsync()`, `CommitAsync()` | Явная транзакция на несколько сохранений |
| `BEGIN` / `COMMIT` / `ROLLBACK` | Транзакция в SQL |
| `Object.values(obj).flat()` | Все значения объекта одним массивом |
| `Promise.all([a(), b()])` | Запустить запросы одновременно и дождаться всех |
| `toLocaleDateString("ru-RU")` | Дата по-русски: 06.11.2026 |
