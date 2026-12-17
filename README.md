# Product Alternatives Finder

**Ask your AI agent "What's similar to this?" and get fair alternatives, without bias.**

An open [Agent Skill](https://skills.sh) from NineE. It works with
Claude, Claude Code, ChatGPT, Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf and other
agents that support the Agent Skills format.

## What it does

Share a product link, name or screenshot. Your agent may first ask one or two quick
multiple-choice questions (cheaper or better? what matters most?). Then it:

- works out what makes the original product what it is (style, specs, ingredients, size)
- searches several stores, brand sites and **smaller D2C brands**, not just the big names
- checks each candidate's price, reviews, seller and availability
- picks **3–5 real alternatives**: cheaper, similar price and step-up options
- compares every option, including the original, **on the same points**

Then it gives a clear **top pick** for you, and says honestly whether you should **stick with
the original**.

Every answer comes with a comparison table, a confidence level, what the agent couldn't verify,
and the sources it used, including a flag on any source that earns commission.

## Install

```bash
npx skills add team-ninee/product-alternatives-finder
```

Or add it to Claude or ChatGPT by uploading the skill folder in their Skills settings.

## Use

Your agent needs web search or browsing. Then just ask, and your agent uses the skill on its own:

> What's similar to this? https://example.com/product

> Any cheaper alternatives to the Sony WH-1000XM5?

> Show me something like this dress but under ₹2,000.

To call it directly, type `/product-alternatives-finder` in agents that support slash commands
(such as Claude Code), followed by your question or a product link.

## Principles

- The shopper's interest comes first: not a brand's, store's or platform's, including ours.
- Real alternatives, not ads. Every option must do the same job.
- Look beyond the big names: smaller and D2C brands get a fair chance.
- Compare every option on the same points.
- "Stick with the original" is a valid answer.
- Never suggests counterfeits or copies of another brand's design.
- Never buys or adds to cart. It only advises.

## Limits

- It needs web access to find current products and prices. Without it, the agent suggests what
  to look for, with low confidence.
- Newer products may have few reviews. The agent says when it couldn't verify something.
- Prices change quickly, so every answer notes when it was checked.

## Testing

See [`tests/test-prompts.md`](tests/test-prompts.md) for test prompts and what a good answer
looks like.

## About

NineE is an [agentic commerce platform](https://www.ninee.ai) for every step of shopping. You create your own AI shopping agent, describe what you're looking for in plain words, and it explores brands across fashion, beauty, electronics, home and more. You buy directly from each brand's own store, and NineE is free for shoppers on web, iOS and Android.

## License

MIT
