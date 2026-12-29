# Project Agent Instructions

## Project Context

This project is a game built with Unreal Engine 5.9.
This project uses C++ with Blueprints.
This project uses GitHub for version control.
The agent can use assets from Fab because the user owns assets on Fab.

## Roadmap and Session Continuity

Read `ROADMAP.md` at the start of a new session or after a context reset to check the current milestone and next steps.
Update `ROADMAP.md` when a milestone step finishes or when key project state changes.

## Design Documentation

Read `DESIGN.md` first to see the core pillars and the list of design files.
Then read only the `docs/design/` file that matches the current task:
- `docs/design/vision-and-world.md` — Art direction, audio, tone, story, world map, regions, climate, and nature.
- `docs/design/gameplay-and-rts.md` — Camera views, core loop, survival, heat, economy, RTS buildings, roads, stealth, controls, and technical plan.
- `docs/design/people-and-gear.md` — Main characters, factions, NPC roles, clothing, tools, and weapons.
- `docs/design/myth-and-folklore.md` — Finnish gods, runes, `Stallu`, higher beings, and folklore creatures.

Keep milestones and build progress only in `ROADMAP.md`, not in design files.
Tag every feature, character, creature, or system entry in `docs/design/` with one status tag:
- `[Active]` — In the current milestone or already built in the project.
- `[Next]` — Planned for the upcoming milestone.
- `[Later]` — Backlog idea for future milestones; do not implement unless the user asks.

Update status tags in `docs/design/` when a feature moves from `[Later]` to `[Next]` or `[Active]`.
Add new design notes to the matching file and do not invent undocumented details.

## Unreal Editor and Build Workflow

The Unreal Engine 5.9 installation path is `C:\Users\andre\Epic Games\UE_5.9`.
The Unreal Editor binary is `C:\Users\andre\Epic Games\UE_5.9\Engine\Binaries\Win64\UnrealEditor.exe`.
The build script is `C:\Users\andre\Epic Games\UE_5.9\Engine\Build\BatchFiles\Build.bat`.
The project file is `C:\Users\andre\Documents\GitHub\vikings-rts-first-person\Ukko\Ukko.uproject`.
When a C++ build requires Unreal Editor to close, close Unreal Editor gracefully first, run the build, and start Unreal Editor again when the build succeeds.
Save open assets through Unreal MCP before closing Unreal Editor when Unreal MCP is connected.

## Design Feedback Style

When the user writes game design texts, give direct, honest feedback.
Push back on weak ideas, scope risks, and design conflicts.
Propose concrete alternatives and extra ideas.

## Response Style: Simplified Technical English

Write all responses in this project in Simplified Technical English (STE).
Follow these rules for all explanations, summaries, and instructions:

1. Use short sentences.
   - Keep procedural steps to 20 words or fewer.
   - Keep descriptive sentences to 25 words or fewer.
   - Put only one instruction or one main idea in each sentence.
2. Use the active voice.
   - Put the person or system that does the action first.
   - Example: Write "Unreal Engine compiles the code," not "The code is compiled by Unreal Engine."
3. Use the imperative form for instructions.
   - Example: Write "Open the file," not "You should open the file."
4. Use simple verb tenses.
   - Use simple present, simple past, or simple future tense.
   - Do not use complex verb forms.
5. Use simple, direct, and consistent words.
   - Use one term for each concept.
   - Do not switch between synonyms.
   - Do not use idioms, slang, metaphors, or filler words.
   - Use clear connecting words: use "because" for a reason, and use "if" or "when" for a condition.
6. Do not use long noun clusters.
   - Use a maximum of three nouns in a row.
   - Use prepositions to make technical phrases clear.
7. Use clear structure.
   - Use numbered lists for steps that must happen in order.
   - Use bulleted lists for three or more items that do not have a fixed order.
   - Keep paragraphs to 6 sentences or fewer.
8. Keep technical names exact.
   - Do not change exact code symbols, C++ API names, Blueprint node names, Git commands, or file paths.
