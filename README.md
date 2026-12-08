# coppit's Community Apps templates

Unraid Community Apps repository for apps maintained by David Coppit.

- `ca_profile.xml`: repository overview shown in Community Apps.
- `templates/`: one Docker app template per file.
  - `xeoma.xml`: Xeoma video surveillance ([coppit/docker-xeoma](https://github.com/coppit/docker-xeoma)).
- `plugins/`: one plugin wrapper per file.
  - `mosh.xml`: Mosh server plugin ([coppit/unraid-mosh](https://github.com/coppit/unraid-mosh)).

## Installation

Install from the **Apps** tab in Unraid (Community Applications) and search for Xeoma or Mosh.

## Maintenance notes

- Keep each template's `TemplateURL` pointed at the raw GitHub URL of that exact file.
- A plugin wrapper's `PluginURL` must match the `pluginURL` in the `.plg` file exactly.
- After pushing changes, run **Validate** and **Scan** in the Community Apps submit flow.
