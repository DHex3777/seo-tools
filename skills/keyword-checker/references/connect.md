# Connecting Keyword Checker

Read this when the tool `tidyinsight--keyword-search-volume` isn't available, or when the user asks how to set it up. Apps change their menus often, so if a step looks different, open the guide linked next to it.

The address is the same for every app. It gives the assistant this one tool, plus what it needs to read the results, and not the rest of the Apify Store:

```text
https://mcp.apify.com?tools=tidyinsight/keyword-search-volume
```

The user signs in to Apify on Apify's own page. **Never ask for a password or API token in the chat.** Real figures also need a paid Apify plan.

## If the plug-in is installed but not signed in

| App                             | How to sign in                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------- |
| Claude Code                     | Type `/mcp`, choose `tidyinsight` and sign in                                   |
| Codex                           | Run `codex mcp login tidyinsight`                                               |
| Gemini CLI                      | Type `/mcp auth tidyinsight`                                                    |
| Grok Build CLI                  | Type `/mcps`, choose `tidyinsight` and press `i`                                |
| VS Code                         | Choose **Allow** when VS Code asks to sign in, then finish in the browser       |
| Cursor (now Grok Build desktop) | In settings, open **Tools & MCPs** and choose **Connect** next to `tidyinsight` |

## Chat apps

| App                      | Where to add the address                                                                                 | Who can use it                                        | Guide                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Claude                   | [Connectors](https://claude.ai/customize/connectors) > **Add** > **Add custom connector**                | Every plan. The free plan allows one custom connector | [Claude](https://support.claude.com/en/articles/11175166)                                                |
| ChatGPT                  | **Plugins** > **+** > **Add custom MCP server**                                                          | Depends on the plan, so check the guide               | [OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)          |
| Gemini                   | On gemini.google.com: **Settings** > **Connected Apps** > **Add a custom app**                           | Adults in the US with a personal Google account       | [Google](https://support.google.com/gemini/answer/17209137)                                              |
| Perplexity               | **Plugins** > **Add custom** > **Add MCP connector** > **Remote**, with OAuth                            | Pro, Max and Enterprise                               | [Perplexity](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) |
| Mistral                  | **Connectors** > **Add Connector** > **Custom MCP Connector**                                            | An administrator has to add it                        | [Mistral](https://docs.mistral.ai/le-chat/knowledge-integrations/connectors/mcp-connectors)              |
| Grok                     | [Connectors](https://grok.com/connectors) > **Add Connector** > **Other**                                | On team plans, an admin adds it first                 | [xAI](https://docs.x.ai/grok/connector-management)                                                       |
| Manus                    | **Settings** > **Connectors** > **Add connectors** > **Custom MCP** > **Direct configuration**           | Every plan                                            | [Apify](https://docs.apify.com/integrations/manus)                                                       |
| Microsoft Copilot Studio | **Tools** > **Add a tool** > **New tool** > **Model Context Protocol**, with OAuth and dynamic discovery | People who build agents in Copilot Studio             | [Microsoft](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent) |

## Any other app that supports MCP

Add a remote server with the address above, the transport "streamable HTTP" and OAuth sign-in. Many apps read a file like this:

```json
{
  "mcpServers": {
    "tidyinsight": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=tidyinsight/keyword-search-volume"
    }
  }
}
```

## If the app is connected to all of Apify

The assistant then has a general tool named `call-actor`. Use it with the Actor `tidyinsight/keyword-search-volume`. Put the settings in `input`, but keep `waitSecs` out of it. This tool also accepts a spending limit, so always set one: `callOptions.maxTotalChargeUsd`, at the price you stated plus $0.05. The report itself never costs more than its price.

## If the app can't connect to anything

Sort the list for free (step 2). The user can also run the tool on its own page, <https://apify.com/tidyinsight/keyword-search-volume>, and paste the results into the chat.
