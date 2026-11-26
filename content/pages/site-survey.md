---
title: "About my website survey"
slug: site-survey
description: "What my website survey tool does when it visits your homepage, and how to stop it."
---

<!-- Approved wording, 25 Nov 2026. The source of truth is docs/site-survey.md in the outreach-assistant repo, whose tests check these promises against the survey tool's code. Change both together.
     Andy, 26 Nov 2026: go live without the ICO number (fee paid, number pending). Replace the ICO sentence with the number when it arrives. -->

*Last updated: 26 November 2026*

I'm Andy Isherwood, a web developer based in Wimbledon, South West London. I build fast, secure websites for local businesses.

If you've found this page in your server logs, it's because my survey tool visited your homepage. This page explains what it does and how to stop it.

## What it does

My tool visits the public homepages of businesses in Surrey, London and the South East. It sees what any visitor's browser would see. From that visit it notes a few things about how the site is built:

- the software the site says it runs on, such as WordPress, and its version
- whether the site works well on phones and uses a secure (https) connection
- the copyright year and how recently the site seems to have been updated
- contact details the business publishes on its own site

It may also read your robots.txt, your sitemap, one news feed linked from your homepage, and up to two pages linked from your homepage: one contact page and one legal page. It uses those two pages to confirm which company the site belongs to.

## What it doesn't do

- It doesn't try to log in, guess passwords or test for weaknesses.
- It doesn't look for hidden pages, admin areas or files you haven't linked to.
- It doesn't fill in forms or submit anything.
- It follows your robots.txt and makes no more than one request per second to your site, with only a handful of requests per visit.
- It identifies itself honestly as AndyIsherwoodSiteSurvey/1.0 (+https://andrewisherwood.com/site-survey).

## Why

I use the results to find businesses whose websites might benefit from an update. I may email a business I think I could genuinely help, but only limited companies, and only at an email address they publish on their own website. Every email says who I am and lets you opt out with one reply.

I don't sell or share this information with anyone.

## Your information

Most of what I record is technical information about websites. Where it includes contact details, such as a business email address, I rely on legitimate interests to process it. I keep contact details for no more than 12 months unless we end up working together. My privacy notice has the full details, including your rights and how to complain to the ICO.

<!-- TODO(andy): replace the ICO sentence below with the registration number when it arrives. -->
I've paid the data protection fee to the Information Commissioner's Office (ICO). My registration number will appear here when the ICO issues it.

## How to opt out

Either of these works, and both are permanent:

- Email [survey@andrewisherwood.com](mailto:survey@andrewisherwood.com) and I'll add your business and website to my do-not-contact list. My tool won't visit your site again and I won't email you.
- Add this to your robots.txt and my tool will stop visiting:

```
User-agent: AndyIsherwoodSiteSurvey
Disallow: /
```
