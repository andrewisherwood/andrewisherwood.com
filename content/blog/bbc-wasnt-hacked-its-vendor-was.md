---
title: "The BBC Wasn't Hacked. Its Vendor Was."
slug: bbc-wasnt-hacked-its-vendor-was
date: 2026-11-22
description: "The BBC, HSBC and IKEA served malware through a trusted A/B testing script. Here's what happened, and five things to check on your own site."
tags: [security, third-party-scripts]
---

On Monday 16 November, the websites of the BBC, HSBC, Zoom, IKEA, CNN and Freshfields started serving malware to their own visitors. None of them had been hacked. Their A/B testing tool had.

## What actually happened

An attacker found a flaw in the account signup flow of Optimizely Web Experimentation, a popular tool companies use to test different versions of their web pages. They used it to slip malicious JavaScript into customers' projects.

That code was then delivered to visitors from Optimizely's own servers, as part of the normal Optimizely snippet. To every browser it looked exactly like the trusted script it had loaded yesterday.

Security firm Report URI checked 1,611 Optimizely scripts and found the code in 188 of them, belonging to 178 organisations. The first injection appeared at 04:21 UTC. The last infected file was cleaned up at 23:11 UTC that night.

For most of a day, the code could:

- skim card numbers, expiry dates and CVV codes typed into forms
- swap cryptocurrency wallet addresses so payments went to the attacker
- grab cookies and take screenshots of what visitors saw
- try to break into visitors' iPhones and iPads

How many visitors actually lost data is still unclear.

## Why "they must have been insecure" is the wrong lesson

My first reaction was the same as most people's: how can sites this big be this sloppy? But that's not what happened.

These organisations have security teams, audits and budgets most of us can only dream of. Their servers weren't broken into. Their code wasn't changed. Optimizely says it wasn't even a stolen admin password.

What they had in common was one decision: they let a third party run code on their pages. When that third party was compromised, so were they. Their visitors' browsers did exactly what they were told.

That's the uncomfortable part. If it can happen to HSBC, it can happen to a ten-person firm in Wimbledon with a chat widget, a cookie banner and three tracking pixels nobody remembers adding.

## Every script is a key to your building

When you paste a snippet into your site, whether it's for analytics, live chat, reviews or A/B testing, you're not adding a feature. You're giving another company a key.

That script loads from their servers, every time someone visits. It can read anything on the page, including what people type into forms. It can change what visitors see. And it can be changed at any moment, from the vendor's side, without you deploying anything or even knowing.

Most of the time that's fine. The vendor is honest and competent. But your site's security is now only as good as theirs, and as good as every vendor's on the list.

In my old life as a chef, we checked every delivery at the back door. A good supplier didn't get to wander into the kitchen and season the food. Third-party scripts are suppliers who've been handed the run of the kitchen.

## "Static sites are safer": the honest version

I build static sites, and I'll happily tell you they're faster and safer than a typical WordPress install. But a static site wouldn't have stopped this. Put the same Optimizely snippet on a static page and it serves the same malware.

What protects you is fewer outside scripts, and knowing who can change the ones you keep. That's what the checklist below is for.

## Five things to check on your site this week

You don't need to be a developer to do most of this.

1. **List every outside script.** Analytics, chat, reviews, maps, ad pixels, cookie banners, testing tools. If you can't get a list, that's your first finding.
2. **Remove what nobody uses.** Old campaign pixels and trial tools that were never switched off are common. Every one you delete is one less key out there.
3. **Ask who can change each one.** For every tool with a dashboard, find out who has a login, whether two-factor sign-in is on, and whether anyone reviews changes.
4. **Keep scripts off sensitive pages.** Contact forms, client portals and checkout pages rarely need a chat widget or a testing tool.
5. **Add a Content Security Policy.** It's a browser rule that limits where your pages can load scripts from and send data to. It won't stop everything, but it can block a hijacked script from calling home.

## Want me to check for you?

I'm now offering a **third-party script audit**. I'll go through your site and give you a plain-English report of:

- every outside script it loads, who runs it and what it can see
- which ones you can safely remove
- which pages carry the most risk
- a Content Security Policy ready to switch on

Fixed price, written up front, as always. You deal with me. [Get in touch](/#contact) and I'll take a look.

## Sources

- [Optimizely Vulnerability Exploited to Serve Malware on Major Websites](https://www.securityweek.com/optimizely-vulnerability-exploited-to-serve-malware-on-major-websites/), SecurityWeek
- [Optimizely Flaw Exploited to Serve Malicious Code to Visitors of 178 Organizations](https://www.infosecurity-magazine.com/news/optimizely-hack-malware-178-orgs/), Infosecurity Magazine
- [Freshfields and Clifford Chance targeted in wave of cyberattacks](https://www.cityam.com/freshfields-and-clifford-chance-targeted-in-wave-of-cyberattacks-against-top-global-companies/), City AM
- [Learnings from the Optimizely incident](https://diginomica.com/hack-attack-learnings-optimizely-incident-brought-chaos-178-big-name-customers), diginomica
