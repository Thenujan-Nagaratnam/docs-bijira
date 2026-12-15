# Documentation contributor guide

This guide defines where documentation changes belong and how to implement them consistently. For a small content change, start with `CONTRIBUTING-QUICKSTART.md`.

## Repository map

The documentation site is an MkDocs project rooted at `en/`.

| Path | Purpose |
| --- | --- |
| `en/docs/` | Contains the Markdown sources that MkDocs turns into public documentation pages. |
| `en/docs/assets/img/` | Stores screenshots, diagrams, and other images referenced by documentation pages. |
| `en/docs/assets/files/` | Stores specifications, configurations, and other files readers can download. |
| `en/docs/assets/js/theme.js` | Adds custom browser interactions after the MkDocs Material bundle loads. |
| `en/docs/assets/lib/` | Stores approved third-party browser libraries and their supporting assets. |
| `en/theme/material/assets/css/` | Defines shared design tokens, component styles, and imported CSS partials. |
| `en/theme/material/partials/` | Overrides individual regions of the upstream MkDocs Material theme. |
| `en/theme/material/templates/` | Defines complete layouts for pages that cannot use the standard documentation template. |
| `en/mkdocs.yml` | Controls navigation, plugins, theme features, redirects, and global asset loading. |
| `en/hooks.py` | Generates or transforms output while MkDocs builds the site. |
| `en/requirements.txt` | Pins the Python packages required to build the documentation. |

Do not edit `en/site/` or `en/theme/material/assets/javascripts/application.js`. They are generated or bundled outputs.

## Set up the site

Install these tools before running the documentation site locally:

- Python 3.12
- Git
- Node.js for spelling, link, and JavaScript checks

From the repository root, create the environment and start the development server:

```bash
./setup-dev.sh
source venv/bin/activate
cd en
python -m mkdocs serve
```

If port 8000 is unavailable, start MkDocs on another port:

```bash
python -m mkdocs serve --dev-addr localhost:8001
```

## Add or update content

### Choose the correct location

Search for an existing source of truth before creating a page.

| Content | Location |
| --- | --- |
| Cloud feature or task | `en/docs/cloud/<area>/` |
| API Gateway version | `en/docs/api-gateway/<version>/` |
| AI Gateway version | `en/docs/ai-gateway/<version>/` |
| AI Workspace version | `en/docs/ai-workspace/<version>/` |
| End-to-end, cross-product guide | `en/docs/guides/<use-case>/` |
| Vendor resource hub | `en/docs/guides/vendors/` |
| CLI or editor tooling | `en/docs/tools/<tool>/` |

Use lowercase, hyphenated filenames unless the section already follows another convention.

### Write the page

Structure each page so readers can understand its purpose and complete the task without relying on navigation context:

- one `#` heading;
- a short introduction stating the reader outcome;
- steps in execution order;
- descriptive headings and link labels; and
- metadata matching nearby pages.

Use the metadata pattern established by nearby pages. A task-oriented page normally starts with:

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

Choose `content_type` by reader intent:

| Value | Use it for |
| --- | --- |
| `how-to` | Completing a specific task |
| `tutorial` | Learning through a guided, end-to-end exercise |
| `reference` | Looking up options, fields, APIs, or supported behavior |
| `concept` | Understanding a product object or idea |
| `explanation` | Understanding design, architecture, or reasoning |
| `troubleshooting` | Diagnosing and resolving a problem |
| `faq` | Short answers to recurring questions |
| `release-notes` | Changes in one release |
| `changelog` | Changes across multiple releases |
| `quickstart` | Reaching a first working result with minimal setup |

### Register the page

A Markdown file is not discoverable automatically. Register each new public page in the navigation and machine-readable index:

1. Add it to `nav:` in `en/mkdocs.yml`.
2. Add it to the appropriate section of `en/docs/llms.txt`.
3. Update cross-links from related pages.
4. Add a redirect if it replaces a published URL.

In `nav:`, use paths relative to `en/docs/` and place the page under the section readers will look for:

```yaml
nav:
  - Guides:
      - By Use Case:
          - AI and MCP:
              - Example guide: guides/ai-and-mcp/example-guide.md
```

When a published page moves, preserve its old URL by adding a source-to-destination mapping under `plugins.redirects.redirect_maps`:

```yaml
plugins:
  - redirects:
      redirect_maps:
        guides/old-guide.md: guides/ai-and-mcp/example-guide.md
```

Update an existing `llms.txt` entry only when the page purpose or scope changes materially.

An `llms.txt` entry uses the public Markdown URL and a description that makes sense without the surrounding page:

```markdown
- [Example guide](https://wso2.com/api-platform/docs/guides/ai-and-mcp/example-guide.md): Route Example Client traffic through AI Gateway and apply centralized governance
```

### Add links and images

- Use relative links for repository pages and assets.
- Use the canonical source for external facts.
- Put images in a topic folder under `en/docs/assets/img/`.
- Use lowercase, descriptive filenames.
- Write alternative text that communicates the relevant information.
- Prefer text when an image would only repeat the page.

## Publish a guide

A page under `en/docs/guides/` must be discoverable by use case and by relevant vendor.

### Required updates

1. Add the guide under **Guides → By Use Case** in `en/mkdocs.yml`.
2. Add it to the matching use-case card in `en/docs/guides/overview.md`.
3. Add it to every vendor hub central to the workflow.
4. Add its public Markdown URL under `## Guides` in `en/docs/llms.txt`.
5. Add a redirect if the guide replaces an existing page.

Do not place the primary guide under `guides/vendors/`. Vendor pages are curated entry points.

### Update a vendor page

Add the guide to the **End-to-end guides** list so visitors see the complete workflow before browsing individual capabilities:

```markdown
- [Configure Example Client with AI Gateway](../ai-and-mcp/example-guide.md)

    Route Example Client traffic through an App LLM Proxy.

    Guide · Example Client · Hybrid
```

Repeat the link under a capability only when it helps readers in that context:

```html
<div class="vendor-links" data-deployments="hybrid" markdown="1">

- [Configure Example Client with AI Gateway](../ai-and-mcp/example-guide.md) <span class="vendor-meta">End-to-end guide</span>
- [Configure an LLM provider](../../cloud/ai-workspace/llm-providers/configure-provider.md) <span class="vendor-meta">AI Workspace</span>

</div>
```

Use `End-to-end guide` or `Learn Hub tutorial` consistently for repeated contextual links.

### Set deployment availability

Wrap deployment-specific resources in an element with `data-deployments`. The value determines which selector choice reveals the resource:

| Value | Meaning |
| --- | --- |
| `cloud` | WSO2 hosts the control plane and gateways |
| `hybrid` | WSO2 hosts the control plane; the user runs gateways |
| `self-hosted` | The user runs gateways independently or with their own control plane |
| |

Keep the deployment tag consistent with the metadata in the end-to-end entry.

The page shows only resources matching the selected deployment. Content without `data-deployments`, such as the end-to-end list and architecture section, remains visible for every selection. A vendor with only one deployment type does not show a selector.

### Link to a selected deployment

To open a vendor page with a deployment already selected, add the `deployment` query parameter to the link. The supported URL values are:

```text
?deployment=cloud
?deployment=hybrid
?deployment=self-hosted
```

For example, the first link opens the Hybrid view and the second opens a heading within that view:

```markdown
[AWS Hybrid resources](vendors/aws.md?deployment=hybrid)
[Run gateways on Amazon EKS](vendors/aws.md?deployment=hybrid#run-gateways-on-amazon-eks)
```

Follow these rules when constructing and testing deployment-specific URLs:

- Put the query parameter before the heading anchor.
- Use a parameter only when the link context already establishes a deployment.
- Do not use combined values such as `?deployment=cloud hybrid`.
- Test valid, missing, and invalid values.
- Test query parameters with heading anchors and instant navigation.

The selector writes the active value back to the URL without adding a browser Back step. A missing or unsupported value falls back to the first deployment available on that vendor page. A link to a hidden heading switches to a deployment that contains the heading.

### Add a new vendor

Create a vendor hub only when it can collect several useful resources or capabilities.

1. Create `en/docs/guides/vendors/<vendor>.md` from an existing vendor page.
2. Add an introduction, end-to-end resources, and capability links.
3. Add the vendor card under **Browse by vendor** in `en/docs/guides/overview.md`.
4. Add the hub under **Guides → By Vendor** in `en/mkdocs.yml`.
5. Add the hub to `en/docs/llms.txt`.
6. Verify vendor terminology and external links against authoritative sources.

### Worked example: publish a guide

For **Configure Example Client with AI Gateway**, the completed change spans these locations:

| Location | Update |
| --- | --- |
| `en/docs/guides/ai-and-mcp/configure-example-client-with-ai-gateway.md` | Create the primary guide. |
| `nav:` in `en/mkdocs.yml` | Add it under **Guides → By Use Case → AI and MCP**. |
| `en/docs/guides/overview.md` | Add it to the relevant use-case card. |
| Relevant files under `en/docs/guides/vendors/` | Add the end-to-end entry and any useful contextual capability link. |
| `en/docs/llms.txt` | Add the public Markdown URL and a self-contained description. |

Verify the guide through the use-case route, each relevant vendor route, contextual links, and deployment-specific URLs.

## Advanced documentation changes

The following changes affect shared presentation, behavior, build output, or versioned sections. Use them when a standard Markdown page and navigation entry are not enough.

### Add cards to Markdown

Use cards for a small set of parallel choices or resource groups. Use headings and lists for sequential content.

The outer container creates the grid; each inner `.card` creates one item:

```html
<div class="cards-container guides-cards" markdown="1">

<div class="card" markdown="1">

### Configure AI development tools

---

Route supported tools through AI Gateway.

- [Configure Example Client](ai-and-mcp/example-guide.md)

    Apply centralized governance to client traffic.

</div>

</div>
```

Choose the class combination based on the content being presented:

- `.cards-container` for the grid;
- `.card` for a card;
- `.guides-cards` for guide-list presentation; and
- `.vendor-guide-list` for vendor end-to-end resources.

Preserve blank lines inside elements with `markdown="1"`.

### Customize the documentation site

Most documentation changes should stay in Markdown. When a change affects the shared appearance or page structure, use the smallest relevant theme file:

- Add or update component styles in `en/theme/material/assets/css/partials/`. Import a new partial from `en/theme/material/assets/css/theme.css`; do not register it separately in `mkdocs.yml`.
- Change shared CSS variables or partial imports in `en/theme/material/assets/css/theme.css`.
- Change the HTML structure of a specific page region in the matching file under `en/theme/material/partials/`, such as `header.html`, `footer.html`, or `content.html`.
- Use `en/theme/material/templates/` only for a distinct full-page layout, such as the home page or 404 page.

Keep HTML and Jinja in theme files, presentation in CSS, and interaction in `theme.js`. Reuse existing design variables, avoid inline styles, and verify visual changes in light and dark modes and at mobile widths. Do not edit bundled or generated theme files.

### Add or change JavaScript

`en/docs/assets/js/theme.js` contains the documentation site's custom browser behavior, including navigation controls, search enhancements, guide switches, deployment filtering, and other interactive components. It is loaded globally through `extra_javascript` in `en/mkdocs.yml`.

The site uses MkDocs Material instant navigation, so page-specific behavior must continue to work when users move between pages without a full browser reload. Do not edit `en/theme/material/assets/javascripts/application.js`; it is the bundled Material theme script.

After changing `theme.js`, check its syntax:

```bash
node --check docs/assets/js/theme.js
```

### Change build behavior

`en/hooks.py` is for build-time work only. Existing hooks generate search breadcrumb data, add CSS cache-busting hashes, minimize rendered HTML, and write page Markdown alongside built HTML.

Use a hook when the output must be calculated during the MkDocs build, such as generating an index from the complete navigation tree. Use JavaScript when behavior happens after the page loads, and CSS when only presentation changes.

When adding or modifying a hook, keep the build safe and repeatable:

- do not modify source files during a build;
- derive paths from the hook or MkDocs configuration;
- keep repeated builds deterministic;
- preserve whitespace-sensitive elements; and
- inspect representative generated files after a clean build.

Browser interaction belongs in JavaScript, not hooks.

### Update versioned documentation

A versioned top-level section requires synchronized changes to:

1. `en/docs/<section>/<version>/`
2. The version groups under `nav:`
3. `extra.versioned_sections`
4. Redirects from unversioned URLs
5. Relative links affected by folder depth

Keep equivalent pages at the same tail path across versions. Put the newest version first and set the intended `default` explicitly.

Register the section under `extra.versioned_sections` using the exact title shown at the top level of `nav:`:

```yaml
extra:
  versioned_sections:
    API Gateway:
      slug: api-gateway
      default: "1.2.0"
      versions:
        - "1.2.0"
        - "1.1.0"
```

The immediate children under `nav: → API Gateway` must use the same version strings and order. Each version needs an overview page that can act as the fallback when an equivalent page does not exist.

The complete version-selector procedure is in `README.md` under **Adding a Version Selector to a Section**.

## Validate the contribution

### Required checks

Run a clean build and a whitespace check for every contribution:

```bash
cd en
python -m mkdocs build --clean
git diff --check
```

If JavaScript changed, also run the syntax check:

```bash
node --check docs/assets/js/theme.js
```

If the optional Node.js tools are installed, run the repository's spelling, link, and build checks:

```bash
cd en
./serve.sh
```

Compare warnings with the base branch and introduce no new warnings.

## Prepare the pull request

Give reviewers enough context to understand and verify the change. Include:

- the reader or maintainer problem;
- the pages or components changed;
- the checks you ran;
- screenshots for visual changes; and
- relevant pre-existing warnings or follow-up work.

Keep generated and personal files out of the pull request. Exclude:

- `en/site/`;
- virtual environments;
- editor settings; and
- unrelated formatting changes.

## Review checklist

### Content

- The page has one purpose and a descriptive title.
- Steps are complete and technically accurate.
- Terminology matches the product UI.
- Navigation, `llms.txt`, vendor hubs, and redirects are updated where required.
- Links and images are accessible and resolve correctly.

### Design and behavior

- Styles use the correct partial and existing design tokens.
- Light, dark, mobile, and keyboard states work.
- JavaScript works after instant navigation.
- No generated or bundled file was edited.

### Build

- `git diff --check` passes.
- A clean MkDocs build succeeds.
- JavaScript syntax checks pass where applicable.
- No new build, link, or browser-console warnings appear.
