# XNS Storage plugin for Claude

A Claude Code plugin marketplace for XNS S3-compatible cloud object storage.

XNS has two plans, and Claude asks which one you want:

- XNS Flow: $12.00 per TB per month (1 TB = 1024 GB). Unlimited downloads. No request fees. 30-day minimum retention, no early-delete fee. Downloads are unlimited for ordinary use. If one account's traffic ever puts service to other customers at risk, we'll contact you and may limit it.
- XNS Hold: $6.00 per TB per month (1 TB = 1024 GB), with a 100 GB free tier for new accounts. Downloads are free up to 1x the data you store each month. 30-day minimum retention, no early-delete fee.

Choose XNS Flow for data you read often, such as AI agents and RAG. Choose XNS Hold for backups, archives and trying XNS out.
See [xns.tech/pricing](https://xns.tech/pricing) for pricing and
[xns.tech/ai-agent-storage](https://xns.tech/ai-agent-storage) for XNS Flow.

It holds two plugins:

- [`plugin/`](./plugin): `xns-storage`, two skills that explain XNS Storage and its plans and
  guide the set-up and day-to-day use. It runs nothing. Full documentation in
  [plugin/README.md](./plugin/README.md).
- [`connector/`](./connector): `xns-relayer`, the XNS Relayer MCP server that runs on your
  computer and gives Claude the tools, with the skills that drive them. Details in
  [connector/README.md](./connector/README.md).

## Install

In Claude Code, run these commands in order:

```text
/plugin marketplace add xns-cloud/xns-storage-plugin
/plugin install xns-storage@xns-cloud
/plugin install xns-relayer@xns-cloud
```

If you installed XNS Storage from the Claude plugin directory, skip the second command.
Then say: set up XNS storage

Requirements: Docker Engine with the compose plugin
([install](https://docs.docker.com/engine/install/)) and Node.js 24
([download](https://nodejs.org/en/download)).

## Support and security

Support: <https://github.com/xns-cloud/xns-storage-plugin/issues> or <https://xns.tech>.
Report security issues to support@xns.tech.

## License

Apache-2.0 © SCP Corp. See [LICENSE](./LICENSE).
