---
# Documentation: https://docs.hugoblox.com/managing-content/

title: "SESAM at SERLConference 2027"
subtitle: ""
summary: ""
authors: []
tags: []
categories: []
date: 2026-12-11T09:00:28+01:00
lastmod: 2026-12-11T09:00:28+01:00
featured: false
draft: false

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []
---

What if the GUI tests a team already runs could also help it spot security problems? SESAM brought that question to the second day of SERL Conference 2026, held at Ericsson in Kista, Stockholm, on 19–20 November. Organised by Blekinge Institute of Technology (BTH), the conference drew more than 140 participants from 68 organisations.
In particular, the second day focused on *Trustworthy AI*. Bernhards Blumbergs (CERT.LV) opened with a keynote on active cyber defence for critical infrastructure. Sathwik Amburi (Siemens) shared industry lessons on building secure software with AI, Felix Jedrzejewski (BTH) demonstrated AI-supported threat modelling, and Ericsson presented work on visualising attack paths to move security assessment earlier in development. The full conference programme can be found [here](https://rethought.se/conference/serl-conference-2026/).

## From GUI interactions to security checks

In *SecurityScout: Shift-left security for GUI testers*, Oleksii Novikov and Davide Fucci (BTH) showed how routine graphical user interface (GUI) tests can provide a starting point for security testing.
SecurityScout builds on Synteda’s Scout testing tool. It uses the web requests generated as testers navigate an application to guide security checks along those same user journeys.
The talk used SQL injection to illustrate the approach. A tester might reach a form only after navigating several screens. By drawing on the requests generated during that journey, SecurityScout can help bring the form into the scope of security testing while the team is already checking how the application works.

For SESAM, the aim is to make earlier security testing accessible to the people who already test the application.
That means fitting the checks into their existing workflow and giving testers enough context to understand a finding and decide what to do next.
[More about SESAM’s work with Synteda](https://synteda.com/research-and-development/sesam/).
