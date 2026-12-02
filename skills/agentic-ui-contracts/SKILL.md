---
name: agentic-ui-contracts
description: Use when writing, changing or reviewing UI code that uses @agentic-ui/design-system. Read the component contract of each component before you place it, and run the contract checker and fix every error before you finish. Not for other UI libraries.
---

# Check Agentic UI code against the component contracts

A component contract is the machine-readable record of one Agentic UI component. It comes from the code, which is the source of truth that the docs website shows. It lists the props, their values and defaults, the parts, the states, the tokens and the rules of that component. The contract checker reads code that uses the package and reports each place where the code breaks a contract or uses a raw value. The tools of this plugin are read-only, and the checker changes no file.

Do the two parts below every time you write UI with Agentic UI: part 1 before you write the code, part 2 before you finish. The skill `agentic-ui` covers the rest of the work: package access, the install, the document setup, the story recipes and the report.

## 1. Read the contract of each component you place

1. Find the component: call `search_components`, then `get_component` with the id of the hit that is the component.
2. The `get_component` answer names its contract in `contract: { id, hash, tool }`. Call `get_contract` with that `id`. You can also call `get_contract` with the export name, for example `Button`, or the story title, for example `Primitives/Button`.
3. When the answer has `pageCount`, call `get_contract` again with `{ name, page }` for page 2 and each later page up to `pageCount`. Join the `text` of every page in page order, and read the joined text as one JSON answer. Its `contract` field is the whole contract.
4. Write the code from the contract only:
   - `code.import` and `code.styles` are the import lines. Use them as they are.
   - `api.props` lists every prop. Pass only these props. For a prop with `values`, pass one of those values, written exactly as the contract writes it.
   - `api.reserved` lists props that take the name of a native attribute for a design meaning, for example `style` and `type` on Button. Pass a contract value there, never the native value.
   - `api.className` says how a class reaches the component. Do not restyle a package component with a class or a paint style. Change its look with its props.
   - `states` lists the states that the browser gives the component, such as hover and focus. Do not force a state with a prop in an app.
   - `rules.forbidden` lists the combinations that the contract does not publish. Do not use them.
   - `tokens` lists the closed tokens that the component reads. For the layout that you add between components, call `search_tokens`, then `get_token`, and use only the CSS variables that they return.
5. If `get_contract` returns `found: false`, say which component has no contract, and build only what `get_component` and `get_component_spec` show for it. Do not guess a prop or a value.

Keep the `id` and the `hash` of each contract that you used for the report.

## 2. Run the checker and fix every error

Check every file that you wrote or changed, and the CSS that it imports. Use the first way that works:

1. In the project, when you can run commands there:

   ```
   npx --no agentic-ui-check --json <files or folders>
   ```

   The command comes with `@agentic-ui/design-system`. It reads the contracts and the closed token set from the installed package. It needs `typescript` and `postcss` in the project. If it says that one of them is missing, install it as a dev dependency with the project's package manager, for example `npm install --save-dev typescript postcss`, and run the check again.
2. Through this plugin: call `check_code` with `files`, a list of up to 50 items of `{ path, content }`, where `path` ends in `.tsx`, `.jsx`, `.ts` or `.css` and `content` is the whole file text. A server that cannot run the checker answers `found: false` with `command`: run that command in the project, as in item 1.

Options, the same for both ways:

- `--recreate` (`recreate: true`) also checks a component that the code builds again by hand, with no package import, against the anatomy, the values and the roles of its contract.
- `--host <path>` (`hostPaths`) marks the files of another design system in the same project. The checker reads their custom properties and does not check them.

Read the result:

- Each finding has `rule`, `severity`, `file`, `line` and `message`. The text output ends with one line for each rule that gives its fix, and the `check_code` answer gives the same fixes in `fixes`.
- The command exits 0 when no finding is an error, 1 when at least one is an error, and 2 on a usage error or a missing dependency.

Fix every finding with the severity `error`, then run the check again. Repeat until no error is left. Fix each warning too, or say in the report why it stays.

Fix a finding in the code, never around it:

- Do not add a type escape, a comment or a cast to hide a finding.
- Do not invent a prop, a value or a token to make a finding go away. Read the contract again with `get_contract`, or the token with `get_token`.
- Do not declare a closed token again, and do not write a rule for an internal class of a component.

If you cannot run the checker in any way, say in the report that the code is not checked. Do not report it as checked.

## 3. Report

- The contracts that you used, each with its `id` and `hash`.
- The way you ran the checker, the files that it checked, and the counts of errors and warnings of the last run.
- Each warning that stays, with the reason.
- Each component that had no contract.

## Errors

- `invalid_input`: the message names the input. Correct that input and call the tool again.
- `not_found`: call the search tool that the message names, then call the get tool again with a valid name.
- `rate_limited`: wait the number of seconds in the message, then try one time again.
- `temporarily_unavailable`: tell the user that the service is not available now.
- `not_entitled`: tell the user that the account does not include design-system access. If the message has a link, give it.
