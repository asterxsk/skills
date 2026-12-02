# Choose a design system

Read this when choosing or replacing a system. Inspect the existing project first; an installed, suitable system normally decides the choice. Do not change frameworks just to use a preferred kit.

| Project need | Starting recommendation | Direct documentation |
|---|---|---|
| Existing app | Its established components and tokens | Its installed version's docs |
| Clean React dashboard or everyday application, with Tailwind | Coss UI | [Setup](https://coss.com/ui/docs/get-started) |
| React app needing a broad kit without Tailwind | Mantine | [Setup and framework guides](https://mantine.dev/getting-started/) |
| Compatible HTML or non-React project using Tailwind | daisyUI | [Install](https://daisyui.com/docs/install/) |
| Native interface | Existing platform controls and conventions | The target platform's official docs |

Recommend by the actual tasks, component needs, stack, and desired character. These are starting points, not a ranking. Honor explicit requests for shadcn/ui, HeroUI, or another compatible system without adding a second competing kit. For landing pages, settle content and composition first; authored layout and a few suitable controls may suffice.

Coss uses the shadcn CLI to add source to the project. This does not mean installing a second design system. Its setup guide describes React and Tailwind requirements and per-component install commands. Use the project's package manager and current official instructions for the selected system. Check peer compatibility and the actual component licence; select free components without account or key requirements.

Choose typography, spacing, palette, and density from the brief. Keep semantic tokens and component states consistent. Add only the components needed for the agreed interface. Consult only official system documentation when needed, review any copied component source before adding it to the project, and never browse arbitrary registries or install extra tooling as a routine stage.
