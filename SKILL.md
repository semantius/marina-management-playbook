---
name: marina-management-playbook
description: >-
  Build a free Marina Management module on Semantius. Use for requests to
  build a Marina Management, boat slip, marina reservation or dockage billing
  system, in any wording. Typical entities: Boat, Customer, Slip, Dock,
  Location, Slip Contract, Invoice, Invoice Line, Payment, Charge Item,
  Season, Slip Rate, Reservation, Recurring Charge, Boat Insurance Policy, Tax
  Rate, Payment Allocation, Contract Template, Credit Memo, Work Order, Work
  Order Job, Waitlist Entry, Renewal Offer. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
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

- Customers and boats. Entities: Boat, Customer. Enums: Boat Type.
- Docks and slips. Entities: Slip, Dock, Location. Enums: Slip Type.
- Slip contracts. Entities: Slip Contract, Boat, Customer, Slip. Enums:
  Contract Type.
- Invoices and payments. Entities: Invoice, Invoice Line, Payment, Charge
  Item, Customer. Enums: Payment Method.
- Rates by season and boat length. Entities: Season, Slip Rate. Enums: Slip
  Type.
- Short-stay reservations. Entities: Reservation, Boat, Customer, Slip.
- Recurring charges. Entities: Recurring Charge, Charge Item, Invoice,
  Invoice Line, Slip Contract.

**Common:**

- Boat insurance records. Entities: Boat Insurance Policy, Boat.
- Sales tax rates. Entities: Charge Item, Invoice, Invoice Line, Tax Rate.
- One payment for several invoices. Entities: Invoice, Payment, Payment
  Allocation.
- Contract templates. Entities: Contract Template, Slip Contract. Enums:
  Contract Type.
- Credits and refunds. Entities: Credit Memo, Invoice.
- Boat service work orders. Entities: Work Order, Boat, Customer, Work Order
  Job.
- Slip waitlist. Entities: Waitlist Entry, Customer, Slip. Enums: Slip Type.
- Contract renewals. Entities: Renewal Offer, Slip Contract.

**Also available:**

- Fuel dock sales. Entities: Fuel Sale. Enums: Fuel Type, Payment Method.
- Haul-outs and lift schedule. Entities: Boat Lift, Haul-Out, Boat.
- Metered power and water. Entities: Meter Reading, Utility Meter, Charge
  Item, Invoice, Invoice Line, Slip.
- Parts and store stock. Entities: Product, Stock Level, Location, Stock
  Movement.
- Slip changes during a contract. Entities: Slip Assignment, Boat, Slip,
  Slip Contract.
- Service estimates. Entities: Service Estimate, Service Estimate Line,
  Boat, Customer, Work Order.
- Technician hours. Entities: Labor Entry, Employee, Work Order, Work Order
  Job.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Parts used on service work. Entities: Product, Work Order, Work Order
  Line.
- Slips held out of use. Entities: Slip, Slip Block.
- Ship store sales. Entities: Customer, Payment, Product, Sale, Sale Line.
- Contract payment plans. Entities: Contract Installment, Invoice, Invoice
  Line, Slip Contract.
- Boat engines and trailers. Entities: Boat Engine, Boat Trailer.
- Cash register closeout. Entities: Payment, Register Shift, Sale.
- Dock walks. Entities: Boat, Dock, Dock Walk, Slip, Slip Check.
- Purchase orders. Entities: Product, Purchase Order, Purchase Order Line,
  Supplier.
- Co-owners and boat contacts. Entities: Boat, Boat Contact, Customer.
- Gate cards and keys. Entities: Access Credential, Customer.
- Dock and equipment repairs. Entities: Facility Asset, Location,
  Maintenance Request.
- Security deposits. Entities: Security Deposit, Slip Contract.
- Launch requests for stored boats. Entities: Boat, Launch Request, Slip.
- Standard service jobs. Entities: Service Job Template, Service Job
  Template Line, Work Order.
- Slip inquiries. Entities: Slip Inquiry.
- Outside contractors. Entities: Contractor.
- Boater service requests. Entities: Customer, Service Request.
- Lockers and dock boxes. Entities: Storage Unit, Storage Unit Rental.
- Renting out slips while holders are away. Entities: Reservation, Slip,
  Slip Absence, Slip Contract.
- Signed waivers and marina rules. Entities: Signed Waiver.
- Stock counts. Entities: Location, Product, Stock Count, Stock Count
  Line, Stock Level.
- Technician schedule. Entities: Employee, Technician Assignment, Work
  Order.
- Boat rentals. Entities: Customer, Rental Boat, Rental Booking.
- Slip quotes. Entities: Slip Quote.
- Incident records. Entities: Incident.
- Unpaid accounts and boat liens. Entities: Boat, Customer, Invoice, Lien
  Case, Lien Notice, Payment.
- Boat departures and returns. Entities: Boat Movement.
- Club memberships. Entities: Membership, Membership Plan.
- Contractor insurance certificates. Entities: Contractor, Contractor
  Insurance Certificate.
- Dock and equipment safety inspections. Entities: Dock, Facility Asset,
  Safety Inspection.
- Fuel tanks and deliveries. Entities: Fuel Delivery, Fuel Sale, Fuel
  Tank, Tank Reading.
- Group reservations. Entities: Customer, Group Reservation, Reservation.
- Planned maintenance. Entities: Facility Asset, Maintenance Plan,
  Maintenance Request.
- Pump-outs. Entities: Boat, Pump-Out.
- Parking permits. Entities: Customer, Parking Permit.
- Warranty claims. Entities: Warranty Claim, Work Order.
- Contractor visits. Entities: Boat, Contractor, Contractor Visit.
- Environmental inspections. Entities: Corrective Action, Environmental
  Inspection, Fuel Tank, Location, Marina Permit.
- Hazardous waste shipments. Entities: Waste Shipment.
- Privately owned slips. Entities: Slip Owner Payout, Slip Ownership.
- Shop tool checkout. Entities: Employee, Shop Tool, Tool Checkout.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Customer, Employee, Location, Product, Supplier, Tax Rate)
- Retail point of sale (Customer, Location, Product, Supplier, Tax Rate)
- Boat sales and brokerage (Customer, Employee, Product, Tax Rate)
- Boat rental and boat club (Customer)
- Staff scheduling and payroll (Employee, Location)
- Commercial property leasing
- Yacht club membership
- Lodging and food service
- Purchasing (Location, Product, Supplier)
- Marketing and customer relationship management

Similar products: DockMaster, Dockwa, Harbour Assist, MarinaOffice, Storable
Molo, Marina Master, PacsoftNG.

**Notes (modeling facts the build applies):**

- Slip Contract records the signed copy and the signer's consent to sign
  electronically (electronic signature law).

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
   Parts used on service work, Slips held out of use, Ship store sales,
   Contract payment plans, Boat engines and trailers and 36 more. Just ask
   if you want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Boat insurance records, Sales tax
   rates, One payment for several invoices, Contract templates, Credits and
   refunds, Boat service work orders, Slip waitlist, Contract renewals), and
   apply any feature choices already named in the request. Also available
   features (Fuel dock sales, Haul-outs and lift schedule, Metered power and
   water, Parts and store stock, Slip changes during a contract, Service
   estimates, Technician hours) are included only when the request or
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
