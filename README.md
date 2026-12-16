# SafeFly Agric: open samples

SafeFly Agric answers farmers' questions by SMS, USSD and voice in Ghana, using Ghana's own official farm documents.
The ministry (MoFA) and CSIR institutes have written decades of good guidance. Most farmers never see it. SafeFly reads
those documents and turns them into short answer cards. Each card cites the exact page it came from, so an extension
officer can check it and stand behind it.

This repository is a small, open sample of that work. It is here so others can see the method and check it.

## What is in here

- `cards/SAMPLE_CARDS.md`: 30 approved answer cards you can read. They cover maize, rice, cassava, yam, soybean,
  cowpea, tomato, pineapple, cocoyam, groundnut, pigs and farm business. Each one gives example questions, the
  SMS answer, a longer answer and the source page, with the source's exact words.
- `cards/sample_cards.json`: the same 30 cards as data.
- `docs/CARD_FORMAT.md`: what every field in a card means.
- `docs/SAFETY.md`: how cards are checked before anyone can receive one.
- `docs/SAFETY_TEST.md`: the nightly test that attacks our own checks.

## What is not in here

- No pesticide doses. Dose cards exist in the full system, but they are only given for products on the Ghana EPA
  register and are kept out of this sample.
- No farmer data and no personal data.
- No model weights or training code.

## Where things stand (December 2026)

- 651 official documents read, 130,098 checked facts, 1,380 approved cards (approved under the checks in
  `docs/SAFETY.md`; not yet reviewed by an extension officer).
- Built and tested in simulation. It has not yet been used by farmers. A field trial with farmer groups and
  extension officers in Ashanti is the next step.

## Sources

Every card names its source document and page. The documents come from Ghana's Ministry of Food and Agriculture
(MoFA) and the Council for Scientific and Industrial Research (CSIR) institutes. Some cards also cite partner
documents (for example USAID, JICA) alongside them. The documents themselves are not copied here. Short quotes are
included only so each answer can be checked.

## Licence

The card text and documents written for this repository are shared under Creative Commons Attribution 4.0 (CC BY 4.0).
See `LICENSE.md`. Quoted source text stays with its original publishers.

## Contact

Open an issue on this repository.
