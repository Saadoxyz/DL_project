# CS-455 Deep Learning | Assignment 3 — Venue and Manuscript Format Analysis

**Group Members:** Muhammad Saad Khan (232423), Tania Khawar (232378)  
**Section:** BSCS-VII-B (Shift-II) | **Department of Computer Science, Air University, Islamabad**  
**Instructor:** Mr. Qadeer Yasin  
**Manuscript Title:** *Controlled Feature Ablation of Skeletal Dynamics and Spatial Proximity for Manufacturing Action Segmentation Using Multi-Stage Temporal Convolutional Networks*  
**Code & Results Repository:** https://github.com/Saadoxyz/DL_project  

---

## (a) Venue Analysis (5 Marks)

| Criterion | Details |
| :--- | :--- |
| **Selected Venue** | *Engineering Applications of Artificial Intelligence* (EAAI) |
| **Publisher / Affiliation** | Elsevier Ltd. (IFAC-affiliated international journal) |
| **ISSN** | `0952-1976` (Print) / `1873-6769` (Online) |
| **Official Journal URL** | https://www.sciencedirect.com/journal/engineering-applications-of-artificial-intelligence |
| **Official Guide for Authors** | https://www.sciencedirect.com/journal/engineering-applications-of-artificial-intelligence/publish/guide-for-authors |
| **Submission Portal** | Elsevier Editorial Manager — https://www.editorialmanager.com/eaai/ |
| **Submission & Publication Cost** | Free to submit; **$0 APC** under the Subscription publishing model (Gold Open Access is optional) |
| **Indexing Status** | Indexed in **Science Citation Index Expanded (SCIE, Clarivate Web of Science)** and **Scopus (Elsevier)** *(see attached official Web of Science Master Journal List / Scopus Sources verification screenshot)* |

### Scope Alignment and Justification
*Engineering Applications of Artificial Intelligence* publishes original research demonstrating real-world engineering applications of artificial intelligence, including industrial computer vision, human–robot collaboration, smart manufacturing, and reproducible benchmarking on public datasets. Our study conducts a controlled multi-seed ablation and reproduction of Cross-Subject MS-TCN++ on the HA4M industrial Epicyclic Gear Train assembly dataset. Because the reproduced reference paper (Romeo et al., 2025, *Engineering Applications of Artificial Intelligence*, vol. 148, 110320, DOI: `10.1016/j.engappai.2025.110320`) was itself published in EAAI, this venue provides direct topical, methodological, and audience alignment.

---

## (b) Manuscript Format Analysis (5 Marks)

In accordance with Elsevier's *Engineering Applications of Artificial Intelligence* Guide for Authors, the manuscript (`HA4M_Manuscript_EAAI.tex`) uses the official Elsevier `elsarticle` LaTeX class and satisfies all mandatory anti-desk-rejection conditions:

1. **Mandatory Single-Column Submission Layout:**
   - EAAI's Guide for Authors explicitly mandates **single-column formatting** for submitted manuscripts (failure to use single-column layout is listed as a desk-rejection condition; Elsevier converts accepted papers to two-column `5p` only during post-acceptance typesetting).
   - Accordingly, the manuscript is compiled with `\documentclass[preprint,11pt,authoryear]{elsarticle}` and `\usepackage[margin=0.85in]{geometry}`, producing a clean single-column PDF without overflowing tables or sparse float pages.
2. **No Undefined Acronyms in Title or Abstract:**
   - Per EAAI guidelines, the title spells out *Multi-Stage Temporal Convolutional Networks* with zero undefined acronyms, and every abbreviation in the Abstract (*MS-TCN++*, *HA4M*, *UpSkel*, *F1@0.80*) is defined on first use.
3. **Explicit AI Contribution vs. Engineering Application Statement:**
   - Per EAAI guidelines, the Abstract explicitly separates the **artificial intelligence contribution** (controlled 100-epoch ablation of normalization, temporal derivatives, spatial proximity, per-stage temporal self-attention, and validation-selected smoothing) from the **engineering application** (lightweight, privacy-preserving skeletal action monitoring for industrial human–robot collaboration).
   - The methodology uses Temporal Convolutional Networks rather than metaphor-based metaheuristics.
4. **Front Matter, Highlights & Section Structure:**
   - Includes title, author names, Air University Islamabad affiliations, corresponding author details, single-paragraph Abstract, and 6 Keywords (`\sep`-separated).
   - **Highlights** (5 bullets, each $\le 79$ characters including spaces, within Elsevier's 3–5 bullet / 85-character cap) are prepared in `Highlights_EAAI.txt` for the Editorial Manager Highlights submission field.
   - Body follows standard IMRAD structure: *1. Introduction* → *2. Related Work* (with a 13-study comparative table) → *3. Materials and Methods* → *4. Results* → *5. Discussion* (including limitations and safety/privacy/ethics) → *6. Conclusions*.
5. **Citations & Mandatory Elsevier Backmatter Declarations:**
   - Uses author-year citations (`elsarticle-harv.bst`) and verified DOIs (`references.bib`), followed by **CRediT Authorship Contribution Statement**, **Declaration of Competing Interest**, **Declaration of Generative AI and AI-Assisted Technologies in the Writing Process**, **Data Availability**, and **Acknowledgments**.
