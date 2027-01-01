# Dot Bookstore: Website Overhaul Proposal

Author: Saif Ashraf · Group [Group number] · 1 January 2027

## 1. Today's Site

The current website is a static landing page built using HTML and CSS and hosted on GitHub Pages. Although it performs well on mobile devices, it does not provide a searchable catalogue or a working lead capture system. The Lighthouse audit also identified a render-blocking stylesheet, a missing favicon and a missing meta description.

## 2. Lighthouse Audit

Mobile audit conducted on 1 January 2027.

| Category       | Score | Top Finding                         | Proposed Fix                                        |
| -------------- | ----: | ----------------------------------- | --------------------------------------------------- |
| Performance    |   100 | Render-blocking style.css           | Optimize critical CSS                               |
| Accessibility  |   100 | No automated accessibility failures | Maintain accessible HTML and perform manual testing |
| Best Practices |    96 | Missing favicon returns 404         | Add and reference a favicon                         |
| SEO            |    90 | Missing meta description            | Add a descriptive meta tag in index.html            |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Maintain a mobile Performance score of at least 95.
- Improve the SEO score to 100.
- Achieve a Best Practices score of 100 without missing-resource errors.

## 4. Proposed Site

- **About page:** A static page containing general information about the bookstore.
- **Book catalogue:** A dynamic page connected to an API and database for searching books and checking stock availability.
- **Notify me form:** A full-stack feature that securely submits customer information through an HTTPS POST request and stores it in a database.

## 5. Tools

- HTML and CSS for structure and responsive design.
- JavaScript for search and interactive features.
- Node.js and Express for the backend API.
- PostgreSQL for storing books and customer leads.
- GitHub Pages for hosting the static frontend.
- A separate backend hosting service for the API.
- Git, GitHub, Postman and Lighthouse for collaboration and testing.

## 6. Development Plan

### Phase 1: Frontend

Improve the existing layout, mobile responsiveness, SEO and accessibility.

### Phase 2: Catalogue

Build the database and API, then connect the searchable book catalogue to the frontend.

### Phase 3: Lead Capture and Testing

Implement the Notify Me form, validate submissions, test the API using Postman and perform a final Lighthouse audit.

## 7. How We Work

Each developer creates a separate Git branch for their assigned feature. Changes are committed and pushed to GitHub, where pull requests allow team members to review the work and suggest improvements. The project lead merges approved changes into the main branch.

## 8. Risks

- **Customer data exposure:** Use HTTPS, server-side validation and restricted access to customer records.
- **Performance degradation:** Optimize images and JavaScript, and run Lighthouse audits before releasing new features.

## Part A Answers

### Question 1: Static vs Full-Stack Websites

A static website is suitable for the About page because its content does not change frequently and does not require a database. The book catalogue should use a full-stack architecture because customers need to search books and receive accurate stock information. The Notify Me form also requires a backend to receive, validate and store customer information securely. Combining both approaches keeps simple pages lightweight while supporting more advanced business features.

### Question 2: Problems with the Old Website

The first major problem is slow mobile performance, with an LCP of 7.8 seconds caused partly by a 2.4 MB hero image, which affects customers with slow internet connections; I would compress the image and use WebP. The second problem is poor accessibility, because low-contrast text and missing alternative text make the website difficult for visually impaired users, so I would improve contrast and add descriptive alt attributes. The third problem is the use of HTTP instead of HTTPS, which puts visitors' personal information at risk. I would enforce HTTPS to encrypt communication between the browser and the server.

### Question 3: Development and Collaboration Plan

First, the team should improve the frontend to create a responsive and accessible foundation. Second, developers should build the catalogue API and database so customers can search for books and view stock availability. Third, the team should implement the Notify Me workflow and test the complete website before publishing it. Developers should use separate Git branches and reviewed pull requests to prevent conflicting changes and protect the main branch.
