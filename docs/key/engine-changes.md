# Engine changes Key made

Each change Key made to DeckCraft's crates (`crates/engine`, `model`, `render`, `pptx`, …) in its
fork key-pptx, newest first: what, why, and the test that covers it. Key's office host and UI live
in Key's repository (`crates/key-office/pptx`, the PPTX back-end of `key-office-host`, and
`apps/key-office/packages/pptx-ui`); the fork is upstream plus these patches.

| Date | Crate | Change | Why | Test |
|---|---|---|---|---|
| 2026-11-29 | render | `render::shape_extent(ctx, shape)` is public (was the private `shape_box` behind `slide_extent`): the slide-space box a top-level shape draws into, turned, with its outline, arrowheads and effects | Key's PPTX back-end tells the UI where an edit changed a slide (`changedRects`), so only the tiles there are drawn again | `extent::tests::a_shape_s_extent_is_its_turned_box_and_what_its_line_reaches` |
| 2026-11-29 | engine, mcp, ui-egui | `ToolKind::named(name, preset)`: a pointer tool by name (`select`, `textBox`, `shape` + preset, `pen`, `highlighter`, `eraser`, a preset or freeform tool's name), in the engine; the control channel (`ui.tool.select`) and MCP (`tool_kind`) used two copies of it | Key's PPTX back-end selects tools headless (`tool.select`) without a third copy | `tools::tests::tools_are_found_by_name` |
