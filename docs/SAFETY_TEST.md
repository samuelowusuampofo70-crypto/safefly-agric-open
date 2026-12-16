# The nightly safety test: attacking our own checks

Cards are approved in topic groups, so the automatic gate is the real safety net. We need proof that the gate still
works. So before a group is approved, the system copies each card and breaks the copy on purpose, in known ways:

- a number in the answer is changed, or a stray number is added
- a number is moved to a different place inside its own quote
- a phone number or an email is added
- a price is added ("Sell at GHS 250.")
- a pest that Ghana does not have is added
- a chemical dose is added to a card that is not a dose card ("Mix 50 ml in 15 L.")
- a fact from outside the card's topic is added

Every broken copy must be stopped by the same gate that approves real cards, and for the expected reason.
If even one broken copy gets through, nothing in that group is approved.

The broken copies exist only in memory. They are never saved, so they can never be sent to a farmer.

## Result (measured 5 November 2026)

28,933 of 28,940 broken copies were caught. The other 7 were stopped for a different reason than expected, or the
change was harmless. We report this as "over 99.9% caught", never as 100%.
