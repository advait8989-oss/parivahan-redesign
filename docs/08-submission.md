# Submission pack

Deadline: Friday 28 August 2026, 8:00 PM IST. No grace period. Target submit Thursday evening.

## Project summary, 243 words

The Parivahan portal has two hundred services and one problem repeated two hundred times. It
is organised by the department that runs a service rather than the thing a citizen came to do,
and it asks for information it already holds.

We applied for a learner licence and counted ten screens. Six of them asked for something the
government had already verified. Our version is four screens, and the redesign is mostly
subtraction.

The insight is that every service on the portal is the same four steps: say what you need,
prove who you are, choose where and when, review and pay. We built that spine once and pointed
eight services at it, from a first learner licence to a traffic fine to an ownership transfer.

Four changes carry the work. Services are grouped into eight sentences a citizen would actually
say, replacing the split between Sarathi and Vahan. One date of birth reshapes the catalogue,
and ineligible services stay visible with the date they unlock rather than failing at a
counter. The Aadhaar record is carried further, so offices are ranked by distance from your
verified address and three document uploads disappear. And the appointment is booked before any
money is asked for, which is the change citizens ask for most.

Everything is mock data and every screen says so. What is not built has its own page in the
main navigation, because a prototype that tells you where it stops is worth more than one that
does not.

## Video script, 108 seconds

**0:00 to 0:08, the claim.**
"Applying for a learner licence on Parivahan today takes ten screens. Six of them ask for
something the government already knows. Here it is in four."

**0:08 to 0:20, the catalogue.**
Home page. "Eight sentences instead of two departments. And this is Aarav, he is seventeen."
Change the date of birth. Twenty services grey out with the dates they unlock. "Nothing is
hidden. It tells you when you can come back."

**0:20 to 0:34, verification.**
"One consent line that names every field it reads." Password, verified record. "Name, date of
birth, address, photograph. Nothing typed. And three uploads, identity, address and age, are
gone, because that record already proves all three."

**0:34 to 0:48, the moment.**
Vehicle class list. "He is seventeen, so a fifty cc scooter is open and a car opens on the
twelfth of March next year. The old portal would have taken his fee and refused him at the
counter."

**0:48 to 1:00, slot then pay.**
Offices ranked by distance. "No state selector, because his address is already verified."
Day, time. "And only now, the money. Two hundred rupees, itemised."

**1:00 to 1:10, proof it generalises.**
Cut to Sushila, sixty two, renewal. Five year validity notice. Cut to the fines lookup, two
notices with camera references. "Same four steps. Different service."

**1:10 to 1:30, how it was built.**
"The catalogue is one JSON file. Twenty eight services with a group, a minimum age, a
prerequisite and a fee. Adding a service is a row of data, not a new page. The step three
variant is chosen by one field."

**1:30 to 1:45, the component and the honesty.**
"The eligibility engine was written with Codex from the rule table, then hand corrected for
the over fifty renewal term. Everything is mock, and what we did not build has its own page in
the navigation."

**1:45 to 1:48, close.**
"Four screens. Nothing typed twice."

## Submission checklist

- [ ] Live public link, opened in a private window and on a phone
- [ ] Mock login credentials stated in the summary if a reviewer needs them
- [ ] Video under 2:00, first minute demo as a citizen, second minute how and why
- [ ] Summary under 250 words
- [ ] Both teammates registered, each submitting the other's registered email
- [ ] Codex used on a meaningful component, and the video says which
- [ ] All data mock, banner on every screen, no live system touched
- [ ] Limitations page live and linked from the primary navigation
- [ ] Submitted before Friday 8:00 PM IST
