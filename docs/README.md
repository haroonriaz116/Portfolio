# Portfolio

https://haroonriaz116.github.io/Portfolio/

Haroon Riaz's personal portfolio is made with HTML/CSS. It has a neon, retro-futuristic theme with animated 3D elements and a glitch-effect title. The layout is responsive, so it adjusts from desktop to mobile screens. It also includes a scrolling skills ticker and a typing animation in the opening section.

## What it does

The site opens on a home page with a glitch-effect title, a typing animation in the opening section, and a rotating 3D cube with orbiting rings. A scrolling skills ticker runs below the opening section. Every page shares the same sticky navigation bar, so moving between the home page and the four work term pages is a single click, and the resume is linked from the home page as a PDF.

The layout is responsive, so it adjusts from desktop to mobile screens. Cards, buttons, and work term links react on hover, and the background uses an animated perspective grid floor. Work terms 2 to 4 are placeholder pages that follow the same structure as work term 1, ready to be filled in once each term is complete.

## Project structure

```
docs/
├── index.html              # home page
├── work-term-1.html        # work term 1 page
├── work-term-2.html        # work term 2 page
├── work-term-3.html        # work term 3 page
├── work-term-4.html        # work term 4 page
├── style.css               # shared stylesheet for every page
├── Haroon_Riaz_Resume.pdf  # resume linked from the home page
├── images/
│   ├── work-term-1/
│   │   ├── image1.jpg
│   │   ├── image2.jpg
│   │   ├── image3.jpg
│   │   ├── image4.jpg
│   │   ├── image5.jpg
│   │   ├── image6.jpg
│   │   ├── image7.jpg
│   │   └── image8.jpg
│   ├── work-term-2/
│   ├── work-term-3/
│   └── work-term-4/
└── README.md
```

## Getting started

### Prerequisites

* A web browser
* An internet connection, so the Google Fonts load

### Installation

```
git clone https://github.com/haroonriaz116/Portfolio.git
cd Portfolio
```

### Running it

There is no build step. Open `index.html` in your browser to view the site, then use the navigation bar to move between pages.

## Design notes

The design uses a dark background with neon cyan, magenta, violet, and yellow accents, scanline and vignette overlays, and corner-bracket borders on cards and windows. Chakra Petch carries the body text and Orbitron carries the headings. The 3D cube, orbiting rings, glitch-effect title, typing animation, and scrolling ticker are all built with CSS animations, and they switch off for visitors who have reduced motion enabled in their system settings. The shared stylesheet means a change to a color or font variable at the top of `style.css` updates every page at once.

## Contact

Haroon Riaz — haroonriaz116@gmail.com
