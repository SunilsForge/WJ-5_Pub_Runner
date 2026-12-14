# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ReroutingandLeftNav/SENREP_Rerouting.spec.ts >>  SENREP Rerouting and LeftNav >> Grades 3 to 4 - Rerouting End Test scenario for SSP4 Test Rerouting
- Location: src/tests/ReroutingandLeftNav/SENREP_Rerouting.spec.ts:10:5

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
              - heading "Hello 62Pw Aut25AH" [level=2] [ref=e8]:
                - generic [ref=e9]: Hello
                - button "62Pw Aut25AH" [ref=e10] [cursor=pointer]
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
                      - button "Begin assignment Manley's Emmett Harvey II_1797258188085 for N42807A13471, Manley" [disabled] [ref=e76]:
                        - generic [ref=e77]: N42807A13471, Manley
                    - cell [ref=e78]:
                      - generic [ref=e79]:
                        - button "Manley's Emmett Harvey II_1797258188085" [disabled] [ref=e80]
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
                      - button "Begin assignment Camille's Jimmy Lesch Jr._1797257990880 for N10408A87381, Camille" [disabled] [ref=e94]:
                        - generic [ref=e95]: N10408A87381, Camille
                    - cell [ref=e96]:
                      - generic [ref=e97]:
                        - button "Camille's Jimmy Lesch Jr._1797257990880" [disabled] [ref=e98]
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
                      - button "Begin assignment Bertram's Susie Heathcote-Weimann_1797256944134 for N43602A65225, Bertram" [disabled] [ref=e112]:
                        - generic [ref=e113]: N43602A65225, Bertram
                    - cell [ref=e114]:
                      - generic [ref=e115]:
                        - button "Bertram's Susie Heathcote-Weimann_1797256944134" [disabled] [ref=e116]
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
                      - button "Begin assignment Lavada's Dr. Joe Powlowski_1797256634021 for N68105A64562, Lavada" [disabled] [ref=e130]:
                        - generic [ref=e131]: N68105A64562, Lavada
                    - cell [ref=e132]:
                      - generic [ref=e133]:
                        - button "Lavada's Dr. Joe Powlowski_1797256634021" [disabled] [ref=e134]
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
                      - button "Begin assignment Juwan's Terence Kuvalis_1797256631527 for N75964A88627, Juwan" [disabled] [ref=e148]:
                        - generic [ref=e149]: N75964A88627, Juwan
                    - cell [ref=e150]:
                      - generic [ref=e151]:
                        - button "Juwan's Terence Kuvalis_1797256631527" [disabled] [ref=e152]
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
                      - button "Begin assignment Jerome's Carole O'Conner V_1797256210355 for N62818A46378, Jerome" [disabled] [ref=e166]:
                        - generic [ref=e167]: N62818A46378, Jerome
                    - cell [ref=e168]:
                      - generic [ref=e169]:
                        - button "Jerome's Carole O'Conner V_1797256210355" [disabled] [ref=e170]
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
                      - button "Begin assignment Toney's Betty Paucek_1797256138923 for N10503A40238, Toney" [disabled] [ref=e184]:
                        - generic [ref=e185]: N10503A40238, Toney
                    - cell [ref=e186]:
                      - generic [ref=e187]:
                        - button "Toney's Betty Paucek_1797256138923" [disabled] [ref=e188]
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
                      - button "Begin assignment Garth's Johnnie Russel PhD_1797255885718 for N90505A74671, Garth" [disabled] [ref=e202]:
                        - generic [ref=e203]: N90505A74671, Garth
                    - cell [ref=e204]:
                      - generic [ref=e205]:
                        - button "Garth's Johnnie Russel PhD_1797255885718" [disabled] [ref=e206]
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
                      - button "Begin assignment Brooklyn's Dr. Cathy Daugherty_1797255723724 for N41403A53595, Brooklyn" [disabled] [ref=e220]:
                        - generic [ref=e221]: N41403A53595, Brooklyn
                    - cell [ref=e222]:
                      - generic [ref=e223]:
                        - button "Brooklyn's Dr. Cathy Daugherty_1797255723724" [disabled] [ref=e224]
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
                      - button "Begin assignment Lacy's Inez Bergnaum_1797255649173 for N27343A63216, Lacy" [disabled] [ref=e238]:
                        - generic [ref=e239]: N27343A63216, Lacy
                    - cell [ref=e240]:
                      - generic [ref=e241]:
                        - button "Lacy's Inez Bergnaum_1797255649173" [disabled] [ref=e242]
                        - button "More info" [ref=e244]
                    - cell [ref=e245]:
                      - button "90 days" [disabled] [ref=e246]
                    - cell [ref=e247]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=e248]:
                        - generic [ref=e249]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=e250]:
                      - button "Edit Assignment" [disabled] [ref=e251]
                      - button "Add Tests" [disabled] [ref=e252]
                      - button "Assignment actions" [ref=e253]
                  - row [ref=e254] [cursor=pointer]:
                    - cell [ref=e255]:
                      - button "Begin assignment Mozelle's Sarah Reichert_1790854093168 for N29754A96500, Mozelle" [disabled] [ref=e256]:
                        - generic [ref=e257]: N29754A96500, Mozelle
                    - cell [ref=e258]:
                      - generic [ref=e259]:
                        - button "Mozelle's Sarah Reichert_1790854093168" [disabled] [ref=e260]
                        - button "More info" [ref=e262]
                    - cell [ref=e263]:
                      - button "16 days" [disabled] [ref=e264]
                    - cell [ref=e265]:
                      - button "● In Progress" [disabled] [ref=e266]:
                        - generic [ref=e267]: ●
                        - text: In Progress
                    - cell [ref=e268]:
                      - button "Edit Assignment" [disabled] [ref=e269]
                      - button "Add Tests" [disabled] [ref=e270]
                      - button "Assignment actions" [ref=e271]
                  - row [ref=e272] [cursor=pointer]:
                    - cell [ref=e273]:
                      - button "Begin assignment Peggie's Lois Goyette_1790853757551 for N82598A20523, Peggie" [disabled] [ref=e274]:
                        - generic [ref=e275]: N82598A20523, Peggie
                    - cell [ref=e276]:
                      - generic [ref=e277]:
                        - button "Peggie's Lois Goyette_1790853757551" [disabled] [ref=e278]
                        - button "More info" [ref=e280]
                    - cell [ref=e281]:
                      - button "16 days" [disabled] [ref=e282]
                    - cell [ref=e283]:
                      - button "● In Progress" [disabled] [ref=e284]:
                        - generic [ref=e285]: ●
                        - text: In Progress
                    - cell [ref=e286]:
                      - button "Edit Assignment" [disabled] [ref=e287]
                      - button "Add Tests" [disabled] [ref=e288]
                      - button "Assignment actions" [ref=e289]
                  - row [ref=e290] [cursor=pointer]:
                    - cell [ref=e291]:
                      - button "Begin assignment Randi's Violet Mertz_1790853464194 for N96649A38728, Randi" [disabled] [ref=e292]:
                        - generic [ref=e293]: N96649A38728, Randi
                    - cell [ref=e294]:
                      - generic [ref=e295]:
                        - button "Randi's Violet Mertz_1790853464194" [disabled] [ref=e296]
                        - button "More info" [ref=e298]
                    - cell [ref=e299]:
                      - button "16 days" [disabled] [ref=e300]
                    - cell [ref=e301]:
                      - button "● In Progress" [disabled] [ref=e302]:
                        - generic [ref=e303]: ●
                        - text: In Progress
                    - cell [ref=e304]:
                      - button "Edit Assignment" [disabled] [ref=e305]
                      - button "Add Tests" [disabled] [ref=e306]
                      - button "Assignment actions" [ref=e307]
                  - row [ref=e308] [cursor=pointer]:
                    - cell [ref=e309]:
                      - button "Begin assignment Gerda's Candice Tremblay_1790852738392 for N3810A89912, Gerda" [disabled] [ref=e310]:
                        - generic [ref=e311]: N3810A89912, Gerda
                    - cell [ref=e312]:
                      - generic [ref=e313]:
                        - button "Gerda's Candice Tremblay_1790852738392" [disabled] [ref=e314]
                        - button "More info" [ref=e316]
                    - cell [ref=e317]:
                      - button "16 days" [disabled] [ref=e318]
                    - cell [ref=e319]:
                      - button "● In Progress" [disabled] [ref=e320]:
                        - generic [ref=e321]: ●
                        - text: In Progress
                    - cell [ref=e322]:
                      - button "Edit Assignment" [disabled] [ref=e323]
                      - button "Add Tests" [disabled] [ref=e324]
                      - button "Assignment actions" [ref=e325]
                  - row [ref=e326] [cursor=pointer]:
                    - cell [ref=e327]:
                      - button "Begin assignment Bertrand's Henrietta Mitchell_1790852518545 for N59031A60798, Bertrand" [disabled] [ref=e328]:
                        - generic [ref=e329]: N59031A60798, Bertrand
                    - cell [ref=e330]:
                      - generic [ref=e331]:
                        - button "Bertrand's Henrietta Mitchell_1790852518545" [disabled] [ref=e332]
                        - button "More info" [ref=e334]
                    - cell [ref=e335]:
                      - button "16 days" [disabled] [ref=e336]
                    - cell [ref=e337]:
                      - button "● In Progress" [disabled] [ref=e338]:
                        - generic [ref=e339]: ●
                        - text: In Progress
                    - cell [ref=e340]:
                      - button "Edit Assignment" [disabled] [ref=e341]
                      - button "Add Tests" [disabled] [ref=e342]
                      - button "Assignment actions" [ref=e343]
                  - row [ref=e344] [cursor=pointer]:
                    - cell [ref=e345]:
                      - button "Begin assignment Thalia's Ray Kuhic_1790852255810 for N34413A31666, Thalia" [disabled] [ref=e346]:
                        - generic [ref=e347]: N34413A31666, Thalia
                    - cell [ref=e348]:
                      - generic [ref=e349]:
                        - button "Thalia's Ray Kuhic_1790852255810" [disabled] [ref=e350]
                        - button "More info" [ref=e352]
                    - cell [ref=e353]:
                      - button "—" [disabled] [ref=e354]
                    - cell [ref=e355]:
                      - button "● Not Started" [disabled] [ref=e356]:
                        - generic [ref=e357]: ●
                        - text: Not Started
                    - cell [ref=e358]:
                      - button "Edit Assignment" [disabled] [ref=e359]
                      - button "Add Tests" [disabled] [ref=e360]
                      - button "Assignment actions" [ref=e361]
                  - row [ref=e362] [cursor=pointer]:
                    - cell [ref=e363]:
                      - button "Begin assignment Kristin's Allan Gulgowski_1790850889373 for N18556A12182, Kristin" [disabled] [ref=e364]:
                        - generic [ref=e365]: N18556A12182, Kristin
                    - cell [ref=e366]:
                      - generic [ref=e367]:
                        - button "Kristin's Allan Gulgowski_1790850889373" [disabled] [ref=e368]
                        - button "More info" [ref=e370]
                    - cell [ref=e371]:
                      - button "16 days" [disabled] [ref=e372]
                    - cell [ref=e373]:
                      - button "● In Progress" [disabled] [ref=e374]:
                        - generic [ref=e375]: ●
                        - text: In Progress
                    - cell [ref=e376]:
                      - button "Edit Assignment" [disabled] [ref=e377]
                      - button "Add Tests" [disabled] [ref=e378]
                      - button "Assignment actions" [ref=e379]
                  - row [ref=e380] [cursor=pointer]:
                    - cell [ref=e381]:
                      - button "Begin assignment Selmer's Oliver Schmitt_1790850502103 for N62918A32926, Selmer" [disabled] [ref=e382]:
                        - generic [ref=e383]: N62918A32926, Selmer
                    - cell [ref=e384]:
                      - generic [ref=e385]:
                        - button "Selmer's Oliver Schmitt_1790850502103" [disabled] [ref=e386]
                        - button "More info" [ref=e388]
                    - cell [ref=e389]:
                      - button "16 days" [disabled] [ref=e390]
                    - cell [ref=e391]:
                      - button "● In Progress" [disabled] [ref=e392]:
                        - generic [ref=e393]: ●
                        - text: In Progress
                    - cell [ref=e394]:
                      - button "Edit Assignment" [disabled] [ref=e395]
                      - button "Add Tests" [disabled] [ref=e396]
                      - button "Assignment actions" [ref=e397]
                  - row [ref=e398] [cursor=pointer]:
                    - cell [ref=e399]:
                      - button "Begin assignment Zachery's Lori Lockman_1790850473314 for N19730A85755, Zachery" [disabled] [ref=e400]:
                        - generic [ref=e401]: N19730A85755, Zachery
                    - cell [ref=e402]:
                      - generic [ref=e403]:
                        - button "Zachery's Lori Lockman_1790850473314" [disabled] [ref=e404]
                        - button "More info" [ref=e406]
                    - cell [ref=e407]:
                      - button "16 days" [disabled] [ref=e408]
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
                      - button "Begin assignment Felix's Janie Jakubowski-Lind_1790850222276 for N94551A67670, Felix" [disabled] [ref=e418]:
                        - generic [ref=e419]: N94551A67670, Felix
                    - cell [ref=e420]:
                      - generic [ref=e421]:
                        - button "Felix's Janie Jakubowski-Lind_1790850222276" [disabled] [ref=e422]
                        - button "More info" [ref=e424]
                    - cell [ref=e425]:
                      - button "16 days" [disabled] [ref=e426]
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
            - generic [ref=e544]:
              - heading "Notifications Center" [level=2] [ref=e552]
              - generic [ref=e553]:
                - heading "Resources" [level=3] [ref=e560]
                - list [ref=e561]:
                  - listitem [ref=e562]:
                    - button [ref=e563] [cursor=pointer]:
                      - heading "Riverside Learn" [level=4] [ref=e564]
                  - listitem [ref=e568]:
                    - button [ref=e569] [cursor=pointer]:
                      - heading "Onboarding Tutorial Videos" [level=4] [ref=e570]
                  - listitem [ref=e574]:
                    - button [ref=e575] [cursor=pointer]:
                      - heading "Quick Reference Guides" [level=4] [ref=e576]
                - button "View All" [ref=e581] [cursor=pointer]
      - contentinfo [ref=e582]:
        - generic [ref=e583]: Footer region,
        - link [ref=e584] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=e585]
        - generic [ref=e586]:
          - link [ref=e587] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=e588]
          - link [ref=e589] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=e590]
          - link [ref=e591] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=e592]
          - link [ref=e593] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=e594]
        - generic [ref=e595]:
          - button "Leave Feedback" [ref=e596] [cursor=pointer]
          - generic [aria-hidden] [ref=e597]: "|"
          - link "Terms of Use" [ref=e598] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=e599]: "|"
          - link "Privacy Policy" [ref=e600] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=e601]: Footer region end
```

# Test source

```ts
  4500 |               await this.correctOptionButton.nth(0).click();
  4501 |               await this.plainNextButtonOrEndButton.click();
  4502 |             } else if (currentItemDetails.includes("Item") || currentItemDetails.endsWith("Presentation") || currentItemDetails.match(new RegExp(`Block\\s+[A-Z],\\s+Item\\s+\\d+`)) || currentItemDetails.match(new RegExp(`Story\\s+\\d+,\\s+Item\\s+\\d+`))) {
  4503 |               await this.page.waitForTimeout(1000);
  4504 |               if (currentItemDetails.endsWith("Presentation")) {
  4505 |                 if (testStemForm.match('PARCMP.W5PA')) {
  4506 |                   await this.examineeCursorButton.click();
  4507 |                   await this.doneButton.click();
  4508 |                 }
  4509 |                 await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4510 |                 await this.page.waitForTimeout(500);
  4511 |                 await this.plainNextButtonOrEndButton.click();
  4512 |               } else {
  4513 |                 await this.page.waitForTimeout(2000);
  4514 |                 await this.iDontKnowButton.click();
  4515 |                 await this.plainNextButtonOrEndButton.waitFor({ state: "visible" })
  4516 |                 await this.plainNextButtonOrEndButton.click();
  4517 |               }
  4518 |             }
  4519 |           }
  4520 |           await this.addTestFromMainNavgation("Letter-Pattern Matching");
  4521 |           await this.page.waitForTimeout(1000);
  4522 |           for (let j = 1; j <= 5; j++) {
  4523 |             let currentItemDetails = await this.itemDetails.textContent();
  4524 |             if (currentItemDetails.includes("Introduction")) {
  4525 |               await this.page.waitForTimeout(1000);
  4526 |               await this.plainNextButtonOrEndButton.click();
  4527 |               await this.page.waitForTimeout(1000);
  4528 |             } else if (currentItemDetails.startsWith("Sample")) {
  4529 |               await this.page.waitForTimeout(1000);
  4530 |               await this.iDontKnowButton.click();
  4531 |               await this.plainNextButtonOrEndButton.click();
  4532 |               await this.page.waitForTimeout(1000);
  4533 |             }
  4534 |           }
  4535 |           await this.endSessionForScoreErrorCheck(examinee_ID, browser, testName);
  4536 |           await this.iDontKnowButton.waitFor({ state: "visible" });
  4537 |           await this.iDontKnowButton.dispatchEvent("click");
  4538 |           await this.plainNextButtonOrEndButton.click();
  4539 |           return;
  4540 |         } else if (testStemForm === "VAL.W5PA") {
  4541 |           const itemWrapper = this.page.locator("//div[@class='option-wrapper']/button");
  4542 |           // Number of clicks per story
  4543 |           const storyClickCounts: Record<string, number> = {
  4544 |             "Story 1": 4,
  4545 |           };
  4546 |           const storyKey = Object.keys(storyClickCounts).find((story) =>
  4547 |             itemDetails.startsWith(story)
  4548 |           );
  4549 | 
  4550 |           if (storyKey) {
  4551 |             const count = storyClickCounts[storyKey];
  4552 | 
  4553 |             for (let i = 0; i < count; i++) {
  4554 |               await itemWrapper.nth(i).click();
  4555 |             }
  4556 |           }
  4557 |           await this.addTestFromMainNavgation("Letter-Pattern Matching");
  4558 |           await this.page.waitForTimeout(1000);
  4559 |           for (let j = 1; j <= 5; j++) {
  4560 |             let currentItemDetails = await this.itemDetails.textContent();
  4561 |             if (currentItemDetails.includes("Introduction")) {
  4562 |               await this.page.waitForTimeout(1000);
  4563 |               await this.plainNextButtonOrEndButton.click();
  4564 |               await this.page.waitForTimeout(1000);
  4565 |             } else if (currentItemDetails.startsWith("Sample")) {
  4566 |               await this.page.waitForTimeout(1000);
  4567 |               await this.iDontKnowButton.click();
  4568 |               await this.plainNextButtonOrEndButton.click();
  4569 |               await this.page.waitForTimeout(1000);
  4570 |             }
  4571 |           }
  4572 |           await this.endSessionForScoreErrorCheck(examinee_ID, browser, testName);
  4573 |           await itemWrapper.nth(4).click();
  4574 |           await this.plainNextButtonOrEndButton.click();
  4575 |           return;
  4576 |         }
  4577 |       }  else if (typeOfTest.match(/Rerouting End Test scenario/i)) {
  4578 |         if ((testStemForm.match(/BLKROT.W5PA|BLKROT.W5NV/) && /^Introduction (1|2|4)/.test(itemDetails)) || (testStemForm.match(/MATRCZ.W5PA|MATRCZ.W5NV/) && itemDetails.startsWith("Introduction"))) {
  4579 |           await this.activateTabletControlButton.click();
  4580 |           await this.videoPlayButton.click();
  4581 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4582 |         } else if ((testStemForm.match(/VAL.W5PA/) && itemDetails.startsWith("Introduction"))) {
  4583 |           await this.examineeContentImg.hover();
  4584 |         } else if (itemDetails.startsWith("Sample")) {
  4585 |           await this.correctOptionButton.nth(0).click();
  4586 |           await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4587 |         } else if (itemDetails.includes("Item")) {
  4588 |            for (let i = 1; i <= logicIndex; i++) {
  4589 |             await this.correctOptionButton.nth(0).click();
  4590 |             await this.page.waitForTimeout(2000);
  4591 |             await this.plainNextButtonOrEndButton.click();
  4592 |             await this.page.waitForTimeout(1000);
  4593 |           } if (testStemForm.match(/ORLSMP.W5PA/) && itemDetails.startsWith("Introduction")) {
  4594 |             await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4595 |             await this.plainNextButtonOrEndButton.click();
  4596 |           }
  4597 |           for (let j = 1; j < logicIndex; j++) {
  4598 |             await this.iDontKnowButton.click();
  4599 |             await this.page.waitForTimeout(2000);
> 4600 |             await this.plainNextButtonOrEndButton.click();
       |                                                   ^ TimeoutError: locator.click: Timeout 60000ms exceeded.
  4601 |           }
  4602 |           await this.iDontKnowButton.click();
  4603 |           await this.leftNavIncorrectAnswerContainer.nth(2).click();
  4604 |           await this.page.mouse.move(300, 800);
  4605 |           await this.iDontKnowButton.click();
  4606 |           await this.correctOptionButton.nth(0).click();
  4607 |           await expect.soft(this.itemDetails1).toHaveText("Test Routing Change");
  4608 |           await this.continueButton.click();
  4609 |           await this.plainNextButtonOrEndButton.click();
  4610 |           for (let k = 1; k < index; k++) {
  4611 |             await this.iDontKnowButton.click();
  4612 |             await this.plainNextButtonOrEndButton.click();
  4613 |           }
  4614 |           await this.iDontKnowButton.click();
  4615 |         } else if (testStemForm === "VAL.W5PA") {
  4616 |           const itemWrapper = this.page.locator("//div[@class='option-wrapper']/button");
  4617 |           // Number of clicks per story
  4618 |           const storyClickCounts: Record<string, number> = {
  4619 |             "Story 1": 4,
  4620 |             "Story 2": 4,
  4621 |           };
  4622 |           const storyKey = Object.keys(storyClickCounts).find((story) =>
  4623 |             itemDetails.startsWith(story)
  4624 |           );
  4625 | 
  4626 |           if (storyKey) {
  4627 |             const count = storyClickCounts[storyKey];
  4628 | 
  4629 |             for (let i = 0; i < count; i++) {
  4630 |               if (storyKey === "Story 2" && i === 3) {
  4631 |                 // Handling for Story 2, 4th click
  4632 |                 await itemWrapper.nth(i).click();
  4633 |                 await this.leftNavBlockContainer.nth(0).click();
  4634 |                 await this.page.mouse.move(300, 800);
  4635 |                 await this.leftNavAllItems.nth(0).click();
  4636 |                 await itemWrapper.nth(4).click();
  4637 |                 await expect.soft(this.itemDetails1).toHaveText("Test Routing Change");
  4638 |                 await this.continueButton.click();
  4639 |               } else {
  4640 |                 await itemWrapper.nth(i).click();
  4641 |               }
  4642 |             }
  4643 |           }
  4644 |         }
  4645 |       }else if (typeOfTest.match(/VWKMEM Review mode Verification scenario/i)) {
  4646 |         for (let i = 1; i <= index; i++) {
  4647 |           await this.page.waitForTimeout(5000);
  4648 |           let itemDetails = await this.itemDetails.textContent();
  4649 |           if (itemDetails.toLowerCase().includes("video")) {
  4650 |             await this.videoPlayButton.click();
  4651 |             await this.waitTillVideoIsComplete();
  4652 |             await this.plainNextButtonOrEndButton.waitFor({ state: "visible" });
  4653 |             await this.plainNextButtonOrEndButton.click();
  4654 |           } else if (itemDetails.match(/Sample Item (A|B) Presentation, Trial 1/i)) {
  4655 |             await this.page.waitForTimeout(2000);
  4656 |             await this.plainNextButtonOrEndButton.click();
  4657 |           } else if (itemDetails.match(/Sample Item (A|B) Response, Trial 1/i)) {
  4658 |             await this.page.waitForTimeout(2000);
  4659 |             await this.correctOptionButton.nth(0).click();
  4660 |             await this.page.waitForTimeout(2000);
  4661 |             await this.plainNextButtonOrEndButton.click();
  4662 |           }
  4663 |         }
  4664 |         await this.breakTheLogicOut();
  4665 |         await this.page.locator(`//span[starts-with(text(),'${examinee_ID}')]/ancestor::button`).click();
  4666 |         await this.reviewModeButton.click();
  4667 |         await this.page.waitForTimeout(5000);
  4668 |         await this.page.locator(`//div[text() = '${testName}']`).nth(1).click();
  4669 |         await this.page.waitForTimeout(2000);
  4670 |         for (let j = 1; j <= incorrectIndex; j++) {
  4671 |           await this.page.waitForTimeout(5000);
  4672 |           await this.leftNavAllItems.nth(j).click();
  4673 |           await this.page.mouse.move(100, 600);
  4674 |           let currentItemDetails = await this.itemDetails.textContent();
  4675 |           if (currentItemDetails.match(/Sample Item (A|B) Presentation, Trial 1/i) || currentItemDetails.match(/Sample Item (A|B) Presentation, Trial 2/i) || currentItemDetails.match(/Sample Item C Presentation/i)) {
  4676 |             await expect(this.examineeNotConnectedText).toBeVisible();
  4677 |             expect(await this.examineeNotConnectedText.textContent()).toContain("Examinee Not Connected");
  4678 |             await expect(this.backToReviewButton).toBeVisible();
  4679 |             await expect(this.backToReviewButton).toBeEnabled();
  4680 |           } else if (currentItemDetails.match(/Sample Item (A|B) Response, Trial 1/i)) {
  4681 |             await this.page.waitForTimeout(2000);
  4682 |             await this.correctOptionButton.nth(0).click();
  4683 |             await this.page.waitForTimeout(2000);
  4684 |             await this.correctOptionButton.nth(0).isEnabled();
  4685 |             await this.incorrectOptionButton.nth(0).isEnabled();
  4686 |             await this.page.waitForTimeout(2000);
  4687 |             await this.incorrectOptionButton.nth(0).click();
  4688 |           } else if (currentItemDetails.includes("Introduction") || currentItemDetails.includes("Demonstration") || currentItemDetails.includes("Distractor") || currentItemDetails.includes("Response") || currentItemDetails.includes("Practice")) {
  4689 |             await expect(this.examineeNotConnectedText).toBeVisible();
  4690 |             await expect(this.backToReviewButton).toBeVisible();
  4691 |           }
  4692 |         }
  4693 |         break;
  4694 |       } else if (typeOfTest.match(/UNDDIR Review mode Verification scenario/i)) {
  4695 |         for (let i = 1; i <= index; i++) {
  4696 |           let itemDetails = await this.itemDetails.textContent();
  4697 |           if (itemDetails.includes("Introduction") || itemDetails.includes("Presentation")) {
  4698 |             await this.page.waitForTimeout(3000);
  4699 |             await this.plainNextButtonOrEndButton.click();
  4700 |             await this.page.waitForTimeout(3000);
```