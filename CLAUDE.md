# Codebase Navigation Visualizer

Chrome extension — sidebar on GitHub repo pages showing interactive file tree with recently-changed highlights and import arrows between files.

## Architecture

MV3 Chrome extension with:
- **Content script** (`src/content/`) — injected on github.com, renders a collapsible sidebar with file tree
- **Popup** (`src/popup/`) — settings UI (sidebar position, theme, import arrow style)
- **Lib** (`src/lib/`) — GitHub DOM parsing, tree model building, import detection

### File Structure

```
src/
├── content/
│   ├── sidebar.tsx           # Entry: inject sidebar container, render Preact tree
│   ├── components/
│   │   ├── FileTree.tsx      # Recursive tree component with expand/collapse
│   │   ├── FileNode.tsx      # Single file/folder node with icons and badges
│   │   ├── ImportArrows.tsx  # SVG overlay showing import relationships
│   │   └── SearchBar.tsx     # Filter files in tree
│   └── styles/
│       └── sidebar.css       # Sidebar layout, tree styling, animations
├── popup/
│   ├── index.html
│   ├── index.tsx
│   ├── App.tsx               # Settings panel
│   └── styles/
│       └── popup.css
├── lib/
│   ├── github-api.ts         # Parse repo structure from GitHub DOM + API
│   ├── tree-model.ts         # Build tree from flat file paths
│   ├── import-parser.ts      # Detect import/require statements in file content
│   ├── recency.ts            # Fetch recent commits, map to file change frequency
│   └── types.ts              # TreeNode, FileInfo, ImportEdge, Settings
└── __tests__/
    ├── tree-model.test.ts
    ├── import-parser.test.ts
    └── recency.test.ts
```

### Data Flow

1. Content script detects GitHub repo page via URL pattern
2. `github-api.ts` extracts owner/repo from URL, fetches file tree from GitHub's API (`/repos/:owner/:repo/git/trees/:sha?recursive=1`) — uses `fetch()` with no auth for public repos
3. `tree-model.ts` converts flat path list into nested `TreeNode` structure
4. `recency.ts` fetches recent commits (`/repos/:owner/:repo/commits?per_page=30`) and maps changed files to heat levels
5. Sidebar renders the tree with color-coded recency indicators
6. When a file is clicked, `import-parser.ts` fetches raw content and extracts import paths
7. `ImportArrows.tsx` draws SVG lines between importing and imported files in the tree

### Key Types

```typescript
interface TreeNode {
	name: string;
	path: string;          // full path from repo root
	type: "file" | "dir";
	children: TreeNode[];
	expanded: boolean;
	depth: number;
	heat: HeatLevel;       // how recently changed
}

type HeatLevel = "hot" | "warm" | "cold" | "unknown";
// hot = changed in last 3 commits, warm = last 10, cold = older, unknown = no data

interface FileInfo {
	path: string;
	size: number;
	sha: string;
	url: string;
}

interface ImportEdge {
	from: string;          // importing file path
	to: string;            // imported file path
	type: "esm" | "cjs" | "css" | "other";
}

interface Settings {
	enabled: boolean;
	sidebarPosition: "left" | "right";
	sidebarWidth: number;
	showImportArrows: boolean;
	showHeatMap: boolean;
	theme: "auto" | "light" | "dark";
}
```

### GitHub DOM Integration

GitHub uses dynamic page transitions (Turbo/PJAX). The content script must:

1. Detect initial page load + subsequent navigation via `turbo:load` event or MutationObserver on `<turbo-frame>`
2. Check URL pattern: `github.com/:owner/:repo` (with optional `/tree/:branch/:path`)
3. Extract `owner`, `repo`, `branch` from URL segments
4. Inject sidebar as a sibling to GitHub's main content area

Key DOM selectors (may change — use data attributes when possible):
- Main content: `[data-turbo-frame="repo-content-turbo-frame"]` or `main#js-repo-pjax-container`
- File list: `.react-directory-truncate` (new UI) or `.js-navigation-container` (old)
- Current path: breadcrumb links in `.AppHeader-context-full`

### GitHub API (Unauthenticated)

Public repos only (no auth token needed, 60 req/hr rate limit):
- **Tree**: `GET https://api.github.com/repos/:owner/:repo/git/trees/:sha?recursive=1` — returns all files
- **Commits**: `GET https://api.github.com/repos/:owner/:repo/commits?per_page=30` — recent history
- **File content**: `GET https://raw.githubusercontent.com/:owner/:repo/:branch/:path` — raw file for import parsing
- Cache responses in `chrome.storage.local` with TTL (5 min for trees, 1 min for commits)

### Lib: tree-model.ts

Convert flat paths to nested tree:

```typescript
export function buildTree(paths: string[]): TreeNode {
	const root: TreeNode = { name: "/", path: "", type: "dir", children: [], expanded: true, depth: 0, heat: "unknown" };

	for (const path of paths) {
		const parts = path.split("/");
		let current = root;

		for (let i = 0; i < parts.length; i++) {
			const name = parts[i];
			const isFile = i === parts.length - 1;
			const fullPath = parts.slice(0, i + 1).join("/");

			let child = current.children.find(c => c.name === name);
			if (!child) {
				child = { name, path: fullPath, type: isFile ? "file" : "dir", children: [], expanded: false, depth: i + 1, heat: "unknown" };
				current.children.push(child);
			}
			current = child;
		}
	}

	// Sort: dirs first, then alphabetical
	sortTree(root);
	return root;
}
```

### Lib: import-parser.ts

Regex-based import extraction from file content:

```typescript
// ESM: import X from "./path" | import { X } from "./path" | import "./path"
const ESM_PATTERN = /import\s+(?:[\w{},*\s]+\s+from\s+)?["']([^"']+)["']/g;

// CJS: require("./path")
const CJS_PATTERN = /require\(["']([^"']+)["']\)/g;

// CSS: @import "./path"
const CSS_PATTERN = /@import\s+["']([^"']+)["']/g;
```

Resolve relative imports against the importing file's directory. Map to actual tree paths.

### Lib: recency.ts

Map recent commits to file heat levels:
- Fetch last 30 commits
- For each commit, get changed files (from commit detail endpoint or parse diff)
- Count how many of the last N commits touched each file
- Map to heat: 3+ in last 5 = hot, 1+ in last 15 = warm, else cold

### Sidebar Rendering

- Collapsible panel on the left (configurable) side of the page
- Toggle button: small tab on the edge of the screen
- Tree view with:
  - Folder icons (open/closed) and file type icons
  - Color dot or background tint for heat level
  - Click file → navigate to file view
  - Click folder → expand/collapse
  - Search/filter bar at top
- Import arrows: SVG overlay with curved lines between tree nodes

### Popup Settings

- Enable/disable sidebar
- Sidebar position: left/right
- Width slider: 200-400px
- Show import arrows toggle
- Show heat map toggle
- Theme: auto/light/dark
- Store in `chrome.storage.local`

## Hard Rules

- Tabs for indentation, double quotes, semicolons — enforced by Biome config
- All source in `src/`, built output in `dist/`
- No auth tokens — public repos only via unauthenticated GitHub API
- Cache all API responses in `chrome.storage.local` with TTL
- Graceful degradation: show message for private repos, handle rate limits
- Use Preact (not React) — smaller bundle for extension context
- Test pure logic (tree-model, import-parser, recency) with Vitest; manual test DOM integration

## Build Order

1. `src/lib/types.ts` — all interfaces
2. `src/lib/tree-model.ts` + test — build tree from paths
3. `src/lib/import-parser.ts` + test — regex import extraction
4. `src/lib/recency.ts` + test — commit → heat mapping
5. `src/lib/github-api.ts` — fetch tree/commits from GitHub API
6. `src/content/components/FileNode.tsx` — single node
7. `src/content/components/FileTree.tsx` — recursive tree
8. `src/content/components/SearchBar.tsx` — filter
9. `src/content/sidebar.tsx` — inject + render
10. `src/content/styles/sidebar.css` — layout
11. `src/content/components/ImportArrows.tsx` — SVG overlay
12. `src/popup/` — settings panel
13. `npm run build` + load unpacked + manual test

## Testing Strategy

- `tree-model.test.ts` — verify flat paths build correct nested tree, sort order
- `import-parser.test.ts` — ESM/CJS/CSS import extraction, relative path resolution
- `recency.test.ts` — commit data → heat level mapping
- Manual: load on popular GitHub repos (React, Next.js), verify tree accuracy

## Chrome APIs Used

- `chrome.storage.local` — cache API responses, persist settings
- `chrome.runtime.onMessage` / `sendMessage` — popup ↔ content communication
- `chrome.tabs.sendMessage` — popup → content script
- Content script injection on `github.com/*`

## Permissions

- `activeTab` — access current GitHub tab
- `storage` — cache and settings
- Content scripts on `https://github.com/*`

## Edge Cases

- Private repos: graceful fallback ("This extension works with public repositories")
- Rate limiting: show "Rate limited" state, retry after delay
- Large repos (>10k files): paginate tree, lazy-load branches
- GitHub UI changes: use data attributes over class names, fallback selectors
- SPA navigation: `turbo:load` + MutationObserver to detect page changes
