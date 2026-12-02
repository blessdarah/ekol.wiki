# Admin Flows — Admissions and Records

#university-system #product #flows #admin

> **Status:** Draft 1 · 16 Nov 2026 · **Modules:** M05 Admissions · M06 Enrolment & records · M08 Graduation · M19 (clearance) · M27 (applicant requests)
> **Index:** [[Admin Flows]] · **PRD:** [[PRD Wave 1 Student Semester]] (M06) · M05 PRD to write
> **Student side:** [[Student Flows — Onboarding and Records]] · [[Student Flows — Results and Documents]] (graduation) · Applicant flows P01–P09 are designed in Paper; their note is still to write.
> **Paper:** *Admin flows · v1* → Phase 3 (12–14) and Phase 3b (25–28) · *Gaps and backlog* → 29

Here the **Registry** does most of the work, the **Admissions officer** does the casework, the **Dean** decides on admission and offers for the faculty, and the **Vice-Dean student records** approves status changes. HODs see their department's students read-only.

---

## A-12 Admissions cycle and review

**Goal:** Open an intake, collect complete applications, review them fairly and send decisions on time.

**Roles:** Admissions officer (sets up, vets, shortlists) · Dean (decides for the faculty; Vice-Dean can act) · HOD (reviews applicants to their programmes when asked) _(proposed)_.

**Entry points:** *Students → Admissions* · Home *Intake 2027 opens 1 Jul — requirements not set*.

**Gates:** Needs the calendar admission window (A-05), active programmes (A-07) and the form fee set (A-09).

**Approach:** **Campaign → queue → decisions.** A campaign sets programmes, places, requirements, documents and form fee. Applications land in a **review queue** sorted by completeness. Vetting is checklist-based (documents valid, requirements met), and entrance scores are imported in bulk. A **shortlist** ranks applicants by the campaign's rule, and the Dean decides at the cut-off.

```mermaid
flowchart TD
    A(["New campaign"]) --> B["Programmes, places,<br/>requirements, documents, fee"]
    B --> C["Open (inside admission window)"]
    C --> D["Applications arrive<br/>(P-flows)"]
    D --> E["Review queue: complete ·<br/>missing docs · paid / unpaid"]
    E --> F["Vet: checklist per application<br/>→ A-25 record"]
    F --> G["Import entrance scores"]
    G --> H["Shortlist by rule<br/>places vs ranked list"]
    H --> I["Dean decides cut-off<br/>(acting Vice-Dean shown)"]
    I --> J["Decision letters + waitlist<br/>→ A-27 offers"]
```

**Edge cases:** Lecturer opens an admissions link → permission state (Paper *C · A lecturer opens an admissions link*: *Applicant files hold personal data, so only Admissions, Deans and the Registry can open them*). Places changed after shortlisting → the shortlist recomputes and the Dean sees the difference.

**Screens to design:** Campaign setup · Review queue · Shortlist with cut-off line · Dean decision · Decision letters.

**Rules:** US-M05-* · open question on merit-list approval (see index)

---

## A-25 Application record

**Goal:** One page per application holding everything needed to decide, so nobody re-asks the applicant.

**Roles:** Admissions officer. The Dean and Registry view it.

**Approach:** **Record page** (the pattern set by A-14) with tabs *Overview · Documents · Payments · Messages · History*. Each document is **verified or rejected with a reason**, and a rejected document asks the applicant for a clearer copy with a deadline.

```mermaid
flowchart LR
    A(["Application"]) --> B["Overview: programme choices,<br/>status, scores"]
    A --> C["Documents: verify / reject<br/>+ reason + deadline"]
    A --> D["Payments: form fee status"]
    A --> E["Messages with applicant"]
    A --> F["History: every action, who"]
    C -- "Rejected" --> G["Applicant notified<br/>re-upload by date"]
```

**Screens to design:** Application record (tabs) · Document viewer with verify/reject · Request clearer copy.

---

## A-26 Applicant requests and corrections

**Goal:** Answer applicants' problems (wrong name, payment not showing, document trouble) in one threaded inbox.

**Roles:** Admissions officer (first line) · Registrar (approves identity corrections). This flow is the template for A-36 helpdesk.

```mermaid
flowchart TD
    A(["Request from applicant"]) --> B{"Type"}
    B -- "Name / detail correction" --> C["Compare with ID document"]
    C --> D["Registrar approves → record updated"]
    B -- "Payment not showing" --> E["Check provider ref → A-10"]
    B -- "Document problem" --> F["Reply / ask for more info"]
    D & E & F --> G["Resolve with a record note<br/>applicant notified"]
```

**States:** `open → waiting on applicant → resolved` (reopened if the applicant replies within 7 days _(proposed)_).

---

## A-27 Offers and acceptance

**Goal:** Fill every place: track who accepted and paid, release lapsed places, offer them to the waitlist on a clock.

**Roles:** Admissions officer · Dean (approves waitlist offers beyond places) _(proposed)_.

**Approach:** A board per programme: *offered · accepted · paid · declined · lapsed*. When an offer lapses (deadline, e.g. 18 Sep), the place goes to the next on the waitlist with a **72-hour clock** (Paper card 27).

```mermaid
sequenceDiagram
    autonumber
    participant OF as Offers (M05)
    actor A as Applicant
    actor W as Next on waitlist
    actor AO as Admissions officer
    OF-->>A: Offer: BSc CS · accept and pay by 18 Sep
    alt accepts and pays
        A->>OF: Accept + acceptance fee
        OF->>OF: Place filled → A-28 matriculation
    else lapses at 18 Sep
        OF->>OF: Release place
        OF-->>AO: "1 place free in BSc CS"
        OF-->>W: Waitlist offer · 72 h to accept
    end
```

**Screens to design:** Offers board per programme · Waitlist with clock · Place counter.

---

## A-28 Matriculation desk

**Goal:** Turn accepted applicants into students at the Registry desk: check originals, take a photo, issue a matricule.

**Roles:** Registry officer (*Mrs. Ayuk Bessem Clara* in Paper — role to add) · Registrar (approves late cases and name mismatches).

**Approach:** **Slots + QR check-in.** Students book a desk slot and show a QR. The officer works a checklist (originals vs uploads, photo, medical check *done*), then sends the student to batch matriculation (A-13). A **name mismatch** pauses the case and sends it to the Registrar.

```mermaid
flowchart TD
    A(["Student arrives · scan QR"]) --> B["Checklist: originals = uploads?<br/>photo · acceptance fee paid"]
    B --> C{"Medical check done?<br/>(yes / no flag from clinic)"}
    C -- "No" --> D["Send to clinic first"]
    C -- "Yes" --> E{"Name matches ID?"}
    E -- "No" --> F["Pause → Registrar decides"]
    E -- "Yes" --> G["Ready for matriculation → A-13"]
```

**Conflict to fix (backlog board):** P08 and A-28 currently let the Registry officer view the medical certificate. That breaks BR-ACCESS-005. **Fix:** the clinic records *medical check done*, and the desk sees only that flag.

**Screens to design:** Desk queue by slot · Check-in checklist · Name mismatch pause · Late approvals.

**Rules:** BR-ACCESS-005 · BR-LIFE-001

---

## A-13 Admit, matriculate and migrate

**Goal:** Issue matricules in batches, create the first invoice, and bring existing students over from the old system.

**Roles:** Registrar.

**Approach:** **Batch matriculation** from the *ready* list (A-28): matricules are generated by the format from A-01 (BR-FND-007), and each student gets an account and first invoice (A-09). **Migration** is a bulk import with row-level error review. Nothing is created until the whole batch passes or the Registrar skips the failing rows.

```mermaid
flowchart TD
    A(["Ready list: 1,204"]) --> B["Preview matricules<br/>HU27-CS-0001 …"]
    B --> C["Matriculate batch"]
    C --> D["Student accounts + invoices<br/>welcome SMS (no amounts, BR-ACCESS-007)"]
    E(["Migrate current students"]) --> F["Upload file"] --> G["Row check: 9,880 ok · 41 errors"]
    G --> H["Fix / skip"] --> I["Import → records with<br/>curriculum version + standing"]
```

**Edge cases:** Same person already has a matricule (re-admission) → reuse it, never reissue (BR-LIFE-001).

**Rules:** BR-FND-007 · BR-LIFE-001 · US-M06-01

> [!note] API built · 24 Nov 2026
> Until A-28 and M05 exist, the registrar fills the ready list by hand or from a CSV/XLSX. Preview, batch matriculation (safe to retry, keeps reserved matricules), re-admission under the same matricule, and migration with a dry run and row errors all work in the API. Welcome emails go through Keycloak; no SMS yet. **Not connected:** the first invoice (fees don't listen to `StudentEnrolled` yet). Details in [[LLD M06 Student Records]] § 10.

---

## A-14 Student records and status changes

**Goal:** Keep each student's record right and change their status (suspension, deferral, withdrawal, transfer) only with a reason and approval.

**Roles:** Faculty officer (reviews documents; enters requests) · Vice-Dean student records (approves status changes for the faculty, US-M06-06) · Registrar (records, transfers between programmes, US-M06-07) · Director of Student Affairs (discipline-led suspensions) · HOD (views the department's students).

**Entry points:** *Students → Records* · student request (S-flows) · Inbox.

**Approach:** The **records table** (approved data table: tabs *Active · On hold · Graduated*, filters, bulk bar) and **student page** set the pattern for every record page. A status change is a **request with reason and evidence** that goes through the chain. Holds show what lifts them.

```mermaid
flowchart TD
    A(["Student page"]) --> B["Change status"]
    B --> C["Type: deferral · suspension ·<br/>withdrawal · transfer"]
    C --> D["Reason + evidence + from date"]
    D --> E["Vice-Dean student records<br/>(faculty scope)"]
    E -- "Return" --> D
    E -- "Approve" --> F{"Transfer between<br/>programmes?"}
    F -- "Yes" --> G["Registrar: new programme +<br/>curriculum version"]
    F -- "No" --> H["Registrar records"]
    G & H --> I["Status changed · registration,<br/>fees, access updated"]
```

**Edge cases:** Student suspended mid-semester → registrations frozen, marks already entered stay. Document rejected by the faculty officer → the student is asked to re-upload (S-flows).

**Screens to design:** Records table · Student page · Status change drawer · Approval in Inbox · Holds panel.

**Rules:** US-M06-04 to 07 · BR-FND-009

> [!note] API built · 24 Nov 2026
> The chain works as drawn: faculty officer, registrar or Director of Student Affairs enters a request (defer, withdraw, return, suspend, reinstate, exclude, transfer); the Vice-Dean student records of the faculty approves, returns or refuses; the registrar records it and the student changes. Nobody decides their own request. Document review and record corrections (registrar approves; never the requester) are built too. **Not yet:** registrations and fees reacting to the status change, and credits carried over on a transfer. Details in [[LLD M06 Student Records]] § 10.

---

## A-29 Graduation and clearance · *backlog*

**Goal:** Work out who can graduate, collect clearances from every office, and produce the graduation list and certificates.

**Roles:** Registrar (list, certificates) · Dean (faculty sign-off) · Librarian, Bursar, hall warden, HOD (clear their part) · Student (S-11 side).

```mermaid
flowchart TD
    A(["Degree audit: final-year cohort"]) --> B{"Credits complete?<br/>results published?"}
    B -- "No" --> C["What's left to pass"]
    B -- "Yes" --> D["Clearance requests to<br/>library · bursary · hall · dept"]
    D --> E{"All cleared?<br/>(BR-CAMPUS-001)"}
    E -- "No" --> F["Blocked: which office, why"]
    E -- "Yes" --> G["Dean signs faculty list"]
    G --> H["Registrar signs graduation list"]
    H --> I["Ceremony · certificates with QR<br/>(BR-LIFE-006)"]
```

**Screens to design:** Degree audit · Clearance board by office · Graduation list sign-off · Certificate batch.

**Rules:** BR-CAMPUS-001 · BR-LIFE-006

---

## Open questions

- [ ] Who approves merit-list publication: the Registrar, the Dean, or a committee? (Shared with the index.)
- [ ] Is a waitlist offer beyond the campaign's places a Dean decision?
- [ ] Should HODs see applicants to their programmes, or only students after matriculation?
- [ ] Does the Director of Student Affairs approve discipline suspensions, or only propose them to the Vice-Dean student records?

