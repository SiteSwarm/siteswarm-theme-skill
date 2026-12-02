# Package and hand off a SiteSwarm theme

The authoring and preview workflow runs locally. Hosted upload needs a SiteSwarm account and authorization for the destination.

## Plain HTML ZIP through MCP

Use this workflow for a ready-to-serve static site. ZIP its deployable files with `index.html` at the root and include the CSS, JavaScript, and images the pages reference. SiteSwarm serves the files as uploaded at their original paths.

1. Confirm the target account and theme. Use `create_theme` if the user wants a new theme.
2. Check that the connected MCP server's `upload_theme_archive` accepts `archive_format: "plain_html"`. Upload the ZIP with that format and a caller-generated idempotency key. Poll `get_theme_upload` for the completed `theme_version_id`.
3. For an existing site, call `assign_theme_version_to_staging` with the returned version. For a new site, pass the version as `staging_theme_version_id` to `create_site`.
4. Open the site's staging URL and check its pages and assets. Follow the publishing and indexing guidance below when the user asks to publish.

See the [public MCP upload example](https://app.siteswarm.co/docs/automation/mcp#upload-a-plain-html-site) for the request format.

## ZIP handoff

From the skill directory, package the finished theme with Python 3.9 or newer:

```sh
python3 scripts/package-theme.py /path/to/my-theme /path/to/my-theme.zip
```

The archive opens directly to `layout/`, `templates/`, and other theme files. The helper includes supported theme paths and omits local configuration such as `.siteswarm.yml` and `.hostnet.yml`. Inspect the archive and check that sample data and assets are cleared for the receiving account. Upload it under **Themes** to a new theme when the user wants an isolated copy.

## CLI handoff

Use `swarm env add staging` to configure the account and server privately. Check the target account and existing theme mapping before a push. With authorization, create an isolated account theme:

```sh
swarm push ./my-theme --env staging --create --theme-name "My Theme"
```

Updating an existing theme requires a confirmed theme ID. A push changes shared theme source in the selected account. A numbered version is the review point. Confirm the version shown in the dashboard before assigning it to the intended site's **Staging** environment. The environment name in the CLI is a connection label. The dashboard assignment is what selects a version for a site's staging URL.

Review the staged site with its actual settings, records, assets, and URLs. For draft fields, save a temporary value for one record, reload its preview, check a second record and the production URL, then clear the test value. Use the site's publish action only with explicit production authorization.

New sites have search engine indexing off by default. With indexing off, production `robots.txt` disallows crawling and SiteSwarm's Liquid SEO helpers emit `noindex, nofollow`. The dashboard shows an advisory before publishing. When publishing through MCP, check `get_site_seo` first and report any `indexing_disabled` warning to the user. Both MCP publish tools and the REST publish endpoint also return the warning on success.

When the site owner explicitly wants search indexing, save **Allow search engine indexing** under **Configuration → SEO**, or use MCP `update_site_seo` with `seo: {"allow_indexing": true}`. The choice takes effect on production when saved. Staging stays blocked from crawling.

See [validation and versioning](https://app.siteswarm.co/docs/theme-development/validation-and-versioning) and [ZIP uploads](https://app.siteswarm.co/docs/themes/upload-a-zip).
