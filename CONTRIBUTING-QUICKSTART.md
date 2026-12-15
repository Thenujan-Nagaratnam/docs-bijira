# Documentation contribution quick start

Use this guide to make a small documentation change and preview it locally. For theme work, JavaScript, build hooks, versioned sections, or repository conventions, see the detailed contributor guide in `CONTRIBUTING.md`.

## 1. Set up the repository

You need Python 3.12 and Git. Node.js is optional for building the site but required for the repository's spelling and external-link checks.

From the repository root, run:

```bash
./setup-dev.sh
source venv/bin/activate
```

The setup script creates the virtual environment and installs the dependencies in `en/requirements.txt`.

## 2. Start the documentation site

```bash
cd en
python -m mkdocs serve
```

Open the address printed by MkDocs. By default, the server listens on `http://localhost:8000` and serves the documentation under the configured site path.

MkDocs watches `en/docs/`, `en/theme/`, and `en/docs/assets/`. Most saved changes appear after a browser refresh or automatic reload.

## 3. Make the change

### Find the right content location

Before creating a page, check whether the subject is already documented. Update the existing source of truth when possible instead of creating a competing page.

Choose the page location based on its purpose:

| Content | Location | Example |
| --- | --- | --- |
| Cloud product feature or task | `en/docs/cloud/<area>/` | Configure a cloud API proxy |
| Version-specific gateway documentation | `en/docs/api-gateway/<version>/` or `en/docs/ai-gateway/<version>/` | Configure a gateway runtime |
| Version-specific AI Workspace documentation | `en/docs/ai-workspace/<version>/` | Configure an LLM provider |
| End-to-end task spanning products or features | `en/docs/guides/<use-case>/` | Route GitHub Copilot through AI Gateway |
| CLI or editor tooling | `en/docs/tools/<tool>/` | Use the API Platform CLI |
| Vendor resource hub | `en/docs/guides/vendors/` | Collect AWS-related guides and references |

Use a vendor page as a curated entry point, not as the primary home of an end-to-end guide. The guide itself belongs under its main use case and is then linked from every relevant vendor page.

Choose the implementation file based on what you are changing:

| Change | Location |
| --- | --- |
| Documentation text | `en/docs/<section>/<page>.md` |
| Navigation or MkDocs configuration | `en/mkdocs.yml` |
| Machine-readable page index | `en/docs/llms.txt` |
| Images and downloadable files | `en/docs/assets/` |
| Shared page behavior | `en/docs/assets/js/theme.js` |
| Shared styling | `en/theme/material/assets/css/partials/` |
| Theme-wide CSS variables or imports | `en/theme/material/assets/css/theme.css` |
| MkDocs Material template override | `en/theme/material/` |
| Build-time processing | `en/hooks.py` |

### Add or edit a page

1. Create or update a Markdown file under `en/docs/`.
2. Add a descriptive page title and introductory sentence.
3. Add the page to the appropriate location under `nav:` in `en/mkdocs.yml`.
4. When adding a public page, add it to the appropriate section of `en/docs/llms.txt` with a concise, self-contained description. When substantially changing a page's purpose or scope, update its existing description.
5. Use relative links for other pages in this repository.
6. If the page moves or replaces a published page, add a mapping under `plugins.redirects.redirect_maps` in `en/mkdocs.yml` and update internal links to the canonical destination.
7. Put images in a descriptive subfolder under `en/docs/assets/img/` and write useful alternative text.

When adding a new page, include front matter:

```yaml
---
title: "Page title"
description: "A concise description for search results and link previews."
canonical_url: https://wso2.com/api-platform/docs/path/to/page/
md_url: https://wso2.com/api-platform/docs/path/to/page.md
tags:
  - relevant-tag
author: WSO2 API Platform Documentation Team
last_updated: YYYY-MM-DD
content_type: "how-to"
---
```

Use the `content_type` that matches the page. The supported values are `how-to`, `tutorial`, `reference`, `concept`, `explanation`, `troubleshooting`, `faq`, `release-notes`, `changelog`, and `quickstart`.

Do not edit generated files under `en/site/`.

When adding a page under `en/docs/guides/`, also:

- Add it to the appropriate use-case card in `en/docs/guides/overview.md`.
- Add it to every relevant page under `en/docs/guides/vendors/`.
- Include it in the vendor page's **End-to-end guides** list.
- Add a contextual capability link when it helps readers find the guide.
- Keep the vendor deployment metadata consistent with the deployments supported by the guide.

For a complete publishing example, see **Worked example: publish a guide** in `CONTRIBUTING.md`. The detailed guide also covers cards, custom styles, and JavaScript ownership.

## 4. Validate the result

At minimum, run:

```bash
cd en
python -m mkdocs build --clean
```

When JavaScript changes, also run:

```bash
node --check docs/assets/js/theme.js
```

If the optional Node.js validation tools are installed, run the repository validation script:

```bash
cd en
./serve.sh
```

Before opening a pull request, check:

- The page is reachable from the navigation.
- New and changed links work.
- New images have meaningful alternative text.
- The result is usable in light and dark modes and at mobile widths.
- Interactive changes work with a keyboard.
- Redirects and old inbound URLs work when a published page moved.
- The change introduces no new MkDocs or browser-console warnings.
- Only source files are included in the change; generated `en/site/` output is not.

## 5. Current deployment and pull-request guidance

A [new documentation deployment approach](https://wso2.com/api-platform/docs-staging/) is being adopted. Each product version is deployed separately while the existing documentation site remains available during the transition.

Refer to the [Doc Contribution guide](https://docs.google.com/document/d/17PC7idB3MsWymSOpKw09ht52zRiT19DJ1iZam0cX5G8/edit?usp=sharing) when creating or updating pull requests, including currently open pull requests, for:

- [wso2/docs-apim](https://github.com/wso2/docs-apim)
- [wso2/docs-api-platform](https://github.com/wso2/docs-api-platform)
