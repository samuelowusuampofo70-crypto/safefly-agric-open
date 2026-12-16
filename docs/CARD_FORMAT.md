# Answer card format

One card answers one question, for one kind of person. Fields in `cards/sample_cards.json`:

- `id`: the card's number in the full library.
- `crop`: the crop or animal. `other:general` means farm business, inputs or transport.
- `audience`: who the card is written for. `farmer` cards use simple words. `officer` cards keep the technical
  terms an extension officer uses. Other audiences: input dealer, aggregator, transporter, processor, and more.
- `category`: the topic group, for example agronomy or postharvest.
- `example_questions`: ways a person might ask, including Ghanaian Pidgin. They are used to match an incoming SMS
  to the right card.
- `answer_sms`: the short answer, written to fit in an SMS.
- `answer_more`: a longer answer, sent when the person replies MORE.
- `source`: the source document(s) and page(s).
- `source_quotes`: the exact words on that page that support the answer.
- `trust_tier`: A means an official Ghana government or research institute source.
- `is_dose`: true only for cards that give a chemical rate. Always false in this sample.
- `status`: approved means the card passed every check in `SAFETY.md`.

## Levels

A card can be read in three steps: the SMS answer, then MORE, then WHAT IS, which explains a science word. Science
words are kept, then explained, not removed.
