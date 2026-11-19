# Draft: appended grapheme does not dirty the render state

A draft report for ghostty, not yet filed. Filing it is the owner's call.

Before filing:

- Ghostty takes bug reports from non-maintainers as a discussion in the
  [Issue Triage](https://github.com/ghostty-org/ghostty/discussions/new?category=issue-triage)
  category, not as an issue. The sections below follow that form's fields.
- Ghostty's
  [AI policy](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md)
  asks that AI use is disclosed and that a human reviews _and edits_ the text
  before submitting it. This draft and its repro were written with Claude Code.
- A search of ghostty's issues, pull requests and discussions on 2026-11-19 for
  "grapheme dirty", "combining render state", "zero-width dirty" and
  "appendGrapheme dirty" found nothing matching.
- The fields that do not apply to libghostty-vt (display server, desktop,
  Ghostty configuration) can be answered "n/a, libghostty-vt only".

Everything below the line is the text to file.

---

**Title:** libghostty-vt: a zero-width character appended to a cell does not
dirty its row in the render state (mode 2027 off)

### Issue Description

With grapheme clustering (mode 2027) off, which is the default, writing a
zero-width character such as U+0301 COMBINING ACUTE ACCENT or U+200D ZERO WIDTH
JOINER after a base character appends it to the previous cell, but marks
nothing dirty. A long-lived render state then reports
`GHOSTTY_RENDER_STATE_DIRTY_FALSE` on the next update, no row is dirty, and the
render state does not re-copy the row. Its own copy of the cell keeps the old
content until something else dirties that row, so a renderer that draws only
dirty rows shows `e` instead of `é`.

With mode 2027 on, the same input dirties the row as expected.

The cause looks like the zero-width branch of `Terminal.print` in
`src/terminal/Terminal.zig`, which calls `appendGrapheme` without calling
`cursorMarkDirty` first. The mode 2027 branch a few lines above it does call it
([line 2122 at 2f5c8b1](https://github.com/ghostty-org/ghostty/blob/2f5c8b17f75e39df9fb5ac81e55814f47b2d939c/src/terminal/Terminal.zig#L2122),
compared with
[line 2182](https://github.com/ghostty-org/ghostty/blob/2f5c8b17f75e39df9fb5ac81e55814f47b2d939c/src/terminal/Terminal.zig#L2182)).
Adding `self.screens.active.cursorMarkDirty();` before line 2182 makes the
repro below print `PARTIAL rows=[0]` and the new cell content. That patch was
only tried against this repro, not the test suite.

### Expected Behavior

After the zero-width character is written, `ghostty_render_state_update` on a
cleaned render state reports at least `GHOSTTY_RENDER_STATE_DIRTY_PARTIAL` with
row 0 dirty, and that render state's cell (0, 0) holds `U+0065 U+0301`. This is
what an ordinary write does (the control step in the repro) and what the mode
2027 path does.

### Actual Behavior

The update reports `GHOSTTY_RENDER_STATE_DIRTY_FALSE` with no dirty rows. The
long-lived render state's cell (0, 0) still holds only `U+0065`, while a render
state created after the write holds `U+0065 U+0301`.

### Reproduction Steps

Save this as `repro.c`:

```c
// An appended combining mark does not dirty the render state.
#include <stdio.h>
#include <string.h>
#include <ghostty/vt.h>

static const char *dirty_name(GhosttyRenderStateDirty d) {
  switch (d) {
    case GHOSTTY_RENDER_STATE_DIRTY_FALSE: return "FALSE";
    case GHOSTTY_RENDER_STATE_DIRTY_PARTIAL: return "PARTIAL";
    case GHOSTTY_RENDER_STATE_DIRTY_FULL: return "FULL";
    default: return "?";
  }
}

static void write_str(GhosttyTerminal t, const char *s) {
  ghostty_terminal_vt_write(t, (const uint8_t *)s, strlen(s));
}

// Update the state, then print the global dirty state and the dirty rows.
static void update_and_report(const char *label, GhosttyTerminal t,
                              GhosttyRenderState rs,
                              GhosttyRenderStateRowIterator it) {
  ghostty_render_state_update(rs, t);
  GhosttyRenderStateDirty dirty;
  ghostty_render_state_get(rs, GHOSTTY_RENDER_STATE_DATA_DIRTY, &dirty);
  printf("%-24s dirty=%-7s rows=[", label, dirty_name(dirty));
  ghostty_render_state_get(rs, GHOSTTY_RENDER_STATE_DATA_ROW_ITERATOR, &it);
  uint16_t y;
  const char *sep = "";
  while (ghostty_render_state_row_iterator_next_dirty(it, &y)) {
    printf("%s%u", sep, y);
    sep = ",";
  }
  printf("]\n");
}

// Print the codepoints the render state holds for cell (0, 0).
static void print_cell0(const char *label, GhosttyRenderState rs,
                        GhosttyRenderStateRowIterator it,
                        GhosttyRenderStateRowCells cells) {
  ghostty_render_state_get(rs, GHOSTTY_RENDER_STATE_DATA_ROW_ITERATOR, &it);
  ghostty_render_state_row_iterator_next(it);
  ghostty_render_state_row_get(it, GHOSTTY_RENDER_STATE_ROW_DATA_CELLS, &cells);
  ghostty_render_state_row_cells_select(cells, 0);
  uint32_t cp[8];
  GhosttyCodepointBuffer buf = {.ptr = cp, .cap = 8};
  ghostty_render_state_row_cells_get(
      cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_GRAPHEMES_BUF, &buf);
  printf("%-24s cell(0,0)=", label);
  for (size_t i = 0; i < buf.len && i < buf.cap; i++)
    printf("%sU+%04X", i ? " " : "", cp[i]);
  printf("\n");
}

int main(void) {
  GhosttyTerminal t;
  GhosttyRenderState rs;
  GhosttyRenderStateRowIterator it;
  GhosttyRenderStateRowCells cells;
  ghostty_terminal_new(NULL, &t, 10, 3);
  ghostty_render_state_new(NULL, &rs);
  ghostty_render_state_row_iterator_new(NULL, &it);
  ghostty_render_state_row_cells_new(NULL, &cells);

  // Settle the first frame, which is fully dirty.
  update_and_report("initial update", t, rs, it);
  ghostty_render_state_clean(rs);

  // Control: an ordinary write dirties its row.
  write_str(t, "e");
  update_and_report("after \"e\"", t, rs, it);
  ghostty_render_state_clean(rs);

  // Defect: U+0301 COMBINING ACUTE ACCENT joins the "e" in cell (0, 0).
  write_str(t, "\xcc\x81");
  update_and_report("after U+0301", t, rs, it);
  print_cell0("long-lived state", rs, it, cells);

  GhosttyRenderState fresh;
  ghostty_render_state_new(NULL, &fresh);
  ghostty_render_state_update(fresh, t);
  print_cell0("fresh state", fresh, it, cells);

  ghostty_render_state_free(fresh);
  ghostty_render_state_row_cells_free(cells);
  ghostty_render_state_row_iterator_free(it);
  ghostty_render_state_free(rs);
  ghostty_terminal_free(t);
  return 0;
}
```

Build libghostty-vt and run it:

```sh
# from a ghostty checkout, with Zig 0.17.x
zig build -Demit-lib-vt -Doptimize=ReleaseSafe --prefix /tmp/vt
cc -std=c11 -I/tmp/vt/include repro.c -L/tmp/vt/lib -lghostty-vt \
  -Wl,-rpath,/tmp/vt/lib -o repro
./repro
```

Output, identical on both versions tested:

```text
initial update           dirty=FULL    rows=[0,1,2]
after "e"                dirty=PARTIAL rows=[0]
after U+0301             dirty=FALSE   rows=[]
long-lived state         cell(0,0)=U+0065
fresh state              cell(0,0)=U+0065 U+0301
```

The `after "e"` line is the control: an ordinary write dirties row 0. The
`after U+0301` line is the defect. Writing U+200D instead of U+0301 gives the
same result. Writing `\x1b[?2027h` before the first update gives
`after U+0301 dirty=PARTIAL rows=[0]` and `cell(0,0)=U+0065 U+0301` in the
long-lived state.

### Ghostty Logs

None. The repro uses libghostty-vt alone.

### Ghostty Version

```text
libghostty-vt 1.0.1, built from the release tarball libghostty-vt-1.0.1.tar.gz
libghostty-vt main at 2f5c8b17f75e39df9fb5ac81e55814f47b2d939c (2026-11-19), soname 1.0.2
Both built with Zig 0.17.1, -Doptimize=ReleaseSafe, native x86_64 shared library
The 1.0.1 small WASM build (ghostty-vt-1.0.1-small.wasm) shows the same behaviour
```

### OS Version Information

Ubuntu 26.04.1 LTS on WSL2 (Linux 6.18.33.2), x86_64, gcc 15.2.0
