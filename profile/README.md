![Apidly: build, deploy and serve AI](./apidly-org-banner.png)

# Apidly

**Apidly is an AI developer platform for building, deploying and serving AI.** Launch GPU servers, run serverless inference endpoints, host LLMs, fine-tune, generate images and video, and use notebooks and rendering, billed per second with no subscription.

Built and operated by APIDLY LTD (England and Wales, company no. 17042735). Early-stage; the product is live at **[apidly.com](https://apidly.com)**.

![An apidly CLI session: init, plans, deploy and ssh](./cli-session.svg)

![The Apidly command-line tool: apidly --help and apidly plans --help](./apidly-cli-terminal.png)

## What the platform includes

Provisioning and orchestration, scheduling and auto-stop, per-second metering and billing, a serverless autoscaler and endpoint proxy, ready-made templates, a web console and a REST API. The open-source tools on this page are the official ways to drive it from code.

## Open-source tools

| Repository | What it is |
| --- | --- |
| [apidly-cli](https://github.com/apidly-ltd/apidly-cli) | Command-line tool: deploy and manage servers, endpoints, storage and billing |
| [apidly-js](https://github.com/apidly-ltd/apidly-js) | JavaScript and TypeScript SDK, dependency-free |
| [apidly-python](https://github.com/apidly-ltd/apidly-python) | Python SDK (standard library only), sync and asyncio |
| [apidly-mcp](https://github.com/apidly-ltd/apidly-mcp) | Model Context Protocol server, read-only by default, with price caps for writes |
| [terraform-provider-apidly](https://github.com/apidly-ltd/terraform-provider-apidly) | Terraform and OpenTofu provider |
| [apidly-examples](https://github.com/apidly-ltd/apidly-examples) | 16 runnable examples |
| [setup-apidly](https://github.com/apidly-ltd/setup-apidly) | GitHub Action: `uses: apidly-ltd/setup-apidly@v1` |
| [gpu-budget-desk](https://github.com/apidly-ltd/gpu-budget-desk) | Open agentic website, live at [apidly-ltd.github.io/gpu-budget-desk](https://apidly-ltd.github.io/gpu-budget-desk/) |

All are Apache-2.0 licensed. Each README has a checksummed download from apidly.com, and releases are on GitHub. Every code repository runs CodeQL and OpenSSF Scorecard; the MCP server is listed in the official MCP Registry (io.github.apidly-ltd/apidly-mcp).

## Links

- Website: https://apidly.com
- Documentation and API reference: https://apidly.com/docs
- Changelog: https://apidly.com/changelog
- Contact: hello@apidly.com
- Security reports: see [SECURITY.md](https://github.com/apidly-ltd/.github/blob/main/SECURITY.md)
