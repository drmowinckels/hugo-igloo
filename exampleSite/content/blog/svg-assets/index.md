---
title: SVG assets
date: 2024-02-02
image: penguin.svg
image_alt: The Igloo penguin, as a vector
tags:
    - igloo
categories:
    - blog
---

An SVG is a `ResourceType` of `image` but supports none of Hugo's image
methods — no `.Width`, no `.Height`, no `.Resize`, no `.Fill`, no `.Process`.
Calling any of them fails the whole build, not just the page.

This post exists so that every path which touches a page image is exercised
with one: the lead image, the card thumbnail, the Open Graph tags and the
block image below.

![The Igloo penguin, drawn as a vector](penguin.svg)
