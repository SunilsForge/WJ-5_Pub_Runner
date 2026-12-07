# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional/subscriptions/SubscriptionActivationSubsequentPurchaseAC3.spec.ts >> AC3 Happy path - Subtest user (rollover window, ≤4 months remaining) redeems Subtest Medium code - subtests go to rollover pool
- Location: src/tests/functional/subscriptions/SubscriptionActivationSubsequentPurchaseAC3.spec.ts:25:1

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
      - generic [ref=f5e1]:
        - banner "Clinical Products Header" [ref=f5e2]:
          - generic [ref=f5e3]:
            - button "Skip to main Content" [ref=f5e4]
            - link "Back to product selection" [ref=f5e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=f5e6]: Riverside Insights Logo
            - generic [ref=f5e7]:
              - heading "Hello Nayeli SubAut07Dec26163758m9i" [level=2] [ref=f5e8]:
                - generic [ref=f5e9]: Hello
                - button "Nayeli SubAut07Dec26163758m9i" [ref=f5e10] [cursor=pointer]
              - navigation [ref=f5e13]:
                - button "Contact Us" [ref=f5e14] [cursor=pointer]
                - button "| WJ V Settings" [active] [ref=f5e15] [cursor=pointer]
                - button "| Sign Out" [ref=f5e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=f5e17]:
          - menubar [ref=f5e19]:
            - menuitem "Dashboard" [ref=f5e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=f5e23] [cursor=pointer]
            - menuitem "Examinees" [ref=f5e25] [cursor=pointer]
            - menuitem "Staff" [ref=f5e27] [cursor=pointer]
            - menuitem "Reports" [ref=f5e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=f5e33] [cursor=pointer]
          - generic [ref=f5e34]:
            - switch "Offline Mode" [ref=f5e35] [cursor=pointer]: "OFF"
            - generic [ref=f5e36]: Offline Mode
        - main [ref=f5e37]:
          - generic [ref=f5e39]:
            - generic [ref=f5e40]:
              - heading "WJ V Settings" [level=1] [ref=f5e41]
              - navigation "Settings sections" [ref=f5e45]:
                - list [ref=f5e46]:
                  - listitem [ref=f5e47]:
                    - button "Subscription Management" [ref=f5e48] [cursor=pointer]
                  - listitem [ref=f5e49]:
                    - button "Report Settings" [ref=f5e50] [cursor=pointer]
            - generic [ref=f5e52]:
              - heading "Subscription Management" [level=1] [ref=f5e53]
              - generic [ref=f5e54]:
                - group "WJ V Subscription Period" [ref=f5e55]:
                  - heading "WJ V Subscription Period" [level=2] [ref=f5e56]
                  - generic [ref=f5e57]:
                    - generic [ref=f5e58]:
                      - generic [ref=f5e59]: START DATE
                      - generic [ref=f5e60]: 02/06/2026
                    - generic [aria-hidden] [ref=f5e61]: –
                    - generic [ref=f5e62]:
                      - generic [ref=f5e63]: EXPIRATION DATE
                      - generic [ref=f5e64]: 02/05/2028
                - group "WJ V Nonverbal Subscription Period" [ref=f5e65]:
                  - heading "WJ V Nonverbal Subscription Period" [level=2] [ref=f5e66]
                  - generic [ref=f5e67]: These additional tests require a separate subscription. Subscribe to grant access to your organization.
                  - link "Learn More about the WJ V Nonverbal subscription (opens in a new tab)" [ref=f5e68] [cursor=pointer]:
                    - /url: https://info.riversideinsights.com/wj-v-nonverbal
                    - text: Learn More
                    - generic [ref=f5e69]: about the WJ V Nonverbal subscription (opens in a new tab)
              - heading "Entitlement" [level=1] [ref=f5e70]
              - group "Entitlement" [ref=f5e71]:
                - generic [ref=f5e72]:
                  - generic [ref=f5e73]:
                    - text: "COGNITIVE ACCESS: NO"
                    - link "Learn More about cognitive access (opens in a new tab)" [ref=f5e74] [cursor=pointer]:
                      - /url: https://riversideinsights.com/clinical-assessments/wj-v
                      - text: Learn More
                      - generic [ref=f5e75]: about cognitive access (opens in a new tab)
                  - generic [ref=f5e76]:
                    - text: "NONVERBAL ACCESS: NO"
                    - link "Learn More about nonverbal access (opens in a new tab)" [ref=f5e77] [cursor=pointer]:
                      - /url: https://info.riversideinsights.com/wj-v-nonverbal
                      - text: Learn More
                      - generic [ref=f5e78]: about nonverbal access (opens in a new tab)
              - generic [ref=f5e80]:
                - generic [ref=f5e81]: ACCOUNT HOLDER
                - generic [ref=f5e82]: Nayeli SubAut07Dec26163758m9i
                - generic [ref=f5e83]: sunil.adeptpros+SubAut07Dec26163758m9i@gmail.com
              - generic [ref=f5e85]:
                - generic [ref=f5e86]: ACTIVATION CONTACT
                - generic [ref=f5e87]: Nayeli SubAut07Dec26163758m9i
                - generic [ref=f5e88]: sunil.adeptpros+SubAut07Dec26163758m9i@gmail.com
                - button "More info" [ref=f5e89]
              - link "Terms and Conditions (opens in a new tab)" [ref=f5e92] [cursor=pointer]:
                - /url: https://info.riversideinsights.com/terms-of-use
                - text: Terms and Conditions
                - generic [ref=f5e93]: (opens in a new tab)
              - heading "Subtest Subscription Usage" [level=1] [ref=f5e94]
              - generic [ref=f5e95]:
                - generic [ref=f5e96]:
                  - generic [ref=f5e97]: REMAINING SUBTESTS
                  - generic [ref=f5e98]: "200"
                  - button "More info" [ref=f5e99]
                - generic [ref=f5e100]:
                  - generic [ref=f5e101]: SUBTESTS USED
                  - generic [ref=f5e102]: "0"
              - generic [ref=f5e104]:
                - generic [ref=f5e105]: CURRENT SUBTEST ROLLOVER (EXPIRES 02/05/2027)
                - generic [ref=f5e106]: "100"
                - button "More info" [ref=f5e107]
              - generic [ref=f5e109]:
                - generic [ref=f5e110]: TOTAL ACTIVE STAFF
                - generic [ref=f5e111]: "1"
      - contentinfo [ref=f5e112]:
        - generic [ref=f5e113]: Footer region,
        - link [ref=f5e114] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=f5e115]
        - generic [ref=f5e116]:
          - link [ref=f5e117] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=f5e118]
          - link [ref=f5e119] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=f5e120]
          - link [ref=f5e121] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=f5e122]
          - link [ref=f5e123] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=f5e124]
        - generic [ref=f5e125]:
          - button "Leave Feedback" [ref=f5e126] [cursor=pointer]
          - generic [aria-hidden] [ref=f5e127]: "|"
          - link "Terms of Use" [ref=f5e128] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=f5e129]: "|"
          - link "Privacy Policy" [ref=f5e130] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=f5e131]: Footer region end
```

# Test source

```ts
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
  1061 |   }
  1062 | 
  1063 |   async createFreshOrg(
  1064 |     seedScenario: ActivationCode,
  1065 |     formData: SubscriptionActivationFormData,
  1066 |     signOutAfter = true
  1067 |   ): Promise<void> {
  1068 |     await this.resetActivationStateAndLand(seedScenario);
  1069 |     await this.selectCreateLoginAndProceed();
  1070 |     await this.fillContactInfo(formData);
  1071 |     await this.fillUsernameAndPassword(formData);
  1072 |     await this.fillLocationAndSubmit(formData);
  1073 |     await this.confirmActivation();
  1074 |     await this.dismiss2FAPopupIfPresent();
  1075 |     await this.acceptTermsDialogIfPresent();
  1076 |     if (!signOutAfter) {
  1077 |       return;
  1078 |     }
  1079 |     await this.signOutFromHeader();
  1080 |   }
  1081 | 
  1082 |   async verifyAddOnConfirmDetails(
  1083 |     orgName: string,
  1084 |     currentStartMMDDYYYY: string,
  1085 |     currentEndMMDDYYYY: string,
  1086 |     subtestCount: number
  1087 |   ) {
  1088 |     await expect.soft(this.confirmActivationHeading).toBeVisible();
  1089 |     await expect.soft(this.confirmSubscriptionValueText).toContainText('Subtest Subscription');
  1090 |     await expect.soft(this.confirmLocationNameValueText).toContainText(orgName);
  1091 |     await expect.soft(this.confirmLocationNameValueText).toContainText(`${subtestCount} Subtests`);
  1092 |     await expect.soft(this.confirmSubtestDescriptionNote).toBeVisible();
  1093 |     await expect.soft(this.confirmStartDateInput).toHaveValue(currentStartMMDDYYYY);
  1094 |     await expect.soft(this.confirmStartDateInput).toBeDisabled();
  1095 |     await expect.soft(this.confirmEndDateInput).toHaveValue(currentEndMMDDYYYY);
  1096 |     await expect.soft(this.confirmEndDateInput).toBeDisabled();
  1097 |   }
  1098 | 
  1099 |   async verifySubtestPoolApiState(
  1100 |     owner: ApiOrgOwner,
  1101 |     expectedRemaining: number,
  1102 |     expectedRollover?: number
  1103 |   ) {
  1104 |     const subApi = new subscriptionApi(this.page, toApiCreds(owner));
  1105 |     const [, extras] = await subApi.getOrgSubscriptionDetails(owner.username);
  1106 |     RawValueLogger.log('Subtest pool API state', {
  1107 |       remainingSubtests: extras.remainingSubtests,
  1108 |       subtestsRollover: extras.subtestsRollover,
  1109 |       rolloverStartDate: extras.rolloverStartDate,
  1110 |       rolloverEndDate: extras.rolloverEndDate,
  1111 |     });
  1112 |     expect.soft(extras.remainingSubtests, 'remainingSubtests').toBe(expectedRemaining);
  1113 |     if (expectedRollover !== undefined) {
  1114 |       expect.soft(extras.subtestsRollover, 'subtestsRollover').toBe(expectedRollover);
  1115 |     }
  1116 |   }
  1117 | 
  1118 |   async verifyAbandonedCodeIsAvailable(scenario: ActivationCode) {
  1119 |     await this.gotoActivationUrl(scenario.activationCode);
  1120 |     await this.whiteLoadingIcon.waitFor({ state: 'hidden', timeout: 90000 });
  1121 |     await expect.soft(this.iNeedToCreateALoginSpan).toBeVisible();
  1122 |   }
  1123 | 
  1124 |   async verifyRolloverSubscriptionDetailsPage(
  1125 |     expirationDateMMDDYYYY: string,
  1126 |     expectedRemainingSubtests: number,
  1127 |     rolloverCount: number,
  1128 |     rolloverExpiryMMDDYYYY: string
  1129 |   ) {
  1130 |     await this.openSubscriptionDetailsPage();
> 1131 |     await this.subscriptionDetailsExpirationDateValue.waitFor({ state: 'visible', timeout: 15000 });
       |                                                       ^ TimeoutError: locator.waitFor: Timeout 15000ms exceeded.
  1132 |     await expect.soft(this.subscriptionDetailsExpirationDateValue).toContainText(expirationDateMMDDYYYY);
  1133 |     await expect.soft(this.subscriptionDetailsRemainingSubtestsValue).toHaveText(String(expectedRemainingSubtests));
  1134 |     await expect.soft(this.subscriptionDetailsRolloverCountValue).toHaveText(String(rolloverCount));
  1135 |     await expect.soft(this.subscriptionDetailsRolloverLabel).toContainText(rolloverExpiryMMDDYYYY);
  1136 |   }
  1137 | 
  1138 | }
  1139 | 
```