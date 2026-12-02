# Osysharp.Privacy.Assignments — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AssignmentAboutCategory()` → `AssignmentsPersonalData.AboutCategory()`
  - `AssignmentAboutRow` → `AssignmentsPersonalData.AboutRow` (a class)
  - `AssignmentDeedRow` → `AssignmentsPersonalData.DeedRow` (a class)
  - `AssignmentKind()` → `AssignmentsPersonalData.MarkKind()`
  - `AssignmentPeopleCategory()` → `AssignmentsPersonalData.PeopleCategory()`
  - `AssignmentRoleRow` → `AssignmentsPersonalData.RoleRow` (a class)
  - `AssignmentsAbout(…)` → `AssignmentsPersonalData.MarkedAbout(…)`
  - `ExportAssignmentPeople(…)` → `AssignmentsPersonalData.ExportAssignmentPeople(…)`
  - `ExportAssignmentsAbout(…)` → `AssignmentsPersonalData.ExportAssignmentsAbout(…)`
  - `MarkAssignmentAbout(…)` → `AssignmentsPersonalData.MarkAssignmentAbout(…)`
  - `MarkedAssignments()` → `AssignmentsPersonalData.MarkedAssignments()`
  - `PeopleOn(…)` → `AssignmentsPersonalData.PeopleOn(…)`
  - `PersonOf(…)` → `AssignmentsPersonalData.PersonOf(…)`
  - `ScrubFor(…)` → `AssignmentsPersonalData.ScrubFor(…)`
  - `SubjectOfMarks(…)` → `AssignmentsPersonalData.SubjectOfMarks(…)`
  - `WithEverythingUnder(…)` → `AssignmentsPersonalData.WithEverythingUnder(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy.Assignments@2;`, then the calls above.
