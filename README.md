# MY VSCODE COPILOT INSTRUCTIONS

These are my custom instructions for GitHub Copilot in Visual Studio Code. They help tailor the AI's suggestions to better fit my coding style and preferences.

## Definitions: What Each Setting Does

Here’s a simple breakdown of what each setting is for.

- 🧑‍🏫 Instructions (`.instructions.md`) <br/>
  What it is: A set of persistent rules and guidelines you give to Copilot. It reads these instructions every time you interact with it in your workspace. Use it for: Telling Copilot how to behave. This is your main tool for customization.

  - "Adhere to the SOLID principles."
  - "Always use TypeScript."
  - "Write all function comments in JSDoc format."
  - "Our project's component style is functional, not class-based."

- 📝 Prompt Files (`.prompt.md`) <br/>
  What it is: A library of reusable, on-demand prompts for specific tasks you do often. You run them manually with a slash command (e.g., `/new-component`). Use it for: Automating repetitive, multi-step tasks.

  - `/add-tests`: A prompt that generates unit tests for a selected function.
  - `/review-pr`: A prompt that tells Copilot to check the selected code for common errors and adherence to your style guide.
  - `/create-react-component`: A prompt that scaffolds a new React component file, a style file, and a test file.

- 🤖 Modes (ask, edit, agent) <br/>
  What it is: These control Copilot's behavior for a single request.

  - ask: The default chat mode. Good for general questions.
  - edit: For making specific changes to your code (e.t., "refactor this function to be async").
  - agent: The most powerful mode. You give it a high-level goal (e.g., "/add-dark-mode-to-app"), and it will autonomously plan and execute the task across multiple files, including creating files, writing code, and debugging.

- 🔌 MCP Servers (`mcp.json`) <br/>
  What it is: This is an advanced feature. "MCP" (Model Context Protocol) allows Copilot to connect to and use external tools and services. Use it for: Giving Copilot new superpowers that go beyond just code.

  - Connect to a documentation website to fetch live API info.
  - Connect to the GitHub API to list your open issues.
  - Connect to a database to run a query.

- 🧰 Tool Sets (`.jsonc`) <br/>
  What it is: A simple organizational feature. It lets you group multiple tools (like built-in tools or MCP server tools) under a single name. Use it for: Making it easier to manage and reference groups of tools in your prompts. For example, you could create a #database-tools set that includes "run-query" and "list-tables".

## Which One Should I Use?

### 🥇 For Customizing Copilot to Your Project: Instructions

If you want Copilot to match your team's coding standards and project architecture, start here.

By creating a .github/copilot-instructions.md file, you train Copilot on your project's specific rules. This is the single most effective way to make its suggestions consistently useful and relevant to you, saving you time on every single interaction.

Example:

```markdown
"All new React components must be functional components using TypeScript and CSS Modules. Do not use default exports."
```

### 🚀 For Increasing Copilot's Abilities: Agent Mode & MCP Servers

If you want Copilot to do more than just suggest code, focus on these.

Use Agent Mode when you have a complex task you want to delegate, like "Add a new '/dashboard' route, create the page component, and link it in the navbar." This mode will plan and execute the entire task, acting more like an autonomous teammate.

Explore MCP Servers when you find yourself wishing Copilot could interact with other services. Setting up a server to access your project's GitHub issues, for example, can dramatically speed up your workflow.

### ⚡ For Boosting Your Personal Productivity: Prompt Files

If you find yourself typing the same complex prompts over and over (like "create a new service file for X and a test file for it"), use Prompt Files.

Taking 10 minutes to save these tasks as reusable slash commands (e.g., `/new-service`) will save you a huge amount of time in the long run.

## Personal Preferences Settings

If you want to keep your instruction files in a specific folder, like `~/my-copilot-rules/`, you can tell VS Code to look there using a setting.

Open your User settings.json file.

Open the Command Palette (`Ctrl+Shift+P`).

Type and select `Preferences: Open User Settings (JSON)`.

Add the `chat.instructionsFilesLocations` setting, pointing to your folder. You can use an absolute path.

```json
{
  // ... your other settings
  "chat.instructionsFilesLocations": {
    // You can use an absolute path to your home directory
    "/Users/your-username/my-copilot-rules": true
    // On Windows, it might look like:
    // "C:\\Users\\your-username\\my-copilot-rules": true
  }
}
```

Create your instruction files inside that `~/my-copilot-rules` folder.

To make your global rules apply only to Golang or only to Markdown, add `applyTo` frontmatter to the top of your instruction file.

For example, you could have a file named `~/my-copilot-rules/golang.instructions.md`:

```markdown
---
applyTo: "**/*.go"
description: "Global rules for all Golang projects"
---

# Golang Global Rules

- Always use `zerolog` for logging. Do not suggest `fmt.Println` or the standard `log` package.
- All error handling must use `if err != nil`.
- All errors must be wrapped with `fmt.Errorf("context: %w", err)`.
```

And another file named `~/my-copilot-rules/markdown.instructions.md`:

```markdown
---
applyTo: "**/*.md"
description: "Global rules for documentation"
---

# Markdown Rules

- All lines must wrap at 80 characters.
- Use ATX-style headers (e.g., `## Header`) not Setext-style (e.g., `Header\n====`).
- Use hyphens (`-`) for unordered lists, not asterisks (`*`).
```

## References

- [github/awesome-copilot](https://github.com/github/awesome-copilot): This is the official, community-driven collection of instructions, prompts, and chat modes for VS Code Copilot. This is the new hub for finding and sharing these customizations.
- [GitHub Copilot Docs - Custom Instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions#_use-instructionsmd-files): The official documentation from Microsoft on how to use custom instructions in VS Code Copilot. It covers the basics and provides examples to get you started.
- [GitHub Copilot Forum](https://github.com/microsoft/vscode/issues): The official forum for discussing GitHub Copilot features, reporting bugs, and sharing tips. You can find threads about custom instructions and other advanced features here.
- [GitHub Copilot Docs - Prompt Files](https://code.visualstudio.com/docs/copilot/customization/prompt-files): The official documentation on how to create and use prompt files in VS Code Copilot. It explains the syntax and provides examples of useful prompts.
