# dormakaba MEA Process Hub – design guidelines

How the tool, its flowcharts and its documents look and behave, so that every new screen, export and flow stays consistent.
They were **derived from what was built and decided in the development of the tool** (code values are quoted exactly). Where a rule comes from a decision rather than from code, it says so.

## 0. Status – read this first
| Point | Consequence |
|---|---|
| **These are the tool's own guidelines, not the official dormakaba brand manual.** The colours were sampled from the *Marketing Collateral 2017 – MEA Catalogues and Brochures Policy*. | The 2017 document may have been replaced. Group Communication confirms the current colours, typeface and logo use before the tool is shown outside MEA. I could not check this. |
| The logo files were cut from the policy cover. | Internal dormakaba material only. For anything external, use the files and rules of Group Communication. |
| The role colours of the flowcharts come from the master canvas, not from the brand. | They carry meaning (the responsible role), see section 6. Do not restyle them for looks. |

## 1. Principles
1. **Content before decoration.** The tool is a document system. Calm, white, readable; colour is used to carry meaning.
2. **Never colour alone.** Status, role and result are always also in text or shape (accessibility rule, section 9).
3. **Say what is true.** Unapproved content is marked as such everywhere it leaves the tool (*UNCONTROLLED DRAFT*, classification line). No screen or export may suggest an approval that did not happen.
4. **One look on every medium.** Screen, Word, PDF, HTML and SharePoint use the same colours, the same typeface and the same flow pictures.
5. **Readable by everyone.** WCAG 2.1 A/AA is the minimum; the build checks it automatically, a person checks the rest (`ACCESSIBILITY_CHECK.md`).
6. **Plain English, short.** Buttons say what happens (*Approve review*, *Run restore drill now*, *Suggest a change*), not "Submit" or "OK".
7. **Manager level.** Show the decision, the risk and the owner first; detail on demand.

## 2. Colour
### 2.1 Brand colours
| Token | Value | Use | Never |
|---|---|---|---|
| dormakaba blue | `#003594` | Titles, headings, primary buttons, table headers, links, swimlane and linked-process outlines | Large background areas inside the tool (the cover panel excepted) |
| dormakaba red | `#E4002B` | Kicker line above a title, emphasis, decision diamonds, the *No* branch, *UNCONTROLLED DRAFT* | Body text; error text (see 2.3) |
| Light grey | `#E6E6E6` | Cover title band, label cells in tables, linked-process boxes | – |
| Ink | `#1E1E1E` | Body text | Pure black for text |
| Muted | `#6E6E6E` | Secondary text, hints | Text that must be read (contrast on grey backgrounds) |
| Line | `#E0E0E0` in the tool, `#BFBFBF` in documents | Borders | – |
| Page background | `#F4F4F4`; cards `#FFFFFF` | Tool surfaces | – |

### 2.2 Status colours (tool)
| Meaning | Text | Background | Use |
|---|---|---|---|
| OK, approved, passed | `#1F7A4D` | `#E3F3EA` | Chips and banners for success |
| Needs attention | `#8A5A00` | `#FFF3D6` | Warnings, overdue, open findings |
| Error, rejected, changes requested | `#A4262C` | `#FDE7E9` | Failures, destructive buttons |
| Information | `#245A8D` | `#E3EEFA` | Notes, hints |
| Special (change request) | `#5B3FA0` | `#EEE8FA` | Tasks that come from readers |

### 2.3 Rules
* **Red text on white** uses `#C20024` (`--redtext`), because `#E4002B` is too light for small text. Keep `#E4002B` for shapes, lines and the kicker.
* **Contrast:** text 4.5 : 1 against its background (3 : 1 for large text and for the outline of a control). The build's axe check enforces it on nine pages.
* **Dark mode** follows the system setting. It swaps the surface and status colours (background `#111418`, cards `#1A1F26`, ink `#ECECEC`, blue becomes `#7D9BE0`, red text `#FF8095`) and shows the white logo. A new colour needs a dark value in the same commit.

## 3. Typography
| Where | Face | Size and weight |
|---|---|---|
| Tool | Arial, then Liberation Sans, Helvetica | 14 px, line height 1.45; brand name 16 px semibold |
| Word and HTML exports | Arial | Normal 10 pt; Heading 1 22 pt blue; Heading 2 16 pt blue; Heading 3 11 pt bold ink; table text 9.5 pt |
| PDF | Arial on Windows; otherwise the metric-compatible Liberation Sans; Vera only as the last resort | Same sizes as Word |
| Flow shapes | Arial, `#484848` | 11 pt; decisions and start/end bold; notes 9 pt; connector labels 10 pt bold |
Rules: no other typeface; no all-caps except the fixed mark *UNCONTROLLED DRAFT*; the smallest sizes in use are 9 pt in documents (notes) and 12 px in the tool (small buttons) – do not go below them.

## 4. Logo and page layout
| Element | Rule |
|---|---|
| Files | `mea_hub/static/brand/`: `dormakaba_logo.png` (colour, on light), `dormakaba_logo_white.png` (on blue or dark), `dormakaba_mark.png`, `favicon.png` |
| Top bar (tool) | 56 px, white, logo left with the product name *MEA Process Hub*, search in the middle, user and sign-out right |
| Navigation | 210 px left column; labels as in the tool (Dashboard, Process Landscape, Master Handbook, Process Library, Flow Studio, Departments, Governance, Audit & Review, Reports, Import & Sources, Export Center, Administration) |
| Cover (DOCX/PDF/HTML) | Blue panel with white details and the *Classification* line; red title on the grey band; logo bottom right |
| Page header | Red kicker line (document or department) above a blue title |
| Footer | Page number · document title · classification · *Region MEA* · logo |
| Settings | Organisation name, classification label (default `Internal`), region label (default `Region MEA`) and footer text are set under *Administration ▸ Settings*, never hard-coded in a template |

## 5. Interface components
| Component | Rule |
|---|---|
| Cards | White, 12 px radius, 1 px line border; one idea per card |
| Primary button | Blue fill, white text (`btn pri`); **one per view**; secondary buttons have a line border; destructive buttons have red text and border (`btn bad`) |
| Small button | `btn sm` for table rows and card toolbars |
| Chips | Rounded, one status word, status colour from 2.2 |
| Banners | Full width at the top of a card or page; `info`, `warn`, `bad`; say what to do, not only what happened |
| Tables | Blue header with white 9.5 pt text in documents; light grey label cells; scroll area keyboard-focusable |
| Dialogs | Name in the title; focus moves in and returns to the button; Esc closes; the primary action says what it does. *Target behaviour – to be confirmed by the manual keyboard check (A4, B8)* |
| Password prompt | Used when a signed decision needs re-authentication (setting *Ask for the password again*); wrong attempts count towards the sign-in lock |
| Messages | Toasts live in an `aria-live="polite"` region; a blocking problem is shown in a `bad` banner next to the item it concerns |
| Empty states | Say what is missing and the next action ("There is no picture of this map yet. Open and save it once in Flow Studio.") |
| Focus | 2 px outline in the brand blue with 2 px offset on every link, button, tab and summary; never remove it |
| Skip link | First element of every page: *Skip to main content* |
| Responsive | Two breakpoints: below 1000 px two-column layouts stack; below 760 px the process list folds away and the login panel stacks. Every main page must fit a phone width without sideways scrolling of the main text |

## 6. Flowcharts (Flow Studio, imported draw.io, exports)
This section is a rule set, not a taste: the tool **reads** the drawing back (activities, roles, decisions, links), so shape, colour and text carry data.
### 6.1 Shapes
| Element | Style | Meaning |
|---|---|---|
| Start | Rounded pill, white fill, **green** outline `#009900` 2 pt, bold | Where the process begins |
| End | Rounded pill, white fill, **black** outline 3 pt, bold | Where it ends |
| Activity | Rounded box, white fill, outline = **role colour**, 2 pt (1.5 pt and grey when no role is named) | One step done by one role |
| Decision | Diamond, white fill, outline = role colour, 2 pt, bold | A question with at least two answers |
| Linked process | Process-shape box, grey fill `#E6E6E6`, blue `#003594` outline and bold blue text; text contains the process ID, e.g. *Ref S#: WL-S-QC-01* | A clickable link to another process |
| Note | Yellow note shape `#FFFFE0`, outline `#BFBFBF`, 9 pt, dashed grey connector | Checklist item, scope sentence or hint, never a step |
| Fork / join | Thin dark bar `#484848` | Parallel steps (at most 4 branches) |
| Swimlane | Light grey `#F2F2F2` header with role-coloured outline, dashed `#D9D9D9` lane body | One lane per role (layout *Swimlanes*) |
### 6.2 Connectors and colour
| Element | Rule |
|---|---|
| Flow arrow | Orthogonal, rounded, 1.5 pt, `#484848`, classic arrowhead |
| Answer *Yes* | Green `#009900`, label *Yes* |
| Answer *No* | Red `#E4002B`, label *No* |
| **Outline colour = responsible role.** One colour per role, defined once in the **master legend** (Sales `#1E90FF`, Customer Service `#2E8B57`, Procurement Head `#0000CD`, Warehouse `#2F4F4F`, Logistics `#008080` and so on for all roles) | A role keeps its colour in every flow. Add a new role in the master legend, never ad hoc in one flow. A grey outline means "no role named", which the flow check reports |
| Every flow carries the master legend | Shape key and role colours, the roles used in that flow in bold |
### 6.3 Layout and writing
* Direction: top to bottom; one main column with the branches beside it (layout *Single column*) or one lane per role (*Swimlanes*). Parallel work uses *Parallel:* lines.
* Title bar: **Process Map – Name – ID**, in blue, Arial.
* Write steps as **Role: activity** with a role from the master legend; start with a verb; one action per box; name the SAP transaction in the step text when one is used (for example *VL01N*).
* Every decision has both answers drawn (the flow check reports an open answer). Every step is connected to the start.
* Process IDs follow the pattern 2–3 letters, 1–2 letters, 2–3 letters, two digits (optional `.n`), for example `PD-M-PC-01`; the meaning of the parts is defined by the document controller, not by the tool. A provisional ID is marked as provisional until the owner confirms it.
* Wide maps: split with export areas or keep as an overview; the exported picture must be readable at print size.
* Every flow has a **text version** (steps in reading order) for readers who cannot see the picture; it does not replace checking the picture.

## 7. Documents (Word, PDF, HTML, SharePoint publication)
| Element | Rule |
|---|---|
| Classification | Shown on the cover and in the footer; default `Internal` |
| Unapproved content | Red *UNCONTROLLED DRAFT – n of m processes not yet approved* on the cover and in the header; removed only when everything shown is approved |
| Signed decisions | A row on the header block shows who reviewed, approved and published, when, and the fingerprint |
| Flow picture | The same rendering as the editor; clickable process links only in HTML and SharePoint |
| Tables | Header row blue with white bold text, 9.5 pt; label column light grey |
| Snapshot hash | Exports carry the hash of the data they were made from |

## 8. Content standards (from the original brief)
* Do not invent company policy, approvals or SAP configuration. A field that is unknown stays empty or is marked *to be confirmed by the owner*.
* Imported content is never shown as approved. It stays *imported* or *draft* until it passes review, approval and publication.
* Draft RACI and draft SAP work instructions carry a visible draft mark until the owner confirms them (the accountable role is the missing field most often).
* Imported business documents never go to an external AI or diagram service without explicit administrator configuration and approval; draw.io runs locally.
* Reading statistics show counts only; never show who read what.

## 9. Accessibility rules
1. Every form field has a label or accessible name.
2. State is also in text: a status chip says *Draft*, an answer says *Yes* or *No*, a role is named in the step.
3. Everything works with the keyboard; focus is visible; dialogs return focus.
4. Pictures have a text alternative; the flow has a text version; the landscape map's click areas have names (*Open PD-M-PC-01 – Procure Consumables*).
5. Zoom to 200 % without losing content; phone width supported.
6. Links inside running text are marked by more than colour.
7. The build runs axe-core (WCAG 2.1 A/AA) on nine pages and fails on any serious finding; a person runs the keyboard and screen-reader check before roll-out.

## 10. Do and don't
| Do | Don't |
|---|---|
| Use the tokens in `style.css` (`--brand`, `--red`, `--ok` …) | Write a new hex value into a component |
| Add a role to the master legend | Pick a role colour by taste |
| Put the classification and the draft mark on every export | Hide the draft mark to make a document look finished |
| One blue primary button per view | Several competing primary buttons |
| Write "Approve review" | Write "Submit" |
| Add a dark-mode value with every new colour | Ship a colour that is unreadable in dark mode |
| Keep the logo files unchanged, with clear space | Stretch, recolour or put the logo on a busy background |

## 11. Where the rules live in the code
| Rule | File |
|---|---|
| Brand colours, logo files, PDF fonts | `mea_hub/brand.py` |
| UI tokens, components, dark mode, breakpoints | `mea_hub/static/style.css` |
| Layout, navigation, skip link, text version of a flow | `mea_hub/static/app.js` |
| Flow shapes, connector colours, layouts | `mea_hub/flowbuild.py` (reading back: `flowread.py`; BPMN: `bpmn.py`) |
| Word / PDF / HTML styling, draft marks, signed-decision row | `mea_hub/exporter.py` |
| Role colours | The master legend (*Governance*), stored in the configuration |
| Accessibility checks | `tests/e2e/run.js`, `docs/ACCESSIBILITY_CHECK.md` |

## 12. Open points
1. **Confirm the colours, typeface and logo use against the current dormakaba brand guidelines** (Group Communication). Owner: you. Until then these guidelines apply inside MEA only.
2. The master legend uses more than 30 role colours, several of them close to each other (for example the greens and purples). Consider grouping roles by department with a pattern or a lane label so that a person with colour-vision deficiency can still tell two roles apart. Swimlanes already solve this, because the role is also written in the lane. [Medium Confidence]
3. Appearance inside SharePoint and Teams (frame, theme, third-party cookie behaviour) has not been checked on your tenant.
