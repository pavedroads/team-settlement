# Decisions

What we chose, since when, and why. We don't rewrite a decision. A new one goes on top and names the old one. The inside of an app is not here: those reasons stand beside its code.

## An entry is never changed

**Since 25 December 2026.** A wrong entry stays. A second one puts it right, and everybody can read both.

**Why:** whoever can change an old entry can also hide something. And when £20 is missing, we have to see what we believed on that day.

**We also looked at** changing the entry and keeping a list of the changes. Then there are two places to look, and sooner or later they differ.

## Less than £1 waits

**Since 25 December 2026.** A business that is owed less than 100 pence gets no payout that night. The money stays theirs, and leaves when there is more.

**Why:** three pence on a bank statement bring a question that costs both sides more.

**We also looked at** paying every penny every night. It is the simplest sentence, and the most questions.

**Still open:** a business leaves us, and we owe it 60 pence.

## We pay out once a day, at 02:30

**Since 24 December 2026.** One file for all businesses, Monday to Friday.

**Why:** one file is one thing to check. At 06:00 we compare one figure of ours with one figure of the bank, before the first café opens.

**We also looked at** a payout for each payment, as it comes. The café has its money sooner. We would have to match every small movement with the bank, all day long.

## The bank's figure comes through payouts

**Since 24 December 2026.** The ledger calls nobody. `payout-file` asks the bank what lies there, right after the file, and gives the figure to the ledger.

**Why:** the books are what we guard most. An app that calls nobody has no way out that a thief could use.

**We also looked at** the ledger asking the bank itself. That is one step less, and a second app with a key to the bank.
