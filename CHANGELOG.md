# Changelog

## 0.0.6

- Keep `J` / `K` scrolling inside code previews on DSH 0.4+: those panes now render the file with CodeMirror (`[data-code-viewer] .cm-scroller`) inside a `[data-textpreview-body]` that no longer scrolls itself, so resolve the CodeMirror scroller too. The legacy selectors stay, so older DSH releases keep working.
- Stop `Option+Enter` from treating a read-only editor as the composer: the lookup now skips disabled and read-only surfaces (`[readonly]`, `[aria-readonly="true"]`, `[aria-disabled="true"]`, `contenteditable="false"`), which a read-only CodeMirror preview like `.cm-content` used to match. Explicit composer / Lexical hooks are tried first, and the generic multiline textbox is only a fallback.

## 0.0.5

- Fix the `Control+J` switcher on newer DSH (0.3.0-rc.2): the panel read `ctx.uiSession.sessionStatus` without declaring the `uiSession.sessionStatus` inject, so its `shell.overlay` slot crashed (`cannot get property "uiSession.sessionStatus" without inject`) and the conversation list never rendered. Add the missing Cordis inject and list `@deepseek-ai/dsh-client-ui-session-status` in the client dependencies.

## 0.0.4

- Sort the `Control+J` switcher by recency: rows now follow each Session's `updatedAt` (the time the sidebar prints after the title — the last user prompt, or creation), newest first, instead of the sidebar's Workspace grouping and pinning.
- Show that time on every switcher row (`now` / `5min` / `3d`, same buckets as the sidebar) so the ordering is visible.
- Number the switcher rows 1..n in display order, so the column always reads top to bottom: row 1 is the most recently updated conversation, and typing `1` + Enter opens exactly that row. The sidebar badges remain the sidebar's own visual-order index for `Control+1…9`; the two lists no longer share numbers.
- Open the switcher on row 1 and let the keyboard own the selection: hovering no longer moves the highlight (a panel appearing under a resting pointer used to pick whatever row sat beneath the cursor), while a click still opens the row under the pointer.
- Honour key repeat for `↑` / `↓` in the switcher: auto-repeat events were dropped by the global repeat guard, so holding an arrow moved exactly one row.
- Show Session status in the switcher: a pulsing **Running** dot, and the warning states **Approval** / **Plan review** / **Answer** when a Session waits on you. Statuses come from `ctx.uiSession.sessionStatus` (the sidebar's own source) with the pending interaction ranked above running, and they stay live while the frozen list keeps its order.
- Scroll the file preview or the conversation with `J` / `K` (about three lines per press, repeatable): the docking kit focuses the pane section rather than the file body, so the plugin resolves the page's real scrollport and scrolls it.
- Cover plain text, highlighted code, the files tree, terminals and the transcript; a page that swaps to an inner code scroller in place is re-resolved on the next press.
- Resolve the page without relying on DOM focus alone: focused pane, then the last pane the pointer or focus entered, then the pane the docking kit marks active, then the only page on screen. The Desktop app often leaves focus on `body` (or the composer) while a file preview is open, which made focus-only detection look dead.
- A plain pointer press on the file body focuses the pane itself (without stealing focus from a page control), so `J` / `K` work right after the click even when the kit did not focus the pane.
- Scroll the conversation too: a click in the transcript makes it the current surface, and a synthetic `wheel` intent stops the chat's streaming follow before the scroller moves, so J/K is not pulled back to the tail. Clicking back into the file preview switches the surface again.
- Take over `↑` / `↓` only when no focused control owns them, so a focused file-tree row, menu, dialog or input keeps its own arrow behavior.
- Skip typing surfaces entirely: inputs, editors, terminals, menus and dialogs keep `J` / `K` for themselves, and the hint layer and conversation switcher keep their own keys while open.
- Register `J` / `K` in the read-only Keyboard Shortcuts group.

## 0.0.3

- Number only the first nine sidebar conversations: a visible number now always means a working chord, and rows past nine keep the host's 16px seat empty instead of showing an unreachable index.
- Add Control+J, a conversation switcher listing every session, including folded groups and rows the sidebar never rendered; panel numbers 1..k match the badges and the rest are appended in sidebar order.
- Filter the switcher by index prefix (`12`) or title fragment; the arrows and Tab move, Enter opens, Escape or a second Control+J closes, and the previous focus is restored.
- Hold Control for a moment past nine conversations to surface a `Control+J · all N conversations` hint; short presses like Control+C do not flash it.
- Register the switcher in the read-only Keyboard Shortcuts group; Control+Tab, Control+Shift+Tab and Control+1-9 keep their behavior.
- Dress the switcher in DSH's own material and semantic tokens (menu surface fill, menu blur, prominent elevation, panel radii, content font size, tooltip chip) with no hard-coded colors, so theme plugins repaint it by overriding tokens.

## 0.0.2

- Use Control on every platform, including macOS; Command+N is no longer reserved and keeps opening a new session.
- Cycle conversations with Control+Tab / Control+Shift+Tab; Control+1-9 still jumps to a numbered conversation.
- Numbering and cycling follow the rendered sidebar order, so changing grouping, sorting, folding or the archive filter renumbers the visible rows; when no row is rendered, fall back to the service order.
- Limit hint collection to real controls (including buttons and links inside the chat transcript); skip generic tabindex containers and the turn-navigation rail.
- Hint codes are two letters: the first letter filters and highlights matches while other badges disappear, and the second letter clicks; Backspace rewinds the filter.
- Add Option+Enter to focus the message composer from anywhere, closing the active main panel first.
- Include the Lexical composer and menu/listbox portal items in hint scanning, and skip hidden ancestors via checkVisibility.
- Promote the hint layer to the browser top layer so its badges appear above portaled menus and dropdowns.
- Double-tap Option to toggle the clickable-control hint layer; every target is a compact letter pill matching the conversation number badges, with no outline boxes and native shortcut labels hidden for now. Control stays reserved for conversation numbering and rotation.
- Keep the capture-phase keyboard handling and IME-safe dispatch from 0.0.1.

## 0.0.1

- First release.
- Hold Command (Control on Windows/Linux) to number the sidebar conversations.
- `Command+N` / `Command+Shift+N` cycle through conversations.
- `Command+1` through `Command+9` jump to a numbered conversation.
- Capture-phase keyboard handling that keeps working while an editor or IME has focus.
