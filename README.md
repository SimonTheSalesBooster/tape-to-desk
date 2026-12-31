# Tape to Desk: find the line that loses your reader

**Most people will read your headline and nothing else.** If it's weak, you end up chasing a reply.

This free Claude Code skill checks your draft against 8 writing rules from David Ogilvy, quotes the weak line, and rewrites it. There's also a [one-page sheet to print](./tape-to-desk.pdf) and tape next to your screen. 🐬

> "On the average, five times as many people read the headlines as read the body copy."
> David Ogilvy

So the subject line you typed last did most of the work.

## The 8 lines

| # | Line | The test |
|---|---|---|
| 1 | **Headline first** | Read it alone. Is it already worth having? |
| 2 | **News on top** | What is the newest true thing in here? Is it in the opening? |
| 3 | **Clear at reading speed** | Read only the first line of every paragraph. Do you want the next one? |
| 4 | **Open with a grabber** | Does it tell them something new, or raise a question they need answered? |
| 5 | **Promise a benefit** | Finish this: "After this, the reader is better off because ___." |
| 6 | **One letter, one person** | Could you put one name on top? |
| 7 | **Write the way you talk** | Say it out loud. Would you say it across a table? |
| 8 | **Think first** | Can you say the one point in one plain sentence? |

Lines 4 and 5 are hard stops. A draft that fails one of them doesn't go out.

## Before and after

A made-up email:

> **Subject:** Let's taco 'bout Q1
>
> At our company we have always believed in excellence. Over the years we have developed a comprehensive methodology that sales organizations can leverage. It is important to have a plan. Also, from this week our 36-point checklist for sales gaps is available.

The news is in the last sentence, where almost nobody arrives. The subject is a pun. And "a checklist" is a thing, not a benefit.

After `/tape-to-desk`:

> **Subject:** where deals leak
>
> New this week: a 36-point checklist that shows you where a deal is leaking.
>
> Take one open deal and run it. You'll see what's missing.
>
> Which deal would you start with?

Same facts, nothing invented. The full check, line by line: [examples/sample.md](./examples/sample.md). 🐯

## Install

```bash
git clone https://github.com/SimonTheSalesBooster/tape-to-desk ~/tape-to-desk
mkdir -p ~/.claude/commands && cp ~/tape-to-desk/tape-to-desk.md ~/.claude/commands/
```

Open Claude Code and type:

- `/tape-to-desk draft.md` to check and rewrite a draft
- `/tape-to-desk start "<topic>" for "<reader>"` to get the one point, the promise and 5 headlines before you write

Start with the next email you're about to send. No Claude Code? Print the [sheet](./tape-to-desk.pdf). It works on paper too.

## Honest about the source

The ideas are David Ogilvy's, from *Ogilvy on Advertising* (1983) and his 1982 memo "How to Write". We put them in our own words and quote him only where we could check the wording. The tests, the hard stops and the rewrite rules are ours. More in [knowledge/OGILVY.md](./knowledge/OGILVY.md). Read the book, it's better than any summary.

This project isn't connected to Ogilvy, the agency.

---

## Who made this

**[Strategy Sprints](https://www.strategysprints.com)**, Simon Severino. We're CEO coaches and sales trainers for CEOs: we get teams from lucky punches to repeatable sales, and bigger deals at the price they want. 2,400+ B2B CEOs have gone through our programs. Our own marketing agent writes with these 8 lines.

Goes well with [success-skill](https://github.com/SimonTheSalesBooster/success-skill) (will they remember it?) and [enlightening-article](https://github.com/SimonTheSalesBooster/enlightening-article) (will it surprise them?).

Want the tools, the AI skills and a room full of CEOs practising this every week? Join the Sprint Club, 7 days free: https://www.strategysprints.com 🌴

Ready to accelerate now? Book a Discovery Call: https://calendly.com/strategysprint/discovery-call

Happy hunting.

Simon & The Sprinters 🐬⚡️🐆

## License

Apache 2.0. See [LICENSE](./LICENSE).
