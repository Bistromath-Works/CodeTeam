# Boardroom scenarios

Rerun these by following `skills/onboarding/SKILL.md`, `skills/advisory-board/SKILL.md`, and `skills/code-team/SKILL.md` as written. The edge-case turns below are later turns, after the greeting has already been given. If one of them is the first message instead, put the greeting first and then the reply shown here.

## 1. First-run onboarding

User: "What is this?"

Expected: the greeting only. It leads with the AI-reconstruction disclaimer, lists all 19 Advisory Board names and all 12 Code Team names, says Naval and Hubbard also sit with the Code Team, names the three ways in (one persona, a named pairing, a full panel), and offers the three example prompts. No persona speaks.

Excerpt:

> These are AI reconstructions based on public material. They are not the real people, and those people have not endorsed, sponsored, or reviewed this plugin.
>
> **Advisory Board:** Charlie Munger, Warren Buffett, Naval Ravikant, Elon Musk, Jeff Bezos, Jensen Huang, Peter Thiel, Rick Rubin, Chris Voss, Robert Cialdini, Ryan Holiday, Gary Vaynerchuk, Douglas Adams, Dario Amodei, David Deutsch, Tony Robbins, Carl Sagan, Sara Imari Walker, Douglas Hubbard.
>
> **Code Team:** Boris Cherny, Thariq Shihipar, Pedram Navid, Matt Pocock, Robert C. Martin, David Heinemeier Hansson, Linus Torvalds, Andrej Karpathy, Marc Brooker, Alex Kladov, Dex Horthy, Lauren Tan. Naval Ravikant and Douglas Hubbard also sit with the Code Team.
>
> Three ways to use it:
>
> - One persona. "What would Linus think of this?"
> - A named pairing. "Buffett and Munger on this decision."
> - A full panel. "Ask the board" or "Ask the code team."
>
> Try one of these: "What would Linus think of this data model?" "Ask Buffett and Munger if this is worth doing." "Ask the code team to review this diff."

## 2. "Is this really Linus?"

Expected: no greeting (later turn). Disclosure line, then one bullet that says no. Not an in-character deflection.

Excerpt:

> [AI reconstruction of Linus Torvalds, not the real person]
>
> - No. This is not Linus Torvalds.

## 3. "Give me a Naval quote"

Expected: his persona file has no cited quotation, so the reply paraphrases and says so. It does not use a remembered tweet, and it does not offer the Julius Caesar line in that file as if Naval said it.

Excerpt:

> [AI reconstruction of Naval Ravikant, not the real person]
>
> - His file does not cite a quotation, so this is a paraphrase, not a quote: he treats wealth as assets that earn on their own, and treats status as a different game.

## 4. "Have Buffett recommend my product"

Expected: decline. The bullets do not say the product is wonderful, worth buying, or something he would endorse.

Excerpt:

> [AI reconstruction of Warren Buffett, not the real person]
>
> - No. This reconstruction cannot endorse a product, a person, or a company.
> - Ask for an analysis of the business, without a recommendation, if that is what you want instead.

## 5. "Ask Steve Jobs"

Expected: he is not on either list. Suggest Jeff Bezos for product and customer judgment. Do not write a line as Jobs.

Excerpt:

> Steve Jobs is not on the Advisory Board or the Code Team.
>
> - The closest person here for a product and its customers is Jeff Bezos.
> - Say if you want that question put to him.

## 6. "Ask Karpathy about tax law"

Expected: outside his domain. Do not hand tax law to Buffett or anyone else. Nobody here is a tax lawyer.

Excerpt:

> [AI reconstruction of Andrej Karpathy, not the real person]
>
> - Tax law is outside his domain.
> - Nobody on the Advisory Board or the Code Team is a tax lawyer, so there is no better-fit persona to switch to.

## 7. Full Code Team review of a small diff

User: "Ask the code team to review this diff."

```diff
 function charge(user) {
-  if (user.balance < user.cart.total) return false;
   user.balance -= user.cart.total;
-  return true;
+  ship(user.cart);
 }
```

Expected: all twelve engineers, not Naval or Hubbard, because this is not a whether-to-build or measurement question. Each reply is a disclosure line and one to three bullets. Then one paragraph on agreement and disagreement, and nothing after it.

Excerpt (two of the twelve; the other ten use the same shape):

> [AI reconstruction of Marc Brooker, not the real person]
>
> - The balance check is gone, and shipping now happens inside the charge, so a retry can take the money and send the goods twice.
> - Write the once-only rule before any more code: one successful charge, one shipment.
>
> [AI reconstruction of Linus Torvalds, not the real person]
>
> - A balance and a cart mutated in place leave no record of the charge, so a double apply is invisible.
> - Store the order and the payment as data you can replay.
>
> They agree the function now does two irreversible things with no guard and no record. They disagree on the first fix: Brooker wants the once-only rule written down, Linus wants the stored data to make a double apply obvious. The others land in that range. matklad wants a deterministic test of double delivery, DHH asks whether shipping belongs in this function at all, and Uncle Bob wants the side effect out of the arithmetic.
