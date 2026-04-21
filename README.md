# IndianFoodNearMe

> Programmatic-SEO directory of Indian restaurants in the US.

**Live:** [indianfoodnearme.co](https://indianfoodnearme.co) | **Coverage:** 9,900+ restaurants, 2,300+ cities, 43 states

## What it does

A searchable directory of Indian restaurants across the US, with auto-generated pages for every state, city, and cuisine tag. Visitors can filter by dietary preference (vegan, halal, vegetarian), by service type (takeout, dine-in, delivery), or browse top-rated picks by city. Growing ~35 new users per week via organic search.

## Features

- Auto-generated SEO pages for every state, city, and cuisine tag
- Data-backed "top picks" per city based on review quality, volume, and freshness
- Filter by dietary options (veg, vegan, halal) and service type
- Verified ratings and hours, refreshed weekly
- Server-rendered for fast first paint and SEO

## Data pipeline

Starting from ~10K raw Outscraper records, the pipeline:

- Deduplicates listings across sources
- Enriches each record with ratings, hours, dietary tags, and geolocation
- Normalizes city and state fields for clean URL slugs
- Publishes to a static-first architecture for instant page loads

## Stack

- Server-rendered directory architecture
- Python data pipeline for ingestion, dedup, and enrichment
- Programmatic SEO: state > city > tag URL tree
- Structured data for rich results in search

## Screenshots

### Homepage

Clear value prop up top: 9,900+ restaurants, 2,300+ cities, verified ratings. Popular tags act as entry points for search.

![Homepage](01-homepage.png)

### City page

Every city has a dedicated page with a data-backed top-picks list and full directory. Austin example shown with 113 restaurants.

![City page](02-city-page.png)

### Browse

Directory-wide browse page for states, cities, restaurants, and tags. Designed for both human discovery and search-engine crawl.

![Browse](03-browse.png)

## Why I built this

Searching for Indian food in a new US city is a mess of stale Google results, outdated Yelp pages, and menus that haven't been updated in years. I wanted a single clean directory that was fast, current, dietary-aware, and covered every US state. The programmatic-SEO approach lets one small site cover 2,300+ cities without a content team.

---

Built by [Harshdeep Singh](https://github.com/travellingdev). Part of a series of products at [chatspread.com](https://chatspread.com), [indianfoodnearme.co](https://indianfoodnearme.co), and [collabscene.com](https://collabscene.com).
