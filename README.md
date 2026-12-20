# Trading Bot Starter Kit

**A paper-trading bot and research lab, built in public by a non-programmer with AI. Every result is published, wins and losses.**

> Paper (fake) money only. The bot refuses any key that isn't for an Alpaca paper account. This is research and education, not financial advice. Backtests and paper results don't guarantee future results, and trading can lose money.
>
> ## What it is
>
> I'm a photographer, not a programmer. I wanted to know whether a regular person with AI could find a real trading edge, so I re-tested a published day-trading study, then put it live on a paper account. This repo is the kit's home on GitHub: what it does, how the strategy tested, and where to get the latest version.
>
> - **The bot** trades the opening range breakout on "stocks in play" every weekday on an [Alpaca](https://alpaca.markets) paper account. It puts a stop-loss on every buy, re-checks every stop every 5 minutes, only touches its own trades, and closes everything before the bell.
> - - **The research lab** is a backtester with real fees and blind tests, 23 ready-made strategies you can edit as short text files, and a scoreboard.
>   - - **The START HERE guide** covers setup, reading your results, how not to fool yourself, and troubleshooting.
>    
>     - ## The strategy, and how it actually tested
>    
>   - The opening range is a stock's high and low in the first 5 minutes after the 9:30 a.m. ET open. If a stock "in play" (trading far more volume than usual) breaks above that range, the bot buys, with a stop on the other side.
> - A 2024 paper by Zarattini, Barbon and Aziz (*A Profitable Day Trading Strategy for the U.S. Equity Market*, Swiss Finance Institute) reported over 1,600% from 2016 to 2023 on this idea. My re-test on about 80 US stocks, with fees and a blind test, came out much smaller:
> | Test | Result |
| --- | --- |
> | Blind test, long only (2026) | +10.4%, 2,092 trades, profit factor 1.25, worst drop 2.5% |
> | Same rules on random stocks | about -1% |
> | 2024 / 2025 / 2026 | +0.7% / -4.4% / +11.3% |
> | Entering 1 minute late (2026) | +3.5% instead of +10.4% |
>
> It passed the bar I set before testing, but it lost money in 2025. Full write-up: [Opening Range Breakout on Stocks in Play: an honest re-test](https://awesomedogproductions.com/blogs/trading-lab/opening-range-breakout-stocks-in-play-retest).
>
> ## Get the latest release
>
> **[Download the Trading Bot Starter Kit](https://awesomedogproductions.com/products/trading-bot-starter-kit)**, free for now. Every new version is released on the website first, with a write-up of what changed and why:
>
> - **Version 2.0 (Dec 19, 2026):** [What we fixed and why it's fake money only](https://awesomedogproductions.com/blogs/trading-lab/trading-bot-starter-kit-2-what-changed). If you have version 1, please stop using it and switch.
> - - **All release notes and research posts:** [Trading Lab blog](https://awesomedogproductions.com/blogs/trading-lab)
>  
>   - Star or watch this repo, or join the build log below, to hear about new versions.
>  
> - ## Quick start (Mac)
> You need Python 3 and a free Alpaca account with paper trading keys.
>
> 1. Download the latest kit from the link above.
> 2. 2. Double-click **1 Set Up**.
>    3. 3. Double-click **2 Add Alpaca Keys** and paste your **paper** keys.
>       4. 4. Double-click **6 Start Bot**.
>         
>          5. The START HERE guide walks through every step, including what to check after the first trading day.
>         
>       5. **Windows:** Windows files are included, but they haven't been tested on a Windows PC yet. If something breaks, please [open an issue](../../issues).
>    4. ## Never commit your keys
> 3. Your Alpaca keys live in a `.env` file on your own computer. If you put your copy of the kit in git, keep `.env`, logs and reports out of it (this repo's `.gitignore` shows how), and never paste keys into an issue.
> ## Support the research
>
> This project is free and every result is public. It's run by one person in their spare time, so support is what keeps it going.
>
> - **Become a monthly supporter:** [$8.88, $18.88 or $28.88 a month](https://awesomedogproductions.com/products/support-the-research) (choose "Monthly supporter"; cancel anytime). Monthly support pays for the time to keep testing, fixing and publishing. You can also click **Sponsor** at the top of this repo.
> - - **Leave a one-time tip:** same page, choose "One-time purchase."
>   - - **Fund a research round:** want a specific strategy tested and published? [Email me](mailto:awesomedogproductions@gmail.com).
>    
>     - Support doesn't buy trade tips or signals. You get the same public results as everyone else, and my thanks.
>    
>   - ## Follow along
> - - **Every daily result and bot version:** [open research page](https://awesomedogproductions.com/pages/trading-research)
>   - - **Weekly build log by email**, no hype, no trade tips: [sign up](https://awesomedogproductions.com/pages/trading-research#research-signup)
>     - - **Release notes:** [Trading Lab blog](https://awesomedogproductions.com/blogs/trading-lab)
>      
>       - ## License
>      
>     - © 2026 Jake Zane, Awesome Dog Productions. The kit is free to download and use for your own research and learning. Please don't resell or redistribute it; link to the [kit page](https://awesomedogproductions.com/products/trading-bot-starter-kit) instead.
>   - ---
>
> By Jake Zane ([Awesome Dog Productions](https://awesomedogproductions.com)), written with Claude, an AI assistant made by Anthropic.
> 
