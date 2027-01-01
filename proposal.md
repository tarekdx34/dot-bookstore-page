# Dot Bookstore: Website Overhaul Proposal

Author: Tarek Mohamed Salah · Group 1 · 1 January 2027

## 1. Today's site

Dot Bookstore's old website is a set of pages edited by hand, and it is slow on phones. The [current live page](https://tarekdx34.github.io/dot-bookstore-page/) is a small static start: three featured books, an About section and a contact email. It is fast because it is small and has no photos, but my audit still found three problems:

- **No meta description** in `index.html`, so search engines have no summary of the shop to show.
- **Render-blocking CSS:** the browser must download `css/style.css` before it can show anything, which costs about 140 ms on a slow phone connection.
- **Short cache time:** `css/style.css` is kept for only 10 minutes, so returning visitors download it again.

Lighthouse does not measure the biggest gaps: stock is typed by hand, customers cannot search, and the only way to ask about an out-of-stock book is to send an email.

## 2. Lighthouse audit

Live page, Mobile, Lighthouse 13.9.0 run through PageSpeed Insights on 1 January 2027.

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | `css/style.css` blocks rendering (about 140 ms) and is cached for only 10 minutes | Put the most important styles inside the page, and set a longer cache time on the new host |
| Accessibility | 100 | No automatic errors, but 10 checks must be done by hand | Test the page with a keyboard and a screen reader |
| Best Practices | 100 | No Content Security Policy (not scored) | Add a policy before the site has forms and a login |
| SEO | 90 | `index.html` has no meta description | Add `<meta name="description" content="...">` to the `<head>` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

1. **Fast on phones:** keep Performance at 90+ and Largest Contentful Paint under 2.5 s on Mobile, even when the catalogue has real cover photos.
2. **Easy to find and use:** raise SEO from 90 to 100, and keep Accessibility at 95+ on every page.
3. **No lost requests:** every valid "Notify me" request is saved and visible to the sales team within one minute.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| Home and About | Static | The text rarely changes and is the same for everyone |
| Catalogue with search | Full-stack | Stock changes often and customers need to search it |
| "Notify me" form | Full-stack | Names and emails must be sent to a server and saved |
| Sales page for leads | Full-stack | Private data, so staff must sign in |

## 5. Tools

- **Front end:** HTML, CSS and JavaScript, designed for phones first.
- **API:** Node.js with Express, for books and leads.
- **Database:** PostgreSQL, for books, stock and leads.
- **Hosting:** GitHub Pages for the static pages. It cannot run server code, so the API and database need a separate host.
- **Quality:** Lighthouse for audits and Postman for testing the API.

## 6. Plan

- **Phase 1 - Solid static pages:** fix the audit findings and ship the Home and About pages over HTTPS.
- **Phase 2 - Catalogue:** ship the books database, the API and the search page.
- **Phase 3 - Notify me:** ship the form, the saved leads and the private sales page.

## 7. How we work

- `main` is always the working version of the site, and nobody pushes to it directly.
- Each task gets its own short branch, such as `feature/catalogue-search`.
- Each branch becomes a small pull request with a Lighthouse score or a screenshot.
- Another developer reviews it, and the author merges it after approval.

## 8. Risks

- **Stock data goes out of date again.** Give staff one simple page to update stock, and show a "last updated" date on each book.
- **Customer emails are exposed.** Use HTTPS, put the leads behind a staff login, and collect only the name, email and book.

## Part A answers

### 1. Static site or full-stack web app?

The About page should be static, because its text rarely changes and every visitor sees the same content, so HTML and CSS on GitHub Pages is fast, free and simple. The catalogue should be full-stack, because stock changes often and customers need to search it, which needs a database and an API. The "Notify me" form also needs full-stack, because a static page can show a form but cannot save the name and email by itself. The best choice is therefore a mix: static pages where the content is fixed, and an API with a database where data changes or must be saved.

### 2. The three most important problems

The first problem is speed: a 2.4 MB hero photo pushes Largest Contentful Paint to 7.8 s, which hurts customers on phones and slow connections, so I would resize it, convert it to WebP and serve a smaller version to phones. The second is accessibility: light grey text is hard to read for people with low vision, and covers without alt text mean nothing to people who use a screen reader, so I would darken the text to a contrast of at least 4.5:1 and describe each cover. The third is that the page loads over `http://`, which puts every visitor at risk because others on the network can read or change what is sent, so I would turn on HTTPS and redirect all old links to it. The missing meta description matters too, but it is a quick fix and harms nobody's safety or access.

### 3. What to build first, second and third

First, the team would fix and ship the static pages, because this is quick, helps every visitor and gives the other features a place to live. Second, they would build the catalogue with its database and API, because customers need accurate stock before anything else is useful. Third, they would add the "Notify me" form, because each request must point to a real book in the catalogue. Each developer works on a separate branch from an up-to-date `main` and opens a small pull request, so unfinished work never breaks the live site. A teammate reviews it before it is merged, and Git shows any conflicting changes so they can be solved without losing anyone's work.
