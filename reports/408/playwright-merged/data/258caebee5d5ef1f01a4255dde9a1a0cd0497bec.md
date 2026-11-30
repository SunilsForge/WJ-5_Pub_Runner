# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional/subscriptions/SubscriptionActivationNewUserFutureDate.spec.ts >> Future-dated activation - admin tasks allowed + Submit blocked + banner (S49, S50, S51)
- Location: src/tests/functional/subscriptions/SubscriptionActivationNewUserFutureDate.spec.ts:51:1

# Error details

```
TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
Call log:
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'START DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]') to be visible

```

# Page snapshot

```yaml
- generic:
  - generic:
    - generic:
      - generic [ref=f3e1]:
        - banner "Clinical Products Header" [ref=f3e2]:
          - generic [ref=f3e3]:
            - button "Skip to main Content" [ref=f3e4]
            - link "Back to product selection" [ref=f3e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=f3e6]: Riverside Insights Logo
            - generic [ref=f3e7]:
              - heading "Hello Jazmin SubAut30Nov26194410veb" [level=2] [ref=f3e8]:
                - generic [ref=f3e9]: Hello
                - button "Jazmin SubAut30Nov26194410veb" [ref=f3e10] [cursor=pointer]
              - navigation [ref=f3e13]:
                - button "Contact Us" [ref=f3e14] [cursor=pointer]
                - button "| WJ V Settings" [active] [ref=f3e15] [cursor=pointer]
                - button "| Sign Out" [ref=f3e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=f3e17]:
          - menubar [ref=f3e19]:
            - menuitem "Dashboard" [ref=f3e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=f3e23] [cursor=pointer]
            - menuitem "Examinees" [ref=f3e25] [cursor=pointer]
            - menuitem "Staff" [ref=f3e27] [cursor=pointer]
            - menuitem "Reports" [ref=f3e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=f3e33] [cursor=pointer]
          - generic [ref=f3e34]:
            - switch "Offline Mode" [ref=f3e35] [cursor=pointer]: "OFF"
            - generic [ref=f3e36]: Offline Mode
        - main [ref=f3e37]:
          - generic [ref=f3e39]:
            - generic [ref=f3e40]:
              - heading "WJ V Settings" [level=1] [ref=f3e41]
              - navigation "Settings sections" [ref=f3e45]:
                - list [ref=f3e46]:
                  - listitem [ref=f3e47]:
                    - button "Subscription Management" [ref=f3e48] [cursor=pointer]
                  - listitem [ref=f3e49]:
                    - button "Report Settings" [ref=f3e50] [cursor=pointer]
            - generic [ref=f3e52]:
              - heading "Subscription Management" [level=1] [ref=f3e53]
              - generic [ref=f3e54]:
                - group "WJ V Subscription Period" [ref=f3e55]:
                  - heading "WJ V Subscription Period" [level=2] [ref=f3e56]
                  - generic [ref=f3e57]:
                    - generic [ref=f3e58]:
                      - generic [ref=f3e59]: START DATE
                      - generic [ref=f3e60]: 11/30/2026
                    - generic [aria-hidden] [ref=f3e61]: –
                    - generic [ref=f3e62]:
                      - generic [ref=f3e63]: EXPIRATION DATE
                      - generic [ref=f3e64]: 11/29/2027
                - group "WJ V Nonverbal Subscription Period" [ref=f3e65]:
                  - heading "WJ V Nonverbal Subscription Period" [level=2] [ref=f3e66]
                  - generic [ref=f3e67]: These additional tests require a separate subscription. Subscribe to grant access to your organization.
                  - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)" [ref=f3e68] [cursor=pointer]:
                    - /url: https://info.riversideinsights.com/wj-v-nonverbal
                    - text: Learn More
                    - generic [ref=f3e69]: about the WJ V Nonverbal subscription (opens in a new tab)
              - heading "Entitlement" [level=1] [ref=f3e70]
              - group "Entitlement" [ref=f3e71]:
                - generic [ref=f3e72]:
                  - generic [ref=f3e73]:
                    - text: "COGNITIVE ACCESS: NO"
                    - link "Learn More about cognitive access (opens in a new tab)" [ref=f3e74] [cursor=pointer]:
                      - /url: https://riversideinsights.com/clinical-assessments/wj-v
                      - text: Learn More
                      - generic [ref=f3e75]: about cognitive access (opens in a new tab)
                  - generic [ref=f3e76]:
                    - text: "NONVERBAL ACCESS: NO"
                    - link "Learn More about nonverbal access (opens in a new tab)" [ref=f3e77] [cursor=pointer]:
                      - /url: https://info.riversideinsights.com/wj-v-nonverbal
                      - text: Learn More
                      - generic [ref=f3e78]: about nonverbal access (opens in a new tab)
              - generic [ref=f3e80]:
                - generic [ref=f3e81]: ACCOUNT HOLDER
                - generic [ref=f3e82]: Jazmin SubAut30Nov26194410veb
                - generic [ref=f3e83]: sunil.adeptpros+SubAut30Nov26194410veb@gmail.com
              - generic [ref=f3e85]:
                - generic [ref=f3e86]: ACTIVATION CONTACT
                - generic [ref=f3e87]: Jazmin SubAut30Nov26194410veb
                - generic [ref=f3e88]: sunil.adeptpros+SubAut30Nov26194410veb@gmail.com
                - button "More info" [ref=f3e89]
              - link "Terms and Conditions (opens in a new tab)" [ref=f3e92] [cursor=pointer]:
                - /url: https://info.riversideinsights.com/terms-of-use
                - text: Terms and Conditions
                - generic [ref=f3e93]: (opens in a new tab)
              - heading "Subtest Subscription Usage" [level=1] [ref=f3e94]
              - generic [ref=f3e95]:
                - generic [ref=f3e96]:
                  - generic [ref=f3e97]: REMAINING SUBTESTS
                  - generic [ref=f3e98]: "99"
                  - button "More info" [ref=f3e99]
                - generic [ref=f3e100]:
                  - generic [ref=f3e101]: SUBTESTS USED
                  - generic [ref=f3e102]: "1"
              - generic [ref=f3e104]:
                - generic [ref=f3e105]: TOTAL ACTIVE STAFF
                - generic [ref=f3e106]: "2"
      - contentinfo [ref=f3e107]:
        - generic [ref=f3e108]: Footer region,
        - link [ref=f3e109] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=f3e110]
        - generic [ref=f3e111]:
          - link [ref=f3e112] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=f3e113]
          - link [ref=f3e114] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=f3e115]
          - link [ref=f3e116] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=f3e117]
          - link [ref=f3e118] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=f3e119]
        - generic [ref=f3e120]:
          - button "Leave Feedback" [ref=f3e121] [cursor=pointer]
          - generic [aria-hidden] [ref=f3e122]: "|"
          - link "Terms of Use" [ref=f3e123] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=f3e124]: "|"
          - link "Privacy Policy" [ref=f3e125] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=f3e126]: Footer region end
```

# Test source

```ts
  835  |     expect.soft(extras.accountHolderEmail).toBe(formData.email);
  836  |     expect.soft(extras.activationContactName).toBe(expectedFullName);
  837  |     expect.soft(extras.activationContactEmail).toBe(formData.email);
  838  |     expect.soft(extras.currentStartDate).toContain(mmddyyyyToIsoPrefix(expectedStart));
  839  |     expect.soft(extras.currentEndDate).toContain(mmddyyyyToIsoPrefix(expectedEnd));
  840  | 
  841  |     if (scenario.subtestCount !== undefined) {
  842  |       expect.soft(extras.remainingSubtests).toBe(scenario.subtestCount);
  843  |     }
  844  |   }
  845  | 
  846  |   async verifyRenewalApiState(owner: ApiOrgOwner, expectedRenewalEndMMDDYYYY: string, expectedSubtestCount?: number, checkHasRenewal = true) {
  847  |     const subApi = new subscriptionApi(this.page, toApiCreds(owner));
  848  |     const [summary, extras] = await subApi.getOrgSubscriptionDetails(owner.username);
  849  |     if (checkHasRenewal) {
  850  |       expect.soft(summary.HasRenewal, 'HasRenewal').toBe('true');
  851  |     }
  852  |     if (summary.SubscriptionTo) {
  853  |       expect.soft(isoToMMDDYYYY(summary.SubscriptionTo)).toBe(expectedRenewalEndMMDDYYYY);
  854  |     }
  855  |     if (expectedSubtestCount !== undefined && extras.remainingSubtests !== undefined) {
  856  |       expect.soft(extras.remainingSubtests, 'remainingSubtests').toBeGreaterThan(0);
  857  |       expect.soft(extras.remainingSubtests, 'remainingSubtests purchased count').toBe(expectedSubtestCount);
  858  |     }
  859  |     RawValueLogger.log('S32 API snapshot', { hasRenewal: summary.HasRenewal, renewalEndDate: summary.RenewalEndDate, remainingSubtests: extras.remainingSubtests });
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
> 935  |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 60_000 });
       |                                                  ^ TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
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
  960  |     await this.subscriptionDetailsRemainingSubtestsValue.waitFor({ state: 'visible', timeout: 30_000 });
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
```