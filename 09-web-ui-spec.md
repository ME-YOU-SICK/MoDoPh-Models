# MoDoPh Observatory — Web UI Specification

## Concept & Vision

**The Observatory** — A research-grade control center for building MoDoPh-native AI systems. Not a toy chat interface, not a generic "AI playground" — a serious tool for understanding, configuring, and improving an AI system at the architecture level. It should feel like mission control for philosophy: precise, data-rich, warm, and intellectually deep. Every interaction should convey that you're working with something sophisticated.

The aesthetic: **Warm Obsidian** — a dark environment that doesn't strain the eyes through long sessions, punctuated by amber/gold data accents and the quiet glow of active systems. Think the reading room of a great library meets a research vessel's bridge.

---

## Design Language

### Aesthetic Direction
- **Warm Obsidian**: Deep near-black backgrounds with warm undertones (not cold blue-black)
- **Amber/Gold accents**: Primary interactive color — warm, distinctive, not generic purple
- **Data density**: Information-rich displays, like a research dashboard
- **Serif + Mono pairing**: Playfair Display (or similar serif) for headings to convey philosophy/depth, JetBrains Mono for data/code

### Color Palette
```css
--bg-deep:       #0c0a09;       /* Warmest black */
--bg-surface:    #1c1917;       /* Card/panel backgrounds */
--bg-elevated:   #292524;       /* Modals, dropdowns */
--bg-hover:      #3c3836;       /* Hover states */
--border:        #44403c;       /* Subtle borders */
--border-accent: #78350f;       /* Amber-tinted border */

--text-primary:  #fafaf9;       /* Stone-50 */
--text-secondary:#a8a29e;       /* Stone-400 */
--text-muted:    #78716c;       /* Stone-500 */

--amber-400:     #fbbf24;       /* Primary accent */
--amber-500:     #f59e0b;       /* Primary accent hover */
--amber-600:     #d97706;       /* Active states */
--amber-900:     #78350f;       /* Amber tint bg */

--green-400:     #4ade80;       /* Success / active training */
--red-400:       #f87171;       /* Errors */
--blue-400:      #60a5fa;       /* Info / links */

--glow-amber:    rgba(251, 191, 36, 0.15);
```

### Typography
- **Headings**: Playfair Display (serif) — conveys philosophy, depth, intellectual tradition
- **Body**: Source Sans 3 (clean, readable sans-serif) — practical readability
- **Data/Code**: JetBrains Mono — precise, technical, modern monospace
- **Scale**: 12/14/16/20/28/40/56px with generous line-height

### Spatial System
- Base unit: 4px
- Component padding: 12px / 16px / 24px
- Section gaps: 24px / 32px
- Card border-radius: 12px
- Input border-radius: 8px

### Motion Philosophy
- **Purposeful only**: Animation serves function — showing state changes, guiding attention
- **Entrance**: Subtle fade-up (translateY 8px → 0, opacity 0 → 1, 200ms ease-out)
- **State transitions**: 150ms for hover, 200ms for active states
- **Data updates**: Smooth number transitions, pulsing glow on active processes
- **No decorative animation**: Nothing that slows down research work

---

## Layout & Structure

### App Shell
```
┌─────────────────────────────────────────────────────────────┐
│  [Logo] MoDoPh Observatory          [GPU] [Status] [?]    │  ← Topbar (56px)
├──────────┬──────────────────────────────────────────────────┤
│          │                                                   │
│  Sidebar │              Main Content Area                   │
│  (240px) │                                                   │
│          │                                                   │
│  ○ Data  │   [Page-specific content]                        │
│  ○ Train │                                                   │
│  ○ Know  │                                                   │
│  ○ Think │                                                   │
│  ○ Learn │                                                   │
│          │                                                   │
├──────────┴──────────────────────────────────────────────────┤
│  [Status bar] Processes: 1 running | GPU: 76% | VRAM: 5.1GB │  ← Status bar (32px)
└─────────────────────────────────────────────────────────────┘
```

### Pages

1. **Data Collection** (`/data`) — HuggingFace dataset browser, collection config, preview
2. **Training Studio** (`/train`) — Model config, run training, live metrics
3. **Knowledge Base** (`/knowledge`) — Browse, search, edit knowledge concepts
4. **Reasoning Playground** (`/think`) — Interactive query with full MoDoPh output
5. **Learning Monitor** (`/learn`) — Queue, idle scheduler, error analysis

### Responsive Strategy
- Primary target: Desktop (1280px+)
- Sidebar collapses to icons at < 1024px
- Content reflows gracefully to 768px minimum

---

## Features & Interactions

### 1. Data Collection (`/data`)

**Dataset Browser**
- Search HuggingFace datasets with instant results (debounced 300ms)
- Show dataset metadata: name, size, splits, description snippet
- Click to expand: full description, column preview (first 3 rows as table)
- Filter by: task type (text, code, dialogue), size range, quality signals

**Collection Configuration**
- Add datasets to "collection queue" — list of datasets to process
- Per-dataset settings: max samples, preprocessing options, layer assignment
- Layer assignment: Base, Knowledge, Reasoning, or Custom
- "Collect All" button with progress indicator

**Collection Status**
- Live progress: samples collected / total, estimated time
- Log viewer: last 50 collection events, auto-scroll
- Collection history: past collections with stats

**Interactions**
- Hover dataset card → subtle elevation + border glow
- Click dataset → slide-in detail panel from right (480px)
- "Add to Collection" button with check animation
- Progress bar with percentage + throughput (samples/sec)

### 2. Training Studio (`/train`)

**Configuration Panel (left, 360px)**
- Model architecture: vocab size, d_model, n_heads, n_layers, seq_len (with RTX 4060 recommendations)
- Training: batch_size, lr, epochs, warmup, weight_decay, grad_clip
- Optimization: gradient_checkpointing toggle, AMP toggle, gradient_accumulation
- Data: select train/val files from collected data
- "Start Training" button (amber, prominent)
- "Save Config" / "Load Config" dropdown

**Live Metrics (center, fills remaining)**
- Real-time loss chart (train + val on same plot, dual Y-axis)
- GPU utilization gauge (circular)
- VRAM usage bar (colored: green < 70%, amber 70-85%, red > 85%)
- Current learning rate
- Steps per second
- Epoch progress: current / total, ETA

**Training Log**
- Collapsible panel at bottom
- Last 100 log lines with syntax highlighting
- Filter: INFO / WARN / ERROR
- Jump to end button

**Checkpoint Manager**
- Table: checkpoint name, epoch, val_loss, created_at
- "Load" / "Delete" actions
- Star to mark as "best"

**States**
- Idle: "Start Training" enabled, metrics show placeholder
- Running: pulsing amber border on config panel, metrics updating live
- Complete: success banner, "View History" button
- Error: red banner with error message, "Retry" button

### 3. Knowledge Base (`/knowledge`)

**Search Bar** (prominent, top)
- Full-text search with instant results
- Filter chips: category, quality range, confidence range

**Concept Cards** (grid layout, 3 columns)
- Name, category badge, quality score bar, confidence indicator
- Snippet of summary
- "View" / "Edit" / "Delete" actions on hover
- Click → full detail view

**Detail View** (slide-in panel)
- Full concept: name, category, subcategory, summary, key_principles, arguments_for, arguments_against, related_concepts, sources
- Edit mode: inline form with live preview
- "Add to Training Data" button
- Metadata: quality_score, confidence, last_updated, version

**Stats Panel** (right sidebar)
- Total concepts
- Category distribution (bar chart)
- Quality distribution (histogram)
- Recently added

### 4. Reasoning Playground (`/think`)

**Query Input** (top)
- Large textarea with placeholder: "Ask anything..."
- "Think" button (amber, prominent)
- Reasoning paths slider (1-5)
- Temperature slider (0.1 - 1.5)
- Max tokens input

**Response Display** (main area)
- Generated text with typewriter effect (50ms per token)
- MoDoPh Metadata panel below response:
  - Confidence score (large, colored by level)
  - Response strategy badge (commit/hedge/explore/defer)
  - Risk level indicator
  - Assumptions list (collapsible)
  - Contradictions list (collapsible)
  - Alternative views (collapsible)
  - Knowledge sources used
- "Rate this response" — thumbs up/down + optional feedback text

**Interaction History** (left sidebar, collapsible)
- Last 20 queries with response preview
- Click to reload
- Clear history button

### 5. Learning Monitor (`/learn`)

**Queue Overview**
- Task cards in Kanban-style columns: Pending, Processing, Completed, Failed
- Each card: task type icon, query snippet, confidence, priority badge
- Drag to re-priority (optional, nice-to-have)

**Scheduler Status**
- Active/Paused toggle
- Idle check interval setting
- Tasks per cycle setting
- "Run Cycle Now" button
- Last cycle timestamp and result

**Statistics**
- Tasks processed over time (line chart)
- Error category breakdown (pie chart)
- Knowledge growth over time (area chart)
- Confidence distribution histogram

**Error Analysis**
- Expandable list of recent errors
- Category, root cause, suggestions
- "Apply fix" button (where applicable)

---

## Component Inventory

### Navigation
- **Sidebar**: Fixed left, 240px, collapsible to 64px icons-only
- **Topbar**: Fixed top, 56px, blur backdrop
- **Status bar**: Fixed bottom, 32px, monospace text

### Data Display
- **MetricCard**: Label, large value, optional trend indicator, optional sparkline
- **LossChart**: Line chart with train/val curves, zoom, tooltip on hover
- **Gauge**: Circular progress indicator (GPU, confidence)
- **BarChart**: Horizontal bars for category distribution
- **ProgressBar**: Animated fill, percentage label, throughput indicator

### Forms
- **Slider**: Labeled, value display, min/max labels
- **NumberInput**: Spinner + direct input, with increment buttons
- **Toggle**: Amber when active, smooth transition
- **Select**: Custom styled dropdown with search
- **TextArea**: Auto-resize, character count optional

### Feedback
- **Toast**: Slide-in from top-right, auto-dismiss 4s, types: info/success/warning/error
- **Modal**: Centered, backdrop blur, slide-up entrance
- **SlidePanel**: Right-side panel, 480px, full content area
- **LoadingSpinner**: Amber pulsing ring
- **Skeleton**: Animated placeholder during loading

### Buttons
- **Primary**: Amber fill, dark text, hover darken
- **Secondary**: Stone border, stone text, hover fill
- **Ghost**: No border, hover subtle background
- **Danger**: Red tint, red hover

---

## Technical Approach

### Backend (FastAPI)

**Architecture**
```
server/
├── main.py              # FastAPI app, CORS, lifespan
├── routers/
│   ├── datasets.py      # HF dataset search & collection
│   ├── training.py      # Training start/stop/monitor
│   ├── knowledge.py     # CRUD for knowledge store
│   ├── reasoning.py     # Query the reasoning pipeline
│   └── learning.py      # Learning queue operations
├── services/
│   ├── hf_service.py    # HuggingFace API wrapper
│   ├── train_service.py # Training process manager
│   ├── model_service.py # Model loading/inference
│   └── knowledge_service.py
├── websockets/
│   └── training_ws.py   # Real-time training updates
└── config.py            # Server configuration
```

**API Endpoints**

*Datasets*
- `GET /api/datasets/search?q={query}&limit=20` — Search HF datasets
- `GET /api/datasets/{id}` — Get dataset details
- `POST /api/datasets/collect` — Start collection job
- `GET /api/datasets/status/{job_id}` — Collection progress
- `GET /api/datasets/collected` — List collected datasets

*Training*
- `GET /api/training/config` — Get current config
- `POST /api/training/start` — Start training (background)
- `POST /api/training/stop` — Stop training
- `GET /api/training/status` — Training status
- `GET /api/training/history` — Training history
- `GET /api/training/checkpoints` — List checkpoints
- `POST /api/training/checkpoints/{name}/load` — Load checkpoint
- `WS /ws/training` — WebSocket for live metrics

*Knowledge*
- `GET /api/knowledge?q={query}&category={cat}&limit=20` — Search
- `GET /api/knowledge/{id}` — Get concept
- `POST /api/knowledge` — Create concept
- `PUT /api/knowledge/{id}` — Update concept
- `DELETE /api/knowledge/{id}` — Delete concept
- `GET /api/knowledge/stats` — Statistics

*Reasoning*
- `POST /api/reasoning/query` — Submit query, get response
- `GET /api/reasoning/history` — Query history

*Learning*
- `GET /api/learning/stats` — Engine statistics
- `GET /api/learning/queue` — Queue status
- `POST /api/learning/cycle` — Run one cycle
- `GET /api/learning/errors` — Recent errors

**WebSocket Protocol (Training)**
```json
// Server → Client
{"type": "loss", "step": 100, "train_loss": 2.34, "val_loss": 2.45}
{"type": "metrics", "gpu_util": 76, "vram_used": 5.1, "vram_total": 8.2, "lr": 0.0004}
{"type": "epoch", "epoch": 2, "total": 60, "eta_seconds": 3600}
{"type": "complete", "final_val_loss": 1.23}
{"type": "error", "message": "OOM on batch 50"}
```

### Frontend (React + Vite)

**Architecture**
```
web/
├── src/
│   ├── main.tsx
│   ├── App.tsx               # Router + layout
│   ├── api/
│   │   └── client.ts        # API client (fetch + WebSocket)
│   ├── stores/
│   │   ├── trainingStore.ts  # Zustand: training state
│   │   └── appStore.ts      # Zustand: app-wide state
│   ├── components/
│   │   ├── ui/              # Base components (Button, Card, Input, etc.)
│   │   ├── charts/          # LossChart, Gauge, etc.
│   │   └── layout/          # Sidebar, Topbar, StatusBar
│   ├── pages/
│   │   ├── DataPage.tsx
│   │   ├── TrainingPage.tsx
│   │   ├── KnowledgePage.tsx
│   │   ├── ThinkPage.tsx
│   │   └── LearnPage.tsx
│   └── styles/
│       └── globals.css      # CSS variables, base styles
├── index.html
├── vite.config.ts
└── package.json
```

**State Management**
- Zustand for global state (training status, sidebar state)
- React Query for server state (data fetching, caching)
- Local state for component-specific UI state

**Key Libraries**
- `react-router-dom` — routing
- `@tanstack/react-query` — server state
- `zustand` — client state
- `recharts` — charts
- `framer-motion` — animations
- `react-hot-toast` — notifications

### Data Flow
- FastAPI serves on `http://localhost:8000`
- Vite dev server on `http://localhost:5173`
- CORS configured to allow frontend origin
- WebSocket at `ws://localhost:8000/ws/training`

---

## File Structure

```
modoph-philosophy/
├── server/                    # FastAPI backend (NEW)
│   ├── main.py
│   ├── routers/
│   │   ├── datasets.py
│   │   ├── training.py
│   │   ├── knowledge.py
│   │   ├── reasoning.py
│   │   └── learning.py
│   ├── services/
│   │   ├── hf_service.py
│   │   ├── train_service.py
│   │   ├── model_service.py
│   │   └── knowledge_service.py
│   ├── websockets/
│   │   └── manager.py
│   └── config.py
├── web/                       # React frontend (NEW)
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── api/
│   │   ├── stores/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   ├── index.html
│   ├── vite.config.ts
│   └── package.json
├── modoph/                    # Existing framework
├── config/
└── docs/
```
