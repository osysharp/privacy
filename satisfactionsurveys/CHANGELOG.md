# Osysharp.Privacy.SatisfactionSurveys — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AnswerRow` → `FeedbackPersonalData.AnswerRow` (a class)
  - `AsksOf(…)` → `FeedbackPersonalData.AsksOf(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.SatisfactionSurveys@1;`, then the calls above.
