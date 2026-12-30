# Quote and Invoice Math Checker

One wrong line total, and the tax, total and deposit under it are wrong too.

This Claude Code plugin adds one agent, `quote-math`. Give it a quote, estimate or invoice. It recalculates every line, works through fees, discounts, tax and deposit, and marks each number **OK**, **WRONG** or **MISSING**. Then it lists the fixes and the corrected total.

The agent can read and search files. It has no editing tools, so your document stays as you wrote it.

## Try it

The `examples` folder has a made-up quote with five planted mistakes, and a clean one. From this folder, ask Claude one of these:

> Check examples/quote.md with quote-math before I send it

> With quote-math, recalculate only the total and deposit in examples/quote.md

> Use quote-math on examples/quote-clean.md and tell me if it is safe to send

In the first quote it should find a wrong line total, a wrong total, a wrong deposit, a wrong end date, and text that says five pages where the table says four. The second quote should pass.

## What it checks

- Quantity times unit price, subtotal, discounts, fees, tax, total and deposit
- Dates, such as whether "valid for 14 days" matches the end date
- Quantities, prices and names in the text against the table
- Details a client will ask about, such as currency or payment terms

## Limits

- It checks the math in your document. It doesn't know your real prices or whether the tax rate is right for you.
- An AI does the sums, and our tests are small. Look over the result before you send money or a quote.
- It works best with text files such as Markdown, TXT or CSV.
- You need Claude Code and your own account. Each check uses your normal usage.

## Privacy

The plugin has no server, hooks or scripts, and it collects nothing. Claude Code reads your files the same way it does in any session.

## More from the maker

I also sell the [Quote and Proposal System](https://geniuschun.gumroad.com/l/quote-and-proposal-system), which drafts a proposal from a client message and your own rate list. This plugin works on its own. For checking other drafts, there is a free [Draft Source Checker](https://github.com/geniuschun-tools/draft-source-checker).

## Questions and problems

Open an issue at https://github.com/geniuschun-tools/quote-math-checker/issues. Please leave out private text from your files.

MIT license.
