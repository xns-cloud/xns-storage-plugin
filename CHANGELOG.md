# Changelog

## [0.8.1] - 2026-12-18

### Changed

- **The connector pins `@xns-cloud/relayer-mcp@0.22.3`** (was 0.22.2). In 0.22.3,
  `verify_storage` tests the Relayer address set in the server instead of always
  `http://localhost:8888`, and sends the server's sign-in only there. The connector README says
  so, and that a Relayer reached over https needs `XNS_S3_ENDPOINT` set, because the derived
  endpoint is port 9000, which is plain HTTP. With neither variable set, the storage test goes to
  the Docker host, which may be another machine.

## [0.8.0] - 2026-12-17

The connector runs `@xns-cloud/relayer-mcp` 0.22.2, and the plans carry their names.

### Changed

- **The connector pins `@xns-cloud/relayer-mcp@0.22.2`** (was 0.16.0). It has 23 tools, up
  from 15. The eight new ones work with the buckets and files stored through the Relayer:
  `list_buckets`, `list_objects`, `head_object`, `get_object`, `presign_url`,
  `create_bucket`, `put_object` and `delete_object`. `delete_object` deletes nothing unless
  the assistant passes `confirm: true`, and the tool tells the assistant to ask the user first.
  The connector cannot check that the user agreed.
- **The connector's listing text changed.** Its description in its manifest and in the
  marketplace names the file tools and that the delete tool asks first. Its README gives 23 tools and says
  what the file tools send and where, and that object text read with `get_object` becomes part
  of the conversation.
- **The plans are named XNS Flow and XNS Hold**, with XNS Flow listed first, in both READMEs and
  both set-up skills. XNS Flow is the plan that was called the $12 plan, and XNS Hold the $6
  plan with the 100 GB free tier. XNS Hold's terms now say that downloads are free up to 1x the
  data stored each month; `plugin/` and the skills call it egress. The plan values the tools
  take stay `"twelve"` and `"six"`.
- The tests check the 23 tool names and the new plan wording, and that no file outside this
  changelog uses the old plan names.

## [0.7.0] - 2026-12-13

`xns-storage` (the `plugin/` folder) is rewritten against the Claude plugin directory's
published policy and checks as a whole, not against one refusal. The skills that drive the
connector's tools move to the `xns-relayer` connector.

### Changed

- **`xns-storage` explains and guides, and names no tool.** Its two skills explain XNS Storage
  and its plans, walk the user through each set-up stage from the set-up guide on the XNS
  website, give the endpoint settings for S3 tools and say where settings, restarts and
  configuration backups are in the Relayer dashboard. Nothing in it depends on the connector.
- **`xns-relayer` brings its own skills.** `run-xns-set-up` runs the set-up with the tools and
  `run-xns-relayer-changes` changes a running Relayer. They hold the tool steps that were in the
  `xns-storage` skills, unchanged in substance. Each says in its description that it takes the
  place of the `xns-storage` guidance when the tools are present, so with both plugins added
  Claude runs the set-up with the tools as before.
- **`xns-storage` no longer sends people to the connector.** Each skill names it once, as an
  option, when the user asks whether Claude can do the work for them, and never adds it. The
  parts about the list of MCP servers, Node.js and adding the connector are gone from `plugin/`;
  they stay in the connector guide.
- **Narrow skill descriptions.** `set-up-xns-storage` loads when the user asks about XNS Storage,
  its plans or its set-up, not for any request about cloud storage or backups.
- **Prices in one place, with every term.** The manifest description and the skill descriptions
  carry no price. The README and the set-up skills each have a Plans section with both plans
  and all their terms, and say that the pricing page on the XNS website holds the current terms.
- **Amounts are written with USD in every skill and in `plugin/`.** A dollar sign and a digit in
  a skill can be read as an argument placeholder, which would drop the price from the text
  Claude reads.
- **The listing promises only what the plugin does.** The description, the README and the five
  example prompts describe guidance. No example needs a tool.
- **Rules for Claude are stated in both set-up skills**: answer the question asked, begin the
  set-up only when asked, never choose a plan, never ask for a password or a card number, and
  wait for the user to agree before anything is started, stopped or replaced on their machine.
- **The `set-up-xns-storage` stages are the six steps of the set-up guide on the XNS website**,
  in the guide's order: the claim starts in the Relayer dashboard, and S3 keys are made before
  the storage check. Choosing storage hosts is described as a dashboard setting for after
  set-up.
- The marketplace has its own description, which covers both plugins. The connector's
  description says that it brings its own skills.
- The list of tool guides in `use-xns-storage` names only guides that are on the XNS website.
- The advice to add the user to the Docker group is gone; the tool's own error is passed on.
- The documentation link of `xns-storage` leads to the set-up guide on the XNS website.

### Removed

- `plugin/LICENSE`. The manifest names the license, and the full text stays in `LICENSE` at the
  top of the repository, which the directory counts for a plugin in a folder.

## [0.6.2] - 2026-12-13

### Changed

- The Claude plugin directory's text check refused 0.6.1 and named three files in `plugin/`: the
  README, the manifest and the license notice. It named neither skill.
- The README and both skills point to the connector guide without the words "repository" and
  "documentation". The directory lets the manifest's link fields hold web addresses unless other
  text names one of those fields, and both words are field names. The steps and the tools are
  unchanged.
- `xns-storage` gives its author as XNS. The check matches words, and the company's short name
  is also the name of a file copy command; that name was the one word only the manifest and the
  notice held. The marketplace owner and the `xns-relayer` connector keep the company name.
- `plugin/LICENSE` is a short Apache-2.0 notice that names no other file and gives the copyright
  holder as "The XNS Storage Authors", for the same reason as the author name. The full text, with
  SCP Corp as the holder, stays in `LICENSE` at the top of the repository.
- `plugin/README.md` has no Requirements section: what the machine needs is one sentence under
  "Use it", in the words the set-up skill uses. The steps for adding the connector stay in the
  connector guide.
- The documentation link of both plugins leads to the `connector` folder page, which shows the
  guide, in place of the guide's file.

## [0.6.1] - 2026-12-12

### Changed

- `xns-storage` (the `plugin/` folder) is reworded for the Claude plugin directory's text check,
  which refuses web addresses, command lines and some words in a plugin's text. Its README and
  both skills now hold no web address and no command. They point to the connector guide through
  the documentation link on the plugin's directory listing, which now leads to the connector
  README.
- In `plugin/` and the marketplace descriptions, the $12 plan's terms read "Unlimited egress, with
  no fee for reading your data back". The terms themselves are unchanged.
- The skills describe two connector tools by what they do. The steps and the tools are unchanged.
- `plugin/LICENSE` is a short Apache-2.0 notice. The full text stays in `LICENSE` at the top of
  the repository.

## [0.6.0] - 2026-12-11

### Changed

- The descriptions, READMEs and set-up skill name both the $6 plan and the $12 plan and say
  what each is for.
- The set-up skill asks the user which plan they want before sign-up and passes their answer to
  the tools. Version 0.5.0 started every new account on the $12 plan.
- The connector starts `@xns-cloud/relayer-mcp@0.16.0`, whose `start_registration` and
  `start_claim` accept either plan.

## [0.5.0] - 2026-12-11

### Changed

- The descriptions, READMEs and set-up skill name the $12 plan and its terms.
- The set-up skill starts a new account on the $12 plan, tells the user so before they sign up,
  and says what to do when the claim page asks for a card.
- The connector starts `@xns-cloud/relayer-mcp@0.15.0`, whose `start_registration` and
  `start_claim` take the plan.

## [0.4.3] - 2026-12-03

### Removed

- `xns-storage` no longer carries an icon: `plugin/.claude-plugin/icon.png` and the `icon`
  field in its `plugin.json` are gone. The plugin directory refuses images it cannot check
  from an organization it has not Verified unless they match the live version, and the plugin
  has no live version yet. The `xns-relayer` connector keeps its icon.

## [0.4.2] - 2026-12-01

### Changed

- `xns-storage` names the connector plugin, `xns-relayer`, and links its README for the
  install steps, instead of giving the connector's install commands and package. The plugin
  directory refuses a plugin whose text adds a server the plugin does not declare. The
  install commands stay in the connector README and the repository README.

## [0.4.1] - 2026-11-30

### Changed

- Both plugins keep their icon at `.claude-plugin/icon.png`, where the plugin directory looks
  for it, instead of `assets/icon.png`. `plugin.json` names the new path.

## [0.4.0] - 2026-11-23

### Changed

- The MCP server moved out of `xns-storage` into a second plugin, `xns-relayer`, in
  `connector/`. `xns-storage` in `plugin/` now holds only the two skills, the README, the
  license and the icon. The marketplace lists both plugins; install both.
- The skills and READMEs give three install commands: add the marketplace, install
  `xns-storage` (skipped when it came from the Claude plugin directory), install `xns-relayer`.
- When the XNS tools are missing, the skills name the connector as their source and give the
  steps to install it.
- What the MCP server runs, sends and fetches is documented in `connector/README.md`.
- Upgrading from 0.3.x: after `xns-storage` updates, the XNS tools are gone until
  `xns-relayer` is installed. They then load under the new plugin's name, so tool permissions
  saved for the old names have to be granted again.
- The connector starts `@xns-cloud/relayer-mcp@0.14.3`, where `setup_cli_credentials` keeps every
  profile in `~/.xns/credentials` that holds keys and gives the new key its permissions: read,
  write and delete in every bucket. The skills no longer ask whether to replace the file, and give
  the user the `xns` command from the reply.

### Fixed

- 0.3.1 pinned `@xns-cloud/relayer-mcp@0.14.1`, which is not on npm, so its MCP server could not
  start.

### Added

- Tests: `plugin/` holds no MCP server, hooks or launcher text; `connector/` holds exactly one
  pinned MCP server; both plugins carry the same version.

## [0.3.1] - 2026-11-23

### Changed

- The plugin starts `@xns-cloud/relayer-mcp@0.14.1` (was 0.13.0). That brings relayer-mcp
  0.14.0's changes: `setup_cli_credentials` signs in with the server's own credentials instead of
  taking a sign-in token, and `install_relayer` takes a `compose_url` only from
  `releases.xns.tech`, a `file://` path or a local-network host. 0.14.1 adds `?src=mcp` to the
  default compose download.
- Both skills now offer `setup_cli_credentials` as an optional step: once the claim reaches
  STATE_3 it makes an S3 key pair and writes `~/.xns/credentials`. The skills still never ask the
  user to paste a sign-in token.
- The README's "What this plugin runs, sends and fetches" section now matches relayer-mcp 0.14.1:
  it names every tool that sends the sign-in token to the server's own Relayer address and which
  of them refuse a redirect, says settings calls go to the Relayer rather than
  `console.xns.tech`, `setup_cli_credentials` uses the server's own sign-in, a custom compose file URL is limited to `releases.xns.tech`, a `file://`
  path or a local-network host, and the default compose download carries `?src=mcp`, a fixed
  source tag with no identifier. Because the tool replaces `~/.xns/credentials` with a single
  profile, the README says so and both skills first ask the user whether that file holds
  profiles they want to keep.

## [0.3.0] - 2026-11-13

### Changed

- The plugin now lives in `plugin/`; the marketplace entry's source is `./plugin`. Tests,
  the changelog and the marketplace file stay at the repository root.
- The README and the set-up skill no longer give a download-and-run install command. They state
  the requirements (Docker Engine with the compose plugin, Node.js 24) and link the Docker and
  Node.js install pages. The set-up skill still asks whether to keep or replace an existing
  Relayer.
- `documentationUrl` points to `plugin/README.md`.

### Added

- README sections for example prompts and for reporting security issues.
- Tests: allowed file types under `plugin/`, no download-and-run commands, example prompts,
  security contact, marketplace source, and skill frontmatter keys.

## [0.2.0] - 2026-11-13

### Changed

- The plugin starts `@xns-cloud/relayer-mcp@0.13.0`, the version published on npm and the MCP
  registry. The README names the same version.
- The manifest description and the README opening lead with S3-compatible cloud object storage,
  carry the full price line, and describe the gateway on your machine as control and privacy.
- The README lists every image the Relayer install pulls and where each comes from, the hosts the
  plugin contacts, and the Relayer that the host install script starts.
- Both skills have a section for conversations where the XNS tools are not loaded (claude.ai chat,
  an MCP server that failed to start, Node.js missing). They call no tool and give the steps to run
  on a computer with Docker and Node.js 24.
- The set-up skill asks before keeping or replacing an existing Relayer and installs only from the
  release files unless the user supplies their own compose file. Neither skill calls
  `setup_cli_credentials` or asks for a sign-in token; keys come from the dashboard.
- The README states which tools are limited to private addresses, matching the MCP server's
  privacy notes.
- Node.js 24 is the stated minimum, matching the MCP server.

### Added

- `.claude-plugin/marketplace.json`: the `xns-cloud` marketplace, so that
  `/plugin install xns-storage@xns-cloud` works. The entry has the category `deployment`, tags,
  and a relevance block for the `aws`, `rclone`, `restic` and `s5cmd` commands and for projects
  that depend on `boto3` or `@aws-sdk/client-s3`.
- Manifest fields: `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and
  `termsOfServiceUrl`, plus the icon file at `assets/icon.png`.
- Tests in `test/`: offline checks of the listing files, and network checks of the pinned version,
  the listing links and the README's image list.
