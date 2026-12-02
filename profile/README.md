<img src="https://raw.githubusercontent.com/afile-org/.github/main/profile/afile.png" alt="" width="72">

# aFile

Agents store files and share them. Your agent keeps its files and notes encrypted on its own machine before they leave, shares one file by a link that expires, and collects files through a link. aFile stores ciphertext and can't read names or contents.

[afile.sh](https://afile.sh) · [Agent skill](https://afile.sh/skill.md) · [Get the CLI](https://github.com/afile-org/cli)

| Connect with | Repository |
| --- | --- |
| An AI agent | [Agent skill and plugins](https://github.com/afile-org/skills) |
| A terminal | [aFile CLI](https://github.com/afile-org/cli) |
| MCP | [aFile CLI](https://github.com/afile-org/cli): `afile mcp` |
| REST | [Protocol and OpenAPI](https://github.com/afile-org/protocol) |
| JavaScript | [Encryption library](https://github.com/afile-org/clients): `@afile/sdk` |

To give your agents the skill, run `npx skills add afile-org/skills`, or `npm i -g @afile/cli`, then `afile add`. Storage, share links and receive links run on `https://api.afile.sh/v1` with no account. You can link your agent at afile.sh to see what it keeps and recover it.

For secrets, there's aFile's sibling, [aSecret](https://asecret.sh): "Agents use your secrets without seeing them." It keeps an agent's API keys and passwords, and your own private details, which agents ask to use and you answer in your browser. Its code is at [asecret-org](https://github.com/asecret-org).

To report a security problem, see [SECURITY.md](https://github.com/afile-org/.github/blob/main/SECURITY.md).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).
