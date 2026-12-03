# Osysharp.Privacy.Conversations — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AnalysisCategory()` → `ConversationsPersonalData.AnalysisCategory()`
  - `CanonicalCopy` → `ConversationsPersonalData.CanonicalCopy` (a class)
  - `ClaimEntry` → `ClaimTranscript.Entry` (a class)
  - `ClaimsCategory()` → `ConversationsPersonalData.ClaimsCategory()`
  - `ConversationForAClaim(…)` → `ClaimTranscript.Read(…)`
  - `PartiesOf(…)` → `ConversationsPersonalData.PartiesOf(…)`
  - `PointsCategory()` → `ConversationsPersonalData.PointsCategory()`
  - `ServiceCategory()` → `ConversationsPersonalData.ServiceCategory()`
- No longer public, so a project cannot call them: `ClaimsKeptUntil(…)`, `ClaimsOf(…)`, `ConversationsOf(…)`, `HeldAsACase(…)`, `IsConversationHeld(…)`, `LastOf(…)`, `MaskedAddress(…)`, `ServiceOf(…)`, `SubjectOfParty(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Conversations@1;`, then the calls above.
