To enforce predictable and easily navigable content organization, a standard document hierarchy has been defined to state which tags can be used where.

* **Published by**: [Vexio Governance](https://vexio.quest/)
* **Written by**: [Tyler Ruff](https://tyler-ruff.com/)
* **Doctype**: HTML5 <!DOCTYPE HTML5>

## Head
- Meta
  - Charset
  - Viewport
  - MS Application Config
  - Theme Color
  - Application Name
  - Apple Mobile
  - Twitter
  - Facebook/OG
  - name, description, image
  - robots, googlebot
  - x-ua-compatible
- Link
  - prefetch, preconnect
  - Favicon
  - Manifest
  - License
  - Author (humans.txt)
- Title
- IE Shiv

## Body
- Section (#blz-app)
  - Div (.blz-app-base)
    - Header (#blz-header) (.header)
      - Nav (.header-nav-mobile)
      - Nav (.header-nav-desktop)
    - Main (#blz-content)
      - Article (#page-*[page-id]*)
- Section (#blz-js)