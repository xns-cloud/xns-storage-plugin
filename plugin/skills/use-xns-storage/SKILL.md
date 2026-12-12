---
name: use-xns-storage
description: Use when the user already has an XNS Relayer running and wants to point tools at it (AWS CLI, rclone, restic, boto3, backup software), change its settings, restart it, or back up and restore its configuration.
---

# Use XNS storage

A running Relayer serves S3 over plain HTTP on port 9000 of the machine it runs on (HTTPS on
port 9443 when the owner has set up a certificate) and its dashboard on port 8888. Written
out, the S3 endpoint is the scheme, then the machine's name or address, then a colon and the
port. Any tool that speaks S3 works with it once it has the endpoint and a key pair.

## If the XNS tools are not loaded

If the XNS tools are not available in this conversation, call no tool and skip every step that
names a tool (keys, settings, restarts and backups). Still give the endpoint settings for
S3 tools from the lines below. Name the cause when you know it:

- The tools come from the XNS Relayer connector (`xns-relayer`), a separate plugin that runs on
  the computer. This plugin holds only these instructions. The connector has not been added when
  the list of MCP servers in Claude Code shows no `xns-relayer` server, or when the Cowork
  Plugins page does not show `xns-relayer`: point to the connector guide, as described below.
- In Claude Code with the connector added (the list of MCP servers shows `xns-relayer`), its
  MCP server failed to start: the same list says why. Check that Node.js is version 24 or
  newer. Do not repeat the steps for adding the connector.
- If Node.js is missing, the user sets up Node.js 24 first, then restarts Claude Code.
- In Claude chat on the web or on a phone, the tools run only on a computer, so they cannot
  load here.

If the connector has not been added yet, give the steps for a computer with Docker and
Node.js 24: add the `xns-relayer` plugin on that computer, in Claude Code or Cowork. The steps
are in the connector guide: the documentation link on this plugin's directory listing, also
kept in the `connector` folder of the plugin's GitHub repository,
`xns-cloud/xns-storage-plugin`. If the person has no Relayer yet, say what XNS is first, and
tell them to say "set up XNS storage" once both plugins are added.

## Keys

- The user creates S3 keys in the dashboard, including a **Backup** key type made for immutable
  backups. Use that key pair in other S3 tools.
- Optional, for the XNS command line: once `check_claim_status` reaches STATE_3, the
  connector's command-line keys tool (its name starts with `setup_cli`) makes an S3 key pair
  with the server's own sign-in and adds it to the XNS keys file in the user's home folder. It
  takes nothing pasted by the user. Profiles that hold keys are kept: when
  `default` already holds keys, the new ones go in a new profile. Give the user the `xns` command
  from the reply. Never ask the user to
  paste a sign-in secret of any kind.
- Never print a secret key back into the conversation unless the user asks for it.

## Pointing common tools at it

Set the endpoint to the Relayer's S3 address and use the key pair:

- **AWS CLI**: pass the Relayer's S3 address with the endpoint URL option (written as two
  hyphens and `endpoint-url`) on each S3 command.
- **boto3**: pass the endpoint as the `endpoint_url` argument when creating the S3 client.
- **rclone**: an S3 remote with provider `Other` and the endpoint set to the Relayer's S3
  address.
- **restic**: an S3 repository, written as the letters s3 and a colon, then the endpoint, a
  slash and the bucket name.

Guides for backup and developer tools (Veeam, Proxmox Backup Server, Velero, pgBackRest,
restic, Terraform and more) are on the XNS website, linked from this plugin's directory
listing.

## Day-to-day changes

- Settings: `describe_settings` lists what can be changed, with current values and guidance.
  Apply changes with `update_settings`. If the result says `require_restart`, run
  `restart_service`, then `check_relayer_health`.
- Restarts interrupt traffic. Tell the user before running `restart_service`.
- Configuration backups: `manage_backups` lists, starts, restores and deletes them. A restore
  overwrites the current configuration, so confirm with the user first and say which parts
  (`db`, `conf`, `hostio`, `samba`) will be restored.
