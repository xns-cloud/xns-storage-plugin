# XNS Storage plugin for Claude

S3-compatible cloud object storage from XNS: $6 or $12 per TB a month, set up by your AI assistant. The $6 plan: $6.00 per TB per month (1 TB = 1024 GB), with a 100 GB free tier for new accounts. 30-day minimum retention, no early-delete fee. The $12 plan: $12.00 per TB per month (1 TB = 1024 GB). Unlimited egress, with no fee for reading your data back. No request fees. 30-day minimum retention, no early-delete fee. Egress is unlimited for ordinary use. If one account's traffic ever puts service to other customers at risk, we'll contact you and may limit it. Choose the $6 plan for backups, archives and trying XNS out. Choose the $12 plan for data you read often, such as AI agents and RAG. A small gateway, the Relayer, runs in Docker on your own machine, which gives you control, privacy and a say in where your data lives; it speaks S3 locally and spreads your data across a network of independent storage hosts. Use it as cloud storage for backups and developer tools.

## What it does

- **Sets up storage from a conversation**: Claude checks your machine, helps you create an XNS
  account, sets up the Relayer, links it to your account and confirms that storage works.
- **Lets you choose where your data lives**: pick storage hosts by region or durability.
- **Points your tools at it**: the S3 endpoint and settings for the AWS CLI, boto3, rclone,
  restic and backup software.
- **Runs it day to day**: health checks, settings, restarts and configuration backups.

Your part is four browser steps: sign up, click one email link, confirm one claim (adding a
card if the page asks for one) and sign in to the Relayer dashboard. Claude never sees your
password.

## Use it

Add it from **Plugins** in Claude.

1. Add this plugin. It holds the instructions.
2. Add the XNS Relayer connector, a separate plugin named `xns-relayer` that runs on your
   computer and gives Claude the tools. Its guide is the documentation link on this plugin's
   directory listing, also kept in the `connector` folder of the plugin's GitHub repository,
   `xns-cloud/xns-storage-plugin`.
3. Say: set up XNS storage

In Claude chat on the web or on a phone the XNS tools cannot load, because they run only on a
computer. There the plugin explains XNS and points to the connector guide for a computer with
Docker and Node.js 24, in Claude Code or Cowork.

## What's inside

- **Skill `set-up-xns-storage`**: the onboarding sequence from sign-up to a verified bucket.
- **Skill `use-xns-storage`**: pointing S3 tools at the Relayer and day-to-day changes.

The connector, in its own plugin `xns-relayer`, is the XNS Relayer MCP server: open source,
with 15 tools for set-up, sign-in, health checks, settings, restarts and configuration
backups. Its guide says how to add it and what it runs and sends.

## Requirements

- Docker Engine with the compose plugin, on the machine where Claude runs the tools
- Node.js 24 or newer
- Ports 8888, 9000 and 9443 free, and at least 10 GB of free disk

## Example prompts

- "Set up XNS storage." Claude runs the `set-up-xns-storage` skill: prerequisites check,
  sign-up, Relayer set-up, claim, and a verified bucket.
- "Check that my Relayer is healthy." Claude calls `check_relayer_health`.
- "Show which Relayer settings I can change, then restart it if one needs a restart." Claude
  calls `describe_settings`, `update_settings` and `restart_service`.
- "Point rclone at my Relayer." Claude uses the `use-xns-storage` skill to give the S3
  endpoint and remote settings.
- "List my Relayer configuration backups." Claude calls `manage_backups`.

## What this plugin runs and sends

Nothing. This plugin is two skills: text that tells Claude how to set up and use XNS storage.
It runs no program, starts no server and sends nothing. The connector does that work, and its
guide lists every program it runs and every place it sends data.

## Privacy

The plugin's listing links the XNS privacy policy and terms of service. The connector collects
no telemetry, analytics or crash reports.

## Security

Report a security issue privately to XNS support. The contact is in the connector guide and on
the XNS website, both linked from this plugin's listing.

## Support

Open an issue in the plugin's GitHub repository, linked from its listing. Troubleshooting for
the connector is in its guide.
