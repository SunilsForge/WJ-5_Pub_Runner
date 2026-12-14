# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ReroutingandLeftNav/ACDFCT_Rerouting.spec.ts >>  ACDFCT Rerouting and LeftNav >> Grade 7 to Average Adult - Score Error Scenario for SSP5 Test Rerouting
- Location: src/tests/ReroutingandLeftNav/ACDFCT_Rerouting.spec.ts:8:9

# Error details

```
TimeoutError: locator.click: Timeout 60000ms exceeded.
Call log:
  - waiting for locator('//button[text()=\'I Donʼt Know\']')
    - locator resolved to <button role="radio" class="plain-button" aria-checked="false">I Donʼt Know</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div>Item 10</div> from <nav aria-label="Item navigation" class="side-nav-container expanded">…</nav> subtree intercepts pointer events
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div>Item 10</div> from <nav aria-label="Item navigation" class="side-nav-container expanded">…</nav> subtree intercepts pointer events
    - retrying click action
      - waiting 100ms
    116 × waiting for element to be visible, enabled and stable
        - element is visible, enabled and stable
        - scrolling into view if needed
        - done scrolling
        - <div>Item 10</div> from <nav aria-label="Item navigation" class="side-nav-container expanded">…</nav> subtree intercepts pointer events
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
                      - button "Begin assignment Lenora's Terry Abshire_1797262036828 for N25105A65646, Lenora" [disabled] [ref=e76]:
                        - generic [ref=e77]: N25105A65646, Lenora
                    - cell [ref=e78]:
                      - generic [ref=e79]:
                        - button "Lenora's Terry Abshire_1797262036828" [disabled] [ref=e80]
                        - button "More info" [ref=e82]
                    - cell [ref=e83]:
                      - button "90 days" [disabled] [ref=e84]
                    - cell [ref=e85]:
                      - button "● Submitted" [disabled] [ref=e86]:
                        - generic [ref=e87]: ●
                        - text: Submitted
                    - cell [ref=e88]:
                      - button "Edit Assignment" [disabled] [ref=e89]
                      - button "Add Tests" [disabled] [ref=e90]
                      - button "Assignment actions" [ref=e91]
                  - row [ref=e92] [cursor=pointer]:
                    - cell [ref=e93]:
                      - button "Begin assignment Ubaldo's Anne Heidenreich_1797261777420 for N66782A22168, Ubaldo" [disabled] [ref=e94]:
                        - generic [ref=e95]: N66782A22168, Ubaldo
                    - cell [ref=e96]:
                      - generic [ref=e97]:
                        - button "Ubaldo's Anne Heidenreich_1797261777420" [disabled] [ref=e98]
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
                      - button "Begin assignment Lois's Dr. Samantha Crist_1797261524600 for N72511A43556, Lois" [disabled] [ref=e112]:
                        - generic [ref=e113]: N72511A43556, Lois
                    - cell [ref=e114]:
                      - generic [ref=e115]:
                        - button "Lois's Dr. Samantha Crist_1797261524600" [disabled] [ref=e116]
                        - button "More info" [ref=e118]
                    - cell [ref=e119]:
                      - button "90 days" [disabled] [ref=e120]
                    - cell [ref=e121]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e122]:
                        - generic [ref=e123]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e124]:
                      - button "Edit Assignment" [disabled] [ref=e125]
                      - button "Add Tests" [disabled] [ref=e126]
                      - button "Assignment actions" [ref=e127]
                  - row [ref=e128] [cursor=pointer]:
                    - cell [ref=e129]:
                      - button "Begin assignment Nils's Mrs. Alma Reynolds_1797261004836 for N29771A75730, Nils" [disabled] [ref=e130]:
                        - generic [ref=e131]: N29771A75730, Nils
                    - cell [ref=e132]:
                      - generic [ref=e133]:
                        - button "Nils's Mrs. Alma Reynolds_1797261004836" [disabled] [ref=e134]
                        - button "More info" [ref=e136]
                    - cell [ref=e137]:
                      - button "90 days" [disabled] [ref=e138]
                    - cell [ref=e139]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e140]:
                        - generic [ref=e141]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e142]:
                      - button "Edit Assignment" [disabled] [ref=e143]
                      - button "Add Tests" [disabled] [ref=e144]
                      - button "Assignment actions" [ref=e145]
                  - row [ref=e146] [cursor=pointer]:
                    - cell [ref=e147]:
                      - button "Begin assignment Bessie's Juanita Vandervort_1797260787759 for N51254A64039, Bessie" [disabled] [ref=e148]:
                        - generic [ref=e149]: N51254A64039, Bessie
                    - cell [ref=e150]:
                      - generic [ref=e151]:
                        - button "Bessie's Juanita Vandervort_1797260787759" [disabled] [ref=e152]
                        - button "More info" [ref=e154]
                    - cell [ref=e155]:
                      - button "90 days" [disabled] [ref=e156]
                    - cell [ref=e157]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e158]:
                        - generic [ref=e159]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e160]:
                      - button "Edit Assignment" [disabled] [ref=e161]
                      - button "Add Tests" [disabled] [ref=e162]
                      - button "Assignment actions" [ref=e163]
                  - row [ref=e164] [cursor=pointer]:
                    - cell [ref=e165]:
                      - button "Begin assignment Jaylon's Sheri Bergstrom_1797260547644 for N47317A41282, Jaylon" [disabled] [ref=e166]:
                        - generic [ref=e167]: N47317A41282, Jaylon
                    - cell [ref=e168]:
                      - generic [ref=e169]:
                        - button "Jaylon's Sheri Bergstrom_1797260547644" [disabled] [ref=e170]
                        - button "More info" [ref=e172]
                    - cell [ref=e173]:
                      - button "90 days" [disabled] [ref=e174]
                    - cell [ref=e175]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e176]:
                        - generic [ref=e177]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e178]:
                      - button "Edit Assignment" [disabled] [ref=e179]
                      - button "Add Tests" [disabled] [ref=e180]
                      - button "Assignment actions" [ref=e181]
                  - row [ref=e182] [cursor=pointer]:
                    - cell [ref=e183]:
                      - button "Begin assignment Tiana's Lewis Terry_1797257907207 for N10143A33183, Tiana" [disabled] [ref=e184]:
                        - generic [ref=e185]: N10143A33183, Tiana
                    - cell [ref=e186]:
                      - generic [ref=e187]:
                        - button "Tiana's Lewis Terry_1797257907207" [disabled] [ref=e188]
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
                      - button "Begin assignment Mallory's Maria Rolfson_1797257881936 for N72927A53363, Mallory" [disabled] [ref=e202]:
                        - generic [ref=e203]: N72927A53363, Mallory
                    - cell [ref=e204]:
                      - generic [ref=e205]:
                        - button "Mallory's Maria Rolfson_1797257881936" [disabled] [ref=e206]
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
                      - button "Begin assignment Kianna's Betty Gislason_1797257660672 for N46121A66751, Kianna" [disabled] [ref=e220]:
                        - generic [ref=e221]: N46121A66751, Kianna
                    - cell [ref=e222]:
                      - generic [ref=e223]:
                        - button "Kianna's Betty Gislason_1797257660672" [disabled] [ref=e224]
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
                      - button "Begin assignment May's Johnnie Reichert_1797257613045 for N37123A1450, May" [disabled] [ref=e238]:
                        - generic [ref=e239]: N37123A1450, May
                    - cell [ref=e240]:
                      - generic [ref=e241]:
                        - button "May's Johnnie Reichert_1797257613045" [disabled] [ref=e242]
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
                      - button "Begin assignment Roselyn's Joshua Bechtelar_1797257097719 for N34068A71996, Roselyn" [disabled] [ref=e256]:
                        - generic [ref=e257]: N34068A71996, Roselyn
                    - cell [ref=e258]:
                      - generic [ref=e259]:
                        - button "Roselyn's Joshua Bechtelar_1797257097719" [disabled] [ref=e260]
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
                      - button "Begin assignment Kathryne's Troy Nikolaus_1797256865839 for N72432A3637, Kathryne" [disabled] [ref=e274]:
                        - generic [ref=e275]: N72432A3637, Kathryne
                    - cell [ref=e276]:
                      - generic [ref=e277]:
                        - button "Kathryne's Troy Nikolaus_1797256865839" [disabled] [ref=e278]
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
                      - button "Begin assignment Lora's Crystal Bailey_1797256851421 for N23138A60820, Lora" [disabled] [ref=e292]:
                        - generic [ref=e293]: N23138A60820, Lora
                    - cell [ref=e294]:
                      - generic [ref=e295]:
                        - button "Lora's Crystal Bailey_1797256851421" [disabled] [ref=e296]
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
                      - button "Begin assignment Telly's Leonard Daniel_1797256406971 for N33012A87120, Telly" [disabled] [ref=e310]:
                        - generic [ref=e311]: N33012A87120, Telly
                    - cell [ref=e312]:
                      - generic [ref=e313]:
                        - button "Telly's Leonard Daniel_1797256406971" [disabled] [ref=e314]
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
                      - button "Begin assignment Javier's Drew Lebsack_1797256522601 for N96178A86758, Javier" [disabled] [ref=e328]:
                        - generic [ref=e329]: N96178A86758, Javier
                    - cell [ref=e330]:
                      - generic [ref=e331]:
                        - button "Javier's Drew Lebsack_1797256522601" [disabled] [ref=e332]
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
                      - button "Begin assignment Amely's Roderick Tillman_1797256098252 for N86251A32730, Amely" [disabled] [ref=e346]:
                        - generic [ref=e347]: N86251A32730, Amely
                    - cell [ref=e348]:
                      - generic [ref=e349]:
                        - button "Amely's Roderick Tillman_1797256098252" [disabled] [ref=e350]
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
                      - button "Begin assignment Abraham's Gloria Abshire_1797255763250 for N5566A32352, Abraham" [disabled] [ref=e364]:
                        - generic [ref=e365]: N5566A32352, Abraham
                    - cell [ref=e366]:
                      - generic [ref=e367]:
                        - button "Abraham's Gloria Abshire_1797255763250" [disabled] [ref=e368]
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
                      - button "Begin assignment Kamren's Reginald Gutkowski Jr._1797255504432 for N55885A70138, Kamren" [disabled] [ref=e382]:
                        - generic [ref=e383]: N55885A70138, Kamren
                    - cell [ref=e384]:
                      - generic [ref=e385]:
                        - button "Kamren's Reginald Gutkowski Jr._1797255504432" [disabled] [ref=e386]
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
                      - button "Begin assignment Madeline's Blanche Wiza Jr._1797255320857 for N49234A10288, Madeline" [disabled] [ref=e400]:
                        - generic [ref=e401]: N49234A10288, Madeline
                    - cell [ref=e402]:
                      - generic [ref=e403]:
                        - button "Madeline's Blanche Wiza Jr._1797255320857" [disabled] [ref=e404]
                        - button "More info" [ref=e406]
                    - cell [ref=e407]:
                      - button "90 days" [disabled] [ref=e408]
                    - cell [ref=e409]:
                      - button "● Submitted" [disabled] [ref=e410]:
                        - generic [ref=e411]: ●
                        - text: Submitted
                    - cell [ref=e412]:
                      - button "Edit Assignment" [disabled] [ref=e413]
                      - button "Add Tests" [disabled] [ref=e414]
                      - button "Assignment actions" [ref=e415]
                  - row [ref=e416] [cursor=pointer]:
                    - cell [ref=e417]:
                      - button "Begin assignment Gerson's Tanya Okuneva_1797254974837 for N56003A39712, Gerson" [disabled] [ref=e418]:
                        - generic [ref=e419]: N56003A39712, Gerson
                    - cell [ref=e420]:
                      - generic [ref=e421]:
                        - button "Gerson's Tanya Okuneva_1797254974837" [disabled] [ref=e422]
                        - button "More info" [ref=e424]
                    - cell [ref=e425]:
                      - button "90 days" [disabled] [ref=e426]
                    - cell [ref=e427]:
                      - button "● Submitted" [disabled] [ref=e428]:
                        - generic [ref=e429]: ●
                        - text: Submitted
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
  3802 |             const handleReroute = async (nthIndices, expectedNextText, maxLoopItems) => {
  3803 |               for (const nthIndex of nthIndices) {
  3804 |                 await this.leftNavAllItems.nth(nthIndex).click();
  3805 |                 await this.page.mouse.move(300, 600);
  3806 |                 await this.nextAndEndTestButton.hover();
  3807 |                 await this.page.waitForTimeout(1000);
  3808 |                 await this.iDontKnowButton.click();
  3809 |                 await this.correctOptionButton.nth(0).click();
  3810 |                 if (await this.continueButton.isVisible()) {
  3811 |                   await expect.soft(this.itemDetails1).toHaveText("Test Routing Change");
  3812 |                   await this.continueButton.click();
  3813 |                 }
  3814 |               }
  3815 |               if (await this.nextText.isVisible()) {
  3816 |                 await expect.soft(this.nextText).toHaveText(expectedNextText);
  3817 |               } else if (/^End Test$/i.test(expectedNextText)) {
  3818 |                 return;
  3819 |               }
  3820 |               await this.plainNextButtonOrEndButton.click();
  3821 |               await this.page.waitForTimeout(2000);
  3822 |               for (let i = 1; i <= maxLoopItems;) {
  3823 |                 let currentItemDetails = (await this.itemDetails.textContent())?.trim() || "";
  3824 |                if (/^(?!.*(Sample|Introduction|Presentation)).*Item/i.test(currentItemDetails)) {
  3825 |                   await this.iDontKnowButton.click();
  3826 |                   if (i === maxLoopItems) break;
  3827 |                   await this.plainNextButtonOrEndButton.click();
  3828 |                   await this.page.waitForTimeout(1000);
  3829 |                   i++;
  3830 |                 } else if (testStemForm?.match(/SPAREL.W5NV/) && /(Introduction|Presentation)/i.test(currentItemDetails)) {
  3831 |                   await this.videoPlayButton.click();
  3832 |                   await this.plainNextButtonOrEndButton.click();
  3833 |                   await this.page.waitForTimeout(1000);
  3834 |                 } else if (/(Introduction|Presentation)/i.test(currentItemDetails)) {
  3835 |                   await this.page.waitForTimeout(1000);
  3836 |                   await this.plainNextButtonOrEndButton.click();
  3837 |                   await this.page.waitForTimeout(1000);
  3838 |                 } else if (/^Sample/.test(currentItemDetails)) {
  3839 |                   await this.page.waitForTimeout(1000);
  3840 |                   await this.correctOptionButton.nth(0).click();
  3841 |                   await this.plainNextButtonOrEndButton.click();
  3842 |                   await this.page.waitForTimeout(1000);
  3843 |                 }
  3844 |               }
  3845 |             }
  3846 |              if (typeOfTest.match(/SPAREL-Re-routing End Test scenario/i)) {
  3847 |               let rerouteMap;
  3848 |               if (testStemForm === "SPAREL.W5PA") {
  3849 |               rerouteMap = {
  3850 |                 SSP1: { indices: [13], label: "Sample Item C, Trial 1", count: 4 },
  3851 |                 SSP2: { indices: [27], label: "Item 21", count: 4 },
  3852 |               };
  3853 |             }
  3854 |             else if (testStemForm === "SPAREL.W5NV") {
  3855 |               rerouteMap = {
  3856 |                 SSP1: { indices: [14], label: "Sample Item C, Trial 1", count: 4 },
  3857 |                 SSP2: { indices: [28], label: "Item 21", count: 4 },
  3858 |               };
  3859 |             }
  3860 |             if (rerouteMap) {
  3861 |               for (const key in rerouteMap) {
  3862 |                 if (typeOfTest.match(new RegExp(key, "i"))) {
  3863 |                   const { indices, label, count } = rerouteMap[key];
  3864 |                   await handleReroute(indices, label, count);
  3865 |                   break;
  3866 |                 }
  3867 |               }
  3868 |             } 
  3869 |           }
  3870 |             incorrectCount++;
  3871 |           } else {
  3872 |             await this.iDontKnowButton.click();
  3873 |             incorrectCount++;
  3874 |           }
  3875 |         }
  3876 |       } 
  3877 |       else if (typeOfTest.match(/Score Error Scenario/i)) {
  3878 |         if (testStemForm?.match(/SPAREL.W5NV/) && (itemDetails.startsWith("Introduction"))) {
  3879 |           await this.videoPlayButton.click();
  3880 |           await this.waitTillVideoIsComplete();
  3881 |         } else if (itemDetails.startsWith("Introduction")) {
  3882 |         } else if (itemDetails.startsWith("Sample")) {
  3883 |           await this.page.waitForTimeout(1000);
  3884 |           await this.correctOptionButton.nth(0).click();
  3885 |         } else if (itemDetails.startsWith("Item")) {
  3886 |           for (let i = 1; i < incorrectIndex; i++) {
  3887 |             let currentItemDetails = await this.itemDetails.textContent();
  3888 |             if (testStemForm?.match(/SPAREL.W5NV/) && (currentItemDetails.startsWith("Introduction"))) {
  3889 |               await this.videoPlayButton.click();
  3890 |               await this.waitTillVideoIsComplete();
  3891 |             } else if (currentItemDetails.startsWith("Introduction")) {
  3892 |               await this.page.waitForTimeout(2000);
  3893 |               await this.plainNextButtonOrEndButton.click();
  3894 |               await this.page.waitForTimeout(1000);
  3895 |             } else if (currentItemDetails.startsWith("Sample")) {
  3896 |               await this.page.waitForTimeout(2000);
  3897 |               await this.correctOptionButton.nth(0).click();
  3898 |               await this.plainNextButtonOrEndButton.click();
  3899 |             } else if (currentItemDetails.startsWith("Item")) {
  3900 |               await this.page.waitForTimeout(2000);
  3901 |               await this.iDontKnowButton.waitFor({ state: "visible", timeout: 15000 });
> 3902 |               await this.iDontKnowButton.click();
       |                                          ^ TimeoutError: locator.click: Timeout 60000ms exceeded.
  3903 |               await this.plainNextButtonOrEndButton.waitFor({ state: "visible" })
  3904 |               await this.plainNextButtonOrEndButton.click();
  3905 |             }
  3906 |           }
  3907 |           await this.addTestFromMainNavgation("Letter-Pattern Matching");
  3908 |           await this.page.waitForTimeout(1000);
  3909 |           for (let j = 1; j <= 5; j++) {
  3910 |             let currentItemDetails = await this.itemDetails.textContent();
  3911 |             if (currentItemDetails.includes("Introduction")) {
  3912 |               await this.page.waitForTimeout(1000);
  3913 |               await this.plainNextButtonOrEndButton.click();
  3914 |               await this.page.waitForTimeout(1000);
  3915 |             } else if (currentItemDetails.startsWith("Sample")) {
  3916 |               await this.page.waitForTimeout(1000);
  3917 |               await this.iDontKnowButton.click();
  3918 |               await this.plainNextButtonOrEndButton.click();
  3919 |               await this.page.waitForTimeout(1000);
  3920 |             }
  3921 |           }
  3922 |           await this.endSessionForScoreErrorCheck(examinee_ID, browser, testName);
  3923 |           await this.page.waitForTimeout(1000);
  3924 |           await expect(this.iDontKnowButton).toBeVisible();
  3925 |           await this.page.mouse.move(0, 0);
  3926 |           await this.page.waitForTimeout(1000);
  3927 |           await this.iDontKnowButton.click();
  3928 |           await this.plainNextButtonOrEndButton.click();
  3929 |           return;
  3930 |         }
  3931 |          } else if (typeOfTest.match(/CALC Sample End Test scenario/i)) { 
  3932 |         if (itemDetails.match("Sample Item A")) {
  3933 |           await this.correctOptionButton.nth(0).click();
  3934 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  3935 |         } else if (itemDetails.match("Sample Item B")) {
  3936 |           await this.correctOptionButton.nth(0).click();
  3937 |           await expect.soft(this.nextText).toHaveText("Introduction 2");
  3938 |           await this.leftNavCorrectAnswerContainer.nth(1).click();
  3939 |           await this.correctOptionButton.nth(0).click();
  3940 |           await this.iDontKnowButton.click();
  3941 |           await expect.soft(this.itemDetails1).toHaveText("Test Routing Change");
  3942 |           await this.continueButton.click();
  3943 |           await this.plainNextButtonOrEndButton.click();
  3944 |           await expect.soft(this.plainNextButtonOrEndButton).toHaveText("End Test");
  3945 |         }
  3946 |       } else if (typeOfTest.match(/CALC Sample item Correct and then Incorrect scenario for SSP1/i)) {//related to bug 28260
  3947 |         if (itemDetails.includes("Sample")) {
  3948 |           await this.correctOptionButton.nth(0).click();
  3949 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  3950 |         } else if (itemDetails.match("Item 1")) {
  3951 |           await this.correctOptionButton.nth(0).click();
  3952 |           await expect.soft(this.nextText).toHaveText(`Item 2`);
  3953 |           await this.plainNextButtonOrEndButton.click();
  3954 |           await this.leftNavCorrectAnswerContainer.nth(1).click();
  3955 |           await this.correctOptionButton.nth(0).click();
  3956 |           await this.iDontKnowButton.click();
  3957 |           await expect.soft(this.itemDetails1).toHaveText("Test Routing Change");
  3958 |           await this.continueButton.click();
  3959 |           await expect.soft(this.nextText).toHaveText(`Item 2`);
  3960 |           await this.plainNextButtonOrEndButton.click();
  3961 |           for (let i = 1; i < logicIndex; i++) {
  3962 |             await this.iDontKnowButton.click();
  3963 |             await this.page.waitForTimeout(1000);
  3964 |             await this.plainNextButtonOrEndButton.click();
  3965 |             await this.page.waitForTimeout(1000);
  3966 |           }
  3967 |           await this.iDontKnowButton.click();
  3968 |         }
  3969 |       }
  3970 |       else {
  3971 |         throw new Error(
  3972 |           `The ${typeOfTest} didnt match with any of the conditions provided`
  3973 |         );
  3974 |       }
  3975 |       await this.plainNextButtonOrEndButton.click();
  3976 |       if (
  3977 |         (await this.plainNextButtonOrEndButton.textContent()) === "End Test"
  3978 |       ) {
  3979 |         break;
  3980 |       }
  3981 | 
  3982 |     }
  3983 |   }
  3984 | 
  3985 | 
  3986 |   async clickCorrectOption() {
  3987 |     try {
  3988 |       await this.correctOptionButton.nth(0).click();
  3989 |       await this.plainNextButtonOrEndButton.waitFor({
  3990 |         state: "visible",
  3991 |         timeout: 80000,
  3992 |       });
  3993 |     } catch (error) {
  3994 |       console.error(`Not able to click on the Correct Options ${error}`);
  3995 |     }
  3996 |   }
  3997 | 
  3998 |   async reviewMethodForSSP1(index:number){
  3999 | 
  4000 |     for (let i = 1; i <= index; i++) {
  4001 |             await this.reviewFlaggedItemsButton.click();
  4002 |             await this.closeNotes.click();
```