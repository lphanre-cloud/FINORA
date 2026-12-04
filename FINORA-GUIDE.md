# FINORA — Developer Guide

**Personal Software Development Handbook**

Project: FINORA  
Product: Financial Intelligence & Cash Management Platform  
Repository: FINORA  
Current branch: `feature/project-setup`

---

# 1. Project Overview

FINORA is a modern financial intelligence platform designed to provide visibility into financial accounts, cash positions, money movement and financial performance.

## Long-term vision

Evolve from personal cash management into a simplified treasury management platform.

## Planned modules

1. Overview — Total cash position and financial health.
2. Accounts — Checking, savings and reserve accounts.
3. Money Movement — Deposits, withdrawals and internal transfers.
4. Cash Flow — Historical and projected cash flows.
5. Analytics — Financial trends and insights.
6. Treasury — Liquidity and reconciliation tools.

---

# 2. Development Tools

| Tool | Purpose |
|---|---|
| GitHub | Hosts our online repository. |
| Git | Tracks changes and manages version history. |
| VS Code | Code editor used to build FINORA. |
| HTML | Defines webpage structure. |
| CSS | Controls webpage appearance. |
| JavaScript | Adds application functionality. |
| Kaggle | Provides datasets for analytics projects. |
| Python | Supports data analysis and forecasting. |
| SQL | Retrieves and analyzes structured data. |
| PostgreSQL | Stores structured application data. |

---

# 3. Git & GitHub Glossary

| Term | Definition |
|---|---|
| Repository (Repo) | A project folder containing code and documentation. |
| Git | A version control system. |
| GitHub | An online platform for hosting Git repositories. |
| Branch | An independent line of development. |
| Main | The primary, stable branch. |
| Clone | Download a repository onto your computer. |
| Commit | Save a snapshot of changes to Git history. |
| Push | Upload local commits to GitHub. |
| Pull | Download and integrate remote changes. |
| Fetch | Check for remote updates without integrating them. |
| Merge | Combine changes between branches. |
| Pull Request | Request to review and merge code. |
| Untracked | A file Git has not started tracking. |
| Working Directory | Your local project files. |

## Our Git workflow

1. Work in a feature branch.
2. Write and test code.
3. Save your files.
4. Review your changes.
5. Commit your changes.
6. Push to GitHub.
7. Create a Pull Request when ready.
8. Merge into main after review.

**Rule:** Avoid developing directly on `main`.

---

# 4. Project File Structure

```text
FINORA/
│
├── index.html
├── style.css
├── README.md
├── FINORA-GUIDE.md
│
├── script.js
│
└── data/
```

| File | Purpose |
|---|---|
| `index.html` | Main webpage structure. |
| `style.css` | Application styling. |
| `script.js` | Application functionality. |
| `README.md` | Public project introduction. |
| `FINORA-GUIDE.md` | Personal development handbook. |
| `data/` | Sample datasets and financial data. |

---

# 5. Lesson History

## Lesson 1 — GitHub & Repository Setup

**Objective:** Create an online repository and connect it to VS Code.

Completed:

- Created a public GitHub repository.
- Named the repository FINORA.
- Created the initial README.
- Cloned the repository onto Mac.
- Opened the project in VS Code.
- Trusted the workspace.
- Created the `feature/project-setup` branch.
- Published the branch to GitHub.

**Key takeaway:** Git tracks changes, GitHub hosts the repository, and VS Code is where we write our code.

## Lesson 2 — HTML Fundamentals

**Objective:** Create our first webpage.

Created: `index.html`

### HTML definitions

| Element | Meaning |
|---|---|
| HTML | HyperText Markup Language. |
| DOCTYPE | Declares the HTML document type. |
| `<html>` | Root element of the document. |
| `<head>` | Contains page metadata and settings. |
| `<meta>` | Provides document metadata. |
| `<title>` | Sets the browser tab title. |
| `<body>` | Contains visible webpage content. |
| `<h1>` | Main heading. |
| `<p>` | Paragraph. |
| Tags | Markup elements defining content and structure. |

**Key takeaway:** HTML defines the structure of a webpage. The browser interprets HTML and renders the result.

## Lesson 3 — CSS Fundamentals

**Objective:** Establish FINORA's visual identity.

Created: `style.css`

### CSS definitions

| Term | Meaning |
|---|---|
| CSS | Cascading Style Sheets. |
| Selector | Identifies which HTML elements to style. |
| Property | The characteristic being changed. |
| Value | The setting assigned to a property. |
| `:root` | Defines document-level CSS variables. |
| Variable | A reusable stored CSS value. |
| `var()` | Retrieves a CSS variable. |
| Margin | Space outside an element. |
| Padding | Space inside an element. |
| Background color | Sets an element's background. |

### Connecting HTML and CSS

We connected our stylesheet using:

```html
<link rel="stylesheet" href="style.css">
```

This is called an external stylesheet.

**Key takeaway:** HTML defines structure; CSS controls presentation.

---

# 6. FINORA Design System

Initial proposed color palette:

| Variable | Color |
|---|---|
| Primary background | `#0B1120` |
| Secondary background | `#121C2F` |
| Card background | `#182438` |
| Primary text | `#F1F5F9` |
| Muted text | `#94A3B8` |
| Accent green | `#36D6A0` |
| Borders | `#26364B` |

Design principles:

- Modern and technology-inspired.
- Dark-first interface.
- Sophisticated typography.
- Clear information hierarchy.
- Professional data visualization.
- Consistent spacing and components.

---

# 7. Financial Glossary

| Concept | Definition |
|---|---|
| Cash Position | Total cash available across relevant accounts at a point in time. |
| Cash Flow | Money entering and leaving accounts over a period. |
| Liquidity | Ability to access funds to meet financial obligations. |
| Reconciliation | Comparing financial records to identify differences. |
| Deposit | Money entering an account. |
| Withdrawal | Money leaving an account. |
| Internal Transfer | Movement of funds between accounts. |
| Forecasting | Estimating future financial positions. |
| Treasury Management | Managing an organization's cash and financial resources. |

---

# 8. Future Learning Roadmap

- [ ] HTML structure and semantic elements.
- [ ] CSS layout, Flexbox and Grid.
- [ ] JavaScript fundamentals.
- [ ] DOM manipulation and events.
- [ ] FINORA dashboard development.
- [ ] Financial calculations.
- [ ] Kaggle dataset exploration.
- [ ] Data cleaning and transformation.
- [ ] Account balance calculations.
- [ ] Internal money movement.
- [ ] Cash flow analytics.
- [ ] SQL and PostgreSQL.
- [ ] Financial forecasting.
- [ ] Reconciliation.
- [ ] Testing and deployment.

---

# 9. Development Principles

1. Understand the purpose of every tool before using it.
2. Explain technical terminology in plain English.
3. Build one feature at a time.
4. Test code before moving forward.
5. Use dummy or appropriately licensed datasets.
6. Document completed lessons.
7. Commit meaningful changes to GitHub.
8. Never upload passwords, API keys or personal financial information.

---

**Document status:** Living document  
**Project:** FINORA  
**Purpose:** Learning reference and software development documentation.

New lessons, definitions and technical decisions will be added as development progresses.

## Lesson 4 — CSS Grid and KPI Cards

### What we built
Created a four-card financial dashboard using CSS Grid.

### Key concepts

- CSS Grid: A CSS layout system for arranging elements in rows and columns.
- grid-template-columns: Defines the number and size of columns.
- repeat(): Repeats a specified column or row configuration.
- 1fr: Represents one fraction of available space.
- gap: Controls spacing between grid items.
- Hover effect: Changes an element's appearance when the user moves their cursor over it.

### FINORA implementation

We used:

grid-template-columns: repeat(2, 1fr);

This creates two equally sized columns.

### Why it matters

Financial dashboards use KPI cards to make important metrics
easy to scan and compare.

Our four initial KPIs are:

1. Total Balance
2. Monthly Income
3. Monthly Expenses
4. Net Cash Flow

### Next learning objective

Learn JavaScript and dynamic data rendering so dashboard
metrics can update automatically.