<div align="center">

# Archi Cam AI

**From building plans and IFC models to quantity takeoffs, cost estimates and draft documents for construction in Cameroon.**

*Entrepreneurial prototype · civil engineering × applied AI · prepared for the Google Africa Applied AI Lab application*

![Code](https://img.shields.io/badge/source_code-private-6B7280?style=for-the-badge)
[![Sister project](https://img.shields.io/badge/Public_sister_project-ArchiCam_Studio-0F766E?style=for-the-badge&logo=github)](https://github.com/gervais-afk/plan-to-3d-house)

![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![IfcOpenShell](https://img.shields.io/badge/IfcOpenShell-BIM_%2F_IFC-FF6D00?style=flat-square)
![Shapely](https://img.shields.io/badge/Shapely-geometry-4B8BBE?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-3D_viewer-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-knowledge_graph-008CC1?style=flat-square&logo=neo4j&logoColor=white)

</div>

> **This is a showcase repository.** The source code is private (entrepreneurial project). This page shows the problem, the approach and real screenshots. A code walkthrough is available on request.

<p align="center">
  <img src="screenshots/archi-home.webp" alt="Archi Cam AI home screen" width="100%">
  <br><sub>Real home screen of the application, run locally on 6 December 2026.</sub>
</p>

---

## The problem

In Cameroon, preparing a quantity takeoff and a cost estimate still means reading plans by hand, measuring every wall and slab, then copying quantities into a spreadsheet of unit prices. It is slow, and one wrong measurement travels all the way into the final quote.

As a civil engineer, I wanted a tool that does the repetitive measuring and leaves the professional judgement to people.

## The approach

| Step | What the prototype does |
|---|---|
| **1. Read the building** | Imports native **IFC** models (IfcOpenShell) and 2D plans; rebuilds room polygons from drawings with geometric snapping (Shapely) |
| **2. Measure** | Extracts quantities from the geometry and properties actually present in the model |
| **3. Estimate** | Applies configurable unit prices and calculation rules to produce a cost estimate |
| **4. Document** | Drafts working documents: Excel spreadsheet exports, PDF and DXF outputs, and specification sections |
| **5. Visualise** | Shows IFC models in the browser (Three.js) and produces illustrative renders |

<p align="center">
  <img src="screenshots/archi-building.webp" alt="Conceptual building illustration" width="49%">
  <img src="screenshots/archi-site.webp" alt="Archi Cam AI website capture" width="49%">
  <br><sub>Left: conceptual illustration, not a completed site. Right: capture of the project website.</sub>
</p>

## Architecture

```mermaid
flowchart LR
    P[2D plan · IFC model] --> G[Geometry & IFC engine<br/>Python · IfcOpenShell · Shapely]
    G --> Q[Quantities]
    Q --> E[Estimate engine<br/>unit prices · rules]
    K[(Knowledge graph<br/>Neo4j, optional)] --> E
    E --> D[Draft documents<br/>XLSX · PDF · DXF]
    G --> V[Web app · Next.js<br/>3D viewer · renders]
    D --> H{Professional review}
```

## Engineering

- **Next.js 15** web app with a **Python** processing side (FastAPI, IfcOpenShell, Shapely, ezdxf, ReportLab, OpenCV)
- Deterministic calculations kept apart from AI text generation
- **About 200 automated tests** across the TypeScript and Python code

## Honest scope

- Quantities, estimates and documents are **drafts that need professional review**; they are not certified engineering deliverables.
- A 2D plan does not become a complete BIM model.
- No live official price feed is claimed.
- This code has had less review than my K1-MathInfo and Dataset Automator projects.

The public sister project **[ArchiCam Studio](https://github.com/gervais-afk/plan-to-3d-house)** continues this work in the open: it reads architects' CAD PDFs and turns them into a 3D walkthrough, a cost estimate in FCFA and client documents.

## Author

**KOA Marie Gervais Nelly**, founder: domain workflow design, geometric modelling and estimation tools. Civil engineer turned AI engineer (Master's in Applied AI, University of Ngaoundéré, in progress).

[Portfolio](https://portfolio-gervais.vercel.app/?lang=en) · [LinkedIn](https://www.linkedin.com/in/marie-gervais-koa) · [GitHub](https://github.com/gervais-afk)

<details>
<summary><b>🇫🇷 En français</b></summary>

<br>

**Archi Cam AI** relie mon parcours en génie civil à l'IA pour faciliter les métrés, l'estimation et la préparation des documents de chiffrage.

- Lecture de maquettes IFC et de plans 2D, extraction des quantités, application de prix unitaires et de règles de calcul.
- Production de brouillons : tableur, PDF, DXF et sections de descriptif.
- Prototype : tous les résultats doivent être vérifiés par un professionnel. Code privé ; le projet public associé est [ArchiCam Studio](https://github.com/gervais-afk/plan-to-3d-house).

</details>
