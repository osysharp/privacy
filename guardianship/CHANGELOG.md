# Osysharp.Privacy.Guardianship — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `GuardianshipExportRow` → `GuardianshipPersonalData.ExportRow` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Guardianship@1;`, then the calls above.
