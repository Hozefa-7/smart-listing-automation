# Smart Listing Automation — AI-powered multi-marketplace e-commerce pipeline

> **Showcase repository.** The source code is private because it runs a live business. I'm happy to walk through the code in an interview.

An end-to-end system that turns a folder of **raw screenshots or a screen recording** of a digital product into **live, priced, SEO-optimised listings on 7 online marketplaces** without manual work. It uses an LLM vision pipeline, computer vision, REST APIs and browser automation.

I built it alone and use it in production every day: from 8+ hours of manual work per product down to a few minutes.

---

## The problem

Selling one digital gaming product (an in-game account with hundreds of cosmetic items) on several marketplaces meant:

- going through 30–100 screenshots or a long video and **identifying every item** by eye
- writing a **different title, description and keyword set** for each site, each with its own length limits and rules
- making **cover images** and blurring private info
- working out a price per site so that **the amount in hand is the same everywhere** after each site's fees and withdrawal costs
- filling **7 different web forms** with dropdowns, counts and photo uploads
- and later **keeping every copy in sync**: price edits, pausing the other copies when one sells, restocking

## What the system does

```mermaid
flowchart LR
    A[Screenshots / video] --> B[Frame extraction<br/>OpenCV]
    B --> C[Image enhancement<br/>Pillow]
    C --> D[LLM vision<br/>item recognition]
    D --> E[(Structured data<br/>data.json)]
    E --> F[Text generation<br/>titles · descriptions · keywords]
    E --> G[Cover & collage<br/>generation + auto-blur]
    E --> H[Pricing engine<br/>fees · FX · market median]
    F & G & H --> I{Publisher}
    I -->|REST APIs| J[Marketplaces with seller APIs]
    I -->|Playwright| K[Marketplaces without APIs]
    J & K --> L[Sync & monitoring<br/>sold-sync · edits · restock]
    L --> M[Local web dashboard]
```

### 1. Video → best still frames (computer vision)
- Takes frames from screen recordings and keeps only **new content**, using a frame-difference check on downscaled greyscale images
- Drops blurry frames by scoring sharpness with the **variance of the Laplacian**
- Keeps the 15–20 most useful frames, so the vision model's cost and errors go down

### 2. LLM vision → structured data
- Sends screenshots in batches to a **multimodal LLM (Claude API)** together with a set of domain rules (what counts as rare, how to name items, what to ignore)
- Output is **strict JSON**: every item, its rarity tier, levels and counts, which image best shows each item, and **regions to blur** (names, IDs, faces)
- Notes written by the user always override the model's guesses. Items the model isn't sure about are marked for a human to check instead of being guessed

### 3. Automatic visuals
- Builds a cover collage, closeups and thumbnail posters from the model's cover plan
- Uses **connected-component analysis (OpenCV)** to find the highlighted item tile in a screenshot and crop it
- Blurs private info automatically and keeps every image within each site's size and safe-frame limits

### 4. Text generation with per-platform rules
- Titles are ordered by item rarity and built around **search keywords**. The keyword strategy came from measuring live search ranking
- Each marketplace has its own limits (characters, lines, banned words, field maximums), all set in YAML
- Gives each copy of a listing a different title so copies don't compete with each other

### 5. Pricing engine
- The seller sets the **amount they want in hand**. The engine works backwards through each platform's fee, payment and withdrawal costs and **live currency rates**
- Can also check **market prices**: it reads specs from competing listings, compares like with like, and prices at the median with set minimums
- Applies psychological price endings (…4.99 / …9.99) and per-platform markups

### 6. Publishing
- **5 marketplaces through their seller REST APIs** (create, edit, pause, delete, read orders)
- The rest through **Playwright browser automation**, driven by YAML "form recipes" (dropdowns, counts, uploads, checkboxes)
- **Safety guards**: if any field fails, that site is not published and the report says why. One broken product or site never stops the batch

### 7. Lifecycle & operations
- **Sold-sync**: when one copy sells, every other copy is paused or removed on all platforms
- **Bulk edits** across every copy in one command
- **Supplier integration**: dropshipping-style listings that buy the item from a supplier API automatically once a customer orders
- A **local web dashboard** (Python `http.server` + vanilla JS) for search, price-in-hand view, sold orders, pause/delete everywhere, health checks and background jobs

---

## Engineering highlights

| | |
|---|---|
| **In production** | 900+ orders processed, $40k+ paid by buyers, 7 marketplaces, 9 game catalogues |
| **Scale** | ~14,000 lines of Python in 59 modules + a 1,100-line single-page dashboard |
| **Config-driven** | Business rules, fees, platform limits and form steps all live in YAML. A new platform field means one config line, not a code change |
| **Robustness** | Idempotent steps (each step records its own state), per-site failure isolation, dry-run mode for every command |
| **Security** | API keys only in `.env`, secrets never logged, dashboard bound to `127.0.0.1` |
| **Human-in-the-loop** | Dry runs, a review step before publishing, and "unsure → ask" handling for model output |
| **Packaging** | One-click setup script and a Windows `.exe` launcher for a non-technical operator |

## Tech stack

**Python** · **Claude API (multimodal LLM)** · **OpenCV** · **NumPy** · **Pillow** · **Playwright** · **REST APIs / OAuth** · **YAML** · **HTML/CSS/JS** · Windows batch / PyInstaller

## What I learned

- **Prompting for structured output**: strict JSON schemas, domain rules in the prompt, and making the model say it's unsure instead of guessing
- **Cutting LLM cost with classic CV**: cheap OpenCV filtering before an expensive model call
- **Designing for unreliable web UIs**: config-driven selectors, verifying each step, and stopping safely rather than half-publishing
- **Measuring instead of assuming**: listing titles and prices were tuned on real search-ranking and sales data

## Demo: one real product, end to end

*Private details (player name, logins, marketplace names) are blurred or anonymised.*

### Input: raw 4K console screenshots
![input](docs/input.jpg)

### LLM vision output (trimmed)
```json
{
  "game": "cod",
  "size": "large",
  "highlights": [
    "BO7 Prestige Master - Level 176",
    "BO7 BlackCell from 3 seasons (S4 + S5 + S6) - 10 BlackCell operator skins",
    "3 Mastery Camos: Singularity (MP) + Infestation (Zombies) + Apocalypse (Warzone)",
    "8 premium bundles: Mastercraft Death Keeper, Founding Father, Novus Domini, ...",
    "22+ MAX level guns, BlackCell + Legendary blueprints"
  ],
  "stats": {
    "main_game": "Black Ops 7", "level": 176, "prestige": 10,
    "camos_count": 1350, "mastery_camos": 3, "bundles_count": 8, "weapons_max": 22
  },
  "keywords": "bo7 prestige master, singularity camo, apocalypse camo, blackcell, ...",
  "cover_plan": ["..."]
}
```

### Output: generated covers
<p>
  <img src="docs/output.jpg" width="49%" alt="main cover">
  <img src="docs/output-2.jpg" width="49%" alt="detail collage">
</p>

### Operations dashboard
**One product, 13 live copies across 6 marketplaces.** The seller sets the price they want in hand, and each copy's price is worked out from that marketplace's fees.
![accounts](docs/dash-accounts.png)

**Earnings:** money in hand after every fee, per marketplace and per game.
![earnings](docs/dash-earnings.png)

**List & Tools:** every pipeline step as a one-click job, each with a safe "Test (nothing posted)" mode.
![tools](docs/dash-tools.png)

**Sourcing:** import products from supplier links or a wholesale feed (dropshipping).
![sourcing](docs/dash-sourcing.png)

---

*Built by Mohammad Hozefa: final-year BS Artificial Intelligence, FAST-NUCES.*
