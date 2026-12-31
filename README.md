# Thomas Sodon

Senior software engineer building AI developer tooling for the enterprise. 20 years in systems where failure is expensive: regulated gaming, HR software and financial payments.

## What I build

- **AI developer tooling.** At Northwestern Mutual I help build the company's custom GitHub Copilot harness and built a general-purpose merge-request review agent on the Copilot SDK. Here on GitHub: Claude Agent SDK and Claude Code tooling.
- **Payment microservices.** TypeScript and Java microservices on Kubernetes, backed by Postgres and DynamoDB on AWS, for transaction history on an enterprise payments platform. I led engineering for its transaction-history system and architected its retry framework.
- **AWS data and serverless.** AWS Data Mesh with Glue, Athena and Terraform, Lambda and SAM event pipelines, resilient API clients.
- **Test and verification systems.** Twelve years building protocol-testing tools at Gaming Laboratories International, then test automation at iCIMS.

## Featured

| Repo | What it is |
|---|---|
| [claude-code-pipeline](https://github.com/thomas-sodon/claude-code-pipeline) | Human-steered Claude Code pipeline: plan, implement test-first, review until clean, open the PR, monitor CI |
| [answerable-ai-review](https://github.com/thomas-sodon/answerable-ai-review) | AI pull-request reviewer that blocks the merge until every finding is fixed, disputed or tracked, built on the Claude Agent SDK. On the [GitHub Marketplace](https://github.com/marketplace/actions/answerable-ai-review) |
| [standing](https://github.com/thomas-sodon/standing) | Lets Calendly users' regular clients book a whole weekly or every-other-week series at once. Free, open source, live at [standing.thomassodon.com](https://standing.thomassodon.com). Not affiliated with Calendly |
| [readonly-api-mcp](https://github.com/thomas-sodon/readonly-api-mcp) | A small MCP server that lets an AI app look up records in a back-office REST API, and can only read. Only the fields you name reach the model |
| [aws-sam-solana-bot](https://github.com/thomas-sodon/aws-sam-solana-bot) | Event-driven AWS SAM webhook processing with a resilient multi-provider RPC client (Solana) |
| [maestro-agent](https://github.com/thomas-sodon/maestro-agent) | Human-gated engineering agent on the Claude Agent SDK: turns issues into human-approved plans and tested pull requests, then fixes or answers review comments and works through merge conflicts; a human merges. Active research project, run so far only on its own code |
| [modernization-pipeline](https://github.com/thomas-sodon/modernization-pipeline) | Claude Code workflows that rebuild an MS Access app as a Django app and test it against reference outputs of the original's queries, with a human approval gate at each stage. Run end to end on one demo so far, [Northwind](https://github.com/thomas-sodon/access-excel-to-django); no client engagement yet |

## Background

BS in Electrical and Electronics Engineering, The College of New Jersey. IEEE-published: *Low-cost Advanced Encryption Standard (AES) VLSI architecture* (2005). SAFe 4 Scrum Master.

## Work with me

About 15 hours a week of freelance work, US Eastern time. Fixed prices, paid upfront by card through Stripe on [thomassodon.com](https://thomassodon.com/#services), with a full refund if the work doesn't match its page and I can't fix it. Quoted work is invoiced through Stripe. Found me on Upwork? Please order there: most of these packages are on [my Upwork profile](https://www.upwork.com/freelancers/~01e732b9a563559cb5).

- **[AI Modernization: your old tools, rebuilt and tested, from $350](https://thomassodon.com/modernize)**: spreadsheets and macros, old desktop databases, tools you've outgrown, or steps done by hand. A fixed-price written review of one tool or workflow, with its risks, your options, where AI could save hours and a price range for a rebuild, or from $750 a fixed quote for the top fix. A rebuild is tested against results recorded from your old tool.
- **[AI model retirement migration, from $350](https://thomassodon.com/model-retirement)**: move one AI feature off a model that's being retired, such as gpt-4o or Claude Opus 4.5. I test it on 20 of your real requests against the old model's answers, live while it still answers or saved after it stops, and send a pull request with a one-flag rollback while the old model still runs.
- **[Spreadsheet or PDF task, from $20](https://thomassodon.com/office-tasks)**: merge files, pull details out of PDFs, or compare lists. No code needed.
- **[Python or TypeScript script, from $50](https://thomassodon.com/#services)**: a script you can run yourself to automate a repetitive task; with tests from $120.
- **[Read-only MCP server for your REST API, from $90](https://thomassodon.com/mcp-server)**: let your AI assistant look up orders, customers or tickets in your own system without being able to change anything. Have an OpenAPI file? For $500 I build 5 to 15 tools from it, with tests showing none of its write calls can get through.
- **[AI pull request review, set up on your repo, from $40](https://thomassodon.com/answerable#help)**: I add answerable-ai-review to your GitHub repository and test it on a real pull request.
- **[30-minute AI agent consult, $49](https://thomassodon.com/#services)**: the design of your agent or AI coding workflow. I'm hands-on with the GitHub Copilot SDK and CLI, OpenAI Codex, the Claude Agent SDK and Claude Code. Book and pay on the site.

Website: [thomassodon.com](https://thomassodon.com) · Email: contact@thomassodon.com

Or support the open-source work: **[pay what you want, from $1](https://buy.stripe.com/6oUaEQ2Rq0dScUyerDebu00)**.

## Elsewhere

- [LinkedIn](https://www.linkedin.com/in/thomas-sodon-02590149) · [X](https://x.com/thomas_sodon) · [Bluesky](https://bsky.app/profile/thomas-sodon.bsky.social) · [Upwork](https://www.upwork.com/freelancers/~01e732b9a563559cb5)
- [Website Screenshot & PDF](https://apify.com/thomas_sodon/website-screenshot-pdf), an Apify Actor that turns web pages into screenshots or PDFs
- [Slack Water](https://thomas-sodon.itch.io/slack-water), a browser puzzle game about the tide
