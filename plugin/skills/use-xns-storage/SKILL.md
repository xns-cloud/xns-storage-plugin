---
name: use-xns-storage
description: Point S3 tools at a running XNS Relayer and look after it day to day. Use when the user has an XNS Relayer and asks for its S3 endpoint or keys, wants the AWS CLI, boto3, rclone, restic or backup software to use it, asks to change its settings, restart it, or back up or restore its configuration, or reports that an S3 tool cannot reach it.
---

# Use XNS Storage

A running Relayer serves S3 over plain HTTP on port 9000 of the machine it runs on (HTTPS on
port 9443 when the owner has set up a certificate) and its dashboard on port 8888. Written
out, the S3 endpoint is the scheme, then the machine's name or address, then a colon and the
port. Any tool that speaks S3 works with it once it has the endpoint and a key pair.

If the user has no Relayer yet, say so and offer the set-up instead. Do not begin it unless
they ask.

## Keys

- The user creates S3 keys in the dashboard, including a **Backup** key type made for
  immutable backups. Use that key pair in other S3 tools.
- The user puts the key pair into their own tools. Never ask the user to paste a password or
  a key into the conversation, and never repeat a key back unless the user asks for it.

## Pointing common tools at it

Set the endpoint to the Relayer's S3 address and use the key pair:

- **AWS CLI**: pass the Relayer's S3 address with the endpoint URL option (written as two
  hyphens and `endpoint-url`) on each S3 command.
- **boto3**: pass the endpoint as the `endpoint_url` argument when creating the S3 client.
- **rclone**: an S3 remote with provider `Other` and the endpoint set to the Relayer's S3
  address.
- **restic**: an S3 location, written as the letters s3 and a colon, then the endpoint, a
  slash and the bucket name.

Guides for more backup and developer tools, such as Velero, pgBackRest, Duplicati, Nextcloud
and Terraform, are on the XNS website.

## Day-to-day changes

Settings, restarts and configuration backups are on the Configuration page of the Relayer
dashboard. Tell the user where to look there and what each change does:

- A restart interrupts traffic for a short time.
- Some setting changes take effect only after a restart.
- A configuration backup can be made, restored or deleted there. A restore overwrites the
  current configuration, so the user should make a fresh backup first.

This skill explains and guides. It runs nothing on the user's machine. XNS also publishes an
open source connector for Claude Code and Cowork, named `xns-relayer`, that lets Claude make
these changes. It is separate from this plugin and brings its own instructions. Mention it
once, as an option, if the user asks whether Claude can make the changes for them. Never add
it yourself.

## When something does not work

- An S3 tool cannot connect: check that the Relayer is running, that the claim and the
  dashboard sign-in are both done (S3 starts only after them), and that the tool uses port
  9000 with plain HTTP, or port 9443 with HTTPS.
- An S3 tool is refused: check that the key pair is the one from the dashboard and that the
  bucket exists.
- The Relayer manual on the XNS website has a troubleshooting page.
