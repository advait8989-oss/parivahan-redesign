# Copy deck

Voice: plain, specific, and short. Say the number. Say the date. Never say "kindly", never say
"please note", never apologise for the government. Sentences end in facts.

Hindi is a first class label, not a tooltip. Where a translation would be clumsy, we keep the
English term citizens actually use, for example RTO.

## Chrome

| Key | English | Hindi |
| --- | --- | --- |
| top.gov | Concept prototype submitted to Build What Moves India. Not an official Government of India service. | बिल्ड व्हाट मूव्स इंडिया के लिए प्रस्तुत अवधारणा प्रोटोटाइप। यह भारत सरकार की आधिकारिक सेवा नहीं है। |
| brand.sub | Ministry of Road Transport and Highways | सड़क परिवहन और राजमार्ग मंत्रालय |
| nav.services | All services | सभी सेवाएं |
| nav.status | Track an application | आवेदन की स्थिति |
| nav.docs | My documents | मेरे दस्तावेज़ |
| nav.limits | What is not built | क्या नहीं बना है |
| nav.about | How this was built | यह कैसे बना |
| nav.mine | My Parivahan | मेरा परिवहन |

## Home

| Key | English | Hindi |
| --- | --- | --- |
| home.h1 | What do you need to do today? | आपको आज क्या करना है? |
| home.lede | Services are grouped by what you came here for, not by the department that runs them. Enter your date of birth once and the list narrows to what you are actually eligible to apply for today. | सेवाएं उस काम के अनुसार समूहित हैं जिसके लिए आप आए हैं, न कि उस विभाग के अनुसार जो उन्हें चलाता है। जन्मतिथि एक बार दर्ज करें और सूची केवल वही दिखाएगी जिसके लिए आप आज पात्र हैं। |
| home.filterTitle | Show what I am eligible for | मैं किसके लिए पात्र हूं |
| home.groups | Choose the sentence that fits you | वह वाक्य चुनें जो आप पर लागू होता है |
| search placeholder | Search for a service, a form number or a problem | सेवा, फॉर्म नंबर या समस्या खोजें |

## The four claims

| English | Hindi |
| --- | --- |
| Grouped by intent. Eight sentences in a citizen's words replace the split between Sarathi and Vahan. | उद्देश्य के अनुसार समूह। सारथी और वाहन के विभाजन की जगह नागरिक के शब्दों में आठ वाक्य। |
| Filtered by age. One date of birth reshapes the catalogue. Locked services stay visible with the date they open. | आयु के अनुसार सूची। एक जन्मतिथि पूरी सूची बदल देती है। बंद सेवाएं दिखती रहती हैं, उनके खुलने की तारीख के साथ। |
| Aadhaar carried further. Name, date of birth, address and photograph come back verified. Three uploads disappear with them. | आधार का पूरा उपयोग। नाम, जन्मतिथि, पता और फोटो सत्यापित रूप में आते हैं। तीन अपलोड उनके साथ खत्म हो जाते हैं। |
| Slot before payment. You see the nearest office and a real appointment time before any money is asked for. | भुगतान से पहले समय। पैसे मांगने से पहले आप निकटतम कार्यालय और वास्तविक समय देख लेते हैं। |

## Consent, the most important sentence in the product

English: I allow the transport department to read my name, date of birth, address, gender and
photograph from my Aadhaar record for this application only.

Hindi: मैं परिवहन विभाग को केवल इस आवेदन के लिए अपने आधार रिकॉर्ड से नाम, जन्मतिथि, पता, लिंग और फोटो पढ़ने की अनुमति देता हूं।

It names every field, it names the purpose, and it bounds the scope. Consent language that
says "I agree to the terms" is not consent.

## After verification

- Heading: Verified. Nothing here needs typing.
- Body: These details came back from your Aadhaar record. If something is wrong, correct it in
  Aadhaar first, because the licence must match.
- Notice: Three uploads removed. Identity proof, address proof and age proof are all satisfied
  by the record above. The old portal asked you to scan and upload each one.

## Form 1, reduced

I declare that I am not suffering from night blindness, epilepsy, or any other condition that
would make it unsafe for me to drive.

One sentence and a checkbox, on the review screen. It used to be a screen and a signature.

## Errors

| Situation | Message |
| --- | --- |
| No consent given | The password button stays disabled. No error text. Do not scold. |
| Password too short | Verify stays disabled. Helper line: Demonstration only. Any six digits will verify. |
| Wrong number in the fines lookup | For this demonstration, MH 31 BQ 4417 has fines recorded against it. Any other number returns an empty result, so you can see that state too. |
| Nothing selected in step 3 | Continue stays disabled and the summary panel shows what is missing by name. |
| Payment failed | Your appointment is already held. If payment fails, the slot stays reserved for thirty minutes. |
| Outstanding fines on a transfer | Two, totalling 1,500 rupees. These must be paid before the transfer completes. |

Errors never say "invalid input". They say what is true and what to do.

## Empty states

| Where | Copy |
| --- | --- |
| No applications | Nothing in progress. When you apply for something, it appears here with the next thing you need to do and the date it is expected by. |
| No documents | No documents. Your first licence will appear here on its own, with no download step. |
| No vehicle | No vehicle is registered to your Aadhaar number. Anything you buy and register will appear here on its own. |
| No fines | Nothing outstanding. No fine is recorded against this number today. If you were stopped in the last two days, the notice may not be uploaded yet. |

## Stub page

Heading: the service name. Body: This service is listed and grouped exactly as it would be in
the real portal, but the application flow behind it was not built. We chose to finish a small
number of journeys properly instead of leaving twenty eight half done.

Then the four steps it would use, with the real fee and turnaround.
