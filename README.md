# LightZotero

A single-file, offline literature review dashboard for researchers. Organize papers by research project, classify their relationship to your work, track your reading progress, and search across everything -- all inside one HTML file with zero dependencies.

No server, no account, no installation. Download one file, open it in your browser, done.

## Screenshots

> *Coming soon -- screenshots of the dashboard, expanded card view, and sidebar statistics.*

## Quick Start

1. **Download** `index.html` (or clone this repository).
2. **Double-click** the file to open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. **That's it.** You're looking at the dashboard with 5 demo papers. Start reading below to replace them with your own.

## How to Add Your Papers

### Step 1 -- Open in a text editor

Open `index.html` in any text editor. Recommended options:

- **VS Code** (free, best for this) -- right-click the file > "Open with Code"
- **Sublime Text**
- **Notepad++** (Windows)
- **TextEdit** (macOS -- make sure it is in plain text mode)
- Any editor that can handle HTML/JavaScript

### Step 2 -- Find the `PAPERS_DATA` array

Search for `PAPERS_DATA` (Ctrl+F or Cmd+F). You will find it around **line 139**. It looks like this:

```javascript
const PAPERS_DATA = [
{
  id:"vaswani2017", ...
},
...
];
```

### Step 3 -- Copy an existing entry and modify it

The easiest approach: copy one of the demo entries (everything between `{` and `},`), paste it at the end of the array (before the closing `];`), and change each field.

Here is the full template with every field explained:

```javascript
{
  id: "smith2024",                // Short unique identifier. Use "firstauthor+year" format.
  ref: {"ProjectA": 1},           // Reference number within each project. 
                                  //   {"ProjectA": 3, "ProjectB": 1} means this paper is
                                  //   reference #3 in Project A and #1 in Project B.
  title_en: "Paper Title Here",   // Full paper title.
  authors: "Smith & Jones",       // Author names (keep it short, e.g., "Smith et al.").
  year: 2024,                     // Publication year (number, no quotes).
  venue: "NeurIPS 2024",          // Where published (journal name, conference name, or "arXiv").
  venue_quality: 3,               // Quality rating for the venue:
                                  //   1 = regional / workshop
                                  //   2 = solid venue
                                  //   3 = top venue
  core_finding: "One sentence summarizing the key contribution or finding of this paper.",
  method_data_model: "Methods used, datasets, models (e.g., 'ResNet-50, trained on ImageNet').",
  relation: "ally",               // How this paper relates to YOUR work. Options:
                                  //   "ally"          -- supports your approach
                                  //   "complement"    -- fills a gap your work does not cover
                                  //   "competitor"    -- proposes an alternative to your method
                                  //   "contradiction" -- presents findings that conflict with yours
                                  //   "background"    -- general background / foundational work
  relation_detail: "Explain specifically how this paper connects to your research.",
  what_to_do: "Concrete action: cite in section X, borrow their evaluation protocol, etc.",
  abstract_en: "Full abstract or a summary paragraph. This text is shown when you click 'Abstract' in the expanded card.",
  tags: ["tag1", "tag2", "tag3"], // Searchable tags. Used by the search bar.
  papers: ["ProjectA"],           // Which project(s) this paper belongs to.
                                  //   Must match the `id` values in PAPER_GROUPS (see below).
  status: "unread"                // Initial read status: "read" or "unread".
                                  //   Once you click the status dot in the UI, the browser
                                  //   remembers your choice via localStorage and this value
                                  //   is overridden.
}
```

### Step 4 -- Delete the demo papers

Once you have added your own papers, delete the 5 demo entries (vaswani2017, devlin2019, he2016, goodfellow2014, brown2020).

### Important formatting rules

- Every entry except the last one must end with a comma: `},`
- The last entry before `];` should end with just `}`
- Strings use double quotes `"..."` (standard for JSON-like data).
- `year` and `venue_quality` are numbers -- no quotes around them.
- `ref`, `tags`, and `papers` are objects/arrays -- follow the syntax exactly.

## How to Add Project Groups

Search for `PAPER_GROUPS` (around **line 124**). You will see:

```javascript
const PAPER_GROUPS = [
  {id:"SurveyA", name:"Project A: Survey Paper", color:"#3498db"},
  {id:"MethodB", name:"Project B: Method Paper", color:"#e74c3c"},
  {id:"AppC",    name:"Project C: Application Paper", color:"#2ecc71"}
];
```

To add a new project group:

1. Copy one line.
2. Change `id` to a short identifier (this is what you reference in each paper's `papers` array).
3. Change `name` to a human-readable name (shown in the top tab bar).
4. Change `color` to any hex color code (e.g., `"#9b59b6"` for purple).

Example -- adding a fourth project:

```javascript
const PAPER_GROUPS = [
  {id:"SurveyA", name:"Project A: Survey Paper", color:"#3498db"},
  {id:"MethodB", name:"Project B: Method Paper", color:"#e74c3c"},
  {id:"AppC",    name:"Project C: Application Paper", color:"#2ecc71"},
  {id:"ClinD",   name:"Project D: Clinical Study", color:"#9b59b6"}
];
```

Then, in any paper entry, add `"ClinD"` to its `papers` array to assign it to this group.

## How to Search and Filter

### Top bar controls

| Control | What it does |
|---------|-------------|
| **Search box** | Type any keyword to search across titles, authors, core findings, relation details, action items, abstracts, and tags. Results update in real time. |
| **Project tabs** | Click a project tab (e.g., "Project A: Survey Paper") to show only papers in that project. Click "All" to see everything. |
| **Sort dropdown** | Sort papers by reference number, year, or relation type. |
| **Expand All / Collapse All** | Toggle all cards open or closed at once. |

### Sidebar

The left sidebar shows live statistics for the current view:
- Total number of papers
- Read vs. unread count
- Breakdown by relation type (ally, complement, competitor, contradiction, background)
- Distribution across projects

### Reading papers

- **Click a card row** to expand it and see all details (title, method, relation, action items).
- **Click "Abstract"** inside an expanded card to show/hide the abstract.
- **Click the colored dot** on the right side of any card to toggle between read (green) and unread (red). This updates the sidebar statistics immediately.

## Data Storage

LightZotero uses two layers of storage:

| What | Where | Persists across sessions? |
|------|-------|--------------------------|
| Paper data (titles, authors, findings, etc.) | Inside `index.html` (the `PAPERS_DATA` array) | Yes -- it is part of the file itself. |
| Read/unread status | Browser `localStorage` (key: `lightzotero_status`) | Yes, as long as you use the same browser and do not clear browser data. |

This means:
- Your paper data is always safe inside the HTML file. Back up the file to back up everything.
- If you open the file in a different browser (or clear localStorage), all papers will reset to their default `status` value in the code, but your data is still there.

## Customization

### Changing relation types

Search for `RELATION_MAP` (around **line 130**). You can rename labels, change icons, or add new relation types. If you add a new type, also add a matching CSS class (`.rel-yourtype`) with a background color.

### Changing colors

- **Relation badge colors**: modify the `.rel-ally`, `.rel-complement`, etc. CSS classes near line 72.
- **Project colors**: change the `color` field in `PAPER_GROUPS`.
- **General theme**: the app uses a neutral gray/white palette. Edit the CSS at the top of the file to match your preferences.

### Venue quality stars

The `venue_quality` field maps to star ratings: 1 star, 2 stars, or 3 stars. These are purely visual indicators.

## FAQ

**Can I use this offline?**
Yes. LightZotero is 100% offline. No internet connection is needed. It is a single HTML file with no external dependencies.

**Will I lose my paper data if I clear my browser cache?**
No. Paper data lives inside the HTML file itself. Only the read/unread status is stored in localStorage. If you clear browser data, papers will revert to their default status ("read" or "unread" as written in the code), but all paper information remains intact.

**Can multiple people use the same file?**
Yes. Share the `index.html` file with your team. Each person's read/unread tracking is independent (stored in their own browser's localStorage).

**What if I accidentally break the file?**
Use `git` to revert, or keep a backup copy. The most common mistake is a missing comma between entries or a mismatched bracket. If the page loads blank, open the browser developer console (F12) to see the JavaScript error message and line number.

**Can I add more than 100 papers?**
Yes. There is no hard limit. Performance remains smooth with several hundred papers.

## License

MIT
