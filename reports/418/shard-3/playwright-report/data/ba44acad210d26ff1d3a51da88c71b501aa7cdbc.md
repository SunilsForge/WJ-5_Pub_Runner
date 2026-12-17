# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: derived_scores(compounds & clusters)/GIA_cluster_pub.spec.ts >>  GIA cluster Derived Export Automation  >> For NUMPAT - Age - All correct scenario,OVSYN - Age - All incorrect scenario,OVANT - Age - All incorrect scenario,MATRCZ - Age - All incorrect scenario,SPAREL - Age - All incorrect scenario,STYREC - Age - All correct scenario,SEMRET - Age - All correct scenario,VRBATN - Age - All incorrect scenario,VRBANL - Age - All incorrect scenario Complete The GIA cluster & generate report
- Location: src/tests/derived_scores(compounds & clusters)/GIA_cluster_pub.spec.ts:28:5

# Error details

```
Error: No report row named "Derived_Score_AutoFilter_Template_N25293A13791" appeared in the report library.

expect(locator).toBeVisible() failed

Locator: locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Derived_Score_AutoFilter_Template_N25293A13791"])').first()
Expected: visible
Timeout: 180000ms
Error: element(s) not found

Call log:
  - No report row named "Derived_Score_AutoFilter_Template_N25293A13791" appeared in the report library. locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Derived_Score_AutoFilter_Template_N25293A13791"])').first() with timeout 180000ms
  - waiting for locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Derived_Score_AutoFilter_Template_N25293A13791"])').first()

```

```yaml
- banner "Clinical Products Header":
  - button "Skip to main Content"
  - link "Back to product selection":
    - /url: /products
  - text: Riverside Insights Logo
  - heading "Hello S04PwAut25AH ln" [level=2]:
    - text: Hello
    - button "S04PwAut25AH ln"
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
  - heading "REPORT CENTER" [level=1]
  - navigation:
    - tablist:
      - tab "Report Library" [selected]
      - button "Zoom In":
        - img "Zoom Page In Icon"
  - grid:
    - text: Report Name Status Date Created Actions
    - rowgroup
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
  1   | import { expect, Download, Page } from '@playwright/test';
  2   | 
  3   | export const REPORT_ROW_TIMEOUT_IN_MS = 3 * 60 * 1000;
  4   | 
  5   | export const REPORT_COMPLETED_TIMEOUT_IN_MS = 2 * 60 * 1000;
  6   | 
  7   | export const DOWNLOAD_ENABLED_TIMEOUT_IN_MS = 60 * 1000;
  8   | 
  9   | export const DOWNLOAD_CLICK_WAITS_IN_MS = [90 * 1000, 3 * 60 * 1000];
  10  | 
  11  | export async function downloadReportFromLibrary(page: Page, expectedReportName: string): Promise<Download> {
  12  |   const rowByNameLocator = page.locator(
  13  |     `div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name ${expectedReportName}"])`
  14  |   );
  15  | 
  16  |   const completedRowLocator = rowByNameLocator
  17  |     .filter({
  18  |       has: page.locator('div.detail-cell-container[aria-label="Status Completed"]'),
  19  |     })
  20  |     .first();
  21  | 
  22  |   console.log(`Looking for report row with name: ${expectedReportName}`);
  23  |   await expect(
  24  |     rowByNameLocator.first(),
  25  |     `No report row named "${expectedReportName}" appeared in the report library.`
> 26  |   ).toBeVisible({ timeout: REPORT_ROW_TIMEOUT_IN_MS });
      |     ^ Error: No report row named "Derived_Score_AutoFilter_Template_N25293A13791" appeared in the report library.
  27  | 
  28  |   let reportRowLocator = completedRowLocator;
  29  |   try {
  30  |     await completedRowLocator.waitFor({
  31  |       state: 'visible',
  32  |       timeout: REPORT_COMPLETED_TIMEOUT_IN_MS,
  33  |     });
  34  |   } catch {
  35  |     console.warn(
  36  |       `Row for ${expectedReportName} never reached "Status Completed"; proceeding with the ` +
  37  |       `newest matching row. Check the Status cell's aria-label if this recurs.`
  38  |     );
  39  |     reportRowLocator = rowByNameLocator.first();
  40  |   }
  41  | 
  42  |   const downloadButtonLocator = reportRowLocator.locator('button[aria-label="Download/Print"]');
  43  |   await expect(downloadButtonLocator, `Download/Print for "${expectedReportName}" never became clickable.`).toBeEnabled(
  44  |     { timeout: DOWNLOAD_ENABLED_TIMEOUT_IN_MS }
  45  |   );
  46  | 
  47  |   let firstDownload: Download | undefined;
  48  |   const duplicateDownloads: Download[] = [];
  49  |   let markDownloadSeen: () => void = () => { };
  50  |   const downloadSeen = new Promise<void>(resolve => {
  51  |     markDownloadSeen = resolve;
  52  |   });
  53  |   const onDownload = (theDownload: Download) => {
  54  |     if (firstDownload) {
  55  |       duplicateDownloads.push(theDownload);
  56  |       return;
  57  |     }
  58  |     firstDownload = theDownload;
  59  |     markDownloadSeen();
  60  |   };
  61  | 
  62  |   const browserContext = page.context();
  63  |   const downloadHandlers = new Map<Page, (theDownload: Download) => void>();
  64  | 
  65  |   const watchPageForDownloads = (thePage: Page) => {
  66  |     if (downloadHandlers.has(thePage)) {
  67  |       return;
  68  |     }
  69  |     const handler = (theDownload: Download) => {
  70  |       console.log(`Download event on ${thePage.url()} - suggestedFilename="${theDownload.suggestedFilename()}"`);
  71  |       onDownload(theDownload);
  72  |     };
  73  |     downloadHandlers.set(thePage, handler);
  74  |     thePage.on('download', handler);
  75  |   };
  76  | 
  77  |   const onNewPage = (thePage: Page) => {
  78  |     console.log(`A new tab opened while downloading: ${thePage.url()}`);
  79  |     watchPageForDownloads(thePage);
  80  |   };
  81  | 
  82  |   browserContext.pages().forEach(watchPageForDownloads);
  83  |   browserContext.on('page', onNewPage);
  84  | 
  85  |   const waitForDownload = async (ms: number): Promise<Download | undefined> => {
  86  |     let timer: NodeJS.Timeout | undefined;
  87  |     const elapsed = new Promise<void>(resolve => {
  88  |       timer = setTimeout(resolve, ms);
  89  |     });
  90  |     try {
  91  |       await Promise.race([downloadSeen, elapsed]);
  92  |     } finally {
  93  |       clearTimeout(timer);
  94  |     }
  95  |     return firstDownload;
  96  |   };
  97  | 
  98  |   let download: Download | undefined;
  99  |   const totalClicks = DOWNLOAD_CLICK_WAITS_IN_MS.length;
  100 | 
  101 |   try {
  102 |     for (let i = 0; i < totalClicks && !download; i++) {
  103 |       const waitInMs = DOWNLOAD_CLICK_WAITS_IN_MS[i];
  104 |       console.log(
  105 |         `Download/Print click ${i + 1} of ${totalClicks} for ${expectedReportName}; waiting ${waitInMs / 1000
  106 |         }s for the file.`
  107 |       );
  108 | 
  109 |       await expect(downloadButtonLocator).toBeEnabled({
  110 |         timeout: DOWNLOAD_ENABLED_TIMEOUT_IN_MS,
  111 |       });
  112 |       await downloadButtonLocator.click();
  113 | 
  114 |       download = await waitForDownload(waitInMs);
  115 | 
  116 |       if (!download) {
  117 |         console.warn(
  118 |           `No download after ${waitInMs / 1000}s for ${expectedReportName}.${i < totalClicks - 1 ? ' Re-clicking the same row.' : ''
  119 |           }`
  120 |         );
  121 |       }
  122 |     }
  123 |   } finally {
  124 |     browserContext.off('page', onNewPage);
  125 |     downloadHandlers.forEach((handler, thePage) => thePage.off('download', handler));
  126 |     if (duplicateDownloads.length > 0) {
```