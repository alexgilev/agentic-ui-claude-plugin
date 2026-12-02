---
name: agentic-ui
description: Use when the user asks to recreate, rebuild, build or review an Agentic UI component or screen template (agent chat, inbox) from the Agentic UI docs site, names Agentic UI, or works in a project that uses @agentic-ui/design-system. Not for other UI libraries.
---

# Recreate an Agentic UI component or screen

This skill tells the assistant how to build or recreate a component or a screen template of the Agentic UI docs site one-to-one in the user's project. The steps have a fixed order, given in the section "Workflow". The tools of this plugin are read-only. They return published Agentic UI contracts. They do not change files, accounts or designs. Where the tool list shows `setup_package_access`, that tool can also return a short-lived credential for the package registry.

## Fidelity locks

These rules apply to every step.

- Use only the tools in the tool list, and only the components, props, values, tokens and import paths that the tools and the installed package show. Never invent one.
- If a result is `found: false` or an error, say what is missing. Do not guess, and do not use a similar item in its place.
- Never write a raw hex color or a raw pixel value.
- Never ask the user for a password, key or token in the conversation.
- Never print, `cat` or echo the user npm config or a registry token, and never write a key or a token into a project file, a URL or a reply.
- Build only from the package imports. Never copy raw component source, and never redraw an icon: use the icon names and imports that the answers give.

## Example prompts

1. One component, steps 1 to 3: "Recreate the Button from the Agentic UI docs in this project: primary style, size md, label Get started."
2. One component with all its states, steps 1 to 3: "Rebuild the Upload area component from the Agentic UI docs one-to-one, with each state that its stories show, and list every token you used."
3. A full screen template, steps 1 to 4: "Recreate the Inbox screen from the Agentic UI docs in this project, exactly as the Screens page shows it."
4. A full screen template, steps 1 to 4: "Rebuild the Agent Chat screen from the Agentic UI docs, and report each part that you could not match."

## Workflow

Do these steps in this order for every component, screen or page. Stop at the first step that fails and say why.

1. Check the connection: the section "Before the first lookup".
2. Set up package access: the section "Package access". Skip it when `npm whoami --registry=https://mcp.agenticui.dev/npm/` already prints `agentic-ds-buyer`.
3. Install `@agentic-ui/design-system` with the project's package manager (see its lockfile): `npm install @agentic-ui/design-system`, `pnpm add`, `yarn add` or `bun add`.
4. Apply the document setup once at the app root: `recreate.setup` of the component answer, as it is. It imports `styles.css` and then `document.css`, which sets the body font and resets the body margin to the zero spacing token (`--spacing-padding-none`), and gives the font links and the theme attribute.
5. Search, and pick the composed component or template over its parts: step 1 of "Fetch the component rules". For example, take `navbar` over `navbar-link`, and `agent-chat` over the chat parts.
6. Get the component with its story arguments and data: the served recipe of every story, all its pages joined, and each raster that it lists. The section "Each story's recipe" says how.
7. Build the page or component: steps 2 to 4, from the package imports only, and rebuild each story from its recipe. Read the contract of each component that you place with `get_contract` first: the skill `agentic-ui-contracts`, part 1.
8. Self-check against the story: the section "Report the result". Run the contract checker on the code and fix every error before you report: the skill `agentic-ui-contracts`, part 2.

## Setup

The lookups need the tools of this plugin. Code in a project also needs the `@agentic-ui/design-system` package. A question that needs only the tools does not need the package. Give the user the steps below for their app, then stop, in two cases only: the section "Before the first lookup" sends you here, or the user asks for code in a project that does not have the package.

### An app that shows only the reply

1. Connect Agentic UI in the app. After a sign-in error, connect it again. The first time the assistant uses a tool, the app opens the Agentic UI sign-in page in the browser. Sign in with an Agentic UI account that includes design-system access, then select Allow.
2. The assistant writes the code in the reply. Copy the code into a project that has the package.

### An app that works in the project files

1. Open the list of servers in the app and read the state of the server `agentic-ui`. If it is connected and no call failed with a sign-in error, the setup of the tools is complete.
2. If `agentic-ui` is not connected, or a call failed with a sign-in error, sign in again from that list. A session that has ended can still show as connected. The app opens the Agentic UI sign-in page in the browser. Sign in with an Agentic UI account that includes design-system access, then select Allow.

If the sign-in does not complete, tell the user that the tools of this plugin are not available in this app now.

### The package

The package comes from the Agentic UI registry, which needs registry access on the user's machine. The section "Package access" says how to check it, how to set it up from this connection, and what the user does when that is not possible. Do not ask the user to put a key or a token, or a text that holds one, in the conversation. Do not install a package with a different name in its place.

## Before the first lookup

Do this one time in each conversation.

The names in this skill are the names in this plugin's tool list. Call a name only when that list shows it.

1. Call `check_connection`.
2. Call `get_source_info` and keep the data version label for the report.

If a name from this skill is not in the tool list, do not stop yet. Look for the setup skill in this plugin. If the setup skill has a table of earlier tool names, use that table for every step of this skill: call the earlier name that the table gives in place of each tool name. Start again at item 1 of this section with the earlier names. Then continue with step 1.

If there is no table, read the tool list. When it has a tool for the same step, call that tool and continue. Match the step by the work, not by the name in this skill: confirm the connection, read the data version, search components, read one component, read its spec, search tokens, read one token, search guidelines, read one guideline, read the theme status, search docs, read one doc, or read the library index. Match the two recipe tools of the section "Each story's recipe" the same way: read one story's recipe, or read one story image. Match the two contract tools the same way: read one component contract, or check code against the contracts. Do not tell the user that a name from this skill is missing, and do not stop, only because the list uses a different name for that step.

If the tool list has no tool for the step, do one of these. Then stop.

- If the setup skill identifies this package as the desktop profile, the package uses the key-based server that the user sets up. Tell the user to check the key setup in the setup skill. Do not tell the user to connect again in the app.
- Otherwise, give the user the Setup steps for their app.

If a call fails with a sign-in error, choose between the same two actions. With the Setup steps, tell the user to sign in again, also when the app shows the server as connected. Then stop.

## Package access

Do this in the project folder, before the install. The user sends no key, token or secret in the conversation.

1. If you cannot run commands in the user's project, go to item 5. Otherwise run `npm whoami --registry=https://mcp.agenticui.dev/npm/`. If it prints `agentic-ds-buyer`, registry access works: continue with step 3 of "Workflow". If it fails with ENEEDAUTH or E401, go to item 2. If it fails in another way, for example E429, an HTTP 5xx status or a network error, tell the user that the registry is not available now, and stop.
2. If the tool list shows `setup_package_access`, call it with no input. If it does not, go to item 5.
3. The answer has `configured: true`: do what its `next` says, with its steps. Add the `npmrc` line to the project `.npmrc` if it is not there, and create the file if it is missing. In a project that uses Yarn 2 or later, skip the `registry` step and go to item 5, because Yarn does not read the npm config. Otherwise run the `registry` step command exactly as written, as one command. It saves a registry credential in the user npm config. Do not repeat the command or its credential in a reply, a file, a URL or a commit. Then run the `check` step. If it prints `agentic-ds-buyer`, continue with step 3 of "Workflow". If it fails with ENEEDAUTH or E401, do not call `setup_package_access` again: tell the user that the registry does not accept this account for the package, and go to item 5. If it fails in another way, tell the user that the registry is not available now, and stop.
4. The answer has `configured: false`: package access from this connection is not available yet. Give the user its `message`, and say that the signing secret is a setting on the Agentic UI side, so the user has nothing to send. Then do its `npmrc` step: add the line to the project `.npmrc` if it is not there, and create the file if it is missing. The line holds no secret. Then go to item 5.
5. Tell the user that the page `https://agenticui.dev/installation` gives the steps to set up registry access, that the user does them outside this conversation, and that the user tells you when they are done. Do not ask the user to paste a key, the copied install prompt or the output of `npm config` into the conversation. Then wait for the user.
6. When the user says the steps are done, continue with step 3 of "Workflow" if you cannot run commands in the user's project. Otherwise run `npm whoami --registry=https://mcp.agenticui.dev/npm/`. If it prints `agentic-ds-buyer`, continue with step 3 of "Workflow". If it does not, tell the user that the registry does not accept the setup yet, give the page again, and stop.

The credential of a `configured: true` answer ends at its `expiresAt` time, 60 minutes after the call. When the registry answers E401 or HTTP 401 after a `check` step that printed `agentic-ds-buyer`, call `setup_package_access` again and do item 3 again. When the registry answers E401 or HTTP 401 and no answer was `configured: true`, do items 5 and 6 again. If `setup_package_access` returns an error, do what the section "Errors" says.

## 1. Fetch the component rules

1. Call `search_components` with the name on the docs page, for example `button` or `text input`.
2. Call `get_component` with the id of the hit that is the component that you search for. Find that hit by its `id` and its `title`. The first hit is not always that component. Read every story and its `recreate` pointer, the props, the accessibility notes and the `forbidden` values. Then read the recipe of every story: the section "Each story's recipe".
3. Call `get_component_spec` with the same id. Read the allowed values of each prop and the `forbidden` list.
4. Call `search_guidelines`, then `get_guideline` for at least `code`, `tokens` and `motion`.
5. Call `get_theme_status` before you use a theme. Do not use a theme that is not shipped.

Then read the whole contract of the component: call `get_contract` with the `id` of the `contract` field of the `get_component` answer, and join its pages when it has `pageCount`. The contract comes from the code, the source of truth, and lists every prop, value, default, state, token and forbidden combination. The skill `agentic-ui-contracts` says how to use it.

Use only the props and values that these results show. Write each value exactly as the spec writes it, with the same case and spaces. If the search finds nothing, or no hit is that component, try one narrower word. If there is still no hit for that component, tell the user that the component is not published. Do not read a different hit in its place.

For other questions, call `search_docs`, then `get_doc`. Call `get_library_index` for a list of the library contents.

### Each story's recipe

For each story, use its served recipe: rebuild the story from it, list what it does not serve, and never invent it. A story of the `get_component` answer has a recipe when it carries `recreate: { story, available: true }`. Two tools serve the recipes: `get_recreate` (title "Get story recreate") and `get_asset` (title "Get story asset"). The local server uses the same names, and the key-based server names them recreate_get and asset_get. Call them only when the tool list shows them.

1. Call `get_recreate` with `{ name }`, where `name` is the `story` of the pointer. When the answer has `pageCount`, call the tool again with `{ name, page }` for page 2 and each later page up to `pageCount`. Join the `text` of every page in page order, and read the joined text as one JSON answer. Its `entry` is the recipe of that story. When the answer has `blobs`, the entry holds content that other stories of the component share, as references. Fetch each hash in `blobs` once for the component: call `get_recreate` with `{ name: <hash> }`, then `{ name: <hash>, page }` up to `pageCount`, and join the `text` of every page in page order. Check that the joined text has that SHA-256. Then replace each `{ "$blob": <hash> }` with that text, each `{ "$json": <hash> }` with the JSON value the text parses to, and each `{ "$chunks": [...] }` with its parts joined by a blank line (two newlines).
2. Rebuild the story from the entry, and keep every part of it:
   - The stage: the wrapper elements that `render` puts around the components, with each class in `stageClasses` and the CSS that the installed package stylesheet has for that class. If the stylesheet does not define a class, report it. Do not write its CSS by hand.
   - Every instance: each package component that `render` places, in the same order and nesting, with the `args` of the entry. `render` ends with `export function <story name>(args)`: pass it the `args` of the entry. Keep the copy that `render` inlines and the strings of `copy` (`summary` and `docsCopy`) word for word.
   - The state: each item of `state`, a state value of the render, with its `initial` value.
   - The end state: the frame of `endState`, which the story shows after its play steps. Build the page so that it rests on that frame.
   - The imports: the names in `components`, from the package root only.
3. `omits` lists what the recipe does not serve. Report each item in the result as not served, and never invent it. The one exception is a raster that `assets` lists: item 4.
4. A raster image the story renders (`.png`, `.webp` and the like) is not inlined: `assets` lists each one as `{ path, hash, bytes, mime }`, and `render` holds its repo path as a string constant, `const <binding> = "<path>";`. For each one, call `get_asset` with `{ path }`. The answer gives `download: { url, expiresAt }`, a signed link that lives one hour. Download it to a file in the project with one shell command: `curl -fsSL "<url>" -o <file>`. On Windows, `curl.exe` takes the same flags, or in PowerShell run `Invoke-WebRequest -Uri "<url>" -OutFile <file>`. Then check the file: `shasum -a 256 <file>` must print `hash`, and `wc -c < <file>` must print `bytes`. In PowerShell, `(Get-FileHash -Algorithm SHA256 <file>).Hash.ToLower()` must print `hash` and `(Get-Item <file>).Length` must print `bytes`. Then point that binding at the saved file instead of the path. Use that exact file. Never type the image bytes or base64 yourself, and never use the link as an image source in the app. Never use another image, a placeholder or a redrawn image in its place. With no shell or network access, or if the download or the check fails, report the image as not matched.
5. When the tool list has no recipe tool, or a story carries no `recreate` pointer, the story has no served recipe. Say so in the report, build only what the props, the spec and the story's own `args` show, and report each part of the story that you could not match.

## 2. Write the import line

```tsx
import { Button } from "@agentic-ui/design-system";
```

<!-- BEGIN GENERATED: document setup -->
```
// App entry, once:
import "@agentic-ui/design-system/styles.css";
import "@agentic-ui/design-system/document.css";

<!-- index.html, in <head>: -->
<link href="/fonts/fonts.css" rel="stylesheet" />

// Theme, "light" or "dark", on <html> and <body>:
function applyTheme(theme) {
  document.documentElement.setAttribute("data-theme", theme);
  document.body.setAttribute("data-theme", theme);
}
applyTheme("light");
// applyTheme("dark");
```

- The package has three import paths: the package root for every component, then `@agentic-ui/design-system/styles.css` and `@agentic-ui/design-system/document.css` for the styles, in that order. Do not write a deeper path.
<!-- END GENERATED: document setup -->
- Import the styles one time, at the entry of the app.
- The `get_component` result has `recreate` for a component that the package exports. It gives the import line in `import` and the stylesheet import in `css`. Use both as they are. Its `usage` shows only the default story: build each story from its recipe, as the section "Each story's recipe" says.
- If `recreate` is missing or `null`, the export name is the story file name in `sources.csf` of that result: `src/molecules/UploadArea.stories.tsx` gives `UploadArea`. The `name` field is a display name and is not always the export name.
- Before you import a name, find it in the type file of the installed package, `node_modules/@agentic-ui/design-system/dist/index.d.ts`. If the type file does not export the name, say that the installed package does not export it. Do not build the component by hand, and do not import it from a different path. Do not give a cause that you did not confirm: the installed version can be earlier than the contract, or the result can be a set of example stories with no component of its own. A screen template is the one exception: step 4 says how to import or build it.
- If you cannot read the project files, say that you did not confirm the export name.
- When you show a sample component in a chat reply, write it in a markdown code fence or as plain TSX. Do not rely on an artifact sandbox importing `@agentic-ui/design-system`. That sandbox cannot load this private package.

## 3. Apply the tokens

1. Call `search_tokens` for each color, space, type, radius, shadow or motion value that your own markup needs.
2. Call `get_token` for each token name that you use.

- Use the CSS variable in `cssVar`, for example `var(--spacing-padding-8)`.
- A radius token, a grid style and a screen size are exceptions. They have one variable for each mode or property, and the stylesheet does not define the name in `cssVar`. Use the name in `cssVars` for the mode or the property that you need, for example `var(--border-radius-16-default)` for the mode `DEFAULT` of a radius, or `var(--layout-screen-desktop-1280-800-width)` for the width of a frame.
- A text style has no CSS variable. It has a class in `cssClass`. Use that class.
- Do not write a token name that the tools did not return.
- If the stylesheet of the installed package, `node_modules/@agentic-ui/design-system/dist/styles.css`, does not define the variable name that you use, the installed version does not include that token. Say so. Do not write its value by hand.
- A component from the package has its own tokens. Do not restyle it. Set no padding, fill, border, radius, type, icon color or hover on it. Use tokens only for the layout that you add between components.

## 4. Compose the template

Do this step only for a screen template. This skill covers two screen templates: Agent Chat and Inbox. The docs site shows them on its Screens page.

| Screen | Id for `get_component` and `get_component_spec` |
| --- | --- |
| Agent Chat | `agent-chat` |
| Inbox | `inbox` |

If the tools return a screen template that is not in this table, do not do this step for it. Tell the user that this skill does not cover that template.

1. Read the screen contract. Call `get_component`, then `get_component_spec`, with the id of the screen. Read every story and its recipe (the section "Each story's recipe"), the frame size, the layout, every part of the screen, the accessibility notes and the `forbidden` list.
2. The contract names the components that the screen composes. Do steps 1 to 3 for each one. Write the words of a name apart in the search, for example `tab group` for TabGroup.
3. Call `get_guideline` with the name `composition`, then with each rule id that it lists. These rules apply to every screen.
4. Look for the export name of the screen in the type file of the installed package, as in step 2. If the type file exports it, import the screen from the package root and set only the props that the contract shows. If the type file does not export it, import each composed component from the package root, and build the parts that belong to the screen from tokens only. These parts are the layout and each part that the contract calls template-local. If you cannot read the type file, import the screen only when the `get_component` result of the screen has `recreate` with an import line. When it has none, do what this item says for a screen that the type file does not export. In both cases, say that you did not confirm what the installed package exports.
5. Keep the structure, the order, the content and the props of the contract and of each story's recipe, at its frame size. The recipe carries the content of the story: its `args`, the copy in `render` and `copy`, and its images in `assets`. The contract can give the shape of a prop without its content, for example the messages of a thread or the conversations of a list. Only when the story has no served recipe and the contract does not give that content, ask the user for it, or write sample content in the shape that the prop describes. Say in the report which content is sample content.
6. Compare your screen with each story in each shipped theme. Check hover, focus, the keyboard and reduced motion. Correct every difference.

If the contract names a part that the installed package does not export, do not put a different component in its place. Report the part as not matched.

## 5. Self-check and report the result

Compare the build with the recipe of each story before you report:

- Each instance: the same package component, in the same order and nesting, with the same args and values as the `args` of the entry, and the same copy, word for word, as `render` and `copy`.
- The stage: the same wrapper elements as `render`, with each class of `stageClasses`.
- The state and the end state: the `initial` value of each item of `state`, and the frame of `endState`.
- Each image: the file that the asset tool served for each item of `assets`, with its `hash`.
- No value from the `forbidden` list.
- The styles import of `recreate.css` at the app entry, the document setup of step 4 of "Workflow", and the `data-theme` value of each shipped theme.
- The contract checker: run `npx --no agentic-ui-check --json <files or folders>` in the project, or call `check_code` with the files, and fix every error until none is left. The skill `agentic-ui-contracts`, part 2, says how. If you cannot run it, say that the code is not checked.

Correct each difference. Then report:

- Name the components, props and tokens that you used.
- Give the data version label from `get_source_info`.
- List each item of `omits` as not served, and each story that has no served recipe.
- List each part that you could not match, with the tool result that stopped you.
- Give the contract `id` and `hash` of each component, and the error and warning counts of the last checker run.

## Errors

- A sign-in error: do what the section "Before the first lookup" says for a sign-in error.
- `invalid_input`: the message names the input. Correct that input and call the tool again.
- `not_found`: call the search tool that the message names, then call the get tool again with a valid name.
- `rate_limited`: wait the number of seconds in the message, then try one time again.
- `temporarily_unavailable`: tell the user that the service is not available now.
- `not_entitled`: tell the user that the account does not include design-system access. If the message has a link, give it.
