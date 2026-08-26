# What is not built

This page exists in the product itself, in the primary navigation. It is not a disclaimer, it
is a feature. A prototype that tells you where it stops is more trustworthy than one that lets
you discover it by clicking.

1. **Six of twenty eight services are real.** Learner licence, driving licence, renewal,
   duplicate, address change, ownership transfer, fines and choice numbers run end to end. The
   other twenty two are listed, grouped and age filtered, and then say plainly that the flow is
   not built.

2. **The Aadhaar step is a simulation.** Any six digits verify, and the record returned is
   fixed. A real integration needs a licensed eKYC gateway, consent artefacts and an audit
   trail we have no right to touch.

3. **Offices, slots and fees are mock.** The three offices per person, their distances, the
   appointment grid and the fee schedule are plausible but invented. Real fees vary by state
   and by vehicle class.

4. **Eligibility is simplified.** We model age thresholds, the thirty day learner rule and the
   over fifty renewal term. The real rules include state variations, medical categories and
   disqualification history we did not encode.

5. **Nothing is saved.** Reload and every application disappears. No account, no database, no
   payment gateway. The payment step confirms without moving money.

6. **The clerk side does not exist.** We designed the citizen half of eight journeys. The
   officer who approves them still has the interface they have today, which is the honest
   reason a fifteen day promise is a guess.

7. **Hindi is partial.** The chrome, the eight groups, the twenty eight service names and the
   main headings are translated. Inside the flows, some body copy and all mock records stay in
   English.

8. **Accessibility is a floor, not a certification.** Text size, keyboard focus, contrast on
   chrome and two languages. We did not test with a screen reader on a real device, and we do
   not claim a WCAG level.

## What we would build next, in order

1. The remaining twenty two services on the same four step spine. This is data and copy work,
   not new design.
2. The officer side of the same journeys, because a citizen queue is only as short as the clerk
   queue behind it.
3. Offline capture on a low end phone, because most first licences in India are applied for on
   a borrowed handset with an unreliable connection.
4. A real eKYC integration with proper consent artefacts.
5. State level fee and rule variation, which is where a national portal actually gets hard.
