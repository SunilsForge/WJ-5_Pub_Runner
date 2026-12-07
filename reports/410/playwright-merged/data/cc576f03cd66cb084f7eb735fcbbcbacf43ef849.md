# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional/subscriptions/SubscriptionActivationSubsequentPurchaseAC4.spec.ts >> AC4 Happy path - Unlimited user (active subscription) redeems Unlimited High code - Confirm Renewal with read-only dates
- Location: src/tests/functional/subscriptions/SubscriptionActivationSubsequentPurchaseAC4.spec.ts:25:1

# Error details

```
TimeoutError: locator.waitFor: Timeout 15000ms exceeded.
Call log:
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'EXPIRATION DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]') to be visible

```

# Page snapshot

```yaml
- generic:
  - generic:
    - generic:
      - generic [ref=f4e1]:
        - banner "Clinical Products Header" [ref=f4e2]:
          - generic [ref=f4e3]:
            - button "Skip to main Content" [ref=f4e4]
            - link "Back to product selection" [ref=f4e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=f4e6]: Riverside Insights Logo
            - generic [ref=f4e7]:
              - heading "Hello Pinkie SubAut07Dec26163958zfu" [level=2] [ref=f4e8]:
                - generic [ref=f4e9]: Hello
                - button "Pinkie SubAut07Dec26163958zfu" [ref=f4e10] [cursor=pointer]
              - navigation [ref=f4e13]:
                - button "Contact Us" [ref=f4e14] [cursor=pointer]
                - button "| WJ V Settings" [active] [ref=f4e15] [cursor=pointer]
                - button "| Sign Out" [ref=f4e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=f4e17]:
          - menubar [ref=f4e19]:
            - menuitem "Dashboard" [ref=f4e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=f4e23] [cursor=pointer]
            - menuitem "Examinees" [ref=f4e25] [cursor=pointer]
            - menuitem "Staff" [ref=f4e27] [cursor=pointer]
            - menuitem "Reports" [ref=f4e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=f4e33] [cursor=pointer]
          - generic [ref=f4e34]:
            - switch "Offline Mode" [ref=f4e35] [cursor=pointer]: "OFF"
            - generic [ref=f4e36]: Offline Mode
        - main [ref=f4e37]:
          - generic [ref=f4e39]:
            - generic [ref=f4e40]:
              - heading "WJ V Settings" [level=1] [ref=f4e41]
              - navigation "Settings sections" [ref=f4e45]:
                - list [ref=f4e46]:
                  - listitem [ref=f4e47]:
                    - button "Subscription Management" [ref=f4e48] [cursor=pointer]
                  - listitem [ref=f4e49]:
                    - button "Report Settings" [ref=f4e50] [cursor=pointer]
            - generic [ref=f4e52]:
              - heading "Subscription Management" [level=1] [ref=f4e53]
              - generic [ref=f4e54]:
                - group "WJ V Subscription Period" [ref=f4e55]:
                  - heading "WJ V Subscription Period" [level=2] [ref=f4e56]
                  - generic [ref=f4e57]:
                    - generic [ref=f4e58]:
                      - generic [ref=f4e59]: START DATE
                      - generic [ref=f4e60]: 05/07/2026
                    - generic [aria-hidden] [ref=f4e61]: –
                    - generic [ref=f4e62]:
                      - generic [ref=f4e63]: EXPIRATION DATE
                      - generic [ref=f4e64]: 05/06/2028
                - group "WJ V Nonverbal Subscription Period" [ref=f4e65]:
                  - heading "WJ V Nonverbal Subscription Period" [level=2] [ref=f4e66]
                  - generic [ref=f4e67]: These additional tests require a separate subscription. Subscribe to grant access to your organization.
                  - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)" [ref=f4e68] [cursor=pointer]:
                    - /url: https://info.riversideinsights.com/wj-v-nonverbal
                    - text: Learn More
                    - generic [ref=f4e69]: about the WJ V Nonverbal subscription (opens in a new tab)
              - heading "Entitlement" [level=1] [ref=f4e70]
              - group "Entitlement" [ref=f4e71]:
                - generic [ref=f4e72]:
                  - generic [ref=f4e73]:
                    - text: "COGNITIVE ACCESS: NO"
                    - link "Learn More about cognitive access (opens in a new tab)" [ref=f4e74] [cursor=pointer]:
                      - /url: https://riversideinsights.com/clinical-assessments/wj-v
                      - text: Learn More
                      - generic [ref=f4e75]: about cognitive access (opens in a new tab)
                  - generic [ref=f4e76]:
                    - text: "NONVERBAL ACCESS: NO"
                    - link "Learn More about nonverbal access (opens in a new tab)" [ref=f4e77] [cursor=pointer]:
                      - /url: https://info.riversideinsights.com/wj-v-nonverbal
                      - text: Learn More
                      - generic [ref=f4e78]: about nonverbal access (opens in a new tab)
              - generic [ref=f4e80]:
                - generic [ref=f4e81]: ACCOUNT HOLDER
                - generic [ref=f4e82]: Pinkie SubAut07Dec26163958zfu
                - generic [ref=f4e83]: sunil.adeptpros+SubAut07Dec26163958zfu@gmail.com
              - generic [ref=f4e85]:
                - generic [ref=f4e86]: ACTIVATION CONTACT
                - generic [ref=f4e87]: Pinkie SubAut07Dec26163958zfu
                - generic [ref=f4e88]: sunil.adeptpros+SubAut07Dec26163958zfu@gmail.com
                - button "More info" [ref=f4e89]
              - link "Terms and Conditions (opens in a new tab)" [ref=f4e92] [cursor=pointer]:
                - /url: https://info.riversideinsights.com/terms-of-use
                - text: Terms and Conditions
                - generic [ref=f4e93]: (opens in a new tab)
              - heading "Unlimited Subscription Usage" [level=1] [ref=f4e94]
              - generic [ref=f4e96]:
                - generic [ref=f4e97]: SUBTESTS USED
                - generic [ref=f4e98]: "0"
              - generic [ref=f4e100]:
                - generic [ref=f4e101]: TOTAL ACTIVE STAFF
                - generic [ref=f4e102]: "1"
              - generic [ref=f4e104]:
                - generic [ref=f4e105]: AUTO RENEWAL STATUS
                - generic [ref=f4e106]: "ON"
                - button "More info" [ref=f4e107]
      - contentinfo [ref=f4e108]:
        - generic [ref=f4e109]: Footer region,
        - link [ref=f4e110] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=f4e111]
        - generic [ref=f4e112]:
          - link [ref=f4e113] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=f4e114]
          - link [ref=f4e115] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=f4e116]
          - link [ref=f4e117] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=f4e118]
          - link [ref=f4e119] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=f4e120]
        - generic [ref=f4e121]:
          - button "Leave Feedback" [ref=f4e122] [cursor=pointer]
          - generic [aria-hidden] [ref=f4e123]: "|"
          - link "Terms of Use" [ref=f4e124] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=f4e125]: "|"
          - link "Privacy Policy" [ref=f4e126] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=f4e127]: Footer region end
```

# Test source

```ts
  764 |       }
  765 |     } catch (error) {
  766 |       console.warn('Error while dismissing 2FA popup: ', error);
  767 |     }
  768 |   }
  769 | 
  770 |   async acceptTermsDialogIfPresent() {
  771 |     try {
  772 |       const updateTermsPopup = await this.page.getByRole('dialog').first().isVisible();
  773 |       if (updateTermsPopup) {
  774 |         await this.page.getByRole('button', { name: 'I Accept' }).click();
  775 |       }
  776 |     } catch (error) {
  777 |       console.warn('Error while accepting user terms: ', error);
  778 |     }
  779 |   }
  780 | 
  781 |   async dismissPendoGuideIfPresent() {
  782 |     try {
  783 |       await this.pendoGuideCloseButton.waitFor({ state: 'visible', timeout: 3000 });
  784 |       await this.pendoGuideCloseButton.click();
  785 |     } catch {
  786 |       /* Pendo guide didn't appear in time — proceed */
  787 |     }
  788 |   }
  789 | 
  790 |   async clickWJVTileAndVerifyDashboard(expectedHeaderName: string) {
  791 |     await expect.soft(this.userNameDisplayHeader).toHaveText(expectedHeaderName);
  792 |     await this.productDisplayCardWJV.click();
  793 |     await this.dismissPendoGuideIfPresent();
  794 |     await expect(this.myTestAssignmentsText).toBeVisible();
  795 |   }
  796 | 
  797 |   async verifyGIATestSetAccess(cognitiveAccess: boolean) {
  798 |     await this.dismissPendoGuideIfPresent();
  799 |     await this.testSetButton.click();
  800 |     try {
  801 |       await this.page.waitForLoadState('load', { timeout: 30_000 });
  802 |     } catch {}
  803 |     if (cognitiveAccess) {
  804 |       await expect.soft(this.giaTestSetNameSpan).toBeVisible();
  805 |     } else {
  806 |       await expect.soft(this.giaTestSetNameSpan).not.toBeVisible();
  807 |     }
  808 |   }
  809 | 
  810 |   async verifyEntitlementApiAfterActivation(
  811 |     formData: SubscriptionActivationFormData,
  812 |     scenario: ActivationCode,
  813 |     actualStartDate: string,
  814 |     actualEndDate: string
  815 |   ) {
  816 |     const subApi = new subscriptionApi(this.page, toApiCreds(formData));
  817 |     const [summary, extras] = await subApi.getOrgSubscriptionDetails(formData.username);
  818 | 
  819 |     const expectedFullName = `${formData.firstName} ${formData.lastName}`;
  820 |     const expectedStart = actualStartDate;
  821 |     const expectedEnd = actualEndDate;
  822 | 
  823 |     // Hard assert: a payload for a different org makes every assertion below meaningless.
  824 |     expect(
  825 |       extras.accountHolderEmail,
  826 |       `API returned the org for '${extras.accountHolderName}' (${extras.accountHolderEmail}) but the ` +
  827 |         `test asked for '${expectedFullName}' (${formData.email}). The Automation endpoints resolve the ` +
  828 |         `org from the caller's token — check the credentials this call logged in with.`
  829 |     ).toBe(formData.email);
  830 | 
  831 |     expect.soft(summary.OrganizationId, 'OrganizationId should be returned').toBeGreaterThan(0);
  832 |     expect.soft(summary.SubscriptionType).toContain(scenario.subscriptionType);
  833 |     expect.soft(summary.CognitiveTesting).toBe(scenario.cognitiveAccess);
  834 |     expect.soft(extras.accountHolderName).toBe(expectedFullName);
  835 |     expect.soft(extras.accountHolderEmail).toBe(formData.email);
  836 |     expect.soft(extras.activationContactName).toBe(expectedFullName);
  837 |     expect.soft(extras.activationContactEmail).toBe(formData.email);
  838 |     expect.soft(extras.currentStartDate).toContain(mmddyyyyToIsoPrefix(expectedStart));
  839 |     expect.soft(extras.currentEndDate).toContain(mmddyyyyToIsoPrefix(expectedEnd));
  840 | 
  841 |     if (scenario.subtestCount !== undefined) {
  842 |       expect.soft(extras.remainingSubtests).toBe(scenario.subtestCount);
  843 |     }
  844 |   }
  845 | 
  846 |   async verifyRenewalApiState(owner: ApiOrgOwner, expectedRenewalEndMMDDYYYY: string, expectedSubtestCount?: number, checkHasRenewal = true) {
  847 |     const subApi = new subscriptionApi(this.page, toApiCreds(owner));
  848 |     const [summary, extras] = await subApi.getOrgSubscriptionDetails(owner.username);
  849 |     if (checkHasRenewal) {
  850 |       expect.soft(summary.HasRenewal, 'HasRenewal').toBe('true');
  851 |     }
  852 |     if (summary.SubscriptionTo) {
  853 |       expect.soft(isoToMMDDYYYY(summary.SubscriptionTo)).toBe(expectedRenewalEndMMDDYYYY);
  854 |     }
  855 |     if (expectedSubtestCount !== undefined && extras.remainingSubtests !== undefined) {
  856 |       expect.soft(extras.remainingSubtests, 'remainingSubtests').toBeGreaterThan(0);
  857 |       expect.soft(extras.remainingSubtests, 'remainingSubtests purchased count').toBe(expectedSubtestCount);
  858 |     }
  859 |     RawValueLogger.log('S32 API snapshot', { hasRenewal: summary.HasRenewal, renewalEndDate: summary.RenewalEndDate, remainingSubtests: extras.remainingSubtests });
  860 |   }
  861 | 
  862 |   async verifySubscriptionDetailsAfterRenewal(renewalEndMMDDYYYY: string, expectedRemainingSubtests?: number) {
  863 |     await this.openSubscriptionDetailsPage();
> 864 |     await this.subscriptionDetailsExpirationDateValue.waitFor({ state: 'visible', timeout: 15000 });
      |                                                       ^ TimeoutError: locator.waitFor: Timeout 15000ms exceeded.
  865 |     await expect.soft(this.subscriptionDetailsExpirationDateValue).toContainText(renewalEndMMDDYYYY);
  866 |     if (expectedRemainingSubtests !== undefined) {
  867 |       await expect.soft(this.subscriptionDetailsRemainingSubtestsValue).toHaveText(String(expectedRemainingSubtests));
  868 |     }
  869 |   }
  870 | 
  871 |   async openSubscriptionDetailsPage() {
  872 |     try {
  873 |       await this.page.waitForLoadState('load', { timeout: 30_000 });
  874 |     } catch {}
  875 |     await this.dismissPendoGuideIfPresent();
  876 |     await this.page.waitForTimeout(2000);
  877 |     await this.subscriptionDetailsButton.click();
  878 |   }
  879 | 
  880 |   async verifySubscriptionDetailsPage(
  881 |     formData: SubscriptionActivationFormData,
  882 |     scenario: ActivationCode,
  883 |     actualStartDate: string,
  884 |     actualEndDate: string
  885 |   ) {
  886 |     try {
  887 |       await this.page.waitForLoadState('load', { timeout: 30_000 });
  888 |     } catch {}
  889 |     await this.page.waitForTimeout(2000);
  890 | 
  891 |     const expectedStart = actualStartDate;
  892 |     const expectedEnd = actualEndDate;
  893 |     const expectedFullName = `${formData.firstName} ${formData.lastName}`;
  894 | 
  895 |     await expect.soft(this.subscriptionDetailsStartDateValue).toContainText(expectedStart);
  896 |     await expect.soft(this.subscriptionDetailsExpirationDateValue).toContainText(expectedEnd);
  897 |     await expect.soft(this.subscriptionDetailsAccountHolderNameValue).toContainText(expectedFullName);
  898 |     await expect.soft(this.subscriptionDetailsAccountHolderEmailValue).toContainText(formData.email);
  899 |     await expect.soft(this.subscriptionDetailsActivationContactNameValue).toContainText(expectedFullName);
  900 |     await expect.soft(this.subscriptionDetailsActivationContactEmailValue).toContainText(formData.email);
  901 | 
  902 |     await expect.soft(this.subscriptionDetailsSubscriptionUsageHeading).toContainText(scenario.subscriptionType);
  903 |     if (scenario.subtestCount !== undefined) {
  904 |       await expect.soft(this.subscriptionDetailsRemainingSubtestsValue).toHaveText(String(scenario.subtestCount));
  905 |     }
  906 |     await expect.soft(this.subscriptionDetailsSubtestsUsedValue).toHaveText('0');
  907 |     await expect.soft(this.subscriptionDetailsTotalActiveStaffValue).toHaveText('1');
  908 |     if (scenario.subtestCount === undefined) {
  909 |       await expect.soft(this.subscriptionDetailsAutoRenewalStatusValue).toContainText('ON');
  910 |     }
  911 |   }
  912 | 
  913 |   async getTotalActiveStaffCount(): Promise<number> {
  914 |     await this.subscriptionDetailsTotalActiveStaffValue.waitFor({ state: 'visible', timeout: 30_000 });
  915 |     const raw = (await this.subscriptionDetailsTotalActiveStaffValue.textContent()) ?? '';
  916 |     return Number(raw.trim());
  917 |   }
  918 | 
  919 |   async verifyTotalActiveStaff(expected: number, label: string) {
  920 |     const actual = await this.getTotalActiveStaffCount();
  921 |     RawValueLogger.log('TOTAL ACTIVE STAFF', { label, expected, actual });
  922 |     expect.soft(actual, `TOTAL ACTIVE STAFF ${label}`).toBe(expected);
  923 |   }
  924 | 
  925 |   async verifySubscriptionDetailsDates(expectedStartMMDDYYYY: string, expectedEndMMDDYYYY: string) {
  926 |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 30_000 });
  927 |     await expect.soft(this.subscriptionDetailsStartDateValue, 'START DATE').toContainText(expectedStartMMDDYYYY);
  928 |     await expect.soft(this.subscriptionDetailsExpirationDateValue, 'EXPIRATION DATE').toContainText(expectedEndMMDDYYYY);
  929 |   }
  930 | 
  931 |   // §3 — see subscriptionActivationPage.notes.md
  932 |   async reloadAndOpenSubscriptionDetails() {
  933 |     await this.page.reload({ waitUntil: 'load' });
  934 |     await this.openSubscriptionDetailsPage();
  935 |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 60_000 });
  936 |   }
  937 | 
  938 |   // §5 — see subscriptionActivationPage.notes.md
  939 |   async verifySubscriptionDatesNotResetToEpoch() {
  940 |     await this.subscriptionDetailsStartDateValue.waitFor({ state: 'visible', timeout: 30_000 });
  941 |     const start = ((await this.subscriptionDetailsStartDateValue.textContent()) ?? '').trim();
  942 |     const end = ((await this.subscriptionDetailsExpirationDateValue.textContent()) ?? '').trim();
  943 |     RawValueLogger.log('Subscription details dates', { start, end });
  944 |     expect.soft(start, 'START DATE not reset to the epoch').not.toContain('1970');
  945 |     expect.soft(end, 'EXPIRATION DATE not reset to the epoch').not.toContain('1970');
  946 |   }
  947 | 
  948 |   async logRemainingSubtestsState(): Promise<string> {
  949 |     const count = await this.subscriptionDetailsRemainingSubtestsValue.count();
  950 |     const value = count > 0 ? ((await this.subscriptionDetailsRemainingSubtestsValue.textContent()) ?? '').trim() : null;
  951 |     RawValueLogger.log('REMAINING SUBTESTS state', { rendered: count > 0, value });
  952 |     return value ?? '<row not rendered>';
  953 |   }
  954 | 
  955 |   async verifyRemainingSubtestsHidden() {
  956 |     await expect.soft(this.subscriptionDetailsRemainingSubtestsValue, 'REMAINING SUBTESTS hidden').toHaveCount(0);
  957 |   }
  958 | 
  959 |   async verifyRemainingSubtests(expected: string) {
  960 |     await this.subscriptionDetailsRemainingSubtestsValue.waitFor({ state: 'visible', timeout: 30_000 });
  961 |     const actual = (await this.subscriptionDetailsRemainingSubtestsValue.textContent()) ?? '';
  962 |     RawValueLogger.log('REMAINING SUBTESTS', { expected, actual });
  963 |     // §6 — see subscriptionActivationPage.notes.md
  964 |     expect.soft(actual.trim(), 'REMAINING SUBTESTS is not blank').not.toBe('');
```