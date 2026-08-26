# Product specification

## The spine

Every service is one instance of the same four step machine.

| Step | Question it answers | Variants |
| --- | --- | --- |
| 1. Service | What is this, what will it cost, what do I need | One, shared by all services |
| 2. Identity | Who are you | Aadhaar eKYC, or a public lookup for fines |
| 3. Particulars | Where, when, or what exactly is changing | Five: appointment, records, transfer, fines, number |
| 4. Review and pay | Is this right, and what happens next | One, with per service line items |

Step 3 is the only step that varies, and it varies in five known ways. That is the whole
architecture.

## Screen contracts

### Step 1, Service

Always shows: what the service is in two sentences, what you need before you start as three
numbered items, what is no longer asked for, and a summary panel with fee, time to decision,
minimum age and validity. One primary action.

Never shows: a state selector, a form number as a heading, a document checklist longer than
three items.

### Step 2, Identity

Aadhaar number is displayed masked and read only. One consent sentence stating exactly which
fields are read and for what purpose. One time password, then the returned record shown as a
table, followed by an explicit statement of the three uploads that are now unnecessary.

The fines journey replaces this step with a registration number lookup and no sign in at all,
because paying a fine should not require an account.

### Step 3, Particulars

- **Appointment** (learner licence, driving licence): vehicle class filtered by age, then
  offices ranked by distance from the permanent address, then a day and time grid. Free slot
  counts are visible per day. A running summary panel shows the choices and the fee that will
  be payable later.
- **Records** (renewal, duplicate, address change): the current record shown as a table, the
  new validity computed and explained, and a delivery choice. No appointment, because none is
  needed.
- **Transfer** (ownership): registration lookup, loan status, outstanding fines stated plainly
  as a blocker, then the buyer confirms on their own Aadhaar linked phone.
- **Fines**: every notice against the number with its camera reference, selectable, with a
  running total.
- **Number**: the current series with reserve prices, taken numbers struck through rather than
  hidden.

### Step 4, Review and pay

Everything already collected, as a table, read only. Form 1 reduced to one sentence and a
checkbox where the law requires it, and absent where it does not. An itemised fee panel where
each line names what it buys. Payment method as three options. The primary action states the
amount.

After payment: an application number, a table of what was submitted, and three numbered
statements of what happens next, each with a real date or a real place.

## Eligibility rules encoded

- Learner licence, fifty cc two wheeler without gear: sixteen years
- Learner licence, motorcycle or light motor vehicle: eighteen years
- Transport vehicle: twenty years
- Permanent driving licence: a learner licence held thirty days, and within one hundred and
  eighty days of issue
- Renewal, duplicate, address change, transfer, choice number: a licence or a vehicle on record
- Renewal term: ten years, or five years if the applicant is over fifty
- Guardian consent is required and is confirmed through Aadhaar where the applicant is under
  eighteen

Every locked service prints the exact date it unlocks, computed from the date of birth. A
locked service is never hidden.

## Session model

| Field | Seeded from | Editable | Drives |
| --- | --- | --- | --- |
| language | browser, default English | top strip | all chrome and catalogue copy |
| textScale | 1.0 | top strip | document zoom |
| persona | demo strip | demo strip | the whole mock record |
| dateOfBirth | persona | home page | every eligibility check |
| applications | empty | on payment | My Parivahan |

Nothing persists across a reload, and the limitations page says so.

## States every screen must have

Loading, empty, blocked, error and success. Specifically:

- Empty: no applications, no documents, no vehicle, no fines against a number
- Blocked: age not reached, prerequisite missing, outstanding fines on a transfer
- Error: wrong one time password, registration number not found, payment failed with the slot
  still held
- Success: an application number, a place, a date, and the next action
