---
title: "EF Core"
description: "Практическая работа №18 по созданию игрового магазина PixelPort. EF Core."
slug: "mediahub/lab-18"
courseId: "mediahub"
number: 18
order: 180
status: "published"
demo: false
---

![Сервер переносит каталог в базу при первом запуске, а запрос витрины превращается в SQL](/materials/mediahub/assets/screenshots/lab18-result.webp)

> **Сегодня ты сделаешь:** сервер PixelPort переедет с файла `catalog.json` в PostgreSQL. Таблицы создаст не SQL-скрипт, а **миграции**, которые EF Core напишет по твоим классам C#. Фильтры из №15 станут SQL-запросами к базе. А витрина ничего не заметит: контракт API не меняется ни на букву. Последняя работа блока 3 — и в конце босс.

## Тикет PIX-018

![Гоша раскладывает светящиеся коробки с играми по ящикам огромного архивного шкафа, маленький робот подносит следующую](/materials/mediahub/assets/tickets/pix-018.webp)

> <img src="/materials/mediahub/assets/tickets/gosha.webp" alt="" width="48" align="left"> **От:** Гоша, бэкенд-разработчик PixelPort
>
> Схема базы из №17 получилась отличная, Лёша доволен отчётами. Теперь подключаем к ней сервер. Писать SQL руками в каждом эндпоинте не будем — возьмём EF Core: классы C# в одну сторону, таблицы в другую, LINQ вместо SQL. Два условия. Первое: витрина и фронтенд не должны заметить переезда — ни одной правки в TypeScript. Второе: пароль от базы не попадает в репозиторий. Он у нас публичный, если ты забыл.

**Критерии приёмки**

- [ ] Сервер берёт игры, жанры и теги из PostgreSQL, база — `pixelport_app_<твой код>`.
- [ ] Таблицы созданы миграциями EF Core, миграции лежат в репозитории.
- [ ] В базе те же правила, что в схеме №17: уникальные `slug` и названия, проверки цены и скидки, жанр с играми удалить нельзя.
- [ ] Цену со скидкой считает сама база.
- [ ] При первом запуске пустая база заполняется играми из `catalog.json`, при повторных — нет.
- [ ] Витрина, фильтры, страница игры и корзина работают без единой правки в `src/`.
- [ ] В репозитории нет пароля от базы.

## Что понадобится

- Всё, что для №16 и №17: сервер, PostgreSQL, твоя роль и пароль.
- Твоя **база приложения** `pixelport_app_<код>` — её подготовил преподаватель вместе с учебной. Сегодня работаем в ней, учебная остаётся для упражнений.
- Интернет для загрузки пакетов NuGet.

Продолжай проект из №17. Сегодня переносим **схему** в классы C#, а игры возьмём из `data/catalog.json`. Файлы `db/01_schema.sql` и `db/02_data.sql` в базе приложения не запускай.

Открой в VS Code корень репозитория и два терминала Git Bash. В первом перейди в `server` командой `cd server`. Второй оставь для `psql`. Если у тебя ещё работает `dotnet watch`, останови его сочетанием Ctrl+C, чтобы приложение не запустилось во время переделки.

| Где работаешь | Что выполняешь |
| --- | --- |
| Терминал 1, папка `server` | Установка пакетов, команды `dotnet ef` и запуск сервера |
| Терминал 2, клиент `psql` | Просмотр таблиц, ограничений и данных в `pixelport_app_<код>` |
| VS Code | Изменения в C# и настройках проекта |

До шага 8 будем описывать модель в коде. В шаге 8 создадим таблицы, а в шаге 9 заполним их. Между этими действиями пустая таблица `games` — ожидаемый результат.

## Шаг 1. Что такое ORM

В №17 ты соединил таблицы `games` и `genres`, чтобы получить название жанра. В №15 сервер получал его из загруженной в память игры. Теперь хотим написать на C# выражение `game.Genre.Name` и получить название из связанной строки PostgreSQL. Для этого нужно описать, как классы соответствуют таблицам.

**ORM** (Object-Relational Mapping) — библиотека, которая связывает объекты программы с таблицами базы. В .NET стандартный ORM — **Entity Framework Core**:

| C# | PostgreSQL |
| --- | --- |
| класс `Game` | таблица `games` |
| свойство `DiscountPercent` | столбец `discount_percent` |
| свойство `Genre Genre` + `int GenreId` | внешний ключ `genre_id → genres` |
| `db.Games.Where(g => g.Price < 500)` | `SELECT … FROM games WHERE price < 500` |
| новый класс или свойство | **миграция**: код, который меняет схему базы |

Держи в уме две задачи EF Core. Когда мы меняем модель, инструмент миграций готовит изменения схемы. Когда покупатель открывает каталог, приложение выполняет запрос к уже созданным таблицам. Обычный запрос игр не создаёт таблицы.

## Шаг 2. Пакеты и инструмент

В терминале 1 проверь командой `ls`, что рядом лежит `PixelPort.Api.csproj`. Установи три пакета по очереди.

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL --version 10.0.3
dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.14
dotnet add package EFCore.NamingConventions --version 10.0.1
```

- **Npgsql.EntityFrameworkCore.PostgreSQL** — EF Core для PostgreSQL. Сам EF Core придёт вместе с ним.
- **Microsoft.EntityFrameworkCore.Design** — нужен инструменту миграций.
- **EFCore.NamingConventions** — чтобы таблицы и столбцы назывались как принято в PostgreSQL: `discount_percent`, а не `"DiscountPercent"` в кавычках. Тогда в psql всё будет как в №17.

Версии указаны точно, чтобы у всех было одинаково. В `PixelPort.Api.csproj` появились три строки `PackageReference` — это как `devDependencies` в `package.json`.

Теперь установи локальный инструмент миграций. Его версия хранится в репозитории. В том же терминале выполни команды ниже. Первая поднимает тебя из `server` в корень проекта, а `cd server` возвращает обратно.

```bash
cd ..
dotnet new tool-manifest
dotnet tool install dotnet-ef --version 10.0.14
cd server
dotnet ef --version
```

> ✅ **Контрольная точка 1.** Последняя команда показала версию `10.0.14`. Найди созданный манифест `dotnet-tools.json` в проекте. Он может находиться в папке `.config`. Сохрани его в Git, чтобы после клонирования можно было восстановить инструмент командой `dotnet tool restore`.

## Шаг 3. Сущности

Классы, объекты которых EF Core сохраняет в базе, называют **сущностями**. Создай папку `server/Data`. Открой рядом `db/01_schema.sql` из №17 для сравнения. Для начала опишем три сущности. При чтении кода попробуй определить, откуда возьмётся четвёртая таблица `game_tags`.

`Data/Genre.cs`:

```csharp
namespace PixelPort.Api.Data;

public class Genre
{
    public int Id { get; set; }
    public required string Name { get; set; }

    public List<Game> Games { get; set; } = [];
}
```

`Data/Tag.cs`:

```csharp
namespace PixelPort.Api.Data;

public class Tag
{
    public int Id { get; set; }
    public required string Name { get; set; }

    public List<Game> Games { get; set; } = [];
}
```

`Data/Game.cs`:

```csharp
namespace PixelPort.Api.Data;

public class Game
{
    public int Id { get; set; }
    public required string Slug { get; set; }
    public required string Title { get; set; }
    public required string Developer { get; set; }
    public int ReleaseYear { get; set; }
    public int Price { get; set; }
    public int DiscountPercent { get; set; }
    public int FinalPrice { get; private set; }
    public int Rating { get; set; }
    public required string CoverAlt { get; set; }
    public required string Description { get; set; }
    public List<string>? Features { get; set; }

    public int GenreId { get; set; }
    public Genre Genre { get; set; } = null!;

    public List<Tag> Tags { get; set; } = [];
}
```

- **`Id`** — EF Core по имени понимает, что это первичный ключ, и сделает его автоинкрементным.
- **`required`** — обязательное при создании объекта. Строки без `?` станут `NOT NULL` в базе.
- **`GenreId`** хранит номер жанра. **`Genre`** позволяет обратиться к связанному объекту, например `game.Genre.Name`. Запись `= null!` подавляет предупреждение компилятора при создании объекта. Сама по себе она не загружает жанр из базы.
- **`List<Game> Games`** в жанре — обратная сторона: все игры жанра. Сам столбец в таблицу `genres` не добавится.
- **`List<Tag> Tags`** в игре и **`List<Game> Games`** в теге — «многие ко многим». EF Core сам поймёт, что нужна связующая таблица.
- **`List<string>? Features`** — в PostgreSQL есть массивы, и список строк ляжет в один столбец типа `text[]`. Знак `?` — может быть `null`: помнишь «Охоту на ошибку» из №16?
- **`FinalPrice { get; private set; }`** — снаружи только читать. Значение посчитает база, настроим в шаге 4.

### Самостоятельно. Где хранится связь

Представь, что у Neon Circuit уже есть три тега и ты добавляешь ещё один тег из справочника. В какой таблице появится новая строка? Нужно ли добавлять в класс `Game` свойство `Tag4`?

<details>
<summary>Сравнить со схемой из №17</summary>

Добавится одна пара номеров в `game_tags`. В C# изменится коллекция `game.Tags`. Количество столбцов в `games` останется прежним. Для такой связи достаточно коллекций `Game.Tags` и `Tag.Games`. Имя связующей таблицы зададим в контексте.

</details>

**Важно различать два файла с именем Game.cs.** Сохрани новый класс в `server/Data/Game.cs`. Теперь удали только старую запись `server/Game.cs` и старый загрузчик `server/GameCatalog.cs` из корня серверного проекта. Оставь `GameDtos.cs`, `GameEndpoints.cs` и `data/catalog.json`. До конца шага 7 часть ссылок в старом коде будет подсвечена как ошибка.

## Шаг 4. Контекст базы

Создай `server/Data/PixelPortDb.cs`. **Контекст** связывает сущности с базой. Сначала найди три свойства `DbSet`, затем в `OnModelCreating` сопоставь настройки с ограничениями из №17. Особое внимание обрати на `FinalPrice`. В №15 это свойство вычислялось в C#, теперь формула должна попасть в PostgreSQL.

```csharp
using Microsoft.EntityFrameworkCore;

namespace PixelPort.Api.Data;

public class PixelPortDb(DbContextOptions<PixelPortDb> options) : DbContext(options)
{
    public DbSet<Game> Games => Set<Game>();
    public DbSet<Genre> Genres => Set<Genre>();
    public DbSet<Tag> Tags => Set<Tag>();

    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Genre>().HasIndex(genre => genre.Name).IsUnique();
        model.Entity<Tag>().HasIndex(tag => tag.Name).IsUnique();

        model.Entity<Game>(game =>
        {
            game.HasIndex(g => g.Slug).IsUnique();

            game.Property(g => g.FinalPrice)
                .HasComputedColumnSql("price * (100 - discount_percent) / 100", stored: true);

            game.ToTable(table =>
            {
                table.HasCheckConstraint("ck_games_price", "price >= 0");
                table.HasCheckConstraint("ck_games_discount", "discount_percent BETWEEN 0 AND 90");
                table.HasCheckConstraint("ck_games_rating", "rating BETWEEN 0 AND 100");
            });

            // Игры и теги: «многие ко многим» через таблицу game_tags
            game.HasMany(g => g.Tags)
                .WithMany(tag => tag.Games)
                .UsingEntity("game_tags");
        });
    }
}
```

- **`DbSet<Game> Games`** — таблица игр. `db.Games` — то, с чего начинается любой запрос.
- **`OnModelCreating`** — уточнения, которые EF Core не может угадать по классам сам. Сравни с `01_schema.sql` из №17: тут те же правила, только на C#.
- **`HasIndex(…).IsUnique()`** — `UNIQUE`: два жанра «Гонки» и две игры с одним `slug` невозможны.
- **`HasComputedColumnSql(…, stored: true)`** — **вычисляемый столбец** PostgreSQL. Формула из №15 и №17 теперь живёт в базе: поменял скидку — цена пересчиталась сама, в любой программе, которая работает с базой.
- **`HasCheckConstraint`** — `CHECK`, как в №17. Даже если в API забудут проверку, база не пустит скидку 95%.
- **`UsingEntity("game_tags")`** — имя связующей таблицы, как в нашей схеме.

> **Промежуточный результат.** Пока изменились только файлы проекта. Если сейчас открыть PostgreSQL, новых таблиц там ещё не будет. В шаге 8 сравним правила удаления жанра в модели и в реальной таблице.

## Шаг 5. Подключение и пароль

Открой `server/appsettings.json`. Пример показывает **начало файла**. Сохрани одну открывающую фигурную скобку, добавь `ConnectionStrings` перед существующим разделом `Logging` и оставь запятую между разделами. Замени `Database` и `Username` значениями своей базы приложения и роли.

```json
{
  "ConnectionStrings": {
    "PixelPort": "Host=127.0.0.1;Port=5432;Database=pixelport_app_is31_ivanov;Username=is31_ivanov"
  },
```

Ещё раз посмотри на имя после `Database=`. Здесь нужна **`pixelport_app_<код>`**. База `pixelport_sql_<код>` остаётся для упражнений. В `appsettings.json` нет пароля.

В терминале 1 выполни следующую команду отдельно. Введи пароль своей роли, когда появится приглашение. Символы при вводе не отображаются. В этом же терминале позже запускай `dotnet ef` и `dotnet run`.

```bash
read -rs -p "Пароль БД: " PGPASSWORD && export PGPASSWORD; echo
```

Переменная `PGPASSWORD` доступна процессам, которые ты запускаешь из этого терминала. Если закроешь его, при следующем запуске повтори ввод. В терминале 2 клиент `psql` запросит пароль отдельно. В конце занятия удалим переменную командой `unset PGPASSWORD`.

Открой `server/Program.cs`. Сохрани `using PixelPort.Api;` из №14 и добавь рядом ещё два импорта.

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api.Data;
```

После `builder.Services.AddProblemDetails();` и **перед** `var app = builder.Build();` добавь регистрацию контекста.

```csharp
string connectionString = builder.Configuration.GetConnectionString("PixelPort")
    ?? throw new InvalidOperationException("Нет строки подключения ConnectionStrings:PixelPort");
builder.Services.AddDbContext<PixelPortDb>(options => options
    .UseNpgsql(connectionString)
    .UseSnakeCaseNamingConvention());
```

**`AddDbContext`** регистрирует контекст как **службу**, как `AddProblemDetails` в №15. ASP.NET Core будет сам создавать контекст для каждого запроса и передавать в эндпоинты, которым он нужен. Этот механизм называется **внедрением зависимостей** (dependency injection): эндпоинт не создаёт базу сам, а просит «дай мне `PixelPortDb`», и ему дают.

Пока не собирай сервер: `Program.cs` и эндпоинты ещё ссылаются на удалённые `GameCatalog` и старый `Game`. Исправим в шагах 6 и 7.

## Шаг 6. Начальные данные

В №17 файл `02_data.sql` заполнял учебные таблицы. Для приложения используем исходный `data/catalog.json`, где есть и тексты для обложек, и особенности игр. Создай `server/Data/CatalogSeeder.cs`. Сначала найди условие выхода из `SeedIfEmpty`. Затем пройди один оборот цикла для Neon Circuit и найди, где к игре привязываются жанр и теги.

```csharp
using System.Text.Json;

namespace PixelPort.Api.Data;

// Начальные данные: если база пустая, переносим в неё игры из catalog.json
public static class CatalogSeeder
{
    private record CatalogItem(
        string Slug, string Title, string Genre, int Year, string Developer,
        int Price, int DiscountPercent, int Rating, string CoverAlt, string Description,
        string[] Tags, string[]? Features);

    public static int SeedIfEmpty(PixelPortDb db, string catalogPath)
    {
        if (db.Games.Any())
        {
            return 0;
        }

        string json = File.ReadAllText(catalogPath);
        var items = JsonSerializer.Deserialize<List<CatalogItem>>(json, JsonSerializerOptions.Web)
            ?? throw new InvalidDataException($"Файл {catalogPath} пуст");

        var genres = new Dictionary<string, Genre>();
        var tags = new Dictionary<string, Tag>();

        foreach (CatalogItem item in items)
        {
            if (!genres.TryGetValue(item.Genre, out Genre? genre))
            {
                genre = new Genre { Name = item.Genre };
                genres.Add(item.Genre, genre);
            }

            var game = new Game
            {
                Slug = item.Slug,
                Title = item.Title,
                Developer = item.Developer,
                ReleaseYear = item.Year,
                Price = item.Price,
                DiscountPercent = item.DiscountPercent,
                Rating = item.Rating,
                CoverAlt = item.CoverAlt,
                Description = item.Description,
                Features = item.Features?.ToList(),
                Genre = genre,
            };

            foreach (string name in item.Tags)
            {
                if (!tags.TryGetValue(name, out Tag? tag))
                {
                    tag = new Tag { Name = name };
                    tags.Add(name, tag);
                }
                game.Tags.Add(tag);
            }

            db.Games.Add(game);
            db.SaveChanges(); // по одной, чтобы номера игр совпали с catalog.json
        }

        return items.Count;
    }
}
```

- **`CatalogItem`** — форма игры в JSON. Это бывший `Game` из №14: он остался, но только для чтения файла.
- **`db.Games.Any()`** — «есть ли хоть одна игра?». Если есть, ничего не делаем: данные уже перенесены, а может, их уже поменяли в админке.
- **Словари `genres` и `tags`** — чтобы жанр «Гонки» создать один раз и дать его обеим гонкам, а не две строки «Гонки».
- **`game.Tags.Add(tag)`** — связь «многие ко многим» на C#: просто добавляем тег в список. Строку в `game_tags` EF Core вставит сам.
- **`db.Games.Add(game)`** отмечает объект для добавления, **`db.SaveChanges()`** отправляет изменения в PostgreSQL. Обрати внимание, что в `CatalogItem` нет свойства `Id`. Номера выдаёт база. В новой базе с исходным порядком записей Neon Circuit получит номер 3. От этого зависит содержимое корзины из №11.

**Почему важно проверить количество игр?** Если загрузка прервётся после нескольких сохранений, при следующем запуске `Any()` уже вернёт `true`. Увидишь «добавлено игр 0», хотя в базе меньше 12 записей. В такой ситуации начни с первой ошибки в журнале предыдущего запуска.

В `server/Program.cs` после `var app = builder.Build();` замени **три старые строки** от `string catalogPath = …` до сообщения «Каталог загружен» включительно следующим блоком. Сохрани проверку пути `/server` и обработчики файлов ниже.

```csharp
// Начальные данные: в пустую базу переносим игры из catalog.json
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<PixelPortDb>();
    string catalogPath = Path.Combine(app.Environment.WebRootPath, "data", "catalog.json");
    int added = CatalogSeeder.SeedIfEmpty(db, catalogPath);
    app.Logger.LogInformation("Начальные данные: добавлено игр {Added}, всего в базе {Total}", added, db.Games.Count());
}
```

Контекст живёт в рамках запроса, а при запуске запроса нет. Поэтому создаём **область** (scope) вручную и берём из неё контекст — `using` закроет её в конце блока.

## Шаг 7. Эндпоинты спрашивают базу

**Преобразование в DTO.** В `server/GameDtos.cs` сохрани строку `namespace PixelPort.Api;` и записи `GameSummary`, `GameDetails`, `GenreInfo`. Добавь первые два `using` из примера перед пространством имён. Затем замени только класс `GameMapping`. Теперь EF Core сможет прочитать выражение внутри `Select` и определить, какие поля нужны запросу.

```csharp
using System.Linq.Expressions;
using PixelPort.Api.Data;

// …записи GameSummary, GameDetails и GenreInfo не меняются…

// Как превратить игру из базы в ответ клиенту.
// Это не обычная функция, а выражение: EF Core переведёт его в SQL
public static class GameMapping
{
    public static readonly Expression<Func<Game, GameSummary>> ToSummary = game => new GameSummary(
        game.Id, game.Slug, game.Title, game.Genre.Name, game.ReleaseYear,
        game.Price, game.DiscountPercent, game.FinalPrice, game.Rating,
        game.CoverAlt, game.Description);

    public static readonly Expression<Func<Game, GameDetails>> ToDetails = game => new GameDetails(
        game.Id, game.Slug, game.Title, game.Genre.Name, game.ReleaseYear, game.Developer,
        game.Price, game.DiscountPercent, game.FinalPrice, game.Rating,
        game.CoverAlt, game.Description,
        game.Tags.OrderBy(tag => tag.Name).Select(tag => tag.Name).ToArray(),
        game.Features == null ? null : game.Features.ToArray());
}
```

`Expression<Func<Game, GameSummary>>` — «описание функции из `Game` в `GameSummary`», а не сама функция. EF Core читает это описание и строит `SELECT` ровно с нужными столбцами. Обрати внимание на `game.Genre.Name`: никаких `JOIN` вручную — EF Core добавит его сам, потому что ты обратился к навигационному свойству.

**Эндпоинты.** Замени содержимое `server/GameEndpoints.cs` целиком. Сначала проследи путь одного запроса `/api/games?maxPrice=700&sort=price-asc`. Найди, откуда берутся игры, где сравнивается их цена с пределом и на какой строке сервер получает готовый список.

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api.Data;

namespace PixelPort.Api;

public static class GameEndpoints
{
    private static readonly string[] SortOrders = ["rating", "price-asc", "price-desc", "discount", "new"];

    public static void MapGameEndpoints(this WebApplication app)
    {
        var api = app.MapGroup("/api");

        api.MapGet("/games", async (PixelPortDb db, string? q, string? genre, int? maxPrice, bool onlySale = false, string sort = "rating") =>
        {
            if (!SortOrders.Contains(sort))
            {
                return Results.ValidationProblem(new Dictionary<string, string[]>
                {
                    ["sort"] = [$"Неизвестная сортировка «{sort}». Можно: {string.Join(", ", SortOrders)}"],
                });
            }

            IQueryable<Game> found = db.Games;

            if (!string.IsNullOrWhiteSpace(q))
            {
                var term = q.Trim().Replace("!", "!!").Replace("%", "!%").Replace("_", "!_");
                found = found.Where(game => EF.Functions.ILike(game.Title, $"%{term}%", "!"));
            }
            if (!string.IsNullOrEmpty(genre))
            {
                found = found.Where(game => game.Genre.Name == genre);
            }
            if (maxPrice is not null)
            {
                found = found.Where(game => game.FinalPrice <= maxPrice);
            }
            if (onlySale)
            {
                found = found.Where(game => game.DiscountPercent > 0);
            }

            found = sort switch
            {
                "price-asc" => found.OrderBy(game => game.FinalPrice),
                "price-desc" => found.OrderByDescending(game => game.FinalPrice),
                "discount" => found.OrderByDescending(game => game.DiscountPercent),
                "new" => found.OrderByDescending(game => game.ReleaseYear),
                _ => found.OrderByDescending(game => game.Rating),
            };

            List<GameSummary> result = await found.Select(GameMapping.ToSummary).ToListAsync();
            return Results.Ok(result);
        });

        api.MapGet("/games/{id:int}", async (PixelPortDb db, int id) =>
        {
            GameDetails? game = await db.Games
                .Where(item => item.Id == id)
                .Select(GameMapping.ToDetails)
                .FirstOrDefaultAsync();

            if (game is null)
            {
                return Results.Problem(
                    statusCode: StatusCodes.Status404NotFound,
                    title: "Игра не найдена",
                    detail: $"В каталоге нет игры с id {id}");
            }
            return Results.Ok(game);
        });

        api.MapGet("/genres", async (PixelPortDb db) => await db.Genres
            .OrderBy(genre => genre.Name)
            .Select(genre => new GenreInfo(genre.Name, genre.Games.Count))
            .ToListAsync());
    }
}
```

Что изменилось по сравнению с №15:

- **`PixelPortDb db`** — первый параметр каждого эндпоинта. Так эндпоинт просит контекст, и ASP.NET Core его передаёт (внедрение зависимостей). Остальные параметры по-прежнему из адреса.
- **`IQueryable<Game>`** вместо `IEnumerable<Game>`. Цепочка `Where`/`OrderBy` выглядит так же, но ничего не выполняется, пока не вызван `ToListAsync`. В этот момент вся цепочка превращается в **один** SQL-запрос, и фильтрация идёт в базе, а не в памяти сервера.
- `EF.Functions.ILike` ищет без учёта регистра. В шаблоне `%` означает любое число символов, `_` означает один символ. Для буквального поиска как в №09 сначала удваиваем сам знак экранирования `!`, затем ставим его перед введёнными `%` и `_`. Только внешние `%` остаются частью шаблона. Сравни поиск `neo`, `%`, `_` и `!` в обоих режимах. На исходных 12 играх результат должен быть 1, 0, 0 и 0.
- **`game.FinalPrice`** в фильтре и сортировке — столбец базы, всё переводится в SQL.
- **`async` / `await` / `ToListAsync`** — запрос к базе идёт по сети, и сервер не должен простаивать, пока ждёт. Тот же `async`/`await`, что во фронтенде в №13.
- **Последняя замена в `Program.cs`.** Найди `app.MapGameEndpoints(games);` и замени на `app.MapGameEndpoints();`. Старого списка в памяти уже нет. Каждый обработчик получает контекст по параметру `PixelPortDb db`.

> ✅ **Контрольная точка 2.** В `Program.cs` больше нет `GameCatalog.Load`, а в `GameEndpoints.cs` отбор начинается с `db.Games`. Теперь можно собрать проект. Для запуска сервера сначала создадим таблицы.

## Шаг 8. Миграции

**Миграция** — C#-код, который переводит схему базы из одного состояния в другое: «создать таблицу», «добавить столбец». Миграции хранятся в репозитории и применяются по порядку. Так база у всех разработчиков и на настоящем сервере остаётся одинаковой. Это как коммиты Git, только для схемы базы.

В терминале 1 из `server` выполни `dotnet build`. Если компилятор сообщает об ошибках, начни с первой. После успешной сборки создай начальную миграцию один раз.

```bash
dotnet ef migrations add InitialCatalog
```

Открой `server/Migrations/…_InitialCatalog.cs`. В `Up` найди создание таблиц, индексов и ограничений. В `Down` посмотри, что произойдёт при откате. EF Core сравнивает модель с её предыдущим снимком. Для первой миграции снимка ещё нет. Команда `migrations add` создала файлы в проекте. Таблицы появятся после отдельной команды.

В терминале 1 выполни `dotnet ef dbcontext info`. Сверь имя базы и адрес сервера с `appsettings.json`. Продолжай только для своей `pixelport_app_<код>`. Если имя отличается, исправь строку подключения до применения миграции.

```bash
dotnet ef database update
```

Дождись `Done.`. Перейди в **терминал 2** и подключись к базе приложения. Подставь свою роль после `-U` и базу после `-d`. Указываем их явно, чтобы подключение не зависело от переменных из №17.

```bash
psql -X -h 127.0.0.1 -p 5432 -U is31_ivanov -d pixelport_app_is31_ivanov
```

Внутри `psql` выполни команды по очереди.

```text
\conninfo
\dt
\d games
```

Таблицы `games`, `genres`, `tags`, `game_tags` и служебная `__EFMigrationsHistory` — журнал применённых миграций. В `\d games` видны `UNIQUE`-индекс на `slug`, три `CHECK` и столбец `final_price … generated always as (price * (100 - discount_percent) / 100) stored`.

Выполни `SELECT COUNT(*) FROM games;`. Сразу после создания таблиц в новой базе ожидается 0. Загрузчик запустится вместе с приложением.

**Сравни с №17.** В выводе `\d games` найди строку внешнего ключа `genre_id`. Что произойдёт с играми, если удалить их жанр? Пока достаточно прочитать правило.

```text
Foreign-key constraints:
    "fk_games_genres_genre_id" FOREIGN KEY (genre_id) REFERENCES genres(id) ON DELETE CASCADE
```

`ON DELETE CASCADE`! Удалишь жанр «Хоррор» — база молча удалит и Hollow Bell. В нашей схеме из №17 (опыт 3) жанр с играми удалить было **нельзя**. EF Core по умолчанию делает каскад для обязательных связей — и это не то, что мы проектировали. Вот зачем смотреть, что сгенерировал инструмент.

Исправим. В `PixelPortDb.cs` внутри `model.Entity<Game>(game => { … })` после строки с `Slug` добавь:

```csharp
            // Жанр с играми удалять нельзя — как в нашей схеме из №17
            game.HasOne(g => g.Genre)
                .WithMany(genre => genre.Games)
                .OnDelete(DeleteBehavior.Restrict);
```

Сохрани `PixelPortDb.cs`. Оставь `psql` открытым в терминале 2. Вернись в **терминал 1** и создай вторую миграцию. Затем примени её.

```bash
dotnet ef migrations add RestrictGenreDelete
dotnet ef database update
```

Открой `…_RestrictGenreDelete.cs` и найди `ReferentialAction.Restrict`. В терминале 1 выполни `dotnet ef migrations list`. В терминале 2 повтори `\d games`.

> ✅ **Контрольная точка 3.** В проекте две миграции. У внешнего ключа `genre_id` теперь стоит `ON DELETE RESTRICT`. При попытке удалить занятый жанр PostgreSQL отклонит команду. Остальные таблицы пересоздавать не пришлось.

<details>
<summary>Итоговый Data/PixelPortDb.cs</summary>

```csharp
using Microsoft.EntityFrameworkCore;

namespace PixelPort.Api.Data;

public class PixelPortDb(DbContextOptions<PixelPortDb> options) : DbContext(options)
{
    public DbSet<Game> Games => Set<Game>();
    public DbSet<Genre> Genres => Set<Genre>();
    public DbSet<Tag> Tags => Set<Tag>();

    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Genre>().HasIndex(genre => genre.Name).IsUnique();
        model.Entity<Tag>().HasIndex(tag => tag.Name).IsUnique();

        model.Entity<Game>(game =>
        {
            game.HasIndex(g => g.Slug).IsUnique();

            // Жанр с играми удалять нельзя — как в нашей схеме из №17
            game.HasOne(g => g.Genre)
                .WithMany(genre => genre.Games)
                .OnDelete(DeleteBehavior.Restrict);

            game.Property(g => g.FinalPrice)
                .HasComputedColumnSql("price * (100 - discount_percent) / 100", stored: true);

            game.ToTable(table =>
            {
                table.HasCheckConstraint("ck_games_price", "price >= 0");
                table.HasCheckConstraint("ck_games_discount", "discount_percent BETWEEN 0 AND 90");
                table.HasCheckConstraint("ck_games_rating", "rating BETWEEN 0 AND 100");
            });

            // Игры и теги: «многие ко многим» через таблицу game_tags
            game.HasMany(g => g.Tags)
                .WithMany(tag => tag.Games)
                .UsingEntity("game_tags");
        });
    }
}
```

</details>

## Шаг 9. Запуск и SQL в консоли

Открой `server/appsettings.Development.json`. Внутри существующего `Logging` → `LogLevel` поставь запятую после последней настройки и добавь следующую строку. Она позволит увидеть SQL в терминале сервера.

```json
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
```

В терминале 1 из `server` выполни `dotnet run`. Найди сообщение `Начальные данные: добавлено игр 12, всего в базе 12`. Во втором терминале выполни `SELECT COUNT(*) FROM games;`. Теперь результат должен совпасть с журналом.

Останови сервер через Ctrl+C и снова выполни `dotnet run`. Ожидается `добавлено игр 0, всего в базе 12`. Объясни, какая строка `SeedIfEmpty` остановила повторную загрузку.

Открой витрину на `localhost:5080`, выбери жанр «Гонки», «Только со скидкой», «Дешевле» — и посмотри в консоль сервера:

```text
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (3ms) [Parameters=[@genre='?'], CommandType='Text', CommandTimeout='30']
      SELECT g.id, g.slug, g.title, g0.name, g.release_year, g.price, g.discount_percent, g.final_price, g.rating, g.cover_alt, g.description
      FROM games AS g
      INNER JOIN genres AS g0 ON g.genre_id = g0.id
      WHERE g0.name = @genre AND g.discount_percent > 0
      ORDER BY g.final_price
```

### Самостоятельно. От фильтра до SQL

Открой **Network → Fetch/XHR**. В запросе `games?…` найди `onlySale=true` и `sort=price-asc`. Сопоставь с ними условие `WHERE` и выражение `ORDER BY` в журнале сервера. Почему понадобился `JOIN`, хотя в условии фильтрации на C# нет вызова `Join`?

<details>
<summary>Сравнить объяснение</summary>

В `games` хранится номер жанра, а из формы приходит название. Выражение `game.Genre.Name` обращается к связанной записи. Для сравнения названия PostgreSQL нужны данные из `genres`. Признак скидки и итоговая цена уже находятся в `games`, поэтому условие `discount_percent > 0` и сортировка по `final_price` используют столбцы этой таблицы.

</details>

> ✅ **Проверь себя:**
> - Витрина на `localhost:5080` работает, как в №16: каталог, фильтры, страницы всех игр, корзина. В `src/` и `js/` ни одного изменения (`git status`).
> - В psql в базе приложения: `SELECT id, slug, final_price FROM games ORDER BY id;` — 12 игр, номера как в `catalog.json`, у Neon Circuit `final_price` 599.
> - Все запросы из `pixelport.http` дают прежние статусы.
> - В `git status` есть `Migrations/` и `dotnet-tools.json`, а пароля нет ни в одном файле.

<details>
<summary>Итоговый Program.cs</summary>

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api;
using PixelPort.Api.Data;

var builder = WebApplication.CreateBuilder(new WebApplicationOptions
{
    Args = args,
    WebRootPath = "..",
});
builder.Services.AddProblemDetails();

string connectionString = builder.Configuration.GetConnectionString("PixelPort")
    ?? throw new InvalidOperationException("Нет строки подключения ConnectionStrings:PixelPort");
builder.Services.AddDbContext<PixelPortDb>(options => options
    .UseNpgsql(connectionString)
    .UseSnakeCaseNamingConvention());

var app = builder.Build();

// Начальные данные: в пустую базу переносим игры из catalog.json
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<PixelPortDb>();
    string catalogPath = Path.Combine(app.Environment.WebRootPath, "data", "catalog.json");
    int added = CatalogSeeder.SeedIfEmpty(db, catalogPath);
    app.Logger.LogInformation("Начальные данные: добавлено игр {Added}, всего в базе {Total}", added, db.Games.Count());
}

// Сервер раздаёт папку сайта, но не собственные файлы
app.Use(async (context, next) =>
{
    if (context.Request.Path.StartsWithSegments("/server"))
    {
        context.Response.StatusCode = StatusCodes.Status404NotFound;
        return;
    }
    await next();
});

app.UseDefaultFiles();
app.UseStaticFiles();

app.MapGameEndpoints();

app.Run();
```

</details>

## 🔧 Сломай нарочно

**Опыт 1. Без пароля.** Останови сервер в терминале 1. Открой дополнительный Git Bash в папке `server`, не задавай `PGPASSWORD` и выполни `dotnet run`. Если для роли требуется пароль и он не настроен другим способом, в журнале появится сообщение вроде следующего.

```text
fail: Microsoft.EntityFrameworkCore.Database.Connection[20004]
      An error occurred using the connection to database 'pixelport_app_is31_ivanov' on server 'tcp://127.0.0.1:5432'.
      …
      Npgsql.NpgsqlException (0x80004005): No password has been provided but the backend requires one (in SASL/SCRAM-SHA-256)
```

Первое обращение к базе происходит уже в `SeedIfEmpty`. Поэтому ошибка подключения видна до первого запроса браузера. Закрой дополнительный терминал. Продолжай в терминале 1, где задан `PGPASSWORD`.

**Опыт 2. Метод, который база не понимает.** В `GameEndpoints.cs` внутри класса `GameEndpoints` перед `MapGameEndpoints` добавь метод из первого фрагмента. Внутри `if (onlySale)` замени условие отбора строкой из второго фрагмента.

```csharp
    private static bool IsOnSale(Game game) => game.DiscountPercent > 0;
```

```csharp
                found = found.Where(game => IsOnSale(game));
```

Запусти `dotnet run` в терминале 1. Проект соберётся. Запроси `/api/games?onlySale=true`. При выполнении запроса сервер вернёт 500.

```text
The LINQ expression 'DbSet<Game>()
    .Where(g => GameEndpoints.IsOnSale(g))' could not be translated.
```

EF Core может перевести сравнение `game.DiscountPercent > 0` в SQL. Для вызова нашего метода `IsOnSale` внутри `Where` такого перевода нет. Останови сервер, верни исходное условие и удали временный метод.

**Опыт 3. Забытая миграция.** Добавь в `Game` свойство `public string? TrailerUrl { get; set; }` и, не создавая миграцию, выполни `dotnet ef database update`:

```text
An error was generated for warning 'Microsoft.EntityFrameworkCore.Migrations.PendingModelChangesWarning':
The model for context 'PixelPortDb' has pending changes. Add a new migration before updating the database.
```

Классы и база разошлись, и EF Core это заметил. Правильный путь — `dotnet ef migrations add AddTrailer`, потом `update`. Но трейлер нам пока не нужен: удали свойство, и база снова совпадёт с моделью.

**Опыт 4. Изменение цены в базе.** После удаления `TrailerUrl` запусти `dotnet run` в терминале 1. Открой витрину на `localhost:5080`. В терминале 2 выполни `SELECT current_database(), current_user;`. В своей базе приложения посмотри исходную скидку и запомни её. Затем выполни изменение.

```sql
SELECT discount_percent FROM games WHERE slug = 'hollow-bell';
UPDATE games SET discount_percent = 70 WHERE slug = 'hollow-bell';
```

Обнови витрину. У Hollow Bell скидка 70% и цена 329 ₽. Сравни с вкладкой Live Server, если она открыта. Режим файла продолжает читать исходную цену. Верни сохранённую скидку в `psql`. Для исходного каталога команда выглядит так.

```sql
UPDATE games SET discount_percent = 0 WHERE slug = 'hollow-bell';
```

Проверь ограничение на удаление жанра внутри транзакции. Выполняй строки **по одной**. После сообщения об ошибке обязательно выполни `ROLLBACK`.

```sql
BEGIN;
DELETE FROM genres WHERE name = 'Хоррор';
```

```text
ERROR:  update or delete on table "genres" violates foreign key constraint "fk_games_genres_genre_id" on table "games"
```

```sql
ROLLBACK;
```

Ожидаемая ошибка внешнего ключа означает, что вторая миграция сработала. Если вместо ошибки появилось `DELETE 1`, откат вернёт удалённые строки. В таком случае сравни фактическое ограничение с шагом 8.

> **Перед сбросом останови сервер.** Откат до нуля удалит таблицы и данные приложения. В папке `server` проверь `dotnet ef dbcontext info`. Отдельно в psql выполни `SELECT current_database(), current_user;`. Продолжай только для своей учебной `pixelport_app_<код>` и своей роли, если все записи можно потерять. При расхождении остановись. Подключение psql не меняет настройки EF.

**Опыт 5. С чистого листа.** Если условия выше выполнены, в терминале 1 из `server` откати миграции до начала. Если данные нужно сохранить, изучи методы `Down` обеих миграций без выполнения отката.

```bash
dotnet ef database update 0
```

Обе миграции отменены по очереди, в обратном порядке (методы `Down`), таблиц нет. Снова `dotnet ef database update` и запуск сервера — `добавлено игр 12`. Вот так за минуту получается чистая база с начальными данными. Так же её получит преподаватель, когда склонирует твой репозиторий.

## Дополнительные квесты

### ★★ Новая колонка — новая миграция

Добавь игре дату появления в магазине `AddedAt` (`DateTime`), которую база по умолчанию ставит текущим временем (`HasDefaultValueSql("now()")`). Создай миграцию `AddGameAddedAt`, примени её и проверь в psql, что у 12 существующих игр дата заполнилась. Затем сделай так, чтобы сортировка `new` упорядочивала по `AddedAt`, а при равенстве — по году выпуска. Объясни на защите, что будет с базой однокурсника, который сделает `git pull` и запустит сервер, не выполнив `dotnet ef database update`.

### ★★★ Босс блока: фильтр по тегу

У каждой игры есть теги, а на витрине по ним не найти. Сделай **самостоятельно**:

1. `GET /api/games?tag=атмосфера` — игры с этим тегом. Параметр работает вместе со всеми остальными: `?tag=скорость&genre=Гонки`.
2. `GET /api/tags` — все теги по алфавиту с количеством игр, как `/api/genres`.
3. На витрине — выпадающий список «Тег» рядом с жанром, заполняется с сервера.
4. **Оба режима:** на GitHub Pages фильтр по тегу тоже работает — на `catalog.json`.
5. В `pixelport.http` — запросы для тега, сочетания тега с жанром и `/api/tags`.

**Подсказки:** условие «у игры есть тег с таким именем» на LINQ — `game.Tags.Any(…)`; посмотри в консоли, какой SQL из него получится. Во фронтенде фильтров станет на один больше — `CatalogFilters`, `readFilters`, `toQuery` и режим без сервера. Список «Тег» заполняется так же, как жанры. На защите покажешь, как тег проходит путь от выпадающего списка до SQL-запроса.

## Вопросы к защите

1. Что такое ORM? Что EF Core делает за тебя, а что всё равно нужно понимать самому?
2. Как класс `Game` превратился в таблицу `games`? Откуда взялись имена `discount_percent`, `game_tags`?
3. Что такое миграция? Почему их хранят в репозитории?
4. Что было не так в первой миграции и как ты это заметил?
5. Где хранится пароль от базы и почему не в `appsettings.json`?
6. Что такое внедрение зависимостей? Откуда эндпоинт получает `PixelPortDb`?
7. Чем `IQueryable` отличается от `IEnumerable` из №15? Когда запрос уходит в базу?
8. Почему `IsOnSale(game)` не работает в `Where`, а `game.DiscountPercent > 0` работает?
9. Почему витрину не пришлось менять?

## Если не получилось

- **Команда `dotnet ef` не найдена.** Выполни `dotnet tool restore` в корне репозитория и вернись в `server`.
- **Не найден `Game` или `PixelPortDb`.** Проверь, что новый класс находится в `server/Data/Game.cs`, а нужные файлы подключают `using PixelPort.Api.Data;`.
- **`No password has been provided`.** Повтори ввод из шага 5 в том же терминале, где запускаешь сервер.
- **`relation "games" does not exist`.** Сравни базу в `dotnet ef dbcontext info` и `\conninfo`, затем проверь список применённых миграций.
- **В журнале нет SQL при выборе фильтра.** Сверь порт 5080, режим `Development` и уровень журнала в `appsettings.Development.json`.

## Сдача

Покажи запрос в Network, соответствующий SQL в терминале 1 и итоговую цену в `psql`. В терминале 2 выйди через `\q`. В терминале 1 останови сервер через Ctrl+C и выполни команды из папки `server`.

```bash
unset PGPASSWORD
cd ..
git add .
git status
git diff --cached --stat
```

Перед коммитом просмотри список подготовленных изменений. В него входят сущности в `server/Data/`, миграции, манифест инструмента, проект и настройки сервера, а также удаление старых `Game.cs` и `GameCatalog.cs`. Проверь содержимое изменений через `git diff --cached -- server/appsettings.json server/appsettings.Development.json`. В строке подключения должны быть адрес, порт, база и роль без пароля.

```bash
git commit -m "Move catalog to PostgreSQL with EF Core"
git push
```

На `github.io` по-прежнему работает режим файла: GitHub Pages ничего не знает ни о сервере, ни о базе.

В №19 к каталогу добавятся отзывы. Подумай, что из уже знакомой схемы понадобится для связи нескольких отзывов с одной игрой.

## Шпаргалка

| Команда / конструкция | Что делает |
| --- | --- |
| `dotnet add package Имя --version x` | Подключить пакет NuGet |
| `dotnet new tool-manifest`, `dotnet tool install dotnet-ef` | Инструмент миграций в проекте |
| `dotnet tool restore` | Поставить инструменты после клонирования |
| `dotnet ef migrations add Имя` | Создать миграцию по изменениям классов |
| `dotnet ef database update` / `… update 0` | Применить все миграции / откатить все |
| `dotnet ef migrations list` | Список миграций |
| `class X : DbContext`, `DbSet<T>` | Контекст базы и таблица |
| `OnModelCreating(ModelBuilder model)` | Ограничения, индексы, связи |
| `HasIndex(…).IsUnique()`, `HasCheckConstraint`, `HasComputedColumnSql` | `UNIQUE`, `CHECK`, вычисляемый столбец |
| `HasOne(…).WithMany(…).OnDelete(DeleteBehavior.Restrict)` | Связь и поведение при удалении |
| `builder.Services.AddDbContext<T>(…)` | Зарегистрировать контекст как службу |
| `async (PixelPortDb db, …) =>` | Эндпоинт получает контекст |
| `db.Games.Where(…).Select(…).ToListAsync()` | Запрос к базе |
| `db.Games.Add(x)`, `db.SaveChanges()` | Добавить и сохранить |
| `EF.Functions.ILike(поле, шаблон, "!")` | Поиск без учёта регистра с экранированием |
| `read -rs PGPASSWORD`, затем `export PGPASSWORD` | Прочитать пароль без эха и передать процессу |
