# ALNC-2.0

**Apache-style patent grants. No Claude access, even for private inference.**

Broad rights for developers, including contributor patent grants. No Claude Code, no Claude API, no third-party agents routing to Claude. Not even for private inference.

`LicenseRef-ALNC-2.0` · Initial release `v2.0.0` · **Not reviewed by a qualified lawyer**

ALNC-2.0 is a source-available license with scoped copyright and contributor patent grants. It permits most commercial and research use, modification, and redistribution. It does **not** permit Anthropic, its affiliates, successors, or representatives acting for them to use the covered work under this license. It also does not let anyone else pass covered material to Claude, even for private, independent, zero-retention use.

[Read the license →](LICENSE)

## At a glance

| Permitted, subject to the license | Not granted |
| --- | --- |
| Commercial and research use by eligible recipients | Use by Anthropic and other Excluded Entities |
| Modification and redistribution with notices | Feeding covered material into Claude Code, an API, a third-party service, or an agent with Claude routing |
| Contributor patent rights within the defined scope | Relicensing protected portions to remove the restriction, or routing around it |

The license covers protected portions of adaptations and copies. Merely linking to an interface, independently creating a component, or using unprotected facts does not put it under ALNC. Publishing an ordinary public repository is not targeted delivery; enabling a Claude integration to read that repository is different.

## Adopt it

1. Verify which material you control, including contributor rights. Copy the unmodified [LICENSE](LICENSE) into your repository and identify the files it covers. Keep third-party licenses intact. This template repository licenses its text under ALNC-2.0; eligible users may copy the complete text to apply it to their own work under that license.
2. In each covered source file, use the comment syntax appropriate to that file. For example:

   ```text
   Copyright (c) YYYY Your Name
   SPDX-License-Identifier: LicenseRef-ALNC-2.0
   ```

   For REUSE layouts, place the same full text at `LICENSES/LicenseRef-ALNC-2.0.txt`. Package the text with distributions. The identifier is a custom reference, not an entry in the SPDX License List. GitHub and package scanners may display it as unknown. Do not label it `Apache-2.0`.
3. Keep required notices and label modified files. Get contributors' agreement before relicensing contributions that you do not control. A license change does not withdraw rights already granted for earlier versions. Audit integrations and provider routing; a license file cannot technically stop ingestion.

## Why not MITNC?

[MITNC-1.0](https://github.com/the-shop/mitnc/blob/main/LICENSE) already excludes Anthropic, includes downstream anti-pass-through terms, and reserves specified text-and-data-mining rights. Its §2(c) preserves independent licensees' choice of tools for their own non-Anthropic purposes, without granting Anthropic rights. ALNC instead expressly withholds permission for **any** licensee to feed covered material to Claude for its own purposes, including via an independent provider. Its copyright, contribution, patent-litigation, and redistribution mechanisms are inspired by [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), not incorporated by reference.

## Legal limits

- **Not the Apache License and not OSI-approved or open source under the OSI definition.** Neither the Apache Software Foundation nor Anthropic sponsors or endorses this project. Names identify the referenced license, company, and products only. See the [ASF license FAQ](https://www.apache.org/foundation/license-faq.html#mod-license), [OSI definition](https://opensource.org/osd), and [SPDX custom identifiers](https://spdx.github.io/spdx-spec/v2.3/other-licensing-information-detected/).
- A license controls the permissions its issuer can grant. Copyright scope, statutory exceptions such as fair use, contract assent, remedies and proof vary by jurisdiction. Independent permissions remain intact. This text does not make all AI use infringement or all derived outputs subject to the license. See [17 U.S.C. §§ 106](https://www.law.cornell.edu/uscode/text/17/106) [and 107](https://www.law.cornell.edu/uscode/text/17/107), and [15 U.S.C. § 1125](https://www.law.cornell.edu/uscode/text/15/1125) for U.S. references.
- [EU Directive 2019/790, Articles 3–4](https://eur-lex.europa.eu/eli/dir/2019/790/oj) distinguishes exceptions and reservations. Use an appropriate machine-readable reservation where required; a license reference or this text alone is not a guarantee of effectiveness.
- [GitHub's terms (§D)](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content) grant separate platform rights and permit in-service viewing and forking of public repositories. This license does not override independent platform permissions or keep a public repository inaccessible to crawlers. If blocking access is essential, use controlled distribution and check host terms before upload.
- Restrictions may conflict with another license's downstream requirements. Do not assume compatibility with Apache 2.0, GPL, or all package and distribution policies. Ordinary linking does not, by itself, impose this license on other code.

This is an initial, AI-drafted text with independent AI review, not professional legal review or legal advice. Obtain advice from qualified counsel before relying on it, especially for commercially important rights or cross-border enforcement.
