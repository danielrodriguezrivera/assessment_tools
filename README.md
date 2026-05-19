# Financial Data Warehouse & BI Assessment Portal

A bilingual (English / Spanish) interactive web portal designed for Data Architects, Consultants, and Data Engineers to conduct Technical Discovery and Scoping for Financial Data Warehouse implementations.

This tool streamlines the requirement gathering process by providing a structured, interactive questionnaire covering everything from data volumetry and ETL complexity to data governance and security.

## Features

* **Bilingual Support:** Contains dedicated technical discovery forms in both English and Spanish.
* **No Backend Required:** 100% client-side logic built with Vanilla JavaScript. Highly secure as no sensitive financial discovery data is sent to external servers.
* **URL Parameter Pre-filling:** Pre-populate destination email addresses automatically using `?email1=...&email2=...` query strings.
* **Auto-Save:** Answers are automatically saved to the browser's `localStorage`, preventing data loss if the tab is accidentally closed.
* **Export to CSV:** Easily download the gathered requirements into a structured `.csv` file to share with stakeholders or attach to architectural documents.
* **Email Integration:** Generate a plain-text summary and send it directly via the user's default email client.
* **Progress Tracking:** Visual progress bar to track the completion of the discovery process.
* **Responsive Design:** Modern UI that works flawlessly on desktops, tablets, and mobile devices.

## Repository Structure

The repository consists of three main HTML files:

| File | Description |
| :--- | :--- |
| `index.html` | The main landing page. A dark-themed portal that allows the user to select their preferred language for the assessment. |
| `assessment_en.html` | The technical discovery questionnaire in **English**. |
| `assessment_es.html` | The technical discovery questionnaire in **Spanish**. |

## The 6 Pillars of Discovery

The questionnaires are divided into 6 critical areas for scoping a Financial DWH:
1. **Volumetry & Storage:** Historical data size, growth rate, and cloud/on-premise targeting.
2. **Sources & Ingestion:** Identifying ERPs, CRMs, APIs, and batch/streaming needs.
3. **ETL/ELT Complexity:** Business logic, multi-currency handling, and master data management.
4. **Data Modeling:** Granularity, Fact/Dimension tables, and Slowly Changing Dimensions (SCD).
5. **Consumption & BI:** Concurrent users, SLA expectations, and BI tool integration (Power BI, Tableau, Excel).
6. **Security & Governance:** Row-Level Security (RLS), PII masking, and Disaster Recovery (DRP).

## Advanced Feature: Pre-filling Emails via URL

You can automatically pre-fill the "Destination Email 1" (`email1`) and "Destination Email 2" (`email2`) fields by passing them as query parameters in the web URL. This is highly useful when sharing custom links with clients, managers, or external consultants so they don't have to type the recipient addresses manually.

### Query Syntax Examples:
* **Pre-fill only the primary recipient:**
  `https://yourusername.github.io/your-repo-name/assessment_es.html?email1=director@company.com`
* **Pre-fill both recipients (separate parameters using an ampersand `&`):**
  `https://yourusername.github.io/your-repo-name/assessment_en.html?email1=director@company.com&email2=consultant@agency.com`

## How to Deploy (GitHub Pages)

Since this project requires no backend or database, it is perfectly suited for **GitHub Pages**.

1. **Fork or Clone** this repository to your own GitHub account.
2. Ensure the three files (`index.html`, `assessment_en.html`, `assessment_es.html`) are in the **root** folder of the repository.
3. Go to your repository's **Settings** tab.
4. On the left sidebar, click on **Pages**.
5. Under the **Build and deployment** section, select `Deploy from a branch`.
6. Set the branch to `main` (or `master`) and the folder to `/ (root)`, then click **Save**.
7. Wait a couple of minutes, and GitHub will provide you with a live URL (e.g., `https://yourusername.github.io/your-repo-name/`) where your portal is now hosted!

## Tech Stack

* **HTML5:** Semantic structure.
* **CSS3:** Custom styling, CSS Variables, Flexbox, CSS Grid (No external frameworks like Bootstrap or Tailwind required).
* **JavaScript (ES6):** DOM manipulation, `URLSearchParams` API, `localStorage` API, Blob API for CSV generation.

## License

This project is licensed under the MIT License - see the LICENSE file for details. Feel free to modify the questions, styles, or logic to fit your specific consulting or organizational needs.