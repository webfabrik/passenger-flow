# Passenger Flow

Static wayfinding display (Schiphol style). `index.html` reads a message from
Firebase Realtime Database (`messages/links` or `messages/rechts`) and shows it
full screen.

| Branch   | Firebase path     | URL                                          |
| -------- | ----------------- | -------------------------------------------- |
| `master` | `messages/links`  | https://passenger-flow.netlify.app           |
| `links`  | `messages/links`  | https://links--passenger-flow.netlify.app    |
| `rechts` | `messages/rechts` | https://rechts--passenger-flow.netlify.app   |

## Deployment (Netlify)

- **Project:** `passenger-flow` (https://app.netlify.com/projects/passenger-flow)
- **Repository:** `webfabrik/passenger-flow`, production branch `master`
- **Branch deploys:** `master`, `links`, `rechts`

There is no build step: the repository root is published as is.

### Build settings

Use these values when linking the repository in Netlify
(Project configuration → Build & deploy → Continuous deployment):

| Setting           | Value                    |
| ----------------- | ------------------------ |
| Base directory    | *(empty)*                |
| Build command     | *(empty)*                |
| Publish directory | `.` (repository root)    |
| Functions dir     | *(empty)*                |
| Node.js version   | 24.x (Dependency management) |

`netlify.toml` also sets `publish = "./"`, so it takes priority over the UI value.

Prerendering is off: the page needs no prerendering, and the prerender
extension needs Node.js 20 or later.

### Manual deploy with the Netlify CLI

```sh
netlify status                       # check the linked project (.netlify/state.json)
netlify deploy --dir . --prod        # deploy the working tree to production
```
