<p align="center">
  <img src="assets/banner.png" alt="SEO tools for your AI assistant: ask which Google keywords to go after first, and get a plan" width="860">
</p>

# SEO Tools by TidyInsight

Find out which Google keywords to go after first, inside the AI assistant you already use.

**[Install it](#install-it)** in one or two lines, or **[see what's free](#whats-free-and-what-isnt)** first.

Ask in your own words:

- "Which of these keywords should I go after first?"
- "Find 100 keyword ideas for my bakery in Leeds, England."
- "What could I write about that people already search for? My website is example.com."

You get a short plan: what to target now, what to write, what to skip and why.

## What an answer looks like

> **You:** Which of these keywords should I go after first?
>
> **Your assistant:** Start with these three. Two of them also look easy to rank for.
>
> | Keyword               | Score | What to do | Searches a month | SEO difficulty |
> | --------------------- | ----- | ---------- | ---------------- | -------------- |
> | emergency roof repair | 79    | Target now | 3,600            | 27 (easy)      |
> | metal roof cost       | 75    | Target now | 14,800           | 41 (medium)    |
> | ice dam removal cost  | 74    | Target now | 320              | 11 (easy)      |

_These figures are made up. They come from the free example, about a fictional roofing company._

## Install it

Choose your app, then sign in to Apify when it asks.

| App                                  | What to do                                                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Claude Code                          | Type `/plugin marketplace add DHex3777/seo-tools`, then `/plugin install tidyinsight-seo-tools@tidyinsight`              |
| Codex CLI                            | Run `codex plugin marketplace add DHex3777/seo-tools`, then `codex plugin add tidyinsight-seo-tools@tidyinsight`         |
| Codex in the ChatGPT desktop app     | Open **Plugins**, choose **Add marketplace** next to **+**, enter `DHex3777/seo-tools` and add the plug-in               |
| Gemini CLI                           | Run `gemini extensions install https://github.com/DHex3777/seo-tools`                                                    |
| GitHub Copilot CLI                   | Run `copilot plugin marketplace add DHex3777/seo-tools`, then `copilot plugin install tidyinsight-seo-tools@tidyinsight` |
| Cursor, VS Code, Windsurf and others | Run `npx skills add DHex3777/seo-tools`, then add the address below to the app's MCP settings                            |

**Chat apps such as Claude, ChatGPT, Gemini, Perplexity, Mistral, Grok and Manus:** add this address as a custom connector, then paste in [these instructions](paste-into-any-assistant.md). Here is [where to add it in each app](skills/keyword-checker/references/connect.md#chat-apps) and which plans allow it.

```text
https://mcp.apify.com?tools=tidyinsight/keyword-search-volume
```

**No connector in your app?** The free part still works: paste in [the same instructions](paste-into-any-assistant.md) and your list.

## Check that it works

Ask: "Show me the free example from Keyword Checker." You should get a sample report about a roofing company, with a note that its figures are made up. It costs nothing.

## What's free and what isn't

| Your assistant can                                                                               | Cost                        |
| ------------------------------------------------------------------------------------------------ | --------------------------- |
| Tidy your list, group it into pages and suggest what to write, without search figures            | Free, with no account       |
| Show you the example report, with made-up figures                                                | Free, with an Apify account |
| Get real search volume, cost per click, SEO difficulty, trends and advice for up to 100 keywords | US$0.27                     |
| Do the same for 1,000 keywords                                                                   | US$1.49                     |
| Do the same for 10,000 keywords                                                                  | US$7.56                     |

**Real figures come from [Keyword Checker](https://apify.com/tidyinsight/keyword-search-volume), a paid tool that we sell on Apify, and need a paid Apify plan.** On Apify's free plan you get the example report. This plug-in tells your assistant to state the price and wait for your yes before every paid run.

## Ready-made searches

Each link opens Keyword Checker with the settings filled in. Replace the example with your own keywords or website. Real figures need a paid Apify plan.

- **Plan your pages:** [keyword clustering tool](https://apify.com/tidyinsight/keyword-search-volume/examples/keyword-clustering-tool) and [low-competition keywords](https://apify.com/tidyinsight/keyword-search-volume/examples/low-competition-keyword-finder)
- **Serve one area:** [local keyword research](https://apify.com/tidyinsight/keyword-search-volume/examples/local-keyword-research)
- **Get ideas from a rival's website:** [competitor keyword research](https://apify.com/tidyinsight/keyword-search-volume/examples/competitor-keyword-research)
- **Sell online:** [keyword research for ecommerce](https://apify.com/tidyinsight/keyword-search-volume/examples/keyword-research-for-ecommerce) and [for affiliate marketing](https://apify.com/tidyinsight/keyword-search-volume/examples/keyword-research-for-affiliate-marketing)
- **Run Google Ads:** [PPC keyword research](https://apify.com/tidyinsight/keyword-search-volume/examples/ppc-keyword-research) and [CPC checker](https://apify.com/tidyinsight/keyword-search-volume/examples/cpc-checker)
- **Connect an app or an AI assistant:** [keyword search volume API](https://apify.com/tidyinsight/keyword-search-volume/examples/keyword-search-volume-api) and [SEO MCP tool](https://apify.com/tidyinsight/keyword-search-volume/examples/seo-mcp-keyword-research)

## Your money

- The price depends only on how many keywords you check or ask for. AI search volume adds US$0.27, if you want it.
- Every run is charged, even with the same keywords, so your assistant is told to run each list once.
- Assistants can make mistakes. If your app asks before it uses a tool, keep that switched on.
- You can cap your monthly Apify spending. In Apify Console, open **Billing**, then the **Limits** tab.

## Your privacy

- This plug-in has no code that runs on your computer. It is a set of instructions and one web address.
- You sign in on Apify's own page. We never see your password, your chat or your Apify account.
- When you ask for real figures, your keywords, website and place go through Apify to our data supplier, DataForSEO. It doesn't get your name or account.
- We review searches every week to find mistakes and to spot abuse. We see what was looked up, but not who looked it up. [Read more](https://apify.com/tidyinsight/keyword-search-volume#your-privacy).
- Please don't enter names or other personal details as keywords.

## Good to know

The search figures come from Google Ads. The scores, SEO difficulty and advice are estimates. They help you choose, but they can't promise rankings, visits or sales.

Questions or problems? Open an issue on [the tool's page](https://apify.com/tidyinsight/keyword-search-volume/issues).

This plug-in is made by TidyInsight under the [MIT license](LICENSE). It is independent, and is not affiliated with or endorsed by Google, Apify or the makers of the apps above.
