# Episode 12: Stockholders' Equity and Earnings Per Share

[HOST]: Welcome back to CPA FAR Prep. I'm your host, and with me as always is Professor Matilda Reyes, CPA and former Big Four audit manager. Matilda, this is a big one — we're closing out Series 3, Liabilities and Equity, today.

[EXPERT]: That's right! [laughs] We started this series with current liabilities and contingencies, moved through bonds, then leases, and today we finish with stockholders' equity and earnings per share. And I have to warn our listeners right up front — diluted EPS is consistently one of the most-missed calculations on the entire FAR section.

[HOST]: That's a strong claim. What makes it so hard?

[EXPERT]: It's not that any single piece is conceptually difficult — it's that you have to combine TWO completely different mechanisms into one final number. Stock options use something called the treasury stock method. Convertible bonds use something called the if-converted method. And on top of that, you have to figure out which securities even belong in the calculation, because some of them can actually be excluded.

[HOST]: Excluded? Why would you exclude a security from the EPS calculation?

[EXPERT]: Because of something called antidilution — we'll get there, I promise. But let's build up to it properly. First, let's cover the equity side of the balance sheet, because EPS is calculated FROM figures on that statement.

[HOST]: Sounds good. Let's start with basics — issuing stock.

[EXPERT]: When a company issues common or preferred stock, the cash or other consideration received gets split between two accounts: the par value goes into the common stock — or preferred stock — account, and anything above par value goes into additional paid-in capital. Straightforward enough. Now here's one that trips people up: treasury stock.

[HOST]: Treasury stock — that's when a company buys back its own shares, right?

[EXPERT]: Exactly. And here's the key exam point: treasury stock is recorded at COST under the predominant method — the cost method — and it's a CONTRA-EQUITY account. That means it REDUCES total stockholders' equity. It is absolutely NOT an asset, even though the company is technically "buying" something. Candidates sometimes want to treat it like an investment asset, and that's wrong — it just shrinks equity.

[HOST]: Got it — a subtraction within equity, not an asset on the other side of the balance sheet. What about dividends?

[EXPERT]: Cash dividends reduce retained earnings at the point of DECLARATION, not payment. Stock dividends are different — they reclassify an amount from retained earnings into common stock and additional paid-in capital, but total stockholders' equity doesn't change at all; you're just moving dollars between equity sub-accounts.

[HOST]: Now, preferred stock — I know there are some important distinctions there for the exam.

[EXPERT]: Two big ones. First: cumulative versus noncumulative. With CUMULATIVE preferred stock, if the company skips a dividend in a given year, that unpaid amount doesn't disappear — it accumulates as "dividends in arrears," and the company must pay ALL of it before paying anything to common shareholders in a future year. With NONCUMULATIVE preferred stock, a skipped dividend is just gone — forfeited permanently, no catch-up required.

[HOST]: So cumulative preferred stock is much more protective of the shareholder.

[EXPERT]: Exactly. Second distinction: participating versus nonparticipating. Nonparticipating preferred stock is capped — it only ever gets its stated dividend rate, nothing more. Participating preferred stock can share in ADDITIONAL distributions beyond its stated rate, under conditions specified in the stock agreement — essentially getting a piece of the upside alongside common shareholders.

[HOST]: Okay, now let's get into EPS. What's the basic formula?

[EXPERT]: Basic EPS equals net income, minus preferred dividends, divided by weighted-average common shares outstanding. And here's the nuance that ties directly back to what we just covered: for CUMULATIVE preferred stock, you subtract the CURRENT YEAR'S preferred dividend whether or not it was actually declared — because it's owed regardless. For NONCUMULATIVE preferred stock, you only subtract it if it was ACTUALLY declared during the year.

[HOST]: That's a subtle but important distinction — cumulative always reduces the numerator for the current year; noncumulative only if declared.

[EXPERT]: Exactly, and that's a favorite exam trap — testing whether you know cumulative dividends reduce EPS even when the company skipped paying them.

[HOST]: Okay, let's build toward diluted EPS. Start with the treasury stock method for options.

[EXPERT]: Here's the logic. The treasury stock method assumes that at the beginning of the period — or the issuance date, if later — all in-the-money options are exercised. The company receives cash proceeds equal to the number of options times the exercise price. Then, we assume the company uses those proceeds to hypothetically buy back its OWN shares, at the AVERAGE market price for the period. The number of shares repurchased will be LESS than the number of options exercised — as long as the exercise price is below the average market price — and that NET difference, the incremental shares, gets added to the diluted EPS denominator.

[HOST]: So the numerator doesn't change at all for options — it's purely a denominator effect?

[EXPERT]: Exactly right, for stock options there's no earnings adjustment — just additional shares in the denominator. Now, convertible securities work differently. The if-converted method assumes the convertible bond, or convertible preferred stock, converts into common shares at the beginning of the period. You add the "as-if-converted" shares to the denominator, AND you adjust the numerator — for convertible bonds, you add BACK the after-tax interest expense the company would have paid on the bonds, since if they'd converted, that interest never would have been incurred. For convertible preferred stock, you'd eliminate the preferred dividend from the numerator instead.

[HOST]: So convertibles touch BOTH the numerator and the denominator, but options only touch the denominator?

[EXPERT]: That's the key structural difference between the two methods, yes.

[HOST]: You mentioned antidilution earlier. When does a security get excluded?

[EXPERT]: The rule is simple in concept: a potential common share is only included in diluted EPS if including it makes EPS GO DOWN — that's dilutive, by definition, it dilutes existing shareholders' claim on earnings. If including a security would make EPS go UP, that security is antidilutive, and GAAP requires you to EXCLUDE it entirely from the calculation. You never round toward a worse-for-the-company number; the rule protects against inflating the apparent dilution.

[HOST]: Let's put real numbers to all of this. Can we build a full example?

[EXPERT]: Let's do it — this is the centerpiece of today's episode. Here are our facts: net income of $500,000. Noncumulative preferred stock with $40,000 of dividends actually declared during the year. Weighted-average common shares outstanding of 200,000. Then we have two potentially dilutive securities: 20,000 stock options with a $25 exercise price, and the average market price for the year was $40. And $1,000,000 of 6% convertible bonds, convertible into 40,000 common shares, with a 25% tax rate.

[HOST]: Okay, let's start with basic EPS.

[EXPERT]: Basic EPS: net income $500,000, minus preferred dividends $40,000, equals $460,000. Divide by 200,000 weighted-average shares. $460,000 divided by 200,000 equals $2.30 basic EPS.

[HOST]: Got it — $2.30 basic. Now the options, using the treasury stock method?

[EXPERT]: Step one: proceeds from assumed exercise. 20,000 options times the $25 exercise price equals $500,000 in assumed proceeds. Step two: use those proceeds to hypothetically repurchase shares at the average market price of $40. $500,000 divided by $40 equals 12,500 shares repurchased. Step three: the incremental shares are the difference — 20,000 options exercised, minus 12,500 shares repurchased, equals 7,500 incremental shares added to the denominator.

[HOST]: And since the exercise price, $25, is below the average market price, $40, that confirms the options are "in the money" and dilutive?

[EXPERT]: Exactly — that's the qualifying condition for the treasury stock method to even apply. If the exercise price were ABOVE the average market price, exercising would be irrational, and those options would simply be excluded as antidilutive from the start.

[HOST]: Now the convertible bonds, using the if-converted method?

[EXPERT]: Step one: the numerator adjustment. The bonds have a $1,000,000 face value at a 6% coupon rate, so annual interest expense is $60,000. If the bonds converted, that $60,000 of interest would disappear — but we have to add it back NET OF TAX, since the company would also lose the tax deduction on that interest. After-tax interest addback: $60,000 times, one minus the 25% tax rate — so $60,000 times 0.75 — equals $45,000. Step two: the denominator adjustment is simply the 40,000 shares the bonds convert into, added directly, no proceeds calculation needed like with options.

[HOST]: So now we combine everything into the diluted EPS numerator and denominator?

[EXPERT]: Let's do it. Diluted numerator: start with the basic EPS numerator, $460,000, and add the after-tax interest addback of $45,000. $460,000 plus $45,000 equals $505,000. Diluted denominator: start with 200,000 weighted-average shares, add the 7,500 incremental option shares, add the 40,000 as-if-converted bond shares. $200,000 — sorry, 200,000 shares, plus 7,500, plus 40,000, equals 247,500 total diluted shares.

[HOST]: And diluted EPS is the diluted numerator over the diluted denominator?

[EXPERT]: $505,000 divided by 247,500 equals $2.04 diluted EPS, rounding to the nearest cent.

[HOST]: So we went from $2.30 basic EPS down to $2.04 diluted EPS. That confirms both securities were dilutive, right? Since EPS dropped?

[EXPERT]: Exactly — and that's a great final sanity check. If you ever compute a "diluted" EPS that's HIGHER than basic EPS, stop immediately — you've made an error somewhere, likely by including an antidilutive security that should have been excluded, or a math mistake in the addback. Diluted EPS should never exceed basic EPS by definition.

[HOST]: That's a great rule of thumb to catch mistakes. Let's do a quick MCQ to reinforce the concepts before we wrap up.

[EXPERT]: Let's do it.

[HOST]: "Iris Corp has cumulative preferred stock outstanding, with an annual dividend requirement of $50,000. During the current year, Iris declared no dividends of any kind. Net income for the year was $300,000, and weighted-average common shares outstanding were 100,000. What is basic EPS?

A) $3.00, because no dividends were declared, so nothing is subtracted from net income.
B) $2.50, because the $50,000 cumulative preferred dividend requirement is subtracted regardless of declaration.
C) $3.50, because the preferred dividend should be added back to net income.
D) Cannot be calculated because no dividends were declared."

[EXPERT]: Let's eliminate. Option A assumes that since nothing was declared, nothing gets subtracted — but that's the noncumulative rule, not cumulative. This preferred stock is explicitly cumulative, so eliminate A. Option C says add the dividend back to net income — that's backwards; you always subtract preferred dividends when computing EPS for common shareholders, never add them. Eliminate C. Option D says it can't be calculated — that's simply false, EPS is calculable regardless of whether dividends were declared, especially for cumulative stock where the amount is fixed and known. Eliminate D.

[HOST]: So that leaves B — $2.50, because the cumulative dividend requirement is subtracted regardless of whether it was actually declared.

[EXPERT]: Exactly right. Let's verify the math: $300,000 net income, minus $50,000 cumulative preferred dividend requirement, equals $250,000. Divide by 100,000 weighted-average shares: $250,000 divided by 100,000 equals $2.50. That confirms B.

[HOST]: Great, that locks in the cumulative-dividend rule with real numbers. Let's wrap up the episode, and honestly, the whole series. What are the big takeaways?

[EXPERT]: Four things. First: treasury stock is a contra-equity account recorded at cost — it reduces total equity and is never an asset. Second: cumulative preferred dividends reduce the basic EPS numerator for the current year whether declared or not; noncumulative dividends only reduce it if actually declared. Third: the treasury stock method handles options and warrants by adding incremental shares to the denominator only, based on assumed proceeds and average market price; the if-converted method handles convertibles by adjusting BOTH the numerator, through an after-tax interest or dividend addback, AND the denominator. And fourth: only include a security in diluted EPS if it's actually dilutive — if it would increase EPS, it's antidilutive and gets excluded.

[HOST]: Great summary, and what a series — current liabilities through equity and EPS. What's coming up next?

[EXPERT]: We're moving into Series 4, and Episode 13 kicks it off with Revenue Recognition — the five-step model under ASC 606. That's Gleim Study Unit 4.1. It's one of the most heavily tested topics in all of FAR, covering how companies identify performance obligations, allocate transaction price, and recognize revenue as those obligations are satisfied. If you thought EPS was calculation-heavy, revenue recognition brings its own set of judgment calls and multi-step problems.

[HOST]: Sounds like another episode to bring a pencil for. What's the homework to close out Series 3?

[EXPERT]: Open Gleim Study Unit 3.4 and work through the MCQs with four themes in mind: preferred stock features, especially cumulative versus noncumulative; the basic EPS formula and how the preferred dividend adjustment works; the treasury stock method for options; and the if-converted method plus the antidilution test for convertible securities. Practice building at least two or three full diluted EPS calculations by hand — that repetition is what makes the mechanics stick.

[HOST]: Perfect. Listeners, the show notes have links to ASC 505 on equity and ASC 260 on earnings per share, and the cheat sheet has the complete worked diluted EPS example we built today, laid out table by table. Until next time — remember, diluted EPS should never be higher than basic EPS. See you in Episode 13, as we start Series 4 with revenue recognition!
