# ArcDroid

[https://geetman.github.io/ArcDroid-CE-Development-Progress/](https://geetman.github.io/ArcDroid-CE-Development-Progress/)

ArcDroid is the working name for a personal AI development workspace. The idea is simple: describe a project once, and ArcDroid sets up a **project station** where you can plan with an assistant, delegate implementation, and gather references. Each role gets its own conversation, tools, and permissions. You decide which decisions to keep and which ones the agents can make on their own.

**Current status — Pre Development.** You can explore the roadmap and edit the feature inventory today. The desktop assistant, agent runtime, and project stations are planned. The first implementation target is a private workspace that can carry a small development task from discussion to a tested change.

## What a project station would feel like

> “I’m making an offline notes app. Set up the project, research local storage options, and talk through the notebook design with me before implementing it.”

**Planning** would keep the notebook discussion open and record decisions as you make them. **Research** would look up storage options and return references with supporting passages. **Development** could set up the repository and run its first tests while the design is still under discussion. Once you settle a question in Planning, the developer could use that decision without asking you to copy it into another chat.

For a larger change, the lead developer could delegate independent tasks to temporary workers. You could inspect or stop any worker, while the lead remains responsible for reconciling changes and presenting one tested result.

## How we plan to build it

| Milestone | What we plan to build | How we’ll know it works |
| --- | --- | --- |
| 1. Private workspace | Local conversation history, model connections, protected credentials, and controls over what leaves the device. | Reopen a conversation after restarting and verify that a blocked provider receives no project material. |
| 2. Project stations | Create role-specific chats from a brief. Give each role access to the files, tools, and confirmed decisions it needs. | A developer sees a confirmed planning decision while a private planning note stays in its original chat. |
| 3. First working build | Connect repository tools, a terminal, tests, and research plugins. Support external tools through the Model Context Protocol (MCP). | The researcher supplies references. The developer produces a tested edit that you can inspect and undo. |
| 4. Autonomous agents | Let a lead dispatch workers into isolated workspaces, track their progress, and integrate their changes. Reserve spending against a shared budget before jobs start. | Pause one worker, resume interrupted work, and collect one reviewed result within the spending limit. |
| 5. Personalized autonomy | Remember station templates, recurring jobs, and the decisions you usually delegate or reserve. | A second project picks up your working preferences and pauses when it reaches a decision you kept for yourself. |

The proposed architecture separates the station’s shared records from each role’s private context. A tool request would pass through a permission check before reaching a connector. A worker could inherit narrower access than its parent, and its spending would count toward the same ceiling. These boundaries matter for everyday use: a reference researcher should be able to read public documentation without receiving repository credentials.

The desktop framework, storage engine, and first provider integration are still open design choices. The roadmap defines observable behavior first so those choices can be tested against an actual project.

## What you can explore today

- **Browse the development tree.** Follow the five milestones, search for a feature, or select a node to inspect its scope. The 675 expansion features are grouped into 11 branches and 45 focused groups. They’re candidates for future work. [Development tree](outputs/roadmap.html)
- **Try your own priorities.** The tier board lets you drag individual cards, edit descriptions, and load or save a CSV. [Interactive tier board](outputs/tier-list.html)
- **Inspect the inventory on GitHub.** The CSV contains all 757 features with their rankings and source groups. The roadmap reflects a snapshot of that inventory. [Feature inventory](outputs/ArcDroid.csv)

To use the interactive pages, download the repository and open either HTML file from the `outputs` folder in your browser. Keep the folder contents together so the pages can load their shared stylesheet. No build step or API key is required to explore them.

## Community input

The most useful feedback right now is a concrete development task. If you open an issue, tell us what you wanted to build, what the agents should have been allowed to do, which decision you would have kept, and what result you would have accepted. That gives us a scenario we can turn into a milestone check.

The first question for ArcDroid is whether one project station can help you finish a real change while you stay in control of your files, decisions, and budget. That’s the experience the first releases will work toward.
