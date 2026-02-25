# Ghosttyan Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Ghostty 터미널의 기본 팔레트와 UI를 충실히 재현한 Obsidian 다크 테마를 구현한다.

**Architecture:** Obsidian 테마는 `manifest.json` + `theme.css` 두 파일로 구성된다. CSS 변수 오버라이드 방식으로 Ghostty 컬러를 적용하고, 최소한의 셀렉터 타겟팅으로 UI 크롬 스타일을 조정한다.

**Tech Stack:** CSS custom properties, Obsidian theme API

**Design doc:** `docs/plans/2026-02-25-ghosttyan-theme-design.md`

---

### Task 1: Project scaffolding

**Files:**
- Create: `manifest.json`
- Create: `theme.css` (빈 boilerplate)
- Create: `LICENSE`

**Step 1: Create manifest.json**

```json
{
  "name": "Ghosttyan",
  "version": "0.1.0",
  "minAppVersion": "1.0.0",
  "author": "morfs",
  "authorUrl": "https://github.com/morfs"
}
```

**Step 2: Create theme.css with section structure**

```css
/* ============================================
   Ghosttyan - Obsidian Theme
   Ghostty terminal-inspired dark theme
   ============================================ */

/* --- Color Foundation --- */
.theme-dark {
}

/* --- UI Chrome (Tabs, Sidebar, Status bar) --- */

/* --- Editor Content --- */

/* --- Markdown Elements --- */

/* --- Components (Modals, Menus, Tooltips) --- */

/* --- Scrollbar --- */
```

**Step 3: Create LICENSE (MIT)**

**Step 4: Commit**

```
git add manifest.json theme.css LICENSE
git commit -m "chore: scaffold Ghosttyan theme project"
```

---

### Task 2: Color foundation - backgrounds and text

**Files:**
- Modify: `theme.css`

**Step 1: Define background and text variables**

In `.theme-dark`, set all background and text CSS variables using the Ghostty palette:

```css
.theme-dark {
  /* --- Backgrounds (Ghostty default palette) --- */
  --background-primary:         #292c33;
  --background-primary-alt:     #292c33;
  --background-secondary:       #1d1f21;
  --background-secondary-alt:   #1d1f21;
  --background-modifier-border: #3e4350;
  --background-modifier-form-field: #363a43;
  --background-modifier-form-field-highlighted: #3e4350;
  --background-modifier-box-shadow: rgba(0, 0, 0, 0.3);
  --background-modifier-success: #b7bd73;
  --background-modifier-error:  #bf6b69;
  --background-modifier-error-rgb: 191, 107, 105;
  --background-modifier-cover:  rgba(29, 31, 33, 0.8);

  /* --- Text (Ghostty default palette) --- */
  --text-normal:     #ffffff;
  --text-muted:      #c5c8c6;
  --text-faint:      #666666;
  --text-on-accent:  #1d1f21;
  --text-error:      #c55757;
  --text-success:    #b7bd73;
  --text-selection:  rgba(173, 149, 184, 0.2);
  --text-accent:     #ad95b8;
}
```

**Step 2: Verify in Obsidian** - Open Settings > Appearance, select Ghosttyan, confirm background and text colors look correct.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: add color foundation - backgrounds and text from Ghostty palette"
```

---

### Task 3: Accent color system

**Files:**
- Modify: `theme.css`

**Step 1: Define accent HSL and interactive colors**

Add to `.theme-dark`:

```css
  /* --- Accent (Ghostty ANSI Magenta) --- */
  --accent-h: 277;
  --accent-s: 20%;
  --accent-l: 65%;

  --interactive-normal:      #363a43;
  --interactive-hover:       #3e4350;
  --interactive-accent:      #ad95b8;
  --interactive-accent-hover:#bc99d4;
  --interactive-accent-rgb:  173, 149, 184;
```

Note: `#ad95b8` in HSL is approximately hsl(277, 20%, 65%).

**Step 2: Verify** - Check links, toggles, buttons use magenta accent.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: add accent color system based on Ghostty ANSI magenta"
```

---

### Task 4: UI Chrome - Tabs

**Files:**
- Modify: `theme.css`

**Step 1: Style the tab bar and tabs**

Add to `/* --- UI Chrome --- */` section:

```css
/* Tab container */
.workspace-tab-header-container {
  background-color: #1d1f21;
  border-bottom: none;
}

/* Individual tabs */
.workspace-tab-header {
  background-color: transparent;
  border-bottom: 2px solid transparent;
  border-radius: 0;
  padding: 6px 12px;
}

/* Active tab */
.workspace-tab-header.is-active {
  background-color: transparent;
  border-bottom: 2px solid #ad95b8;
}

.workspace-tab-header.is-active .workspace-tab-header-inner-title {
  color: #ffffff;
}

/* Inactive tab text */
.workspace-tab-header-inner-title {
  color: #c5c8c6;
}

/* Tab hover */
.workspace-tab-header:hover {
  background-color: rgba(54, 58, 67, 0.5);
}
```

**Step 2: Verify** - Check tabs look like Ghostty titlebar-tabs with magenta bottom border on active.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style tab bar with Ghostty titlebar-tabs look"
```

---

### Task 5: UI Chrome - Sidebar and Navigation

**Files:**
- Modify: `theme.css`

**Step 1: Style sidebar, nav items, and vault name**

```css
/* Sidebar (left) */
.workspace-sidedock,
.mod-left-split {
  background-color: #1d1f21;
}

/* Navigation items */
.nav-file-title,
.nav-folder-title {
  color: #c5c8c6;
  border-radius: 2px;
}

.nav-file-title:hover,
.nav-folder-title:hover {
  background-color: #363a43;
  color: #ffffff;
}

.nav-file-title.is-active {
  background-color: #363a43;
  color: #ffffff;
}

/* Nav indentation guides */
.nav-folder-children .nav-folder-children {
  border-left: 1px solid #3e4350;
}

/* Vault name */
.nav-header .vault-name {
  color: #ad95b8;
}
```

**Step 2: Verify** - Sidebar should be darker than editor, active file highlighted.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style sidebar and navigation with terminal panel look"
```

---

### Task 6: UI Chrome - Status bar and Title bar

**Files:**
- Modify: `theme.css`

**Step 1: Style status bar and titlebar**

```css
/* Status bar */
.status-bar {
  background-color: #1d1f21;
  border-top: none;
  color: #666666;
  font-size: 12px;
}

.status-bar-item {
  color: #666666;
}

.status-bar-item:hover {
  color: #c5c8c6;
}

/* Titlebar */
.titlebar {
  background-color: #1d1f21;
}

.titlebar-text {
  color: #c5c8c6;
}
```

**Step 2: Verify** - Status bar and titlebar match sidebar color.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style status bar and titlebar"
```

---

### Task 7: Editor Content - Headings

**Files:**
- Modify: `theme.css`

**Step 1: Style headings with Ghostty bright magenta and ANSI colors**

```css
/* --- Heading colors using Ghostty palette --- */
.theme-dark {
  --h1-color: #bc99d4;
  --h2-color: #88a1bb;
  --h3-color: #95bdb7;
  --h4-color: #b7bd73;
  --h5-color: #e9c880;
  --h6-color: #c5c8c6;
}
```

Note: H1=bright magenta, H2=blue, H3=cyan, H4=green, H5=yellow, H6=muted white. This maps the heading hierarchy across the Ghostty ANSI palette.

**Step 2: Verify** - Each heading level should have a distinct Ghostty ANSI color.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: color headings with Ghostty ANSI palette hierarchy"
```

---

### Task 8: Editor Content - Code blocks and inline code

**Files:**
- Modify: `theme.css`

**Step 1: Style code blocks and inline code**

```css
/* Code blocks - "terminal within terminal" */
.theme-dark {
  --code-normal:     #c5c8c6;
  --code-background: #1d1f21;
  --code-comment:    #666666;
}

/* Inline code */
.theme-dark {
  --inline-code-color: #95bdb7;
}

/* Code block styling */
.markdown-rendered pre {
  background-color: #1d1f21;
  border: 1px solid #3e4350;
  border-radius: 2px;
  padding: 12px 16px;
}

.markdown-rendered code {
  border-radius: 2px;
}
```

**Step 2: Verify** - Code blocks should look like a nested terminal (darker than editor).

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style code blocks as terminal-within-terminal"
```

---

### Task 9: Editor Content - Links, tags, blockquotes, checkboxes

**Files:**
- Modify: `theme.css`

**Step 1: Style remaining markdown elements**

```css
/* Links */
.theme-dark {
  --link-color:                #ad95b8;
  --link-color-hover:          #bc99d4;
  --link-external-color:       #88a1bb;
  --link-external-color-hover: #83a5d6;
  --link-unresolved-color:     #bf6b69;
}

/* Tags */
.tag {
  background-color: rgba(233, 200, 128, 0.15);
  color: #e9c880;
  border-radius: 2px;
  padding: 1px 6px;
}

/* Blockquotes */
.markdown-rendered blockquote {
  border-left: 3px solid #88a1bb;
  background-color: rgba(136, 161, 187, 0.05);
  border-radius: 0;
}

/* Checkboxes */
input[type="checkbox"]:checked {
  background-color: #ad95b8;
  border-color: #ad95b8;
}

/* Bold and italic */
.theme-dark {
  --bold-color:   #ffffff;
  --italic-color: #c5c8c6;
}

/* Horizontal rule */
.markdown-rendered hr {
  border-color: #3e4350;
}
```

**Step 2: Verify** - All markdown elements should use Ghostty ANSI colors consistently.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style links, tags, blockquotes, checkboxes with Ghostty colors"
```

---

### Task 10: Components - Modals, menus, tooltips

**Files:**
- Modify: `theme.css`

**Step 1: Style modals, menus, tooltips, and search**

```css
/* --- Components --- */

/* Modals */
.modal-bg {
  background-color: rgba(29, 31, 33, 0.85);
}

.modal {
  background-color: #292c33;
  border: 1px solid #3e4350;
  border-radius: 4px;
}

/* Menus */
.menu {
  background-color: #292c33;
  border: 1px solid #3e4350;
  border-radius: 2px;
}

.menu-item:hover {
  background-color: #363a43;
}

.menu-item.selected {
  background-color: #363a43;
  color: #ffffff;
}

/* Tooltips */
.tooltip {
  background-color: #363a43;
  color: #c5c8c6;
  border-radius: 2px;
}

/* Search */
.search-result-file-title {
  color: #ad95b8;
}

.search-result-file-matched-text {
  color: #e9c880;
}

/* Prompt / Command palette */
.prompt {
  background-color: #292c33;
  border: 1px solid #3e4350;
  border-radius: 4px;
}

.suggestion-item.is-selected {
  background-color: #363a43;
}
```

**Step 2: Verify** - Open command palette (Cmd+P), settings modal, right-click menus.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: style modals, menus, tooltips, and search"
```

---

### Task 11: Scrollbar and finishing touches

**Files:**
- Modify: `theme.css`

**Step 1: Style scrollbar and apply global radius/border refinements**

```css
/* --- Scrollbar --- */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: #363a43;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: #666666;
}

/* --- Global refinements --- */

/* Reduce border-radius globally for terminal feel */
.theme-dark {
  --radius-s: 2px;
  --radius-m: 4px;
  --radius-l: 4px;
}

/* Divider color */
.theme-dark {
  --divider-color: #3e4350;
}

/* Graph view */
.theme-dark {
  --graph-line:            #3e4350;
  --graph-node:            #c5c8c6;
  --graph-node-focused:    #ad95b8;
  --graph-node-tag:        #e9c880;
  --graph-node-attachment: #88a1bb;
}

/* Toggle */
.checkbox-container.is-enabled {
  background-color: #ad95b8;
}
```

**Step 2: Verify** - Scroll various panels. Check graph view colors.

**Step 3: Commit**

```
git add theme.css
git commit -m "feat: add scrollbar styling and global refinements"
```

---

### Task 12: Final review and cleanup

**Files:**
- Modify: `theme.css` (consolidate duplicate `.theme-dark` blocks)

**Step 1: Consolidate all `.theme-dark` variable declarations into a single block at the top**

Move all CSS variable definitions scattered across tasks into one `.theme-dark {}` block. Keep component-level CSS rules separate below.

**Step 2: Review full theme in Obsidian**

Check these areas:
- [ ] Editor: normal text, headings h1-h6, bold, italic, code, links
- [ ] Sidebar: file tree, folder nesting, active file
- [ ] Tabs: active/inactive/hover states
- [ ] Status bar: color, hover
- [ ] Command palette: open Cmd+P, check selected item
- [ ] Settings modal: open Settings, check readability
- [ ] Search: perform search, check result highlighting
- [ ] Code blocks: verify "terminal in terminal" look
- [ ] Graph view: open graph, check node colors

**Step 3: Commit**

```
git add theme.css
git commit -m "refactor: consolidate CSS variables and finalize theme"
```
