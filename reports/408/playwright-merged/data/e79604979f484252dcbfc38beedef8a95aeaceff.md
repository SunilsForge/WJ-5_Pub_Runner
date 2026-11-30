# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional/subscriptions/SubscriptionActivationNewUser.spec.ts >> Subtest Medium - new user activation flow
- Location: src/tests/functional/subscriptions/SubscriptionActivationNewUser.spec.ts:13:3

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'START DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]')
Expected substring: "11/30/2026"
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "soft toContainText" locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'START DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]') with timeout 60000ms
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'START DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]')

```

```yaml
- banner "Clinical Products Header":
  - button "Skip to main Content"
  - link "Back to product selection":
    - /url: /products
  - text: Riverside Insights Logo
  - heading "Hello Teagan SubAut30Nov26192355p9s" [level=2]:
    - text: Hello
    - button "Teagan SubAut30Nov26192355p9s"
  - navigation:
    - button "Contact Us"
    - button "| WJ V Settings"
    - button "| Sign Out"
- navigation "Navigation toolbar":
  - menubar:
    - menuitem "Dashboard"
    - menuitem "Test Sets"
    - menuitem "Examinees"
    - menuitem "Staff"
    - menuitem "Reports":
      - text: Reports
      - menu
    - menuitem "Resources"
  - switch "Offline Mode": "OFF"
  - text: Offline Mode
- main:
  - heading "WJ V Settings" [level=1]:
    - img
    - text: WJ V Settings
  - navigation "Settings sections":
    - list:
      - listitem:
        - button "Subscription Management"
      - listitem:
        - button "Report Settings"
  - heading "Subscription Management" [level=1]
  - group "WJ V Subscription Period":
    - heading "WJ V Subscription Period" [level=2]
    - text: START DATE 11/30/2026 EXPIRATION DATE 11/29/2027
  - group "WJ V Nonverbal Subscription Period":
    - heading "WJ V Nonverbal Subscription Period" [level=2]
    - text: These additional tests require a separate subscription. Subscribe to grant access to your organization.
    - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - heading "Entitlement" [level=1]
  - group "Entitlement":
    - text: "COGNITIVE ACCESS: NO"
    - link "Learn More about cognitive access (opens in a new tab)":
      - /url: https://riversideinsights.com/clinical-assessments/wj-v
    - text: "NONVERBAL ACCESS: NO"
    - link "Learn More about nonverbal access (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - text: ACCOUNT HOLDER Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com ACTIVATION CONTACT Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com
  - button "More info"
  - link "Terms and Conditions (opens in a new tab)":
    - /url: https://info.riversideinsights.com/terms-of-use
  - heading "Subtest Subscription Usage" [level=1]
  - text: REMAINING SUBTESTS 100
  - button "More info"
  - text: SUBTESTS USED 0 TOTAL ACTIVE STAFF 1
- contentinfo:
  - text: Footer region,
  - link "Riverside Insights Website":
    - /url: https://www.riversideinsights.com
    - img "Riverside Insights Website"
  - link "Riverside Insights Facebook":
    - /url: https://www.facebook.com/RiversideInsights/
    - img "Riverside Insights Facebook"
  - link "Riverside Insights Twitter":
    - /url: https://twitter.com/1BillionLives
    - img "Riverside Insights Twitter"
  - link "Riverside Insights LinkedIn":
    - /url: https://www.linkedin.com/company/riverside-insights/
    - img "Riverside Insights LinkedIn"
  - link "Riverside Insights Instagram":
    - /url: https://www.instagram.com/riversideinsightsassessments/
    - img "Riverside Insights Instagram"
  - button "Leave Feedback"
  - link "Terms of Use":
    - /url: https://info.riversideinsights.com/terms-of-use
  - link "Privacy Policy":
    - /url: https://info.riversideinsights.com/privacy-assessment_policy
  - text: Footer region end
```

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'EXPIRATION DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]')
Expected substring: "11/29/2027"
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "soft toContainText" locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'EXPIRATION DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]') with timeout 60000ms
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'EXPIRATION DATE\']/following-sibling::div[contains(@class,\'sd-value\')][1]')

```

```yaml
- banner "Clinical Products Header":
  - button "Skip to main Content"
  - link "Back to product selection":
    - /url: /products
  - text: Riverside Insights Logo
  - heading "Hello Teagan SubAut30Nov26192355p9s" [level=2]:
    - text: Hello
    - button "Teagan SubAut30Nov26192355p9s"
  - navigation:
    - button "Contact Us"
    - button "| WJ V Settings"
    - button "| Sign Out"
- navigation "Navigation toolbar":
  - menubar:
    - menuitem "Dashboard"
    - menuitem "Test Sets"
    - menuitem "Examinees"
    - menuitem "Staff"
    - menuitem "Reports":
      - text: Reports
      - menu
    - menuitem "Resources"
  - switch "Offline Mode": "OFF"
  - text: Offline Mode
- main:
  - heading "WJ V Settings" [level=1]:
    - img
    - text: WJ V Settings
  - navigation "Settings sections":
    - list:
      - listitem:
        - button "Subscription Management"
      - listitem:
        - button "Report Settings"
  - heading "Subscription Management" [level=1]
  - group "WJ V Subscription Period":
    - heading "WJ V Subscription Period" [level=2]
    - text: START DATE 11/30/2026 EXPIRATION DATE 11/29/2027
  - group "WJ V Nonverbal Subscription Period":
    - heading "WJ V Nonverbal Subscription Period" [level=2]
    - text: These additional tests require a separate subscription. Subscribe to grant access to your organization.
    - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - heading "Entitlement" [level=1]
  - group "Entitlement":
    - text: "COGNITIVE ACCESS: NO"
    - link "Learn More about cognitive access (opens in a new tab)":
      - /url: https://riversideinsights.com/clinical-assessments/wj-v
    - text: "NONVERBAL ACCESS: NO"
    - link "Learn More about nonverbal access (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - text: ACCOUNT HOLDER Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com ACTIVATION CONTACT Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com
  - button "More info"
  - link "Terms and Conditions (opens in a new tab)":
    - /url: https://info.riversideinsights.com/terms-of-use
  - heading "Subtest Subscription Usage" [level=1]
  - text: REMAINING SUBTESTS 100
  - button "More info"
  - text: SUBTESTS USED 0 TOTAL ACTIVE STAFF 1
- contentinfo:
  - text: Footer region,
  - link "Riverside Insights Website":
    - /url: https://www.riversideinsights.com
    - img "Riverside Insights Website"
  - link "Riverside Insights Facebook":
    - /url: https://www.facebook.com/RiversideInsights/
    - img "Riverside Insights Facebook"
  - link "Riverside Insights Twitter":
    - /url: https://twitter.com/1BillionLives
    - img "Riverside Insights Twitter"
  - link "Riverside Insights LinkedIn":
    - /url: https://www.linkedin.com/company/riverside-insights/
    - img "Riverside Insights LinkedIn"
  - link "Riverside Insights Instagram":
    - /url: https://www.instagram.com/riversideinsightsassessments/
    - img "Riverside Insights Instagram"
  - button "Leave Feedback"
  - link "Terms of Use":
    - /url: https://info.riversideinsights.com/terms-of-use
  - link "Privacy Policy":
    - /url: https://info.riversideinsights.com/privacy-assessment_policy
  - text: Footer region end
```

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'ACCOUNT HOLDER\']/following-sibling::div[contains(@class,\'sd-value\')][1]')
Expected substring: "Teagan SubAut30Nov26192355p9s"
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "soft toContainText" locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'ACCOUNT HOLDER\']/following-sibling::div[contains(@class,\'sd-value\')][1]') with timeout 60000ms
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[@class=\'sd-label\'][normalize-space()=\'ACCOUNT HOLDER\']/following-sibling::div[contains(@class,\'sd-value\')][1]')

```

```yaml
- banner "Clinical Products Header":
  - button "Skip to main Content"
  - link "Back to product selection":
    - /url: /products
  - text: Riverside Insights Logo
  - heading "Hello Teagan SubAut30Nov26192355p9s" [level=2]:
    - text: Hello
    - button "Teagan SubAut30Nov26192355p9s"
  - navigation:
    - button "Contact Us"
    - button "| WJ V Settings"
    - button "| Sign Out"
- navigation "Navigation toolbar":
  - menubar:
    - menuitem "Dashboard"
    - menuitem "Test Sets"
    - menuitem "Examinees"
    - menuitem "Staff"
    - menuitem "Reports":
      - text: Reports
      - menu
    - menuitem "Resources"
  - switch "Offline Mode": "OFF"
  - text: Offline Mode
- main:
  - heading "WJ V Settings" [level=1]:
    - img
    - text: WJ V Settings
  - navigation "Settings sections":
    - list:
      - listitem:
        - button "Subscription Management"
      - listitem:
        - button "Report Settings"
  - heading "Subscription Management" [level=1]
  - group "WJ V Subscription Period":
    - heading "WJ V Subscription Period" [level=2]
    - text: START DATE 11/30/2026 EXPIRATION DATE 11/29/2027
  - group "WJ V Nonverbal Subscription Period":
    - heading "WJ V Nonverbal Subscription Period" [level=2]
    - text: These additional tests require a separate subscription. Subscribe to grant access to your organization.
    - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - heading "Entitlement" [level=1]
  - group "Entitlement":
    - text: "COGNITIVE ACCESS: NO"
    - link "Learn More about cognitive access (opens in a new tab)":
      - /url: https://riversideinsights.com/clinical-assessments/wj-v
    - text: "NONVERBAL ACCESS: NO"
    - link "Learn More about nonverbal access (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - text: ACCOUNT HOLDER Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com ACTIVATION CONTACT Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com
  - button "More info"
  - link "Terms and Conditions (opens in a new tab)":
    - /url: https://info.riversideinsights.com/terms-of-use
  - heading "Subtest Subscription Usage" [level=1]
  - text: REMAINING SUBTESTS 100
  - button "More info"
  - text: SUBTESTS USED 0 TOTAL ACTIVE STAFF 1
- contentinfo:
  - text: Footer region,
  - link "Riverside Insights Website":
    - /url: https://www.riversideinsights.com
    - img "Riverside Insights Website"
  - link "Riverside Insights Facebook":
    - /url: https://www.facebook.com/RiversideInsights/
    - img "Riverside Insights Facebook"
  - link "Riverside Insights Twitter":
    - /url: https://twitter.com/1BillionLives
    - img "Riverside Insights Twitter"
  - link "Riverside Insights LinkedIn":
    - /url: https://www.linkedin.com/company/riverside-insights/
    - img "Riverside Insights LinkedIn"
  - link "Riverside Insights Instagram":
    - /url: https://www.instagram.com/riversideinsightsassessments/
    - img "Riverside Insights Instagram"
  - button "Leave Feedback"
  - link "Terms of Use":
    - /url: https://info.riversideinsights.com/terms-of-use
  - link "Privacy Policy":
    - /url: https://info.riversideinsights.com/privacy-assessment_policy
  - text: Footer region end
```

```
Test timeout of 300000ms exceeded.
```

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('//div[contains(@class,\'subscription-details-container\')]//div[contains(@class,\'sd-row-cell\')][.//div[normalize-space()=\'ACCOUNT HOLDER\']]//div[contains(@class,\'sd-value2\')]')
Expected substring: "sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com"
Error: element(s) not found

Call log:
  - Expect "soft toContainText" locator('//div[contains(@class,\'subscription-details-container\')]//div[contains(@class,\'sd-row-cell\')][.//div[normalize-space()=\'ACCOUNT HOLDER\']]//div[contains(@class,\'sd-value2\')]') with timeout 60000ms
  - waiting for locator('//div[contains(@class,\'subscription-details-container\')]//div[contains(@class,\'sd-row-cell\')][.//div[normalize-space()=\'ACCOUNT HOLDER\']]//div[contains(@class,\'sd-value2\')]')
  - Target page, context or browser has been closed

```

```yaml
- banner "Clinical Products Header":
  - button "Skip to main Content"
  - link "Back to product selection":
    - /url: /products
  - text: Riverside Insights Logo
  - heading "Hello Teagan SubAut30Nov26192355p9s" [level=2]:
    - text: Hello
    - button "Teagan SubAut30Nov26192355p9s"
  - navigation:
    - button "Contact Us"
    - button "| WJ V Settings"
    - button "| Sign Out"
- navigation "Navigation toolbar":
  - menubar:
    - menuitem "Dashboard"
    - menuitem "Test Sets"
    - menuitem "Examinees"
    - menuitem "Staff"
    - menuitem "Reports":
      - text: Reports
      - menu
    - menuitem "Resources"
  - switch "Offline Mode": "OFF"
  - text: Offline Mode
- main:
  - heading "WJ V Settings" [level=1]:
    - img
    - text: WJ V Settings
  - navigation "Settings sections":
    - list:
      - listitem:
        - button "Subscription Management"
      - listitem:
        - button "Report Settings"
  - heading "Subscription Management" [level=1]
  - group "WJ V Subscription Period":
    - heading "WJ V Subscription Period" [level=2]
    - text: START DATE 11/30/2026 EXPIRATION DATE 11/29/2027
  - group "WJ V Nonverbal Subscription Period":
    - heading "WJ V Nonverbal Subscription Period" [level=2]
    - text: These additional tests require a separate subscription. Subscribe to grant access to your organization.
    - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - heading "Entitlement" [level=1]
  - group "Entitlement":
    - text: "COGNITIVE ACCESS: NO"
    - link "Learn More about cognitive access (opens in a new tab)":
      - /url: https://riversideinsights.com/clinical-assessments/wj-v
    - text: "NONVERBAL ACCESS: NO"
    - link "Learn More about nonverbal access (opens in a new tab)":
      - /url: https://info.riversideinsights.com/wj-v-nonverbal
  - text: ACCOUNT HOLDER Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com ACTIVATION CONTACT Teagan SubAut30Nov26192355p9s sunil.adeptpros+SubAut30Nov26192355p9s@gmail.com
  - button "More info"
  - link "Terms and Conditions (opens in a new tab)":
    - /url: https://info.riversideinsights.com/terms-of-use
  - heading "Subtest Subscription Usage" [level=1]
  - text: REMAINING SUBTESTS 100
  - button "More info"
  - text: SUBTESTS USED 0 TOTAL ACTIVE STAFF 1
- contentinfo:
  - text: Footer region,
  - link "Riverside Insights Website":
    - /url: https://www.riversideinsights.com
    - img "Riverside Insights Website"
  - link "Riverside Insights Facebook":
    - /url: https://www.facebook.com/RiversideInsights/
    - img "Riverside Insights Facebook"
  - link "Riverside Insights Twitter":
    - /url: https://twitter.com/1BillionLives
    - img "Riverside Insights Twitter"
  - link "Riverside Insights LinkedIn":
    - /url: https://www.linkedin.com/company/riverside-insights/
    - img "Riverside Insights LinkedIn"
  - link "Riverside Insights Instagram":
    - /url: https://www.instagram.com/riversideinsightsassessments/
    - img "Riverside Insights Instagram"
  - button "Leave Feedback"
  - link "Terms of Use":
    - /url: https://info.riversideinsights.com/terms-of-use
  - link "Privacy Policy":
    - /url: https://info.riversideinsights.com/privacy-assessment_policy
  - text: Footer region end
```

# Test source

```ts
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
  864 |     await this.subscriptionDetailsExpirationDateValue.waitFor({ state: 'visible', timeout: 15000 });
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
> 898 |     await expect.soft(this.subscriptionDetailsAccountHolderEmailValue).toContainText(formData.email);
      |                                                                        ^ Error: expect(locator).toContainText(expected) failed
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
  965 |     expect.soft(actual.trim(), 'REMAINING SUBTESTS').toBe(expected);
  966 |   }
  967 | 
  968 |   private tooltipIconForField(label: string) {
  969 |     return this.page.locator(
  970 |       `//div[contains(@class,'subscription-details-container')]` +
  971 |         `//div[contains(@class,'sd-row-cell')][.//div[normalize-space()='${label}']]` +
  972 |         `//button[contains(@class,'Tooltip_mcs_icon')]`
  973 |     );
  974 |   }
  975 | 
  976 |   // §7 — see subscriptionActivationPage.notes.md
  977 |   async verifyFieldTooltip(label: string, expectedCopy: string) {
  978 |     const icon = this.tooltipIconForField(label);
  979 |     await expect.soft(icon, `${label} tooltip icon`).toBeVisible();
  980 |     await icon.hover();
  981 | 
  982 |     const tooltip = icon.locator("div[data-info='true']");
  983 |     await expect.soft(tooltip, `${label} tooltip is shown on hover`).toBeVisible();
  984 |     await expect.soft(tooltip, `${label} tooltip copy`).toHaveText(expectedCopy);
  985 |   }
  986 | 
  987 |   // §4 — see subscriptionActivationPage.notes.md
  988 |   async verifyRolloverTooltip() {
  989 |     const icon = this.subscriptionDetailsRolloverTooltipIcon;
  990 |     await expect.soft(icon, 'rollover tooltip icon').toBeVisible();
  991 |     await icon.hover();
  992 | 
  993 |     const tooltip = icon.locator("div[data-info='true']");
  994 |     await expect.soft(tooltip, 'rollover tooltip is shown on hover').toBeVisible();
  995 |     const copy = ((await tooltip.textContent()) ?? '').trim();
  996 |     const label = ((await this.subscriptionDetailsRolloverLabel.textContent()) ?? '').trim();
  997 |     RawValueLogger.log('SDT-027/043 rollover tooltip', { label, copy });
  998 | 
```