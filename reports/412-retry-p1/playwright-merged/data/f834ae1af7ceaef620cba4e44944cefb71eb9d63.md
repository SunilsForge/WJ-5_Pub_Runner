# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: UIAndReports/GIWHER_Single_BC4.spec.ts >>  GIWHER UI And Reports >> Ages 4 to 11 - 1 correct 1 incorrect SSP1 Test UI
- Location: src/tests/UIAndReports/GIWHER_Single_BC4.spec.ts:10:9

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('dialog').getByText('Standard Score', { exact: true }).locator('..')
Expected substring: "00"
Received string:    "Standard ScoreN/A"
Timeout: 60000ms

Call log:
  - Expect "soft toContainText" getByRole('dialog').getByText('Standard Score', { exact: true }).locator('..') with timeout 60000ms
  - waiting for getByRole('dialog').getByText('Standard Score', { exact: true }).locator('..')
    123 × locator resolved to <div class="MiniReport_mcs_miniReportCell">…</div>
        - unexpected value "Standard ScoreN/A"

```

```yaml
- text: Standard Score N/A
```

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('dialog').getByText('Percentile Rank', { exact: true }).locator('..')
Expected substring: "00"
Received string:    "Percentile RankN/A"
Timeout: 60000ms

Call log:
  - Expect "soft toContainText" getByRole('dialog').getByText('Percentile Rank', { exact: true }).locator('..') with timeout 60000ms
  - waiting for getByRole('dialog').getByText('Percentile Rank', { exact: true }).locator('..')
    123 × locator resolved to <div class="MiniReport_mcs_miniReportCell">…</div>
        - unexpected value "Percentile RankN/A"

```

```yaml
- text: Percentile Rank N/A
```

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  getByRole('dialog').getByText('Next test:')
Expected: 0
Received: 1
Timeout:  60000ms

Call log:
  - Expect "soft toHaveCount" getByRole('dialog').getByText('Next test:') with timeout 60000ms
  - waiting for getByRole('dialog').getByText('Next test:')
    124 × locator resolved to 1 element
        - unexpected value "1"

```

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  getByRole('dialog').getByRole('button', { name: 'Begin Next Test' })
Expected: 0
Received: 1
Timeout:  60000ms

Call log:
  - Expect "soft toHaveCount" getByRole('dialog').getByRole('button', { name: 'Begin Next Test' }) with timeout 60000ms
  - waiting for getByRole('dialog').getByRole('button', { name: 'Begin Next Test' })
    123 × locator resolved to 1 element
        - unexpected value "1"

```

# Test source

```ts
  11399 | 
  11400 |         // Default: Begin Next Test when a next test exists, otherwise do nothing
  11401 |         const finalAction = options.finalAction ?? (nextTestName ? "beginNextTest" : "none");
  11402 |         // The expected layout comes from the TEST DATA, never from what the UI happens to show.
  11403 |         // Note: ae / ge are NOT used for this decision because they appear in both layouts.
  11404 |         const expectScoreCard = !!(standardScore || percentileRank);
  11405 | 
  11406 |         // Root of the modal - adjust if your app doesn't use role="dialog"
  11407 |         const modal = this.page.getByRole("dialog");
  11408 |         await expect(modal).toBeVisible();
  11409 | 
  11410 |         const standardScoreLabel = modal.getByText("Standard Score", { exact: true });
  11411 | 
  11412 |         // 1. Header: "Test Complete <dynamic test name>"
  11413 |         await expect.soft(modal).toContainText("Test Complete");
  11414 |         await expect.soft(modal).toContainText(testName);
  11415 | 
  11416 |         // 2. Scores
  11417 |         if (expectScoreCard) {
  11418 |             // Auto-waiting: FAILS if the score-card layout never renders
  11419 |             await expect.soft(standardScoreLabel).toBeVisible();
  11420 | 
  11421 |             // Each value is checked inside the same row as its label
  11422 |             const checkScoreRow = async (label: string, value?: string) => {
  11423 |                 if (!value) return;
  11424 |                 await expect
  11425 |                     .soft(modal.getByText(label, { exact: true }).locator(".."))
  11426 |                     .toContainText(value);
  11427 |             };
  11428 |             await checkScoreRow("Standard Score", standardScore);
  11429 |             await checkScoreRow("Percentile Rank", percentileRank);
  11430 |             await checkScoreRow("Age Equivalent", ae);
  11431 |             await checkScoreRow("Grade Equivalent", ge);
  11432 |         } else {
  11433 |             // FAILS if the score card shows up when it shouldn't
  11434 |             await expect.soft(standardScoreLabel).toBeHidden();
  11435 |             await expect.soft(modal.getByText("Percentile Rank", { exact: true })).toBeHidden();
  11436 | 
  11437 |             // Non-score-card layout: re-enable once the locators exist
  11438 |             // if (ae) await expect.soft(this.aeValue).toHaveText(ae);
  11439 |             // if (ge) await expect.soft(this.geValue).toHaveText(ge);
  11440 |         }
  11441 |         if (scoreCheckText) await expect.soft(modal).toContainText(scoreCheckText);
  11442 | 
  11443 |         // 3. Outcome message banner (not shown in the score-card popup)
  11444 |         if (outcomeMsg) {
  11445 |             await expect.soft(modal).toContainText(outcomeMsg);
  11446 |         }
  11447 | 
  11448 |         // 4. Flagged items - "0 items" / "" means nothing flagged: the popup hides the flag section entirely
  11449 |         const hasFlags = !!flagsText && !/^0\b/.test(flagsText.trim());
  11450 |         if (hasFlags) {
  11451 |             await expect.soft(modal).toContainText(flagsText!);
  11452 |             await expect
  11453 |                 .soft(modal.getByRole("button", { name: "Review" }))
  11454 |                 .toBeVisible();
  11455 |         } else {
  11456 |             await expect.soft(modal.getByText(/Flagged Item/)).toHaveCount(0);
  11457 |         }
  11458 | 
  11459 |         // 5. Response Style and Behavior Statements dropdown
  11460 |         await expect
  11461 |             .soft(modal.getByText("Add Response Style and Behavior Statements"))
  11462 |             .toBeVisible();
  11463 |         await modal
  11464 |             .getByText("Select Styles and Statements (Mark all that apply)")
  11465 |             .click();
  11466 | 
  11467 |         const rsbElements = this.page.locator("//button[@class='rsi-checkbox']");
  11468 |         // Wait for the dropdown options to render before counting them
  11469 |         await expect(rsbElements.first()).toBeVisible();
  11470 |         const responseStyleBehaviours = (await rsbElements.allTextContents()).map(
  11471 |             (t) => t.trim()
  11472 |         );
  11473 |         console.log(responseStyleBehaviours);
  11474 |         rsb.forEach((rsbehaviourText, index) => {
  11475 |             expect.soft(responseStyleBehaviours[index]).toContain(rsbehaviourText);
  11476 |         });
  11477 | 
  11478 |         // Close the dropdown
  11479 |         await this.page.keyboard.press("Escape");
  11480 | 
  11481 |         // 6. Recommended Additional Tests (score-card popup)
  11482 |         if (recommendedTests?.length) {
  11483 |             await expect
  11484 |                 .soft(modal.getByText("Recommended Additional Tests"))
  11485 |                 .toBeVisible();
  11486 |             for (const recTest of recommendedTests) {
  11487 |                 await expect.soft(modal.getByText(recTest).first()).toBeVisible();
  11488 |             }
  11489 |         }
  11490 | 
  11491 |         // 7. Footer: next-test row only when another test follows
  11492 |         const beginNextTestBtn = modal.getByRole("button", { name: "Begin Next Test" });
  11493 |         if (nextTestName) {
  11494 |             await expect.soft(modal.getByText("Next test:")).toBeVisible();
  11495 |             await expect.soft(modal).toContainText(nextTestName);
  11496 |             await expect.soft(beginNextTestBtn).toBeVisible();
  11497 |         } else {
  11498 |             await expect.soft(modal.getByText("Next test:")).toHaveCount(0);
> 11499 |             await expect.soft(beginNextTestBtn).toHaveCount(0);
        |                                                 ^ Error: expect(locator).toHaveCount(expected) failed
  11500 |         }
  11501 |         await expect
  11502 |             .soft(modal.getByRole("button", { name: "+ Add Test" }))
  11503 |             .toBeVisible();
  11504 | 
  11505 |         // 8. Final action
  11506 |         if (finalAction === "beginNextTest") {
  11507 |             await beginNextTestBtn.click();
  11508 |         } else if (finalAction === "addTest") {
  11509 |             await modal.getByRole("button", { name: "+ Add Test" }).click();
  11510 |         } else {
  11511 |             return;
  11512 |         }
  11513 | 
  11514 |         await this.page.waitForTimeout(2000);
  11515 |     }
  11516 | }
  11517 |       
  11518 | 
```