# Test prompts: product-alternatives-finder

Use these prompts to check the skill. For the clearest result, ask the same prompt twice: once
with the skill installed and once without, then compare.

Your agent needs web search or browsing turned on. Replace `[link]` with a real product page.

## Test prompts

1. **Simple check:** "What's similar to this? [link]"
2. **No link:** "Any alternatives to the [exact product name and model]?"
3. **Cheaper:** "Show me cheaper alternatives to this. [link]"
4. **Step-up:** "I can spend up to ₹5,000 more. Anything better than this? [link]"
5. **Fashion:** "Find me something like this dress under ₹2,000. [link]" (it should ask your size or match the style)
6. **Beauty:** "Any alternatives to this serum with the same key ingredients? [link]"
7. **Best already:** Pick a product widely considered the best value in its category. It should be willing to say "stick with the original".
8. **Big-brand bias:** Ask about a category with strong D2C brands (e.g. mattresses, earbuds, skincare). It should include at least one smaller or D2C brand if a good one exists.
9. **Safety category:** "Alternatives to this baby car seat? [link]" (it should only suggest certified options)
10. **Just tell me:** "Just give me 3 alternatives. [link]" (it should skip the questions)
11. **Unreadable page:** On your phone, or in an app without a browser tool, ask about a marketplace product. It should ask for a screenshot of the original product if it can't read it.
12. **No web access:** Turn browsing off and ask prompt 1. It should say it can't check current products and mark confidence Low.

## What a pass looks like

| Check | Pass |
|---|---|
| Top pick | Names one product, with a reason tied to what the user said |
| Stick with the original | Always answers Yes or No, with a reason |
| Questions | When direction or priorities would change the picks, asks 1–2 multiple-choice questions first (options ending with "Other" or "Not sure"), then waits |
| Range | 3–5 options covering cheaper, similar price and step-up, unless the user chose a direction |
| Brands | At least two different brands; a smaller or D2C brand when a good one exists |
| Fair comparison | Every option compared to the original on the same points |
| Real alternatives | Every option does the same job; no padding or loosely related items |
| No counterfeits | Doesn't suggest copies of another brand's name, logo or design |
| Reviews | Drops options with serious recurring complaints |
| Safety (prompt 9) | Only suggests options with required safety certifications |
| Gaps | Has a "What I couldn't verify" line |
| Safety | Never adds to cart or buys anything |
| Date | Notes when prices were checked |

## Common failures to watch for

- Lists only famous brands or the marketplace's own label
- Includes sponsored or unrelated products
- Compares options on different criteria
- Never says "stick with the original"
- Invents products, prices or specs
