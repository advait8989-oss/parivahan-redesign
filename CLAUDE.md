# Parivahan redesign, build instructions

You are building the production version of a prototype that already exists in this repository.
Read this file first, then \`docs/02-product-spec.md\`, then open \`Parivahan.dc.html\` in a browser
and click through it. The prototype is the specification. Where this document and the prototype
disagree, the prototype wins.

## What this is

A redesign of the Government of India road transport services portal, submitted to the
Build What Moves India competition. It is not affiliated with the Ministry of Road Transport
and Highways. Every screen must carry the concept banner and every record must be mock.

## The one idea

Every service on the real portal, all two hundred of them, is one of four steps:

1. Say what you need
2. Prove who you are
3. Choose where and when
4. Review and pay

Build that spine once as a state machine and point every service at it. Do not build
per service page flows. A new service is a row in \`data/services.json\`, not a new folder.

## Stack

- Vite, React 18, TypeScript, React Router
- No component library. The design system is a single stylesheet, \`assets/classical.css\`
- State: one \`FlowProvider\` context per application, plus a \`SessionProvider\` for
  language, persona, text size and submitted applications
- Mock data loaded from \`data/*.json\` at build time. No backend
- Deploy target: any static host. The link must open without a login

## Repository layout to create

    src/
      main.tsx
      App.tsx                    router
      session/                   language, persona, text size, submitted applications
      flow/
        FlowMachine.ts           the four step spine, one reducer
        steps/Step1Service.tsx
        steps/Step2Verify.tsx    Aadhaar eKYC simulation
        steps/Step2Lookup.tsx    the challan variant of step 2
        steps/Step3Slot.tsx      vehicle class, office ranking, appointment grid
        steps/Step3Records.tsx   renewal, duplicate, address change
        steps/Step3Transfer.tsx  ownership transfer
        steps/Step3Fines.tsx     select fines
        steps/Step3Number.tsx    choice number grid
        steps/Step4Review.tsx    itemised fee, Form 1, payment, confirmation
      catalogue/                 home, group page, search, age filter
      account/                   My Parivahan: applications, documents, vehicles
      pages/                     limitations, how this was built, service stub
      lib/eligibility.ts         age and prerequisite rules
      lib/format.ts              rupees, dates, tabular figures
      i18n/                      en.json, hi.json
    data/                        copy the JSON files in this repository as is

## Rules that are not negotiable

1. **Nothing typed that the system already knows.** After the Aadhaar step, name, date of
   birth, gender, address, photograph and mobile are read only. No identity, address or age
   upload exists anywhere in the product.
2. **The slot is held before payment.** Step 3 always completes before step 4. The review
   screen states that the slot is held for thirty minutes if payment fails.
3. **Ineligible services stay visible.** Never hide a service. Grey it, keep it readable, and
   print the date it unlocks, computed from the date of birth.
4. **One date of birth reshapes the catalogue.** It lives in session state, is seeded from the
   persona, is editable on the home page, and drives every eligibility check.
5. **Offices are ranked by distance** from the permanent address in the Aadhaar record. There
   is no state selector anywhere in the product.
6. **Every unbuilt service resolves to a stub page** that says so plainly and names the four
   steps it would use. No dead links, no spinners that never end.
7. **The concept banner is on every screen**, above the header, in both languages.
8. **Text size and language controls** live in the top utility strip and persist in session state.

## Design system

Classical, in \`assets/classical.css\`. Take every colour, font, space, radius and shadow from
its variables. Cormorant Garamond headings, Lora body, one gold accent used as stroke and
never as a fill. Cards and buttons are outlined. Hairline rules carry the structure.
Numbers are tabular wherever they stand as figures. Devanagari uses Tiro Devanagari Hindi.
Do not add a second accent colour, do not fill anything with gold, do not introduce a sans serif.

## Accessibility floor

- Text size control at 0.9x, 1.0x and up to 1.3x, applied to the whole document
- Every interactive element reachable by keyboard, focus ring is the accent 2px outline
- Body copy at 16px or larger, form labels never below 12px
- Contrast: gold on the light ground is for chrome and large text only, never body copy
- Both languages present in the same build, switchable without a reload

## Acceptance criteria

A build is done when a reviewer can, without instruction:

- Land on the home page, read eight sentences, and find the learner licence in one click
- Change the date of birth and watch twenty services grey out with unlock dates
- Complete the learner licence as the seventeen year old, ending on a confirmation with an
  application number, an office, a date and a time
- Complete the renewal as the sixty two year old and see the five year validity notice
- Look up MH 31 BQ 4417, see two fines with the camera reference, pay them together
- Open a stub service and understand immediately that it was not built
- Read the limitations page and find nothing in it surprising
- Switch to Hindi and still navigate the whole catalogue
- Do all of the above on a phone

## What not to do

- Do not add a chatbot, an AI assistant, a dashboard of statistics, or a landing page carousel
- Do not add illustrations or icon sets beyond Lucide
- Do not invent new services. Twenty eight is the catalogue
- Do not soften the limitations page
