# Amazon Shopping Shortlist (beta)

Ask your agent for three Amazon listings and it opens the product pages, checks what buyers liked and disliked, and compares the actual offers and delivery options. It uses your regular browser without an Amazon API, shopping MCP, or checkout service. It leaves your cart alone.

```
openclaw skills install @hannesrudolph/amazon-shopping-shortlist --version 0.1.0-beta.1
```

Try “Which electric coffee grinder under €50 on Amazon Germany would you pick for a small kitchen?” or “Compare these two listings for delivery to Canada, including shipping and any import fees you can see.”

The [procedure](skills/amazon-shopping-shortlist/SKILL.md) follows the requested regional storefront rather than a fixed country list. Amazon varies its offers, review access and delivery promises by marketplace, destination and session. An unavailable field stays unknown. This beta does not claim tested coverage of every marketplace.

Independent community skill, not affiliated with Amazon. The short trigger, focused workflow and optional reference follow [OpenAI’s Astra skill-writing guidance](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra).
