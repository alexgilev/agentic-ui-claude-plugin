# Agentic UI

Agentic UI gives the assistant read-only access to Agentic UI components, design tokens, specs and guidelines. It helps you build and review interfaces with the published Agentic UI contracts.

## What this plugin contains

- One skill, `agentic-ui`. It gives the steps: find a component, read its spec, apply the design tokens, then check the guidelines.
- One remote MCP server declaration. The plugin contains no program code, no scripts and no keys.

## How to install

This repository is also a plugin marketplace. In a session, run:

```
/plugin install agentic-ui --marketplace alexgilev/agentic-ui-claude-plugin
```

This needs Claude Code 2.1.275 or later. On an older version, use the shell commands below.

Or, from your shell, add the marketplace and then install the plugin:

```
claude plugin marketplace add alexgilev/agentic-ui-claude-plugin
claude plugin install agentic-ui@agentic-ui
```

If a session is already open, run `/reload-plugins` to load the plugin.

## What it connects to

The plugin connects to one server: `https://mcp.agenticui.dev/mcp`. All traffic uses HTTPS. The server has 13 read-only tools. No tool changes your files, your account or your designs. Some apps also list one more tool, `setup_package_access`, which sets up access to the Agentic UI package registry. When package access is available for your account, it returns a short-lived registry credential, and the assistant saves it in your user npm settings so that it can install the package.

## What it sends

When the assistant calls a tool, the app sends the tool name and the tool inputs to the server. The inputs are search words or the name of a component, token, guideline or document. The app also sends your access token. The plugin does not send your files, your conversation history or your location.

## How to sign in

The first time the assistant uses a tool, the app opens the Agentic UI sign-in page in your browser. Sign in with an existing Agentic UI account that includes design-system access. The app keeps the access token. You do not enter a key or a password in the conversation. Your connection stays until you disconnect it. Signing out of the Agentic UI website, or setting or resetting your password, does not disconnect it. It ends if you disconnect it, if a charge is refunded or reversed, or if you delete your account. A ban blocks all access while it lasts. To stop access, disconnect Agentic UI in the app. If the assistant saved a registry credential, that credential stops working on its own within 60 minutes.

## Privacy and terms

- [Privacy policy](https://agenticui.dev/privacy)
- [Terms of use](https://agenticui.dev/terms)

## Support

For help, email support@agenticui.net.

## License

See the `LICENSE` file.
