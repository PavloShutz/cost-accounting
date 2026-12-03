# Cost Accounting

A C# console application for recording expenses, grouping them and tracking when spending goes over a budget. **The interface, messages and code comments are partly or fully in Ukrainian.**

With it you can:

- add an expense with a category, shop and amount
- list all expenses
- view totals grouped by category, shop or month
- get a notification when an added expense leaves the total above the budget
- list the expenses that triggered that notification

| Type | Role |
|---|---|
| `Expense` | One expense: category, shop, date and amount. Implements `IHasAmount`. |
| `ExpenseLog<T>` | Generic log that stores items, calculates totals, builds grouped reports and raises `BudgetExceeded`. |
| `BudgetExceededEventArgs<T>` | Event data: the added item, the total amount and the budget. |

The budget is fixed at `25000₴` in `Program.cs`. Amounts are stored as `decimal`. The date is set automatically when an expense is created.

Data is kept in memory only, so changes are lost when you exit. Each launch starts with three sample expenses, `15035₴` in total:

| Category | Shop | Amount |
|---|---|---|
| Tech | Rozetka | 10000 |
| Food | Silpo | 35 |
| Tech | Foxtrot | 5000 |

## Installation

You need [Git](https://git-scm.com/) and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). The project has no NuGet package dependencies.

```bash
git clone https://github.com/PavloShutz/cost-accounting.git
cd cost-accounting
dotnet build cost-accounting.slnx
```

## Run Locally

From the repository root:

```bash
dotnet run --project cost-accounting
```

Run the app in an interactive terminal, because the menu reads single key presses. The app sets console output to UTF-8. If Ukrainian text still looks wrong, use a terminal and font that support Cyrillic.

## Tech Stack

- **Language:** C#, with nullable reference types and implicit usings enabled
- **Platform:** .NET 10 (`net10.0`)
- **Application type:** console application
- **Libraries:** .NET base class library only
- **Language features:** generics with constraints, events, delegates and lambdas, primary constructors
- **Solution format:** `.slnx`

```text
cost-accounting/
├── cost-accounting/
│   ├── cost-accounting.csproj
│   └── Program.cs          # expense types, expense log and console menu
├── cost-accounting.slnx
└── README.md
```

## Usage/Examples

### Menu

Move with the Up and Down arrow keys and press Enter. The selected option is marked with `*`.

```text
	<<<< Меню >>>>
(*) Вийти
( ) Додати витрату
( ) Показати всі витрати
( ) Звіт з витратності
( ) Змінити групування
( ) Показати витрати, що перевищують бюджет
```

| Option | Action |
|---|---|
| `Вийти` | Exit and show how many expenses went over the budget during the session |
| `Додати витрату` | Add an expense |
| `Показати всі витрати` | Show all expenses |
| `Звіт з витратності` | Show the spending report |
| `Змінити групування` | Change how the report is grouped |
| `Показати витрати, що перевищують бюджет` | Show the over-budget expenses |

The report can be grouped in four ways: no grouping (`Без групування`, the default), by category (`За категорією`), by shop (`За магазином`) or by month (`За місяцем`).

Category and shop can't be empty, and the amount must be greater than zero. The amount is parsed using your system's regional settings, so use its decimal separator and don't type thousands separators.

The outputs below come from a run of the app. Dates and number formats may differ on your system.

### Example: exceeding the budget

On a fresh launch, add an expense of `12000`:

```text
Категорія: Tech
Магазин: Comfy
Ціна: 12000
[подія] Витрата "Tech (12000.00₴)" перевищила бюджет.
        Поточні витрати: 27035.00₴
```

The expense is still added. Once the total is above the budget, every further expense triggers the notification too. A total exactly equal to the budget does not.

### Example: report grouped by category

After adding the expense above, choose `Змінити групування`, then `За категорією`, then open the report:

```text
Звіт з витратності:
	Tech - 27000.00₴
	Food - 35.00₴
Загальна сума: 27035.00₴
```

### Using the classes in code

`ExpenseLog<T>` works with any type that implements `IHasAmount`. `Expense`, `ExpenseLog<T>` and `IHasAmount` are internal, so use them inside this project:

```csharp
var log = new ExpenseLog<Expense>(budget: 1_000m);

log.BudgetExceeded += (sender, e) =>
    Console.WriteLine($"Over budget: {e.TotalAmount} of {e.Budget}");

log.SetGrouping(expense => expense.Shop);
log.Add(new Expense("Food", "Silpo", 1_200m)); // raises BudgetExceeded

Dictionary<string, decimal> report = log.GetReport(); // { "Silpo": 1200 }
```

### Known limitations

- Group names are case-sensitive, so `Food` and `food` are reported separately.
- The app doesn't set the console input encoding, so Cyrillic text typed on Windows may not be read correctly.

## Authors

- Pavlo Shutz (Pavlo Shchutskyi): [github.com/PavloShutz](https://github.com/PavloShutz)
