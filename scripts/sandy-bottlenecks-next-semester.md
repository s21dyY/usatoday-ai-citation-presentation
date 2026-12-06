# Script: Limitations and Next steps (Sandy)

Slides 28–29 (about 1.5 minutes) and 32–33 (about 1.5 minutes), read aloud at a normal pace. Text in *[brackets]* is a stage note, not something to say. Words in **bold** are the labels on the slide, so say them as you reach each one.

---

## Slide 28: Part 4 section slide (about 5 sec)

> Thanks, *[Charlie/Yuxian]*. Next, the limitations of our measurement.

*[Click to slide 29.]*

## Slide 29: Limitations (about 1 min 20 sec)

> We did not have API access. So we collected every answer through an automated browser, using ChatGPT in guest mode, which means logged out. As Michael showed, that kept the run free and fast. It also has three consequences.
>
> First, **fragile capture**. Our code reads the sources from ChatGPT's web page. When ChatGPT changes that page, the code has to be rewritten. And when a source is missed, a copy goes uncounted. So the rates you saw are lower bounds.
>
> Second, **rate limits**. ChatGPT often limits guest browsers. The pipeline retries and replaces them, so a run of 2,400 stories finishes in about three hours. But that needs 20 to 25 browsers on one computer. The free service that writes our questions is also capped, at about 1,200 to 1,500 questions a day, so questions for 4,000 stories take about three days.
>
> Third, **limited coverage**. ChatGPT has about 900 million weekly users, and logged-out users are a minority of them. We also could not test other AI tools.
>
> So our ask is **API keys and accounts**. With the API, answers and sources come back as clean data, with no browser to maintain. With accounts, we can test what logged-in users see.
>
> Edison will now go through our recommendations.

---

## Slide 32: Part 6 section slide (about 5 sec)

> *[After Edison's recommendations]* Thanks, Edison. Last, the next steps for this analysis.

*[Click to slide 33.]*

## Slide 33: Next steps (about 1 min 20 sec)

> We see three extensions. For each one, the left side is what we do now, and the right side is what comes next.
>
> First, **source**. Now, we check whether ChatGPT read a copy of our story. Next, identify the main source behind each answer: was it USA TODAY's reporting, a partner copy, or another publisher?
>
> Second, **AI tools**. Now, we test ChatGPT in guest mode. Next, Google AI Overviews, the AI summary at the top of Google search results. Most of USA TODAY's reach comes through search, and Pew found that only 1% of people click a link inside that summary. So that is where the same question matters most.
>
> Third, **cadence**. Now, we have one backfill of 2025 and 2026 stories. Next, run the pipeline daily and report the trend each month, so USA TODAY can see changes as they happen.
>
> The pipeline and its instructions are on GitHub, so this work can continue from where we stopped.
>
> *[Hand over to Edison for the thank-you slide.]* Back to Edison to close.

---

## Q&A prep

**"You only tested guest mode. Are the findings still valid?"**
We expect so. USA TODAY's block applies to ChatGPT's bots, not to the user, so logging in should not change which pages ChatGPT can read. One industry study (AdLift) also found logged-in and logged-out answers named the same brands about 90% of the time. But nobody has tested this for news citations, so it is the first thing to confirm with accounts.

**"Why are your rates lower bounds?"**
We only count a copy when we capture it in ChatGPT's source list. When the capture fails, a copy that was there is not counted. So the real rates can be higher, not lower.

**"Why not use the API instead of a browser?"**
We would. It is faster and returns sources as data. One caution: API answers may differ from what a reader sees on chatgpt.com, so the same stories should be run both ways and compared.

**"Why Google AI Overviews and not Perplexity or Copilot?"**
Search is where most of USA TODAY's reach comes from, and the AI summary appears above the links. The other tools are worth testing too once accounts are available; the pipeline already has code for logged-in ChatGPT and Perplexity.

**"What does 'main source' mean?"**
Today we know a copy was among the pages ChatGPT read. We do not yet know which page the answer relied on most. The next step compares each answer with every page ChatGPT read and picks the closest match.

**"Why not check our server logs?"**
That is recommendation 5. Logs show which usatoday.com pages AI bots request. Our data shows what readers see, including copies on Yahoo and AOL that never reach USA TODAY's servers. The two views complement each other.

**"Why is the count zero?"**
See Appendix C (slide 37).

## Sources for the numbers

- 900M weekly users, logged in only: TechCrunch, "ChatGPT reaches 900M weekly active users," Feb 27, 2026.
- Logged-out users are a minority: Chatterji et al., "How People Use ChatGPT," OpenAI and NBER working paper, Sep 2025.
- 1% click a link inside an AI summary: Pew Research Center, Jul 22, 2025.
- Most reach comes through search: Project background slide (slide 5).
- About 90% overlap logged in vs. logged out: AdLift, "Logged In or Logged Out: Do AI Platforms Choose Different Brands to Recommend?" (industry study; Q&A only, not on a slide).
- 2,400 stories in about 3 hours (2.3 and 3.4 hours in two runs), 20–25 browsers: Michael's slide 10 and its notes.
- 1,200–1,500 questions a day: the `ai-search` pipeline README.
