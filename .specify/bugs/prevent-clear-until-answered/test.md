# Bug Verification: Clear is unavailable until the in-flight question ends

- **Slug**: prevent-clear-until-answered
- **Tested**: 2026-11-18
- **Assessment**: ./assessment.md
- **Fix**: ./fix.md
- **Result**: partial

## Summary

The reported state machine holds in the current `main` tree: `ClearConversation` refuses `CanExecute` while `IsBusy`, returns early even for a direct `Execute`, and the page's Clear button is disabled through `InverseBooleanConverter`. An ask that was in flight leaves the question and store untouched, and a normal clear after Stop still empties view, store, and input. No regressions were found in the unit, client, build, or format checks. The original manual reproduction (signed-in WPF client, click Clear mid-answer) was **not** exercised because it needs a running workstation, a seeded library, and a real model, so the disabled-button appearance is confirmed only by construction/XAML lint, code inspection, and the ViewModel-level test.

## Checks Performed

| Check | Command / Action | Result | Notes |
|-------|------------------|--------|-------|
| Reproduction (post-fix) | Live signed-in client: ask a slow question, click Clear during the wait (assessment steps 2–5) | skipped | No signed-in workstation session with a seeded library and real model; expensive/network-dependent per the command's rules. |
| Reproduction equivalent | `dotnet test tests/unit/RAGGit.Tests.Unit.csproj -c Release --no-build --filter "FullyQualifiedName~ClearConversation_\|FullyQualifiedName~StopAnswer_"` | pass | 7/7: gate blocks while busy, a direct `Execute` cannot clear mid-ask, the question survives Stop, and Clear then empties view/store/input. |
| New / updated tests | same as above | pass | `ClearConversation_WhileBusy_CannotExecute` and `ClearConversation_StaysBlockedUntilTheAnswerEnds_ThenClears` are present and green. |
| Regression suite (unit) | `dotnet test tests/unit/RAGGit.Tests.Unit.csproj -c Release --no-build` | pass | 650 passed, 0 failed; includes the pre-existing idle-clear and empty-no-op tests. |
| Regression suite (client UI) | `dotnet test tests/client/RAGGit.Tests.Client.csproj -c Release --no-build` | pass | 105 passed, 0 failed; page construction + XAML lint resolve the new `IsEnabled` binding; `QueryClearConversationButton` automation ID intact. |
| Build | `dotnet build RAGGit.sln -c Release -p:Platform=x64` | pass | 0 errors, 0 warnings. |
| Lint / format | `dotnet csharpier check .` | pass | 351 files checked, no drift. |

## Output Excerpts

```
Passed!  - Failed: 0, Passed: 7,   Skipped: 0, Total: 7   - RAGGit.Tests.Unit.dll (net10.0)
Passed!  - Failed: 0, Passed: 650, Skipped: 0, Total: 650 - RAGGit.Tests.Unit.dll (net10.0)
Passed!  - Failed: 0, Passed: 105, Skipped: 0, Total: 105 - RAGGit.Tests.Client.dll (net10.0)
Checked 351 files in 1346ms.
```

Code inspection also confirms the gate chain: `QueryViewModel.cs:756` (`CanExecute = nameof(CanClearConversation)`), `QueryViewModel.cs:760` (`if (IsBusy) return;`), `QueryViewModel.cs:775` (`CanClearConversation => !IsBusy`), `QueryPage.xaml:60` (`IsEnabled` via `InverseBooleanConverter`), and the guarded click handler in `QueryPage.xaml.cs`.

## Residual Risks

- **Live UI not exercised.** The disabled header button was not seen in a running client; construction/XAML lint only prove the binding resolves.
- **Whole `IsBusy` window.** Clear is also disabled while an ask is failing, timing out, or (if ever wired) loading history; the assessment accepted this as "wait for the view to settle".
- **Two-step flow.** Clearing a waited-out answer still requires Stop, then Clear; the single-click "clear cancels the ask" alternative was deliberately not implemented.
- **Implementation drift from fix.md.** `ClearConversation` now calls `_conversation.MarkCleared()` (the post-033 store clear) instead of `ReplaceAll(empty)`; the behavioral test asserts the store is empty after a normal clear, so the intent is preserved, but fix.md's diff highlight is outdated.
- **No API/persistence change.** Clears remain client-side only; server history is untouched.

## Recommendation

Close the bug on the automated evidence: the gate, the early return for direct callers, the surviving question, and the idle clear path all hold, and no regressions appeared. The only gap is the unseen disabled visual in a live client; if a short signed-in pass is possible, confirm Clear is greyed out mid-answer, which would allow the result to be upgraded from `partial` to `verified`.
