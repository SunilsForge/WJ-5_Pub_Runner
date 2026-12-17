# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: test_dataExport/MTHFLU_Pub.spec.ts >> MTHFLU.W5PA Test Data Export Automation  >> For Ages 4 to 6 - Test Items Score Entry With All Maximum Score Conduct test and validate report
- Location: src/tests/test_dataExport/MTHFLU_Pub.spec.ts:16:5

# Error details

```
Error: Download/Print for "Test_DataExport_AutoFilter_Template_N75605A58386" never became clickable.

expect(locator).toBeEnabled() failed

Locator:  locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Test_DataExport_AutoFilter_Template_N75605A58386"])').first().locator('button[aria-label="Download/Print"]')
Expected: enabled
Received: disabled
Timeout:  60000ms

Call log:
  - Download/Print for "Test_DataExport_AutoFilter_Template_N75605A58386" never became clickable. locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Test_DataExport_AutoFilter_Template_N75605A58386"])').first().locator('button[aria-label="Download/Print"]') with timeout 60000ms
  - waiting for locator('div.defaultRow[role="row"]:has(div.detail-cell-container[aria-label="Report Name Test_DataExport_AutoFilter_Template_N75605A58386"])').first().locator('button[aria-label="Download/Print"]')
    123 × locator resolved to <button disabled tabindex="0" role="gridcell" aria-label="Download/Print" class="link-button detail-cell-link"> Download/Print </button>
        - unexpected value "disabled"

```

```yaml
- gridcell "Download/Print" [disabled]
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
  26  |   ).toBeVisible({ timeout: REPORT_ROW_TIMEOUT_IN_MS });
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
> 43  |   await expect(downloadButtonLocator, `Download/Print for "${expectedReportName}" never became clickable.`).toBeEnabled(
      |                                                                                                             ^ Error: Download/Print for "Test_DataExport_AutoFilter_Template_N75605A58386" never became clickable.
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
  127 |       console.log(`Discarding ${duplicateDownloads.length} duplicate download(s) from re-clicking.`);
  128 |       await Promise.all(duplicateDownloads.map(theDownload => theDownload.delete().catch(() => { })));
  129 |     }
  130 |   }
  131 | 
  132 |   if (!download) {
  133 |     const totalSeconds = DOWNLOAD_CLICK_WAITS_IN_MS.reduce((sum, ms) => sum + ms, 0) / 1000;
  134 |     throw new Error(
  135 |       `Download for ${expectedReportName} never started after ${totalClicks} clicks and ` +
  136 |       `${totalSeconds}s of waiting. The row read "Completed" and Download/Print was ` +
  137 |       `clickable, so the export request is not producing a file - check the trace's ` +
  138 |       `Network tab for the export response.`
  139 |     );
  140 |   }
  141 | 
  142 |   return download;
  143 | }
```