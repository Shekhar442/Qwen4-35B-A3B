# Qwen4-35B-A3B in 3D

An interactive 3D explorer of the Qwen4-35B-A3B neural network architecture. It is a single self-contained HTML page. You orbit the model, click a part to open it into smaller parts, fold it back up, or follow a guided tour. Each part has a side panel with its purpose, formula, tensor shapes and parameter count, next to a collapsible component tree.

## Files

| File | Description |
| --- | --- |
| [`Qwen4-35B-A3B in 3D.html`](<Qwen4-35B-A3B in 3D.html>) | The application. HTML, CSS and JavaScript are all in one file, and all model content is embedded as data. |
| [`Qwen4-35B-A3B in 3D.md`](<Qwen4-35B-A3B in 3D.md>) | A text export of the page captured in one UI state. It shows the title, the intro line, the "Layers 9–12" detail panel and the component tree. It is not a full description of the model. |
| [`server.js`](server.js) | Minimal Node.js server (built-in `http` only) that serves the page at `/`. |
| [`package.json`](package.json) | Node.js project manifest with the `start` script. |

## Running it

Requires Node.js 18 or newer. There are no npm dependencies to install.

```bash
npm start
```

Then open http://localhost:3000. Set the `PORT` environment variable to use another port, for example `PORT=8080 npm start`.

You can also open the HTML file directly in a modern browser with WebGL, without Node.js.

The page loads three external resources from CDNs, so it needs network access on first load:

- Geist font from Google Fonts
- three.js r128 from cdnjs
- `OrbitControls.js` from jsDelivr (three@0.128.0)

If three.js fails to load, or WebGL is unavailable, the 3D view shows a message. The component tree and detail panel still work.

## Using it

- **Drag** to rotate, and **scroll or pinch** to zoom.
- **Click a part** in the 3D view, or a name in the tree, to select it and open it into its children.
- **Open / Close this part** (panel button) and the `+` / `−` toggles in the tree expand and collapse a part.
- **Whole model** resets the view and **Up one level** selects the parent.
- **Pause / Play flow** toggles the animated dots that show data moving between parts.
- **Back / Next** step through a 19-stop guided tour.
- **Deep links**: the selected part is stored in the URL hash, for example `#l4-qsa` or `#ngram`.
- The layout switches to a stacked view below 860 px width.
- The page follows the system light or dark theme and respects `prefers-reduced-motion`.

## What the page describes

According to the page, the model is a 40-layer mixture-of-experts language model with vision input and a one-million-token context (1,048,576 tokens).

| Fact | Value |
| --- | --- |
| Core parameters | 35.0B ("35B" counts the core only) |
| Active per token | 3.83B |
| Total without draft layer | 56.0B |
| Hidden size | 2,048 |
| Vocabulary | 248,320 |
| Context | 1,048,576 tokens |

### Architecture overview

```mermaid
flowchart LR
    T[Text embedding<br/>509M] --> C
    V[Vision tower<br/>447M] --> C
    N[N-gram table<br/>20.5B] -.->|layer 2 only| D
    C[Copy to 4 streams] --> D[Decoder<br/>40 layers, 34.0B]
    D --> M[Final mixer]
    M --> H[Output head<br/>509M]
    M --> P[Draft layer / MTP<br/>~0.85B]
```

The main components are:

- **Decoder**: ten repeats of a four-layer block, each with 3 Gated DeltaNet layers followed by 1 sparse-attention layer. That gives 30 DeltaNet layers and 10 sparse-attention layers. Every layer ends with a mixture-of-experts feed-forward. A block has about 3.40B parameters (3.42B for the first block, which includes the n-gram injection layer).
- **Four residual streams**: the embedding is copied into four parallel streams. Each block uses a *read gate* to pick one vector from the streams and a *write gate* to scale its output back into each stream. The gate also does the normalizing, so there is no separate pre-norm. A *final mixer* folds the four streams into one vector.
- **Gated DeltaNet** (30 layers): linear attention with a fixed-size memory matrix per head (32 × 128 × 128 per layer), so cost and memory do not grow with context. It uses projections, a short causal convolution, forget and write gates (alpha and beta), a delta-rule memory update and a gated readout.
- **Qwen Sparse Attention** (10 layers): an indexer groups keys by four, scores the groups and keeps the best 512 (2,048 tokens). Grouped-query attention then runs on those tokens (16 query heads, 2 key/value heads). The key/value cache is about 20 KB per token across the 10 layers, or about 20 GiB at 1M tokens. The page notes that the config calls these layers `full_attention`, but they are sparse.
- **Mixture of experts**: 256 routed experts (2,048 → 512 → 2,048) with 8 active per token, plus one always-on shared expert behind a sigmoid gate. About 809M parameters are held per layer and about 28.8M are used per token.
- **N-gram table**: a 20.5B-parameter lookup table of two- and three-token phrases (160,003,584 rows × 128). Phrases are hashed into 16 sub-tables, each token reads 16 rows (about 4 KB), and the result feeds layer 2 only. The page says the table can live in system memory or on an SSD.
- **Vision tower**: patch embedding (2 × 16 × 16, width 1,152), 27 transformer blocks, and a 2 × 2 patch merger. It produces one token per 32 × 32 pixels (447M parameters).
- **Draft layer (multi-token prediction)**: one extra decoder layer with sparse attention that drafts a few tokens. The main model verifies them in one pass. The page gives its size as "about 0.85B, by my count".

### Guided tour stops

Whole model → Token embedding → Copy to four streams → Layer 1 → its attention gate → Gated DeltaNet → Memory matrix → Mixture of experts → 256 routed experts → N-gram table → N-gram injection (layer 2) → Layer 4 → Qwen Sparse Attention → Indexer → Key/value cache → Vision tower → Final mixer → Output head → Draft layer

## How the page is built

The script in [`Qwen4-35B-A3B in 3D.html`](<Qwen4-35B-A3B in 3D.html>) has these main parts:

- **Content tree**: nodes are built with a `node(id, name, kind, {...})` helper. Each node holds a description (`x`), an optional formula (`e`), facts (`f`), a note on the picture (`p`), a picture key (`g`) and lazily created children (`c`). Factory functions (`gate`, `delta`, `qsa`, `moe`, `layer`, `block`, `inject`) build the repeated parts. `ROOT` is the whole model.
- **Pictures**: each part is drawn as a set of boxes in a unit cube, defined in the `pics` table (`streams`, `matrix`, `experts`, `towers`, `image` and others). They are rendered with a `THREE.InstancedMesh`. Active experts and selected context groups are highlighted in orange (`#ff4f00`) and re-randomised every 1.8 s as an illustration. The page says these highlight patterns are illustrative.
- **Layout**: `measure` and `place` size an open part to fit its children plus padding. Parts are laid out along the `x` axis or the `y` axis, depending on the part.
- **Camera and animation**: `frame` fits the selected part from the current viewing angle. `step` eases sizes, positions, opacity and camera each frame. The wires and moving dots between sibling parts come from `route`, and the long wire from the n-gram table to layer 2 is added there as well.
- **Side panel**: `panel` renders the breadcrumbs, details, facts and tree. `go` and `toggle` handle selection and expansion. Labels in the 3D view are HTML buttons positioned by `putTags`.
- **Colours by kind**: DeltaNet is blue, sparse attention is pink, experts are dark grey, the n-gram table is yellow, vision is green, the draft layer is purple, gates are grey-blue, and core and I/O parts are grey.

## Notes

- All numbers come from the page's own embedded content. I did not check them against any external source.
- The Markdown file reflects only the state where "Layers 9–12" was selected, which is why it lists a single block's details (3 DeltaNet, 1 sparse attention, 3.40B).
