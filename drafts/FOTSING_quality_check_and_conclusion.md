# Q4 hand-off, quality check and conclusion – Dan Katel FOTSING TANKOU

## 1. Q4 – ready for the merge (Sharan)

- **Draft:** `drafts/FOTSING_draft.ipynb` (runs without errors, about 2 minutes because of the OPTICS tuning).
- **Final notebook section 7:** copy cells 1–6 of the draft. Data path: replace `../data/` and `../outputs/` with
  `data/` and `outputs/` if the final notebook sits at the repository root.
- **Functions** (all with `# Function / # Input / # Output`): `prepare_points`, `spatial_clusters`, `cluster_map`,
  `tune_optics`, `elbow_kmeans`, `kmeans_clusters`, `compare_maps`, `cluster_summary`, `export_figures_html`.
- **Calls for `main()`:**
  ```python
  points = prepare_points(crimes, "NARCOTICS", 2025)
  points, fig_optics = spatial_clusters(points, min_samples=50, xi=0.02, min_cluster_size=0.02)
  elbow_table, fig_elbow = elbow_kmeans(points)
  points, fig_kmeans = kmeans_clusters(points, k=5)
  fig_compare = compare_maps(points)
  hotspot_table, fig_summary = cluster_summary(points)
  figures["Q4 – Hotspots"] = [fig_optics, fig_compare, fig_elbow, fig_summary]
  ```
  `tune_optics` takes about 1.5 minutes; it can stay in the notebook section but does not need to run in `main()`.
- **Standalone figures:** `outputs/FOTSING_figures.html`.

## 2. Quality check against the penalty list (first pass on the drafts, 5 Dec)

The final notebook `JANAKIRAMAN_notebook.ipynb` is **not merged yet**, so this first pass checks the five drafts.
It must be repeated on the final notebook after the merge.

| Item | Status | Owner / action |
|---|---|---|
| Top cell: 5 names + GitHub link | ⏳ final notebook missing | Sharan: add it in the first cell of the final notebook |
| Task 1: shape, dtypes, missing values, ranges, description | ✅ in `Sharan_draft` (section 1–2, `explore_data`) | – |
| Every function has `# Function / # Input / # Output` | ✅ all functions of the 5 drafts (automatic check) | ZHU: headers like `# Function: build_transactions` only repeat the name; better to describe what it does (e.g. "builds one Boolean basket per crime") |
| Every indicator has what / how calculated / how to read | ✅ Sharan, SONG, Eliott, Dan · ⚠️ ZHU | ZHU: the **rules scatter plot (A3)** and the **arrest / domestic bar charts (A4)** have a description but not the explicit *What it is / How it is calculated / How to read it* structure; support, confidence and lift are complete |
| Every dropped column, row or filter explained | ✅ cleaning table (Sharan), top-10 types / ≥ 1,000 incidents / districts 1–25 (SONG), 200,000-row sample and `OTHER` mapping (ZHU), narcotics-2025 subset (Dan) | – |
| 4 queries + bonus, each with a chart | ✅ Q1 (SONG), Q2 (ZHU), Q3 + bonus (Eliott), Q4 (Dan) | – |
| `if __name__ == "__main__":` calls everything and launches the dashboard | ⏳ only in `Song_draft` (Q1 only) | Sharan: one `main()` in the final notebook calling Q1, Q2, Q3, bonus, Q4 and `build_dashboard` |
| Kernel → Restart & Run All without errors | ✅ every draft has outputs and no error · ⏳ final notebook | Sharan: run it on the final notebook (expect a few minutes: Apriori, Prophet, OPTICS) |
| Dashboard: title, dataset name, 5 names; HTML proof | ⚠️ `outputs/JANAKIRAMAN_dashboard.html` has title, dataset and 5 names but only the **Data overview** tab | Sharan: re-export after adding the Q1–Q4 and bonus tabs |
| GitHub repo public, README complete | ⚠️ README **"Main findings" is empty**; visibility to check on GitHub | Sharan: paste the findings of section 3 below; check *Settings → General → Danger zone → Change visibility* |
| File names `JANAKIRAMAN_notebook.ipynb`, `JANAKIRAMAN_slides.pdf`, `JANAKIRAMAN_dashboard.html` | ⚠️ notebook and slides missing (`slides/` folder does not exist yet) | Sharan (notebook), ZHU Xinyu (slides) |

## 3. Project conclusion (final markdown cell of the notebook)

## Conclusion

- **Q1 – Who, where, when:** 1,186,831 crimes in 2021–2025. **Theft** is the most common type (22%), but only **13.3%** of all
  crimes lead to an arrest (5.8% for theft, 97% for narcotics). District 8 records the most crimes, and the busiest weekday–hour
  slot is Sunday 00:00–01:00.
- **Q2 – Patterns:** **weapons violations** are linked to arrests (62% arrest rate, lift 4.7) and **batteries at a residence or an
  apartment** are domestic in 84% of cases (lift 4.3): the type and place of a crime say a lot about its outcome.
- **Q3 – Time:** crime rose to a plateau in 2023–2024 and **fell by 9% in 2025**; every year peaks in **July–August** and is lowest in
  February. Prophet forecasts about **214,500 crimes in 2026 (−8.5%)**, with an error of 2–7% when tested on 2025.
- **Bonus – Weather:** warmer days have more crimes (**r = 0.55**), mostly crimes between people in public places (assault, battery);
  rain reduces crime only slightly (−3%).
- **Q4 – Space:** narcotics crimes are highly concentrated: **14 hotspots gather 42% of them in 2025**, 10 of them in the
  **West Side** (district 11 alone: 15.8%); OPTICS finds these hotspots, while K-means only splits the city into large zones.

**For a city decision-maker:** send more patrols and prevention teams **in summer (July–August) and on hot days**, focus drug-addiction and
social programmes on the **West Side hotspots**, and use the 2026 forecast to plan staff month by month, keeping in mind that
arrest-based indicators (narcotics, weapons) partly reflect where the police already work.

## 4. Slide #5 – Crime hotspots + conclusion (for ZHU Xinyu)

**Title:** Where are the hotspots? – Narcotics crimes in 2025

- **Visual:** OPTICS map (`fig_optics`, noise in grey) + small hotspot bar chart (`fig_summary`).
- **Bullets:**
  - OPTICS on the 7,333 narcotics crimes of 2025 → **14 hotspots = 42% of the crimes**
  - **West Side** dominates: 10 hotspots, district 11 alone = 15.8%; biggest single hotspot in **Englewood** (district 7)
  - K-means (k = 5) only divides the city into 5 zones → OPTICS is the right tool for hotspots
  - Caution: ~97% arrest rate → narcotics records also show **where police operations take place**
- **Conclusion line:** more patrols in summer and on hot days, prevention focused on West Side hotspots, staff planned with the 2026 forecast.

**Speaking notes (1 min):** "We wanted to know where crime concentrates. We took the 7,333 narcotics crimes of 2025 and used
OPTICS, which finds dense areas without fixing their number in advance. It found 14 hotspots that contain 42% of these crimes,
mostly in the West Side. K-means, by comparison, forces every crime into one of five big zones, so it cannot isolate hotspots.
One limit: almost every narcotics crime is recorded with an arrest, so these hotspots also show where the police are active."

## 5. Messages to send

- **Sharan:** Q4 draft ready (`drafts/FOTSING_draft.ipynb`), calls for `main()` in section 1 above; please add the top cell
  (5 names + GitHub link), the single `main()`, re-export the dashboard with all tabs, and fill README "Main findings" (section 3).
- **ZHU Xinyu:** please add *What / How calculated / How to read* to the A3 scatter plot and A4 bar charts, and make the
  function headers descriptive; slide #5 content is in section 4.
- **SONG Haoyu, Eliott:** nothing missing in your drafts on the checklist.
