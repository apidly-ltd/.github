# Apidly

**Apidly is an AI developer platform for building, deploying and serving AI.** Launch GPU servers, run serverless inference endpoints, host LLMs, fine-tune, generate images and video, and use notebooks and rendering, billed per second with no subscription. The platform runs on GPU capacity from independent, verified infrastructure partners across multiple regions.

Built and operated by APIDLY LTD (England and Wales, company no. 17042735). Early-stage and bootstrapped; the product is live at **[apidly.com](https://apidly.com)**.

## What the platform includes

Provisioning and orchestration, scheduling and auto-stop, per-second metering and billing, a serverless autoscaler and endpoint proxy, an HTTPS gateway, templates, a model API, a web console and a REST API. The open-source tools on this page are the official ways to drive it from code.

## Open-source tools

| Repository | What it is |
| --- | --- |
| [apidly-cli](https://github.com/apidly-ltd/apidly-cli) | Command-line tool: deploy and manage servers, endpoints, storage and billing |
| [apidly-js](https://github.com/apidly-ltd/apidly-js) | JavaScript and TypeScript SDK, dependency-free |
| [apidly-python](https://github.com/apidly-ltd/apidly-python) | Python SDK (standard library only), sync and asyncio, function-level serverless |
| [apidly-mcp](https://github.com/apidly-ltd/apidly-mcp) | Model Context Protocol server, read-only by default, with price caps for writes |
| [terraform-provider-apidly](https://github.com/apidly-ltd/terraform-provider-apidly) | Terraform and OpenTofu provider |

All are Apache-2.0 licensed. Until the package registries (npm, PyPI, Terraform Registry) carry first releases, each README has a checksummed download from apidly.com.

## Links

- Website: https://apidly.com
- Documentation and API reference: https://apidly.com/docs
- Changelog: https://apidly.com/changelog
- Contact: hello@apidly.com
- Security reports: see [SECURITY.md](https://github.com/apidly-ltd/.github/blob/main/SECURITY.md)
