# UFROSafe

**A user-centred design proposal for reporting near misses and unsafe conditions at Universidad de La Frontera (UFRO).**

UFROSafe is a mobile-first concept that helps students, staff, and faculty report hazards quickly, understand their privacy choices, and receive confirmation after submitting a report. Its purpose is prevention: making it easier to raise a risk before it causes an accident.

> This repository documents a UXD/HCI design project. It describes a design proposal and its supporting artifacts; it is not documentation for a deployed reporting service.

## Figma: https://www.figma.com/design/bRo8jpToOllqF5iKzCZG5N/UFROSafe?node-id=45-10

## Clickable prototype: https://www.figma.com/proto/bRo8jpToOllqF5iKzCZG5N/UFROSafe?node-id=53-1180&starting-point-node-id=53%3A1180

## AI LOG: https://github.com/TilinInsano312/UFROSafe-ux-develop

## Members:
  - Felipe Delgado
  - Lorenzo Lopez
  - Vicente Salazar
  - Tomas Jaurez

## Contents

- [Problem and proposal](#problem-and-proposal)
- [Product scope](#product-scope)
- [UX design process](#ux-design-process)
  - [Strategy](#1-strategy)
  - [Scope: personas, benchmark, and customer journey](#2-scope-ux-personas-benchmark-and-customer-journey)
  - [Structure: navigation flow](#3-structure-navigation-flow)
  - [Skeleton: low-fidelity design](#4-skeleton-low-fidelity-design)
  - [Surface: high-fidelity interfaces](#5-surface-high-fidelity-interfaces)
- [Usability, accessibility, and iteration](#usability-accessibility-and-iteration)
- [Heuristic evaluation](#heuristic-evaluation)
- [Milestone 1 feedback and changes](#milestone-1-feedback-and-changes)
- [Milestone 2: Human–AI interaction self-audit](#milestone-2-humanai-interaction-self-audit)
- [AI usage log](#ai-usage-log)
- [Project context](#project-context)

## Problem and proposal

Hazards and near misses can go unreported when reporting is difficult, takes too long, or leaves people unsure about privacy and what happens next. An unreported unsafe condition may remain and later cause injury or damage. UFROSafe addresses these barriers with a short reporting experience, clear privacy choices, and feedback after submission.

The proposal is guided by three principles:

- **Speed:** make the primary reporting action easy to find and reduce unnecessary steps and typing.
- **Privacy:** explain anonymous and identified reporting before asking for sensitive information.
- **Trust:** confirm receipt and provide a way to follow up on a report.

UFROSafe is intended for preventive reporting. It does not replace official emergency channels, provide medical advice, assign responsibility, or guarantee that a submitted hazard will be resolved immediately.

## Product scope

The design is deliberately centred on one primary flow and two secondary flows, consistent with the course requirement to keep the solution focused.

| Priority | Flow | Purpose |
| --- | --- | --- |
| **Primary** | Submit a near-miss or unsafe-condition report | Record the essential details with minimal effort and clear privacy choices. |
| Secondary | Track a submitted report | Check confirmation or status, including through a tracking code where available. |
| Secondary | View reported campus risks | Support preventive awareness through aggregated risk locations, without exposing reporters. |

### Primary reporting flow

```text
Detect a risk
  → Start a report
  → Confirm that it is a near miss / unsafe condition, not an emergency
  → Choose anonymous or identified reporting
  → Provide location and risk category
  → Add a short description and optional photo
  → Review and submit
  → Receive confirmation and a way to track the report
```

Account management, administrative case handling, emergency response, medical diagnosis, and disciplinary processes are outside the initial design scope.

## UX design process

The project is organized around the UX planes—**Strategy, Scope, Structure, Skeleton, and Surface**—to connect user needs with the proposed experience.

### 1. Strategy

The Value Proposition Canvas captures the relationship between the campus community’s reporting needs and the proposed value of UFROSafe: quick reporting, reduced effort, and privacy-aware participation.

![UFROSafe Value Proposition Canvas](./assets/Values_Canvas.png)

### 2. Scope: UX personas, benchmark, and customer journey

The project considers three community profiles: a student, a university infrastructure administrator, and an academic. Their goals and frustrations highlight the need for a fast, understandable way to report hazards, with location, category, confirmation, and follow-up support.

| Persona | Project asset |
| --- | --- |
| Student | ![Student UX persona](./assets/UserUX-1.png) |
| UFRO infrastructure administrator | ![Infrastructure administrator UX persona](./assets/UserUX-2.png) |
| Academic | ![Academic UX persona](./assets/UserUX-3.png) |

These personas represent members of the UFRO community who may encounter or manage campus hazards.

#### Benchmark

The benchmark compares UFROSafe with four apps that solve part of the same problem: **SafeZone** (campus emergency alerts, CriticalArc), **LiveSafe** (campus safety tips, Vector Solutions), **SOSAFE** (Chilean neighbourhood security network), and **SafetyCulture** (workplace issue and near-miss reporting). For Milestone 2 each comparison was checked against public sources (App Store listings, university guides, vendor help pages, and press). *Not confirmed* means the sources reviewed did not show the feature, not that the app lacks it.

**Exploration guide.** Each app was reviewed with the same eight questions: (1) can a person report a hazard that is not an emergency, (2) without revealing who they are, (3) without an account; (4) can they attach photo and location evidence; (5) do they get a status afterwards; (6) is there a map of reported risks; (7) is there a direct path for emergencies; and (8) who can use it and what users complain about.

| Question | SafeZone | LiveSafe | SOSAFE | SafetyCulture | UFROSafe |
| --- | --- | --- | --- | --- | --- |
| Non-urgent hazard report | Partly: a "Help" button asks security for non-urgent help; no hazard form | Yes: "Report Tip" with description and media | Yes: neighbourhood reports can go to the municipality | Yes: "Issues" covers hazards, incidents, and near misses | Yes: five-step risk report |
| Anonymous report | No: alerts carry identity and location | Yes: "Send Anonymously" toggle | Not confirmed | Partly: QR reports need no account; identity hiding not documented | Yes: chosen before any data |
| Report without an account | No: organisational email | No: joins through an organisation | No: community profile | Partly: QR reports only | Yes |
| Photo and location evidence | Partly: location sent with an alert | Yes: text, photo, video, audio; one-time location | Partly: reports are mapped | Yes: up to 10 attachments | Yes: assisted location; optional photo with AI privacy check |
| Status after reporting | No | Yes: two-way chat with security | Partly: visible in the community feed | Yes: issues are assigned with notifications | Yes: tracking code, five states, notifications |
| Map of reported risks | No | No | Yes: report and heat maps | No | Yes: campus risk map |
| Emergency path | Yes: emergency and first-aid buttons, 5-second cancel | Yes: message or call security | Yes: alerts neighbours; agreements with Carabineros | No | Yes: shortcut to UFRO and public numbers |
| Availability and complaints | Subscribing institutions only; battery drain in reviews | Where the organisation integrates it; background location | Chile, free with premium; criticised for unnecessary reports | Organisation subscription; built for staff | UFRO only; concept prototype |

![UFROSafe benchmark idea map, Milestone 2](./assets/Benchmark_M2.png)

**Idea map.** The board keeps the Milestone 1 format: a cross with four quadrants (*Strengthen*, *Include*, *Reduce*, *Eliminate*). Each pattern carries the tags of the apps where it was found in public sources (SZ, LS, SO, SC; UF marks patterns that apply to UFROSafe), and a star marks the patterns with the highest impact for UFROSafe. Milestone 2 adds *Privacy check on photos (AI)* to *Include* and *Background location use* to *Reduce*.

**Corrections from the Milestone 1 benchmark.** The first version credited SafeZone and SOSAFE with configurable anonymity and SafeZone with photo reports; neither was found in public sources, so only LiveSafe is credited with anonymity. Reporting without login was listed as unique to UFROSafe, but SafetyCulture already allows it through QR codes. Follow-up after reporting is now credited to LiveSafe (two-way chat) and SafetyCulture (assigned issues); SOSAFE only partly, through its community feed.

Sources: [SafeZone, University of Sheffield](https://sheffield.ac.uk/security/safezone) · [SafeZone, University of York](https://www.york.ac.uk/it-services/tools/safezone/) · [SafeZone on the App Store](https://apps.apple.com/us/app/id533054756) · [LiveSafe on the App Store](https://apps.apple.com/gb/app/livesafe/id653666211) · [LiveSafe anonymous tips, UT Austin](https://police.utexas.edu/contact/submit-anonymous-tip) · [LiveSafe, Yale](https://your.yale.edu/campus-essentials/community-safety/campus-safety-support/livesafe-app) · [SOSAFE on the App Store](https://apps.apple.com/cl/app/sosafe/id854686449?l=en) · [SOSAFE and Carabineros, T13](https://www.t13.cl/noticia/nacional/app-seguridad-sosafe-y-carabineros-trabajaran-juntos-disminuir-delincuencia-7-comunas) · [SOSAFE, Pauta](https://www.pauta.cl/actualidad/2020/11/15/sosafe-como-funciona-cuantos-usuarios-tiene-y-su-busqueda-de-mas-recursos.html) · [SafetyCulture issue reporting](https://safetyculture.com/issue-reporting) · [SafetyCulture help: Issues](https://help.safetyculture.com/using-safetyculture/issues)

<details>
<summary>Milestone 1 version of the benchmark</summary>

![UFROSafe competitor benchmark and feature synthesis, Milestone 1](./assets/Benchmark.png)

</details>

#### Customer Journey Map

The journey follows the experience from noticing a risk through deciding to report, choosing privacy, submitting the report, and checking its result. It highlights fear of identification as a critical moment and maps opportunities such as explaining non-punitive reporting, offering anonymous reporting, minimizing fields, and providing a tracking code.

For Milestone 2 the map was rebuilt in English and extended with two rows:

- **Associated interfaces (HD):** the high-fidelity screens that serve each stage, so every opportunity can be traced to what was implemented (for example, stage 5 → A08, C01–C03, N01).
- **AI layer:** where the AI photo check fits (stage 4) and why the other stages deliberately use no AI.

The barriers row also records the new Milestone 2 finding: a photo can show other people's faces or personal data.

![UFROSafe Customer Journey Map, Milestone 2](./assets/Customer_Journey_Map_M2.png)

<details>
<summary>Milestone 1 version of the Customer Journey Map</summary>

![UFROSafe Customer Journey Map, Milestone 1](./assets/Customer_Journey_Map.png)

</details>

### 3. Structure: navigation flow

The diagram below is a **navigation flow / information-architecture diagram**. It corresponds to the rubric’s *navigation flow* and *complete diagram* deliverables under the Structure plane; it is not a system architecture or data-flow diagram. It shows the home sections and screen-level paths for reporting a near miss, viewing the risk map, tracking a report, account, and information.

![UFROSafe navigation flow diagram](./assets/Diagrama.png)

### 4. Skeleton: low-fidelity design

The low-fidelity stage has two parts: hand-drawn paper sketches and digital grayscale wireframes in Figma.

#### Paper sketches

Six photographed paper wireframes document the first screen concepts for the report list/history, risk map, report form, and report details/status.

| | | |
| --- | --- | --- |
| ![Low-fidelity wireframe 1](./assets/Lowfi_wireframe1.jpg) | ![Low-fidelity wireframe 2](./assets/Lowfi_wireframe2.jpg) | ![Low-fidelity wireframe 3](./assets/Lowfi_wireframe3.jpg) |
| ![Low-fidelity wireframe 4](./assets/Lowfi_wireframe4.jpg) | ![Low-fidelity wireframe 5](./assets/Lowfi_wireframe5.jpg) | ![Low-fidelity wireframe 6](./assets/Lowfi_wireframe6.jpg) |

#### Digital low-fidelity wireframes

The digital low-fidelity set has 17 grayscale wireframes in Figma (page *Lo FI*). They cover every function in the navigation flow, including account and information, which were later left out of the HD scope.

| | | | |
| --- | --- | --- | --- |
| ![Home](./assets/lofi/LoFi_01_Home.png) | ![Emergency check](./assets/lofi/LoFi_02_Emergency_Check.png) | ![Emergency protocol](./assets/lofi/LoFi_03_Emergency_Protocol.png) | ![Step 1: privacy](./assets/lofi/LoFi_04_Step1_Privacy.png) |
| 1. Home | 2. Emergency check | 3. Emergency protocol | 4. Step 1: privacy |
| ![Step 2: location](./assets/lofi/LoFi_05_Step2_Location.png) | ![Step 3: type of risk](./assets/lofi/LoFi_06_Step3_Type.png) | ![Step 4: evidence](./assets/lofi/LoFi_07_Step4_Evidence.png) | ![Step 5: review and send](./assets/lofi/LoFi_08_Step5_Review.png) |
| 5. Step 2: location | 6. Step 3: type of risk | 7. Step 4: evidence | 8. Step 5: review and send |
| ![Report sent](./assets/lofi/LoFi_09_Report_Sent.png) | ![Risk map](./assets/lofi/LoFi_10_Risk_Map.png) | ![Risk detail](./assets/lofi/LoFi_11_Risk_Detail.png) | ![Tracking](./assets/lofi/LoFi_12_Tracking.png) |
| 9. Report sent | 10. Risk map | 11. Risk detail | 12. Tracking |
| ![My reports](./assets/lofi/LoFi_13_My_Reports.png) | ![Report status](./assets/lofi/LoFi_14_Report_Status.png) | ![Account: sign in](./assets/lofi/LoFi_15_Account_Login.png) | ![Account: profile](./assets/lofi/LoFi_16_Account_Profile.png) |
| 13. My reports | 14. Report status | 15. Account: sign in | 16. Account: profile |
| ![Information](./assets/lofi/LoFi_17_Information.png) | | | |
| 17. Information | | | |

### 5. Surface: high-fidelity interfaces

The high-fidelity interfaces are built in Figma as a mobile prototype (390 × 844 px) with a shared component library: buttons, bottom navigation, app bar, status badges, list items, and progress steps. All interface text is in Spanish. Every scoped screen is connected in the [clickable prototype](https://www.figma.com/proto/bRo8jpToOllqF5iKzCZG5N/UFROSafe?node-id=53-1180&starting-point-node-id=53%3A1180), which starts on the home screen.

#### Primary flow: report a risk

| Step | Screen | Purpose |
| --- | --- | --- |
| 1 | ![Home](./assets/hd/HD_01_Home.png) | Home. The main action, *Reportar un riesgo*, is the most prominent element; the emergency shortcut is placed directly below it. |
| 2 | ![Safety check](./assets/hd/HD_02_Safety_Check.png) | Safety check. Asks whether there is an emergency or an injured person before starting, because UFROSafe does not handle emergencies. |
| 3 | ![Privacy choice](./assets/hd/HD_03_Privacy_Choice.png) | Privacy choice. The person chooses anonymous or identified reporting before giving any details. |
| 4 | ![Location](./assets/hd/HD_04_Location.png) | Location. Use current location (with a permission notice) or type a building, room, or reference. |
| 5 | ![Risk category](./assets/hd/HD_05_Risk_Category.png) | Risk category. Three large options replace free text to reduce typing. |
| 6 | ![Description and photo](./assets/hd/HD_06_Description_Photo.png) | Optional description and photo. |
| 7 | ![Review](./assets/hd/HD_07_Review.png) | Review. Every answer can be edited before sending. |
| 8 | ![Confirmation](./assets/hd/HD_08_Confirmation.png) | Confirmation. Shows the tracking code, explains that *received* does not mean *resolved*, and offers progress notifications. |

#### Secondary flows: tracking and risk map

| Screen | Purpose |
| --- | --- |
| ![My reports](./assets/hd/HD_10_My_Reports.png) | *Mis reportes*: identified reports with their current status. Anonymous reports are checked with their code. |
| ![Report status](./assets/hd/HD_11_Report_Status.png) | Report status. A timeline shows the five states (*Enviando, Recibido, En revisión por Prevención, Acción asignada, Resuelto*), the current state, and what happens next. |
| ![Progress notification](./assets/hd/HD_12_Progress_Notification.png) | Progress notification. A lock-screen notice tells the person when their report changes state and opens its status screen. |
| ![Risk map](./assets/hd/HD_13_Risk_Map.png) | Risk map. Approximate zones with filters; no point shows who reported. |

#### Emergency and recovery states

| Screen | Purpose |
| --- | --- |
| ![Emergency numbers](./assets/hd/HD_09_Emergency_Numbers.png) | Emergency numbers. Internal UFRO contacts appear first, followed by public services (SAMU 131, Bomberos 132, Carabineros 133). |
| ![Send error](./assets/hd/HD_14_Send_Error.png) | Send error. Explains that the report was not sent and offers retry or review. |

The prototype also includes states for a missing location, a photo that could not be attached, an invalid or unknown tracking code, an empty filter result, and unavailable tracking or map services.

#### From low-fidelity to high-fidelity

The paper sketches defined four areas: report history, risk map, report form, and report details. The digital wireframes organised them into a five-step report form and a four-tab navigation. The HD design keeps these areas and changes how they work:

| Low-fidelity idea | High-fidelity result | Reason |
| --- | --- | --- |
| Report form on a single screen | Five short steps with a progress bar (privacy, location, category, details, review) | Reduce cognitive load and typing on mobile. |
| Privacy not addressed in the form | Privacy choice is the first step, before any sensitive data | Fear of identification is the critical moment in the Customer Journey Map. |
| Report details as static information | Status timeline with five states and progress notifications | A report should not stay in limbo; the person needs to know whether the case advances. |
| No emergency path | Safety check before reporting and an emergency screen with internal UFRO and public numbers | UFROSafe is preventive and must not delay an emergency call. |
| Navigation varied by screen | One bottom navigation (Inicio, Seguimiento, Mapa) on every screen | Consistency and predictable movement between flows. |
| Four tabs, including *Cuenta* | Three tabs: Inicio, Seguimiento, Mapa | Account and information are outside the Milestone 1 scope (one primary flow and two secondary flows). |
| Main action *Reportar casi accidente* | Main action *Reportar un riesgo* | Class feedback: "casi accidente" reads strangely to users. |

## Usability, accessibility, and iteration

The interface should prioritize readable text, sufficient contrast, accessible touch targets, clear visual hierarchy, low cognitive load, and one-handed mobile use where practical. Privacy choices should be explained before report details are requested. Emergency situations should be directed to the appropriate official channel.

## Heuristic evaluation

The prototype was reviewed with Nielsen's ten usability heuristics in the course workshop (*Taller Heurística*, 9 November 2026). Three evaluators (Diego Aido, Vicente Hernández, and Rocío Pérez) listed problems individually, consolidated them into 12 problems, and rated each one for severity and frequency. Criticality is the sum of both ratings, averaged across the three evaluators. The full report is in [`docs/Heuristic_Evaluation_Report.pdf`](./docs/Heuristic_Evaluation_Report.pdf).

### Results and changes

The five problems with the highest average criticality (IDs 11, 8, 2, 3, and 4) were prioritised and all five are fixed in the current prototype. Each row states the heuristic, the average criticality, and what changed.

| ID | Problem | Heuristic | Avg. criticality | Status | Change in the prototype | Screens |
| --- | --- | --- | --- | --- | --- | --- |
| 11 | It was unclear where the report goes and how updates appear. | Visibility of system status | 5.3 | Fixed | The status screen names the next step (*el equipo de Prevención revisará tu caso*) and shows a five-state timeline. The confirmation screen offers progress notifications, and a notification opens the updated status. | C03, C03.0–C03.5, A08, N01 |
| 8 | *Golpe o choque* and *Otra situación* did not respond in the map filter. | Error prevention | 4.6 | Fixed | Every situation filter now has a selected state, and an empty filter shows *Sin reportes con este filtro*. | B03, B03S, B03SG, B03SO, B04 |
| 2 | Tracking was ambiguous for anonymous versus identified reports. | Visibility of system status | 4.3 | Fixed | Both privacy screens now use parallel wording: anonymous reports are tracked with a code, identified reports in *Mis reportes* and with the code. *Mis reportes* states that anonymous reports are checked with their code. | A02, A02I, C02 |
| 3 | No success screen after sending. | Visibility of system status | 4.3 | Fixed | *Reporte recibido* shows the tracking code, explains that "received" does not mean "resolved", and offers *Ver estado* and progress notifications. | A08 |
| 4 | Emergency numbers had no direct call action. | Flexibility and efficiency of use | 4.3 | Fixed | Each emergency card now opens the phone dialler (`tel:` link), and the section labels say *toca para llamar*. Internal UFRO numbers are listed first. | E00 |
| 1 | Few ways to return to Home. | User control and freedom | 4.0 | Fixed | The bottom navigation, with *Inicio*, is on every screen, including form steps. | All screens |
| 5 | Main buttons sat too low on the screen. | Aesthetic and minimalist design | 3.3 | Fixed | All buttons sit above the bottom navigation and the system home indicator. | All screens |
| 7 | Selection buttons changed shape inconsistently (*Todos los campus*). | Consistency and standards | 3.6 | Fixed | Selected options share one style (outlined card with a check) in the campus and situation lists. | B03, B03S |
| 6 | Too much empty space on the location screens. | Aesthetic and minimalist design | 4.0 | Not addressed yet | Pending for the next iteration. | A03, A03S |
| 9 | Location confirmation is a separate screen. | Flexibility and efficiency of use | 3.6 | Not addressed yet | A typed place now continues without an extra screen (A03W); the separate confirmation remains only after *Usar mi ubicación*. | A03, A03W, A03S |
| 10 | No sign-in for reporting with identity. | Recognition rather than recall | 4.0 | Not addressed yet | Accounts are outside the product scope; the identity option is still shown without a sign-in flow. | A01, A02I |
| 12 | No way to withdraw a sent report. | User control and freedom | 3.6 | Not addressed yet | Pending for the next iteration. | C02, C03 |

<table>
  <tr>
    <td align="center"><img src="./assets/heuristic/HE_11_C03_Status.png" width="180" alt="Report status with five states"><br><sub>ID 11 · C03 status</sub></td>
    <td align="center"><img src="./assets/heuristic/HE_08_B03SG_Filter.png" width="180" alt="Map filter with Golpe o choque selected"><br><sub>ID 8 · B03SG filter</sub></td>
    <td align="center"><img src="./assets/heuristic/HE_02_A02_Anonymous.png" width="180" alt="Anonymous report screen"><br><sub>ID 2 · A02 anonymous</sub></td>
    <td align="center"><img src="./assets/heuristic/HE_02_A02I_Identified.png" width="180" alt="Identified report screen"><br><sub>ID 2 · A02I identified</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/heuristic/HE_03_A08_Confirmation.png" width="180" alt="Report received confirmation"><br><sub>ID 3 · A08 confirmation</sub></td>
    <td align="center"><img src="./assets/heuristic/HE_04_E00_Call_Links.png" width="180" alt="Emergency numbers with call links"><br><sub>ID 4 · E00 call links</sub></td>
    <td align="center"><img src="./assets/heuristic/HE_05_C02_My_Reports.png" width="180" alt="My reports list"><br><sub>IDs 1, 2, 5 · C02</sub></td>
    <td></td>
  </tr>
</table>

## Milestone 1 feedback and changes

The table below lists each observation received at the Milestone 1 presentation and the change made in the Figma prototype.

| Feedback | Change made | Screens |
| --- | --- | --- |
| Some flows were not connected. | The prototype was audited screen by screen. After *Enviar*, the sending screen now advances automatically to the confirmation, and a failed offline send advances to the error screen. Every screen now has at least one way in and one way out. | A07, A07X, A08, X01 |
| Footer menus were not standardized (black and white). | One bottom navigation component, in a single dark style, is used on every screen, including form steps. | All screens |
| Inconsistent buttons and texts. | All actions use one button component (56 px) with primary and secondary variants. Redundant helper text inside buttons was removed and status names now match across screens. | All screens |
| Buttons too low on mobile, in the space reserved for system menus. | System status and home-indicator bars were added to every frame, and all buttons now sit above the bottom navigation. | All screens |
| "Casi accidente" reads strangely. | The main action is now *Reportar un riesgo*, and the home question is *¿Viste algo que pudo terminar en accidente?* | H00 and report flow |
| It was not clear how the person knows whether the case advances. | A status timeline with five visible states, an opt-in for progress notifications on the confirmation screen, and a notification that opens the report's status. | A08, C02, C03, C03.0–C03.5, N01 |
| Include internal UFRO emergency numbers, not only external ones. | The emergency screen lists internal UFRO contacts first, then public services. | E00 |
| The Benchmark was rated *Malo* in the progress checks. | The comparisons were checked against public sources and rebuilt as an exploration guide, a comparison table, and the quadrant idea map with corrected app tags. Three claims from the first version were corrected. | [Benchmark](#benchmark) |
| The Customer Journey Map was rated *Malo* in the progress checks. | The map was rebuilt in English with the implemented HD interfaces under each stage, the opportunities marked as implemented, and an AI layer row for Milestone 2. The Milestone 1 version is kept for comparison. | [Customer Journey Map](#customer-journey-map) |
| AI Usage Log had no human decisions. | The log below now records the team's decisions per assisted artifact. | [AI usage log](#ai-usage-log) |

## Milestone 2: Human–AI interaction self-audit

### Audited feature

**AI photo check.** When a person adds a photo to a report, an AI model checks whether it shows a face or personal data (for example a name or ID number on a document) before it is attached. The purpose is to protect the privacy of third parties who appear in photos of campus risks. The photo is optional, so the check never blocks a report.

**Why this feature, from the personas and the journey.** José Vidal and Alexander Gutiérrez both list *photo attachment* among their needs, and every persona asks for a fast report. The Customer Journey Map shows that the critical moment of the journey is the fear of being exposed (stage 2–3). In stage 4, a photo taken in a shared space (a corridor, a staircase, a lab) easily shows other students or staff, so the same fear applies to them. The AI checks the photo right after it is taken, in stage 4, so the reporter keeps useful evidence without exposing anyone. A fixed rule cannot recognise a face or a name on a document, which is why AI is the right tool here. The other stages use no AI on purpose: privacy is the person's own choice and must never be inferred, and report status comes from staff, not from a prediction (see the AI layer row in the [Customer Journey Map](#customer-journey-map)).

Audited screens (all other screens are out of scope):

| Code | Screen | Role in the feature |
| --- | --- | --- |
| A05 / A05T | *¿Quieres agregar algo?* (step 4 of 5) | Announces the check before the photo is taken or chosen. |
| A05IA | *Revisa esta foto* | Shows a photo the AI flagged, why, and what the person can do. |
| A05F | *Foto agregada* | Photo attached after the check passed. |
| A05FR | *Foto adjuntada para revisión* | Photo attached after the person overrode the AI. |

### Judgment scale

Judgments follow an adaptation of the procedure in Amershi et al. (2019), which rated each example on a 5-point semantic differential. We use a categorical judgment per guideline (Meets, Partial, Does not meet, Not applicable), oriented to design decisions. Every Partial specifies what is met and what is not, and every Not applicable explains why the guideline is irrelevant to the audited feature.

### Applicability filter (before judging)

| Guideline | Why it does not apply |
| --- | --- |
| G12 Remember recent interactions | Each photo is checked on its own and the check holds no dialogue. Earlier answers in the report (location, category) are kept by the form, not by the AI. |
| G13 Learn from user behavior | **Design decision:** the check is not personalised. Every person's photos are checked with the same criteria, so a reporter's history never changes how strictly their photos are treated (see G6). |
| G14 Update and adapt cautiously | The check returns one result per photo and never changes it afterwards, nor any other field of the report. Nothing adapts while the person is using the form. Changes to the model between versions are covered by G18. |

### AI error matrix

| ID | AI error | Cost for the person | Interface response | Screens | Guidelines |
| --- | --- | --- | --- | --- | --- |
| E01 | **False positive.** A photo of a real risk (an exposed cable, a wet floor) is flagged because a person or a poster appears in the background. | The reporter loses the evidence or gives up on the report; the risk may stay unattended. | The reason is shown, and *La foto está bien, adjuntarla* attaches it for human review without delaying the report. | A05IA → A05FR | G8, G9, G11, G15, G16 |
| E02 | **False negative.** A photo with an identifiable face or a document with personal data passes the check. | A third party's privacy is exposed to the people handling the report, without their consent. | A05 says what is checked and that the AI can be wrong; A05F reminds the reporter to check for faces and personal data before continuing. | A05, A05F | G1, G2, G6 |
| E03 | **Ambiguous input.** A dark or blurry photo taken at night, where the AI cannot tell what it shows. | The person receives a verdict that looks equally certain whether the AI was sure or not. | Hedged wording (*Parece mostrar…*, *podría ser*) and two alternatives. A separate low-confidence state is not designed yet (see G10). | A05IA | G2, G10 |

### Audit table

| Guideline | Screen / flow | Judgment (first audit) | Evidence | Linked error | Design change and re-audit |
| --- | --- | --- | --- | --- | --- |
| G1 Make clear what the system can do | A05, A05T | Partial | Met: the notice under *Foto* said *La IA revisará la foto para detectar posible contenido no apto*, so the check was not hidden. Not met: *contenido no apto* did not say what the AI looks for. | E02 | The notice now names what is checked: *rostros o datos personales*. Partial → **Meets**. |
| G2 Make clear how well the system can do what it can do | A05, A05IA | Partial | Met: the A05IA callout said *posiblemente no apta*. Not met: the A05IA title *Foto no válida* stated the verdict as a fact, and A05 never said the AI can be wrong. | E02, E03 | A05 adds *Puede equivocarse*; the A05IA title is now *Revisa esta foto*. Partial → **Meets**. |
| G3 Time services based on context | A05 → A05IA | Meets | The check runs immediately after *Tomar foto*, inside step 4, when retaking the photo is still easy. It does not interrupt at *Enviar*, when a rejection would cost more. | — | No change. **Meets**. |
| G4 Show contextually relevant information | A05IA | Meets | The result appears in the photo step (stepper *Paso 4 de 5 · Detalle*) and refers only to the photo just taken. | — | No change. **Meets**. |
| G5 Match relevant social norms | A05IA | Partial | Met: informal *tú* and a calm tone, as in the rest of the app. Not met: *Foto no válida* and *contenido no apto* sound like an accusation to a student who is helping by reporting a risk. | E01 | Title *Revisa esta foto*, callout *Parece mostrar un rostro* and the reason *Para cuidar su privacidad*. Partial → **Meets**. |
| G6 Mitigate social biases | A05IA, A05FR | Partial | Met: the same check applies to everyone and uses no data about the reporter (G13); no rejection blocks a report. Not met: face detectors can perform worse for some skin tones or for people wearing helmets or masks, and the prototype cannot show or measure this. | E01, E02 | The override (A05FR) and human review limit the effect of an unequal error. **Partial (declared)**: it must be checked with the real model and with diverse evaluators in the Wizard of Oz test. |
| G7 Support efficient invocation | A05 | Meets | The check starts automatically after *Tomar foto* or *Elegir de la galería*; there is no extra step. | — | No change. **Meets**. |
| G8 Support efficient dismissal | A05IA | Partial | Met: *Continuar sin foto* dismisses the photo at no cost. Not met: the person could not dismiss the AI's verdict and keep the photo. | E01 | New text action *La foto está bien, adjuntarla*. Partial → **Meets**. |
| G9 Support efficient correction | A05IA | Does not meet | When the AI was wrong, the only options were *Tomar otra foto* or *Continuar sin foto*; the correct photo could not be kept. | E01 | *La foto está bien, adjuntarla* leads to A05FR, which keeps the photo. Does not meet → **Meets**. |
| G10 Scope services when in doubt | A05IA | Partial | Met: hedged wording and two alternatives instead of silently dropping the photo. Not met: the same screen appears whether the AI is sure or unsure; there is no low-confidence state. | E03 | Not changed in this iteration (priority 2). **Partial (declared)**: a low-confidence state that attaches the photo for review, without asking, will be tested in the Wizard of Oz session. |
| G11 Make clear why the system did what it did | A05IA | Does not meet | The callout only said *La IA marcó la foto como posiblemente no apta*, with no reason. | E01 | The callout now names what was detected: *La IA detectó lo que podría ser el rostro de una persona*. Does not meet → **Meets**. |
| G12 Remember recent interactions | — | Not applicable | See the applicability filter. | — | — |
| G13 Learn from user behavior | — | Not applicable | Design decision: no personalisation (see the applicability filter). | — | — |
| G14 Update and adapt cautiously | — | Not applicable | See the applicability filter. | — | — |
| G15 Encourage granular feedback | A05IA | Does not meet | There was no way to say that this specific result was wrong. | E01 | *La foto está bien, adjuntarla* reports the error on this result, and A05FR confirms *Marcaste que la IA se equivocó*. Does not meet → **Meets**. |
| G16 Convey the consequences of user actions | A05IA, A05FR | Does not meet | Nothing explained what happened after overriding or skipping the photo. | E01 | A05FR explains that a person from Prevención de Riesgos will review the photo and that the report is not delayed. Does not meet → **Partial (declared)**: it does not say whether corrections improve future checks, because the team has not decided whether they will be used for that, and the prototype must not promise it. |
| G17 Provide global controls | A05 | Does not meet | There is no setting to turn the check off. | E02 | **Not corrected, justified**: the check protects people who did not consent to be photographed, so the reporter cannot turn it off for them. The person always keeps control of their own report: the photo is optional and every verdict can be overridden. |
| G18 Notify users about changes | — | Does not meet | There is no way to tell users when the check starts detecting new kinds of content. | — | **Not corrected, justified** (priority 3): no change to the model is planned during the project. If the criteria change, the *Información* screen will list them. |

**First audit:** 3 Meets (G3, G4, G7), 6 Partial (G1, G2, G5, G6, G8, G10), 6 Does not meet (G9, G11, G15, G16, G17, G18), 3 Not applicable (G12, G13, G14).

**After the redesign:** 10 Meets, 3 Partial (G6, G10, G16), 2 Does not meet with justification (G17, G18), 3 Not applicable.

### Prioritisation by cost of error

| Priority | Guidelines | Error | Cost for the person | Response |
| --- | --- | --- | --- | --- |
| 1 | G8, G9, G11, G15 | E01 false positive | Evidence is lost or the report is abandoned, so a real risk may go unattended. | Reason shown and override with human review (A05IA, A05FR). Done. |
| 1 | G1, G2, G6 | E02 false negative | A third party's privacy is exposed. | Notice of what is checked and that it can fail; reminder in A05F. Done; G6 stays Partial. |
| 2 | G5, G16 | E01 false positive | The reporter feels accused or does not know what happens next, and may stop using the channel. | New wording in A05IA and explanation in A05FR. Done; G16 stays Partial. |
| 2 | G10, G2 | E03 ambiguous input | A verdict that looks certain when it is not. | Hedged wording done; low-confidence state planned for the Wizard of Oz test. |
| 3 | G17, G18 | — | Less control over the feature and no notice of changes. | Justified and not corrected (see the table). |

### Redesigned screens

| A05 notice | A05IA flagged photo | A05FR override |
| --- | --- | --- |
| ![A05 notice](./assets/hd/HD_06_Description_Photo.png) | ![A05IA flagged photo](./assets/hai/HAI_A05IA_Photo_Check.png) | ![A05FR override](./assets/hai/HAI_A05FR_Override.png) |
| *La IA revisa si la foto muestra rostros o datos personales. Puede equivocarse.* (G1, G2) | Non-accusatory title, the reason, and *La foto está bien, adjuntarla* (G5, G8, G9, G11, G15). | Confirms the correction and explains what happens next (G15, G16). |

The audit covers only what is visible in the interface. It does not establish that the model is accurate or fair, which is why the error matrix and the Wizard of Oz evaluation remain necessary.

## AI usage log

Generative AI was used only to iterate the high-fidelity interfaces in Figma, to draft this README, and to draft the Milestone 2 self-audit and the Milestone 2 updates of the Customer Journey Map and the benchmark. Research, personas, the Value Proposition Canvas, the Milestone 1 benchmark, the Milestone 1 Customer Journey Map, the navigation flow, and the paper low-fidelity wireframes were produced by the team without AI.

Each prompt is stored verbatim, with its author, tool, date, three human decisions, and approval, in the [prompt log repository](https://github.com/TilinInsano312/UFROSafe-ux-develop/tree/default/ai_log/entries). The table below consolidates that log by artifact. Human decisions are taken from the team's own follow-up instructions and reviews recorded in those prompts.

| Artifact | Tool and assistance | Documented decisions |
| --- | --- | --- |
| `README.md` | OpenAI; instruction: create an English README following the supplied rubric, project context, examples, and assets. | 1. Used English to meet the repository language requirement. 2. Kept the primary report flow and no more than two secondary flows, based on the supplied project context. 3. Linked the supplied local assets and preserved the existing hosted project visuals. |
| HD design system and first screens (Figma pages 03–08) | Codex; instruction: plan and build an HD design aligned with Milestone 1, using UFRO colours and the documented flow (`AI-20261021T024522Z`, `AI-20261021T025813Z`). | 1. **Accepted** privacy choice before sensitive inputs, because fear of identification is the critical moment in the journey. 2. **Accepted** the UFRO blue palette with an extra accent colour, based on UFRO's institutional colour. 3. **Accepted and extended** the short reporting flow with two secondary flows; the team added a map of Campus Andrés Bello. |
| HD visual iteration v2: home, iconography, mascot (H00, A08) | Claude Code and Codex; instruction: clarify the home, remove example and "prototype" texts, add iconography, give the app more personality (`AI-20261025T000014Z`, `AI-20261025T001154Z`, `AI-20261205T213003Z`, `AI-20261205T213630Z`, `AI-20261205T221618Z`). | 1. **Corrected**: the team asked to replace text-heavy content with icons because the screens were overwhelming. 2. **Rejected** the AI's blue background for the mascot ("it looked wrong") and restored the original colour. 3. **Corrected** the mascot artwork by supplying the team's own SVG to replace the AI-drawn version. |
| Contrast and visual hierarchy (buttons, navigation, icons) | Codex; instruction: increase contrast of secondary buttons, spacing in the navigation bar, and icon contrast (`AI-20261205T081156Z`, `AI-20261205T212159Z`, `AI-20261206T180117Z`). | 1. **Corrected** secondary actions, which were hard to see, to an outlined variant. 2. **Corrected** the "Cambiar lugar" and back controls after review showed they were still hard to see. 3. **Corrected** A02, A02I, and B03S, which the team found inconsistent with the screens already fixed. |
| Mobile layout: safe area, system bars, persistent navigation | Claude Code and Codex; instruction: add 24–32 px margin above device menus, then add system bars and the main menu on every screen (`AI-20261216T203219Z`, `AI-20261216T204155Z`, `AI-20261223T024130Z`, `AI-20261223T024601Z`). | 1. **Set** the margin range (24–32 px) so buttons do not collide with device menus. 2. **Corrected** the first result ("raise it a bit more") after reviewing it. 3. **Corrected** spacing after the menu was added to every screen, so each component has room to breathe. |
| Report tracking section (C02, C03, C03.0–C03.5) | Claude Code; instruction: create a tracking section with five states written by the team, and add internal UFRO emergency numbers (`AI-20261216T215339Z`). | 1. The five states and their texts were **written by the team**; the AI only laid them out. 2. The AI was allowed to propose one extra state; it added *No reparado*. 3. **Corrected** state names later so they match on every screen (`AI-20261216T234019Z`). |
| UI consistency fix (footer, buttons, texts) | Claude Code; instruction: find and plan fixes for the footer, button, and text inconsistencies reported in class, then run the plan (`AI-20261216T230231Z`, `AI-20261216T234019Z`). | 1. **Accepted** the proposed bottom-spacing rule and the existing icons. 2. **Corrected** buttons whose helper text repeated the title (e.g. A02I), removing the extra text. 3. **Corrected** the emergency question to use the wording recommended in the project document. |
| Prototype flow check (all screens) | Claude Code; instruction: check the prototype for flow inconsistencies, then fix them (`AI-20261216T204509Z`, `AI-20261216T205756Z`). | 1. **Accepted** new success-state screens for location, photo, and filters, so the main flow can be walked end to end. 2. **Accepted** back links that return to the previous screen and edits that return to review, so no step is repeated. 3. **Accepted** removing the back button from the sending screen, to prevent duplicate or lost reports. |
| Milestone 1 feedback pass (A07, A07X, N01, C03.2N, C02) | Claude Code; instruction: apply the Milestone 1 feedback in Figma and update this repository. | 1. **Accepted** automatic transitions after sending, because the main flow stopped at the sending screen. 2. **Accepted** a notification that refers to the user's own report and opens its status, so the tracking story is coherent. 3. **Accepted** tighter spacing in *Mis reportes*, so no content is hidden by the navigation. |
| Photo content check screen (A05, A05IA) — Milestone 2 | Codex; instruction: add a notice that AI checks photos for inappropriate content, and a screen for a rejected photo (`AI-20261223T025158Z`). | 1. **Accepted** telling the user before the photo that AI will check it, so the automatic check is never hidden. 2. **Accepted** uncertain wording (*posiblemente no apta*), because the AI can be wrong. 3. **Accepted** *Continuar sin foto*, because an AI rejection must never block an optional step. |
| Milestone 2 HAI self-audit and photo-check redesign (A05, A05T, A05IA, A05FR) | Claude Code; instruction: draft and complete the self-audit with the 18 guidelines, including the error matrix and the redesign. | The judgments, the error matrix, and the redesign were drafted by the AI. The team still has to review them together before submission, especially G5 and G6, which require diverse evaluators. |
| Customer Journey Map update for Milestone 2 | Claude Code; instruction: adapt the Customer Journey Map to the rubric with what was implemented. | The AI translated the team's Milestone 1 map into English and added the interfaces and AI layer rows; the stages, needs, barriers, and opportunities are the team's own. The team still has to review the new rows before submission. |
| Benchmark update for Milestone 2 | Claude Code with web search; instruction: refactor the benchmark comparisons to reflect what the apps actually do. | The AI checked each comparison against public sources, rebuilt the table and the idea map, and listed the sources. The apps and the four idea-map categories are the team's own. The team still has to check the corrected claims before submission. |
| Heuristic evaluation fixes and summary | Claude Code; instruction: apply the workshop results to the prototype and document them. | The evaluation, ratings, and priorities are the team's own (workshop report). The AI checked each of the 12 problems against the current prototype, added `tel:` call links to E00, aligned the tracking wording in A02 and A02I, and drafted this section. Problems 6, 9, 10, and 12 are left open for the team to decide. |

This log does not claim AI assistance for research, personas, the canvas, the Milestone 1 benchmark, the Milestone 1 journey map, the navigation flow, or the low-fidelity wireframes.

## Project context

The project is developed for the User Experience Design and Human-Computer Interaction (UXD/HCI) coursework at Universidad de La Frontera. The assets below are the project visuals currently stored in the repository.

### Local assets

| File | Description |
| --- | --- |
| [`assets/Values_Canvas.png`](./assets/Values_Canvas.png) | UFROSafe Value Proposition Canvas. |
| [`assets/UserUX-1.png`](./assets/UserUX-1.png) | Student UX persona. |
| [`assets/UserUX-2.png`](./assets/UserUX-2.png) | Infrastructure administrator UX persona. |
| [`assets/UserUX-3.png`](./assets/UserUX-3.png) | Academic UX persona. |
| [`assets/Benchmark_M2.png`](./assets/Benchmark_M2.png) | Benchmark idea map, Milestone 2 (current). |
| [`assets/Benchmark.png`](./assets/Benchmark.png) | Benchmark, Milestone 1 version. |
| [`assets/Diagrama.png`](./assets/Diagrama.png) | Navigation flow / information-architecture diagram. |
| [`assets/Customer_Journey_Map_M2.png`](./assets/Customer_Journey_Map_M2.png) | Customer Journey Map, Milestone 2 (current). |
| [`assets/Customer_Journey_Map.png`](./assets/Customer_Journey_Map.png) | Customer Journey Map, Milestone 1 version. |
| [`assets/Lowfi_wireframe1.jpg`](./assets/Lowfi_wireframe1.jpg) – [`Lowfi_wireframe6.jpg`](./assets/Lowfi_wireframe6.jpg) | Six photographed low-fidelity paper wireframes. |
| [`assets/lofi/`](./assets/lofi/) | Digital low-fidelity wireframes exported from the Figma *Lo FI* page. |
| [`assets/hd/`](./assets/hd/) | High-fidelity screens exported from the Figma prototype. |
| [`assets/heuristic/`](./assets/heuristic/) | Screens that fix the problems from the heuristic evaluation. |
| [`docs/Heuristic_Evaluation_Report.pdf`](./docs/Heuristic_Evaluation_Report.pdf) | Heuristic evaluation workshop report (Spanish). |
