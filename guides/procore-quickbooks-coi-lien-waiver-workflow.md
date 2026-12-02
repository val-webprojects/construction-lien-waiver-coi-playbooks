# Procore & QuickBooks Online COI + Lien Waiver Workflow (Zero-Spreadsheet Blueprint)

> **Quick Tools by [SubLien](https://sublien.com):**
> - **[Free AI ACORD 25 COI Checker](https://sublien.com/free-coi-check)** — Check subcontractor COIs against your policy minimums in 30 seconds.
> - **[Free 50-State Statutory Lien Waiver Generator](https://sublien.com/free-lien-waiver-generator)** — Generate state-specific statutory lien waiver PDFs.

---

## The Gap Between Procore, QuickBooks Online, and Draw Day

Most commercial general contractors running **$5M–$150M/yr** run into the exact same compliance gap:

- **QuickBooks Online (QBO)** handles bills, checks, and 1099s—but has **zero native COI expiration tracking**, **zero AI ACORD 25 checking**, and **zero statutory lien waiver e-signing**.
- **Procore** handles project management, commitments, and invoices—but **Procore Pay / Levelset** adds heavy enterprise fees, forces payment lock-in, or requires subcontractors to register and log into yet another portal.
- **Result:** The Controller or Project Accountant falls back on a master Excel tracker, Outlook folders, and DocuSign envelopes—manually chasing 30–150 subs every month before cutting checks.

---

## The 5-Step Zero-Spreadsheet Draw-Day Workflow

Whether your GC runs **Procore + QBO**, **QBO standalone**, or **Sage / Viewpoint / CSV**, structure compliance around a single **Vendor Compliance Gate** before AP release:

### Step 1: Sync Vendors & Bills Automatically (No Double Entry)
- Pull active subcontractors and projects directly from **QuickBooks Online** or **Procore** (or import a vendor CSV if running Sage 100/300, Foundation, or Vista).
- Map each subcontractor once to their required insurance profile (e.g., Standard Trade `$1M/$2M`, High-Risk MEP/Roofing `$2M/$5M`, Material Supplier COI-exempt).

### Step 2: Enforce Day-0 Onboarding Before Mobilization
- The moment a subcontract is awarded, trigger a **single zero-login magic link** requesting:
  1. Current **ACORD 25 COI** + Additional Insured / Waiver of Subrogation endorsements
  2. Signed **W-9**
- **AI COI Verification** parses the uploaded ACORD 25 immediately against your contract minimums and flags missing limits, expired dates, or missing endorsements so AP/PM approves in seconds instead of squinting at 4-page PDFs.

### Step 3: Auto-Draft Monthly Lien Waivers Straight From Bills
- When monthly subcontractor bills or pay applications hit QBO/Procore:
  - Auto-select the **exact state statutory form** based on the project's state (TX §53.284, CA Civ. Code §§8132–8138, FL Ch. 713, etc.).
  - Pre-fill GC name, Subcontractor name, Project name/address, Through Date, and Payment Amount.
  - Send **Conditional Progress** waivers in one batch via plain email link (**zero sub portal password required**).

### Step 4: Automated Escalation Before Anyone Picks Up the Phone
- **Day 0:** Initial email magic link to sub AP contact (and insurance broker for COIs).
- **Day 3:** Automated polite reminder.
- **Day 6:** Automated escalation copying the sub's PM/owner and flagging your internal **Ready-to-Pay Dashboard**.
- **30 / 14 / 7 Days Pre-Expiration:** Automated COI renewal requests sent directly to the subcontractor and their insurance broker.

### Step 5: 1-Click "Ready-to-Pay" Gate Before AP Check Runs
Before printing checks or releasing ACH batches, the Controller opens one view showing every sub on the draw:

| Subcontractor | Bill Amount | COI Status | W-9 | Conditional Waiver | Prior Unconditional | AP Action |
|---|---|---|---|---|---|---|
| Apex Concrete LLC | `$48,500` | Compliant (Exp `09/2027`) | On File | Signed (`PAdES`) | Signed | **RELEASE PAYMENT** |
| Metro Electric | `$62,100` | **EXPIRED (`11/30`)** | On File | Signed | Signed | **HOLD — CHASE BROKER** |
| Summit Drywall | `$19,400` | Compliant | **Missing** | **Pending** | Signed | **HOLD — RESEND LINK** |

No digging through 40 Outlook threads. No paying an uninsured sub by accident.

---

## Next Steps

- **Test AI COI checking on your own sub's ACORD 25 (free):** [https://sublien.com/free-coi-check](https://sublien.com/free-coi-check)
- **Generate 50-state statutory lien waiver PDFs (free):** [https://sublien.com/free-lien-waiver-generator](https://sublien.com/free-lien-waiver-generator)
- **Connect Procore or QuickBooks Online in minutes:** [SubLien](https://sublien.com) starts at **$199/mo** (up to 25 active vendors, unlimited waivers/e-signs/COIs/W-9s, free white-glove onboarding), or delegate the entire compliance desk to **SubLien Concierge** starting at **$1,250/mo** (scaled by active vendor count).
