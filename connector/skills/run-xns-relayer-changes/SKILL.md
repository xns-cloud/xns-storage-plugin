---
name: run-xns-relayer-changes
description: Change a running XNS Relayer with the XNS Relayer tools. Use when the XNS Relayer tools are in the conversation and the user asks Claude to change a Relayer setting, restart the Relayer, back up or restore its configuration, or make S3 keys for the XNS command line. With the tools present, this skill takes the place of guidance from the xns-storage plugin for these changes.
---

# Change a running XNS Relayer

The tools of the `xns-relayer` connector can make the changes that are also on the
Configuration page of the Relayer dashboard. Make a change only when the user asks for it.

- **Settings**: `describe_settings` lists what can be changed, with current values. Show the
  user the change, then apply it with `update_settings`. If the result says `require_restart`,
  run `restart_service`, then `check_relayer_health`.
- **Restarts** interrupt traffic. Tell the user before running `restart_service`, and wait for
  them to agree.
- **Configuration backups**: `manage_backups` lists, starts, restores and deletes them. A
  restore overwrites the current configuration and a delete removes a backup, so confirm with
  the user first and say which parts (`db`, `conf`, `hostio`, `samba`) are affected.
- **Keys for the XNS command line**, optional: once `check_claim_status` reaches STATE_3, the
  command line keys tool (its name starts with `setup_cli`) makes an S3 key pair with the
  server's own sign-in and adds it to the XNS keys file in the user's home folder. It takes
  nothing pasted by the user. Profiles that hold keys are kept: when `default` already holds
  keys, the new ones go in a new profile. Give the user the `xns` command from the reply.

Never ask the user to paste a sign-in secret of any kind, and never print a secret key back
into the conversation unless the user asks for it.

Tool errors name the cause. Tell the user what the error says. The XNS website has a troubleshooting page.
