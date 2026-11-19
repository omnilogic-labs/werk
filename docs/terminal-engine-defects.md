# Defects in the pinned terminal engine

Behaviour of the pinned Ghostty WASM build that werk works around. The build is
the official libghostty-vt 1.0.1 small build, `ghostty-vt-1.0.1-small.wasm`,
which is `vendor/editor/packages/terminal/assets/terminal.wasm` here.

## An appended grapheme does not dirty its row

The pinned engine build has a defect. It is present in libghostty-vt 1.0.1, in
the development build werk pinned before it, and in ghostty `main` at
`2f5c8b17f75e` (2026-11-19). A combining mark or a zero width joiner that
attaches to a cell already holding a codepoint changes that cell: its content
tag becomes `CODEPOINT_GRAPHEME` and its grapheme list grows. But
`ghostty_render_state_update` leaves the global dirty state at
`GHOSTTY_RENDER_STATE_DIRTY_FALSE`, no row reports itself dirty, and the render
state does not re-copy the row, so its own view of that cell stays at the old
value until something else dirties the row. That last part is what makes it hard
to handle from outside: the stale row is inside the render state, so a caller
cannot notice the change by re-reading the state it already has. An ordinary
write is the control and behaves as documented, dirtying the row it touched and
the row the cursor left.

Only the render state C ABI is involved, so the behaviour restates against a
native build: write `e`, update and clean a long-lived render state, write
U+0301, and the next update reports `FALSE` while a render state created fresh
after that write shows both codepoints in the cell. A C program that does this
gives the same output on native builds of 1.0.1 and of `main`.

The defect only shows with grapheme clustering, mode 2027, off, which is the
default. With mode 2027 on, the same input dirties the row. That points at the
zero-width branch of `Terminal.print` in ghostty's `src/terminal/Terminal.zig`,
which appends the grapheme without calling `cursorMarkDirty`, while the mode
2027 branch calls it. Adding that call to a local build of `main` made the repro
report the row dirty; the change has not been run against ghostty's tests.

What is established is that a combining mark and a zero width joiner appended to
an existing cell each leave the row clean. Whether other cell mutations that do
not move the cursor are affected is not, though scripts covering insert and
delete of characters and lines, scroll regions, tabs and backspace, alt screen,
hyperlinks, underline colours and OSC 4/10/11 found nothing else.

The behaviour has not been reported upstream yet. A draft report with the repro
and its output is in
[upstream/ghostty-grapheme-dirty.md](upstream/ghostty-grapheme-dirty.md), for
the owner to file as an Issue Triage discussion at
<https://github.com/ghostty-org/ghostty/discussions>.

`vendor/editor/packages/terminal/src/engine.ts` works around it with a `wrote` flag set on
every `ghostty_terminal_vt_write`. Where a frame follows a write and the dirty
walk did not deliver the cursor's row and the row above it, two rows because a
write can wrap the cursor, those rows are decoded from a throwaway render state
created and freed for that frame alone. It costs 0.02 to 0.05 ms on the frames
that need it and nothing on the rest, and a frame after a write that produced no
dirty rows at all, an SGR-only write for instance, pays a render state
allocation for nothing. The fallback and the flag can both go once the engine
dirties those rows.
