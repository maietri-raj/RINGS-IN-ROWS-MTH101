# Rings in Rows — The Algebra of Tree Time

An interactive biology × linear algebra project created by **Maietri** (BS-MS, IISER Mohali), exploring a real Himalayan deodar (*Cedrus deodara*) tree-ring chronology (**NOAA ITRDB INDI010**, Kanasar, Uttarakhand, India) through introductory matrix operations.

## Live Features
- **Chronology Explorer & Window Scrubber:** Inspect annual standardised growth index (`trsgi`) values and sample counts (`numsamp`) from 1953–1988, or paste additional rows directly from NOAA's `indi010r-crn-noaa.txt` archive.
- **Linear Algebra Laboratory:** View 9-year windows as 3 × 3 matrices of consecutive 3-year time blocks, compute transposes, within-window and adjacent-year differences, row sums via matrix-vector multiplication, Euclidean distances, column averages, and mean-centred shape comparisons.
- **Interactive Research Studio:** Step-by-step Living Matrix builder, tree-ring timeline slider, editable matrix sandbox, two-window comparison experiment, Matrix Detective quiz, and Research Wall notes.
- **Themes & Soundscape:** Switch between *Sunlit Meadow*, *Midnight Gold*, and *Botanical Paper* themes, with an optional Web Audio forest soundscape.

## Repository Structure
- `index.html` — Complete self-contained web application (HTML, CSS, and JavaScript).
- `README.md` — Project overview, mathematical scope, and citation details.
- `.nojekyll` — Ensures GitHub Pages serves static files directly without Jekyll processing.
- `LICENSE` — MIT License for code and educational presentation.

## Hosting on GitHub Pages
1. Upload `index.html`, `README.md`, `.nojekyll`, and `LICENSE` to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## Data Source & Citation
- **Archive:** NOAA National Centers for Environmental Information — Borgaonkar – Kanasar – CDDE – ITRDB INDI010 (`indi010r-crn-noaa.txt`, metadata item `noaa-tree-2793`).
- **Regional Context:** Chinthala, B. D. et al. (2025), *Catena*, 254, 108950 (`https://doi.org/10.1016/j.catena.2025.108950`).
