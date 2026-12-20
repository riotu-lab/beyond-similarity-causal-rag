# Beyond Similarity

**A Systematic Review of Causal and Counterfactual RAG for Robust and Safe Large Language Models**

Wadii Boulila, Nihed Jamaoui, Marouene Chaieb, Yacine Yaddaden

*Manuscript under review at Computer Science Review*

This repository hosts the companion website of the survey. The site presents the
main concepts of the paper in an interactive form:

- a summary of the main findings by research question;
- the two-axis taxonomy (intervention point × causal objective) of the 51 included studies;
- a searchable, filterable table of all reviewed studies (Tables 7, 8 and 12);
- the study-level causal basis (formal intervention, graph-encoded causal structure,
  counterfactual perturbation, invariance, context studies);
- the review methodology (PRISMA selection, data sources, inclusion and exclusion criteria);
- the critical synthesis of method families and the comparison tables;
- the evaluation analysis, the reproducibility audit and the proposed CARES framework;
- the research landscape, the design matrix for practitioners and the research agenda.

## Abstract

Retrieval-Augmented Generation (RAG) mitigates hallucinations, outdated knowledge, and limited source attribution in Large Language Models (LLMs) by grounding generation in external knowledge. However, conventional RAG relies on similarity-based retrieval, which captures statistical associations rather than causal relationships and exposes systems to unreliable evidence, distribution shifts, and limited explainability in high-stakes applications. This survey examines how causal and counterfactual reasoning is incorporated into RAG and assesses these approaches through the lens of Pearl's Ladder of Causation. Following the PRISMA guidelines, we systematically analyze 51 studies and make four main contributions: (i) a taxonomy organized by the intervention point in the RAG pipeline and the causal objective; (ii) a critical synthesis of method families, with each study classified according to its causal basis and evidence maturity; (iii) an analysis of evaluation protocols, benchmarks, and reproducibility, together with the Causal RAG Evaluation Suite (CARES), a proposed evaluation framework; and (iv) a research agenda. The reviewed approaches employ causal graphs, counterfactual perturbations, and causal effect estimation. However, direct evaluations of whether RAG systems respond correctly to controlled changes in retrieved evidence remain limited. Code availability and the reporting of statistical uncertainty vary across studies, limiting independent verification of the reported findings. The available evidence suggests that causally grounded knowledge augmentation can improve robustness, explainability, and safety in the settings studied. These findings inform the design and evaluation of trustworthy RAG systems.

## Research questions

- **RQ1:** At which stages of the RAG pipeline can causal and counterfactual reasoning be integrated?
- **RQ2:** What key challenges in RAG systems, such as spurious retrieval, hallucination, distribution shift, and lack of explainability, can causal approaches address?
- **RQ3:** Which causal formalisms and counterfactual strategies are currently employed in RAG-based systems?
- **RQ4:** How are these approaches evaluated in terms of robustness, faithfulness, and safety?
- **RQ5:** What are the remaining technical challenges and open research directions for causal and counterfactual RAG systems?

## Repository structure

| Path | Description |
|---|---|
| `docs/index.html` | The website (single page) |
| `docs/assets/css/style.css` | Styles, light and dark themes |
| `docs/assets/js/data.js` | Study data, taxonomy grid and site links |
| `docs/assets/js/app.js` | Interactive components |
| `docs/assets/figures/` | Figures 3 and 6 of the survey (SVG) |
| `docs/assets/fonts/` | Newsreader and IBM Plex Sans (SIL Open Font License) |
| `CITATION.cff` | Citation metadata |

The site is static: no build step and no external dependencies.

## Publishing with GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/docs`.
4. The site is served at `https://<user>.github.io/<repository>/`.

## Status and links

The editorial status shown in the header and the links to the article, the preprint and the repository are set at the top of `docs/assets/js/data.js`:

```js
const SITE = {
  status: 'Manuscript under review at Computer Science Review',
  paperUrl: '',        // DOI or publisher page of the article, once available
  preprintUrl: '',     // optional preprint
  repoUrl: ''          // GitHub repository of this site
};
```

A button or link is shown only when its URL is filled in. When the article is published, update
`status`, `paperUrl`, the BibTeX entry in `docs/index.html` and `CITATION.cff`.

## Local preview

```bash
cd docs
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Citation

```bibtex
@unpublished{boulila_beyond_similarity,
  title  = {Beyond Similarity: A Systematic Review of Causal and Counterfactual {RAG} for Robust and Safe Large Language Models},
  author = {Boulila, Wadii and Jamaoui, Nihed and Chaieb, Marouene and Yaddaden, Yacine},
  note   = {Manuscript under review at Computer Science Review}
}
```

## Acknowledgment

The authors would like to thank Prince Sultan University for their support. The authors also
extend their gratitude to the reviewers of this work for their valuable feedback and insightful
suggestions.
