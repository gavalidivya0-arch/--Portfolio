# Personal Portfolio Website

![HTML5](https://img.shields.io/badge/HTML5-Semantic_Markup-800020?style=for-the-badge&logo=html5&logoColor=FCF8F5)
![CSS3](https://img.shields.io/badge/CSS3-Modern_Styling-281B21?style=for-the-badge&logo=css3&logoColor=FCF8F5)
![Responsive](https://img.shields.io/badge/Responsive-Mobile_to_Desktop-E9CDD5?style=for-the-badge&labelColor=281B21)
![SkillMe Internship](https://img.shields.io/badge/SkillMe-Week_1_Assignment-800020?style=for-the-badge)

A personal developer portfolio website built for **Week 1 – Your First Portfolio Page with HTML & CSS** as part of the **SkillMe Web Development Internship**. Designed with an editorial **Burgundy & Ivory** luxury glassmorphism aesthetic, it presents my academic background, technical skills, and featured web projects using pure semantic HTML5 and CSS3.

---

## Project Overview

This portfolio serves as a clean, recruiter-ready single-page web application introducing **Divya Gavali**, an Aspiring Software Engineer and second-year Computer Science Engineering student at NxtWave Institute of Advanced Technologies, Pune, India.

The Week 1 milestone focuses on building a strong, framework-free foundation using semantic HTML5 structure, CSS custom properties (`:root`), Flexbox and Grid layouts, responsive breakpoints, accessible navigation, and pure CSS visual polish without JavaScript.

---

## ✨ Key Features

- **Floating Glassmorphism Navigation Bar**: Sticky centered header with a custom `DG` monogram emblem, animated hover underlines, internal smooth-scrolling anchor links, and a `Let's Connect` CTA button.
- **Two-Column Editorial Hero Section**: Features an introductory greeting, display headline, italic subtitle, action buttons (`View My Work` and `Contact Me`), social links, and an arch-shaped portrait frame (`images/profile.jpg`) accented with CSS orbital lines, star detail, and a floating `Pune, India` glass badge.
- **About Me & Academic Profile**: Narrative introduction paired with a structured `<dl>` Academic Profile card detailing degree, institute, location, and expected graduation year (`2029`).
- **Categorized Technical Skills**: Four balanced glassmorphism cards covering **Programming Languages** (`Python`, `C++`), **Frontend Development** (`HTML5`, `CSS3`, `JavaScript`), **Tools** (`Git`, `GitHub`, `VS Code`), and **Currently Exploring** (`Artificial Intelligence`, `Machine Learning`, `Data Structures and Algorithms`, `REST APIs`) without arbitrary percentage bars.
- **Featured Projects Showcase**: Three equal-height project cards arranged in a horizontal Flexbox layout on desktop with custom CSS-only preview artwork and live demo links:
  1. **GlobeGuide** — Country exploration platform ([Live Demo](https://gavalidivya0-arch.github.io/GlobeGuide/))
  2. **Pokedex** — Interactive Pokédex API web application ([Live Demo](https://gavalidivya0-arch.github.io/Pokedex/))
  3. **Currency Converter** — Currency conversion tool using exchange rate data ([Live Demo](https://gavalidivya0-arch.github.io/Currency-Converter/))
- **Contact & Footer**: Direct collaboration section featuring Email (`mailto:`), GitHub, LinkedIn, and Location (`Pune, India`) cards, followed by a clean footer with `DG` branding and a `Back to Top` button.
- **Accessibility & Motion**: Includes a keyboard skip-to-content link, descriptive `alt` and `aria-label` attributes, visible `:focus-visible` outlines, smooth CSS scrolling (`scroll-behavior: smooth`), and `@media (prefers-reduced-motion: reduce)` support.
- **Multi-Device Responsiveness**: Tailored breakpoints for Large Desktop (`1440px+`), Laptop (`1024px–1439px`), Tablet (`768px–1023px`), Mobile (`375px–767px`), and Small Mobile (`320px–374px`).

---

## 🛠 Technologies Used

- **HTML5**: Semantic document structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<dl>`) and SEO metadata.
- **CSS3**: Custom properties (`:root`), Flexbox, CSS Grid, `clamp()` fluid typography, `backdrop-filter` glassmorphism, pseudo-element artwork, and `@keyframes` animations.
- **Typography**: `Space Grotesk` (headings), `Montserrat` (body), and `Playfair Display` italic (editorial accents) via Google Fonts.

---

## 🎨 Burgundy & Ivory Design Theme

| Token | Hex Value | Usage |
| :--- | :--- | :--- |
| **Background Ivory** | `#FCF8F5` | Primary page canvas and translucent glass surfaces |
| **Primary Burgundy** | `#800020` | Brand accents, CTAs, headings, underlines, and monogram |
| **Dark Text** | `#281B21` | High-contrast editorial body and heading typography |
| **Soft Blush** | `#E9CDD5` | Ambient radial lighting, subtle card gradients, and tags |

---

## 📁 Folder Structure

```text
SkillMe-Portfolio/
├── images/
│   └── profile.jpg      # Hero section arch-framed profile photograph
├── index.html           # Complete semantic HTML5 portfolio structure
├── style.css            # Pure CSS3 theme, layout, animations & responsive rules
└── README.md            # Project documentation
```

---

## 🚀 How to Run Locally

Because this is a static HTML & CSS website with no external build tools or `package.json`, you can preview it directly in your browser.

1. **Open the project directory**
   ```bash
   cd SkillMe-Portfolio
   ```

2. **Start a local preview server** (recommended)
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

   *Alternatively, open `index.html` directly with VS Code's **Live Server** extension or run `open index.html` (macOS).*

---

## 📚 Learning Outcomes

- Structuring a clean, maintainable webpage using semantic HTML5 elements and logical heading hierarchy (`h1` → `h2` → `h3`).
- Designing a cohesive design system using CSS variables (`:root`) for colors, typography, spacing, and shadows.
- Building responsive multi-column and single-column layouts with **Flexbox**, **CSS Grid**, and fluid `clamp()` scaling without CSS frameworks.
- Implementing modern **glassmorphism** effects (`backdrop-filter`, translucent borders, layered shadows) while maintaining readable text contrast.
- Crafting accessible navigation with sticky header scroll offsets (`scroll-padding-top`), focus rings, and reduced-motion media queries.

---

## 🔮 Future Improvements (Upcoming Internship Weeks)

- Add a JavaScript-powered responsive hamburger menu for mobile navigation.
- Implement an interactive contact form with client-side validation.
- Add real project preview screenshots to `images/` and link the source GitHub repository URLs for each project.
- Add subtle scroll-reveal interactions and deploy the portfolio live on GitHub Pages.

---

## 👩‍💻 Author

**Divya Gavali**  
Aspiring Software Engineer · B.Tech in Computer Science Engineering (Class of 2029)  
NxtWave Institute of Advanced Technologies · Pune, Maharashtra, India  

- **Email**: [gavalidivya0@gmail.com](mailto:gavalidivya0@gmail.com)
- **GitHub**: [github.com/gavalidivya0-arch](https://github.com/gavalidivya0-arch)
- **LinkedIn**: [linkedin.com/in/divya-gavali-b30106341](https://www.linkedin.com/in/divya-gavali-b30106341/)

---

## 🙏 Acknowledgement

Special thanks to **SkillMe** for the structured Web Development Internship curriculum and mentorship behind **Week 1 – Your First Portfolio Page with HTML & CSS**, which guided this project from semantic foundation to refined visual design.
