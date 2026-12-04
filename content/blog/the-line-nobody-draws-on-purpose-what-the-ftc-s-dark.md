---
title: >-
  The Line Nobody Draws on Purpose: What the FTC's Dark-Patterns Crackdown
  Actually Changes for a Website Built to Convert
excerpt: >-
  A $2.5 billion settlement, a new category of state privacy law, and a decade
  of research into manipulative design all point at the same question: where
  does persuasive design stop and a dark pattern start? The honest answer is
  messier than either side wants it to be.
date: '2026-12-04'
mode: analysis
readTime: 17 min read
faqs:
  - q: Is every urgency banner or countdown timer on a website illegal now?
    a: >-
      No. The FTC's enforcement and the Princeton research both target deception
      and obstruction specifically — a false scarcity claim, a hidden fee, a
      cancellation flow built to be hard to find. A real, accurate countdown
      tied to an actual limited offer isn't the thing being regulated. The
      problem was never urgency as a concept; it's urgency built on a lie, which
      is a much narrower category than most 'avoid dark patterns' checklists
      imply.
  - q: >-
      Does California's dark-patterns rule apply to a small business outside
      California?
    a: >-
      The CCPA's symmetry-in-choice rule technically applies based on whether a
      business meets California's thresholds and processes California residents'
      data, not where the business is headquartered. In practice, most small
      local-service sites fall well under those thresholds. But the underlying
      principle — don't make the privacy-friendly choice harder than the
      business-friendly one — is worth following regardless of whether the law
      technically reaches you, because it's the same principle a visitor's gut
      reaction is already applying.
  - q: >-
      What's the actual risk for a small business site, versus a company the
      size of Amazon?
    a: >-
      Realistically, regulatory risk at small scale is low — the FTC and state
      privacy agencies are resourced to chase the Amazons of the world first.
      The bigger risk for a small or mid-sized business is reputational and
      conversion-based: a visitor who feels tricked by a pre-checked box or a
      buried cancel link doesn't file a complaint, they just leave distrustful,
      which is the opposite of what a premium site is trying to build in the
      first place.
  - q: >-
      How do I know if a specific design choice on my site counts as a dark
      pattern?
    a: >-
      The cleanest test, borrowed from the research on this, is whether the
      choice would survive being described accurately out loud to the visitor.
      'We made the decline button the same size and color as the accept button
      because it tested better' survives. 'We hid the actual price until after
      we had their card number' does not. If a design decision depends on the
      visitor not noticing something true, that's the line.
  - q: Does removing dark patterns actually hurt conversion rates?
    a: >-
      Some manipulative patterns do lift short-term conversion — that's
      precisely why they spread. But the research on this is consistent that the
      gain comes with a trust cost that doesn't show up in the same report as
      the conversion number. For a premium business selling on reputation and
      repeat referrals rather than one-time volume, that trade is close to
      always a bad one, even before any regulator gets involved.
coverImage: >-
  https://images.pexels.com/photos/7821760/pexels-photo-7821760.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940
coverImageAlt: Person using a laptop to read an email indoors beside a potted plant.
coverCredit:
  name: RDNE Stock project
  url: 'https://www.pexels.com/@rdne'
---

In September 2025, Amazon agreed to pay the federal government $2.5 billion to resolve a case about a button. Not literally one button — the FTC's complaint covered an entire enrollment and cancellation flow — but the core of the allegation was something almost embarrassingly simple: the path into Amazon Prime was short and the path out was not. Internally, according to court filings cited in the coverage of the case, employees reportedly referred to the cancellation process by a nickname referencing Homer's famously long epic, and one executive is said to have called unwanted subscriptions "an unspoken cancer" in an internal document. The [FTC's own announcement](https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers) of the broader policy push behind cases like this one describes the underlying problem in plain terms: companies using [sophisticated design practices known as "dark patterns" that can trick or manipulate consumers into buying products or services or giving up their privacy.](https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers)

This matters to anyone who builds or commissions websites for a reason that has nothing to do with Amazon's size. The same vocabulary the FTC used against a trillion-dollar company — disguised choices, obstructed cancellation, buried terms — describes design techniques that show up, in much smaller and much less deliberate forms, on ordinary small-business sites every day: a pre-checked newsletter box, a "no thanks" link styled to disappear, a countdown timer that resets every time the page reloads. Most of the people who ship those elements aren't trying to commit fraud. They read a conversion-rate-optimization article, tried the tactic, watched the number go up, and moved on. The question this piece actually wants to answer is where the real line sits — not the line a listicle draws, but the line regulators, researchers, and the people who got fined for crossing it have actually drawn — and where the common version of that line gets it wrong in both directions.

## What a "dark pattern" actually is, before anyone attaches a dollar figure to it

The term predates the FTC's involvement by over a decade, and it's worth going back to where it got measured first, because the scale of the problem is more specific than the phrase "dark patterns are everywhere" suggests. In 2019, a team of researchers from Princeton and the University of Chicago — Arunesh Mathur, Gunes Acar, Michael Friedman, Elena Lucherini, Jonathan Mayer, Marshini Chetty, and Arvind Narayanan — ran an automated crawl across roughly 11,000 of the most popular shopping websites to find out how common manipulative design actually was, rather than relying on anecdotes. The results, published as [Dark Patterns at Scale](https://www.cs.umd.edu/class/spring2021/cmsc614/papers/dark-patterns.pdf), were specific: [analyzing ∼53K product pages from ∼11K shopping websites, the researchers discovered 1,818 dark pattern instances, together representing 15 types and 7 broader categories.](https://www.cs.umd.edu/class/spring2021/cmsc614/papers/dark-patterns.pdf) Put in terms of how many sites were actually affected rather than how many instances were found, [the team discovered 1,818 instances of dark patterns from 1,254, or about 11.1 percent, of the websites in their data set of 11,000 shopping websites.](https://www.cs.umd.edu/class/spring2021/cmsc614/papers/dark-patterns.pdf)

That number — roughly one in nine — is a useful anchor for the rest of this piece, because it cuts against two opposite but equally lazy readings. It's not "everyone does this," which is the excuse used to normalize the practice. It's also not some rare fringe behavior confined to scam operations; it's common enough that a visitor has likely encountered it recently without consciously flagging it. The seven categories the researchers identified — things like sneaking, urgency, misdirection, social proof, scarcity, obstruction, and forced action — are worth knowing by name, because almost every specific tactic that gets debated in web design discussions is a variant of one of those seven, and knowing which bucket a given design choice falls into is usually the fastest way to tell whether it's being used honestly or not.

## What the FTC actually made illegal, and what it pointedly didn't

Three years after that research, the FTC formalized its own position. The staff report, [Bringing Dark Patterns to Light](https://www.ftc.gov/reports/bringing-dark-patterns-light), released in September 2022, was the agency's attempt to catalog the practices it considered potential violations of existing consumer protection law rather than propose brand-new rules. [The report, "Bringing Dark Patterns to Light," found dark patterns used in a variety of industries and contexts, including e-commerce, cookie consent banners, children's apps, and subscription sales.](https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers) Legal summaries of the report grouped its core concerns into a small number of recurring tactics: designs that hide or delay disclosure of material information, designs that induce false beliefs, and designs that make cancellation or refusal deliberately harder than enrollment or acceptance. One summary of the report put the mechanism plainly, noting that [some dark patterns operate by "hiding or obscuring material information from consumers, such as burying key limitations of the product or service in dense Terms of Service documents that consumers don't see before purchase."](https://www.legal500.com/intelligence/united-states/consumer-protection/ftc-releases-staff-report-on-dark-patterns-warning-marketers-that-these-traps-will-not-be-tolerated-frankfurt-kurnit-klein-&-selz)

What the report does not do is nearly as important as what it does. It doesn't declare that persuasive design itself is suspect, and the FTC's own commentary acknowledges the gray area directly — one legal analysis of the report noted that [the FTC acknowledges that consumers regularly interact with Dark Patterns, and that not all Dark Patterns are illegal per se.](https://www.arnoldporter.com/en/perspectives/advisories/2022/09/ftc-shines-a-little-light-on-dark-patterns) That caveat gets dropped constantly in the retelling, and it's the single most important sentence in the entire discussion. The agency isn't asserting that every nudge is a violation. It's asserting that specific, identifiable tactics — tied to specific statutes like the FTC Act, ROSCA, and TILA — cross from persuasion into deception. A law firm summarizing the report's conclusion captured the actual stakes well, quoting the FTC's warning that ["[f]irms that nonetheless employ dark patterns, take notice: where these practices violate the FTC Act, ROSCA, the TSR, TILA, CAN-SPAM, COPPA, ECOA, or other statutes and regulations enforced by the FTC, we will continue to take action."](https://www.consumerfinancialserviceslawmonitor.com/2022/09/ftc-report-highlights-evolving-dark-patterns-and-signals-increased-enforcement/) The word "where" is carrying the entire sentence. This is enforcement tied to existing law applied to new tactics, not a blanket ban on a design style.

The Amazon case is the clearest proof that the warning wasn't rhetorical. According to the law firm coverage of the settlement, [the FTC alleged Amazon used confusing and deceptive user interfaces, which the prior administration referred to as "dark patterns," to coerce consumers into unwittingly enrolling in Prime, and once enrolled, created a cancellation process so complex it was internally referred to as the "Iliad."](https://www.alston.com/en/insights/publications/2025/10/ftc-settlement-prime-subscription-practices) The settlement that followed wasn't just a fine; it changed the product itself. Per the law firm summary of the order's terms, Amazon was required to make specific structural changes, [including creating an easy, non-time-consuming, non-costly way for consumers to cancel Prime.](https://www.dglaw.com/an-amazonian-sized-settlement-ftc-secures-2-5-billion-against-amazon-for-use-of-dark-patterns-in-prime-enrollment-scheme/) That's the actual shape of dark-pattern enforcement in practice: not a judgment on persuasive copywriting in general, but a court-ordered rebuild of a specific flow found to be deceptive.

## The California rule that's stricter than most people realize

Federal enforcement moves case by case, which means it's reactive and slow. State privacy law, by contrast, has started writing the rule directly into regulation, and California's version is worth understanding even for businesses nowhere near California, because it defines the standard in a way that's genuinely useful as a design principle regardless of jurisdiction. Amendments to the CCPA approved by California's Office of Administrative Law did something specific and narrow: they banned [the use of dark patterns to subvert or impair the process for consumers to opt-out of the sale of personal information.](https://natlawreview.com/article/dark-patterns-come-to-light-california-data-privacy-laws) The mechanism they used to enforce that is a principle sometimes called "symmetry in choice," and the regulation's actual text is unusually direct about it. The final CCPA regulations state plainly that [any agreement obtained through the use of dark patterns shall not constitute consumer consent,](https://cppa.ca.gov/regulations/pdf/20230329_final_regs_text.pdf) and go further by specifying exactly what crosses the line: [requiring the consumer to click through disruptive screens before they are able to submit a request to opt-out of sale or sharing is a choice architecture that impairs or interferes with the consumer's ability to exercise their choice.](https://cppa.ca.gov/regulations/pdf/20230329_final_regs_text.pdf)

The California Privacy Rights Act pushed the underlying definition even further, stating outright that consent obtained this way simply doesn't count, defining a dark pattern in its text as ["a user interface designed or manipulated with the substantial effect of subverting or impairing user autonomy, decision-making, or choice, as further defined by regulation."](https://natlawreview.com/article/dark-patterns-come-to-light-california-data-privacy-laws) That phrase — "the substantial effect," not "the intent" — is the detail most commentary skips. It means a design doesn't need to have been built maliciously to qualify; it only needs to actually produce the subverting effect. That's a meaningfully lower bar than most businesses assume, and it's the reason "we didn't mean to trick anyone" isn't actually the relevant defense under this framework.

It's also worth being honest that the rule's bite in practice has been uneven. A legal research paper examining real-world compliance with the opt-out provisions found a mixed picture, concluding only that [California's restrictions on dark patterns appear to be moderately effective.](https://repository.library.washu.edu/cgi/viewcontent.cgi?article=1948&context=law_scholarship) That's not a dismissal of the rule — it's a reminder that a regulation existing on paper and a regulation reliably changing behavior on the ground are two different things, which matters for the next section.

## The distinction most "avoid dark patterns" advice actually gets backwards

Here's where the common reading of all this tends to go wrong, and it goes wrong in a specific, identifiable way: treating any technique that influences a decision as inherently suspect, which conflates persuasion with deception and makes the whole conversation less useful than it should be. Nielsen Norman Group, one of the oldest UX research organizations in the field, draws the actual line clearly in its own material on the subject. Summarizing the distinction, NN/g's own framing states it directly: [dark design patterns intentionally trick users into doing things they don't want to do — this is different than persuasive UX, which nudges users without deception.](https://www.nngroup.com/videos/what-makes-a-dark-ui-pattern/)

That single sentence does more work than most of the regulatory text, because it names the actual variable: deception, not influence. A homepage that leads with its strongest project because that's genuinely the most persuasive thing to show first is not a dark pattern — it's good structure, the same structural-argument principle any well-built site should follow. A countdown timer tied to a real, enforced deadline is not a dark pattern. What crosses the line, per NN/g's own cataloging of specific tactics, is something closer to what the organization describes under the umbrella term "sneaking" — design that [tricks customers into agreeing to something they did not intend to,](https://www.nngroup.com/articles/sneaking/) most commonly through patterns like forced continuity, where, as NN/g defines it, [a customer is forced to continue a service without clear consent.](https://www.nngroup.com/articles/sneaking/)

The common misreading treats "persuasive" and "manipulative" as points on the same spectrum, where enough persuasion eventually tips into manipulation. The research treats them as categorically different mechanisms. Persuasion gives a visitor true information arranged to be convincing. Manipulation withholds or distorts information so the visitor can't accurately evaluate the choice in front of them. A site can be aggressively, unapologetically persuasive — long-form copy, strong social proof, a hard close — without coming anywhere near a dark pattern, as long as everything it's telling the visitor is actually true and nothing material is being hidden. That's a genuinely higher bar for honesty than most "best practices" guides set, and a genuinely lower bar for what's actually prohibited than most people assume when they hear the phrase "dark pattern" and start second-guessing their entire homepage.

## Where this gets genuinely unresolved, not just unclear

It would be dishonest to present this as a clean, fully-settled line, because it isn't, and pretending otherwise would be its own kind of misreading. There are at least three places where even the people doing this research openly disagree or admit the boundary is still being worked out.

**Pre-selected defaults.** Is a pre-checked "add protection plan" box a dark pattern, or is it just a default that the user can uncheck in one click? The Mathur et al. research treats defaults that benefit the business as worth flagging, but the FTC's own framework doesn't treat every default as automatically illegal — intent, prominence of the uncheck option, and whether the term is material all factor in. Reasonable people, including regulators, land in different places on specific cases.

**"Soft" urgency built on real but minor scarcity.** A business with genuinely limited appointment slots advertising that scarcity accurately isn't deceiving anyone. But the line between "this is factually true" and "this is technically true but engineered to feel more urgent than it is" — showing "only 2 left" when inventory is actually refreshed hourly, for instance — is a judgment call the research acknowledges exists on a spectrum rather than a binary.

**Enforcement consistency.** As the California compliance research found, a rule existing doesn't mean it's applied evenly. A tactic that triggers a lawsuit against a company processing millions of transactions a year may never draw scrutiny on a small regional business's site, not because it's more acceptable there, but because enforcement resources go where the harm is largest. That's not a loophole worth building a business strategy around, but it is a real, honest gap between what's written and what's enforced.

My own view, stated plainly rather than hidden behind hedging: I think the industry conversation spends too much energy on the first two categories — arguing about whether a specific countdown timer or pre-checked box technically crosses a line — and not nearly enough on the much larger, much more common failure, which is simple opacity. Most small-business dark patterns I've seen in practice aren't clever manipulation; they're laziness dressed up as a tactic, copied from a template without anyone asking what it was actually doing to the visitor. That's a different problem than Amazon's, and it deserves a different conversation than the one the FTC's headline-grabbing cases tend to generate.

## Why this actually matters for a site trying to look premium, not just avoid a fine

This connects directly back to the central claim behind premium web design, which is that a visitor's trust is the actual product being sold before anything else is. A dark pattern isn't just a legal risk sitting at the edge of a tiny minority of businesses large enough to draw regulatory attention — it's a direct contradiction of the thing a premium site is supposed to be proving. If the entire argument for investing in design, photography, and pacing is that the website is the first sample of the business's actual standard of care, then a manipulative sign-up flow or an obscured cancellation path is lying about that standard in the most literal, verifiable sense possible.

The research on what happens to trust after a visitor notices manipulation is consistent, even if it isn't always framed in hard numbers the way a conversion study would be. Nielsen Norman Group's own reporting on deceptive patterns frames the trade-off as a timing mismatch between the pattern's benefit and its cost: it treats these tactics as techniques that, as the organization's material on persuasive versus deceptive design makes clear, [nudge users without deception](https://www.nngroup.com/videos/what-makes-a-dark-ui-pattern/) when done honestly, and cross into something that damages the relationship when they don't. The lesson for a business built on reputation and referral — the kind this blog consistently argues is the actual customer for premium design — is that the calculation is lopsided in a way it isn't for a high-volume, low-loyalty retailer. A discount retailer can absorb some trust erosion across a large enough customer base and still come out ahead on the conversion math. A custom builder, a boutique developer, or a high-end service business selling three or four jobs a year off reputation cannot. One visitor who feels tricked by a buried cancellation link or a disguised upsell doesn't just not convert — they become a negative data point in exactly the word-of-mouth network the business depends on.

## A working test, not a checklist copied from a regulator's PDF

Rather than trying to memorize the FTC's four categories or the CCPA's specific regulatory language, a simpler working test holds up well against both: would this design choice survive being explained accurately, out loud, to the visitor it's aimed at? "We put our strongest project first because it's genuinely the most convincing thing we have" survives that test easily. "We made the decline option the same visual weight as the accept option because fewer people noticed it" survives, barely — it's aggressive, but nothing is hidden. "We delayed showing the total price until after we had the card number" does not survive, and neither does "we made the cancel button exist but buried it four screens deep." The common thread in everything that fails isn't persuasion intensity. It's whether the visitor, told the truth about what the design was doing, would feel misled by it anyway.

This is also, not coincidentally, close to the same test that should govern any trust signal on a premium site — the same principle behind preferring real photography over polished stock, or a specific named project over a vague "award-winning" claim. The whole positioning depends on the gap between a business's actual quality and what a stranger can verify about it being as small as possible. A dark pattern widens that exact gap on purpose, for a short-term number, in a way that's now provably reversible in court, demonstrably trackable at scale by researchers, and increasingly regulated by name at the state level.

## Where I could be wrong about this

Two honest caveats are worth stating rather than glossing over. First, regulatory enforcement priorities shift with political administrations, and the aggressiveness of dark-pattern enforcement specifically has already been tied in reporting to a particular FTC leadership era; a future commission could deprioritize this category of case even while the underlying research and state laws remain unchanged. Treating current enforcement intensity as a permanent baseline would be a mistake. Second, the boundary I've drawn here — deception versus persuasion — is clean to describe and genuinely hard to apply consistently in the gray-zone cases described above. Reasonable designers, operating in good faith, will disagree about specific pre-selected defaults or specific urgency framing, and I don't think there's a universal answer that resolves every case cleanly. What the research and enforcement record do make clear is the direction of the error that actually gets punished and actually costs trust: hiding something true, not showing something persuasive.

## Where this actually leaves a website trying to convert honestly

None of this is an argument against building a website that works hard to convert a visitor into a client. It's an argument for being precise about which techniques are doing that job honestly and which ones are borrowing against trust the business hasn't earned the right to spend. The $2.5 billion number attached to Amazon's case is useful mostly as a scale marker, not a threat that applies proportionally to a small business — but the underlying principle it enforces, now written into federal consent-order language and state regulatory text alike, is the same principle that was always true about premium design in the first place: a visitor who feels tricked, even in some small, forgettable way, stops believing everything else the site is trying to tell them. The fix isn't removing persuasion. It's making sure nothing on the page depends on the visitor not noticing something true.
