# Documentation Conventions

## Folder Structure
- `/endpoints/` — OS documentation
- `/networking/` — network plans + diagrams
- `/virtualization/` — VM layout + diagrams
- `/architecture/` — high-level overview
- `/upgrade-roadmap/` — future plans
- `/documentation/` — OneNote + meta docs

## Naming Rules
- Use lowercase with hyphens
- OS files follow pattern:
  - windows7.md
  - windows8.1.md
  - windows10-iot-ltsc-2021.md
  - windows11-iot-ltsc-2024-ssd.md
  - debian-trixie.md

## Changelog Rules
- All changes recorded in `/CHANGELOG.md`
- Use date headings
- Bullet points for clarity

## Diagram Rules
- Use Mermaid for diagrams
- Place diagrams in:
  - `/networking/mermaid-network-diagram.md`
  - `/virtualization/mermaid-virtualization-diagram.md`
  - `/architecture/overview.md` (inline)

## Documentation Style
- Use Markdown
- Use headings consistently
- Keep sensitive data out of GitHub
- Store private details in OneNote

