# Modern Software Engineer Resume Template

[![Compiler: pdfLaTeX](https://img.shields.io/badge/Compiler-pdfLaTeX-blue.svg)](https://www.latex-project.org/)
[![Platform: Overleaf](https://img.shields.io/badge/Platform-Overleaf-brightgreen.svg)](https://www.overleaf.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modular, ATS-compliant LaTeX resume template engineered for Software Engineers, Backend Developers, and Distributed Systems practitioners.

[View Sample PDF Output](main.pdf)

---

## Features

- **Strictly Modular Layout:** Each section is isolated in a standalone file inside `sections/` for clean version control.
- **ATS Compliance:** Built with standard text encoding, clean vertical margins, and semantic structural hierarchy to ensure accurate parsing by automated Applicant Tracking Systems.
- **Automated Circular Avatar:** Profile images placed in `assets/` are automatically cropped into a circle via TikZ without external photo editing.
- **Calibrated Single-Page Spacing:** Vertical margins and item separation are tuned to present an extensive technical profile on a single A4 page.
- **Typography:** Configured with Lato sans-serif typography paired with high-contrast neutral and slate palettes.

---

## Compilation Methods

Choose one of the following methods to build your resume:

### Option 1: Online via Overleaf (Zero Setup)

Recommended if you do not have a local LaTeX environment installed.

1. Download this repository as a ZIP archive: click **Code** > **Download ZIP**.
2. Navigate to [Overleaf](https://www.overleaf.com/) and log in.
3. Select **New Project** > **Upload Project**.
4. Drag and drop the downloaded `.zip` file.
5. Click **Recompile** to generate the PDF.

The template uses the standard `pdfLaTeX` engine, which is Overleaf's default setting. No compiler reconfiguration is necessary.

### Option 2: Local Compilation (CLI / VS Code)

Recommended for local development, scripting, or automated CI/CD pipelines.

#### Prerequisites
Ensure a TeX distribution is installed on your operating system:
- **Linux:** `texlive-latex-extra`, `texlive-fonts-extra`, `texlive-science`
- **macOS:** MacTeX
- **Windows:** MiKTeX or TeX Live

#### Command Line Interface
Execute `pdflatex` twice from the project root directory to ensure all hyperlinks and TikZ coordinates resolve correctly:

```bash
pdflatex main.tex
pdflatex main.tex
```

#### Visual Studio Code
Install the **LaTeX Workshop** extension. The template compiles automatically on save using the default pdfLaTeX recipe.

---

## Project Structure

```text
.
├── assets/
│   └── photo.png           # Profile photo (automatically cropped)
├── sections/
│   ├── header.tex          # Contact information, titles, and links
│   ├── summary.tex         # Professional summary
│   ├── experience.tex      # Employment history and impact metrics
│   ├── projects.tex        # Software projects and technical stack
│   ├── education.tex       # Academic background and coursework
│   ├── skills.tex          # Categorized technical skill matrix
│   └── languages.tex       # Language proficiencies
├── main.tex                # Root document assembling all sections
├── preamble.tex            # Package imports, geometry, and custom macros
├── main.pdf                # Compiled sample output
├── LICENSE                 # MIT license declaration
└── README.md               # Documentation
```

---

## Customization Guide

### Profile Photo Configuration
- Replace `assets/photo.png` (or `.jpg`) with your image. Square dimensions (e.g., 400x400 px) provide optimal results.
- To disable the profile photo for job applications where photographs are omitted or not required:
  1. Open `sections/header.tex`.
  2. Comment out or delete the first `minipage` containing the `tikzpicture`.
  3. Change the width of the second `minipage` from `0.83\textwidth` to `1.0\textwidth`.

### Color Scheme
Custom colors are defined in `preamble.tex`:

```latex
\definecolor{primary}{RGB}{33, 37, 41}      % Base body text
\definecolor{secondary}{RGB}{75, 85, 99}    % Subtitles and metadata
\definecolor{accent}{RGB}{37, 99, 235}      % Hyperlinks and dividers
```

### Section Management
Sections can be reordered or temporarily hidden directly in `main.tex`:

```latex
\begin{document}
    \input{sections/header}
    \input{sections/summary}
    \input{sections/experience}
    %\input{sections/projects}   % Disabled
    \input{sections/education}
    \input{sections/skills}
    \input{sections/languages}
\end{document}
```

---

## License

This project is distributed under the MIT License. Refer to the [LICENSE](LICENSE) file for terms of use.