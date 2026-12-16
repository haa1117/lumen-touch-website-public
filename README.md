<div align="center">

<img src="assets/branding/app-icon.webp" alt="Lumen Touch Website icon" width="110" />

# Lumen Touch Website

**The product website we created for Lumen Touch, with an on-page effect preview, legal pages and a contact form.**

**Web**<br/>
React · TypeScript · Supabase

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Web](https://img.shields.io/badge/Web-4A5568)

<img src="assets/screenshots/lumen-touch-website-hero.webp" width="400" alt="Website landing section with a phone preview" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/lumen-touch-website-mobile.webp" width="230" alt="Website landing page at phone width" />
<br/><sub>The public website on desktop and mobile.</sub>

</div>

---

## Links

- Website: [lumentouch.app](https://lumentouch.app)

## Project at a Glance

| | |
|---|---|
| **What it is** | Product website for an Android app, created by us |
| **Platform** | Web, responsive |
| **Pages** | Landing, privacy, terms |

## Project Showcase

The images are captures of the public website.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/lumen-touch-website-hero.webp" width="420" alt="Website landing section with a phone preview"/><br/><sub><b>Landing</b><br/>Desktop</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-website-features.webp" width="420" alt="Website section describing unlock types"/><br/><sub><b>Features</b><br/>Ways to unlock</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/lumen-touch-website-mobile.webp" width="200" alt="Website landing page at phone width"/><br/><sub><b>Mobile</b><br/>Responsive layout</sub></td>
  </tr>
</table>

## Key Features

- **Effect preview.** Try an effect on an on-page phone.
- **Languages.** Translated content.
- **Legal pages.** Privacy, terms and app-ads.txt.
- **Contact form.** With a simple spam check.

## Engineering Highlights

### Showing an effect in the browser
- **Problem:** an unlock effect is hard to explain with text.
- **Approach:** the page includes a phone frame that plays the effect.
- **Outcome:** visitors see the product before installing.

### One code base for app and site
- **Problem:** app and website share brand, copy and effects.
- **Approach:** both are built from the same React project.
- **Outcome:** changes to effects and translations carry across.

### A form that resists spam
- **Problem:** open contact forms attract bots.
- **Approach:** a small sum puzzle and server-side handling sit in front of submissions.
- **Outcome:** less noise without third-party captchas.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Lumen Touch Website system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Pages"]
        N0_0["Landing"]
        N0_1["Privacy"]
        N0_2["Terms"]
        N0_3["Contact"]
    end
    subgraph L1["Server"]
        N1_0["Form and report API"]
    end
    subgraph L2["Data"]
        N2_0["Supabase"]
    end
    L0 --> L1
    L1 --> L2
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Front end | React 19, TypeScript, TanStack Start, Tailwind CSS |
| Data | Supabase |
| Email | React Email |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio case study. No source code is included. See [RIGHTS.md](RIGHTS.md) for usage terms.
