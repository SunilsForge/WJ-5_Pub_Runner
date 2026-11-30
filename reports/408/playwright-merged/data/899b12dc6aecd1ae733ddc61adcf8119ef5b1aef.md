# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional/subscriptions/subscriptionDetails/SubtestUsageOnSubmission.spec.ts >> SDT-014/020, AF-11 - Submitting a validly scored subtest burns from the pool and updates Remaining Subtests
- Location: src/tests/functional/subscriptions/subscriptionDetails/SubtestUsageOnSubmission.spec.ts:29:1

# Error details

```
TimeoutError: locator.waitFor: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'REMAINING SUBTESTS\']/following-sibling::div[contains(@class,\'sd-value\')][1]') to be visible

```

# Page snapshot

```yaml
- generic:
  - generic:
    - generic:
      - generic [ref=f2e1]:
        - banner "Clinical Products Header" [ref=f2e2]:
          - generic [ref=f2e3]:
            - button "Skip to main Content" [ref=f2e4]
            - link "Back to product selection" [ref=f2e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=f2e6]: Riverside Insights Logo
            - generic [ref=f2e7]:
              - heading "Hello Timmothy SubAut30Nov262012389bp" [level=2] [ref=f2e8]:
                - generic [ref=f2e9]: Hello
                - button "Timmothy SubAut30Nov262012389bp" [ref=f2e10] [cursor=pointer]
              - navigation [ref=f2e13]:
                - button "Contact Us" [ref=f2e14] [cursor=pointer]
                - button "| WJ V Settings" [active] [ref=f2e15] [cursor=pointer]
                - button "| Sign Out" [ref=f2e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=f2e17]:
          - menubar [ref=f2e19]:
            - menuitem "Dashboard" [ref=f2e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=f2e23] [cursor=pointer]
            - menuitem "Examinees" [ref=f2e25] [cursor=pointer]
            - menuitem "Staff" [ref=f2e27] [cursor=pointer]
            - menuitem "Reports" [ref=f2e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=f2e33] [cursor=pointer]
          - generic [ref=f2e34]:
            - switch "Offline Mode" [ref=f2e35] [cursor=pointer]: "OFF"
            - generic [ref=f2e36]: Offline Mode
        - main [ref=f2e37]:
          - generic [ref=f2e39]:
            - generic [ref=f2e40]:
              - heading "WJ V Settings" [level=1] [ref=f2e41]
              - navigation "Settings sections" [ref=f2e45]:
                - list [ref=f2e46]:
                  - listitem [ref=f2e47]:
                    - button "Subscription Management" [ref=f2e48] [cursor=pointer]
                  - listitem [ref=f2e49]:
                    - button "Report Settings" [ref=f2e50] [cursor=pointer]
            - generic [ref=f2e52]:
              - heading "Subscription Management" [level=1] [ref=f2e53]
              - generic [ref=f2e54]:
                - group "WJ V Subscription Period" [ref=f2e55]:
                  - heading "WJ V Subscription Period" [level=2] [ref=f2e56]
                  - generic [ref=f2e57]:
                    - generic [ref=f2e58]:
                      - generic [ref=f2e59]: START DATE
                      - generic [ref=f2e60]: 11/30/2026
                    - generic [aria-hidden] [ref=f2e61]: –
                    - generic [ref=f2e62]:
                      - generic [ref=f2e63]: EXPIRATION DATE
                      - generic [ref=f2e64]: 11/29/2027
                - group "WJ V Nonverbal Subscription Period" [ref=f2e65]:
                  - heading "WJ V Nonverbal Subscription Period" [level=2] [ref=f2e66]
                  - generic [ref=f2e67]:
                    - generic [ref=f2e68]:
                      - generic [ref=f2e69]: START DATE
                      - generic [ref=f2e70]: 11/30/2026
                    - generic [aria-hidden] [ref=f2e71]: –
                    - generic [ref=f2e72]:
                      - generic [ref=f2e73]: EXPIRATION DATE
                      - generic [ref=f2e74]: 11/29/2027
              - heading "Entitlement" [level=1] [ref=f2e75]
              - group "Entitlement" [ref=f2e76]:
                - generic [ref=f2e77]:
                  - generic [ref=f2e78]:
                    - text: "COGNITIVE ACCESS: YES"
                    - link "Learn More about cognitive access (opens in a new tab)" [ref=f2e79] [cursor=pointer]:
                      - /url: https://riversideinsights.com/clinical-assessments/wj-v
                      - text: Learn More
                      - generic [ref=f2e80]: about cognitive access (opens in a new tab)
                  - generic [ref=f2e81]:
                    - text: "NONVERBAL ACCESS: YES"
                    - link "Learn More about nonverbal access (opens in a new tab)" [ref=f2e82] [cursor=pointer]:
                      - /url: https://info.riversideinsights.com/wj-v-nonverbal
                      - text: Learn More
                      - generic [ref=f2e83]: about nonverbal access (opens in a new tab)
              - generic [ref=f2e85]:
                - generic [ref=f2e86]: ACCOUNT HOLDER
                - generic [ref=f2e87]: Timmothy SubAut30Nov262012389bp
                - generic [ref=f2e88]: sunil.adeptpros+SubAut30Nov262012389bp@gmail.com
              - generic [ref=f2e90]:
                - generic [ref=f2e91]: ACTIVATION CONTACT
                - generic [ref=f2e92]: Timmothy SubAut30Nov262012389bp
                - generic [ref=f2e93]: sunil.adeptpros+SubAut30Nov262012389bp@gmail.com
                - button "More info" [ref=f2e94]
              - link "Terms and Conditions (opens in a new tab)" [ref=f2e97] [cursor=pointer]:
                - /url: https://info.riversideinsights.com/terms-of-use
                - text: Terms and Conditions
                - generic [ref=f2e98]: (opens in a new tab)
              - heading "Subtest Subscription Usage" [level=1] [ref=f2e99]
              - generic [ref=f2e100]:
                - generic [ref=f2e101]:
                  - generic [ref=f2e102]: REMAINING SUBTESTS
                  - generic [ref=f2e103]: "100"
                  - button "More info" [ref=f2e104]
                - generic [ref=f2e105]:
                  - generic [ref=f2e106]: SUBTESTS USED
                  - generic [ref=f2e107]: "0"
              - generic [ref=f2e109]:
                - generic [ref=f2e110]: TOTAL ACTIVE STAFF
                - generic [ref=f2e111]: "1"
      - contentinfo [ref=f2e112]:
        - generic [ref=f2e113]: Footer region,
        - link [ref=f2e114] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=f2e115]
        - generic [ref=f2e116]:
          - link [ref=f2e117] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=f2e118]
          - link [ref=f2e119] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=f2e120]
          - link [ref=f2e121] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=f2e122]
          - link [ref=f2e123] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=f2e124]
        - generic [ref=f2e125]:
          - button "Leave Feedback" [ref=f2e126] [cursor=pointer]
          - generic [aria-hidden] [ref=f2e127]: "|"
          - link "Terms of Use" [ref=f2e128] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=f2e129]: "|"
          - link "Privacy Policy" [ref=f2e130] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=f2e131]: Footer region end
```

# Test source

```ts
  860  |   }
  861  | 
  862  |   async verifySubscriptionDetailsAfterRenewal(renewalEndMMDDYYYY: string, expectedRemainingSubtests?: number) {
  863  |     await this.openSubscriptionDetailsPage();
  864  |     await this.subscriptionDetailsExpirationDateValue.waitFor({ state: 'visible', timeout: 15000 });
  865  |     await expect.soft(this.subscriptionDetailsExpirationDateValue).toContainText(renewalEndMMDDYYYY);
  866  |     if (expectedRemainingSubtests !== undefined) {
  867  |       await expect.soft(this.subscriptionDetailsRemainingSubtestsValue).toHaveText(String(expectedRemainingSubtests));
  868  |     }
  869  |   }
  870  | 
  871  |   async openSubscriptionDetailsPage() {
  872  |     try {
  873  |       await this.page.waitForLoadState('load', { timeout: 30_000 });
  874  |     } catch {}
  875  |     await this.dismissPendoGuideIfPresent();
  876  |     await this.page.waitForTimeout(2000);
  877  |     await this.subscriptionDetailsButton.click();
  878  |   }
  879  | 
  880  |   async verifySubscriptionDetailsPage(
  881  |     formData: SubscriptionActivationFormData,
  882  |     scenario: ActivationCode,
  883  |     actualStartDate: string,
  884  |     actualEndDate: string
  885  |   ) {
  886  |     try {
  887  |       await this.page.waitForLoadState('load', { timeout: 30_000 });
  888  |     } catch {}
  889  |     await this.page.waitForTimeout(2000);
  890  | 
  891  |     const expectedStart = actualStartDate;
  892  |     const expectedEnd = actualEndDate;
  893  |     const expectedFullName = `${formData.firstName} ${formData.lastName}`;
  894  | 
  895  |     await expect.soft(this.subscriptionDetailsStartDateValue).toContainText(expectedStart);
  896  |     await expect.soft(this.subscriptionDetailsExpirationDateValue).toContainText(expectedEnd);
  897  |     await expect.soft(this.subscriptionDetailsAccountHolderNameValue).toContainText(expectedFullName);
  898  |     await expect.soft(this.subscriptionDetailsAccountHolderEmailValue).toContainText(formData.email);
  899  |     await expect.soft(this.subscriptionDetailsActivationContactNameValue).toContainText(expectedFullName);
  900  |     await expect.soft(this.subscriptionDetailsActivationContactEmailValue).toContainText(formData.email);
  901  | 
  902  |     await expect.soft(this.subscriptionDetailsSubscriptionUsageHeading).toContainText(scenario.subscriptionType);
  903  |     if (scenario.subtestCount !== undefined) {
  904  |       await expect.soft(this.subscriptionDetailsRemainingSubtestsValue).toHaveText(String(scenario.subtestCount));
  905  |     }
  906  |     await expect.soft(this.subscriptionDetailsSubtestsUsedValue).toHaveText('0');
  907  |     await expect.soft(this.subscriptionDetailsTotalActiveStaffValue).toHaveText('1');
  908  |     if (scenario.subtestCount === undefined) {
  909  |       await expect.soft(this.subscriptionDetailsAutoRenewalStatusValue).toContainText('ON');
  910  |     }
  911  |   }
  912  | 
  913  |   async getTotalActiveStaffCount(): Promise<number> {
  914  |     await this.subscriptionDetailsTotalActiveStaffValue.waitFor({ state: 'visible', timeout: 30_000 });
  915  |     const raw = (await this.subscriptionDetailsTotalActiveStaffValue.textContent()) ?? '';
  916  |     return Number(raw.trim());
  917  |   }
  918  | 
  919  |   async verifyTotalActiveStaff(expected: number, label: string) {
  920  |     const actual = await this.getTotalActiveStaffCount();
  921  |     RawValueLogger.log('TOTAL ACTIVE STAFF', { label, expected, actual });
  922  |     expect.soft(actual, `TOTAL ACTIVE STAFF ${label}`).toBe(expected);
  923  |   }
  924  | 
  925  |   async verifySubscriptionDetailsDates(expectedStartMMDDYYYY: string, expectedEndMMDDYYYY: string) {
  926  |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 30_000 });
  927  |     await expect.soft(this.subscriptionDetailsStartDateValue, 'START DATE').toContainText(expectedStartMMDDYYYY);
  928  |     await expect.soft(this.subscriptionDetailsExpirationDateValue, 'EXPIRATION DATE').toContainText(expectedEndMMDDYYYY);
  929  |   }
  930  | 
  931  |   // §3 — see subscriptionActivationPage.notes.md
  932  |   async reloadAndOpenSubscriptionDetails() {
  933  |     await this.page.reload({ waitUntil: 'load' });
  934  |     await this.openSubscriptionDetailsPage();
  935  |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 60_000 });
  936  |   }
  937  | 
  938  |   // §5 — see subscriptionActivationPage.notes.md
  939  |   async verifySubscriptionDatesNotResetToEpoch() {
  940  |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 30_000 });
  941  |     const start = ((await this.subscriptionDetailsStartDateValue.textContent()) ?? '').trim();
  942  |     const end = ((await this.subscriptionDetailsExpirationDateValue.textContent()) ?? '').trim();
  943  |     RawValueLogger.log('Subscription details dates', { start, end });
  944  |     expect.soft(start, 'START DATE not reset to the epoch').not.toContain('1970');
  945  |     expect.soft(end, 'EXPIRATION DATE not reset to the epoch').not.toContain('1970');
  946  |   }
  947  | 
  948  |   async logRemainingSubtestsState(): Promise<string> {
  949  |     const count = await this.subscriptionDetailsRemainingSubtestsValue.count();
  950  |     const value = count > 0 ? ((await this.subscriptionDetailsRemainingSubtestsValue.textContent()) ?? '').trim() : null;
  951  |     RawValueLogger.log('REMAINING SUBTESTS state', { rendered: count > 0, value });
  952  |     return value ?? '<row not rendered>';
  953  |   }
  954  | 
  955  |   async verifyRemainingSubtestsHidden() {
  956  |     await expect.soft(this.subscriptionDetailsRemainingSubtestsValue, 'REMAINING SUBTESTS hidden').toHaveCount(0);
  957  |   }
  958  | 
  959  |   async verifyRemainingSubtests(expected: string) {
> 960  |     await this.subscriptionDetailsRemainingSubtestsValue.waitFor({ state: 'visible', timeout: 30_000 });
       |                                                          ^ TimeoutError: locator.waitFor: Timeout 30000ms exceeded.
  961  |     const actual = (await this.subscriptionDetailsRemainingSubtestsValue.textContent()) ?? '';
  962  |     RawValueLogger.log('REMAINING SUBTESTS', { expected, actual });
  963  |     // §6 — see subscriptionActivationPage.notes.md
  964  |     expect.soft(actual.trim(), 'REMAINING SUBTESTS is not blank').not.toBe('');
  965  |     expect.soft(actual.trim(), 'REMAINING SUBTESTS').toBe(expected);
  966  |   }
  967  | 
  968  |   private tooltipIconForField(label: string) {
  969  |     return this.page.locator(
  970  |       `//div[contains(@class,'subscription-details-container')]` +
  971  |         `//div[contains(@class,'sd-row-cell')][.//div[normalize-space()='${label}']]` +
  972  |         `//button[contains(@class,'Tooltip_mcs_icon')]`
  973  |     );
  974  |   }
  975  | 
  976  |   // §7 — see subscriptionActivationPage.notes.md
  977  |   async verifyFieldTooltip(label: string, expectedCopy: string) {
  978  |     const icon = this.tooltipIconForField(label);
  979  |     await expect.soft(icon, `${label} tooltip icon`).toBeVisible();
  980  |     await icon.hover();
  981  | 
  982  |     const tooltip = icon.locator("div[data-info='true']");
  983  |     await expect.soft(tooltip, `${label} tooltip is shown on hover`).toBeVisible();
  984  |     await expect.soft(tooltip, `${label} tooltip copy`).toHaveText(expectedCopy);
  985  |   }
  986  | 
  987  |   // §4 — see subscriptionActivationPage.notes.md
  988  |   async verifyRolloverTooltip() {
  989  |     const icon = this.subscriptionDetailsRolloverTooltipIcon;
  990  |     await expect.soft(icon, 'rollover tooltip icon').toBeVisible();
  991  |     await icon.hover();
  992  | 
  993  |     const tooltip = icon.locator("div[data-info='true']");
  994  |     await expect.soft(tooltip, 'rollover tooltip is shown on hover').toBeVisible();
  995  |     const copy = ((await tooltip.textContent()) ?? '').trim();
  996  |     const label = ((await this.subscriptionDetailsRolloverLabel.textContent()) ?? '').trim();
  997  |     RawValueLogger.log('SDT-027/043 rollover tooltip', { label, copy });
  998  | 
  999  |     expect
  1000 |       .soft(copy, 'SDT-027 rollover tooltip copy')
  1001 |       .toMatch(
  1002 |         /^These subtests will automatically roll over into your next subscription cycle of \d{2}\/\d{2}\/\d{4} - \d{2}\/\d{2}\/\d{4}\. This quantity will be based on purchases made within the last 4 months of your active subscription\.$/
  1003 |       );
  1004 | 
  1005 |     const cycleDates = copy.match(/\d{2}\/\d{2}\/\d{4}/g) ?? [];
  1006 |     const labelExpiry = (label.match(/\d{2}\/\d{2}\/\d{4}/) ?? [])[0];
  1007 |     expect.soft(cycleDates.length, 'tooltip names a start and an end date').toBe(2);
  1008 |     if (cycleDates.length === 2 && labelExpiry) {
  1009 |       const [cycleStart, cycleEnd] = cycleDates;
  1010 |       expect.soft(cycleEnd, 'SDT-043 tooltip cycle end matches the label EXPIRES date').toBe(labelExpiry);
  1011 |       expect
  1012 |         .soft(cycleEnd, 'SDT-043 cycle spans one subscription cycle, not two (BUG-26900)')
  1013 |         .toBe(expectedEndForStart(cycleStart));
  1014 |     }
  1015 |   }
  1016 | 
  1017 |   // §8 — see subscriptionActivationPage.notes.md
  1018 |   async verifyTermsAndConditionsLink(expectedUrl: string) {
  1019 |     await expect.soft(this.subscriptionDetailsTermsLink, 'Terms and Conditions link').toBeVisible();
  1020 |     await expect.soft(this.subscriptionDetailsTermsLink, 'link text').toHaveText('Terms and Conditions');
  1021 |     await expect.soft(this.subscriptionDetailsTermsLink, 'link href').toHaveAttribute('href', expectedUrl);
  1022 |     await expect.soft(this.subscriptionDetailsTermsLink, 'opens in a new tab').toHaveAttribute('target', '_blank');
  1023 | 
  1024 |     const [popup] = await Promise.all([
  1025 |       this.page.context().waitForEvent('page'),
  1026 |       this.subscriptionDetailsTermsLink.click(),
  1027 |     ]);
  1028 |     RawValueLogger.log('SDT-011 terms popup', { url: popup.url() });
  1029 |     expect.soft(popup.url(), 'Terms of Use page opened').toContain('terms-of-use');
  1030 |     await popup.close();
  1031 |   }
  1032 | 
  1033 |   async verifyAutoRenewalStatus(expected: 'ON' | 'OFF') {
  1034 |     await this.subscriptionDetailsAutoRenewalStatusValue.waitFor({ state: 'visible', timeout: 30_000 });
  1035 |     await expect.soft(this.subscriptionDetailsAutoRenewalStatusValue, 'AUTO RENEWAL STATUS').toContainText(expected);
  1036 |   }
  1037 | 
  1038 |   // §9 — see subscriptionActivationPage.notes.md
  1039 |   async verifyRolloverFieldIsAbsent() {
  1040 |     await this.subscriptionDetailsSubscriptionUsageHeading.waitFor({ state: 'visible', timeout: 30_000 });
  1041 |     await expect.soft(this.subscriptionDetailsRolloverLabel, 'CURRENT SUBTEST ROLLOVER hidden').toHaveCount(0);
  1042 |   }
  1043 | 
  1044 |   async verifySubtestErrorPopup(activationCode: string) {
  1045 |     await this.gotoActivationUrl(activationCode);
  1046 |     await this.whiteLoadingIcon.waitFor({ state: 'hidden', timeout: 90000 });
  1047 |     await expect.soft(this.activationCustomerNameText).toBeVisible();
  1048 |   }
  1049 | 
  1050 |   async ensureSubtestWindowState(
  1051 |     user: ExistingUser,
  1052 |     window: 'addon' | 'rollover'
  1053 |   ): Promise<{ summary: OrgSubscriptionSummary; extras: OrgSubscriptionExtras }> {
  1054 |     const subApi = new subscriptionApi(this.page, toApiCreds(user));
  1055 |     const endDate = window === 'addon'
  1056 |       ? addDaysToServerTodayMMDDYYYY(150)
  1057 |       : addDaysToServerTodayMMDDYYYY(60);
  1058 |     await subApi.updateSubscriptionDetails(user.username, endDate, false);
  1059 |     const [summary, extras] = await subApi.getOrgSubscriptionDetails(user.username);
  1060 |     return { summary, extras };
```