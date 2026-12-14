# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ReroutingandLeftNav/GIWHER_Rerouting.spec.ts >>  GIWHER Rerouting and LeftNav >> Age 12 to Average Adult - Rerouting End Test Scenario for SSP2 Test Rerouting
- Location: src/tests/ReroutingandLeftNav/GIWHER_Rerouting.spec.ts:10:9

# Error details

```
Error: 6 Sum Item Scores ->  value from the RunTime VS downloaded file is =  -4 <> 5

expect(received).toEqual(expected) // deep equality

Expected: "-4"
Received: "5"
```

```
Error: 7 Basal Credit ->  value from the RunTime VS downloaded file is =  -5 <> 5

expect(received).toEqual(expected) // deep equality

Expected: "-5"
Received: "5"
```

```
Error: 8 wLookUp ->  value from the RunTime VS downloaded file is =  -9 <> 10

expect(received).toEqual(expected) // deep equality

Expected: "-9"
Received: "10"
```

```
Error: 11 wScore ->  value from the RunTime VS downloaded file is =  -498.1 <> 503.31

expect(received).toEqual(expected) // deep equality

Expected: "-498.1"
Received: "503.31"
```

```
Error: 12 semW ->  value from the RunTime VS downloaded file is =  -6.94 <> 6.83

expect(received).toEqual(expected) // deep equality

Expected: "-6.94"
Received: "6.83"
```

```
Error: 13 Score String ->  value from the RunTime VS downloaded file is =  ^xxxxx111100xxxxxxxxxxxx <> ^xxxxx11110010000xxxxxxx

expect(received).toEqual(expected) // deep equality

Expected: "^xxxxx111100xxxxxxxxxxxx"
Received: "^xxxxx11110010000xxxxxxx"
```

# Page snapshot

```yaml
- generic [active]:
  - generic:
    - generic:
      - generic [ref=f1e1]:
        - banner "Clinical Products Header" [ref=f1e2]:
          - generic [ref=f1e3]:
            - button "Skip to main Content" [ref=f1e4]
            - link "Back to product selection" [ref=f1e5] [cursor=pointer]:
              - /url: /products
            - generic [ref=f1e6]: Riverside Insights Logo
            - generic [ref=f1e7]:
              - heading "Hello 58Pw Aut25AH" [level=2] [ref=f1e8]:
                - generic [ref=f1e9]: Hello
                - button "58Pw Aut25AH" [ref=f1e10] [cursor=pointer]
              - navigation [ref=f1e13]:
                - button "Contact Us" [ref=f1e14] [cursor=pointer]
                - button "| WJ V Settings" [ref=f1e15] [cursor=pointer]
                - button "| Sign Out" [ref=f1e16] [cursor=pointer]
        - navigation "Navigation toolbar" [ref=f1e17]:
          - menubar [ref=f1e19]:
            - menuitem "Dashboard" [ref=f1e21] [cursor=pointer]
            - menuitem "Test Sets" [ref=f1e23] [cursor=pointer]
            - menuitem "Examinees" [ref=f1e25] [cursor=pointer]
            - menuitem "Staff" [ref=f1e27] [cursor=pointer]
            - menuitem "Reports" [ref=f1e29] [cursor=pointer]:
              - text: Reports
              - menu
            - menuitem "Resources" [ref=f1e33] [cursor=pointer]
          - generic [ref=f1e34]:
            - switch "Offline Mode" [ref=f1e35] [cursor=pointer]: "OFF"
            - generic [ref=f1e36]: Offline Mode
        - main [ref=f1e37]:
          - generic [ref=f1e38]:
            - generic [ref=f1e40]:
              - generic [ref=f1e41]: NEW!
              - generic [ref=f1e42]: Offline Mode is here, download your assignments and get started today!
              - link "Read More" [ref=f1e43] [cursor=pointer]:
                - /url: /media/OfflineMode.pdf
              - button "Close" [ref=f1e44] [cursor=pointer]: ✕
            - generic [ref=f1e45]:
              - generic [ref=f1e46]:
                - heading "My Test Assignments" [level=1] [ref=f1e47]
                - button "Create New Test Assignment" [ref=f1e48] [cursor=pointer]
              - generic [ref=f1e49]:
                - generic [ref=f1e52]:
                  - textbox [ref=f1e53]:
                    - /placeholder: Search Test Assignments
                  - button "Search Test Assignments" [ref=f1e54] [cursor=pointer]
                - generic [ref=f1e55]:
                  - button "Active" [ref=f1e56] [cursor=pointer]
                  - button "Closed" [ref=f1e57] [cursor=pointer]
              - table "Available Assignments" [ref=f1e59]:
                - rowgroup [ref=f1e66]:
                  - row [ref=f1e67]:
                    - columnheader "This is the student or individual being assessed." [ref=f1e68]: Examinee
                    - columnheader "The name given to this test assignment." [ref=f1e69]: Assignment Name
                    - columnheader "Number of days remaining to edit this assignment." [ref=f1e70]: Days Left to Edit
                    - columnheader "Status of the test assignment." [ref=f1e71]: Status
                    - columnheader "Actions available are based on your role and test status." [ref=f1e72]: Actions
                - rowgroup [ref=f1e73]:
                  - row [ref=f1e74] [cursor=pointer]:
                    - cell [ref=f1e75]:
                      - button "Begin assignment Georgette's Israel Grimes_1797255539424 for N78957A98451, Georgette" [disabled] [ref=f1e76]:
                        - generic [ref=f1e77]: N78957A98451, Georgette
                    - cell [ref=f1e78]:
                      - generic [ref=f1e79]:
                        - button "Georgette's Israel Grimes_1797255539424" [disabled] [ref=f1e80]
                        - button "More info" [ref=f1e82]
                    - cell [ref=f1e83]:
                      - button "90 days" [disabled] [ref=f1e84]
                    - cell [ref=f1e85]:
                      - button "● Submitted" [disabled] [ref=f1e86]:
                        - generic [ref=f1e87]: ●
                        - text: Submitted
                    - cell [ref=f1e88]:
                      - button "Edit Assignment" [disabled] [ref=f1e89]
                      - button "Add Tests" [disabled] [ref=f1e90]
                      - button "Assignment actions" [ref=f1e91]
                  - row [ref=f1e92] [cursor=pointer]:
                    - cell [ref=f1e93]:
                      - button "Begin assignment Marilou's Dave Bashirian II_1797255221951 for N37773A7419, Marilou" [disabled] [ref=f1e94]:
                        - generic [ref=f1e95]: N37773A7419, Marilou
                    - cell [ref=f1e96]:
                      - generic [ref=f1e97]:
                        - button "Marilou's Dave Bashirian II_1797255221951" [disabled] [ref=f1e98]
                        - button "More info" [ref=f1e100]
                    - cell [ref=f1e101]:
                      - button "90 days" [disabled] [ref=f1e102]
                    - cell [ref=f1e103]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=f1e104]:
                        - generic [ref=f1e105]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=f1e106]:
                      - button "Edit Assignment" [disabled] [ref=f1e107]
                      - button "Add Tests" [disabled] [ref=f1e108]
                      - button "Assignment actions" [ref=f1e109]
                  - row [ref=f1e110] [cursor=pointer]:
                    - cell [ref=f1e111]:
                      - button "Begin assignment Brigitte's Greg Borer_1797255007343 for N59613A42391, Brigitte" [disabled] [ref=f1e112]:
                        - generic [ref=f1e113]: N59613A42391, Brigitte
                    - cell [ref=f1e114]:
                      - generic [ref=f1e115]:
                        - button "Brigitte's Greg Borer_1797255007343" [disabled] [ref=f1e116]
                        - button "More info" [ref=f1e118]
                    - cell [ref=f1e119]:
                      - button "90 days" [disabled] [ref=f1e120]
                    - cell [ref=f1e121]:
                      - button "● In Progress ↩️ Resume Assignment" [disabled] [ref=f1e122]:
                        - generic [ref=f1e123]: ●
                        - text: In Progress↩️ Resume Assignment
                    - cell [ref=f1e124]:
                      - button "Edit Assignment" [disabled] [ref=f1e125]
                      - button "Add Tests" [disabled] [ref=f1e126]
                      - button "Assignment actions" [ref=f1e127]
                  - row [ref=f1e128] [cursor=pointer]:
                    - cell [ref=f1e129]:
                      - button "Begin assignment Alva's Jorge Reichel Sr._1797254736369 for N25885A67427, Alva" [disabled] [ref=f1e130]:
                        - generic [ref=f1e131]: N25885A67427, Alva
                    - cell [ref=f1e132]:
                      - generic [ref=f1e133]:
                        - button "Alva's Jorge Reichel Sr._1797254736369" [disabled] [ref=f1e134]
                        - button "More info" [ref=f1e136]
                    - cell [ref=f1e137]:
                      - button "90 days" [disabled] [ref=f1e138]
                    - cell [ref=f1e139]:
                      - button "● Submitted" [disabled] [ref=f1e140]:
                        - generic [ref=f1e141]: ●
                        - text: Submitted
                    - cell [ref=f1e142]:
                      - button "Edit Assignment" [disabled] [ref=f1e143]
                      - button "Add Tests" [disabled] [ref=f1e144]
                      - button "Assignment actions" [ref=f1e145]
                  - row [ref=f1e146] [cursor=pointer]:
                    - cell [ref=f1e147]:
                      - button "Begin assignment Valentine's Sylvester Zboncak Jr._1797240327255 for N13788A78045, Valentine" [disabled] [ref=f1e148]:
                        - generic [ref=f1e149]: N13788A78045, Valentine
                    - cell [ref=f1e150]:
                      - generic [ref=f1e151]:
                        - button "Valentine's Sylvester Zboncak Jr._1797240327255" [disabled] [ref=f1e152]
                        - button "More info" [ref=f1e154]
                    - cell [ref=f1e155]:
                      - button "90 days" [disabled] [ref=f1e156]
                    - cell [ref=f1e157]:
                      - button "● Submitted" [disabled] [ref=f1e158]:
                        - generic [ref=f1e159]: ●
                        - text: Submitted
                    - cell [ref=f1e160]:
                      - button "Edit Assignment" [disabled] [ref=f1e161]
                      - button "Add Tests" [disabled] [ref=f1e162]
                      - button "Assignment actions" [ref=f1e163]
                  - row [ref=f1e164] [cursor=pointer]:
                    - cell [ref=f1e165]:
                      - button "Begin assignment Jacinthe's Carole Reichert_1797240010765 for N46767A42264, Jacinthe" [disabled] [ref=f1e166]:
                        - generic [ref=f1e167]: N46767A42264, Jacinthe
                    - cell [ref=f1e168]:
                      - generic [ref=f1e169]:
                        - button "Jacinthe's Carole Reichert_1797240010765" [disabled] [ref=f1e170]
                        - button "More info" [ref=f1e172]
                    - cell [ref=f1e173]:
                      - button "90 days" [disabled] [ref=f1e174]
                    - cell [ref=f1e175]:
                      - button "● Submitted" [disabled] [ref=f1e176]:
                        - generic [ref=f1e177]: ●
                        - text: Submitted
                    - cell [ref=f1e178]:
                      - button "Edit Assignment" [disabled] [ref=f1e179]
                      - button "Add Tests" [disabled] [ref=f1e180]
                      - button "Assignment actions" [ref=f1e181]
                  - row [ref=f1e182] [cursor=pointer]:
                    - cell [ref=f1e183]:
                      - button "Begin assignment Shad's Dominick Fay_1797239701806 for N1736A9049, Shad" [disabled] [ref=f1e184]:
                        - generic [ref=f1e185]: N1736A9049, Shad
                    - cell [ref=f1e186]:
                      - generic [ref=f1e187]:
                        - button "Shad's Dominick Fay_1797239701806" [disabled] [ref=f1e188]
                        - button "More info" [ref=f1e190]
                    - cell [ref=f1e191]:
                      - button "90 days" [disabled] [ref=f1e192]
                    - cell [ref=f1e193]:
                      - button "● Submitted" [disabled] [ref=f1e194]:
                        - generic [ref=f1e195]: ●
                        - text: Submitted
                    - cell [ref=f1e196]:
                      - button "Edit Assignment" [disabled] [ref=f1e197]
                      - button "Add Tests" [disabled] [ref=f1e198]
                      - button "Assignment actions" [ref=f1e199]
                  - row [ref=f1e200] [cursor=pointer]:
                    - cell [ref=f1e201]:
                      - button "Begin assignment Geoffrey's Forrest Gibson IV_1797239372102 for N37857A22091, Geoffrey" [disabled] [ref=f1e202]:
                        - generic [ref=f1e203]: N37857A22091, Geoffrey
                    - cell [ref=f1e204]:
                      - generic [ref=f1e205]:
                        - button "Geoffrey's Forrest Gibson IV_1797239372102" [disabled] [ref=f1e206]
                        - button "More info" [ref=f1e208]
                    - cell [ref=f1e209]:
                      - button "90 days" [disabled] [ref=f1e210]
                    - cell [ref=f1e211]:
                      - button "● Submitted" [disabled] [ref=f1e212]:
                        - generic [ref=f1e213]: ●
                        - text: Submitted
                    - cell [ref=f1e214]:
                      - button "Edit Assignment" [disabled] [ref=f1e215]
                      - button "Add Tests" [disabled] [ref=f1e216]
                      - button "Assignment actions" [ref=f1e217]
                  - row [ref=f1e218] [cursor=pointer]:
                    - cell [ref=f1e219]:
                      - button "Begin assignment Concepcion's Victoria Tremblay_1797239061054 for N93486A54836, Concepcion" [disabled] [ref=f1e220]:
                        - generic [ref=f1e221]: N93486A54836, Concepcion
                    - cell [ref=f1e222]:
                      - generic [ref=f1e223]:
                        - button "Concepcion's Victoria Tremblay_1797239061054" [disabled] [ref=f1e224]
                        - button "More info" [ref=f1e226]
                    - cell [ref=f1e227]:
                      - button "90 days" [disabled] [ref=f1e228]
                    - cell [ref=f1e229]:
                      - button "● In Progress" [disabled] [ref=f1e230]:
                        - generic [ref=f1e231]: ●
                        - text: In Progress
                    - cell [ref=f1e232]:
                      - button "Edit Assignment" [disabled] [ref=f1e233]
                      - button "Add Tests" [disabled] [ref=f1e234]
                      - button "Assignment actions" [ref=f1e235]
                  - row [ref=f1e236] [cursor=pointer]:
                    - cell [ref=f1e237]:
                      - button "Begin assignment Sonia's Emanuel Mayert-Hermann_1797238714079 for N31920A32434, Sonia" [disabled] [ref=f1e238]:
                        - generic [ref=f1e239]: N31920A32434, Sonia
                    - cell [ref=f1e240]:
                      - generic [ref=f1e241]:
                        - button "Sonia's Emanuel Mayert-Hermann_1797238714079" [disabled] [ref=f1e242]
                        - button "More info" [ref=f1e244]
                    - cell [ref=f1e245]:
                      - button "90 days" [disabled] [ref=f1e246]
                    - cell [ref=f1e247]:
                      - button "● Submitted" [disabled] [ref=f1e248]:
                        - generic [ref=f1e249]: ●
                        - text: Submitted
                    - cell [ref=f1e250]:
                      - button "Edit Assignment" [disabled] [ref=f1e251]
                      - button "Add Tests" [disabled] [ref=f1e252]
                      - button "Assignment actions" [ref=f1e253]
                  - row [ref=f1e254] [cursor=pointer]:
                    - cell [ref=f1e255]:
                      - button "Begin assignment Stephany's Miss Daisy Hermiston_1797238365730 for N56358A60032, Stephany" [disabled] [ref=f1e256]:
                        - generic [ref=f1e257]: N56358A60032, Stephany
                    - cell [ref=f1e258]:
                      - generic [ref=f1e259]:
                        - button "Stephany's Miss Daisy Hermiston_1797238365730" [disabled] [ref=f1e260]
                        - button "More info" [ref=f1e262]
                    - cell [ref=f1e263]:
                      - button "90 days" [disabled] [ref=f1e264]
                    - cell [ref=f1e265]:
                      - button "● Submitted" [disabled] [ref=f1e266]:
                        - generic [ref=f1e267]: ●
                        - text: Submitted
                    - cell [ref=f1e268]:
                      - button "Edit Assignment" [disabled] [ref=f1e269]
                      - button "Add Tests" [disabled] [ref=f1e270]
                      - button "Assignment actions" [ref=f1e271]
                  - row [ref=f1e272] [cursor=pointer]:
                    - cell [ref=f1e273]:
                      - button "Begin assignment Verna's Bernice Heller_1797238027562 for N4080A21641, Verna" [disabled] [ref=f1e274]:
                        - generic [ref=f1e275]: N4080A21641, Verna
                    - cell [ref=f1e276]:
                      - generic [ref=f1e277]:
                        - button "Verna's Bernice Heller_1797238027562" [disabled] [ref=f1e278]
                        - button "More info" [ref=f1e280]
                    - cell [ref=f1e281]:
                      - button "90 days" [disabled] [ref=f1e282]
                    - cell [ref=f1e283]:
                      - button "● Submitted" [disabled] [ref=f1e284]:
                        - generic [ref=f1e285]: ●
                        - text: Submitted
                    - cell [ref=f1e286]:
                      - button "Edit Assignment" [disabled] [ref=f1e287]
                      - button "Add Tests" [disabled] [ref=f1e288]
                      - button "Assignment actions" [ref=f1e289]
                  - row [ref=f1e290] [cursor=pointer]:
                    - cell [ref=f1e291]:
                      - button "Begin assignment Rowland's Rex Hermann_1797237702841 for N64278A71829, Rowland" [disabled] [ref=f1e292]:
                        - generic [ref=f1e293]: N64278A71829, Rowland
                    - cell [ref=f1e294]:
                      - generic [ref=f1e295]:
                        - button "Rowland's Rex Hermann_1797237702841" [disabled] [ref=f1e296]
                        - button "More info" [ref=f1e298]
                    - cell [ref=f1e299]:
                      - button "90 days" [disabled] [ref=f1e300]
                    - cell [ref=f1e301]:
                      - button "● Submitted" [disabled] [ref=f1e302]:
                        - generic [ref=f1e303]: ●
                        - text: Submitted
                    - cell [ref=f1e304]:
                      - button "Edit Assignment" [disabled] [ref=f1e305]
                      - button "Add Tests" [disabled] [ref=f1e306]
                      - button "Assignment actions" [ref=f1e307]
                  - row [ref=f1e308] [cursor=pointer]:
                    - cell [ref=f1e309]:
                      - button "Begin assignment Wilfrid's Alton Schaefer II_1797237376104 for N99222A66566, Wilfrid" [disabled] [ref=f1e310]:
                        - generic [ref=f1e311]: N99222A66566, Wilfrid
                    - cell [ref=f1e312]:
                      - generic [ref=f1e313]:
                        - button "Wilfrid's Alton Schaefer II_1797237376104" [disabled] [ref=f1e314]
                        - button "More info" [ref=f1e316]
                    - cell [ref=f1e317]:
                      - button "90 days" [disabled] [ref=f1e318]
                    - cell [ref=f1e319]:
                      - button "● Submitted" [disabled] [ref=f1e320]:
                        - generic [ref=f1e321]: ●
                        - text: Submitted
                    - cell [ref=f1e322]:
                      - button "Edit Assignment" [disabled] [ref=f1e323]
                      - button "Add Tests" [disabled] [ref=f1e324]
                      - button "Assignment actions" [ref=f1e325]
                  - row [ref=f1e326] [cursor=pointer]:
                    - cell [ref=f1e327]:
                      - button "Begin assignment Suzanne's Darin Koch_1797237048200 for N99521A73436, Suzanne" [disabled] [ref=f1e328]:
                        - generic [ref=f1e329]: N99521A73436, Suzanne
                    - cell [ref=f1e330]:
                      - generic [ref=f1e331]:
                        - button "Suzanne's Darin Koch_1797237048200" [disabled] [ref=f1e332]
                        - button "More info" [ref=f1e334]
                    - cell [ref=f1e335]:
                      - button "90 days" [disabled] [ref=f1e336]
                    - cell [ref=f1e337]:
                      - button "● Submitted" [disabled] [ref=f1e338]:
                        - generic [ref=f1e339]: ●
                        - text: Submitted
                    - cell [ref=f1e340]:
                      - button "Edit Assignment" [disabled] [ref=f1e341]
                      - button "Add Tests" [disabled] [ref=f1e342]
                      - button "Assignment actions" [ref=f1e343]
                  - row [ref=f1e344] [cursor=pointer]:
                    - cell [ref=f1e345]:
                      - button "Begin assignment Hudson's Gabriel Murazik_1797236729007 for N5725A24135, Hudson" [disabled] [ref=f1e346]:
                        - generic [ref=f1e347]: N5725A24135, Hudson
                    - cell [ref=f1e348]:
                      - generic [ref=f1e349]:
                        - button "Hudson's Gabriel Murazik_1797236729007" [disabled] [ref=f1e350]
                        - button "More info" [ref=f1e352]
                    - cell [ref=f1e353]:
                      - button "90 days" [disabled] [ref=f1e354]
                    - cell [ref=f1e355]:
                      - button "● Submitted" [disabled] [ref=f1e356]:
                        - generic [ref=f1e357]: ●
                        - text: Submitted
                    - cell [ref=f1e358]:
                      - button "Edit Assignment" [disabled] [ref=f1e359]
                      - button "Add Tests" [disabled] [ref=f1e360]
                      - button "Assignment actions" [ref=f1e361]
                  - row [ref=f1e362] [cursor=pointer]:
                    - cell [ref=f1e363]:
                      - button "Begin assignment Kylee's Suzanne Ratke_1797236410237 for N89842A89451, Kylee" [disabled] [ref=f1e364]:
                        - generic [ref=f1e365]: N89842A89451, Kylee
                    - cell [ref=f1e366]:
                      - generic [ref=f1e367]:
                        - button "Kylee's Suzanne Ratke_1797236410237" [disabled] [ref=f1e368]
                        - button "More info" [ref=f1e370]
                    - cell [ref=f1e371]:
                      - button "90 days" [disabled] [ref=f1e372]
                    - cell [ref=f1e373]:
                      - button "● Submitted" [disabled] [ref=f1e374]:
                        - generic [ref=f1e375]: ●
                        - text: Submitted
                    - cell [ref=f1e376]:
                      - button "Edit Assignment" [disabled] [ref=f1e377]
                      - button "Add Tests" [disabled] [ref=f1e378]
                      - button "Assignment actions" [ref=f1e379]
                  - row [ref=f1e380] [cursor=pointer]:
                    - cell [ref=f1e381]:
                      - button "Begin assignment Greta's Carolyn Kessler_1797236100938 for N53863A96221, Greta" [disabled] [ref=f1e382]:
                        - generic [ref=f1e383]: N53863A96221, Greta
                    - cell [ref=f1e384]:
                      - generic [ref=f1e385]:
                        - button "Greta's Carolyn Kessler_1797236100938" [disabled] [ref=f1e386]
                        - button "More info" [ref=f1e388]
                    - cell [ref=f1e389]:
                      - button "90 days" [disabled] [ref=f1e390]
                    - cell [ref=f1e391]:
                      - button "● Submitted" [disabled] [ref=f1e392]:
                        - generic [ref=f1e393]: ●
                        - text: Submitted
                    - cell [ref=f1e394]:
                      - button "Edit Assignment" [disabled] [ref=f1e395]
                      - button "Add Tests" [disabled] [ref=f1e396]
                      - button "Assignment actions" [ref=f1e397]
                  - row [ref=f1e398] [cursor=pointer]:
                    - cell [ref=f1e399]:
                      - button "Begin assignment Chadd's Evelyn Hegmann_1797235796268 for N31833A91461, Chadd" [disabled] [ref=f1e400]:
                        - generic [ref=f1e401]: N31833A91461, Chadd
                    - cell [ref=f1e402]:
                      - generic [ref=f1e403]:
                        - button "Chadd's Evelyn Hegmann_1797235796268" [disabled] [ref=f1e404]
                        - button "More info" [ref=f1e406]
                    - cell [ref=f1e407]:
                      - button "90 days" [disabled] [ref=f1e408]
                    - cell [ref=f1e409]:
                      - button "● Submitted" [disabled] [ref=f1e410]:
                        - generic [ref=f1e411]: ●
                        - text: Submitted
                    - cell [ref=f1e412]:
                      - button "Edit Assignment" [disabled] [ref=f1e413]
                      - button "Add Tests" [disabled] [ref=f1e414]
                      - button "Assignment actions" [ref=f1e415]
                  - row [ref=f1e416] [cursor=pointer]:
                    - cell [ref=f1e417]:
                      - button "Begin assignment Catherine's Jill Ferry_1797207640008 for N77226A36964, Catherine" [disabled] [ref=f1e418]:
                        - generic [ref=f1e419]: N77226A36964, Catherine
                    - cell [ref=f1e420]:
                      - generic [ref=f1e421]:
                        - button "Catherine's Jill Ferry_1797207640008" [disabled] [ref=f1e422]
                        - button "More info" [ref=f1e424]
                    - cell [ref=f1e425]:
                      - button "89 days" [disabled] [ref=f1e426]
                    - cell [ref=f1e427]:
                      - button "● Submitted" [disabled] [ref=f1e428]:
                        - generic [ref=f1e429]: ●
                        - text: Submitted
                    - cell [ref=f1e430]:
                      - button "Edit Assignment" [disabled] [ref=f1e431]
                      - button "Add Tests" [disabled] [ref=f1e432]
                      - button "Assignment actions" [ref=f1e433]
                  - row [ref=f1e434] [cursor=pointer]:
                    - cell [ref=f1e435]:
                      - button "Begin assignment Therese's Gertrude Cummings III_1797207417750 for N49997A63707, Therese" [disabled] [ref=f1e436]:
                        - generic [ref=f1e437]: N49997A63707, Therese
                    - cell [ref=f1e438]:
                      - generic [ref=f1e439]:
                        - button "Therese's Gertrude Cummings III_1797207417750" [disabled] [ref=f1e440]
                        - button "More info" [ref=f1e442]
                    - cell [ref=f1e443]:
                      - button "89 days" [disabled] [ref=f1e444]
                    - cell [ref=f1e445]:
                      - button "● Submitted" [disabled] [ref=f1e446]:
                        - generic [ref=f1e447]: ●
                        - text: Submitted
                    - cell [ref=f1e448]:
                      - button "Edit Assignment" [disabled] [ref=f1e449]
                      - button "Add Tests" [disabled] [ref=f1e450]
                      - button "Assignment actions" [ref=f1e451]
                  - row [aria-hidden] [ref=f1e452] [cursor=pointer]:
                    - cell [ref=f1e453]
                  - row [aria-hidden] [ref=f1e454] [cursor=pointer]:
                    - cell [ref=f1e455]
                  - row [aria-hidden] [ref=f1e456] [cursor=pointer]:
                    - cell [ref=f1e457]
                  - row [aria-hidden] [ref=f1e458] [cursor=pointer]:
                    - cell [ref=f1e459]
                  - row [aria-hidden] [ref=f1e460] [cursor=pointer]:
                    - cell [ref=f1e461]
                  - row [aria-hidden] [ref=f1e462] [cursor=pointer]:
                    - cell [ref=f1e463]
                  - row [aria-hidden] [ref=f1e464] [cursor=pointer]:
                    - cell [ref=f1e465]
                  - row [aria-hidden] [ref=f1e466] [cursor=pointer]:
                    - cell [ref=f1e467]
                  - row [aria-hidden] [ref=f1e468] [cursor=pointer]:
                    - cell [ref=f1e469]
                  - row [aria-hidden] [ref=f1e470] [cursor=pointer]:
                    - cell [ref=f1e471]
                  - row [aria-hidden] [ref=f1e472] [cursor=pointer]:
                    - cell [ref=f1e473]
                  - row [aria-hidden] [ref=f1e474] [cursor=pointer]:
                    - cell [ref=f1e475]
                  - row [aria-hidden] [ref=f1e476] [cursor=pointer]:
                    - cell [ref=f1e477]
                  - row [aria-hidden] [ref=f1e478] [cursor=pointer]:
                    - cell [ref=f1e479]
                  - row [aria-hidden] [ref=f1e480] [cursor=pointer]:
                    - cell [ref=f1e481]
                  - row [aria-hidden] [ref=f1e482] [cursor=pointer]:
                    - cell [ref=f1e483]
                  - row [aria-hidden] [ref=f1e484] [cursor=pointer]:
                    - cell [ref=f1e485]
                  - row [aria-hidden] [ref=f1e486] [cursor=pointer]:
                    - cell [ref=f1e487]
                  - row [aria-hidden] [ref=f1e488] [cursor=pointer]:
                    - cell [ref=f1e489]
                  - row [aria-hidden] [ref=f1e490] [cursor=pointer]:
                    - cell [ref=f1e491]
                  - row [aria-hidden] [ref=f1e492] [cursor=pointer]:
                    - cell [ref=f1e493]
                  - row [aria-hidden] [ref=f1e494] [cursor=pointer]:
                    - cell [ref=f1e495]
                  - row [aria-hidden] [ref=f1e496] [cursor=pointer]:
                    - cell [ref=f1e497]
                  - row [aria-hidden] [ref=f1e498] [cursor=pointer]:
                    - cell [ref=f1e499]
                  - row [aria-hidden] [ref=f1e500] [cursor=pointer]:
                    - cell [ref=f1e501]
                  - row [aria-hidden] [ref=f1e502] [cursor=pointer]:
                    - cell [ref=f1e503]
                  - row [aria-hidden] [ref=f1e504] [cursor=pointer]:
                    - cell [ref=f1e505]
                  - row [aria-hidden] [ref=f1e506] [cursor=pointer]:
                    - cell [ref=f1e507]
                  - row [aria-hidden] [ref=f1e508] [cursor=pointer]:
                    - cell [ref=f1e509]
                  - row [aria-hidden] [ref=f1e510] [cursor=pointer]:
                    - cell [ref=f1e511]
                  - row [aria-hidden] [ref=f1e512] [cursor=pointer]:
                    - cell [ref=f1e513]
                  - row [aria-hidden] [ref=f1e514] [cursor=pointer]:
                    - cell [ref=f1e515]
                  - row [aria-hidden] [ref=f1e516] [cursor=pointer]:
                    - cell [ref=f1e517]
                  - row [aria-hidden] [ref=f1e518] [cursor=pointer]:
                    - cell [ref=f1e519]
                  - row [aria-hidden] [ref=f1e520] [cursor=pointer]:
                    - cell [ref=f1e521]
                  - row [aria-hidden] [ref=f1e522] [cursor=pointer]:
                    - cell [ref=f1e523]
                  - row [aria-hidden] [ref=f1e524] [cursor=pointer]:
                    - cell [ref=f1e525]
                  - row [aria-hidden] [ref=f1e526] [cursor=pointer]:
                    - cell [ref=f1e527]
                  - row [aria-hidden] [ref=f1e528] [cursor=pointer]:
                    - cell [ref=f1e529]
                  - row [aria-hidden] [ref=f1e530] [cursor=pointer]:
                    - cell [ref=f1e531]
                  - row [aria-hidden] [ref=f1e532] [cursor=pointer]:
                    - cell [ref=f1e533]
                  - row [aria-hidden] [ref=f1e534] [cursor=pointer]:
                    - cell [ref=f1e535]
                  - row [aria-hidden] [ref=f1e536] [cursor=pointer]:
                    - cell [ref=f1e537]
                  - row [aria-hidden] [ref=f1e538] [cursor=pointer]:
                    - cell [ref=f1e539]
                  - row [aria-hidden] [ref=f1e540] [cursor=pointer]:
                    - cell [ref=f1e541]
                  - row [aria-hidden] [ref=f1e542] [cursor=pointer]:
                    - cell [ref=f1e543]
                  - row [aria-hidden] [ref=f1e544] [cursor=pointer]:
                    - cell [ref=f1e545]
                  - row [aria-hidden] [ref=f1e546] [cursor=pointer]:
                    - cell [ref=f1e547]
                  - row [aria-hidden] [ref=f1e548] [cursor=pointer]:
                    - cell [ref=f1e549]
                  - row [aria-hidden] [ref=f1e550] [cursor=pointer]:
                    - cell [ref=f1e551]
                  - row [aria-hidden] [ref=f1e552] [cursor=pointer]:
                    - cell [ref=f1e553]
                  - row [aria-hidden] [ref=f1e554] [cursor=pointer]:
                    - cell [ref=f1e555]
                  - row [aria-hidden] [ref=f1e556] [cursor=pointer]:
                    - cell [ref=f1e557]
                  - row [aria-hidden] [ref=f1e558] [cursor=pointer]:
                    - cell [ref=f1e559]
                  - row [aria-hidden] [ref=f1e560] [cursor=pointer]:
                    - cell [ref=f1e561]
                  - row [aria-hidden] [ref=f1e562] [cursor=pointer]:
                    - cell [ref=f1e563]
                  - row [aria-hidden] [ref=f1e564] [cursor=pointer]:
                    - cell [ref=f1e565]
                  - row [aria-hidden] [ref=f1e566] [cursor=pointer]:
                    - cell [ref=f1e567]
                  - row [aria-hidden] [ref=f1e568] [cursor=pointer]:
                    - cell [ref=f1e569]
                  - row [aria-hidden] [ref=f1e570] [cursor=pointer]:
                    - cell [ref=f1e571]
                  - row [aria-hidden] [ref=f1e572] [cursor=pointer]:
                    - cell [ref=f1e573]
                  - row [aria-hidden] [ref=f1e574] [cursor=pointer]:
                    - cell [ref=f1e575]
                  - row [aria-hidden] [ref=f1e576] [cursor=pointer]:
                    - cell [ref=f1e577]
                  - row [aria-hidden] [ref=f1e578] [cursor=pointer]:
                    - cell [ref=f1e579]
                  - row [aria-hidden] [ref=f1e580] [cursor=pointer]:
                    - cell [ref=f1e581]
                  - row [aria-hidden] [ref=f1e582] [cursor=pointer]:
                    - cell [ref=f1e583]
                  - row [aria-hidden] [ref=f1e584] [cursor=pointer]:
                    - cell [ref=f1e585]
                  - row [aria-hidden] [ref=f1e586] [cursor=pointer]:
                    - cell [ref=f1e587]
                  - row [aria-hidden] [ref=f1e588] [cursor=pointer]:
                    - cell [ref=f1e589]
                  - row [aria-hidden] [ref=f1e590] [cursor=pointer]:
                    - cell [ref=f1e591]
                  - row [aria-hidden] [ref=f1e592] [cursor=pointer]:
                    - cell [ref=f1e593]
                  - row [aria-hidden] [ref=f1e594] [cursor=pointer]:
                    - cell [ref=f1e595]
                  - row [aria-hidden] [ref=f1e596] [cursor=pointer]:
                    - cell [ref=f1e597]
                  - row [aria-hidden] [ref=f1e598] [cursor=pointer]:
                    - cell [ref=f1e599]
                  - row [aria-hidden] [ref=f1e600] [cursor=pointer]:
                    - cell [ref=f1e601]
                  - row [aria-hidden] [ref=f1e602] [cursor=pointer]:
                    - cell [ref=f1e603]
                  - row [aria-hidden] [ref=f1e604] [cursor=pointer]:
                    - cell [ref=f1e605]
                  - row [aria-hidden] [ref=f1e606] [cursor=pointer]:
                    - cell [ref=f1e607]
                  - row [aria-hidden] [ref=f1e608] [cursor=pointer]:
                    - cell [ref=f1e609]
                  - row [aria-hidden] [ref=f1e610] [cursor=pointer]:
                    - cell [ref=f1e611]
                  - row [aria-hidden] [ref=f1e612] [cursor=pointer]:
                    - cell [ref=f1e613]
                  - row [aria-hidden] [ref=f1e614] [cursor=pointer]:
                    - cell [ref=f1e615]
                  - row [aria-hidden] [ref=f1e616] [cursor=pointer]:
                    - cell [ref=f1e617]
                  - row [aria-hidden] [ref=f1e618] [cursor=pointer]:
                    - cell [ref=f1e619]
                  - row [aria-hidden] [ref=f1e620] [cursor=pointer]:
                    - cell [ref=f1e621]
                  - row [aria-hidden] [ref=f1e622] [cursor=pointer]:
                    - cell [ref=f1e623]
                  - row [aria-hidden] [ref=f1e624] [cursor=pointer]:
                    - cell [ref=f1e625]
                  - row [aria-hidden] [ref=f1e626] [cursor=pointer]:
                    - cell [ref=f1e627]
                  - row [aria-hidden] [ref=f1e628] [cursor=pointer]:
                    - cell [ref=f1e629]
                  - row [aria-hidden] [ref=f1e630] [cursor=pointer]:
                    - cell [ref=f1e631]
                  - row [aria-hidden] [ref=f1e632] [cursor=pointer]:
                    - cell [ref=f1e633]
                  - row [aria-hidden] [ref=f1e634] [cursor=pointer]:
                    - cell [ref=f1e635]
                  - row [aria-hidden] [ref=f1e636] [cursor=pointer]:
                    - cell [ref=f1e637]
                  - row [aria-hidden] [ref=f1e638] [cursor=pointer]:
                    - cell [ref=f1e639]
                  - row [aria-hidden] [ref=f1e640] [cursor=pointer]:
                    - cell [ref=f1e641]
                  - row [aria-hidden] [ref=f1e642] [cursor=pointer]:
                    - cell [ref=f1e643]
                  - row [aria-hidden] [ref=f1e644] [cursor=pointer]:
                    - cell [ref=f1e645]
                  - row [aria-hidden] [ref=f1e646] [cursor=pointer]:
                    - cell [ref=f1e647]
                  - row [aria-hidden] [ref=f1e648] [cursor=pointer]:
                    - cell [ref=f1e649]
                  - row [aria-hidden] [ref=f1e650] [cursor=pointer]:
                    - cell [ref=f1e651]
                  - row [aria-hidden] [ref=f1e652] [cursor=pointer]:
                    - cell [ref=f1e653]
                  - row [aria-hidden] [ref=f1e654] [cursor=pointer]:
                    - cell [ref=f1e655]
                  - row [aria-hidden] [ref=f1e656] [cursor=pointer]:
                    - cell [ref=f1e657]
                  - row [aria-hidden] [ref=f1e658] [cursor=pointer]:
                    - cell [ref=f1e659]
                  - row [aria-hidden] [ref=f1e660] [cursor=pointer]:
                    - cell [ref=f1e661]
                  - row [aria-hidden] [ref=f1e662] [cursor=pointer]:
                    - cell [ref=f1e663]
                  - row [aria-hidden] [ref=f1e664] [cursor=pointer]:
                    - cell [ref=f1e665]
                  - row [aria-hidden] [ref=f1e666] [cursor=pointer]:
                    - cell [ref=f1e667]
                  - row [aria-hidden] [ref=f1e668] [cursor=pointer]:
                    - cell [ref=f1e669]
                  - row [aria-hidden] [ref=f1e670] [cursor=pointer]:
                    - cell [ref=f1e671]
                  - row [aria-hidden] [ref=f1e672] [cursor=pointer]:
                    - cell [ref=f1e673]
                  - row [aria-hidden] [ref=f1e674] [cursor=pointer]:
                    - cell [ref=f1e675]
                  - row [aria-hidden] [ref=f1e676] [cursor=pointer]:
                    - cell [ref=f1e677]
                  - row [aria-hidden] [ref=f1e678] [cursor=pointer]:
                    - cell [ref=f1e679]
                  - row [aria-hidden] [ref=f1e680] [cursor=pointer]:
                    - cell [ref=f1e681]
                  - row [aria-hidden] [ref=f1e682] [cursor=pointer]:
                    - cell [ref=f1e683]
                  - row [aria-hidden] [ref=f1e684] [cursor=pointer]:
                    - cell [ref=f1e685]
                  - row [aria-hidden] [ref=f1e686] [cursor=pointer]:
                    - cell [ref=f1e687]
                  - row [aria-hidden] [ref=f1e688] [cursor=pointer]:
                    - cell [ref=f1e689]
                  - row [aria-hidden] [ref=f1e690] [cursor=pointer]:
                    - cell [ref=f1e691]
                  - row [aria-hidden] [ref=f1e692] [cursor=pointer]:
                    - cell [ref=f1e693]
                  - row [aria-hidden] [ref=f1e694] [cursor=pointer]:
                    - cell [ref=f1e695]
                  - row [aria-hidden] [ref=f1e696] [cursor=pointer]:
                    - cell [ref=f1e697]
                  - row [aria-hidden] [ref=f1e698] [cursor=pointer]:
                    - cell [ref=f1e699]
                  - row [aria-hidden] [ref=f1e700] [cursor=pointer]:
                    - cell [ref=f1e701]
                  - row [aria-hidden] [ref=f1e702] [cursor=pointer]:
                    - cell [ref=f1e703]
                  - row [aria-hidden] [ref=f1e704] [cursor=pointer]:
                    - cell [ref=f1e705]
                  - row [aria-hidden] [ref=f1e706] [cursor=pointer]:
                    - cell [ref=f1e707]
                  - row [aria-hidden] [ref=f1e708] [cursor=pointer]:
                    - cell [ref=f1e709]
              - navigation "Pagination" [ref=f1e710]:
                - button "First page, disabled" [disabled] [ref=f1e711]: <<
                - button "Previous page, disabled" [disabled] [ref=f1e712]: <
                - button "Page 1" [ref=f1e713] [cursor=pointer]: "1"
                - button "Page 2" [ref=f1e714] [cursor=pointer]: "2"
                - button "Page 3" [ref=f1e715] [cursor=pointer]: "3"
                - button "Page 4" [ref=f1e716] [cursor=pointer]: "4"
                - button "Page 5" [ref=f1e717] [cursor=pointer]: "5"
                - button "Next page" [ref=f1e718] [cursor=pointer]: ">"
                - button "Last page" [ref=f1e719] [cursor=pointer]: ">>"
            - generic [ref=f1e720]:
              - heading "Notifications Center" [level=2] [ref=f1e728]
              - generic [ref=f1e729]:
                - heading "Resources" [level=3] [ref=f1e736]
                - list [ref=f1e737]:
                  - listitem [ref=f1e738]:
                    - button [ref=f1e739] [cursor=pointer]:
                      - heading "Riverside Learn" [level=4] [ref=f1e740]
                  - listitem [ref=f1e744]:
                    - button [ref=f1e745] [cursor=pointer]:
                      - heading "Onboarding Tutorial Videos" [level=4] [ref=f1e746]
                  - listitem [ref=f1e750]:
                    - button [ref=f1e751] [cursor=pointer]:
                      - heading "Quick Reference Guides" [level=4] [ref=f1e752]
                - button "View All" [ref=f1e757] [cursor=pointer]
      - contentinfo [ref=f1e758]:
        - generic [ref=f1e759]: Footer region,
        - link [ref=f1e760] [cursor=pointer]:
          - /url: https://www.riversideinsights.com
          - img "Riverside Insights Website" [ref=f1e761]
        - generic [ref=f1e762]:
          - link [ref=f1e763] [cursor=pointer]:
            - /url: https://www.facebook.com/RiversideInsights/
            - img "Riverside Insights Facebook" [ref=f1e764]
          - link [ref=f1e765] [cursor=pointer]:
            - /url: https://twitter.com/1BillionLives
            - img "Riverside Insights Twitter" [ref=f1e766]
          - link [ref=f1e767] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/riverside-insights/
            - img "Riverside Insights LinkedIn" [ref=f1e768]
          - link [ref=f1e769] [cursor=pointer]:
            - /url: https://www.instagram.com/riversideinsightsassessments/
            - img "Riverside Insights Instagram" [ref=f1e770]
        - generic [ref=f1e771]:
          - button "Leave Feedback" [ref=f1e772] [cursor=pointer]
          - generic [aria-hidden] [ref=f1e773]: "|"
          - link "Terms of Use" [ref=f1e774] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/terms-of-use
          - generic [aria-hidden] [ref=f1e775]: "|"
          - link "Privacy Policy" [ref=f1e776] [cursor=pointer]:
            - /url: https://info.riversideinsights.com/privacy-assessment_policy
        - generic [ref=f1e777]: Footer region end
```

# Test source

```ts
  1  | import { expect } from "../base/basePageFixtures";
  2  | 
  3  | let slNo = 1;
  4  | 
  5  | export const softAssertPrint = function (
  6  |   firstVal: string | number,
  7  |   secondVal: string | number,
  8  |   param: string,
  9  | ) {
  10 |   expect
  11 |     .soft(
  12 |         String(secondVal).trim(),
  13 |       `${slNo} ${param} ->  value from the RunTime VS downloaded file is =  ${firstVal!} <> ${secondVal}`,
  14 |     )
> 15 |       .toEqual(String(firstVal).trim());
     |        ^ Error: 13 Score String ->  value from the RunTime VS downloaded file is =  ^xxxxx111100xxxxxxxxxxxx <> ^xxxxx11110010000xxxxxxx
  16 |   console.log(
  17 |     `${slNo} ${param} ->  value from the RunTime VS downloaded file is =  ${firstVal!} <> ${secondVal}`,
  18 |   );
  19 |   slNo++;
  20 | };
  21 | export const softAssertAndPrint = function (
  22 |     firstVal: string | number, // runtime
  23 |     secondVal: string | number, // txt file
  24 |     param: string,
  25 | ) {
  26 |   const firstValue: number = Number(firstVal.toString().match(/\d+/g));
  27 |   const secondValue: number = Number(secondVal.toString().match(/\d+/g));
  28 |   expect
  29 |       .soft(
  30 |           Math.abs(secondValue - firstValue),
  31 |           `${slNo} ${param} ->  value from the RunTime VS downloaded file is =  ${firstVal!} <~> ${secondVal}`,
  32 |       )
  33 |       .toBeLessThanOrEqual(1);
  34 |   console.log(
  35 |       `${slNo} ${param} ->  value from the RunTime VS downloaded file is =  ${firstVal!} <~> ${secondVal}`,
  36 |   );
  37 |   slNo++;
  38 | };
  39 | 
  40 | export const softAssertArray = function (
  41 |   firstVal: string[] | number[],
  42 |   secondVal: string[] | number[],
  43 |   param: string,
  44 | ) {
  45 |   // Map elements to string, then trim and sort
  46 |   const firstArray = firstVal.map((item) => String(item).trim()).sort();
  47 |   const secondArray = secondVal.map((item) => String(item).trim()).sort();
  48 |   expect
  49 |     .soft(
  50 |       firstArray,
  51 |         `${slNo} : ${param} ->  value from the RunTime VS downloaded file is =  ${JSON.stringify(firstVal)} <> ${JSON.stringify(secondVal)}`,
  52 |     )
  53 |     .toEqual(secondArray);
  54 |   console.log(
  55 |       `${slNo} ${param} ->  value from the RunTime VS downloaded file is =  ${JSON.stringify(firstVal)} <> ${JSON.stringify(secondVal)}`,
  56 |   );
  57 |   slNo++;
  58 | };
```