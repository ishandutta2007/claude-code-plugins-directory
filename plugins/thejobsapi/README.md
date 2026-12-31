# The Jobs API

Use the [Jobs API](https://thejobsapi.com) plugin to search a daily sample of 500 US postings and inspect the original employer links. The sample needs no account. Full search requires an API key and uses your account allowance.

## Install in Claude Code

```text
/plugin marketplace add thejobsapi/skills
/plugin install thejobsapi@thejobsapi-skills
```

Start a new session in a local workspace with Python 3.10 or later. Review the [source and setup instructions](https://github.com/thejobsapi/skills) before running scripts.

## Try it

> Use thejobsapi in sample mode. Show up to five remote roles with the title, employer and original application URL. Tell me when the sample refreshed.

> Using only those results, separate hourly rates from annual salaries. Show how many postings list no pay and keep any open-ended ranges separate.

A rotating sample can change between calls. Save the first result for the comparison. If the sample has no matches, say so and ask before switching to a live account.

## Check the sample independently

From a local checkout of the plugin repository, run:

```sh
python3 skills/thejobsapi/scripts/search.py --remote --limit 5
```

For a client that only needs tool calls, see the [MCP setup guide](https://thejobsapi.com/docs/mcp).
