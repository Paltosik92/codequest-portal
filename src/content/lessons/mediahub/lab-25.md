---
title: "Дашборд продаж"
description: "Практическая работа №25 по созданию игрового магазина PixelPort. Дашборд продаж."
slug: "mediahub/lab-25"
courseId: "mediahub"
number: 25
order: 250
status: "published"
demo: false
---

![Статистика продаж: итоги, выручка по жанрам и топ-5 игр](/materials/mediahub/assets/screenshots/lab25-stats.webp)

> **Сегодня ты сделаешь** страницу `stats.html` с выручкой, числом заказов, средним чеком, диаграммой по жанрам и топом пяти игр по выручке до промокодов. Агрегаты посчитает база, диаграмму нарисуешь в TypeScript с помощью SVG.

## Тикет PIX-025

![Аня показывает директору большой экран с графиками](/materials/mediahub/assets/tickets/pix-025.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Директор спросил: «Сколько мы заработали? Что продаётся?» А я открываю psql… Нужна страница, которую можно показать на совещании: четыре главных числа крупно, выручка по жанрам — картинкой, а не таблицей, и топ-5 игр. И чтобы цифры были живые — из базы, а не из моей таблички в Excel.

**Критерии приёмки**

- [ ] В базе есть история продаж за 30 дней: сервер заполняет её сам, если заказов нет.
- [ ] `GET /api/stats` возвращает выручку, число заказов, количество проданных игр, средний чек, скидки по промокодам, выручку по жанрам и топ-5 по выручке до промокодов.
- [ ] Все суммы и группировки считает база (`COUNT`, `SUM`, `GROUP BY`), а не C# в памяти.
- [ ] Нет заказов — нули, а не ошибка 500.
- [ ] `stats.html`: четыре карточки, SVG-диаграмма по жанрам (самый большой столбец во всю ширину), таблица топ-5 со ссылками на игры.
- [ ] Без сервера — понятное сообщение.
- [ ] Релиз `v0.3`: README описывает магазин с сервером, на коммите тег.

## Что понадобится

- Файл `materials/data/orders.json` из [материалов курса](/materials/mediahub/downloads/pixelport-materials.zip). В нём 26 заказов от пяти игроков.
- Основной проект PixelPort после №23. Закрой учебную копию `pixelport-bugs` из №24. В корне своего проекта выполни `git remote -v` и проверь владельца репозитория.
- Два терминала Git Bash. В первом перейди в `server` и задай `PGPASSWORD` по шагу 5 работы №18. Во втором останься в корне проекта.
- Отдельный сеанс `psql` в своей базе приложения. Выполни `SELECT current_database(), current_user, current_schema();`. Для этой работы нужны `pixelport_app_<код>`, твоя роль и схема `public`. Если видишь `bugs`, проверь подключение и выполни `SET search_path TO public;`.

**Вопрос для начала.** В №22 Nova купила две игры за один раз. В каких таблицах ты будешь считать число заказов, количество проданных игр и выручку после промокодов? Запиши ответ до открытия кода.

## Шаг 1. История продаж

В `psql` выполни `SELECT COUNT(*) FROM public.orders;` и запиши результат. Если в таблице есть покупки из №22, загрузчик пропустит начальные данные. Добавим его в проект, затем выберем, с какой историей работать.

Скопируй `materials/data/orders.json` в `server/Data/`. Загляни внутрь:

```json
{
  "player": "CaptainWhiskers",
  "daysAgo": 28,
  "time": "13:48",
  "promoCode": null,
  "games": [
    { "game": "lantern-valley", "price": 599 }
  ]
}
```

Поле `daysAgo` показывает, сколько дней отделяет покупку от даты **первого заполнения**. Сервер вычтет это число из текущей даты UTC и добавит время из файла. При следующем запуске записанные даты останутся прежними. Базовый дашборд покажет все заказы. Фильтр за последние несколько дней появится в дополнительном квесте.

Найди в файле две покупки Dune Runner. В старых заказах цена равна 999 ₽, в свежих — 749 ₽. Если взять текущую цену из `games` для обеих покупок, какую часть выручки мы потеряем?

Сидеру нужно знать проценты промокодов. Они уже есть в `OrderEndpoints.cs` — открой к ним доступ внутри проекта. Замени `private static readonly Dictionary<string, int> PromoCodes` на:

```csharp
    internal static readonly Dictionary<string, int> PromoCodes = new()
```

Здесь `internal` открывает доступ к полю `PromoCodes` другим классам той же сборки. Сохрани существующий список кодов и процентов под этой строкой. Теперь загрузчик и обработчик заказа используют один словарь.

В `server/Data/CatalogSeeder.cs` добавь этот фрагмент перед последней скобкой класса. Найди проверку `db.Orders.Any()` и проследи, какие строки метода будут пропущены, если в базе уже есть заказ.

```csharp
    private record SeedLine(string Game, int Price);
    private record SeedOrder(string Player, int DaysAgo, TimeSpan Time, string? PromoCode, List<SeedLine> Games);
    private record SeedOrders(List<SeedOrder> Orders);

    // История продаж для дашборда: если заказов нет, переносим их из orders.json.
    // Даты считаются от сегодняшнего дня — история всегда «свежая»
    public static int SeedOrdersIfEmpty(PixelPortDb db, string ordersPath)
    {
        if (db.Orders.Any())
        {
            return 0;
        }

        string json = File.ReadAllText(ordersPath);
        var seed = JsonSerializer.Deserialize<SeedOrders>(json, JsonSerializerOptions.Web)
            ?? throw new InvalidDataException($"Файл {ordersPath} пуст");

        var players = db.Players.ToDictionary(player => player.Nickname);
        var games = db.Games.ToDictionary(game => game.Slug);
        foreach (SeedOrder item in seed.Orders)
        {
            var order = new Order
            {
                Player = players[item.Player],
                CreatedAt = DateTime.UtcNow.Date.AddDays(-item.DaysAgo).Add(item.Time),
                PromoCode = item.PromoCode,
                Lines = item.Games
                    .Select(line => new OrderLine { Game = games[line.Game], Price = line.Price })
                    .ToList(),
            };
            int subtotal = order.Lines.Sum(line => line.Price);
            int percent = item.PromoCode is null ? 0 : OrderEndpoints.PromoCodes[item.PromoCode];
            order.Total = subtotal - subtotal * percent / 100;
            db.Orders.Add(order);
        }

        db.SaveChanges();
        return seed.Orders.Count;
    }
```

В `server/Program.cs` найди блок начальных данных из №19. После сообщения о количестве отзывов, внутри того же `using`, добавь вызов загрузчика. К этому моменту в базе уже должны быть игры и игроки.

```csharp
    string ordersPath = Path.Combine(app.Environment.ContentRootPath, "Data", "orders.json");
    int orders = CatalogSeeder.SeedOrdersIfEmpty(db, ordersPath);
    app.Logger.LogInformation("Начальные данные: добавлено заказов {Added}", orders);
```

### Выбери данные для отчёта

- **Заказов нет.** Пропусти блок удаления. При запуске сервер загрузит примеры из файла.
- **Есть покупки, которые хочешь сохранить.** Оставь их в базе. Контрольные числа в работе приведены для файла из комплекта. Для своих заказов получи значения запросом из шага 2 и сравнивай с ними API и страницу.
- **Все покупки учебные и их можно заменить примерами.** Только в этом случае используй блок ниже. Он удалит все заказы и купленные игры из библиотек игроков в этой базе.

<details>
<summary>Заменить ненужные тестовые заказы историей из комплекта</summary>

Останови сервер. В папке `server` выполни `dotnet ef dbcontext info`. В `psql` выполни `SELECT current_database(), current_user;`. Продолжай только при совпадении своей базы `pixelport_app_<код>` и роли. Выполняй строки в `psql` по очереди. До фиксации проверь число удалённых заказов по сообщению последнего `DELETE`.

```sql
BEGIN;
DELETE FROM public.order_lines;
DELETE FROM public.orders;

```

Если число совпало с исходным и эту историю можно удалить, выполни `COMMIT;`. В случае сомнений выполни `ROLLBACK;`. Не оставляй транзакцию открытой перед запуском приложения.

</details>

Запусти `dotnet run` из `server`. На пустой таблице в журнале ожидается «добавлено заказов 26». При сохранении прежней истории — «добавлено заказов 0».

> ✅ **Контрольная точка 1.** Выполни `SELECT COUNT(*), SUM(total) FROM public.orders;`. Для исходного файла ожидаются 26 заказов и 31 684 ₽. Перезапусти сервер и повтори запрос. Число заказов осталось прежним. Останови сервер перед правками в шаге 3.

## Шаг 2. Агрегаты: сначала в psql

### Сначала выясни, что означает одна строка

В `orders` одна строка соответствует заказу. В `order_lines` одна строка соответствует игре в заказе. Заказ Nova из №22 содержит две игры. Если соединить таблицы и сложить `orders.total` по строкам соединения, итог этого заказа попадёт в сумму дважды.

Выполни запросы по отдельности. Сохрани результаты для сверки с API.

```sql
SELECT COUNT(*) AS orders_count,
       COALESCE(SUM(total), 0) AS revenue
FROM public.orders;

SELECT COUNT(*) AS games_sold,
       COALESCE(SUM(price), 0) AS lines_total
FROM public.order_lines;
```

`COUNT` и `SUM` сворачивают строки таблицы в числа. `COALESCE` подставляет ноль, если сумма пустого набора равна `NULL`. Теперь добавь `GROUP BY`, чтобы получить отдельную строку для каждого жанра.

```sql
SELECT genres.name AS genre,
       COUNT(*) AS sold,
       SUM(order_lines.price) AS revenue
FROM order_lines
JOIN games ON games.id = order_lines.game_id
JOIN genres ON genres.id = games.genre_id
GROUP BY genres.name
ORDER BY revenue DESC;
```

### Самостоятельно. Куда делись 680 ₽

В учебной истории у «Приключений» 8 продаж на 7982 ₽. Сумма по всем жанрам — 32 364 ₽. В заказах записано 31 684 ₽. Вспомни, на каком этапе в №22 применялся промокод. Посчитай средний чек, затем сравни с таблицей.

<details>
<summary>Сверить расчёт для 26 заказов</summary>

| Показатель | Расчёт | Результат |
| --- | --- | --- |
| Выручка после промокодов | Сумма `orders.total` | 31 684 ₽ |
| Продано игр | Число строк `order_lines` | 36 |
| Скидки по промокодам | `32364 - 31684` | 680 ₽ |
| Средний чек | `31684 / 26` с отбрасыванием дробной части | 1218 ₽ |

У каждой игры в `order_lines.price` уже учтена скидка на саму игру. Промокод действует на весь заказ. Мы не распределяли его между играми, поэтому столбцы по жанрам и топ-5 показывают выручку до промокодов.

</details>

## Шаг 3. Эндпоинт статистики

В `GameDtos.cs` перед записью `SimilarGame` добавь:

```csharp
// Статистика продаж для дашборда
public record GenreSales(string Genre, int Sold, int Revenue);

public record GameSales(int GameId, string Title, int Sold, int Revenue);

public record SalesStats(
    int Revenue,
    int OrdersCount,
    int GamesSold,
    int AverageOrder,
    int PromoDiscount,
    List<GenreSales> ByGenre,
    List<GameSales> TopGames);
```

Создай `server/StatsEndpoints.cs`. Прочитай фрагмент по пронумерованным комментариям. Найди четыре обращения к базе для общих показателей, затем две группировки. В конце метода обрати внимание, из каких готовых чисел сервер получает скидку по промокодам.

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api.Data;

namespace PixelPort.Api;

public static class StatsEndpoints
{
    public static void MapStatsEndpoints(this WebApplication app)
    {
        app.MapGet("/api/stats", async (PixelPortDb db) =>
        {
            // 1. Итоги: каждое число — отдельный запрос, считает база
            int ordersCount = await db.Orders.CountAsync();
            int revenue = await db.Orders.SumAsync(order => order.Total);
            int gamesSold = await db.OrderLines.CountAsync();
            int linesTotal = await db.OrderLines.SumAsync(line => line.Price);
            int averageOrder = ordersCount == 0 ? 0 : revenue / ordersCount;

            // 2. Выручка по жанрам: GROUP BY в базе, в C# приходит по строке на жанр
            List<GenreSales> byGenre = await db.OrderLines
                .GroupBy(line => line.Game.Genre.Name)
                .OrderByDescending(group => group.Sum(line => line.Price))
                .Select(group => new GenreSales(group.Key, group.Count(), group.Sum(line => line.Price)))
                .ToListAsync();

            // 3. Топ-5 игр по выручке
            List<GameSales> topGames = await db.OrderLines
                .GroupBy(line => new { line.GameId, line.Game.Title })
                .OrderByDescending(group => group.Sum(line => line.Price))
                .ThenBy(group => group.Key.Title)
                .Take(5)
                .Select(group => new GameSales(
                    group.Key.GameId, group.Key.Title, group.Count(), group.Sum(line => line.Price)))
                .ToListAsync();

            return new SalesStats(
                revenue, ordersCount, gamesSold, averageOrder,
                linesTotal - revenue, byGenre, topGames);
        });
    }
}
```

В `Program.cs` после `app.MapOrderEndpoints();` — `app.MapStatsEndpoints();`.

Разберём.

1. **Итоги.** `CountAsync` и `SumAsync` — это `COUNT(*)` и `SUM(…)` в SQL. В C# приходит одно число, а не все заказы. Средний чек — `revenue / ordersCount`, но только если заказы есть: на ноль делить нельзя (опыт 1).
2. **По жанрам.** `GroupBy(line => line.Game.Genre.Name)` — это `GROUP BY genres.name`. Внутри группы `group.Count()` и `group.Sum(…)` — агрегаты по группе, `group.Key` — сам жанр.
3. **Топ-5.** Группируем по паре «номер + название» — анонимный объект как ключ. Название нужно в ответе, а номер — чтобы две игры с одинаковым названием не слились.

**Порядок операций.** В запросе топ-5 сначала сортируем группы по `group.Sum(…)`. При равной выручке сравниваем названия. Только после сортировки берём первые пять и создаём DTO. Если перенести `Take(5)` перед сортировкой, в выборку могут не попасть лидеры продаж.

## Шаг 4. Проверяем

Добавь в `pixelport.http` перед похожими играми:

```http
### Статистика продаж → 200: итоги, жанры, топ-5
GET {{host}}/api/stats
```

В терминале 1 запусти `dotnet watch` и дождись сообщения с адресом сервера. В REST Client отправь `GET /api/stats`. Сначала сравни четыре числа из SQL с полями ответа. Затем проверь позицию самого прибыльного жанра и первой игры.

> ✅ **Контрольная точка 2.** Для истории из файла ожидаются `revenue = 31684`, `ordersCount = 26`, `gamesSold = 36`, `averageOrder = 1218` и `promoDiscount = 680`. Первый жанр в `byGenre` — «Приключения» с 7982 ₽. В `topGames` лидирует Hollow Bell с пятью продажами на 5495 ₽.

В консоли сервера на один запрос — **шесть** команд. Четыре коротких `SELECT count(*)` / `SELECT COALESCE(sum(…), 0)` и два запроса с `GROUP BY … ORDER BY … DESC`; во втором ещё и `LIMIT`. Сравни свой SQL из шага 2 и SQL от EF Core — почти слово в слово. `COALESCE(sum(…), 0)` означает: «если строк нет, сумма — 0, а не `NULL`». EF Core позаботился о пустой таблице сам.

## Шаг 5. Страница статистики

В корне репозитория создай копию `admin.html` под именем `stats.html`. В новой странице сохрани шапку, подвал и подключения CSS и `main.js`. Поменяй содержимое `<title>` и значение `content` у `meta name="description"` на «Статистика продаж». В меню оставь отмеченным пункт «Админка». **Замени содержимое между `<main>` и `</main>`** фрагментом ниже. Сами теги `main` сохрани.

```html
    <p><a href="admin.html">← К управлению каталогом</a></p>
    <h1>Статистика продаж</h1>

    <p class="stats-offline" id="stats-offline" hidden>
      Статистику считает сервер магазина: страница работает, когда магазин запущен со своим сервером.
    </p>

    <div id="stats-content" hidden>
      <dl class="stats-cards">
        <div class="stat-card">
          <dt>Выручка</dt>
          <dd id="stat-revenue"></dd>
        </div>
        <div class="stat-card">
          <dt>Заказов</dt>
          <dd id="stat-orders"></dd>
        </div>
        <div class="stat-card">
          <dt>Продано игр</dt>
          <dd id="stat-sold"></dd>
        </div>
        <div class="stat-card">
          <dt>Средний чек</dt>
          <dd id="stat-average"></dd>
        </div>
      </dl>

      <section>
        <h2>Выручка по жанрам</h2>
        <div class="stats-chart" id="genre-chart"></div>
        <p class="stats-note" id="genre-note"></p>
      </section>

      <section>
        <h2>Топ-5 по выручке до промокодов</h2>
        <div class="table-scroll">
          <table>
            <thead>
              <tr>
                <th>№</th>
                <th>Игра</th>
                <th>Продано</th>
                <th>Выручка</th>
              </tr>
            </thead>
            <tbody id="top-games"></tbody>
          </table>
        </div>
      </section>
    </div>
```

`<dl>` — список «термин — значение». Подходит для карточек: подпись — `<dt>`, число — `<dd>`. Обёртка `<div>` внутри `<dl>` разрешена и удобна для сетки.

В `admin.html` под заголовком `<h1>` добавь ссылку:

```html
    <p><a href="stats.html">Статистика продаж →</a></p>
```

После сохранения открой статистику из админки. Пока видны заголовок и обратная ссылка. Блок `#stats-content` скрыт до получения данных. Оставь атрибут `hidden` на месте.

## Шаг 6. Диаграмма на SVG

**SVG** — картинка из фигур, описанных тегами: `<rect>` — прямоугольник, `<text>` — подпись. Она живёт прямо в HTML. Значит, её можно собрать из TypeScript, как список карточек, и стилизовать из CSS.

Главное — **координаты**:

- `viewBox="0 0 640 288"` — своя система единиц: ширина 640, высота 288. На экране SVG растянется по ширине блока, и все фигуры масштабируются вместе.
- Точка `(0, 0)` — **левый верхний** угол. `x` растёт вправо, `y` — **вниз**.
- Столбец — `<rect x y width height>`: левый верхний угол и размеры.

И **масштаб**. Выручка в рублях — 7982, а места под столбец — 380 единиц. Самый большой столбец сделаем во всю ширину, остальные — пропорционально:

```text
ширина = выручка / максимум × 380
```

Для «Приключений» получаем `7982 / 7982 × 380 = 380`. Для «Платформеров» — `499 / 7982 × 380 ≈ 24`.

**Предскажи результат.** Если жанр принёс ровно половину выручки лидера, какой будет ширина его столбца? Найди в коде `LABEL_WIDTH`, `BAR_MAX_WIDTH` и `ROW_HEIGHT`. Первые 130 единиц отведены под названия жанров, до 380 — под столбцы. Справа остаётся 130 единиц для подписей сумм. При восьми жанрах высота равна `8 × 36 = 288`.

В `models.ts` добавь:

```ts
// Статистика продаж для дашборда
export interface GenreSales {
  genre: string;
  sold: number;
  revenue: number;
}

export interface GameSales {
  gameId: number;
  title: string;
  sold: number;
  revenue: number;
}

export interface SalesStats {
  revenue: number;
  ordersCount: number;
  gamesSold: number;
  averageOrder: number;
  promoDiscount: number;
  byGenre: GenreSales[];
  topGames: GameSales[];
}
```

В `api.ts` импортируй тип `SalesStats` и в раздел «только с сервером» добавь:

```ts
export async function fetchStats(): Promise<SalesStats> {
  return getJson<SalesStats>(`${API_BASE}/stats`);
}
```

Создай `src/stats.ts`. Сначала добавь импорты, размеры и код SVG. Найди, как вычисляются ширина прямоугольника и положение суммы справа от него.

```ts
import type { GameSales, GenreSales, SalesStats } from "./models.js";
import { fetchStats } from "./api.js";
import { formatPrice } from "./price.js";
import { setText } from "./dom.js";

const SVG_NS = "http://www.w3.org/2000/svg";

// Размеры диаграммы в единицах viewBox: на экране SVG растянется по ширине блока
const CHART_WIDTH = 640;
const LABEL_WIDTH = 130;
const BAR_MAX_WIDTH = 380;
const ROW_HEIGHT = 36;
const BAR_HEIGHT = 22;

function createSvgElement<K extends keyof SVGElementTagNameMap>(
  name: K,
  attributes: Record<string, string | number>,
): SVGElementTagNameMap[K] {
  const element = document.createElementNS(SVG_NS, name);
  for (const [key, value] of Object.entries(attributes)) {
    element.setAttribute(key, String(value));
  }
  return element;
}

export function createBarChart(items: GenreSales[]): SVGSVGElement {
  const height = items.length * ROW_HEIGHT;
  const svg = createSvgElement("svg", {
    viewBox: `0 0 ${CHART_WIDTH} ${height}`,
    role: "img",
    "aria-label": "Выручка по жанрам",
  });

  // Масштаб: самый большой столбец — во всю ширину, остальные — пропорционально
  const max = Math.max(...items.map((item) => item.revenue));
  const scale = (value: number): number => (max === 0 ? 0 : (value / max) * BAR_MAX_WIDTH);

  items.forEach((item, index) => {
    const y = index * ROW_HEIGHT;
    const barWidth = scale(item.revenue);

    const label = createSvgElement("text", { x: LABEL_WIDTH - 10, y: y + ROW_HEIGHT / 2, class: "chart-label" });
    label.textContent = item.genre;

    const bar = createSvgElement("rect", {
      x: LABEL_WIDTH,
      y: y + (ROW_HEIGHT - BAR_HEIGHT) / 2,
      width: barWidth,
      height: BAR_HEIGHT,
      rx: 4,
      class: "chart-bar",
    });

    const value = createSvgElement("text", { x: LABEL_WIDTH + barWidth + 8, y: y + ROW_HEIGHT / 2, class: "chart-value" });
    value.textContent = formatPrice(item.revenue);

    svg.append(label, bar, value);
  });

  return svg;
}
```

Если выручка составляет половину максимума, ширина равна 190. Сумма появится на отметке `130 + 190 + 8 = 328`. Сравни свой ответ с выражением для `x` в коде.

Ниже в том же файле добавь построение таблицы и запуск страницы. Сравни две ситуации. При отсутствии продаж сервер вернёт нули и пустые массивы. В режиме Live Server мы вообще не отправим запрос статистики.

```ts
function createTopRow(game: GameSales, place: number): HTMLTableRowElement {
  const row = document.createElement("tr");

  const placeCell = document.createElement("td");
  placeCell.textContent = String(place);

  const titleCell = document.createElement("td");
  const link = document.createElement("a");
  link.href = `game.html?id=${game.gameId}`;
  link.textContent = game.title;
  titleCell.append(link);

  const soldCell = document.createElement("td");
  soldCell.textContent = String(game.sold);

  const revenueCell = document.createElement("td");
  revenueCell.textContent = formatPrice(game.revenue);

  row.append(placeCell, titleCell, soldCell, revenueCell);
  return row;
}

function renderStats(stats: SalesStats): void {
  setText("#stat-revenue", formatPrice(stats.revenue));
  setText("#stat-orders", String(stats.ordersCount));
  setText("#stat-sold", String(stats.gamesSold));
  setText("#stat-average", formatPrice(stats.averageOrder));

  const chart = document.querySelector("#genre-chart");
  if (stats.byGenre.length === 0) {
    chart?.replaceChildren();
    setText("#genre-note", "Продаж пока нет — диаграмма появится после первого заказа.");
  } else {
    chart?.replaceChildren(createBarChart(stats.byGenre));
    setText(
      "#genre-note",
      `Выручка по жанрам — по ценам игр в заказах. По промокодам покупатели сэкономили ещё ${formatPrice(stats.promoDiscount)}, поэтому общая выручка меньше суммы столбцов.`,
    );
  }

  document.querySelector("#top-games")?.replaceChildren(
    ...stats.topGames.map((game, index) => createTopRow(game, index + 1)),
  );
}

export async function setupStats(): Promise<void> {
  const content = document.querySelector<HTMLElement>("#stats-content");
  if (content === null) {
    return;
  }
  renderStats(await fetchStats());
  content.hidden = false;
}

export function showStatsOffline(): void {
  const offline = document.querySelector<HTMLElement>("#stats-offline");
  if (offline !== null) {
    offline.hidden = false;
  }
}
```

- **`createElementNS(SVG_NS, …)`**, а не `createElement`. У SVG своё «пространство имён», и элемент, созданный обычным `createElement("rect")`, браузер не нарисует (опыт 3).
- **`createSvgElement`** — маленький помощник: создаёт элемент и ставит атрибуты из объекта. Без него на каждый столбец было бы по шесть `setAttribute`. Тип `K extends keyof SVGElementTagNameMap` значит, что TypeScript знает: `createSvgElement("rect", …)` возвращает `SVGRectElement`.
- **`max === 0 ? 0 : …`** — та же защита от деления на ноль, что на сервере.
- **Подписи** выровнены по правому краю у начала столбцов (`text-anchor: end` в CSS), суммы — сразу за концом столбца.

В `src/main.ts` добавь импорт `import { setupStats, showStatsOffline } from "./stats.js";`. Внутри `start()` в ветке `if (USE_API)` сразу после `await setupLibrary();` добавь `await setupStats();`. В ветке `else` после `showLibraryOffline();` добавь `showStatsOffline();`. Сохрани остальные вызовы.

В `css/styles.css` перед правилом `.similar` добавь:

```css
/* ===== Статистика продаж ===== */
.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
  margin: 24px 0 40px;
}

.stat-card {
  padding: 20px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.stat-card dt {
  color: var(--color-text-muted);
  font-size: 14px;
}

.stat-card dd {
  margin: 8px 0 0;
  font-size: 28px;
  font-weight: 700;
}

.stats-chart svg {
  display: block;
  width: 100%;
  max-width: 800px;
  height: auto;
}

.chart-label {
  fill: var(--color-text-muted);
  font-size: 15px;
  text-anchor: end;
  dominant-baseline: middle;
}

.chart-bar {
  fill: var(--color-accent);
}

.chart-value {
  fill: var(--color-text);
  font-size: 15px;
  font-weight: 700;
  dominant-baseline: middle;
}

.stats-note {
  color: var(--color-text-muted);
  font-size: 14px;
}
```

Фигуры SVG красятся не `background` и `color`, а **`fill`** — заливка. CSS-переменные работают и здесь: диаграмма в цветах магазина.

В терминале 2 из корня репозитория выполни `npm run build`. Открой DevTools → Network → Fetch/XHR и перейди по ссылке из админки. Найди `stats`. Сравни `byGenre[0]` с подписью самого длинного столбца, а `topGames[0]` — с первой строкой таблицы.

> ✅ **Контрольная точка 3.** На `localhost:5080/stats.html` сравни страницу с API. Для набора из файла ожидаются следующие результаты.
> - Карточки: 31684 ₽, 26, 36, 1218 ₽.
> - Диаграмма: восемь жанров, «Приключения» — самый длинный столбец, «Платформеры» — самый короткий, суммы справа от столбцов.
> - Под диаграммой — про 680 ₽ скидок по промокодам.
> - Топ-5: Hollow Bell, Orbital Echo, Dune Runner, Skyline Strikers, Crimson Keep; названия — ссылки.
> - Сузь окно — диаграмма уменьшается целиком, подписи не разъезжаются.
> - Запиши текущие показатели. Купи одну ещё не купленную игру без промокода. После обновления страницы заказов и проданных игр должно стать на один больше. Выручка увеличится на цену покупки, а сумма скидок по промокодам останется прежней. Средний чек при этом может уменьшиться.
> - Через Live Server — сообщение, что статистику считает сервер.

## Шаг 7. Релиз v0.3

Блоки 3 и 4 позади: у магазина есть сервер, база, отзывы, админка, заказы и статистика. Пора отметить это версией, как `v0.2` в №13.

В `README.md` в «Что уже есть» над `v0.2` добавь:

```markdown
**v0.3 — магазин с сервером** (ASP.NET Core, PostgreSQL):

- API на ASP.NET Core, каталог в PostgreSQL через EF Core и миграции
- Отзывы игроков и рейтинг, переключатель «Играю как…»
- Админка: новая игра, правка, скидки, удаление
- Заказы в транзакции, библиотека игрока
- «Вам может понравиться» — похожие игры по общим тегам
- Статистика продаж, выручка по жанрам и топ-5 по выручке до промокодов
```

В разделе «Как запустить локально» сохрани инструкцию для Live Server. Добавь или обнови подраздел о запуске сервера.

````markdown
**С сервером** нужны .NET SDK 10, PostgreSQL и выделенная учебная база.
В Git Bash из корня укажи свою роль и имя выданной базы.
Вместо `is31_ivanov` подставь свою роль. Сверь имя базы с выданным преподавателем. Для отдельной демонстрационной базы в №28 измени значение `PGDATABASE`.

```bash
npm ci
npm run build
dotnet tool restore
cd server
dotnet build
export PGUSER=is31_ivanov
export PGHOST=127.0.0.1 PGPORT=5432
export PGDATABASE="pixelport_app_${PGUSER}"
export ConnectionStrings__PixelPort="Host=$PGHOST;Port=$PGPORT;Database=$PGDATABASE;Username=$PGUSER"
psql -X -c "SELECT current_database(), current_user;"
```

Введи пароль своей учебной роли отдельно по приглашению.

```bash
read -rs -p "Пароль БД: " PGPASSWORD && export PGPASSWORD; echo
```

Проверь `dotnet ef dbcontext info`. Только если база совпала с выданной и с выводом psql,
выполни `dotnet ef database update`, затем `dotnet run`.
После остановки сервера выполни `unset PGPASSWORD ConnectionStrings__PixelPort` и закрой окно.

Сайт откроется на http://localhost:5080. При первом запуске сервер сам
заполнит пустую базу: игры, игроки, отзывы и история продаж.
Примеры запросов — в `server/pixelport.http`.
````

В `package.json` — `"version": "0.3.0"`.

## 🔧 Сломай нарочно

Для опытов используй свою рабочую копию. После каждого изменения C# дождись перезапуска сервера, после правки TypeScript выполни `npm run build`. В конце верни исходный вариант.

**Опыт 1. Магазин без продаж.** Временно ограничь выборку так, чтобы в неё не попали заказы. Для этого в начале обработчика `/api/stats` перед комментарием «1. Итоги» добавь две строки.

```csharp
var orders = db.Orders.Where(order => false);
var lines = db.OrderLines.Where(line => false);
```

Ниже в этом обработчике замени обращения к `db.Orders` на `orders`, а к `db.OrderLines` — на `lines`. В двух новых строках оставь `db.Orders` и `db.OrderLines` как есть. Проверь и общие показатели, и обе группировки. В `/api/stats` должны прийти нули и пустые списки, на диаграмме — «Продаж пока нет».

Теперь временно замени расчёт среднего чека на `int averageOrder = revenue / ordersCount;`. Повтори запрос. В журнале появится `DivideByZeroException`, клиент получит 500. Верни условие для нуля заказов, исходные обращения к `db` и убери две временные строки. Снова сравни показатели с SQL. Заказы в базе сохранились.

**Опыт 2. Считаем в памяти.** Замени строку с выручкой на:

```csharp
            int revenue = (await db.Orders.ToListAsync()).Sum(order => order.Total);
```

Ответ тот же. Сравни журнал до и после замены. При `SumAsync` база возвращала одно число. После `ToListAsync` сервер получает все заказы со всеми столбцами и складывает значения в памяти. Как изменится объём передаваемых данных, если заказов станет миллион? Верни `SumAsync`.

**Опыт 3. Без масштаба.** В `createBarChart` замени `const barWidth = scale(item.revenue);` на `const barWidth = item.revenue;`. Собери и обнови страницу: столбцы одинаковые, во всю ширину (чуть короче только у «Платформеров» — 499 почти влезает), а суммы пропали. Столбец в 7982 единицы не помещается в `viewBox` шириной 640 — SVG обрезает всё, что за краем, вместе с подписями. Масштаб превращает «рубли» в «единицы картинки». Верни `scale`.

Заодно: замени в `createSvgElement` `document.createElementNS(SVG_NS, name)` на `document.createElement(name)` (TypeScript не поверит, что HTML-элемент — это SVG, и потребует двойное приведение: допиши `as unknown as SVGElementTagNameMap[K]`). На экране вместо диаграммы — подписи и суммы сплошной строкой, а столбцов нет: в Elements `<svg>` и `<rect>` на месте, но браузер считает их неизвестными HTML-тегами, а не фигурами. Верни `createElementNS`.

## Дополнительные квесты

### ★ Подсказка на столбце

Наведи на столбец — пусть всплывёт «Гонки: 5 продаж, 4095 ₽». В SVG для этого не нужен JavaScript: вложи в `<rect>` элемент `<title>` с текстом, браузер покажет его сам. Создай `title` тем же `createSvgElement`.

### ★★ За период

Добавь параметр `days` в `/api/stats`. Если он передан, учитывай заказы за последние `days` дней. Ограничь значение от 1 до 365, иначе верни 400. На странице добавь список «За 7 дней / За 30 дней / За всё время». Применяй период и к итогам, и к группировкам. Вспомни опыт 1. Как вынести в две переменные запросы `IQueryable<Order>` и `IQueryable<OrderLine>` с одной и той же границей времени?

### ★★★ Босс блока: покупатели и продажи по дням

Директор доволен и просит ещё два блока. Сделай **самостоятельно**:

1. `GET /api/stats/players` — покупатели по убыванию потраченного: ник, аватар, число заказов, число купленных игр, потрачено (по `total` заказов, с промокодами). Игроки без покупок в список не попадают.
2. `GET /api/stats/daily?days=30` — выручка и число заказов **по дням** за последние `days` дней (от 1 до 90, иначе 400). Дни без продаж тоже в ответе — с нулями. База вернёт только дни, где продажи были, — недостающие дни добавь в C#.
3. На `stats.html` — таблица «Лучшие покупатели» с аватарами и **вертикальная** столбчатая диаграмма «Выручка по дням» на SVG: 30 столбцов, под осью — даты через каждые 5 дней.
4. В `pixelport.http` — запросы к обоим адресам и к `daily` с неправильным `days`.

**Подсказки:**
- Группировать покупателей удобно от заказов: `db.Orders.GroupBy(order => new { order.Player.Nickname, … })`. Помни, что сортировать нужно до `Select`.
- Дата без времени в C# — `DateOnly`, а у `DateTime` — свойство `.Date`. Посмотри, какой SQL получится из `GroupBy(order => order.CreatedAt.Date)`.
- Вертикальный столбец растёт вверх, а `y` в SVG — вниз. Нарисуй на бумаге, где у столбца высотой `h` верхний левый угол, если «пол» диаграммы на `y = 200`.
- Крайние подписи дат могут обрезаться по краям `viewBox`. Как дать им место?

На защите покажешь, как день без продаж попадает в ответ с нулём, и объяснишь формулу `y` у столбца.

## Вопросы к защите

1. Что такое агрегатная функция? Чем `SUM` по всей таблице отличается от `SUM` с `GROUP BY`?
2. Почему сумма выручки по жанрам больше общей выручки? Куда делись 680 ₽?
3. Покажи в консоли сервера, во что превратился `GroupBy(line => line.Game.Genre.Name)`.
4. Зачем `COALESCE(sum(…), 0)` в SQL от EF Core?
5. Почему `OrderByDescending` стоит до `Select`, а не после?
6. Что показал опыт 2? Почему `ToListAsync().Sum(…)` плохо, хотя ответ тот же?
7. Что такое `viewBox`? Куда направлены оси в SVG?
8. Как считается ширина столбца? Что будет без масштаба (опыт 3)?
9. Почему SVG-элементы создаются через `createElementNS`?
10. Когда загрузчик вычисляет даты из `daysAgo`? Что произойдёт с датами, если запустить сервер завтра?

## Если не получилось

- **В журнале добавлено 0 заказов.** Посмотри `SELECT COUNT(*) FROM public.orders;`. Загрузчик сохраняет существующую историю.
- **Сумма завышена.** Проверь, не складываешь ли ты `orders.total` после соединения со строками заказа.
- **Видны только заголовок и ссылка.** Найди запрос `/api/stats` в Network. Если запроса нет, проверь вызов `setupStats` и элемент `#stats-content`. При ответе 500 посмотри журнал сервера.
- **Столбцы одинаковой длины.** Сравни атрибут `width` у двух элементов `rect`. Он должен зависеть от `scale(item.revenue)`.

## Сдача

Покажи, как один показатель проходит путь от SQL до поля JSON и элемента страницы. Верни правки из опытов. Останови `dotnet watch` через Ctrl+C и выполни `unset PGPASSWORD` в первом терминале. Во втором терминале проверь `git remote -v` и выполняй команды из корня основного PixelPort. При ошибке сборки исправь её до коммита.

```bash
npm run build
git add .
git status
git commit -m "Add sales dashboard with genre chart and top games"
git tag v0.3
git push
git push origin v0.3
```

Последняя команда отправляет тег `v0.3`. Сверь, что на GitHub он указывает на коммит со статистикой. В №26 этот проект станет исходной версией для совместной работы.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `COUNT(*)`, `SUM(x)`, `AVG(x)` | Агрегаты: сколько, сумма, среднее |
| `GROUP BY x` | Один результат на каждое значение `x` |
| `CountAsync()`, `SumAsync(x => …)` | Агрегат в базе, в C# — одно число |
| `GroupBy(x => …)` + `group.Key`, `group.Sum(…)` | Группировка в LINQ |
| `GroupBy(x => new { x.A, x.B })` | Группировка по нескольким полям |
| `internal` | Видно во всём проекте, но не снаружи |
| `<svg viewBox="0 0 W H">` | Своя система координат картинки |
| `<rect x y width height>`, `<text x y>` | Прямоугольник и подпись |
| `fill` | Цвет заливки фигуры SVG |
| `document.createElementNS(SVG_NS, "rect")` | Создать элемент SVG из кода |
| `<title>` внутри фигуры | Всплывающая подсказка без JavaScript |
| `git tag v0.3`, `git push origin v0.3` | Отметить коммит и отправить выбранный тег |
