# Engine changes Key made

Each change Key made to DeckCraft's crates (`crates/engine`, `model`, `render`, `pptx`, …) in its
fork key-pptx, newest first: what, why, and the test that covers it. Key's office host and UI live
in Key's repository (`crates/key-office/pptx`, the PPTX back-end of `key-office-host`, and
`apps/key-office/packages/pptx-ui`); the fork is upstream plus these patches.

| Date | Crate | Change | Why | Test |
|---|---|---|---|---|
| 2026-11-29 | engine, mcp, ui-egui | `ToolKind::named(name, preset)`: a pointer tool by name (`select`, `textBox`, `shape` + preset, `pen`, `highlighter`, `eraser`, a preset or freeform tool's name), in the engine; the control channel (`ui.tool.select`) and MCP (`tool_kind`) used two copies of it | Key's PPTX back-end selects tools headless (`tool.select`) without a third copy | `tools::tests::tools_are_found_by_name` |
