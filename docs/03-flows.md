# Flows, end to end

Six journeys are built. Twenty two services resolve to a stub. Each flow below is written as
the screens a citizen sees, with the decisions and the failure branches.

## 1. Learner licence, seventeen year old

Persona: Aarav Kulkarni, born 12 March 2009, Pune. Holds nothing.

1. **Home.** Reads eight sentences. Date of birth is already in the field. The summary says
   eight of twenty eight services are open today, twenty are shown with their unlock date.
2. **Group 1, I want to drive.** Six services. Learner licence is open. Driving licence,
   renewal, duplicate and the international permit are greyed and read "Opens 12 March 2027"
   or "Needs a driving licence".
3. **Step 1.** Fee two hundred rupees, same day, minimum age sixteen, valid six months.
   Three things needed. Five things no longer asked for.
4. **Step 2.** Consent sentence, one time password, verified record returned. Because he is
   under eighteen, guardian consent appears as a confirmed row rather than a form.
5. **Step 3.** Vehicle class: only the fifty cc two wheeler is selectable. The other four are
   greyed with unlock dates, which is the clearest single moment in the demo. Then three Pune
   offices ranked at 3.2, 14.8 and 98.4 km. Then a day and time.
6. **Step 4.** Itemised: licence fee one hundred and fifty, test fee fifty. Form 1 as one
   sentence and a checkbox. Pay two hundred rupees.
7. **Confirmation.** Application number, office, date, time. Three next steps: take the rules
   test, arrive fifteen minutes early, the licence reaches your phone.

Branches: no consent, the password button stays disabled. Fewer than six digits, verification
stays disabled. No vehicle class, no office or no time, the continue button stays disabled and
the summary panel shows what is missing.

## 2. Driving licence, permanent

Same spine. Step 1 states the thirty day rule. For the seventeen year old the service is
locked with the reason written out rather than a generic refusal. For a holder, step 3 is a
test slot at a track and step 4 itemises licence, test and card.

## 3. Renewal, sixty two year old

Persona: Sushila Deshpande, born 4 July 1964, Nagpur. Holds MH-31 20040012345, expiring
30 September 2026.

1. **My Parivahan** greets her with the expiry and thirty six days remaining, and one action.
2. **Step 1.** Renewal is a records change, not a fresh test.
3. **Step 2.** Same eKYC. Her licence appears as an extra returned row.
4. **Step 3.** The record as a table, the new validity computed as five years because she is
   over fifty, with the reason stated in a notice. Delivery by post or collection.
5. **Step 4.** Application fee and card. No Form 1, because renewal does not require it.
6. **Confirmation.** No appointment. Three next steps ending with the card by post.

This journey exists to prove the age filter cuts both ways: it is not only a gate for the
young, it changes the terms for the old.

## 4. Duplicate licence and address change

The same records variant of step 3, with the heading and the notice changed. Address change
states that the address comes from Aadhaar and there is nothing to upload, which is the whole
point of the service.

## 5. Ownership transfer

1. **Step 2.** The seller confirms with Aadhaar.
2. **Step 3.** Registration lookup returns the vehicle, the owner match, the loan status, the
   insurance date, and two outstanding fines totalling fifteen hundred rupees stated as a
   blocker. The buyer's Aadhaar is entered and a confirmation request is sent. The buyer's
   confirmation appears with a timestamp and an explicit sentence that they accepted the fines.
3. **Step 4.** Transfer fee and card. Confirmation states that liability ends on approval.

This is the only journey with two parties, and it is here to show the spine survives one.

## 6. Traffic fines

No sign in. Step 2 becomes a registration lookup. MH 31 BQ 4417 returns two notices, each with
the offence, the place, the time and the camera reference. Both are selected by default and
can be deselected. Any other number returns an empty state that says a notice from the last
two days may not be uploaded yet, and offers to check another number.

Confirmation states the record is clear, the receipt is stored, and the right to appeal
survives payment for sixty days. That last line matters: citizens routinely believe paying
forfeits the appeal.

## 7. Choice number

Step 3 shows the current series with reserve prices from forty thousand to three lakh. Two of
six are already taken and are struck through rather than hidden, because the old portal only
revealed this after a bid. Step 4 itemises the reserve price and the non refundable
application fee. Confirmation states the seven day hold and what happens if it lapses.

## 8. Stub services

Twenty two services. One screen: the service name, a plain statement that the flow was not
built, the four steps it would use with its real fee and turnaround, and two ways out. No dead
link anywhere in the product.

## Cross journey connections

- The transfer flow names the outstanding fines that the fines flow clears
- The renewal flow is reachable from the My Parivahan expiry warning
- A completed application appears in My Parivahan with its number and status
- The fines receipt appears under My documents
