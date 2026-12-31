# Osysharp.Privacy — changes

## 1.3.0
- `PrivacyRequest.RecheckWaiting()` asks the waiting requests again when somebody managing privacy calls it, or the app's
  own code does (an `[On]` handler, a workflow's body). Called for anybody else it does nothing; the daily purge asks them.
- Move a request along with `PrivacyRequest`'s own members (`Approve()`, `Retry()`, `Extend(…)`, `RecheckWaiting()`), not
  by raising its run's events.
- New field `PrivacyRequest.AskedAgainAt`: when the app's own code last asked a waiting request again. Only the people
  managing privacy read it, and it is empty again once the plan has run.

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AllCategories()` → `PrivacyHolders.Categories()`
  - `ApplyPreset(…)` → `RetentionSetting.ApplyPreset(…)`
  - `ApproveRequest(r)` → `r.Approve()`
  - `AskAboutAnAddress(…)` → `PrivacyAsk.AboutAnAddress(…)`
  - `AskAboutAnAddressWithProof(…)` → `PrivacyAsk.AboutAnAddressWithProof(…)`
  - `AskAboutMe(…)` → `PrivacyAsk.AboutMe(…)`
  - `AskWithProof(…)` → `PrivacyAsk.WithProof(…)`
  - `CanAskForMyself()` → `PrivacyAsk.CanAskForMyself()`
  - `CanAskWithoutAnAccount()` → `PrivacyAsk.CanAskWithoutAnAccount()`
  - `CaseHoldOf(…)` → `LegalHold.OnCase(…)`
  - `CaseHoldShown(…)` → `LegalHold.OnCaseShown(…)`
  - `CategoryOf(…)` → `PrivacyHolders.Category(…)`
  - `ComplaintsGoTo()` → `PrivacyController.ComplaintsGoTo()`
  - `ConfirmAnAddress(…)` → `PrivacyAsk.ConfirmAnAddress(…)`
  - `ConfirmCategory(…)` → `RetentionSetting.Confirm(…)`
  - `ConfirmHoldLift(hold)` → `hold.ConfirmLift()`
  - `ConfirmItIsMe(…)` → `PrivacyAsk.ConfirmItIsMe(…)`
  - `ControllerByTheApp()` → `PrivacyController.ByTheApp()`
  - `ControllerName()` → `PrivacyController.NameInForce()`
  - `Covers(hold, …)` → `hold.Covers(…)`
  - `DeclarationProblems()` → `PrivacyHolders.DeclarationProblems()`
  - `ExportOf(r)` → `r.ExportJson()`
  - `ExportReady(r)` → `r.ExportReady()`
  - `ExtendRequest(r, …)` → `r.Extend(…)`
  - `FactsOf(…)` → `PrivacyRequest.FactsOf(…)`
  - `FetchExportByLink(…)` → `ExportFetch.ByLink(…)`
  - `FetchMyExport(request)` → `request.MyExport()`
  - `FetchMyExportById(…)` → `PrivacyRequest.MyExportById(…)`
  - `FileRequest(…)` → `PrivacyRequest.Open(…)`
  - `ForgetMarksOn(…)` → `SubjectMark.ForgetOn(…)`
  - `HeldCaseRows()` → `LegalHold.HeldCaseRows()`
  - `HeldSentence()` → `PrivacyRequest.HeldSentence()`
  - `HoldLiftNeedsSecondPerson()` → `LegalHold.LiftNeedsSecondPerson()`
  - `HoldLiftNow()` → `LegalHold.LiftFactsNow()`
  - `HoldReviewOf(…)` → `HoldReview.FactsFor(…)`
  - `HoldRows()` → `LegalHold.Rows()`
  - `Holders()` → `PrivacyHolders.All()`
  - `IsCaseHeld(…)` → `LegalHold.IsCaseHeld(…)`
  - `IsHeld(…)` → `LegalHold.IsSubjectHeld(…)`
  - `IsMarkedHeld(…)` → `SubjectMark.IsMarkedHeld(…)`
  - `KeepHolding(hold)` → `hold.KeepHolding()`
  - `KeepOnCompellingGrounds(line, …)` → `line.KeepOnCompellingGrounds(…)`
  - `KeepUntil(…)` → `RetentionSetting.KeepUntil(…)`
  - `KeptThrough(…)` → `PrivacyRequest.KeptThrough(…)`
  - `LiftHold(hold, …)` → `hold.Lift(…)`
  - `MarkAbout(…)` → `SubjectMark.Attach(…)`
  - `MarkedAccountsOf(…)` → `SubjectMark.MarkedAccountsOf(…)`
  - `MarkedRows(…)` → `SubjectMark.RowsOfKind(…)`
  - `MyRequestRows()` → `PrivacyRequest.MyRows()`
  - `MyRequests()` → `PrivacyRequest.Mine()`
  - `MySubject()` → `PrivacyRequest.MySubject()`
  - `NoSelfService()` → `PrivacyAsk.NoSelfService()`
  - `PlaceCaseHold(…)` → `LegalHold.PlaceOnCase(…)`
  - `PlaceHold(…)` → `LegalHold.Place(…)`
  - `PlanReviewNow()` → `PrivacyRequest.PlanReviewNow()`
  - `PresetChanges(…)` → `RetentionSetting.PresetChanges(…)`
  - `ProveAnAddress(…)` → `PrivacyAsk.ProveAnAddress(…)`
  - `ProveItIsMe()` → `PrivacyAsk.ProveItIsMe()`
  - `PurgeNow()` → `PurgeAsk.RunNow()`
  - `ReadableExportOf(r)` → `r.ReadableCopy()`
  - `RecheckWaiting()` → `PrivacyRequest.RecheckWaiting()`
  - `RecordsOfProcessing()` → `PrivacyController.RecordsOfProcessing()`
  - `RetentionOf(…)` → `RetentionSetting.InForce(…)`
  - `RetentionPresets()` → `RetentionSetting.Presets()`
  - `RetentionRows()` → `RetentionSetting.Rows()`
  - `RetryRequest(r)` → `r.Retry()`
  - `ReviewHold(hold, …)` → `hold.Review(…)`
  - `RowsAbout(…)` → `SubjectMark.RowsAbout(…)`
  - `SetRetention(…)` → `RetentionSetting.Set(…)`
  - `StartDailyPurge()` → `RetentionWatch.StartDailyPurge()`
  - `StatutoryDue(…)` → `PrivacyRequest.StatutoryDue(…)`
  - `SubjectOf(r)` → `r.Subject()`
  - `SubjectOfHold(hold)` → `hold.Subject()`
  - `WhatAskingDoes(…)` → `HeldTally.WhatAskingDoes(…)`
  - `WhatWeKeep()` → `HeldTally.WhatWeKeep()`
  - `WhatWeKeepAboutMe()` → `HeldTally.WhatWeKeepAboutMe()`
- No longer public, so a project cannot call them: `AskWithNoAccount(…)`, `AsksWithNoAccountFrom(…)`, `ExportDays()`, `HoldReviewTitle(…)`, `HoldReviewWithin()`, `HowLongWords(…)`, `IsEmptyJson(…)`, `IsWaiting(…)`, `KeptOf(…)`, `KeysOf(…)`, `MailToCount(…)`, `ProofLasts()`, `Reach(…)`, `ResponseFor(…)`, `RetentionRefusal(…)`, `RunPlan(…)`, `WriteExport(…)`, `AddressProofs()`, `AskedFor(…)`, `CountMarks(…)`, `ForgetMarks(…)`, `FromPhrase(…)`, `HeldOf(…)`, `HeldWords(…)`, `HoldsInForce()`, `InTheCopy(…)`, `IsHoldReview(…)`, `IsKept(…)`, `IsKeyHeld(…)`, `LinksOf(r)`, `MarksOf(…)`, `PeriodWords(…)`, `PlanRequest(r)`, `Proofs()`, `ReadablePathOf(…)`, `RetentionLimitRefusal(…)`, `RetentionSentence(…)`, `StandsFor(…)`, `StartOfDay(…)`, `StartOfPeriod(…)`, `SubjectOfAccount(…)`, `TitleOf(…)`, `UnconfirmedCategories()`, `WhatACopyIs()`, `WhatAMoveIs()`, component `ReadableExportCopy`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Privacy@1;`, then the calls above.

## 0.14.0
- Its organization-policy settings name their area from the platform's list (`Area = OrgPolicyArea.Privacy`), not as text.
  Needs platform 0.23.0 (`minPlatform "0.23.0"`): an older platform refuses this version by its floor.
