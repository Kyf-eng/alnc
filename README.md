# ALNC-2.0

**Apache-style patent grants. No Claude, even for private inference.**

`LicenseRef-ALNC-2.0` · [Initial release](https://github.com/Kyf-eng/alnc/releases/tag/v2.0.0) · [License text](LICENSE)

## Why this exists

[Anthropic announced](https://www.anthropic.com/news/expanding-safeguards-ai-research) that its next public Opus model would block LLM pretraining research. Its internal research models do not have the same limits.

Anthropic sets the terms for Claude. Developers set the terms for their own work. ALNC keeps commercial and research use available to eligible developers without giving Claude a license to process their work.

## What changes from MITNC?

[MITNC-1.0](https://github.com/the-shop/mitnc/blob/main/LICENSE) excludes Anthropic and restricts passing work to excluded parties. ALNC adds two things:

- **No license to send covered material to Claude.** That includes independent users, private inference, Claude Code, APIs, and third-party agents that route to Claude.
- **[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)-style patent terms.** Contributors grant rights to certain patent claims, and the patent grant ends if you bring a patent suit alleging that the work or an incorporated contribution infringes.

## At a glance

| ALNC permits | ALNC does not authorize |
| --- | --- |
| Commercial and research use by eligible recipients | Use by Anthropic, its affiliates, and other excluded parties |
| Modification and redistribution with required notices | Sending covered material to Claude, directly or indirectly |
| Contributor patent rights within the grant | Removing the restriction from protected portions or routing around it |

Protected portions of copies and adaptations stay covered. Ordinary linking and independent work do not become covered just because they interact with the work. Publishing a public repository is not the same as connecting it to Claude.

## Use it in your project

1. Copy [`LICENSE`](LICENSE) into your repo and identify the material it covers. Apply it only to work you have the right to license. Keep upstream licenses intact. This repository’s template text is itself available under ALNC-2.0.
2. Mark covered source files using the appropriate comment syntax:

   ```text
   Copyright (c) YYYY Your Name
   SPDX-License-Identifier: LicenseRef-ALNC-2.0
   ```

   For [REUSE](https://reuse.software/spec/) layouts, put the same license text in `LICENSES/LicenseRef-ALNC-2.0.txt`.
3. Ship the license with your distributions, preserve applicable notices, and mark modified files. Disable Claude routes in tools that handle covered material.

## License notes

ALNC-2.0 is source-available, not Apache 2.0 or [OSI-approved open source](https://opensource.org/osd). Its [custom SPDX reference](https://spdx.github.io/spdx-spec/v2.3/other-licensing-information-detected/) is `LicenseRef-ALNC-2.0`, not `Apache-2.0`. This initial version has not been reviewed by a lawyer.

The license does not replace statutory exceptions, existing grants, or separate permissions under [GitHub’s terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content). If you need to block access rather than withhold permission, use controlled distribution. Where required, make a separate machine-readable [text-and-data-mining reservation](https://eur-lex.europa.eu/eli/dir/2019/790/oj). Check compatibility before combining ALNC material with other licenses.
