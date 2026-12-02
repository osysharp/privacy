# Osysharp.Privacy.Llm — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `BudgetChangeRow` → `ModelCallsPersonalData.BudgetChangeRow` (a class)
  - `LimitRow` → `ModelCallsPersonalData.LimitRow` (a class)
  - `ModelCallRow` → `ModelCallsPersonalData.CallRow` (a class)
  - `ModelCallsCategory()` → `ModelCallsPersonalData.CategoryKey()`
  - `ModelCallsCopy` → `ModelCallsPersonalData.Copy` (a class)
  - `SpentRow` → `ModelCallsPersonalData.SpentRow` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Llm@2;`, then the calls above.

## 1.3.0
- A person's copy lists every row about their AI spending, beside the calls made for them: a limit set for them by name,
  what their calls counted against a limit of their own, and the changes to limits that are theirs — the ones they made
  (`LlmBudgetChange.By`) and the history of their own limit. Each change says when, the limit, what it was set to and
  from, and why; never who else made it. These are the rows `Count` counted and an erasure took them off; before, the
  copy listed only the calls.
- ⚠ The section's JSON is an object now — `{ "Calls": [...], "Limits": [...], "Spent": [...], "BudgetChanges": [...] }` (`ModelCallsCopy`) — where it
  was the list of calls alone.
