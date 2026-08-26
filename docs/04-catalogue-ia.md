# Information architecture

## The eight groups

Each group is a sentence a citizen would say out loud. The Hindi is the primary label for
Hindi users, not a translation appended to English.

| # | Group | Hindi | Covers |
| --- | --- | --- | --- |
| 01 | I want to drive | मुझे गाड़ी चलानी है | Learner, permanent, added class, renewal, duplicate, international permit |
| 02 | I bought or sold a vehicle | मैंने वाहन खरीदा या बेचा है | Transfer, first registration, no objection certificate, loan closure |
| 03 | I need to pay something | मुझे भुगतान करना है | Fines, road tax, pending application fees |
| 04 | I lost a document | मेरा दस्तावेज़ खो गया है | Duplicate licence, duplicate registration, certified extract |
| 05 | My details changed | मेरी जानकारी बदल गई है | Address, name, mobile |
| 06 | I drive for work | मैं काम के लिए गाड़ी चलाता हूँ | Permits, fitness, transport endorsement, badge |
| 07 | I want a particular number | मुझे कोई खास नंबर चाहिए | Choice number, number retention |
| 08 | Something is wrong | कुछ गड़बड़ है | Record correction, appeal, complaint |

Group 8 is the one most portals omit. It is where trust is won: a citizen who believes a
mistake can be corrected will use the system rather than an agent.

## Why eight and not five

Five groups would each hold six services and force a second decision on the group page. Eight
groups hold two to six each, which is one screen without scrolling. We tested the wording by
reading each sentence aloud and asking whether a person would say it. "I need to pay
something" survived. "Financial services" did not.

## The catalogue as data

Twenty eight services in \`data/services.json\`. Each carries:

    id, group, kind, name.en, name.hi, desc.en, desc.hi,
    minAge, prerequisite, fee, turnaround, built

\`kind\` selects the step 3 variant. \`built\` decides whether the service opens a flow or a
stub. \`minAge\` and \`prerequisite\` drive the filter. Search reads the same file, in both
languages, so a Hindi query finds an English service name and the reverse.

Adding a service to this product is one row of JSON. That is the deliverable, not the pages.

## Navigation

    Utility strip     concept notice, text size, language
    Header            wordmark, My Parivahan, apply
    Department nav    all services, track an application, my documents,
                      what is not built, how this was built
    Demo strip        persona switch
    Breadcrumb        home > group > service

Five nav items, two of which are the honest ones. Putting "what is not built" in the primary
navigation is a deliberate trust move, not a disclaimer we hid in a footer.

## My Parivahan

Three sections and one alert. The alert is computed, not stored: a licence within ninety days
of expiry, or an eligibility that has just opened. Applications, documents and vehicles each
have a real empty state, because a first time user sees all three empty and that screen is the
one most portals never design.
