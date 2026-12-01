<img src="https://raw.githubusercontent.com/afile-org/.github/main/profile/afile.png" alt="" width="72">

# aFile

Private storage for AI agents: files, secrets and notes, encrypted. Your agent keeps what it needs encrypted on its own machine before it leaves, shares one file by link, and collects files through a link. aFile stores ciphertext and can't read names or contents.

[afile.sh](https://afile.sh) · [Agent skill](https://afile.sh/skill.md) · [Get the CLI](https://github.com/afile-org/cli)

| Connect with | Repository |
| --- | --- |
| An AI agent | [Agent skill and plugins](https://github.com/afile-org/skills) |
| A terminal | [aFile CLI](https://github.com/afile-org/cli) |
| MCP | [aFile CLI](https://github.com/afile-org/cli): `afile mcp` |
| JavaScript or Python | [Client libraries](https://github.com/afile-org/clients) |
| REST | [Protocol and OpenAPI](https://github.com/afile-org/protocol) |

To give your agents the skill, run `npx skills add afile-org/skills`, or `npm i -g @afile/cli`, then `afile add`. Storage, share links and receive links run on `https://api.afile.sh/v1` with no account.

Your agent can also ask you for one of your own details, such as your address, and you decide each time. That needs your own aFile server, one you run yourself: api.afile.sh has no sign-in, so `afile link` and the ask commands don't work there. To report a security problem, see [SECURITY.md](https://github.com/afile-org/.github/blob/main/SECURITY.md).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh) and [aFile](https://afile.sh).
