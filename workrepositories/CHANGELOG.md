# Osysharp.Privacy.WorkRepositories — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AssignmentMarkKind()` → `WorkRepositoriesPersonalData.AssignmentMarkKind()`
  - `CategoryOfKind(…)` → `WorkRepositoriesPersonalData.CategoryOfKind(…)`
  - `ContributionRow` → `WorkRepositoriesPersonalData.ContributionRow` (a class)
  - `ContributorOf(…)` → `WorkRepositoriesPersonalData.ContributorOf(…)`
  - `EndOf(…)` → `WorkRepositoriesPersonalData.EndOf(…)`
  - `EveryItemKind()` → `WorkRepositoriesPersonalData.EveryItemKind()`
  - `ExportContributions(…)` → `WorkRepositoriesPersonalData.ExportContributions(…)`
  - `ExportItems(…)` → `WorkRepositoriesPersonalData.ExportItems(…)`
  - `ItemsAbout(…)` → `WorkRepositoriesPersonalData.ItemsAbout(…)`
  - `KindPlural(…)` → `WorkRepositoriesPersonalData.KindPlural(…)`
  - `MarkItemAbout(…)` → `WorkRepositoriesPersonalData.MarkItemAbout(…)`
  - `MonthsOf(…)` → `WorkRepositoriesPersonalData.MonthsOf(…)`
  - `RepositoryContributionsCategory()` → `WorkRepositoriesPersonalData.ContributionsCategory()`
  - `RepositoryItemKind()` → `WorkRepositoriesPersonalData.ItemMarkKind()`
  - `RepositoryItemRow` → `WorkRepositoriesPersonalData.ItemRow` (a class)
  - `RepositoryItemsCategory()` → `WorkRepositoriesPersonalData.ItemsCategory()`
  - `RepositoryKindCategory(…)` → `WorkRepositoriesPersonalData.KindCategory(…)`
  - `RepositoryVersionRow` → `WorkRepositoriesPersonalData.VersionRow` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.WorkRepositories@2;`, then the calls above.
