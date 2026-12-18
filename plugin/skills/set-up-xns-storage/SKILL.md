---
name: set-up-xns-storage
description: Guide someone through getting started with XNS Storage, the S3-compatible cloud object storage service from XNS. Covers what XNS Storage is, which XNS plan fits, creating the account, starting the Relayer gateway on the user's own machine, linking it to the account, checking that storage works and then choosing where the data lives. Use when the user asks what XNS Storage is, which XNS plan to pick, whether XNS fits backups, archives or storage for AI agents, or asks to set up XNS Storage or an XNS Relayer.
---

# Set up XNS Storage

XNS Storage is S3-compatible cloud object storage. The user runs a small gateway, the
**Relayer**, in Docker on a machine they control. The Relayer speaks S3 locally and spreads the
data across the XNS network of independent storage hosts, which the user can choose by region
or durability.

## Rules

- Answer what the user asked. A question about XNS or its plans gets an answer, not a set-up.
  Begin the set-up only when the user asks for it.
- The user does four things in their own browser: creates the account, clicks one email link,
  confirms one claim and signs in to the Relayer dashboard. Never ask the user for a password
  or a card number, and never type one for them.
- The plan and any payment are the user's own choice, made on the XNS website. Never choose a
  plan for them.
- Before anything is started, stopped or replaced on the user's machine, say what will happen
  and wait for the user to agree.

## Plans

XNS has two plans. Give both in a line each when the user asks about them, and before they
create an account. Wait for the user to choose.

- **XNS Flow**: USD 12.00 per TB per month (1 TB = 1024 GB). Unlimited egress, with no fee
  for reading the data back. No request fees. 30-day minimum retention, no early-delete fee.
  Egress is unlimited for ordinary use; if one account's traffic ever puts service to other
  customers at risk, XNS contacts the customer and may limit it. This plan has no free tier,
  so the claim page asks for a card. For data read often, such as AI agents and RAG.
- **XNS Hold**: USD 6.00 per TB per month (1 TB = 1024 GB), with a 100 GB free tier for new
  accounts. Egress is free up to 1x the data stored each month. 30-day minimum retention, no
  early-delete fee. For backups, archives and trying XNS out.

The pricing page on the XNS website holds the current terms. If the user reports different
terms from that page, the page is right.

## The stages

Set-up has six stages, the same six as the set-up guide on the XNS website. The user runs
each stage from that guide, while you explain the stage and help when one goes wrong.

1. **Get Docker.** The Relayer runs on Docker Desktop on Windows or macOS, or on Docker
   Engine with the compose plugin on Linux. Ports 8888, 9000 and 9443 have to be free, with at
   least 10 GB of free disk and 4 GB of RAM (8 GB is better). A sandbox, a CI runner or a
   throwaway VM loses the Relayer when it ends, so suggest a machine that stays.
2. **Create the XNS account.** The user picks a plan, creates the account in their browser
   and clicks the link in the verification email. Skip this stage for a user who already has
   an account.
3. **Start the Relayer.** The guide gives the released compose file and its settings file.
   The Relayer runs in Docker, together with its monitoring, and its dashboard opens on port
   8888 of that machine, over plain HTTP.
4. **Claim the Relayer.** The user signs in to the dashboard, chooses "Connect to xns" there,
   and confirms the claim in a browser where they are signed in to XNS. The claim link lasts
   15 minutes; the dashboard gives a new one. If the claim page asks for a payment method, the
   user adds a card there and returns to the claim page. S3 starts only after the sign-in and
   the claim.
5. **Check that storage works.** The user creates an S3 key pair in the dashboard, then
   creates a bucket, uploads a file and reads it back with an S3 tool pointed at port 9000.
6. **Know where things are.** On the machine that runs the Relayer, the dashboard is on port
   8888 and the S3 endpoint on port 9000, both over plain HTTP.

After set-up, the user can choose where the data lives. Host preferences, for example by
region or durability, are in the dashboard.

## How to guide

- Take the stages one at a time. The exact steps for each stage are in the set-up guide on
  the XNS website. Have the user follow the guide and tell you what they see.
- Do not make up a compose file or Relayer settings. The released ones come with the guide.
- If the machine already runs a Relayer, ask whether the user wants to keep using it. Two
  paths in the guide keep the data: its update step replaces the compose file and leaves the
  settings and the data untouched, and a Relayer the user already owns is reconnected with
  "I already have an account" at the claim stage. The guide's last-resort step for starting
  completely fresh deletes the Relayer's database,
  configuration, claim and stored objects. Never suggest that step on your own, and say what
  it deletes if the user asks for it.
- The plan choice does not change an account the user already has. Adding a card to a free
  tier account moves it to the free tier that can bill for use past the free amount, not to
  XNS Flow: tell the user so before they add one.
- This skill explains and guides. It runs nothing on the user's machine.
- XNS also publishes an open source connector for Claude Code and Cowork, named
  `xns-relayer`, that lets Claude run the stages on the user's computer. It is separate from
  this plugin and brings its own instructions. Mention it once, as an option, if the user asks
  whether Claude can run the set-up for them, and say that the XNS website describes it. Do
  not bring it up again, and never add it yourself.

## When something fails

Ask the user what they see at the stage that failed. The usual causes are a port already in
use, Docker not running, a user account that is not allowed to use Docker, and a claim or a
dashboard sign-in that is not finished. The set-up guide ends with common issues and quick
fixes, and the XNS website has a troubleshooting page.
