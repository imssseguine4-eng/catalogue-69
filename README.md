# The Catalogue Savvy Blog

This repository contains the static HTML and CSS files for The Catalogue Savvy blog, a companion to the main `cataloguethisweek.com` website. The site is designed to be lightweight, fast, SEO-friendly, and fully responsive, built entirely without JavaScript.

## Project Overview

The blog's purpose is to inspire and empower shoppers to find joy and value in their weekly grocery routine. It supports the main `cataloguethisweek.com` platform by driving organic traffic and providing motivational, actionable tips for shoppers across the globe.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** French
*   **Theme:** Nature Inspired (Using a calming palette of earthy greens, beiges, and soft grays)
*   **Font:** Merriweather (A classic, readable serif font from Google Fonts)
*   **Tone of Voice:** Inspirational & Motivational

This results in an elegant, calming, and uplifting feel that encourages readers to see grocery shopping as an opportunity for creativity and smart savings.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the nature-inspired theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid to adapt seamlessly to all screen sizes.
*   **Dependencies:** The only external resource is the "Merriweather" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                      # Homepage - Lists recent articles
├── offers.html                     # Offers landing page by country
├── about.html                      # About Us page
├── contact.html                    # Contact page
├── styles.css                      # All CSS styles for the website
├── article-costco-ca.html          # Article for Costco (Canada)
├── article-kaufland-de.html        # Article for Kaufland (Germany)
├── article-sainsburys-uk.html      # Article for Sainsbury's (UK)
├── article-shoprite-us.html        # Article for Shoprite (US)
├── article-shoprite-za.html        # Article for Shoprite (South Africa)
├── article-woolworths-au.html      # Article for Woolworths (Australia)
└── README.md                       # This documentation file
```

### How to Add a New Article

Adding new content is straightforward. Follow these steps:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-supermarket.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-ca.html`) and paste it into your new file. This ensures the structure, header, footer, and styling are consistent.
3.  **Update Head Content:** In the `<head>` section of the new file, update the `<title>` and `<meta>` description/keywords tags in French to reflect the new article's topic for SEO purposes.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category in the `.article-meta` section.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word article in French. Use `<h2>`, `<h3>`, `<p>`, and `<ul>` tags to structure your content.
6.  **Update Sidebars:** Update the "Related Articles" list in your new article's sidebar. It is also best practice to add a link to your new article in the sidebars of the *other* existing articles to improve internal linking.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Latest Articles" section. Update the link, title, and excerpt to point to your new article file.
