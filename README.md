# FluxNative for Claude

Build and edit the native iOS and Android apps, and the websites, you make in [FluxNative](https://fluxnative.app), from Claude Code, claude.ai or Cowork.

## What it does

FluxNative builds two kinds of project: Expo + React Native apps for iOS and Android, and websites in React + Tailwind (a one-page landing page, a site with several pages, or a web app with sign-in), which deploy to your own host. FluxNative also builds AI features in apps and websites on your own provider key, assistants that use tools and outside MCP servers, and an MCP server for your app so ChatGPT, Claude and Cursor can use it (/docs/mcp-server). This plugin connects Claude to your FluxNative account and teaches it how to work on those projects:

- **The FluxNative connector**, a remote MCP server at `https://mcp.fluxnative.app/mcp`. One connection reaches every app and website you can edit, in every workspace: Claude lists them, creates a blank one, and works on any of them by its id. It reads and changes the source, runs the checks, looks at and taps through a live preview, places app screens from FluxNative's screen templates, searches its Library, and administers an app's connected backend.
- **Skills** that tell Claude how to do that work well:
  - `app-workflow`: find or create the project, read its contract, then read before writing, make safe edits, keep FluxNative's source structure and check the result.
  - `preview-verification`: build the preview, walk the screen, read console and network logs, and report only what was seen.
  - `screen-templates`: plan an app's screens, place each from FluxNative's screen templates in your app's look, and swap one for another look.
  - `supabase-rls-audit`: audit a connected Supabase project's row-level security, grants and storage buckets, and fix them with your consent.
- **Commands:**
  - `/fluxnative:apps [name]` lists your apps and websites.
  - `/fluxnative:connect <app>` picks one of them for Claude to work on.

Claude cannot build, upload or submit an app, or deploy a website, through this plugin. Native builds, store uploads, review, release and website deploys stay in FluxNative, where you start them.

## Requirements

- A FluxNative account whose workspace plan includes remote MCP (Creator, Pro or Business; the Free plan does not).
- Claude Code, or a claude.ai plan that supports plugins and connectors.

## Install

**Claude Code**

```bash
claude plugin marketplace add fluxnative-app/fluxnative-claude
claude plugin install fluxnative@fluxnative
```

Start a session, run `/mcp`, select the FluxNative server and choose **Authenticate**. Your browser opens FluxNative's sign-in and consent page. Then try `/fluxnative:apps`.

**claude.ai and Cowork**

Add the plugin under **Customize › Plugins**, from the directory or with **Add marketplace** and this repository. Open the plugin's **Connectors** tab and click **Connect** to sign in to FluxNative.

## Authentication

The plugin's connector signs in with OAuth: your editor opens FluxNative's consent page once, and refreshes its access by itself. The plugin holds no key, token or password, and asks for none. Revoke its access at any time under **Settings › Editors**.

To connect Claude Code without a browser, create a connection key in the FluxNative builder under **Settings › Editors** and add the server the way that page shows, instead of installing this plugin. Use one or the other, never both, and never paste a key into a chat.

## How it works

The connector is one connection to your whole account. `list_apps` and `create_app` find and make projects; every other project tool takes the project's id, so Claude can move between your apps and landing pages without adding another server or signing in again. The Library searches take no project: they are the same for all of them.

`create_app` takes `kind` `app` or `web` (a website, with `web_shape` `landing`, `site` or `webapp`); `landing` still works as an alias for a one-page website.

On an app Claude has the source, check, preview, Android signing, backend, screen template and Library tools; on a landing page, the source, check and preview tools. A backend tool on an app without that backend is refused by name, and you connect the backend under the project's App settings in the FluxNative builder. Every source change is saved as a revision you can see and undo in the FluxNative builder. Placing or swapping a screen from a template spends your workspace's FluxNative credits, as it does in the builder. Backend tools and taps in the live preview change your backend's live data (database, users, storage, functions), which no revision undoes: Claude Code asks before each of those calls.

## Usage

Ask in plain words and name the project:

- "Show my FluxNative apps."
- "Create a blank FluxNative app called Pocket Budget for tracking shared expenses."
- "In my Recipe Box app, add a favorites tab and check it in the preview."
- "Why is the login screen in Habit Tracker blank?"
- "Audit the Supabase rules of my Bookshelf app before I ship."
- "Tighten the hero copy on the Recipe Box landing page and check it on a phone."

## Data and privacy

- The plugin contains instructions only: no scripts, no hooks, no executables, and nothing that runs on your computer.
- Claude reaches FluxNative only through the connector at `https://mcp.fluxnative.app/mcp`, after you sign in with OAuth.
- What Claude sends to FluxNative: the tool calls it makes, which carry the source it writes, files you ask it to upload, search queries for the Library, and actions in the live preview. A tap in the preview runs the real app and can reach the app's connected backend.
- What comes back: your project's source, check results, preview screenshots, page text and logs, screen templates and Library items, and the public settings of a connected backend. Backend credentials, signing passwords and keystores stay on FluxNative's servers and are never returned.
- FluxNative records each tool call on a project in the workspace's activity log (who, which app, which tool, the outcome and how long it took), never its arguments or your conversation.
- Access follows your FluxNative permissions and is checked on every request. Revoke it at any time under **Settings › Editors**.
- Privacy policy: https://fluxnative.app/privacy. Terms: https://fluxnative.app/terms.

## Support

Documentation: https://fluxnative.app/docs/remote-mcp. Help: support@fluxnative.app, or https://fluxnative.app/legal/support.

## License

MIT. See [LICENSE](LICENSE).
