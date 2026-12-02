# Osysharp.Privacy.HumanRequests — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AskedRowKind()` → `RequestsPersonalData.AskedRowKind()`
  - `RequestRow` → `RequestsPersonalData.RequestRow` (a class)
  - `RequestsCategory()` → `RequestsPersonalData.CategoryKey()`
  - `RequestsOf(…)` → `RequestsPersonalData.RequestsOf(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.HumanRequests@2;`, then the calls above.
