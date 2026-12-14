# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ReroutingandLeftNav/ORLSMP_Rerouting.spec.ts >>  ORLSMP Rerouting and LeftNav >> Grades 1 to 2 - ORLSMP-Re-routing End Test scenario for SSP2 Test Rerouting
- Location: src/tests/ReroutingandLeftNav/ORLSMP_Rerouting.spec.ts:10:5

# Error details

```
TimeoutError: locator.click: Timeout 60000ms exceeded.
Call log:
  - waiting for locator('button.plain-button.next-item-button, button.plain-button.nav-button')
    - locator resolved to <button disabled aria-live="polite" id="next-item-button" aria-label="Go on to " class="plain-button next-item-button">…</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
      - waiting 100ms
    116 × waiting for element to be visible, enabled and stable
        - element is not enabled
      - retrying click action
        - waiting 500ms

```

# Page snapshot

```yaml
- generic [active]:
  - generic:
    - generic:
      - generic [ref=e1]:
        - banner "Clinical Products Header" [ref=e2]:
          - generic [ref=e3]:
            - button "Skip to main Content" [ref=e4]
            - link "Back to product selection" [ref=e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=e6]: Riverside Insights Logo
            - generic [ref=e7]:
              - heading "Hello 52Pw Aut25AH" [level=2] [ref=e8]:
                - generic [ref=e9]: Hello
                - button "52Pw Aut25AH" [ref=e10] [cursor=pointer]
              - navigation [ref=e13]:
                - button "Contact Us" [ref=e14] [cursor=pointer]
                - button "| WJ V Settings" [ref=e15] [cursor=pointer]
                - button "| Sign Out" [ref=e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=e17]:
          - menubar [ref=e19]:
            - menuitem "Dashboard" [ref=e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=e23] [cursor=pointer]
            - menuitem "Examinees" [ref=e25] [cursor=pointer]
            - menuitem "Staff" [ref=e27] [cursor=pointer]
            - menuitem "Reports" [ref=e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=e33] [cursor=pointer]
          - generic [ref=e34]:
            - switch "Offline Mode" [ref=e35] [cursor=pointer]: "OFF"
            - generic [ref=e36]: Offline Mode
        - main [ref=e37]:
          - generic [ref=e38]:
            - generic [ref=e40]:
              - generic [ref=e41]: NEW!
              - generic [ref=e42]: Offline Mode is here, download your assignments and get started today!
              - link "Read More" [ref=e43] [cursor=pointer]:
                - /url: /media/OfflineMode.pdf
              - button "Close" [ref=e44] [cursor=pointer]: ✕
            - generic [ref=e45]:
              - generic [ref=e46]:
                - heading "My Test Assignments" [level=1] [ref=e47]
                - button "Create New Test Assignment" [ref=e48] [cursor=pointer]
              - generic [ref=e49]:
                - generic [ref=e52]:
                  - textbox [ref=e53]:
                    - /placeholder: Search Test Assignments
                  - button "Search Test Assignments" [ref=e54] [cursor=pointer]
                - generic [ref=e55]:
                  - button "Active" [ref=e56] [cursor=pointer]
                  - button "Closed" [ref=e57] [cursor=pointer]
              - table "Available Assignments" [ref=e59]:
                - rowgroup [ref=e66]:
                  - row [ref=e67]:
                    - columnheader "This is the student or individual being assessed." [ref=e68]: Examinee
                    - columnheader "The name given to this test assignment." [ref=e69]: Assignment Name
                    - columnheader "Number of days remaining to edit this assignment." [ref=e70]: Days Left to Edit
                    - columnheader "Status of the test assignment." [ref=e71]: Status
                    - columnheader "Actions available are based on your role and test status." [ref=e72]: Actions
                - rowgroup [ref=e73]:
                  - row [ref=e74] [cursor=pointer]:
                    - cell [ref=e75]:
                      - button "Begin assignment Jaylon's Sheri Bergstrom_1797260547644 for N47317A41282, Jaylon" [disabled] [ref=e76]:
                        - generic [ref=e77]: N47317A41282, Jaylon
                    - cell [ref=e78]:
                      - generic [ref=e79]:
                        - button "Jaylon's Sheri Bergstrom_1797260547644" [disabled] [ref=e80]
                        - button "More info" [ref=e82]
                    - cell [ref=e83]:
                      - button "90 days" [disabled] [ref=e84]
                    - cell [ref=e85]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e86]:
                        - generic [ref=e87]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e88]:
                      - button "Edit Assignment" [disabled] [ref=e89]
                      - button "Add Tests" [disabled] [ref=e90]
                      - button "Assignment actions" [ref=e91]
                  - row [ref=e92] [cursor=pointer]:
                    - cell [ref=e93]:
                      - button "Begin assignment Tiana's Lewis Terry_1797257907207 for N10143A33183, Tiana" [disabled] [ref=e94]:
                        - generic [ref=e95]: N10143A33183, Tiana
                    - cell [ref=e96]:
                      - generic [ref=e97]:
                        - button "Tiana's Lewis Terry_1797257907207" [disabled] [ref=e98]
                        - button "More info" [ref=e100]
                    - cell [ref=e101]:
                      - button "90 days" [disabled] [ref=e102]
                    - cell [ref=e103]:
                      - button "● Submitted" [disabled] [ref=e104]:
                        - generic [ref=e105]: ●
                        - text: Submitted
                    - cell [ref=e106]:
                      - button "Edit Assignment" [disabled] [ref=e107]
                      - button "Add Tests" [disabled] [ref=e108]
                      - button "Assignment actions" [ref=e109]
                  - row [ref=e110] [cursor=pointer]:
                    - cell [ref=e111]:
                      - button "Begin assignment Mallory's Maria Rolfson_1797257881936 for N72927A53363, Mallory" [disabled] [ref=e112]:
                        - generic [ref=e113]: N72927A53363, Mallory
                    - cell [ref=e114]:
                      - generic [ref=e115]:
                        - button "Mallory's Maria Rolfson_1797257881936" [disabled] [ref=e116]
                        - button "More info" [ref=e118]
                    - cell [ref=e119]:
                      - button "90 days" [disabled] [ref=e120]
                    - cell [ref=e121]:
                      - button "● Submitted" [disabled] [ref=e122]:
                        - generic [ref=e123]: ●
                        - text: Submitted
                    - cell [ref=e124]:
                      - button "Edit Assignment" [disabled] [ref=e125]
                      - button "Add Tests" [disabled] [ref=e126]
                      - button "Assignment actions" [ref=e127]
                  - row [ref=e128] [cursor=pointer]:
                    - cell [ref=e129]:
                      - button "Begin assignment Kianna's Betty Gislason_1797257660672 for N46121A66751, Kianna" [disabled] [ref=e130]:
                        - generic [ref=e131]: N46121A66751, Kianna
                    - cell [ref=e132]:
                      - generic [ref=e133]:
                        - button "Kianna's Betty Gislason_1797257660672" [disabled] [ref=e134]
                        - button "More info" [ref=e136]
                    - cell [ref=e137]:
                      - button "90 days" [disabled] [ref=e138]
                    - cell [ref=e139]:
                      - button "● Submitted" [disabled] [ref=e140]:
                        - generic [ref=e141]: ●
                        - text: Submitted
                    - cell [ref=e142]:
                      - button "Edit Assignment" [disabled] [ref=e143]
                      - button "Add Tests" [disabled] [ref=e144]
                      - button "Assignment actions" [ref=e145]
                  - row [ref=e146] [cursor=pointer]:
                    - cell [ref=e147]:
                      - button "Begin assignment May's Johnnie Reichert_1797257613045 for N37123A1450, May" [disabled] [ref=e148]:
                        - generic [ref=e149]: N37123A1450, May
                    - cell [ref=e150]:
                      - generic [ref=e151]:
                        - button "May's Johnnie Reichert_1797257613045" [disabled] [ref=e152]
                        - button "More info" [ref=e154]
                    - cell [ref=e155]:
                      - button "90 days" [disabled] [ref=e156]
                    - cell [ref=e157]:
                      - button "● Submitted" [disabled] [ref=e158]:
                        - generic [ref=e159]: ●
                        - text: Submitted
                    - cell [ref=e160]:
                      - button "Edit Assignment" [disabled] [ref=e161]
                      - button "Add Tests" [disabled] [ref=e162]
                      - button "Assignment actions" [ref=e163]
                  - row [ref=e164] [cursor=pointer]:
                    - cell [ref=e165]:
                      - button "Begin assignment Roselyn's Joshua Bechtelar_1797257097719 for N34068A71996, Roselyn" [disabled] [ref=e166]:
                        - generic [ref=e167]: N34068A71996, Roselyn
                    - cell [ref=e168]:
                      - generic [ref=e169]:
                        - button "Roselyn's Joshua Bechtelar_1797257097719" [disabled] [ref=e170]
                        - button "More info" [ref=e172]
                    - cell [ref=e173]:
                      - button "90 days" [disabled] [ref=e174]
                    - cell [ref=e175]:
                      - button "● Submitted" [disabled] [ref=e176]:
                        - generic [ref=e177]: ●
                        - text: Submitted
                    - cell [ref=e178]:
                      - button "Edit Assignment" [disabled] [ref=e179]
                      - button "Add Tests" [disabled] [ref=e180]
                      - button "Assignment actions" [ref=e181]
                  - row [ref=e182] [cursor=pointer]:
                    - cell [ref=e183]:
                      - button "Begin assignment Kathryne's Troy Nikolaus_1797256865839 for N72432A3637, Kathryne" [disabled] [ref=e184]:
                        - generic [ref=e185]: N72432A3637, Kathryne
                    - cell [ref=e186]:
                      - generic [ref=e187]:
                        - button "Kathryne's Troy Nikolaus_1797256865839" [disabled] [ref=e188]
                        - button "More info" [ref=e190]
                    - cell [ref=e191]:
                      - button "90 days" [disabled] [ref=e192]
                    - cell [ref=e193]:
                      - button "● Submitted" [disabled] [ref=e194]:
                        - generic [ref=e195]: ●
                        - text: Submitted
                    - cell [ref=e196]:
                      - button "Edit Assignment" [disabled] [ref=e197]
                      - button "Add Tests" [disabled] [ref=e198]
                      - button "Assignment actions" [ref=e199]
                  - row [ref=e200] [cursor=pointer]:
                    - cell [ref=e201]:
                      - button "Begin assignment Lora's Crystal Bailey_1797256851421 for N23138A60820, Lora" [disabled] [ref=e202]:
                        - generic [ref=e203]: N23138A60820, Lora
                    - cell [ref=e204]:
                      - generic [ref=e205]:
                        - button "Lora's Crystal Bailey_1797256851421" [disabled] [ref=e206]
                        - button "More info" [ref=e208]
                    - cell [ref=e209]:
                      - button "90 days" [disabled] [ref=e210]
                    - cell [ref=e211]:
                      - button "● Submitted" [disabled] [ref=e212]:
                        - generic [ref=e213]: ●
                        - text: Submitted
                    - cell [ref=e214]:
                      - button "Edit Assignment" [disabled] [ref=e215]
                      - button "Add Tests" [disabled] [ref=e216]
                      - button "Assignment actions" [ref=e217]
                  - row [ref=e218] [cursor=pointer]:
                    - cell [ref=e219]:
                      - button "Begin assignment Telly's Leonard Daniel_1797256406971 for N33012A87120, Telly" [disabled] [ref=e220]:
                        - generic [ref=e221]: N33012A87120, Telly
                    - cell [ref=e222]:
                      - generic [ref=e223]:
                        - button "Telly's Leonard Daniel_1797256406971" [disabled] [ref=e224]
                        - button "More info" [ref=e226]
                    - cell [ref=e227]:
                      - button "90 days" [disabled] [ref=e228]
                    - cell [ref=e229]:
                      - button "● Submitted" [disabled] [ref=e230]:
                        - generic [ref=e231]: ●
                        - text: Submitted
                    - cell [ref=e232]:
                      - button "Edit Assignment" [disabled] [ref=e233]
                      - button "Add Tests" [disabled] [ref=e234]
                      - button "Assignment actions" [ref=e235]
                  - row [ref=e236] [cursor=pointer]:
                    - cell [ref=e237]:
                      - button "Begin assignment Javier's Drew Lebsack_1797256522601 for N96178A86758, Javier" [disabled] [ref=e238]:
                        - generic [ref=e239]: N96178A86758, Javier
                    - cell [ref=e240]:
                      - generic [ref=e241]:
                        - button "Javier's Drew Lebsack_1797256522601" [disabled] [ref=e242]
                        - button "More info" [ref=e244]
                    - cell [ref=e245]:
                      - button "90 days" [disabled] [ref=e246]
                    - cell [ref=e247]:
                      - button "● Submitted" [disabled] [ref=e248]:
                        - generic [ref=e249]: ●
                        - text: Submitted
                    - cell [ref=e250]:
                      - button "Edit Assignment" [disabled] [ref=e251]
                      - button "Add Tests" [disabled] [ref=e252]
                      - button "Assignment actions" [ref=e253]
                  - row [ref=e254] [cursor=pointer]:
                    - cell [ref=e255]:
                      - button "Begin assignment Amely's Roderick Tillman_1797256098252 for N86251A32730, Amely" [disabled] [ref=e256]:
                        - generic [ref=e257]: N86251A32730, Amely
                    - cell [ref=e258]:
                      - generic [ref=e259]:
                        - button "Amely's Roderick Tillman_1797256098252" [disabled] [ref=e260]
                        - button "More info" [ref=e262]
                    - cell [ref=e263]:
                      - button "90 days" [disabled] [ref=e264]
                    - cell [ref=e265]:
                      - button "● Submitted" [disabled] [ref=e266]:
                        - generic [ref=e267]: ●
                        - text: Submitted
                    - cell [ref=e268]:
                      - button "Edit Assignment" [disabled] [ref=e269]
                      - button "Add Tests" [disabled] [ref=e270]
                      - button "Assignment actions" [ref=e271]
                  - row [ref=e272] [cursor=pointer]:
                    - cell [ref=e273]:
                      - button "Begin assignment Abraham's Gloria Abshire_1797255763250 for N5566A32352, Abraham" [disabled] [ref=e274]:
                        - generic [ref=e275]: N5566A32352, Abraham
                    - cell [ref=e276]:
                      - generic [ref=e277]:
                        - button "Abraham's Gloria Abshire_1797255763250" [disabled] [ref=e278]
                        - button "More info" [ref=e280]
                    - cell [ref=e281]:
                      - button "90 days" [disabled] [ref=e282]
                    - cell [ref=e283]:
                      - button "● Submitted" [disabled] [ref=e284]:
                        - generic [ref=e285]: ●
                        - text: Submitted
                    - cell [ref=e286]:
                      - button "Edit Assignment" [disabled] [ref=e287]
                      - button "Add Tests" [disabled] [ref=e288]
                      - button "Assignment actions" [ref=e289]
                  - row [ref=e290] [cursor=pointer]:
                    - cell [ref=e291]:
                      - button "Begin assignment Kamren's Reginald Gutkowski Jr._1797255504432 for N55885A70138, Kamren" [disabled] [ref=e292]:
                        - generic [ref=e293]: N55885A70138, Kamren
                    - cell [ref=e294]:
                      - generic [ref=e295]:
                        - button "Kamren's Reginald Gutkowski Jr._1797255504432" [disabled] [ref=e296]
                        - button "More info" [ref=e298]
                    - cell [ref=e299]:
                      - button "90 days" [disabled] [ref=e300]
                    - cell [ref=e301]:
                      - button "● Submitted" [disabled] [ref=e302]:
                        - generic [ref=e303]: ●
                        - text: Submitted
                    - cell [ref=e304]:
                      - button "Edit Assignment" [disabled] [ref=e305]
                      - button "Add Tests" [disabled] [ref=e306]
                      - button "Assignment actions" [ref=e307]
                  - row [ref=e308] [cursor=pointer]:
                    - cell [ref=e309]:
                      - button "Begin assignment Madeline's Blanche Wiza Jr._1797255320857 for N49234A10288, Madeline" [disabled] [ref=e310]:
                        - generic [ref=e311]: N49234A10288, Madeline
                    - cell [ref=e312]:
                      - generic [ref=e313]:
                        - button "Madeline's Blanche Wiza Jr._1797255320857" [disabled] [ref=e314]
                        - button "More info" [ref=e316]
                    - cell [ref=e317]:
                      - button "90 days" [disabled] [ref=e318]
                    - cell [ref=e319]:
                      - button "● Submitted" [disabled] [ref=e320]:
                        - generic [ref=e321]: ●
                        - text: Submitted
                    - cell [ref=e322]:
                      - button "Edit Assignment" [disabled] [ref=e323]
                      - button "Add Tests" [disabled] [ref=e324]
                      - button "Assignment actions" [ref=e325]
                  - row [ref=e326] [cursor=pointer]:
                    - cell [ref=e327]:
                      - button "Begin assignment Gerson's Tanya Okuneva_1797254974837 for N56003A39712, Gerson" [disabled] [ref=e328]:
                        - generic [ref=e329]: N56003A39712, Gerson
                    - cell [ref=e330]:
                      - generic [ref=e331]:
                        - button "Gerson's Tanya Okuneva_1797254974837" [disabled] [ref=e332]
                        - button "More info" [ref=e334]
                    - cell [ref=e335]:
                      - button "90 days" [disabled] [ref=e336]
                    - cell [ref=e337]:
                      - button "● Submitted" [disabled] [ref=e338]:
                        - generic [ref=e339]: ●
                        - text: Submitted
                    - cell [ref=e340]:
                      - button "Edit Assignment" [disabled] [ref=e341]
                      - button "Add Tests" [disabled] [ref=e342]
                      - button "Assignment actions" [ref=e343]
                  - row [ref=e344] [cursor=pointer]:
                    - cell [ref=e345]:
                      - button "Begin assignment Leora's Norma Walter_1797254976189 for N71093A36897, Leora" [disabled] [ref=e346]:
                        - generic [ref=e347]: N71093A36897, Leora
                    - cell [ref=e348]:
                      - generic [ref=e349]:
                        - button "Leora's Norma Walter_1797254976189" [disabled] [ref=e350]
                        - button "More info" [ref=e352]
                    - cell [ref=e353]:
                      - button "90 days" [disabled] [ref=e354]
                    - cell [ref=e355]:
                      - button "● Submitted" [disabled] [ref=e356]:
                        - generic [ref=e357]: ●
                        - text: Submitted
                    - cell [ref=e358]:
                      - button "Edit Assignment" [disabled] [ref=e359]
                      - button "Add Tests" [disabled] [ref=e360]
                      - button "Assignment actions" [ref=e361]
                  - row [ref=e362] [cursor=pointer]:
                    - cell [ref=e363]:
                      - button "Begin assignment Nickolas's Dr. James Schumm_1797254728165 for N98315A27362, Nickolas" [disabled] [ref=e364]:
                        - generic [ref=e365]: N98315A27362, Nickolas
                    - cell [ref=e366]:
                      - generic [ref=e367]:
                        - button "Nickolas's Dr. James Schumm_1797254728165" [disabled] [ref=e368]
                        - button "More info" [ref=e370]
                    - cell [ref=e371]:
                      - button "90 days" [disabled] [ref=e372]
                    - cell [ref=e373]:
                      - button "● Submitted" [disabled] [ref=e374]:
                        - generic [ref=e375]: ●
                        - text: Submitted
                    - cell [ref=e376]:
                      - button "Edit Assignment" [disabled] [ref=e377]
                      - button "Add Tests" [disabled] [ref=e378]
                      - button "Assignment actions" [ref=e379]
                  - row [ref=e380] [cursor=pointer]:
                    - cell [ref=e381]:
                      - button "Begin assignment Kenneth's Celia Gleichner PhD_1797254733255 for N58871A66088, Kenneth" [disabled] [ref=e382]:
                        - generic [ref=e383]: N58871A66088, Kenneth
                    - cell [ref=e384]:
                      - generic [ref=e385]:
                        - button "Kenneth's Celia Gleichner PhD_1797254733255" [disabled] [ref=e386]
                        - button "More info" [ref=e388]
                    - cell [ref=e389]:
                      - button "90 days" [disabled] [ref=e390]
                    - cell [ref=e391]:
                      - button "● Submitted" [disabled] [ref=e392]:
                        - generic [ref=e393]: ●
                        - text: Submitted
                    - cell [ref=e394]:
                      - button "Edit Assignment" [disabled] [ref=e395]
                      - button "Add Tests" [disabled] [ref=e396]
                      - button "Assignment actions" [ref=e397]
                  - row [ref=e398] [cursor=pointer]:
                    - cell [ref=e399]:
                      - button "Begin assignment Jayne's Thomas West_1797246601309 for N36469A46012, Jayne" [disabled] [ref=e400]:
                        - generic [ref=e401]: N36469A46012, Jayne
                    - cell [ref=e402]:
                      - generic [ref=e403]:
                        - button "Jayne's Thomas West_1797246601309" [disabled] [ref=e404]
                        - button "More info" [ref=e406]
                    - cell [ref=e407]:
                      - button "90 days" [disabled] [ref=e408]
                    - cell [ref=e409]:
                      - button "● In Progress" [disabled] [ref=e410]:
                        - generic [ref=e411]: ●
                        - text: In Progress
                    - cell [ref=e412]:
                      - button "Edit Assignment" [disabled] [ref=e413]
                      - button "Add Tests" [disabled] [ref=e414]
                      - button "Assignment actions" [ref=e415]
                  - row [ref=e416] [cursor=pointer]:
                    - cell [ref=e417]:
                      - button "Begin assignment Shana's Dr. Jeannette Collins_1797246383990 for N49091A5922, Shana" [disabled] [ref=e418]:
                        - generic [ref=e419]: N49091A5922, Shana
                    - cell [ref=e420]:
                      - generic [ref=e421]:
                        - button "Shana's Dr. Jeannette Collins_1797246383990" [disabled] [ref=e422]
                        - button "More info" [ref=e424]
                    - cell [ref=e425]:
                      - button "90 days" [disabled] [ref=e426]
                    - cell [ref=e427]:
                      - button "● In Progress" [disabled] [ref=e428]:
                        - generic [ref=e429]: ●
                        - text: In Progress
                    - cell [ref=e430]:
                      - button "Edit Assignment" [disabled] [ref=e431]
                      - button "Add Tests" [disabled] [ref=e432]
                      - button "Assignment actions" [ref=e433]
                  - row [aria-hidden] [ref=e434] [cursor=pointer]:
                    - cell [ref=e435]
                  - row [aria-hidden] [ref=e436] [cursor=pointer]:
                    - cell [ref=e437]
                  - row [aria-hidden] [ref=e438] [cursor=pointer]:
                    - cell [ref=e439]
                  - row [aria-hidden] [ref=e440] [cursor=pointer]:
                    - cell [ref=e441]
                  - row [aria-hidden] [ref=e442] [cursor=pointer]:
                    - cell [ref=e443]
                  - row [aria-hidden] [ref=e444] [cursor=pointer]:
                    - cell [ref=e445]
                  - row [aria-hidden] [ref=e446] [cursor=pointer]:
                    - cell [ref=e447]
                  - row [aria-hidden] [ref=e448] [cursor=pointer]:
                    - cell [ref=e449]
                  - row [aria-hidden] [ref=e450] [cursor=pointer]:
                    - cell [ref=e451]
                  - row [aria-hidden] [ref=e452] [cursor=pointer]:
                    - cell [ref=e453]
                  - row [aria-hidden] [ref=e454] [cursor=pointer]:
                    - cell [ref=e455]
                  - row [aria-hidden] [ref=e456] [cursor=pointer]:
                    - cell [ref=e457]
                  - row [aria-hidden] [ref=e458] [cursor=pointer]:
                    - cell [ref=e459]
                  - row [aria-hidden] [ref=e460] [cursor=pointer]:
                    - cell [ref=e461]
                  - row [aria-hidden] [ref=e462] [cursor=pointer]:
                    - cell [ref=e463]
                  - row [aria-hidden] [ref=e464] [cursor=pointer]:
                    - cell [ref=e465]
                  - row [aria-hidden] [ref=e466] [cursor=pointer]:
                    - cell [ref=e467]
                  - row [aria-hidden] [ref=e468] [cursor=pointer]:
                    - cell [ref=e469]
                  - row [aria-hidden] [ref=e470] [cursor=pointer]:
                    - cell [ref=e471]
                  - row [aria-hidden] [ref=e472] [cursor=pointer]:
                    - cell [ref=e473]
                  - row [aria-hidden] [ref=e474] [cursor=pointer]:
                    - cell [ref=e475]
                  - row [aria-hidden] [ref=e476] [cursor=pointer]:
                    - cell [ref=e477]
                  - row [aria-hidden] [ref=e478] [cursor=pointer]:
                    - cell [ref=e479]
                  - row [aria-hidden] [ref=e480] [cursor=pointer]:
                    - cell [ref=e481]
                  - row [aria-hidden] [ref=e482] [cursor=pointer]:
                    - cell [ref=e483]
                  - row [aria-hidden] [ref=e484] [cursor=pointer]:
                    - cell [ref=e485]
                  - row [aria-hidden] [ref=e486] [cursor=pointer]:
                    - cell [ref=e487]
                  - row [aria-hidden] [ref=e488] [cursor=pointer]:
                    - cell [ref=e489]
                  - row [aria-hidden] [ref=e490] [cursor=pointer]:
                    - cell [ref=e491]
                  - row [aria-hidden] [ref=e492] [cursor=pointer]:
                    - cell [ref=e493]
                  - row [aria-hidden] [ref=e494] [cursor=pointer]:
                    - cell [ref=e495]
                  - row [aria-hidden] [ref=e496] [cursor=pointer]:
                    - cell [ref=e497]
                  - row [aria-hidden] [ref=e498] [cursor=pointer]:
                    - cell [ref=e499]
                  - row [aria-hidden] [ref=e500] [cursor=pointer]:
                    - cell [ref=e501]
                  - row [aria-hidden] [ref=e502] [cursor=pointer]:
                    - cell [ref=e503]
                  - row [aria-hidden] [ref=e504] [cursor=pointer]:
                    - cell [ref=e505]
                  - row [aria-hidden] [ref=e506] [cursor=pointer]:
                    - cell [ref=e507]
                  - row [aria-hidden] [ref=e508] [cursor=pointer]:
                    - cell [ref=e509]
                  - row [aria-hidden] [ref=e510] [cursor=pointer]:
                    - cell [ref=e511]
                  - row [aria-hidden] [ref=e512] [cursor=pointer]:
                    - cell [ref=e513]
                  - row [aria-hidden] [ref=e514] [cursor=pointer]:
                    - cell [ref=e515]
                  - row [aria-hidden] [ref=e516] [cursor=pointer]:
                    - cell [ref=e517]
                  - row [aria-hidden] [ref=e518] [cursor=pointer]:
                    - cell [ref=e519]
                  - row [aria-hidden] [ref=e520] [cursor=pointer]:
                    - cell [ref=e521]
                  - row [aria-hidden] [ref=e522] [cursor=pointer]:
                    - cell [ref=e523]
                  - row [aria-hidden] [ref=e524] [cursor=pointer]:
                    - cell [ref=e525]
                  - row [aria-hidden] [ref=e526] [cursor=pointer]:
                    - cell [ref=e527]
                  - row [aria-hidden] [ref=e528] [cursor=pointer]:
                    - cell [ref=e529]
                  - row [aria-hidden] [ref=e530] [cursor=pointer]:
                    - cell [ref=e531]
                  - row [aria-hidden] [ref=e532] [cursor=pointer]:
                    - cell [ref=e533]
                  - row [aria-hidden] [ref=e534] [cursor=pointer]:
                    - cell [ref=e535]
                  - row [aria-hidden] [ref=e536] [cursor=pointer]:
                    - cell [ref=e537]
                  - row [aria-hidden] [ref=e538] [cursor=pointer]:
                    - cell [ref=e539]
                  - row [aria-hidden] [ref=e540] [cursor=pointer]:
                    - cell [ref=e541]
                  - row [aria-hidden] [ref=e542] [cursor=pointer]:
                    - cell [ref=e543]
                  - row [aria-hidden] [ref=e544] [cursor=pointer]:
                    - cell [ref=e545]
                  - row [aria-hidden] [ref=e546] [cursor=pointer]:
                    - cell [ref=e547]
                  - row [aria-hidden] [ref=e548] [cursor=pointer]:
                    - cell [ref=e549]
                  - row [aria-hidden] [ref=e550] [cursor=pointer]:
                    - cell [ref=e551]
                  - row [aria-hidden] [ref=e552] [cursor=pointer]:
                    - cell [ref=e553]
                  - row [aria-hidden] [ref=e554] [cursor=pointer]:
                    - cell [ref=e555]
                  - row [aria-hidden] [ref=e556] [cursor=pointer]:
                    - cell [ref=e557]
                  - row [aria-hidden] [ref=e558] [cursor=pointer]:
                    - cell [ref=e559]
                  - row [aria-hidden] [ref=e560] [cursor=pointer]:
                    - cell [ref=e561]
                  - row [aria-hidden] [ref=e562] [cursor=pointer]:
                    - cell [ref=e563]
                  - row [aria-hidden] [ref=e564] [cursor=pointer]:
                    - cell [ref=e565]
                  - row [aria-hidden] [ref=e566] [cursor=pointer]:
                    - cell [ref=e567]
                  - row [aria-hidden] [ref=e568] [cursor=pointer]:
                    - cell [ref=e569]
                  - row [aria-hidden] [ref=e570] [cursor=pointer]:
                    - cell [ref=e571]
                  - row [aria-hidden] [ref=e572] [cursor=pointer]:
                    - cell [ref=e573]
                  - row [aria-hidden] [ref=e574] [cursor=pointer]:
                    - cell [ref=e575]
                  - row [aria-hidden] [ref=e576] [cursor=pointer]:
                    - cell [ref=e577]
                  - row [aria-hidden] [ref=e578] [cursor=pointer]:
                    - cell [ref=e579]
                  - row [aria-hidden] [ref=e580] [cursor=pointer]:
                    - cell [ref=e581]
                  - row [aria-hidden] [ref=e582] [cursor=pointer]:
                    - cell [ref=e583]
                  - row [aria-hidden] [ref=e584] [cursor=pointer]:
                    - cell [ref=e585]
                  - row [aria-hidden] [ref=e586] [cursor=pointer]:
                    - cell [ref=e587]
                  - row [aria-hidden] [ref=e588] [cursor=pointer]:
                    - cell [ref=e589]
                  - row [aria-hidden] [ref=e590] [cursor=pointer]:
                    - cell [ref=e591]
                  - row [aria-hidden] [ref=e592] [cursor=pointer]:
                    - cell [ref=e593]
                  - row [aria-hidden] [ref=e594] [cursor=pointer]:
                    - cell [ref=e595]
                  - row [aria-hidden] [ref=e596] [cursor=pointer]:
                    - cell [ref=e597]
                  - row [aria-hidden] [ref=e598] [cursor=pointer]:
                    - cell [ref=e599]
                  - row [aria-hidden] [ref=e600] [cursor=pointer]:
                    - cell [ref=e601]
                  - row [aria-hidden] [ref=e602] [cursor=pointer]:
                    - cell [ref=e603]
                  - row [aria-hidden] [ref=e604] [cursor=pointer]:
                    - cell [ref=e605]
                  - row [aria-hidden] [ref=e606] [cursor=pointer]:
                    - cell [ref=e607]
                  - row [aria-hidden] [ref=e608] [cursor=pointer]:
                    - cell [ref=e609]
                  - row [aria-hidden] [ref=e610] [cursor=pointer]:
                    - cell [ref=e611]
                  - row [aria-hidden] [ref=e612] [cursor=pointer]:
                    - cell [ref=e613]
                  - row [aria-hidden] [ref=e614] [cursor=pointer]:
                    - cell [ref=e615]
                  - row [aria-hidden] [ref=e616] [cursor=pointer]:
                    - cell [ref=e617]
                  - row [aria-hidden] [ref=e618] [cursor=pointer]:
                    - cell [ref=e619]
                  - row [aria-hidden] [ref=e620] [cursor=pointer]:
                    - cell [ref=e621]
                  - row [aria-hidden] [ref=e622] [cursor=pointer]:
                    - cell [ref=e623]
                  - row [aria-hidden] [ref=e624] [cursor=pointer]:
                    - cell [ref=e625]
                  - row [aria-hidden] [ref=e626] [cursor=pointer]:
                    - cell [ref=e627]
                  - row [aria-hidden] [ref=e628] [cursor=pointer]:
                    - cell [ref=e629]
                  - row [aria-hidden] [ref=e630] [cursor=pointer]:
                    - cell [ref=e631]
                  - row [aria-hidden] [ref=e632] [cursor=pointer]:
                    - cell [ref=e633]
                  - row [aria-hidden] [ref=e634] [cursor=pointer]:
                    - cell [ref=e635]
                  - row [aria-hidden] [ref=e636] [cursor=pointer]:
                    - cell [ref=e637]
                  - row [aria-hidden] [ref=e638] [cursor=pointer]:
                    - cell [ref=e639]
                  - row [aria-hidden] [ref=e640] [cursor=pointer]:
                    - cell [ref=e641]
                  - row [aria-hidden] [ref=e642] [cursor=pointer]:
                    - cell [ref=e643]
                  - row [aria-hidden] [ref=e644] [cursor=pointer]:
                    - cell [ref=e645]
                  - row [aria-hidden] [ref=e646] [cursor=pointer]:
                    - cell [ref=e647]
                  - row [aria-hidden] [ref=e648] [cursor=pointer]:
                    - cell [ref=e649]
                  - row [aria-hidden] [ref=e650] [cursor=pointer]:
                    - cell [ref=e651]
                  - row [aria-hidden] [ref=e652] [cursor=pointer]:
                    - cell [ref=e653]
                  - row [aria-hidden] [ref=e654] [cursor=pointer]:
                    - cell [ref=e655]
                  - row [aria-hidden] [ref=e656] [cursor=pointer]:
                    - cell [ref=e657]
                  - row [aria-hidden] [ref=e658] [cursor=pointer]:
                    - cell [ref=e659]
                  - row [aria-hidden] [ref=e660] [cursor=pointer]:
                    - cell [ref=e661]
                  - row [aria-hidden] [ref=e662] [cursor=pointer]:
                    - cell [ref=e663]
                  - row [aria-hidden] [ref=e664] [cursor=pointer]:
                    - cell [ref=e665]
                  - row [aria-hidden] [ref=e666] [cursor=pointer]:
                    - cell [ref=e667]
                  - row [aria-hidden] [ref=e668] [cursor=pointer]:
                    - cell [ref=e669]
                  - row [aria-hidden] [ref=e670] [cursor=pointer]:
                    - cell [ref=e671]
                  - row [aria-hidden] [ref=e672] [cursor=pointer]:
                    - cell [ref=e673]
                  - row [aria-hidden] [ref=e674] [cursor=pointer]:
                    - cell [ref=e675]
                  - row [aria-hidden] [ref=e676] [cursor=pointer]:
                    - cell [ref=e677]
                  - row [aria-hidden] [ref=e678] [cursor=pointer]:
                    - cell [ref=e679]
                  - row [aria-hidden] [ref=e680] [cursor=pointer]:
                    - cell [ref=e681]
                  - row [aria-hidden] [ref=e682] [cursor=pointer]:
                    - cell [ref=e683]
                  - row [aria-hidden] [ref=e684] [cursor=pointer]:
                    - cell [ref=e685]
                  - row [aria-hidden] [ref=e686] [cursor=pointer]:
                    - cell [ref=e687]
                  - row [aria-hidden] [ref=e688] [cursor=pointer]:
                    - cell [ref=e689]
                  - row [aria-hidden] [ref=e690] [cursor=pointer]:
                    - cell [ref=e691]
                  - row [aria-hidden] [ref=e692] [cursor=pointer]:
                    - cell [ref=e693]
              - navigation "Pagination" [ref=e694]:
                - button "First page, disabled" [disabled] [ref=e695]: <<
                - button "Previous page, disabled" [disabled] [ref=e696]: <
                - button "Page 1" [ref=e697] [cursor=pointer]: "1"
                - button "Page 2" [ref=e698] [cursor=pointer]: "2"
                - button "Page 3" [ref=e699] [cursor=pointer]: "3"
                - button "Page 4" [ref=e700] [cursor=pointer]: "4"
                - button "Page 5" [ref=e701] [cursor=pointer]: "5"
                - button "Page 6" [ref=e702] [cursor=pointer]: "6"
                - button "Page 7" [ref=e703] [cursor=pointer]: "7"
                - button "Page 8" [ref=e704] [cursor=pointer]: "8"
                - button "Page 9" [ref=e705] [cursor=pointer]: "9"
                - button "Page 10" [ref=e706] [cursor=pointer]: "10"
                - button "Next page" [ref=e707] [cursor=pointer]: ">"
                - button "Last page" [ref=e708] [cursor=pointer]: ">>"
            - generic [ref=e709]:
              - heading "Notifications Center" [level=2] [ref=e717]
              - generic [ref=e718]:
                - heading "Resources" [level=3] [ref=e725]
                - list [ref=e726]:
                  - listitem [ref=e727]:
                    - button [ref=e728] [cursor=pointer]:
                      - heading "Riverside Learn" [level=4] [ref=e729]
                  - listitem [ref=e733]:
                    - button [ref=e734] [cursor=pointer]:
                      - heading "Onboarding Tutorial Videos" [level=4] [ref=e735]
                  - listitem [ref=e739]:
                    - button [ref=e740] [cursor=pointer]:
                      - heading "Quick Reference Guides" [level=4] [ref=e741]
                - button "View All" [ref=e746] [cursor=pointer]
      - contentinfo [ref=e747]:
        - generic [ref=e748]: Footer region,
        - link [ref=e749] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=e750]
        - generic [ref=e751]:
          - link [ref=e752] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=e753]
          - link [ref=e754] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=e755]
          - link [ref=e756] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=e757]
          - link [ref=e758] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=e759]
        - generic [ref=e760]:
          - button "Leave Feedback" [ref=e761] [cursor=pointer]
          - generic [aria-hidden] [ref=e762]: "|"
          - link "Terms of Use" [ref=e763] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=e764]: "|"
          - link "Privacy Policy" [ref=e765] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=e766]: Footer region end
```

# Test source

```ts
  4827 |             await expect(this.examineeNotConnectedText).toBeVisible();
  4828 |             expect(await this.examineeNotConnectedText.textContent()).toContain("Examinee Not Connected");
  4829 |             await expect(this.backToReviewButton).toBeVisible();
  4830 |             await expect(this.backToReviewButton).toBeEnabled();
  4831 |           }
  4832 |           else if (currentItemDetails.match(/Sample Item (A|B), Trial 1/i)) {
  4833 |             await this.correctOptionButton.nth(0).click();
  4834 |             await this.page.waitForTimeout(1000);
  4835 |             await this.correctOptionButton.nth(0).isEnabled();
  4836 |             await this.incorrectOptionButton.nth(0).isEnabled();
  4837 |             await this.noResponse.isEnabled();
  4838 |             await this.iDontKnowButton.click();
  4839 |             await expect(this.correctOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4840 |             await expect(this.incorrectOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4841 |             await expect(this.noResponse.nth(0)).toHaveAttribute("disabled", "");
  4842 |           } else if (/^Item [1-3]\b/.test(currentItemDetails)) {
  4843 |             await this.correctOptionButton.nth(0).click();
  4844 |             await this.iDontKnowButton.click();
  4845 |             await expect(this.correctOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4846 |             await expect(this.incorrectOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4847 |             await expect(this.noResponse.nth(0)).toHaveAttribute("disabled", "");
  4848 |           } else {
  4849 |             await expect(this.correctOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4850 |             await expect(this.incorrectOptionButton.nth(0)).toHaveAttribute("disabled", "");
  4851 |             await expect(this.iDontKnowButton).toHaveAttribute("disabled", "");
  4852 |             await expect(this.noResponse).toHaveAttribute("disabled", "");
  4853 |           }
  4854 |         }
  4855 |         break;
  4856 |       }
  4857 |        else if (typeOfTest.match(/ORLSMP Sample Items Correct and then Incorrect Scenario/i)) {
  4858 |         if (itemDetails.startsWith("Intro")) {
  4859 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4860 |         } else if (itemDetails.includes("Sample")) {
  4861 |           await this.correctOptionButton.nth(0).click();
  4862 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4863 |         } else if (typeOfTest.match(/ORLSMP Sample Items Correct and then Incorrect Scenario for SSP1/i)) {
  4864 |           if (/Block A, Item [1-3]\b/.test(itemDetails)) {
  4865 |             await this.correctOptionButton.nth(0).click();
  4866 |           } else if (itemDetails.match("Block A, Item 4")) {
  4867 |             await this.leftNavAllItems.nth(1).click();
  4868 |             await this.correctOptionButton.nth(0).click();
  4869 |             await this.page.waitForTimeout(1000);
  4870 |             await this.iDontKnowButton.click();
  4871 |             await expect.soft(this.nextText).toHaveText("Block A, Item 4");
  4872 |             await this.plainNextButtonOrEndButton.click();
  4873 |             await this.page.waitForTimeout(1000);
  4874 |             await this.iDontKnowButton.click();
  4875 |           }
  4876 |         } else if (typeOfTest.match(/ORLSMP Sample Items Correct and then Incorrect Scenario for SSP2/i)) {
  4877 |           if (/Block B, Item [1-4]\b/.test(itemDetails)) {
  4878 |             await this.correctOptionButton.nth(0).click();
  4879 |             await this.page.waitForTimeout(1000);
  4880 |           } else if (itemDetails.match("Block B, Item 5")) {
  4881 |             await this.leftNavAllItems.nth(5).click();
  4882 |             await this.page.waitForTimeout(1000);
  4883 |             await this.correctOptionButton.nth(0).click();
  4884 |             await this.page.waitForTimeout(1000);
  4885 |             await this.iDontKnowButton.click();
  4886 |             await expect.soft(this.nextText).toHaveText("Block B, Item 5");
  4887 |             await this.page.waitForTimeout(1000);
  4888 |             await this.plainNextButtonOrEndButton.click();
  4889 |             await this.page.waitForTimeout(1000);
  4890 |             await this.correctOptionButton.nth(0).click();
  4891 |             await this.page.waitForTimeout(1000);
  4892 |             await this.plainNextButtonOrEndButton.click();
  4893 |           } else if (/Block C, Item ([1-9]|1[0-2])\b/.test(itemDetails)) {
  4894 |             await this.iDontKnowButton.click();
  4895 |           }
  4896 |         } else if (typeOfTest.match(/ORLSMP Sample Items Correct and then Incorrect Scenario for SSP3/i)) {
  4897 |           if (/Block C, Item [1-4]\b/.test(itemDetails)) {
  4898 |             await this.correctOptionButton.nth(0).click();
  4899 |             await this.page.waitForTimeout(1000);
  4900 |           } else if (itemDetails.match("Block C, Item 5")) {
  4901 |             await this.leftNavAllItems.nth(13).click();
  4902 |             await this.page.waitForTimeout(1000);
  4903 |             await this.correctOptionButton.nth(0).click();
  4904 |             await this.page.waitForTimeout(1000);
  4905 |             await this.iDontKnowButton.click();
  4906 |             await expect.soft(this.nextText).toHaveText("Block C, Item 5");
  4907 |             await this.page.waitForTimeout(1000);
  4908 |             await this.plainNextButtonOrEndButton.click();
  4909 |             await this.page.waitForTimeout(1000);
  4910 |             await this.correctOptionButton.nth(0).click();
  4911 |             await this.page.waitForTimeout(1000);
  4912 |             await this.plainNextButtonOrEndButton.click();
  4913 |           } if (/Block C, Item ([5-9]|1[0-2])\b/.test(itemDetails)) {
  4914 |             await this.iDontKnowButton.click();
  4915 |           }
  4916 |         }
  4917 |       } else if (typeOfTest.match(/ORLSMP-Re-routing End Test scenario/i)) {
  4918 | 
  4919 |         if (itemDetails.startsWith("Intro")) {
  4920 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4921 |         } else if (itemDetails.startsWith("Sample")) {
  4922 |           await this.correctOptionButton.nth(0).click();
  4923 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4924 |         } else if (itemDetails.includes("Block ") || itemDetails.includes("Item")) {
  4925 |           for (let i = 1; i <= index; i++) {
  4926 |             await this.correctOptionButton.nth(0).click();
> 4927 |             await this.plainNextButtonOrEndButton.click();
       |                                                   ^ TimeoutError: locator.click: Timeout 60000ms exceeded.
  4928 |           }
  4929 |           if (!(typeOfTest.match(/ORLSMP-Re-routing End Test scenario for SSP3/i))) {
  4930 |             await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4931 |             await this.plainNextButtonOrEndButton.click();
  4932 |             await this.correctOptionButton.nth(0).click();
  4933 |             await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4934 |             await this.plainNextButtonOrEndButton.click();
  4935 |           }
  4936 | 
  4937 |           for (let j = 1; j < incorrectIndex; j++) {
  4938 |             await this.iDontKnowButton.click();
  4939 |             await this.plainNextButtonOrEndButton.click();
  4940 |           }
  4941 |           await this.iDontKnowButton.click();
  4942 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  4943 |           //For 1st left nav item
  4944 |            await this.page.waitForTimeout(1000);
  4945 |           await this.leftNavIncorrectAnswerContainer.nth(2).click();
  4946 |           await this.page.mouse.move(0, 0);
  4947 |           await this.page.waitForTimeout(2000);
  4948 |           await this.iDontKnowButton.click();
  4949 |           await this.correctOptionButton.nth(0).click();
  4950 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  4951 |           if ((typeOfTest.match(/ORLSMP-Re-routing End Test scenario for SSP1/i))) {
  4952 |             await this.leftNavIncorrectAnswerContainer.nth(3).click();
  4953 |           } else {
  4954 |             //For 2nd left nav item
  4955 |             await this.leftNavIncorrectAnswerContainer.nth(4).click();
  4956 |           }
  4957 |           await this.page.mouse.move(300, 600);
  4958 |           await this.iDontKnowButton.click();
  4959 |           await this.correctOptionButton.nth(0).click();
  4960 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  4961 |           //For 3rd left nav item
  4962 |           await this.leftNavIncorrectAnswerContainer.nth(0).click();
  4963 |           await this.page.mouse.move(300, 600);
  4964 |           await this.iDontKnowButton.click();
  4965 |           await this.correctOptionButton.nth(0).click();
  4966 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  4967 |         }
  4968 |       }else if (typeOfTest.match(/PARCMP-Re-routing End Test scenario/i)) {
  4969 |         if (itemDetails.startsWith("Sample")) {
  4970 |           await this.correctOptionButton.nth(0).click();
  4971 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4972 |         } else if (itemDetails.includes("Story ") || itemDetails.includes("Item")) {
  4973 |           for (let i = 1; i <= index; i++) {
  4974 |             await this.page.waitForTimeout(1000);
  4975 |             let currentItemDetails = await this.itemDetails.textContent();
  4976 |             if (currentItemDetails.endsWith("Presentation")) {
  4977 |               await this.examineeCursorButton.click();
  4978 |               await this.doneButton.click();
  4979 |               await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4980 |               await this.plainNextButtonOrEndButton.click();
  4981 |               await this.page.waitForTimeout(500);
  4982 |             }
  4983 |             await this.correctOptionButton.nth(0).click();
  4984 |             await this.plainNextButtonOrEndButton.click();
  4985 |           }
  4986 |           for (let j = 1; j < incorrectIndex; j++) {
  4987 |             await this.page.waitForTimeout(1000);
  4988 |             let currentItemDetails = await this.itemDetails.textContent();
  4989 |             if (currentItemDetails.endsWith("Presentation")) {
  4990 |               await this.examineeCursorButton.click();
  4991 |               await this.doneButton.click();
  4992 |               await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4993 |               await this.plainNextButtonOrEndButton.click();
  4994 |               await this.page.waitForTimeout(500);
  4995 |             }
  4996 |             await this.iDontKnowButton.click();
  4997 |             await this.plainNextButtonOrEndButton.click();
  4998 |           }
  4999 |           await this.iDontKnowButton.click();
  5000 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  5001 |           //For 1st left nav item
  5002 |           await this.leftNavIncorrectAnswerContainer.nth(2).click();
  5003 |           await this.page.mouse.move(100, 500);
  5004 |           await this.iDontKnowButton.click();
  5005 |           await this.correctOptionButton.nth(0).click();
  5006 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  5007 |           //For 2nd left nav item
  5008 |           await this.leftNavIncorrectAnswerContainer.nth(4).click();
  5009 |           await this.page.mouse.move(100, 500);
  5010 |           await this.iDontKnowButton.click();
  5011 |           await this.correctOptionButton.nth(0).click();
  5012 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  5013 |           //For 3rd left nav item
  5014 |           await this.leftNavIncorrectAnswerContainer.nth(0).click();
  5015 |           await this.page.mouse.move(100, 500);
  5016 |           await this.iDontKnowButton.click();
  5017 |           await this.correctOptionButton.nth(0).click();
  5018 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  5019 |         }
  5020 |       } else if (typeOfTest.match(/STYCMP-Re-routing End Test scenario/i)) {
  5021 |         if (itemDetails.startsWith("Sample")) {
  5022 |           await this.correctOptionButton.nth(0).click();
  5023 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  5024 |         } else if (itemDetails.includes("Story ") || itemDetails.includes("Item")) {
  5025 |           for (let i = 1; i <= index; i++) {
  5026 |             await this.page.waitForTimeout(1000);
  5027 |             let currentItemDetails = await this.itemDetails.textContent();
```