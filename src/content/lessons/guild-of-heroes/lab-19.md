---
title: "След медных уплотнений"
description: "Практическая работа №19 по ООП на C#. Учебный проект «Гильдия героев»."
slug: "guild-of-heroes/lab-19"
courseId: "guild-of-heroes"
number: 19
order: 190
status: "published"
demo: false
---

## LINQ: запросы к коллекциям

> До совета Нижнего Брода — **5 дней**.

Дождь не прекращался со вчерашнего утра. Он стучал по крыше гильдии, булькал в водостоках и тёк по дороге к плотине мутными ручьями.

Эльдар вернулся из канцелярии к обеду — мокрый до нитки, но с толстой тетрадью под плащом.

— Журнал поставок за весь сезон, — сказал он, кладя тетрадь на стол. — Сказал, что для охраны нужно сверить, сколько ящиков пришло. Не спорили.

Елена открыла тетрадь. Строки, строки, строки. Дни, позиции, количество, подписи.

— Вера говорит: норма — двенадцать колец уплотнений за поставку, — сказала она. — Нам нужно знать, **когда** пришло меньше, **насколько** меньше и **кто** подписал. И чтобы ответ был в порядке дней.

— Пройдёмся циклом, — предложил Ярослав.

— Циклом — чтобы отобрать. Ещё циклом — чтобы отсортировать. Ещё — чтобы посчитать, — Елена покачала головой. — А совет будет задавать новые вопросы каждый день. И на каждый — новый цикл?

Вера подняла голову от своей тетради. Там, на полях, стояли даты остановок подачи.

— Сначала спросите журнал, — сказала она. — Потом я скажу, что с этим сравнить.

![Эльдар приносит журнал. В строках о медных уплотнениях в дни 3, 9 и 14 указаны количества 6, 4 и 3 и подпись «Сергей».](/materials/guild-of-heroes/img/lab19/01-rain-and-ledger-v2.webp)

## Цель и результат

После этой работы вы:

- добавите в накладную **день** поставки;
- зададите вопросы к коллекции через **LINQ**: `Where` (отбор), `OrderBy`/`ThenBy` (порядок), `Select` (что показать);
- посчитаете итоги одной строкой: `Count`, `Any`, `Sum`;
- узнаете, что такое **`var`** и когда его уместно писать;
- поймёте **отложенное выполнение**: запрос считается не тогда, когда написан, а когда его читают;
- соберёте запросы в `ReportService` и покажете отчёт о недопоставках в окне.

**Результат:** пункт «Журналы» показывает недопоставки уплотнений по дням: день 3, день 9, день 14 — каждый раз не хватает, всего не дошло 23 кольца. И все три накладные подписаны одним именем.

## Точка входа

Продолжаем проект после №18:

- `SupplyEntry(item, quantity, signer)` бросает `InvalidRecordException`;
- `Expedition.AddSupply(item, quantity, signer)`, `TotalQuantity(item)`;
- `GuildLog`, `Bell`, события `QuestCompleted`, `LeveledUp`;
- `GuildConsole` — пункт `5 Журналы`, пункт `8 Накладная`;
- `Probe.cs`, строка `// Probe.Run();` и блок личного проекта.

Запустите, выберите `5`: три поставки, «Уплотнения медные, всего: 12».

---

## Обязательная часть

### 1. Вопрос к журналу — циклом

Представим вопрос совета: «Какие поставки уплотнений были меньше нормы?» В `Probe.cs` замените метод `Run` целиком кодом ниже.

```csharp
public static void Run() {
    Console.WriteLine(">>> Проба <<<");

    GuildWorld world = WorldSetup.Create();
    Expedition? dry = world.Board.FindExpedition(201);
    if (dry == null) {
        return;
    }

    List<SupplyEntry> result = new List<SupplyEntry>();
    foreach (SupplyEntry supply in dry.GetSupplies()) {
        if (string.Equals(supply.Item, "Уплотнения медные", StringComparison.OrdinalIgnoreCase)
            && supply.Quantity < 12) {
            result.Add(supply);
        }
    }
    Console.WriteLine($"Меньше нормы: {result.Count}");
}
```

В `Program.cs` раскомментируйте `Probe.Run();` и запустите проект. Проба выведет «Меньше нормы: 0», потому что в журнале экспедиции пока только поставки ночи у обхода. Записи канцелярии добавим в шаге 2.

Но посмотрите на сам код: семь строк ради одного вопроса. А если нужно **ещё и** по порядку дней? Писать сортировку. А «сколько всего не дошло»? Ещё цикл. А «есть ли среди подписей чужие»? Ещё цикл. Каждый вопрос — новый цикл, который по-своему перебирает тот же список.

В №17 мы научились передавать **правило** в метод отбора. В .NET есть готовый набор таких методов для любых коллекций — **LINQ** (Language Integrated Query, «запросы, встроенные в язык»).

Выйдите через пункт `0`, закомментируйте `Probe.Run();` в `Program.cs` и очистите тело `Run` в `Probe.cs`.

### 2. День в накладной

Чтобы спрашивать «когда», у накладной должен быть день. Откройте `SupplyEntry.cs`. Добавьте свойство:

```csharp
public int Day { get; private set; }
```

Замените конструктор `SupplyEntry` целиком кодом ниже. В нём первая проверка отвечает за день, а следующие три проверяют позицию, количество и подпись, как в №16.

```csharp
public SupplyEntry(int day, string item, int quantity, string signer) {
    if (day < 1) {
        throw new InvalidRecordException($"День поставки должен быть положительным, а не {day}.");
    }
    if (string.IsNullOrWhiteSpace(item)) {
        throw new InvalidRecordException("В накладной не указана позиция.");
    }
    if (quantity < 1) {
        throw new InvalidRecordException($"Количество должно быть положительным, а не {quantity}.");
    }
    if (string.IsNullOrWhiteSpace(signer)) {
        throw new InvalidRecordException("Накладная без подписи.");
    }

    Day = day;
    Item = item.Trim();
    Quantity = quantity;
    Signer = signer.Trim();
}
```

И `GetInfo`:

```csharp
public string GetInfo() {
    return $"день {Day}: {Item} × {Quantity}, подпись: {Signer}";
}
```

Компилятор покажет три места, которые надо обновить.

**`Expedition.AddSupply`** — добавьте параметр:

```csharp
public bool AddSupply(int day, string item, int quantity, string signer) {
    return _supplies.Add(new SupplyEntry(day, item, quantity, signer));
}
```

**`GuildConsole.AcceptSupply`** — перед вопросом о позиции спросите день так же, как количество:

```csharp
string? dayText = ReadInput("День: ");
if (dayText == null) {
    _isRunning = false;
    return;
}
if (!int.TryParse(dayText, out int day)) {
    Console.WriteLine("День — это целое число.");
    return;
}
```

и передайте `day` первым аргументом в `AddSupply`.

**`WorldSetup.Create`** — замените три строки поставок журналом за сезон. Первые три — из журнала канцелярии, который принёс Эльдар, остальные — ночь у обхода:

```csharp
dryChannel.AddSupply(3, "Уплотнения медные", 6, "Сергей");
dryChannel.AddSupply(9, "Уплотнения медные", 4, "Сергей");
dryChannel.AddSupply(14, "Уплотнения медные", 3, "Сергей");
dryChannel.AddSupply(16, "Рукав брезентовый", 2, "Вера");
dryChannel.AddSupply(16, "Прокладки резиновые", 10, "Сергей");
dryChannel.AddSupply(17, "Уплотнения медные", 12, "Эльдар");
```

Запустите проект и выберите `5`. В журнале будет шесть поставок и итог «Уплотнения медные, всего: 25». Затем в пункте `8` введите день `0`, позицию «Уплотнения медные», количество `6` и подпись «Сергей». Окно должно отклонить накладную с сообщением о дне. При повторном выборе `5` поставок по-прежнему шесть.

### 3. Where: отбор

В начало `Probe.cs` при необходимости допишите `using System.Linq;` — в нашем проекте это пространство имён подключено автоматически (неявные `using` из настроек проекта), но явная строка не помешает и подскажет читателю, откуда методы.

В `Probe.cs` замените метод `Run` целиком.

```csharp
public static void Run() {
    Console.WriteLine(">>> Проба <<<");

    GuildWorld world = WorldSetup.Create();
    Expedition? dry = world.Board.FindExpedition(201);
    if (dry == null) {
        return;
    }

    List<SupplyEntry> supplies = dry.GetSupplies();
    List<SupplyEntry> low = supplies
        .Where(s => string.Equals(s.Item, "Уплотнения медные", StringComparison.OrdinalIgnoreCase)
                    && s.Quantity < 12)
        .ToList();

    foreach (SupplyEntry supply in low) {
        Console.WriteLine(supply.GetInfo());
    }
}
```

В `Program.cs` раскомментируйте `Probe.Run();` и запустите проект. Оставьте вызов включённым для шагов 4–6.

```text
>>> Проба <<<
день 3: Уплотнения медные × 6, подпись: Сергей
день 9: Уплотнения медные × 4, подпись: Сергей
день 14: Уплотнения медные × 3, подпись: Сергей
```

**`Where(правило)`** — отбор: оставляет элементы, для которых правило вернуло `true`. Правило — лямбда `Func<SupplyEntry, bool>`, как в №17. По сути это `SelectionService.Select`, только готовый и для любого типа.

**`ToList()`** — собрать результат в новый `List`. Зачем — станет ясно в шаге 7.

Цепочку принято писать столбиком: каждый метод — с новой строки, начиная с точки. Читается сверху вниз как рецепт: «из поставок — отобрать — собрать в список».

### 4. OrderBy и Select: порядок и вид

В конец тела `Run`, после цикла по `low`, добавьте запрос ко всем поставкам. Он расположит их по дням и представит короткими строками.

```csharp
List<string> lines = supplies
    .OrderBy(s => s.Day)
    .ThenBy(s => s.Item)
    .Select(s => $"{s.Day}: {s.Item} — {s.Quantity}")
    .ToList();

foreach (string line in lines) {
    Console.WriteLine(line);
}
```

- **`OrderBy(ключ)`** — упорядочить по возрастанию ключа. Лямбда говорит, **по чему** сравнивать: `s => s.Day`. Для убывания — `OrderByDescending`.
- **`ThenBy(ключ)`** — дополнительный порядок для **равных** по первому ключу: в день 16 две поставки — их упорядочит название.
- **`Select(преобразование)`** — **проекция**: из каждого элемента сделать что-то другое. Здесь — из накладной строку. Тип результата другой: были `SupplyEntry`, стали `string`.

Запустите проект. После трёх недопоставок из шага 3 появятся ещё шесть строк от дня 3 до дня 17. Среди поставок дня 16 «Прокладки» будут перед «Рукавом».

Следующая схема объединяет отбор недопоставок из шага 3 с порядком и проекцией из шага 4. Поэтому в ней три строки, а в запросе всех поставок выше — шесть.

![Цепочка запроса: источник → Where → OrderBy → Select → ToList](/materials/guild-of-heroes/img/lab19/schema-01-query-pipeline.webp)

Проверьте себя — какой метод нужен? Ответьте в уме, потом откройте.

1. Оставить только поставки Веры.
2. Расставить героев по здоровью от большего к меньшему.
3. Из списка героев получить список их имён.
4. Узнать, есть ли хоть одно отменённое поручение.
5. Посчитать, сколько колец пришло всего.

<details>
<summary>Ответы</summary>

1 — `Where(s => s.Signer == "Вера")`. 2 — `OrderByDescending(h => h.Health)`. 3 — `Select(h => h.Name)`. 4 — `Any(q => q.Status == QuestStatus.Cancelled)`. 5 — `Sum(s => s.Quantity)` (после `Where` по позиции).

</details>

### 5. var: тип выведет компилятор

В `Probe.Run` найдите существующее объявление `List<SupplyEntry> low` из шага 3. Замените только тип слева на `var`. Правая часть остаётся той же, поэтому отбор снова даст три накладные.

```csharp
var low = supplies
    .Where(s => string.Equals(s.Item, "Уплотнения медные", StringComparison.OrdinalIgnoreCase)
                && s.Quantity < 12)
    .ToList();
```

`var` — **не** «любой тип» и не «тип, который может меняться». Тип определён при компиляции и навсегда: `low` — `List<SupplyEntry>`, и положить туда строку нельзя. Просто его не пришлось писать.

Правило курса: `var` пишем, когда тип **очевиден** из правой части или слишком громоздкий (результат запроса). Для простых объявлений вроде `int day = 3;` или `Hero hero = …` — по-прежнему явный тип: так код читается без подсказок среды.

### 6. Count, Any, Sum: один ответ на весь список

Если нужен один ответ, используйте `Count`, `Any` или `Sum`. Добавьте следующий фрагмент в конец тела `Run`. Все три вопроса используют одно правило недопоставки уплотнений.

```csharp
Func<SupplyEntry, bool> isSealShortage = s =>
    string.Equals(s.Item, "Уплотнения медные", StringComparison.OrdinalIgnoreCase)
    && s.Quantity < 12;

int lowCount = supplies.Count(isSealShortage);
bool anyByEldar = supplies.Any(s => isSealShortage(s) && s.Signer == "Эльдар");
long missing = supplies
    .Where(isSealShortage)
    .Sum(s => 12L - s.Quantity);

Console.WriteLine($"Недопоставок: {lowCount}");
Console.WriteLine($"Есть ли недопоставка с подписью Эльдара: {anyByEldar}");
Console.WriteLine($"Не дошло колец: {missing}");
```

Запустите проект и проверьте последние три строки вывода пробы.

```text
Недопоставок: 3
Есть ли недопоставка с подписью Эльдара: False
Не дошло колец: 23
```

- **`Count(правило)`** — сколько элементов подходит;
- **`Any(правило)`** — есть ли хотя бы один; останавливается на первом найденном;
- **`Sum(значение)`** — сумма того, что вернула лямбда для каждого элемента.

Не хватает 6 + 8 + 9 = 23 кольца. Суффикс `L` в `12L` задаёт тип `long`, чтобы `Sum` складывал значения в этом типе.

Не путайте полученное количество и недостачу. В сумму полученного входят все четыре поставки уплотнений, включая полную поставку Эльдара; в недостачу — только разница до нормы у трёх неполных поставок.

![Получено 25 колец по четырём поставкам, не дошло 23 по трём недопоставкам](/materials/guild-of-heroes/img/lab19/schema-04-received-vs-missing.webp)

| Вопрос | Циклом | LINQ |
| --- | --- | --- |
| отобрать | `foreach` + `if` + `Add` | `Where(...)` |
| упорядочить | своя сортировка | `OrderBy(...)`, `ThenBy(...)` |
| преобразовать | `foreach` + `Add(новое)` | `Select(...)` |
| посчитать подходящих | счётчик + `if` | `Count(...)` |
| есть ли хоть один | флаг + `break` | `Any(...)` |
| сумма | накопитель | `Sum(...)` |

Циклы никуда не делись — они внутри методов LINQ. Но вопрос теперь читается как вопрос, а не как инструкция по перебору.

Выйдите через пункт `0`, закомментируйте `Probe.Run();` в `Program.cs` и очистите тело `Run` в `Probe.cs`.

### 7. ReportService: запросы в одном месте

Запросы — не дело окна: окно показывает, а **что** спросить у журнала — работа отдельного класса. Создайте `ReportService.cs`:

```csharp
public static class ReportService {
    public const int SealNorm = 12;

    public static List<SupplyEntry> Shortages(List<SupplyEntry> supplies, string item, int norm) {
        if (string.IsNullOrWhiteSpace(item)) {
            return new List<SupplyEntry>();
        }

        string wanted = item.Trim();
        return supplies
            .Where(s => IsShortage(s, wanted, norm))
            .OrderBy(s => s.Day)
            .ToList();
    }

    private static bool IsShortage(SupplyEntry supply, string item, int norm) {
        return string.Equals(supply.Item, item, StringComparison.OrdinalIgnoreCase)
            && supply.Quantity < norm;
    }

    public static List<string> ShortageLines(List<SupplyEntry> shortages, int norm) {
        return shortages
            .Select(s => $"день {s.Day}: {s.Quantity} из {norm}, не хватает {norm - s.Quantity}, подпись: {s.Signer}")
            .ToList();
    }

    public static long TotalMissing(List<SupplyEntry> shortages, int norm) {
        return shortages.Sum(s => (long)norm - s.Quantity);
    }
}
```

Норма из расчёта Веры — константа `SealNorm` (№10): число с именем, одно на весь отчёт.

Названия позиций сравниваем так же, как в `TotalQuantity` из №15. Сначала убираем пробелы по краям искомого названия, затем сравниваем без учёта регистра. Так накладная с позицией «уплотнения медные» попадёт и в общий итог, и в отчёт о недостаче. `TotalMissing` суммирует разности в типе `long`.

В `GuildConsole.ShowObservations` после строки «Уплотнения медные, всего» добавьте:

```csharp
List<SupplyEntry> shortages = ReportService.Shortages(
    expedition.GetSupplies(), "Уплотнения медные", ReportService.SealNorm);

Console.WriteLine($"Недопоставки уплотнений (норма {ReportService.SealNorm}):");
foreach (string line in ReportService.ShortageLines(shortages, ReportService.SealNorm)) {
    Console.WriteLine($"- {line}");
}
Console.WriteLine($"Всего не дошло: {ReportService.TotalMissing(shortages, ReportService.SealNorm)}");
```

Запустите, выберите `5`. В конце:

```text
Уплотнения медные, всего: 25
Недопоставки уплотнений (норма 12):
- день 3: 6 из 12, не хватает 6, подпись: Сергей
- день 9: 4 из 12, не хватает 8, подпись: Сергей
- день 14: 3 из 12, не хватает 9, подпись: Сергей
Всего не дошло: 23
```

---

Вера положила рядом свою тетрадь и провела пальцем по полям.

— Подача останавливалась на четвёртый день. На десятый. На пятнадцатый. — Она подняла глаза. — Каждая недопоставка — **за день** до остановки.

— Без уплотнений тяги текут, — медленно сказал Сергей. — Их перекрывают на ремонт. Подача встаёт.

— А поплавок, — добавила Анастасия, листая журнал экспедиции. — Борис сказал, что к осмотру его не было уже три дня. Надо сверить даты, чтобы понять, когда его сняли.

В зале стало тихо. Только дождь.

— Это не поломки, — сказала Елена. — Это расписание.

![Недопоставки в дни 3, 9 и 14, остановки подачи в дни 4, 10 и 15. В день 17 поступила полная поставка.](/materials/guild-of-heroes/img/lab19/schema-02-shortage-timeline-v2.webp)

Артём в это время сидел на крыше гильдии — проверял, не течёт ли водосток. Он вдруг привстал, прикрыв глаза от дождя ладонью.

По дороге к посёлку, к дому канцелярии, быстро шла невысокая фигура в длинном сером плаще. Не оглядываясь. Как тогда, на гребне.

— Там опять он! — крикнул Артём в слуховое окно. — К канцелярии!

![Артём на мокрой крыше видит фигуру в сером, идущую к канцелярии](/materials/guild-of-heroes/img/lab19/02-grey-figure-in-rain.webp)

### 8. Отложенное выполнение

Методы `Where`, `OrderBy` и `Select` строят запрос с **отложенным выполнением**. Они начинают читать источник при перечислении, например в `foreach` или при вызове `ToList()`. Методы с одним ответом, такие как `Count()`, `Any()` и `Sum()`, вычисляют этот ответ в момент вызова.

В `Probe.cs` замените метод `Run` целиком.

```csharp
public static void Run() {
    Console.WriteLine(">>> Проба <<<");

    List<int> days = new List<int>();
    days.Add(3);
    days.Add(9);

    var lateQuery = days.Where(d => d > 5);
    List<int> lateSnapshot = days.Where(d => d > 5).ToList();

    days.Add(14);

    Console.WriteLine($"Запрос: {lateQuery.Count()}");
    Console.WriteLine($"Снимок: {lateSnapshot.Count}");
}
```

**До запуска** запишите два числа. Раскомментируйте `Probe.Run();` в `Program.cs`, затем запустите проект.

```text
>>> Проба <<<
Запрос: 2
Снимок: 1
```

- `lateQuery` — рецепт «дни больше 5». Его прочитали **после** добавления 14 — и нашли 9 и 14.
- `lateSnapshot` — `ToList()` выполнил запрос **сразу** и сохранил результат — один день, 9. Последующие изменения его не касаются.

Обратите внимание: у рецепта считаем `lateQuery.Count()` — со скобками, это метод LINQ. У списка — `lateSnapshot.Count` без скобок, это свойство `List`.

Поэтому в `ReportService` каждый метод заканчивается `ToList()` или `Sum`: отчёт возвращает **готовый** результат, а не рецепт, который пересчитается неизвестно когда.

![Рецепт и снимок: Where без ToList пересчитывается при каждом чтении](/materials/guild-of-heroes/img/lab19/schema-03-query-vs-snapshot.webp)

Выйдите через пункт `0`, закомментируйте `Probe.Run();` в `Program.cs` и очистите тело `Run` в `Probe.cs`.

### 9. Трассировка: предскажите вывод

**Не запускайте сразу.**

```csharp
List<int> numbers = new List<int>();
numbers.Add(5);
numbers.Add(3);
numbers.Add(8);
numbers.Add(1);

var big = numbers.Where(n => n > 2);
numbers.Add(10);
Console.WriteLine(big.Count());

var sorted = numbers.OrderBy(n => n).ToList();
numbers.Add(0);
Console.WriteLine(sorted.Count);
Console.WriteLine(sorted[0]);

var doubled = numbers
    .Where(n => n % 2 == 0)
    .Select(n => n * 2)
    .ToList();
Console.WriteLine(string.Join(", ", doubled));

Console.WriteLine(numbers.Any(n => n < 0));
```

1. Запишите в README все пять строк вывода.
2. Отметьте, где запрос — рецепт, а где — снимок.
3. Вставьте фрагмент в тело `Run` в `Probe.cs`. Раскомментируйте `Probe.Run();` в `Program.cs`, запустите проект и сравните вывод с прогнозом.

<details>
<summary>Самопроверка — после запуска</summary>

```text
4
5
1
16, 20, 0
False
```

`big` — рецепт: прочитан после добавления 10 — нашлись 5, 3, 8, 10. `sorted` — снимок до добавления 0: пять чисел, первое 1. `doubled` считается по шести числам 5, 3, 8, 1, 10, 0: чётные 8, 10, 0 — удвоены, порядок исходный. Отрицательных нет.

</details>

Выйдите через пункт `0`, закомментируйте `Probe.Run();` в `Program.cs` и очистите тело `Run` в `Probe.cs`.

### 10. Найдите две ошибки

#### Ошибка 1. Второй OrderBy

Проверьте вариант сортировки для будущего отчёта о героях из шага 11.2. Вставьте фрагмент в тело `Run` в `Probe.cs` и раскомментируйте `Probe.Run();` в `Program.cs`.

```csharp
List<Hero> heroes = WorldSetup.Create().Guild.GetMembers();
List<Hero> sorted = heroes
    .OrderByDescending(h => h.Experience)
    .OrderBy(h => h.Name)
    .ToList();

foreach (Hero hero in sorted) {
    Console.WriteLine(hero.Name);
}
```

Запустите проект. Проба напечатает по алфавиту Александра, Анастасию, Артёма, Сергея и Ярослава. Как сделать опыт главным ключом, а имя использовать только при равном опыте? После проверки выйдите через `0` и очистите тело `Run`. Оставьте вызов пробы включённым.

![Сергей начинает первым в порядке по опыту. После второго OrderBy пять героев стоят по имени: Александр, Анастасия, Артём, Сергей, Ярослав.](/materials/guild-of-heroes/img/lab19/meme-01-second-orderby-v2.webp)

#### Ошибка 2. День четырнадцатый раньше третьего

Теперь проверьте, что происходит при сортировке готовых строк. Вставьте следующий фрагмент в тело `Run`.

```csharp
Expedition? expedition = WorldSetup.Create().Board.FindExpedition(201);
if (expedition == null) {
    return;
}

List<string> lines = expedition.GetSupplies()
    .Select(s => s.GetInfo())
    .OrderBy(line => line)
    .ToList();

foreach (string line in lines) {
    Console.WriteLine(line);
}
```

Запустите проект. Проба выведет дни в порядке 14, 16, 16, 17, 3, 9. Почему 14 раньше 3? Как сохранить доступ к числовому дню при сортировке? После проверки выйдите через `0`, закомментируйте `Probe.Run();` и очистите тело `Run`.

![Календарь, где 14 стоит перед 3](/materials/guild-of-heroes/img/lab19/meme-02-day-fourteen-first.webp)

<details>
<summary>Самопроверка — после своей попытки</summary>

1. Второй `OrderBy` делает имя основным ключом. Сортировка стабильная: элементы с одинаковым новым ключом сохраняют относительный порядок. В списке из примера имена разные, поэтому виден только алфавитный порядок. Чтобы опыт оставался главным ключом, используйте `OrderByDescending(h => h.Experience).ThenBy(h => h.Name)`.
2. После `Select` в этом запросе остаются строки, и `OrderBy(line => line)` сравнивает их как текст. В записи «14» первый символ «1» идёт раньше «3». Сортируйте по числовому `Day`, пока он доступен, затем оформляйте вывод: `.OrderBy(s => s.Day).Select(s => s.GetInfo())`.

</details>

### 11. Самостоятельный шаг

#### 11.1. Чья подпись

Добавьте в `ReportService` метод `public static bool HasShortagesSignedBy(List<SupplyEntry> supplies, string signer)`. Через `Any` найдите хотя бы одну накладную, для которой выполняются `IsShortage` с нормой уплотнений `SealNorm` и сравнение текста подписи.

В окне после «Всего не дошло» выведите:

```text
Недопоставки с подписью «Сергей»: да
```

#### 11.2. Герои по опыту

Добавьте в `ReportService` метод `public static List<string> HeroesByExperience(List<Hero> heroes)`: по убыванию опыта, при равном опыте — по имени; строки вида `Сергей: 50`.

В конце `ShowJournals` выведите:

```text
Герои по опыту:
- Сергей: 50
- Ярослав: 15
- Александр: 0
- Анастасия: 0
- Артём: 0
```

### 12. Перенос в личный проект

1. Добавьте к своей записи (из №15–16) числовое поле, по которому имеет смысл задавать вопросы «когда» или «сколько»: день, год, сумма, срок.
2. Создайте статический `ReportService` для своей темы с тремя запросами: отбор + порядок (`Where` + `OrderBy`), проекция в строки (`Select`), один итог (`Count`, `Any` или `Sum`).
3. Хотя бы в одном запросе — `ThenBy`.
4. Покажите отчёт в своём окне.

Образец для библиотеки (у вас — свои классы):

```csharp
public static class LibraryReports {
    public static List<string> OverdueLines(List<LoanRecord> loans, int today) {
        return loans
            .Where(l => l.DueDay < today)
            .OrderBy(l => l.DueDay)
            .ThenBy(l => l.Reader)
            .Select(l => $"{l.Reader}: просрочено на {today - l.DueDay} дн.")
            .ToList();
    }

    public static bool AnyOverdue(List<LoanRecord> loans, int today) {
        return loans.Any(l => l.DueDay < today);
    }
}
```

В README ответьте:

- чем `Select` отличается от `Where`;
- почему методы отчёта заканчиваются `ToList()`.

### 13. Итоговый запуск

`// Probe.Run();` закомментирована. `dotnet run`, введите `5`, затем `0`:

```text
>>> Гильдия героев: окно приёма открыто <<<

>>> Окно приёма <<<
1 Состав · 2 Поручения · 3 Назначить · 4 Завершить · 5 Журналы · 6 Отменить · 7 Допуск · 8 Накладная · 0 Выход
Пункт: 5
Журнал гильдии за сеанс: записей 0
Экспедиция №201 «Сухой канал»: наблюдений 5, поставок 6
Последние наблюдения:
- Стена канала: На старом плане — седьмая тяга; её назначение не проверено.
- Гильдия: Распорядитель знает наш маршрут.
- Обходной жёлоб: Вода пошла в посёлок.
Поставки:
- день 3: Уплотнения медные × 6, подпись: Сергей
- день 9: Уплотнения медные × 4, подпись: Сергей
- день 14: Уплотнения медные × 3, подпись: Сергей
- день 16: Рукав брезентовый × 2, подпись: Вера
- день 16: Прокладки резиновые × 10, подпись: Сергей
- день 17: Уплотнения медные × 12, подпись: Эльдар
Уплотнения медные, всего: 25
Недопоставки уплотнений (норма 12):
- день 3: 6 из 12, не хватает 6, подпись: Сергей
- день 9: 4 из 12, не хватает 8, подпись: Сергей
- день 14: 3 из 12, не хватает 9, подпись: Сергей
Всего не дошло: 23
Недопоставки с подписью «Сергей»: да
Герои по опыту:
- Сергей: 50
- Ярослав: 15
- Александр: 0
- Анастасия: 0
- Артём: 0

>>> Окно приёма <<<
1 Состав · 2 Поручения · 3 Назначить · 4 Завершить · 5 Журналы · 6 Отменить · 7 Допуск · 8 Накладная · 0 Выход
Пункт: 0
Окно приёма закрыто.
```

Дальше запускается окно личного проекта.

### 14. README и Git

```md
## Практическая работа №19

1. Что делают Where, OrderBy, ThenBy и Select? По примеру из отчёта.
2. Чем Count(правило) и Any(правило) отличаются от Where?
3. Что такое var? Почему тип при этом не «любой»?
4. Что такое отложенное выполнение? Чем рецепт отличается от снимка?
5. Как второй OrderBy меняет основной ключ? Что происходит при равных ключах?
6. Почему в отчёте по дням сначала сортируем по Day, а потом превращаем накладную в строку?

Трассировка: прогноз ..., факт ..., рецепты и снимки ... .
Ошибка 1: ... . Ошибка 2: ... .
Самостоятельный шаг: HasShortagesSignedBy ..., HeroesByExperience ... .

### Личный проект
Числовое поле ..., три запроса ..., зачем ToList ... .
```

```bash
git status
git add .
git commit -m "feat: LINQ report on supply shortages"
git push
```

---

К вечеру Артём и Ярослав добежали до дома канцелярии. Фигуры в сером уже не было. Двери — заперты.

Но на пороге, прижатая камнем от дождя, лежала пачка бумаг, перевязанная бечёвкой.

Ярослав развязал её под навесом. Распоряжения канцелярии — о поставках, о перенаправлении грузов «на нижнюю площадку», о сокращении уплотнений. Десяток листов.

На каждом — подпись: «Сергей».

И на каждом, в углу, — маленькая синяя отметка, оттиск штемпеля. Одно слово: «сверить».

Артём провёл пальцем по отметке. Чернила давно высохли.

— Кто-то сверял, — сказал он. — Давно. Каждое.

— И кто-то хотел, чтобы мы это нашли, — ответил Ярослав.

![Пачка распоряжений с подписью «Сергей» и синими отметками «сверить»](/materials/guild-of-heroes/img/lab19/03-blue-marks.webp)

**Обязательная часть завершена.** В №20 «Два Сергея и одна подпись» совет соберётся раньше срока — и программе придётся различать людей, у которых одинаковое имя.

---

## Дополнительная часть

#### Д.1. Группировка

LINQ умеет группировать. `supplies.GroupBy(s => s.Signer)` даёт группы с ключом `Key` и элементами внутри. В пробе получите список `supplies` из экспедиции №201 по образцу шага 3. Сгруппируйте все поставки по тексту подписи и выведите для каждой группы имя и сумму `group.Sum(s => (long)s.Quantity)`. Затем повторите группировку, предварительно оставив через `Where` только медные уплотнения.

Для подписи «Сергей» общий счётчик покажет 23 единицы: 13 колец и 10 прокладок. После отбора по позиции останется 13 колец. Почему по подписи на бумаге нельзя установить, кто на самом деле принял груз?

#### Д.2. Первый и последний

Методы `First(правило)` и `FirstOrDefault(правило)` возвращают первый подходящий элемент. Найдите в пробе первую недопоставку по дням. Что сделает `First`, если подходящих нет, а что — `FirstOrDefault`? Какой из них ближе к нашим `Find…`, которые возвращают `null`?

---

### Приложение А. Итоговые файлы

#### ReportService.cs

<details>
<summary>Открыть после самостоятельного шага</summary>

```csharp
public static class ReportService {
    public const int SealNorm = 12;

    public static List<SupplyEntry> Shortages(List<SupplyEntry> supplies, string item, int norm) {
        if (string.IsNullOrWhiteSpace(item)) {
            return new List<SupplyEntry>();
        }

        string wanted = item.Trim();
        return supplies
            .Where(s => IsShortage(s, wanted, norm))
            .OrderBy(s => s.Day)
            .ToList();
    }

    private static bool IsShortage(SupplyEntry supply, string item, int norm) {
        return string.Equals(supply.Item, item, StringComparison.OrdinalIgnoreCase)
            && supply.Quantity < norm;
    }

    public static List<string> ShortageLines(List<SupplyEntry> shortages, int norm) {
        return shortages
            .Select(s => $"день {s.Day}: {s.Quantity} из {norm}, не хватает {norm - s.Quantity}, подпись: {s.Signer}")
            .ToList();
    }

    public static long TotalMissing(List<SupplyEntry> shortages, int norm) {
        return shortages.Sum(s => (long)norm - s.Quantity);
    }

    public static bool HasShortagesSignedBy(List<SupplyEntry> supplies, string signer) {
        return supplies.Any(s => IsShortage(s, "Уплотнения медные", SealNorm)
                              && s.Signer == signer);
    }

    public static List<string> HeroesByExperience(List<Hero> heroes) {
        return heroes
            .OrderByDescending(h => h.Experience)
            .ThenBy(h => h.Name)
            .Select(h => $"{h.Name}: {h.Experience}")
            .ToList();
    }
}
```

</details>

#### SupplyEntry.cs

```csharp
public class SupplyEntry {
    public int Day { get; private set; }
    public string Item { get; private set; }
    public int Quantity { get; private set; }
    public string Signer { get; private set; }

    public SupplyEntry(int day, string item, int quantity, string signer) {
        if (day < 1) {
            throw new InvalidRecordException($"День поставки должен быть положительным, а не {day}.");
        }
        if (string.IsNullOrWhiteSpace(item)) {
            throw new InvalidRecordException("В накладной не указана позиция.");
        }
        if (quantity < 1) {
            throw new InvalidRecordException($"Количество должно быть положительным, а не {quantity}.");
        }
        if (string.IsNullOrWhiteSpace(signer)) {
            throw new InvalidRecordException("Накладная без подписи.");
        }

        Day = day;
        Item = item.Trim();
        Quantity = quantity;
        Signer = signer.Trim();
    }

    public string GetInfo() {
        return $"день {Day}: {Item} × {Quantity}, подпись: {Signer}";
    }
}
```

#### GuildConsole.cs — конец ShowObservations

<details>
<summary>Открыть после самостоятельного шага</summary>

```csharp
Console.WriteLine($"Уплотнения медные, всего: {expedition.TotalQuantity("Уплотнения медные")}");

List<SupplyEntry> shortages = ReportService.Shortages(
    expedition.GetSupplies(), "Уплотнения медные", ReportService.SealNorm);

Console.WriteLine($"Недопоставки уплотнений (норма {ReportService.SealNorm}):");
foreach (string line in ReportService.ShortageLines(shortages, ReportService.SealNorm)) {
    Console.WriteLine($"- {line}");
}
Console.WriteLine($"Всего не дошло: {ReportService.TotalMissing(shortages, ReportService.SealNorm)}");

string signed = "нет";
if (ReportService.HasShortagesSignedBy(expedition.GetSupplies(), "Сергей")) {
    signed = "да";
}
Console.WriteLine($"Недопоставки с подписью «Сергей»: {signed}");
```

</details>

#### Остальные изменения

- `Expedition.AddSupply(int day, string item, int quantity, string signer)`;
- `GuildConsole.AcceptSupply` спрашивает день перед позицией;
- `WorldSetup` — шесть поставок из шага 2;
- `GuildConsole.ShowObservations` — отчёт о недопоставках и строка 11.1; `ShowJournals` — список героев по опыту (11.2).

### Приложение Б. Если что-то не так

| Признак | Что проверить |
| --- | --- |
| `Where` «не найден» | Нет `using System.Linq;` и неявные `using` выключены в проекте |
| Недопоставок 0 | В `WorldSetup` остались старые три поставки или название с другой формой слова |
| Порядок героев только по имени | Два `OrderBy` подряд вместо `OrderBy` + `ThenBy` |
| День 14 раньше дня 3 | Сортировка строк после `Select` вместо сортировки по `Day` до него |
| Результат запроса «сам» меняется | Запрос без `ToList()` — рецепт, он пересчитывается при каждом чтении |
| `Count` без скобок не компилируется у запроса | У рецепта `Count()` — метод; `Count` без скобок — свойство `List` |
| `var x;` — ошибка | `var` требует значения справа: по нему выводится тип |
| Окно не собирается после шага 2 | Не обновлён один из трёх вызовов: `AddSupply`, `AcceptSupply`, `WorldSetup` |
| Сумма «не дошло» отрицательная | В `Sum` перепутано `norm - Quantity` и `Quantity - norm` |
