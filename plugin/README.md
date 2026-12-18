# XNS Storage

XNS Storage is S3-compatible cloud object storage. A small gateway, the Relayer, runs in Docker
on your own machine, which gives you control, privacy and a say in where your data lives; it
speaks S3 locally and spreads your data across a network of independent storage hosts. Any tool
that speaks S3 works with it, and you choose the storage hosts by region or durability. This
plugin teaches Claude how XNS Storage works, so you can ask which plan fits, be walked through
set-up, and get the settings that point your backup and developer tools at your storage.

## What it does

- **Explains XNS Storage and its plans**: one plan with a free tier and one with unlimited
  egress, what each costs, and which one fits backups, archives or data you read often.
- **Walks you through set-up**: creating your account, starting the Relayer, linking it to
  your account, checking that a first bucket works, and then choosing storage hosts by region
  or durability.
- **Points your tools at it**: the S3 endpoint and settings for the AWS CLI, boto3, rclone,
  restic and backup software, with a key type made for immutable backups.
- **Helps day to day**: settings, restarts, configuration backups, and what to check when
  something stops working.

## Use it

Add the plugin from **Plugins** in Claude, then ask in your own words. The set-up guide on the
XNS website has the exact steps for each stage. Claude explains each one and helps when one
goes wrong.

You stay in charge of your account. You create it, choose the plan and add any payment method
yourself, in your browser, on the XNS website. Claude never sees your password or your card.

## Example prompts

- "What is XNS Storage, and which plan fits nightly backups of about 2 TB?"
- "Walk me through setting up XNS Storage on this machine."
- "Point rclone at my XNS Relayer."
- "Show me how to reach my XNS Relayer's S3 endpoint from boto3."
- "My S3 tool cannot reach my XNS Relayer. What should I check?"

## Plans

- XNS Flow: USD 12.00 per TB per month (1 TB = 1024 GB). Unlimited egress, with no fee for
  reading your data back. No request fees. 30-day minimum retention, no early-delete fee.
  Egress is unlimited for ordinary use. If one account's traffic ever puts service to other
  customers at risk, we'll contact you and may limit it.
- XNS Hold: USD 6.00 per TB per month (1 TB = 1024 GB), with a 100 GB free tier for new
  accounts. Egress is free up to 1x the data you store each month. 30-day minimum retention,
  no early-delete fee.

Choose XNS Flow for data you read often, such as AI agents and RAG. Choose XNS Hold for
backups, archives and trying XNS out. The pricing page on the XNS website holds the current
terms.

## What's inside

- **Skill `set-up-xns-storage`**: what XNS Storage is, the plans, and the set-up from account
  to a first working bucket.
- **Skill `use-xns-storage`**: pointing S3 tools at the Relayer, and day-to-day changes.

## What this plugin runs and sends

Nothing. This plugin is two skills: text that tells Claude how XNS Storage is set up and used.
It runs no program, starts no server and sends nothing.

## Optional connector

XNS also publishes an open source connector for Claude Code and Cowork, named `xns-relayer`.
With it, Claude can run the set-up and the day-to-day changes on your computer for you. The
connector is separate from this plugin, and the plugin works without it. The XNS website
describes the connector, and its own guide lists what it runs and sends.

## Privacy

This plugin collects nothing. The XNS privacy policy and terms of service, linked from the
plugin's listing, cover your XNS account and the storage service.

## Security

Send a security report to XNS support through the XNS website, not to a public page.

## Support

Questions about the plugin go to its page on GitHub. Questions about your account or your
Relayer go to XNS support on the XNS website. The XNS website also has a troubleshooting page.
