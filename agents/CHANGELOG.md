# Osysharp.Privacy.Agents — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AgentContentCategory()` → `AgentsPersonalData.ContentCategory()`
  - `AgentContextRow` → `AgentsPersonalData.ContextRow` (a class)
  - `AgentCorrectionsCategory()` → `AgentTeachingPersonalData.CorrectionsCategory()`
  - `AgentInstructionKind()` → `AgentTeachingPersonalData.InstructionKind()`
  - `AgentOversightCategory()` → `AgentOversightPersonalData.OversightCategory()`
  - `AgentRecordCategory()` → `AgentsPersonalData.RecordCategory()`
  - `AgentStepRow` → `AgentsPersonalData.StepRow` (a class)
  - `AgentTeachingCategory()` → `AgentTeachingPersonalData.TeachingCategory()`
  - `AgentWorkKind()` → `AgentsPersonalData.WorkKind()`
  - `AgentWorkOf(…)` → `AgentsPersonalData.WorkOf(…)`
  - `AgentWorkRow` → `AgentsPersonalData.WorkRow` (a class)
  - `MarkAgentInstructionAbout(…)` → `AgentTeachingPersonalData.MarkAgentInstructionAbout(…)`
  - `MarkAgentWorkAbout(…)` → `AgentsPersonalData.MarkAgentWorkAbout(…)`
  - `OversawRow` → `AgentOversightPersonalData.OversawRow` (a class)
  - `TaughtRow` → `AgentTeachingPersonalData.TaughtRow` (a class)
  - `TeachingRow` → `AgentTeachingPersonalData.TeachingRow` (a class)
- No longer public, so a project cannot call them: `AddRoot(…)`, `CorrectionsAbout(…)`, `ExportAgentContent(…)`, `ExportAgentRecord(…)`, `ExportCorrections(…)`, `ExportTaught(…)`, `HelpItem(…)`, `HelpRow(…)`, `InstructionsAbout(…)`, `IsAgentWorkHeld(…)`, `LooseHelpOf(…)`, `OversawBy(…)`, `PersonOf(…)`, `StandingRulesFor(…)`, `SubjectOfAccounts(…)`, `TaughtBy(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Agents@3;`, then the calls above.
