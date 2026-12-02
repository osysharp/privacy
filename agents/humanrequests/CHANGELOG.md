# Osysharp.Privacy.Agents.HumanRequests — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AgentHandoverCategory()` → `AgentHandoverPersonalData.CategoryKey()`
  - `HandedBy(…)` → `AgentHandoverPersonalData.HandedBy(…)`
  - `HandoverRow` → `AgentHandoverPersonalData.HandoverRow` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Agents.HumanRequests@3;`, then the calls above.
