---
name: marina-management-playbook
description: >-
  Build a free Marina Management module on Semantius. Use for requests to
  build a Marina Management, boat slip, marina reservation or dockage billing
  system, in any wording. Typical entities: Slip Contracts, Boats, Customers,
  Rates, Slips, Invoices, Payments, Charge Codes, Invoice Lines, Payment
  Allocations, Tax Rates, Insurance Policies, Reservations, Docks, Seasons,
  Waitlist Entries, Work Order Lines, Work Orders, Equipment, Maintenance
  Requests, Locations, Recurring Charges, Meter Readings, Meters, Incidents,
  Haul-Outs. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# Marina Management Playbook

Build a Marina Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Slip contracts. Entities: Slip Contracts, Boats, Customers, Rates, Slips.
  Enums: Contract Type.
- Billing and payments. Entities: Invoices, Payments, Charge Codes,
  Customers, Invoice Lines, Payment Allocations, Tax Rates. Enums: Payment
  Method, Payment Terms.
- Insurance policies. Entities: Insurance Policies, Boats.
- Transient reservations. Entities: Reservations, Boats, Customers, Rates,
  Slips.
- Slips. Entities: Boats, Customers, Docks, Slips. Enums: Boat Type, Shore
  Power Type, Slip Type.

**Common:**

- Rates. Entities: Rates, Seasons. Enums: Slip Type.
- Waiting list. Entities: Waitlist Entries, Boats, Customers. Enums: Slip
  Type.
- Service work orders. Entities: Work Order Lines, Work Orders, Boats,
  Customers. Enums: Work Order Type.
- Maintenance requests. Entities: Equipment, Maintenance Requests, Docks,
  Locations. Enums: Maintenance Category.
- Recurring charges. Entities: Recurring Charges, Charge Codes, Invoice
  Lines, Invoices, Slip Contracts.
- Utility metering. Entities: Meter Readings, Meters, Invoice Lines,
  Invoices, Slips. Enums: Utility Type.
- Incidents. Entities: Incidents. Enums: Incident Type.
- Haul-outs. Entities: Haul-Outs, Boats, Equipment.

**Also available:**

- Contract renewals. Entities: Renewal Offers, Slip Contracts.
- Fuel sales. Entities: Fuel Sales. Enums: Fuel Type.
- Dry storage. Entities: Storage Spaces, Slip Contracts. Enums: Storage
  Type.
- Contract templates. Entities: Contract Templates, Slip Contracts. Enums:
  Contract Type.
- Inspections. Entities: Inspection Findings, Inspections, Docks. Enums:
  Inspection Type.
- Outside contractors. Entities: Contractors.
- Service estimates. Entities: Estimate Lines, Estimates, Work Orders.
- Slip assignments. Entities: Slip Assignments, Slip Contracts, Slips.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Access cards. Entities: Access Cards.
- Boat contacts. Entities: Boat Contacts.
- Dock walks. Entities: Boats, Dock Walk Entries, Dock Walks, Docks,
  Slips.
- Parts inventory. Entities: Locations, Parts, Stock Levels, Stock
  Movements.
- Technician time. Entities: Employees, Time Entries, Work Orders.
- Inquiries. Entities: Inquiries, Inquiry Source.
- Multiple marinas. Entities: Docks, Locations, Rates, Slips.
- Launch requests. Entities: Boats, Launch Requests, Storage Spaces.
- Store and fuel sales. Entities: Customers, Parts, Payments, Sale Items,
  Store Sales, Tax Rates.
- Security deposits. Entities: Payments, Security Deposits, Slip
  Contracts.
- Contract installments. Entities: Contract Installments, Invoices, Slip
  Contracts.
- Fuel tanks. Entities: Fuel Deliveries, Fuel Sales, Fuel Tanks, Tank
  Readings, Vendors.
- Preventive maintenance. Entities: Equipment, Maintenance Requests,
  Maintenance Schedules.
- Slip absences. Entities: Slip Absences, Slip Contracts, Slips.
- Purchase orders. Entities: Parts, Purchase Order Lines, Purchase Orders,
  Vendors.
- Service packages. Entities: Job Template Lines, Parts, Service Packages,
  Work Order Lines, Work Orders.
- Credit memos. Entities: Credit Memos, Invoices.
- Engines. Entities: Engines.
- Pump-outs. Entities: Boats, Pump-Outs.
- Stock counts. Entities: Parts, Stock Count Lines, Stock Counts, Stock
  Levels.
- Liens on boats. Entities: Invoices, Lien Cases, Lien Notices.
- Parking permits. Entities: Parking Permits, Vehicles.
- Service requests. Entities: Service Requests.
- Inspection checklists. Entities: Checklist Answers, Checklist Items,
  Inspection Checklists, Inspections.
- Slip quotes. Entities: Slip Quotes.
- Technician scheduling. Entities: Employees, Work Assignments, Work
  Orders.
- Discounts. Entities: Discounts.
- Group reservations. Entities: Group Reservations, Reservations.
- Permits. Entities: Permits.
- Register closeouts. Entities: Locations, Payments, Register Closeouts,
  Store Sales.
- Slip blocks. Entities: Slip Blocks.
- Warranty claims. Entities: Warranty Claims, Work Orders.
- Rule violations. Entities: Rule Violations.
- Boat rentals. Entities: Rental Boats, Rentals.
- Special orders. Entities: Parts, Special Orders.
- Storm plans. Entities: Storm Plans.
- Hazardous waste shipments. Entities: Waste Shipments.
- Boat co-owners. Entities: Boat Owners, Boats, Customers.
- Contractor sign-in. Entities: Contractor Visits, Contractors.
- Rental waivers. Entities: Rentals, Waivers.
- Boat movements. Entities: Boat Movements.
- Liveaboard permits. Entities: Liveaboard Permits.
- Ramp passes. Entities: Ramp Passes.
- Stock transfers. Entities: Locations, Parts, Stock Transfers.
- Slip rental pool. Entities: Rental Pool Payouts, Slip Owners.
- Tool checkouts. Entities: Tool Checkouts, Tools.
- Loyalty program. Entities: Loyalty Memberships, Loyalty Tiers.
- Contractor certificates. Entities: Contractor Certificates, Contractors.
- Corrective actions. Entities: Corrective Actions, Incidents, Inspection
  Findings, Inspections.
- Fuel prices. Entities: Fuel Prices.
- Labor rates. Entities: Labor Rates.
- Slip quote lines. Entities: Slip Quote Lines, Slip Quotes.
- Storage assignments. Entities: Slip Contracts, Storage Assignments,
  Storage Spaces.
- Technicians. Entities: Technicians.
- Work order jobs. Entities: Work Order Jobs, Work Order Lines, Work
  Orders.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Customers, Employees, Locations, Tax Rates, Vendors)
- Boat sales and brokerage (Customers, Tax Rates, Vendors)
- Retail and restaurant sales (Customers, Tax Rates, Vendors)
- Boat rentals and clubs
- Human resources and payroll (Employees, Locations)
- Lodging and campgrounds
- Club membership
- Marketing (Customers)

Similar products: DockMaster, Dockwa, Storable Molo, Harbour Assist, Marina
Master, MarinaOffice, MARINAGO, PacsoftNG.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Card and bank payments (Invoices, Payments): Charge a customer's card or
  bank account through a payment processor and bring the result back.
- Accounting sync (Invoices, Payments): Send invoices and payments to the
  accounting system.
- Scheduled contract billing (Invoices, Slip Contracts): Create the
  invoices for contracts and recurring charges by itself on each billing
  date.
- Electronic contract signing (Slip Contracts): Send a contract to the
  customer to sign online and store the signed copy.
- Online slip booking (Reservations, Slips): Take reservations from a
  public booking page or a boating app, with the free slips shown there.
- Interactive marina map (Boats, Slips): Show docks and slips on a drawn
  map with the boat in each slip, and move boats on it.
- Text messages to boaters (Customers): Send customers text messages
  through a messaging service.
- Customer portal (Customers, Estimates, Invoices, Launch Requests, Slip
  Contracts): Let boat owners outside the system see their contracts and
  invoices, pay, approve estimates and ask for a launch.
- Late fees (Customers, Invoices): Add a late fee or finance charge to
  past-due accounts on a set day.
- Fuel pump connection (Fuel Sales): Take gallons and price from the fuel
  pump controller into the sale.
- Gate system connection (Access Cards): Turn gate cards on and off in the
  gate control system.
- Parts catalog lookup (Parts): Look up part numbers and descriptions in
  the manufacturers' electronic catalog.
- Launch app connection (Boats, Launch Requests): Send boats and storage
  contracts to a dry stack launch app and take launch requests back.
- Remote meter reading (Meter Readings): Take readings from networked
  electric and water meters.
- Vendor parts catalog import (Parts): Load part numbers and prices from
  vendors' catalogs.
- Demand-based prices (Rates, Reservations): Change prices for short stays
  by itself as the marina fills up.
- Camera occupancy checks (Slips): Use cameras at the docks to see which
  slips are occupied.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `marina-management` ("Marina Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Access cards, Boat contacts, Dock walks, Parts inventory, Technician time
   and 50 more. Just ask if you want to see the full list." This is
   information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Rates, Waiting list, Service work
   orders, Maintenance requests, Recurring charges, Utility metering,
   Incidents, Haul-outs), and apply any feature choices already named in the
   request. Also available features (Contract renewals, Fuel sales, Dry
   storage, Contract templates, Inspections, Outside contractors, Service
   estimates, Slip assignments) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Marina Management" with slug `marina-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `marina-management-automations-requirements.md` with the implementation
   notes whose entities are all in the module now, in the folder you work
   in, or hand it to the user as a file when there is none. Leave out every
   note with an entity that was not built. For each one: what has to happen,
   the entities it works with, how the work is done by hand until then, and
   what is to be decided (the tool, the connection, how often). Set nothing
   up and ask nothing. When no note is left, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
