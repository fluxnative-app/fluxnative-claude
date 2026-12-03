---
name: screen-templates
description: "Use when building, adding or restyling screens in a FluxNative app, or when the user wants a different look for one: plan the screens in the app spec, place each from FluxNative's screen templates with add_screen, swap one with swap_template, and design by hand only when none fits."
---

# Build app screens from FluxNative's screen templates

## When to use

- A new FluxNative app's first build, or a new screen in an app.
- The user wants another look for a screen, or names a kind of screen to add (a cart, a profile, onboarding).
- Not for a landing page: it is designed from the brief (the `app-workflow` skill).

## The Library's screen templates

FluxNative's Library holds finished screens from its own template apps. `add_screen` places one in this app: its look, words, records and photos, routed and marked built in `.fluxnative/app-spec.json`. You do not design those screens from pictures; you plan, place, then wire and polish.

| Tool | Does | Cost |
|---|---|---|
| `add_screen` | Places a screen from a template, or says to design it yourself with the closest shots | Spends the workspace's credits |
| `swap_template` | Places another template on a screen `add_screen` placed | Spends the workspace's credits |
| `search_flows` | The template apps' journeys, each with its ordered screen ids | Text only |
| `search_screens` | Templates by what they show, by `kind`, or by ids, with their images | A few hundred vision tokens per screen |

- `add_screen` and `swap_template` take `project`; the searches do not, the Library is the same for every project.
- `add_screen` picks the best fit without a search. Search when the user wants a particular look, or to name another template.
- Every search result names its template app (`app_id`, `app_name`); pass `app` to see more of one app's screens.
- Write a search query as one sentence about one screen or journey; keyword lists and style words rank badly.
- Hosts that render MCP Apps show flows and screens in an interactive view, where the user can pick one and hand its id back to you.

## Procedure

1. **Read the app first.** `kernel_api`, `src/theme`, and the design DNA (`.fluxnative/memory/design-dna.md`, with `design-screens.md`, `design-components.md` and `product-dna.md` beside it when the app has them).
2. **Plan.** In `.fluxnative/app-spec.json`, every screen the app needs is `planned`, with its title, route and a description of what it shows, and each journey is a flow. Write what the brief says about the app's domain, mood and imagery where the spec has a place for it.
3. **Place.** `add_screen` each planned screen in the main journey's order, with its `id`, `kind` and `purpose`; `template` names a template from `search_screens` when the user wants that look. The first placed screen sets the app's look.
4. **When none fits,** `add_screen` writes nothing and says so, with the closest templates' shots: design that screen by hand from kernel components, in the app's look, the shots as structure only.
5. **Wire and polish.** Connect the ways in (tabs, buttons, links), the screen's data through `src/services`, and its words with `edit_file`. Never rewrite a placed screen's layout; to change its look, `swap_template`.
6. **Another look.** `swap_template` with `screen` (the placed screen's id), and `want` (what should differ) or `template`. It is refused once the screen's layout code changed beyond its words.
7. **Verify** with `run_checks` and the `preview-verification` skill, and judge every screenshot before your report.

## Answers to expect

- A placement answers the new revision, the files it wrote and each file's SHA-256: pass it as `expected_sha256` on the next edit of that file.
- A conflict means someone changed a file since it was read: read again and retry once.
- Out of credits, nothing is placed: tell the user an owner or admin adds credits under Credits & billing in FluxNative.
- An imported, Commerce or migrated app was not laid out from templates: `add_screen` says to design the screen yourself, in that app's own conventions.

## Never

- Never retype a template's code from a search image; place it with `add_screen`.
- Never call `add_screen` or `swap_template` again just to try looks; each call spends credits. Ask the user which look they want first.
- Never copy another product's brand, copy, imagery or logo into the app.
- Never hard-code colors and sizes outside `src/theme`, or add a second icon family.

## Report

- The screens placed (id and template) and any designed by hand, with why none fit.
- What you wired and changed after placing, and what you could not verify in the preview.
