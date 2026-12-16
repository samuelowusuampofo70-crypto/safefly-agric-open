# How cards are checked

An answer that is wrong can cost a farmer a season. These are the checks every card goes through before it can be
sent to anyone.

1. Source first. A card can only say what an official document says. Every claim is tied to a page and the exact
   words on that page.
2. Two readers. Two separate AI readers check each card against its source. If they disagree, the card is held for
   a person to look at.
3. A rule gate. Automatic rules block a card that is missing a source or page, changes a number from the source, or
   gives a chemical rate for a product that is not on the Ghana EPA register.
4. Conflicts are shown. When two official documents give different numbers, the card says so and uses the safer
   value.
5. Approval under fixed rules. A card is approved only when both readers agree, the gate passes and a final
   check passes, under rules the project lead set. No extension officer has reviewed the cards yet. Officer review
   is the first step of the field pilot.

## The nightly safety test

Every night the system breaks copies of cards on purpose and checks that the gate stops every one.
On 5 November 2026 it caught 28,933 of 28,940 broken copies (over 99.9%). Details: `SAFETY_TEST.md`.

## When the system is not sure

If an incoming question does not match a card well, the system does not guess. The question goes to a person.
On our own 197-question test, matching was right first time 80% of the time, wrong 5.6% of the time, and the rest
went to a person. We are working to lower the wrong share before any field use.
