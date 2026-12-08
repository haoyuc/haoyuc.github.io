---
layout: about
title: Haoyu Chen — Homepage
lean_head: true
---

<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>Haoyu Chen — Homepage</title>
	<meta name="description"
		content="Haoyu Chen is a researcher at Tongyi Lab, Alibaba, working on video generation for the WAN team. Ph.D. from HKUST (Guangzhou), with research in low-level vision, multi-modal models, and generative models.">

	<link href="../assets/images/favicon-light.svg" rel="icon" media="(prefers-color-scheme: light)">
	<link href="../assets/images/favicon-dark.svg" rel="icon" media="(prefers-color-scheme: dark)">

	<meta property="og:type" content="website">
	<meta property="og:title" content="Haoyu Chen — Homepage">
	<meta property="og:description"
		content="Researcher at Tongyi Lab, Alibaba (WAN video generation). Ph.D. from HKUST (Guangzhou).">

	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
	<link
		href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=Geist+Mono:wght@400;500&display=swap"
		rel="stylesheet">

	<style>
/* =========================================================================
   Design tokens
   ========================================================================= */
:root {
	--color-bg: #ffffff;
	--color-ink: #000000;
	--color-ink-soft: #4f4f4f;
	--color-muted: #767676;
	--color-line: #e7e7e7;
	--color-line-soft: rgba(231, 231, 231, 0.4);

	--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
	--font-mono: 'Geist Mono', ui-monospace, 'SF Mono', Menlo, monospace;

	--page-pad: 24px;
	--col-gap: 24px;
	--max-width: 1440px;
}

/* =========================================================================
   Reset
   ========================================================================= */
*,
*::before,
*::after {
	box-sizing: border-box;
}

* {
	margin: 0;
	padding: 0;
}

html {
	-webkit-font-smoothing: antialiased;
	text-rendering: optimizeLegibility;
	scroll-behavior: smooth;
}

body {
	background: var(--color-bg);
	color: var(--color-ink);
	font-family: var(--font-sans);
	font-size: 16px;
	line-height: 1.4;
	letter-spacing: -0.02em;
}

img,
video {
	display: block;
	max-width: 100%;
}

a {
	color: inherit;
	text-decoration: none;
}

ul {
	list-style: none;
}

button {
	font: inherit;
	color: inherit;
	background: none;
	border: none;
	cursor: pointer;
}

/* Custom action cursor (thin arrow icon): JS-enabled on desktop fine pointers.
   Hidden in normal areas — the system cursor is untouched there. The icon only
   appears while hovering an interactive target, with a subtle press shrink. */
.interaction-cursor {
	position: fixed;
	left: 0;
	top: 0;
	z-index: 200;
	width: 0;
	height: 0;
	opacity: 0;
	pointer-events: none;
	color: var(--color-ink);
	transition: opacity 0.18s ease;
	will-change: opacity;
}

.interaction-cursor-pos {
	position: absolute;
	left: 0;
	top: 0;
	/* hotspot of the arrow tip (7,7 in a 24px box) anchored to the pointer */
	transform: translate3d(var(--cursor-x, 0), var(--cursor-y, 0), 0) translate(-7px, -7px);
	will-change: transform;
}

.interaction-cursor svg {
	display: block;
	width: 24px;
	height: 24px;
	filter: drop-shadow(0 1px 2px rgba(0, 0, 0, 0.18));
	transform-origin: 7px 7px;
}

html.has-interaction-cursor a,
html.has-interaction-cursor button,
html.has-interaction-cursor [role="button"],
html.has-interaction-cursor [data-copy-value] {
	cursor: none;
}

html.is-hovering-action .interaction-cursor {
	opacity: 1;
}

html.is-pressing-action .interaction-cursor svg {
	transform: scale(0.82);
	transition: transform 0.12s var(--ease-out-expo);
}

/* Drag-selecting text: drop the custom icon immediately and restore the
   system cursor so the I-beam / selection gesture isn't fighting the arrow. */
html.is-selecting-text .interaction-cursor {
	opacity: 0;
	transition: none;
}

html.has-interaction-cursor.is-selecting-text a,
html.has-interaction-cursor.is-selecting-text button,
html.has-interaction-cursor.is-selecting-text [role="button"],
html.has-interaction-cursor.is-selecting-text [data-copy-value] {
	cursor: auto;
}

/* Neutralise the AP theme's global .nav / footer rules that this page inherits
   through the base layout. The layout footer only carries the analytics pixel,
   so it stays in the DOM (the pixel still loads) but is visually removed. */
.site-header .nav {
	overflow: visible;
	box-shadow: none;
}

body > footer {
	position: absolute;
	width: 1px;
	height: 1px;
	padding: 0;
	overflow: hidden;
	clip-path: inset(50%);
	white-space: nowrap;
}

/* =========================================================================
   Layout primitives
   ========================================================================= */
.site-header,
.site-main,
.site-footer {
	width: 100%;
	max-width: var(--max-width);
	margin-inline: auto;
	padding-inline: var(--page-pad);
}

/* Three equal columns: aside takes col 1, body spans cols 2-3 */
.section {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	gap: var(--col-gap);
	padding-block: 40px;
}

.section-aside {
	grid-column: 1 / 2;
}

.section-body {
	grid-column: 2 / 4;
}

/* =========================================================================
   Section header (aside) typography
   ========================================================================= */
.section-title {
	font-size: 32px;
	font-weight: 400;
	line-height: 1.2;
	letter-spacing: -0.02em;
}

.section-title .count {
	font-family: var(--font-mono);
	font-size: 14px;
	font-weight: 400;
	letter-spacing: 0;
	color: var(--color-muted);
	vertical-align: baseline;
	margin-left: 8px;
}

.section-desc {
	margin-top: 16px;
	max-width: 260px;
	font-size: 16px;
	line-height: 1.4;
	color: var(--color-muted);
}

.about-links {
	display: flex;
	flex-direction: column;
	counter-reset: about-link;
	width: min(100%, 260px);
	margin-top: 20px;
	font-size: 14px;
	line-height: 1.4;
	border-top: 1px solid var(--color-line);
}

.about-links a {
	position: relative;
	display: grid;
	grid-template-columns: 34px 1fr auto;
	align-items: center;
	gap: 10px;
	padding: 12px 0;
	color: var(--color-ink);
	border-bottom: 1px solid var(--color-line);
	transition: color 0.2s ease, padding-left 0.2s ease;
}

.about-links a::before {
	counter-increment: about-link;
	content: "0" counter(about-link);
	font-family: var(--font-mono);
	font-size: 11px;
	letter-spacing: 0;
	color: var(--color-muted);
}

.about-links a::after {
	content: "↗";
	font-family: var(--font-mono);
	font-size: 12px;
	color: var(--color-muted);
	transition: color 0.2s ease, transform 0.2s ease;
}

.about-links a[data-copy-value]::after {
	content: "Copy";
	padding: 3px 7px;
	border: 1px solid transparent;
	border-radius: 999px;
	font-size: 10px;
	letter-spacing: 0.03em;
	text-transform: uppercase;
	transition:
		color 0.22s ease,
		border-color 0.22s ease,
		background 0.22s ease,
		transform 0.22s ease;
}

.copy-content {
	min-width: 0;
	white-space: nowrap;
}

.copy-value {
	display: inline-block;
	max-width: 0;
	overflow: hidden;
	vertical-align: bottom;
	color: var(--color-muted);
	opacity: 0;
	transform: translateX(-4px);
	transition:
		max-width 0.72s var(--ease-out-expo),
		opacity 0.42s ease,
		transform 0.62s var(--ease-out-expo);
}

.about-links a:hover {
	color: var(--color-muted);
	padding-left: 6px;
}

.about-links a:hover::after {
	color: var(--color-ink);
	transform: translate(2px, -2px);
}

.about-links a[data-copy-value]:hover::after {
	transform: translateX(2px);
}

.about-links a[data-copy-value].is-copied {
	color: var(--color-ink);
	padding-left: 6px;
}

.about-links a[data-copy-value].is-previewing .copy-value,
.about-links a[data-copy-value].is-copied .copy-value {
	max-width: 92px;
	opacity: 1;
	transform: translateX(0);
}

.about-links a[data-copy-value].is-copied .copy-value {
	color: var(--color-ink-soft);
}

.about-links a[data-copy-value].is-copied::after {
	content: "Copied";
	color: var(--color-ink);
	border-color: var(--color-line);
	background: rgba(0, 0, 0, 0.035);
	transform: none;
}

/* =========================================================================
   Header / Nav
   ========================================================================= */
.site-header {
	display: flex;
	align-items: flex-start;
	justify-content: flex-end;
	padding-top: 24px;
	padding-bottom: 24px;
}

.nav {
	display: flex;
	gap: 24px;
	align-items: baseline;
}

.nav-link {
	position: relative;
	font-family: var(--font-mono);
	font-size: 13px;
	font-weight: 400;
	text-transform: uppercase;
	letter-spacing: 0;
}

.nav-link::after {
	content: "";
	position: absolute;
	left: 0;
	bottom: -4px;
	width: 100%;
	height: 1px;
	background: currentColor;
	transform: scaleX(0);
	transform-origin: left;
	transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
}

.nav-link:hover::after {
	transform: scaleX(1);
}

.nav-count {
	color: var(--color-muted);
	margin-left: 2px;
}

/* =========================================================================
   Hero
   ========================================================================= */
.hero {
	padding-top: 52px;
	padding-bottom: 24px;
}

.hero-avatar {
	margin-top: 0;
	width: 184px;
	height: 184px;
	border-radius: 50%;
	overflow: hidden;
}

.hero-avatar img {
	width: 100%;
	height: 100%;
	object-fit: cover;
}

.hero-title {
	margin-top: 24px;
	font-size: 56px;
	font-weight: 400;
	line-height: 1.2;
	letter-spacing: -0.03em;
}

/* =========================================================================
   In Their Words
   ========================================================================= */
.testimonial-author {
	margin-bottom: 28px;
	font-size: 14px;
	color: var(--color-muted);
}

.testimonial-quote p {
	font-size: 18px;
	line-height: 1.5;
	color: var(--color-ink);
	letter-spacing: -0.02em;
}

.testimonial-quote p + p {
	margin-top: 14px;
}

/* =========================================================================
   Expertise
   ========================================================================= */
.expertise-grid {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: var(--col-gap);
}

.news-grid {
	grid-template-columns: 1fr;
	gap: 36px;
}

/* 1:2 split keeps the image roughly as tall as the copy block, so the date can
   sit on the image's top edge and the talk note on its bottom edge. */
.news-card {
	display: grid;
	grid-template-columns: minmax(0, 1fr) minmax(0, 2fr);
	gap: 20px var(--col-gap);
	align-items: stretch;
}

.news-card-copy {
	min-width: 0;
	display: flex;
	flex-direction: column;
	align-items: flex-start;
}

.news-card .news-date {
	margin-top: 0;
}

.news-card .expertise-name {
	font-size: 20px;
	line-height: 1.2;
	letter-spacing: -0.03em;
}

.news-card .expertise-text {
	margin-top: 12px;
	max-width: 480px;
	font-size: 15px;
	line-height: 1.5;
}

/* Talk note is pinned to the image's bottom edge, set off by a hairline. */
.news-card .news-talk {
	width: 100%;
	max-width: none;
	margin-top: auto;
	padding-top: 14px;
	border-top: 1px solid var(--color-line);
	font-size: 14px;
	line-height: 1.45;
}

.news-card .expertise-text + .news-talk {
	margin-top: auto;
}

.news-card .news-talk-link,
.nowrap {
	white-space: nowrap;
}

.news-card-copy:has(.news-talk) > .expertise-text:not(.news-talk) {
	margin-bottom: 24px;
}

.expertise-media {
	width: 100%;
	aspect-ratio: 16 / 10;
	background: var(--color-line-soft);
	overflow: hidden;
	display: flex;
	align-items: center;
	justify-content: center;
}

.expertise-media img {
	width: 100%;
	height: 100%;
	object-fit: cover;
	transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.expertise-card:hover .expertise-media img {
	transform: scale(1.03);
}

.expertise-name {
	margin-top: 20px;
	font-size: 18px;
	font-weight: 400;
}

.expertise-text {
	margin-top: 12px;
	font-size: 14px;
	line-height: 1.4;
	color: var(--color-muted);
	max-width: 320px;
}

.expertise-text + .expertise-text {
	margin-top: 8px;
}

.expertise-text a:not(.news-talk-link) {
	color: inherit;
	text-decoration: underline;
	text-underline-offset: 2px;
}

.expertise-text a:hover {
	color: var(--color-ink);
}

.news-talk-label {
	display: block;
	margin-bottom: 6px;
	font-family: var(--font-mono);
	font-size: 11px;
	font-weight: 400;
	line-height: 1.2;
	letter-spacing: 0.06em;
	text-transform: uppercase;
	color: var(--color-muted);
}

.news-talk-link,
.expertise-text a.news-talk-link,
.news-detail-body a.news-talk-link {
	color: var(--color-ink);
	text-decoration: none;
	background-image: linear-gradient(currentColor, currentColor);
	background-repeat: no-repeat;
	background-position: 0 100%;
	background-size: 100% 1px;
	transition: background-size 0.45s var(--ease-out-expo), color 0.24s ease;
}

.news-talk-link:hover,
.news-talk-link:focus-visible {
	background-size: 0% 1px;
	background-position: 100% 100%;
}

.news-talk-yt {
	display: inline-block;
	width: 14px;
	height: 14px;
	margin-right: 6px;
	vertical-align: -2px;
	transition: transform 0.24s ease;
}

.news-talk-link:hover .news-talk-yt {
	transform: scale(1.1);
}

.section--news .expertise-media {
	aspect-ratio: 16 / 9;
}

.news-date {
	margin-top: 18px;
	font-family: var(--font-mono);
	font-size: 12px;
	line-height: 1.2;
	letter-spacing: 0;
	color: var(--color-muted);
}

.news-date + .expertise-name {
	margin-top: 14px;
}

/* =========================================================================
   Experience
   ========================================================================= */
/* Four tracks on the same rhythm as News: tracks 1–2 sit under the news image,
   tracks 3–4 under the news copy. */
.experience-grid {
	display: grid;
	grid-template-columns: repeat(4, minmax(0, 1fr));
	gap: 32px var(--col-gap);
}

.experience-card {
	position: relative;
	min-width: 0;
	display: grid;
	justify-items: start;
	text-align: left;
	padding-top: 18px;
	border-top: 1px solid var(--color-line);
}

.experience-logo {
	width: 28px;
	height: 28px;
	margin-bottom: 28px;
	border-radius: 7px;
	transition: transform 0.58s var(--ease-out-expo), opacity 0.42s ease;
}

.experience-name {
	font-size: 18px;
	font-weight: 400;
	line-height: 1.15;
	letter-spacing: -0.025em;
}

.experience-role {
	margin-top: 6px;
	font-size: 14px;
	line-height: 1.25;
	color: var(--color-muted);
}

.experience-year {
	position: absolute;
	top: 26px;
	right: 0;
	font-family: var(--font-mono);
	font-size: 12px;
	line-height: 1;
	letter-spacing: 0;
	color: var(--color-muted);
}

html.js .experience-card[data-reveal] {
	transform: translate3d(0, 24px, 0);
}

html.js .experience-card[data-reveal].is-revealed {
	transform: translate3d(0, 0, 0);
}

html.js .experience-card[data-reveal] .experience-logo,
html.js .experience-card[data-reveal] .experience-name,
html.js .experience-card[data-reveal] .experience-role,
html.js .experience-card[data-reveal] .experience-year {
	opacity: 0;
	transform: translate3d(0, 10px, 0);
}

html.js .experience-card[data-reveal] .experience-logo {
	transform: translate3d(0, 10px, 0) scale(0.9);
}

html.js .experience-card[data-reveal].is-revealed .experience-logo,
html.js .experience-card[data-reveal].is-revealed .experience-name,
html.js .experience-card[data-reveal].is-revealed .experience-role,
html.js .experience-card[data-reveal].is-revealed .experience-year {
	opacity: 1;
	transform: translate3d(0, 0, 0) scale(1);
	transition: opacity 0.48s ease, transform 0.62s var(--ease-out-expo);
}

html.js .experience-card[data-reveal].is-revealed .experience-logo {
	transition-delay: calc(var(--reveal-delay, 0s) + 0.04s);
}

html.js .experience-card[data-reveal].is-revealed .experience-name {
	transition-delay: calc(var(--reveal-delay, 0s) + 0.1s);
}

html.js .experience-card[data-reveal].is-revealed .experience-role {
	transition-delay: calc(var(--reveal-delay, 0s) + 0.15s);
}

html.js .experience-card[data-reveal].is-revealed .experience-year {
	transition-delay: calc(var(--reveal-delay, 0s) + 0.19s);
}

/* =========================================================================
   List (Awards / Journal)
   ========================================================================= */
.list-row {
	border-bottom: 1px solid var(--color-line);
}

.list-row:first-child {
	border-top: 1px solid var(--color-line);
}

.section--awards .list-row,
.list-link {
	display: flex;
	align-items: baseline;
	gap: 16px 28px;
	padding-block: 20px;
}

.section--awards .list-row {
	align-items: center;
}

.company-logo {
	flex: 0 0 auto;
	width: 26px;
	height: 26px;
	object-fit: contain;
	border-radius: 6px;
}

/* Title: takes the left, may wrap to multiple lines */
.list-name {
	flex: 0 1 auto;
	min-width: 0;
	font-size: 18px;
	font-weight: 400;
	line-height: 1.32;
}

/* Right cluster (tag + venue): pushed right, never wraps */
.list-meta {
	flex: 0 0 auto;
	margin-left: auto;
	white-space: nowrap;
	font-family: var(--font-mono);
	font-size: 13px;
	letter-spacing: 0;
	color: var(--color-muted);
}

.list-year {
	flex: 0 0 auto;
	min-width: 150px;
	white-space: nowrap;
	text-align: right;
	font-family: var(--font-mono);
	font-size: 13px;
	letter-spacing: 0;
	color: var(--color-muted);
}

.list-link .list-name {
	transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}

.list-link:hover .list-name,
.pub-row:focus-visible .list-name {
	transform: translateX(10px);
}

.pub-row:focus-visible .list-year {
	color: var(--color-ink);
}

.pub-row:focus-visible {
	box-shadow: inset 2px 0 0 var(--color-ink);
}

.list-link .list-year {
	transition: color 0.3s ease;
}

.list-link:hover .list-year {
	color: var(--color-ink);
}

/* =========================================================================
   Publications hover preview — a cursor-trailing image lens, plus an in-place
   swap where the category label cross-fades into Homepage/PDF links on intent.
   ========================================================================= */
.pub-row {
	cursor: pointer;
	outline: none;
}

.pub-row .list-name {
	flex: 1 1 0;
}

.pub-row .pub-swap {
	min-width: 156px;
}

/* right cluster holds both the [Category] label and the links, stacked */
.pub-swap {
	position: relative;
	margin-left: auto;
	display: inline-flex;
	align-items: center;
	justify-content: flex-end;
}

.pub-swap .list-meta {
	margin-left: 0;
	transition: opacity 0.34s var(--ease-out-expo), transform 0.46s var(--ease-out-expo);
}

.list-row[data-open] .pub-swap.has-links .list-meta {
	opacity: 0;
	transform: translateX(-6px);
}

.pub-links {
	position: absolute;
	right: 0;
	top: 50%;
	display: flex;
	gap: 8px;
	align-items: center;
	white-space: nowrap;
	opacity: 0;
	pointer-events: none;
	transform: translateY(-50%) translateX(8px);
	transition: opacity 0.4s var(--ease-out-expo) 0.05s, transform 0.55s var(--ease-out-expo) 0.05s;
}

.list-row[data-open] .pub-swap.has-links .pub-links {
	opacity: 1;
	pointer-events: auto;
	transform: translateY(-50%);
}

.pub-link {
	font-family: var(--font-mono);
	font-size: 12px;
	letter-spacing: 0;
	color: var(--color-ink);
	padding: 5px 11px;
	border: 1px solid var(--color-line);
	border-radius: 999px;
	transition: color 0.26s var(--ease-out-expo), border-color 0.26s var(--ease-out-expo),
		background 0.26s var(--ease-out-expo), transform 0.4s var(--ease-out-expo);
}

.pub-link:hover {
	background: var(--color-ink);
	color: #fff;
	border-color: var(--color-ink);
	transform: translateY(-1px);
}

/* cursor-trailing image preview (pure preview, no controls inside) */
.pub-lens {
	position: fixed;
	left: 0;
	top: 0;
	z-index: 120;
	width: 360px;
	padding: 10px;
	background: #fff;
	border: 1px solid var(--color-line);
	border-radius: 16px;
	box-shadow: 0 30px 80px -34px rgba(0, 0, 0, 0.42);
	pointer-events: none;
	opacity: 0;
	transform: translate3d(var(--lx, 0), var(--ly, 0), 0) translate(22px, 22px) scale(0.92) rotate(var(--lr, 0deg));
	transform-origin: left top;
	transition: opacity 0.42s var(--ease-out-expo), scale 0.5s var(--ease-out-expo);
	will-change: transform, opacity;
}

.pub-lens.show {
	opacity: 1;
}

.pub-lens-media {
	overflow: hidden;
	border-radius: 9px;
	min-height: 120px;
	background: linear-gradient(135deg, #f1f1f1, #d9d9d9);
}

.pub-lens-media img {
	width: 100%;
	height: auto;
	display: block;
}

/* the tap-to-expand panel is mobile-only; hidden on pointer devices */
.pub-expand {
	display: none;
}

/* =========================================================================
   Touch / small screens — no hover exists, so the row becomes a tap target:
   tapping accordion-expands an inline preview (image + links) with a soft
   height reveal and a staggered fade-in. A small "+" rotates to mark state.
   ========================================================================= */
@media (max-width: 809.98px) {
	.pub-lens {
		display: none;
	}

	/* keep the [Category] label; the desktop swap-links never show on touch */
	.pub-swap .pub-links {
		display: none;
	}

	.pub-row {
		position: relative;
		cursor: default;
		-webkit-tap-highlight-color: transparent;
	}

	/* tappable affordance: a quiet plus that turns into a close mark */
	.pub-row .list-year {
		display: inline-flex;
		align-items: center;
		gap: 9px;
	}

	.pub-row .list-year::after {
		content: "+";
		font-family: var(--font-mono);
		font-size: 15px;
		line-height: 1;
		color: var(--color-muted);
		transition: transform 0.42s var(--ease-out-expo), color 0.3s ease;
	}

	.list-row[data-open] .pub-row .list-year::after {
		transform: rotate(45deg);
		color: var(--color-ink);
	}

	.list-row[data-open] .pub-row .list-name {
		transform: none;
	}

	/* accordion height reveal */
	.pub-expand {
		display: grid;
		grid-template-rows: 0fr;
		transition: grid-template-rows 0.55s var(--ease-out-expo);
	}

	.list-row[data-open] .pub-expand {
		grid-template-rows: 1fr;
	}

	.pub-expand-inner {
		overflow: hidden;
		min-height: 0;
	}

	.pub-expand-media {
		margin-top: 16px;
		border-radius: 14px;
		overflow: hidden;
		background: linear-gradient(135deg, #f1f1f1, #d9d9d9);
	}

	.pub-expand-media img {
		width: 100%;
		height: auto;
		display: block;
		transform: scale(1.05);
		opacity: 0;
		transition: transform 0.8s var(--ease-out-expo), opacity 0.5s ease;
	}

	.list-row[data-open] .pub-expand-media img {
		transform: none;
		opacity: 1;
	}

	.pub-expand-links {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin: 14px 2px 6px;
		opacity: 0;
		transform: translateY(8px);
		transition: opacity 0.45s ease 0.08s, transform 0.55s var(--ease-out-expo) 0.08s;
	}

	.list-row[data-open] .pub-expand-links {
		opacity: 1;
		transform: none;
	}
}

/* =========================================================================
   Highlights
   ========================================================================= */
.section--highlights {
	display: block;
	padding-top: 28px;
}

.highlights-head {
	display: flex;
	align-items: baseline;
	justify-content: space-between;
	margin-bottom: 40px;
}

.view-all {
	font-family: var(--font-mono);
	font-size: 13px;
	color: var(--color-muted);
}

.highlights-grid {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 100px var(--col-gap);
}

.work-card {
	display: block;
}

.work-media {
	width: 100%;
	aspect-ratio: 1.59 / 1;
	overflow: hidden;
	background: var(--color-line-soft);
}

.work-media img {
	width: 100%;
	height: 100%;
	object-fit: cover;
	transform: translateZ(0);
	backface-visibility: hidden;
	transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.work-card:hover .work-media img {
	transform: scale(1.03) translateZ(0);
}

/* Interests: four cards in a single row */
.interests-grid {
	grid-template-columns: repeat(4, 1fr);
	gap: 16px;
}

.section--interests .work-media {
	aspect-ratio: 4 / 3;
	border-radius: 18px;
	transform: translateZ(0);
	isolation: isolate;
}

.section--interests .work-name {
	margin-top: 14px;
	font-size: 16px;
}

.work-info {
	margin-top: 16px;
}

.work-name {
	margin-top: 6px;
	font-size: 18px;
	font-weight: 400;
}

/* =========================================================================
   Footer
   ========================================================================= */
.site-footer {
	padding-top: 80px;
	padding-bottom: 32px;
	text-align: left;
}

.footer-bottom {
	display: flex;
	align-items: baseline;
	justify-content: space-between;
	gap: 24px;
	padding-top: 16px;
	border-top: 1px solid var(--color-line);
}

.footer-copy {
	font-size: 13px;
	color: var(--color-muted);
}

.footer-copy a {
	color: var(--color-ink-soft);
}

.footer-copy a:hover {
	text-decoration: underline;
}

.back-to-top {
	justify-self: end;
	font-family: var(--font-mono);
	font-size: 13px;
	color: var(--color-muted);
	white-space: nowrap;
	transition: opacity 0.2s ease;
}

.back-to-top:hover {
	opacity: 0.55;
}

/* =========================================================================
   Reveal-on-scroll motion system
   ---------------------------------------------------------------------------
   A single, restrained entrance language for the whole page. Elements tagged
   [data-reveal] settle in once as they enter the viewport — a small vertical
   travel + fade on an expo-out curve, with a quiet per-group stagger.
   Driven by IntersectionObserver in script.js. The hiding rules are scoped to
   html.js so that, without JavaScript, all content remains fully visible.
   ========================================================================= */
:root {
	--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
	--reveal-dur: 0.6s;
	--reveal-rise: 48px;   /* vertical travel — mirrors Framer's rise */
	--reveal-scale: 0.94;  /* start scale — mirrors Framer's scale-up */
}

/* Framer-style entrance: fade + rise + a slight scale-up, played ONCE when an
   element first enters the viewport. It never reverses on the way out — the
   reference template only animates "in", so JS just latches .is-revealed. */
html.js [data-reveal] {
	opacity: 0;
	transform: translateY(var(--reveal-rise)) scale(var(--reveal-scale));
	transition: opacity var(--reveal-dur) var(--ease-out-expo),
		transform var(--reveal-dur) var(--ease-out-expo);
	transition-delay: var(--reveal-delay, 0s);
	will-change: opacity, transform;
}

html.js [data-reveal].is-hiding {
	transition-delay: 0s;
}

html.js [data-reveal].is-revealed {
	opacity: 1;
	transform: none;
}

/* List rows are bordered blocks; scaling the whole row can make adjacent rows
   feel jittery. Keep list motion lighter and use an upward exit when scrolling
   down so rows leave in the same direction as the page. */
html.js .list-row[data-reveal] {
	transform: translateY(22px);
}

html.js .list-row[data-reveal].reveal-exit-top {
	transform: translateY(-16px);
}

html.js .list-row[data-reveal].is-revealed {
	transform: none;
}

/* Hero entrance: pure fade, no movement — matches the template's title. */
html.js [data-reveal-fade] {
	transform: none;
}

/* Line-by-line reveal for editorial copy (the About blockquote).
   JS wraps each visual line in a .split-line; lines fade-rise in cascade.
   A soft rise (no hard clip) keeps descenders intact on tight leading. */
html.js .has-lines {
	opacity: 1 !important;
	transform: none !important;
}

html.js .split-line {
	display: block;
}

html.js .split-line > span {
	display: inline-block;
	opacity: 0;
	transform: translateY(0.75em);
	transition: opacity 0.62s var(--ease-out-expo),
		transform 0.62s var(--ease-out-expo);
	transition-delay: var(--line-delay, 0s);
}

html.js .has-lines.is-revealed .split-line > span {
	opacity: 1;
	transform: none;
}

/* Lenis (smooth inertia scroll) — recommended baseline rules. */
html.lenis,
html.lenis body {
	height: auto;
}

.lenis.lenis-smooth {
	scroll-behavior: auto !important;
}

.lenis.lenis-smooth [data-lenis-prevent] {
	overscroll-behavior: contain;
}

.lenis.lenis-stopped {
	overflow: hidden;
}

/* Opt-out: ?noanim and reduced-motion users see everything, instantly */
html.no-anim [data-reveal],
html.no-anim .split-line > span {
	transition: none !important;
}

@media (prefers-reduced-motion: reduce) {
	html {
		scroll-behavior: auto;
	}

	html.js [data-reveal],
	html.js [data-reveal].is-revealed,
	html.js .split-line > span,
	html.js .has-lines.is-revealed .split-line > span {
		opacity: 1 !important;
		transform: none !important;
		clip-path: none !important;
		transition: none !important;
	}
}

/* =========================================================================
   Responsive
   ========================================================================= */
@media (max-width: 1199.98px) {
	.hero-title {
		font-size: 56px;
	}

	.section-desc {
		max-width: none;
	}
}

@media (max-width: 809.98px) {
	:root {
		--page-pad: 20px;
	}

	.site-header {
		justify-content: flex-start;
	}

	.nav {
		flex-wrap: wrap;
		gap: 16px 20px;
	}

	.section {
		grid-template-columns: 1fr;
		gap: 20px;
		padding-block: 32px;
	}

	.section-aside,
	.section-body {
		grid-column: 1 / -1;
	}

	.hero {
		padding-top: 36px;
	}

	.hero-title {
		font-size: clamp(34px, 9vw, 44px);
		margin-top: 20px;
	}

	.hero-avatar {
		width: 140px;
		height: 140px;
	}

	.section-title {
		font-size: 28px;
	}

	.testimonial-quote p {
		font-size: 16px;
	}

	.testimonial-quote p + p {
		margin-top: 12px;
	}

	/* single-column page: lay the about links out in two columns so the
	   divider lines stay short instead of stretching the full width */
	.about-links {
		width: 100%;
		margin-top: 24px;
		display: grid;
		grid-template-columns: 1fr 1fr;
		column-gap: 28px;
	}

	.about-links a {
		grid-template-columns: 26px 1fr auto;
		padding: 14px 0;
	}

	.expertise-grid,
	.highlights-grid {
		grid-template-columns: 1fr;
	}

	.interests-grid {
		grid-template-columns: 1fr 1fr;
	}

	.experience-grid {
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 28px var(--col-gap);
	}

	/* Lists: on narrow screens, the tag + venue wrap neatly under the title */
	.section--awards .list-row,
	.list-link {
		flex-wrap: wrap;
		gap: 6px 20px;
	}

	.list-name {
		flex: 1 1 100%;
	}

	.list-meta,
	.pub-swap {
		margin-left: 0;
	}

	.pub-row .pub-swap {
		min-width: 0;
	}

	.pub-row .list-name {
		flex: 1 1 100%;
	}

	.list-year {
		min-width: 0;
		margin-left: auto;
	}

	.highlights-head {
		flex-direction: column;
		align-items: flex-start;
		gap: 8px;
		margin-bottom: 28px;
	}

	.section--highlights {
		padding-top: 20px;
	}

	.news-date {
		margin-top: 14px;
	}

	.news-grid {
		gap: 36px;
	}

	.news-card .expertise-name {
		font-size: 19px;
	}

	.news-card .expertise-text {
		font-size: 14px;
	}
}

/* Phones: tighter rhythm, fluid headings, and edge-to-edge spacing. */
@media (max-width: 479.98px) {
	:root {
		--page-pad: 16px;
		--col-gap: 16px;
	}

	.nav {
		gap: 12px 16px;
	}

	.nav-link {
		font-size: 12px;
	}

	.section {
		padding-block: 28px;
	}

	.hero {
		padding-top: 28px;
	}

	.hero-title {
		font-size: clamp(30px, 8.5vw, 38px);
	}

	.hero-avatar {
		width: 120px;
		height: 120px;
	}

	.section-title {
		font-size: 26px;
	}

	.interests-grid {
		gap: 12px;
	}

	.experience-grid {
		gap: 24px var(--col-gap);
	}

	.experience-card {
		padding-top: 14px;
	}

	.experience-logo {
		margin-bottom: 20px;
	}

	.experience-year {
		top: 22px;
	}

	.experience-name {
		font-size: 16px;
	}

	.list-name {
		font-size: 16px;
	}

	.list-link,
	.section--awards .list-row {
		padding-block: 16px;
	}

	.news-card {
		grid-template-columns: 1fr;
		align-items: start;
		gap: 14px;
	}

	.news-card .news-date {
		margin-top: 2px;
	}
}


/* =========================================================================
   News detail experiments
   ========================================================================= */
html.news-detail-open,
html.news-detail-open body {
	overscroll-behavior: none;
}

.news-card {
	position: relative;
	cursor: pointer;
	outline: none;
	isolation: isolate;
}

.news-card::before {
	content: none;
}

.news-card .expertise-media,
.news-card .expertise-name,
.news-card .expertise-text,
.news-card .news-date {
	transition:
		opacity 0.24s ease,
		color 0.24s ease,
		transform 0.36s var(--ease-out-expo);
}

.news-card .expertise-media {
	position: relative;
	isolation: isolate;
	align-self: start;
	border-radius: 14px;
	transition:
		opacity 0.24s ease,
		transform 0.52s var(--ease-out-expo),
		box-shadow 0.52s var(--ease-out-expo);
}

.news-card .expertise-media::before {
	content: none;
}

.news-card .expertise-media::after {
	content: "Open";
	position: absolute;
	right: 14px;
	top: 14px;
	z-index: 2;
	display: inline-flex;
	align-items: center;
	min-height: 30px;
	padding: 0 12px;
	border: 1px solid rgba(255, 255, 255, 0.58);
	border-radius: 999px;
	background: rgba(255, 255, 255, 0.84);
	backdrop-filter: blur(14px);
	-webkit-backdrop-filter: blur(14px);
	font-family: var(--font-mono);
	font-size: 10px;
	letter-spacing: 0.04em;
	text-transform: uppercase;
	color: var(--color-ink);
	opacity: 0;
	transform: translate3d(0, -8px, 0) scale(0.94);
	transition:
		opacity 0.28s ease,
		transform 0.48s var(--ease-out-expo);
	pointer-events: none;
}

.news-card:hover,
.news-card:focus-visible {
	transform: none;
}

html.js .news-card[data-reveal].is-revealed:hover,
html.js .news-card[data-reveal].is-revealed:focus-visible {
	transform: none;
}

.news-card:hover::before,
.news-card:focus-visible::before {
	content: none;
}

.news-card:hover .expertise-media::after,
.news-card:focus-visible .expertise-media::after {
	opacity: 1;
}

.news-card:hover .expertise-media::after,
.news-card:focus-visible .expertise-media::after {
	transform: translate3d(0, 0, 0) scale(1);
}

.news-card:hover .expertise-media img,
.news-card:focus-visible .expertise-media img {
	transform: scale(1.035);
}

.news-card:hover .news-date,
.news-card:focus-visible .news-date,
.news-card:hover .expertise-text:not(.news-talk),
.news-card:focus-visible .expertise-text:not(.news-talk) {
	color: var(--color-ink-soft);
}

.news-card:has(.news-talk-link:hover) .expertise-media img {
	transform: none;
}

.news-card:has(.news-talk-link:hover) .expertise-media::after {
	opacity: 0;
	transform: translate3d(0, -8px, 0) scale(0.94);
}

.news-card:has(.news-talk-link:hover) .news-date,
.news-card:has(.news-talk-link:hover) .expertise-text:not(.news-talk) {
	color: var(--color-muted);
}

.news-card:focus-visible .expertise-media {
	outline: 1px solid var(--color-ink);
	outline-offset: 4px;
}

.news-detail-shell {
	color: var(--color-ink);
}

.news-detail-backdrop {
	cursor: default;
}

.news-detail-panel {
	isolation: isolate;
	overscroll-behavior: contain;
}

/* Sits inside the image's top-right corner rather than straddling its edge. */
.news-detail-close {
	position: absolute;
	top: calc(var(--panel-pad, 18px) + 14px);
	right: calc(var(--panel-pad, 18px) + 14px);
	z-index: 2;
	width: 36px;
	height: 36px;
	display: grid;
	place-items: center;
	border: 1px solid rgba(255, 255, 255, 0.6);
	border-radius: 999px;
	background: rgba(255, 255, 255, 0.86);
	backdrop-filter: blur(14px);
	-webkit-backdrop-filter: blur(14px);
	font-family: var(--font-mono);
	font-size: 18px;
	line-height: 1;
	opacity: 0;
	transform: translateY(-6px) rotate(-12deg);
	transition: opacity 0.32s ease, transform 0.5s var(--ease-out-expo), background 0.24s ease;
}

.news-detail-close:hover,
.news-detail-close:focus-visible {
	background: var(--color-bg);
	transform: rotate(90deg);
}

.news-detail-media {
	width: 100%;
	overflow: hidden;
	background: var(--color-line-soft);
}

.news-detail-media img {
	width: 100%;
	height: auto;
	object-fit: contain;
}

.news-detail-kicker:empty {
	display: none;
}

.news-detail-kicker:empty + .news-detail-date {
	margin-top: 0;
}

.news-detail-kicker {
	font-family: var(--font-mono);
	font-size: 11px;
	letter-spacing: 0.08em;
	text-transform: uppercase;
	color: var(--color-muted);
}

.news-detail-date {
	margin-top: 18px;
	font-family: var(--font-mono);
	font-size: 12px;
	letter-spacing: 0;
	color: var(--color-muted);
}

.news-detail-title {
	margin-top: 14px;
	font-size: clamp(30px, 4vw, 56px);
	font-weight: 400;
	line-height: 1.02;
	letter-spacing: -0.04em;
}

.news-detail-summary {
	margin-top: 22px;
	max-width: 620px;
	font-size: clamp(18px, 2vw, 24px);
	line-height: 1.35;
	letter-spacing: -0.025em;
}

.news-detail-body {
	margin-top: 28px;
	max-width: 620px;
}

.news-detail-body p {
	font-size: 15px;
	line-height: 1.62;
	color: var(--color-ink-soft);
}

.news-detail-body p + p {
	margin-top: 16px;
}

.news-detail-body a:not(.news-talk-link) {
	color: inherit;
	text-decoration: underline;
	text-underline-offset: 3px;
}

.news-detail-body a:hover {
	color: var(--color-ink);
}

.news-detail-body .news-talk-link {
	text-decoration: none;
}

.news-detail-meta {
	display: flex;
	flex-wrap: wrap;
	gap: 10px;
	margin-top: 28px;
}

.news-detail-pill {
	border: 1px solid var(--color-line);
	border-radius: 999px;
	padding: 6px 10px;
	font-family: var(--font-mono);
	font-size: 11px;
	letter-spacing: 0;
	color: var(--color-muted);
}

@media (max-width: 809.98px) {
	.news-detail-panel,
	.news-variant-02-magazine-spread .news-detail-panel,
	.news-variant-04-floating-lens .news-detail-panel,
	.news-variant-05-index-reveal .news-detail-panel {
		display: block;
	}

	.news-detail-content {
		margin-top: 22px;
	}

	.news-detail-title {
		font-size: 34px;
	}

	.news-variant-04-floating-lens .news-detail-shell {
		padding: 14px;
	}

	.news-variant-04-floating-lens .news-detail-panel {
		--panel-pad: 18px;
		width: 100%;
		max-height: calc(100dvh - 28px);
		padding: var(--panel-pad);
		border-radius: 18px;
	}

	.news-variant-04-floating-lens .news-detail-content {
		padding: 20px 2px 4px;
	}

	.news-variant-04-floating-lens .news-detail-title {
		font-size: clamp(26px, 7.5vw, 34px);
	}

	.news-detail-summary {
		font-size: 17px;
	}
}


/* News detail variant 04: floating lens */
.news-variant-04-floating-lens .news-detail-shell {
	position: fixed;
	inset: 0;
	z-index: 50;
	display: grid;
	place-items: center;
	padding: clamp(20px, 5vw, 80px);
	pointer-events: none;
	visibility: hidden;
	transition: visibility 0s linear 0.9s;
}

.news-variant-04-floating-lens .news-detail-shell.is-open {
	pointer-events: auto;
	visibility: visible;
	transition-delay: 0s;
}

.news-variant-04-floating-lens .news-detail-backdrop {
	position: absolute;
	inset: 0;
	background:
		radial-gradient(circle at 50% 34%, rgba(28, 28, 28, 0.46), rgba(8, 8, 8, 0.74) 62%),
		linear-gradient(180deg, rgba(20, 20, 20, 0.26), rgba(0, 0, 0, 0.52));
	backdrop-filter: blur(22px) saturate(0.88);
	opacity: 0;
	transition: opacity 0.86s cubic-bezier(0.22, 1, 0.36, 1);
	will-change: opacity;
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-backdrop {
	opacity: 1;
}

.news-variant-04-floating-lens .news-detail-panel {
	--panel-pad: clamp(20px, 3vw, 34px);
	position: relative;
	width: min(860px, 100%);
	max-height: min(780px, calc(100vh - 48px));
	overflow: auto;
	padding: var(--panel-pad);
	background: rgba(255, 255, 255, 0.97);
	border: 1px solid rgba(255, 255, 255, 0.5);
	border-radius: 22px;
	box-shadow:
		0 48px 160px rgba(0, 0, 0, 0.56),
		0 1px 0 rgba(255, 255, 255, 0.92) inset;
	opacity: 0;
	transform: translate3d(0, 40px, 0) scale(0.94);
	transform-origin: center 60%;
	transition:
		opacity 0.5s cubic-bezier(0.16, 1, 0.3, 1),
		transform 0.66s cubic-bezier(0.16, 1, 0.3, 1);
	will-change: transform, opacity;
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-panel {
	opacity: 1;
	transform: translate3d(0, 0, 0) scale(1);
}

.news-variant-04-floating-lens .news-detail-media {
	border-radius: 18px;
	transform: translate3d(0, 14px, 0);
	opacity: 0;
	transition:
		opacity 0.5s ease 0.08s,
		transform 0.66s cubic-bezier(0.16, 1, 0.3, 1) 0.06s;
	will-change: transform, opacity;
}

.news-variant-04-floating-lens .news-detail-media img {
	transform: scale(1.06);
	transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1);
	will-change: transform;
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-media {
	opacity: 1;
	transform: translate3d(0, 0, 0);
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-media img {
	transform: scale(1);
}

.news-variant-04-floating-lens .news-detail-content {
	padding: clamp(20px, 3vw, 34px) clamp(4px, 1vw, 10px) 4px;
}

.news-variant-04-floating-lens .news-detail-content > * {
	opacity: 0;
	transform: translate3d(0, 18px, 0);
	transition:
		opacity 0.46s ease,
		transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
	will-change: opacity, transform;
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-content > * {
	opacity: 1;
	transform: translate3d(0, 0, 0);
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-kicker { transition-delay: 0.16s; }
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-date { transition-delay: 0.2s; }
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-title { transition-delay: 0.26s; }
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-summary { transition-delay: 0.34s; }
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-body { transition-delay: 0.42s; }
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-meta { transition-delay: 0.48s; }

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-close {
	opacity: 1;
	transform: none;
	transition-delay: 0.28s;
}

.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-close:hover,
.news-variant-04-floating-lens .news-detail-shell.is-open .news-detail-close:focus-visible {
	transform: rotate(90deg);
}

.news-variant-04-floating-lens .news-detail-title {
	max-width: 680px;
	font-size: clamp(36px, 5vw, 68px);
}
	</style>

	<!-- Enables the reveal system only when JS is available; no-JS users see all content. -->
	<script>
		document.documentElement.classList.add('js');
	</script>
</head>

<body class="news-experiment news-variant-04-floating-lens">
	<!-- ============================= HEADER / NAV ============================= -->
	<header class="site-header" id="top">
		<nav class="nav">
			<a class="nav-link" href="#about">About</a>
			<a class="nav-link" href="#news">News<span class="nav-count">[3]</span></a>
			<a class="nav-link" href="#experience">Experience<span class="nav-count">[4]</span></a>
			<a class="nav-link" href="#publications">Publications<span class="nav-count">[10]</span></a>
			<a class="nav-link" href="#about">Contact</a>
			<a class="nav-link" href="https://scholar.google.com/citations?user=KWbcBucAAAAJ" target="_blank" rel="noopener">Google Scholar</a>
		</nav>
	</header>

	<main class="site-main">
		<!-- ============================= HERO ============================= -->
		<section class="hero">
			<div class="hero-avatar" data-reveal data-reveal-fade>
				<img src="../assets/images/avatar.webp" alt="Haoyu Chen" width="400" height="393" fetchpriority="high">
			</div>
			<h1 class="hero-title" data-reveal data-reveal-fade>Haoyu Chen</h1>
		</section>

		<!-- ============================= ABOUT ============================= -->
		<section class="section section--testimonials" id="about">
			<div class="section-aside">
				<h2 class="section-title">About</h2>
				<div class="about-links" aria-label="About links">
					<a href="https://scholar.google.com/citations?user=KWbcBucAAAAJ" target="_blank" rel="noopener">Google Scholar</a>
					<a href="mailto:hchen794@connect.hkust-gz.edu.cn">Email</a>
					<a href="#" data-copy-value="haoyuc98" aria-label="Copy WeChat ID">
						<span class="copy-content">WeChat<span class="copy-value" aria-hidden="true">: haoyuc98</span></span>
					</a>
				</div>
			</div>
			<div class="section-body">
				<figure class="testimonial" data-reveal>
					<figcaption class="testimonial-author">Haoyu Chen&nbsp;&nbsp;·&nbsp;&nbsp;[Researcher @ Tongyi Lab,
						Alibaba&nbsp;&nbsp;·&nbsp;&nbsp;Ph.D., HKUST (GZ)]</figcaption>
					<blockquote class="testimonial-quote">
						<p>I am currently with Tongyi Lab at Alibaba, where I work on the WAN video team, focusing on
							video generation.</p>
						<p>I received my Ph.D. from the Hong Kong University of Science and Technology (Guangzhou)
							in July 2026, advised by Prof. Lei Zhu and Prof. Ping Tan.</p>
					</blockquote>
				</figure>
			</div>
		</section>

		<!-- ============================= NEWS ============================= -->
		<section class="section section--news" id="news">
			<div class="section-aside">
				<h2 class="section-title">News<span class="count">[3]</span></h2>
			</div>
			<div class="section-body">
				<div class="expertise-grid news-grid">
					<article class="expertise-card news-card" data-reveal data-news-card data-news-id="happywan" role="button" tabindex="0" aria-haspopup="dialog" aria-expanded="false" aria-label="Open news detail: HappyWan is released!">
						<div class="expertise-media">
							<img src="../assets/images/news/happywan.webp" alt="" width="1600" height="900" decoding="async">
						</div>
						<div class="news-card-copy">
							<p class="news-date">December 2026</p>
							<h3 class="expertise-name">HappyWan is released!</h3>
							<p class="expertise-text">I was one of the core contributors to the model’s <span class="nowrap">post-training</span>.</p>
						</div>
					</article>
					<article class="expertise-card news-card" data-reveal data-news-card data-news-id="wan30" role="button" tabindex="0" aria-haspopup="dialog" aria-expanded="false" aria-label="Open news detail: WAN 3.0 is released!">
						<div class="expertise-media">
							<img src="../assets/images/news/wan3.webp" alt="">
						</div>
						<div class="news-card-copy">
							<p class="news-date">August 2026</p>
							<h3 class="expertise-name">WAN 3.0 is released!</h3>
							<p class="expertise-text">I was one of the core contributors to the model’s <span class="nowrap">post-training</span>.</p>
							<p class="expertise-text news-talk"><span class="news-talk-label">Invited Talk</span>Represented the Wan team at the <a class="news-talk-link" href="https://www.youtube.com/watch?v=ZNs_JhvlatY" target="_blank" rel="noopener"><svg class="news-talk-yt" viewBox="0 0 24 24" aria-hidden="true"><path fill="#FF0000" d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186 31.59 31.59 0 0 0 0 12a31.59 31.59 0 0 0 .502 5.814 3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136A31.59 31.59 0 0 0 24 12a31.59 31.59 0 0 0-.502-5.814z"/><path fill="#fff" d="M9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>Wan 3.0 Global Launch Live Session</a>.</p>
						</div>
					</article>
					<article class="expertise-card news-card" data-reveal data-news-card data-news-id="wan" role="button" tabindex="0" aria-haspopup="dialog" aria-expanded="false" aria-label="Open news detail: WAN 2.7 is released!">
						<div class="expertise-media">
							<img src="../assets/images/news/wan27.avif" alt="">
						</div>
						<div class="news-card-copy">
							<p class="news-date">April 2026</p>
							<h3 class="expertise-name">WAN 2.7 is released!</h3>
							<p class="expertise-text">I was one of the core contributors to the model’s <span class="nowrap">post-training</span>.</p>
						</div>
					</article>
				</div>
			</div>
		</section>

		<!-- ============================= EXPERIENCE ============================= -->
		<section class="section section--experience-overview" id="experience">
			<div class="section-aside">
				<h2 class="section-title">Experience<span class="count">[4]</span></h2>
			</div>
			<div class="section-body">
				<ul class="experience-grid" aria-label="Experience horizontal layout">
					<li class="experience-card" data-reveal>
						<img class="company-logo experience-logo" src="../assets/images/logo/tongyi.avif" alt="Tongyi Lab logo" loading="lazy">
						<h3 class="experience-name">Tongyi Lab</h3>
						<p class="experience-role">[Researcher]</p>
						<p class="experience-year">2026</p>
					</li>
					<li class="experience-card" data-reveal>
						<img class="company-logo experience-logo" src="../assets/images/logo/adobe.webp" alt="Adobe logo" loading="lazy">
						<h3 class="experience-name">Adobe</h3>
						<p class="experience-role">[Research Intern]</p>
						<p class="experience-year">2025</p>
					</li>
					<li class="experience-card" data-reveal>
						<img class="company-logo experience-logo" src="../assets/images/logo/xiaobing.webp" alt="Xiaobing.AI logo" loading="lazy">
						<h3 class="experience-name">Xiaobing.AI</h3>
						<p class="experience-role">[Research Intern]</p>
						<p class="experience-year">2021</p>
					</li>
					<li class="experience-card" data-reveal>
						<img class="company-logo experience-logo" src="../assets/images/logo/aws.webp" alt="AWS logo" loading="lazy">
						<h3 class="experience-name">AWS</h3>
						<p class="experience-role">[Research Intern]</p>
						<p class="experience-year">2020</p>
					</li>
				</ul>
			</div>
		</section>

		<!-- ============================= PUBLICATIONS ============================= -->
		<section class="section section--journal" id="publications">
			<div class="section-aside">
				<h2 class="section-title">Publications<span class="count">[10]</span></h2>
				<p class="section-desc">First-author publications</p>
			</div>
			<div class="section-body">
				<ul class="list">
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/unified.webp" tabindex="0" role="button" aria-label="Preview: How Long Can Unified Multimodal Models Generate Images Reliably?">
							<span class="list-name">How Long Can Unified Multimodal Models Generate Images
								Reliably? Taming Long-Horizon Interleaved Image Generation via Context
								Curation</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Generative Models]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://arxiv.org/abs/2603.07540" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">SIGGRAPH Asia 2026</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/posta.webp" tabindex="0" role="button" aria-label="Preview: POSTA">
							<span class="list-name">POSTA: A Go-to Framework for Customized Artistic Poster
								Generation</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Generative Models]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://haoyuchen.com/POSTA" target="_blank" rel="noopener">Homepage</a>
									<a class="pub-link" href="https://arxiv.org/abs/2503.14908" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">CVPR 2025</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/JarvisIR.webp" tabindex="0" role="button" aria-label="Preview: JarvisIR">
							<span class="list-name">JarvisIR: Elevating Autonomous Driving Perception with Intelligent
								Image Restoration</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Multi-Modal Agent]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://cvpr2025-jarvisir.github.io/" target="_blank" rel="noopener">Homepage</a>
									<a class="pub-link" href="https://arxiv.org/abs/2504.04158" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">CVPR 2025</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/photoartagent.jpg" tabindex="0" role="button" aria-label="Preview: PhotoArtAgent">
							<span class="list-name">PhotoArtAgent: Intelligent Photo Retouching with Artist
								Agents</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Multi-Modal Agent]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://arxiv.org/abs/2505.23130" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">CVPR 2026 Findings</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/restoreagent.jpg" tabindex="0" role="button" aria-label="Preview: RestoreAgent">
							<span class="list-name">RestoreAgent: Autonomous Image Restoration Agent via Multimodal
								LLMs</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Multi-Modal Agent]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://haoyuchen.com/RestoreAgent" target="_blank" rel="noopener">Homepage</a>
									<a class="pub-link" href="https://arxiv.org/abs/2407.18035" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">NeurIPS 2024</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/lway.webp" tabindex="0" role="button" aria-label="Preview: Low-Res Leads the Way">
							<span class="list-name">Low-Res Leads the Way: Improving Generalization for
								Super-Resolution</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Low-level Vision]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://haoyuchen.com/LWay" target="_blank" rel="noopener">Homepage</a>
									<a class="pub-link" href="https://arxiv.org/abs/2403.02601" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">CVPR 2024</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/mask.jpg" tabindex="0" role="button" aria-label="Preview: Masked Image Training">
							<span class="list-name">Masked Image Training for Generalizable Deep Image Denoising</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Low-level Vision]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://github.com/haoyuc/MaskedDenoising" target="_blank" rel="noopener">Code</a>
									<a class="pub-link" href="https://arxiv.org/abs/2303.13132" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">CVPR 2023</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/desnow.webp" tabindex="0" role="button" aria-label="Preview: Snow Removal in Video">
							<span class="list-name">Snow Removal in Video: A New Dataset and A Novel Method</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Video Processing]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://haoyuchen.com/VideoDesnowing" target="_blank" rel="noopener">Homepage</a>
									<a class="pub-link" href="https://openaccess.thecvf.com/content/ICCV2023/papers/Chen_Snow_Removal_in_Video_A_New_Dataset_and_A_Novel_ICCV_2023_paper.pdf" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">ICCV 2023</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/desnow.webp" tabindex="0" role="button" aria-label="Preview: Density-Aware Video Desnowing">
							<span class="list-name">Density-Aware Video Desnowing with Robust Alignment on a
								Large-Scale Dataset</span>
							<span class="pub-swap">
								<span class="list-meta">[Video Processing]</span>
							</span>
							<span class="list-year">TMM 2026</span>
						</div>
					</li>
					<li class="list-row" data-reveal>
						<div class="list-link pub-row" data-paper data-img="../assets/images/papers/AAN.jpg" tabindex="0" role="button" aria-label="Preview: Attention in Attention Network">
							<span class="list-name">Attention in Attention Network for Image Super-Resolution</span>
							<span class="pub-swap has-links">
								<span class="list-meta">[Low-level Vision]</span>
								<span class="pub-links">
									<a class="pub-link" href="https://github.com/haoyuc/A2N" target="_blank" rel="noopener">Code</a>
									<a class="pub-link" href="https://arxiv.org/abs/2104.09497" target="_blank" rel="noopener">PDF</a>
								</span>
							</span>
							<span class="list-year">arXiv 2021</span>
						</div>
					</li>
				</ul>
			</div>
		</section>

		<!-- ============================= INTERESTS ============================= -->
		<section class="section section--highlights section--interests" id="interests">
			<div class="highlights-head">
				<h2 class="section-title">Interests</h2>
				<span class="view-all">Feel free to reach out if you share any of these.</span>
			</div>
			<div class="highlights-grid interests-grid">
				<div class="work-card" data-reveal>
					<div class="work-media">
						<img src="../assets/images/interests/tennis.webp" alt="Tennis" width="800" height="1067" loading="lazy" decoding="async">
					</div>
					<div class="work-info">
						<h3 class="work-name">Tennis</h3>
					</div>
				</div>
				<div class="work-card" data-reveal>
					<div class="work-media">
						<img src="../assets/images/interests/diving.webp" alt="Diving" width="512" height="280" loading="lazy" decoding="async">
					</div>
					<div class="work-info">
						<h3 class="work-name">Diving</h3>
					</div>
				</div>
				<div class="work-card" data-reveal>
					<div class="work-media">
						<img src="../assets/images/interests/photography.webp" alt="Photography" width="900" height="600" loading="lazy" decoding="async">
					</div>
					<div class="work-info">
						<h3 class="work-name">Photography</h3>
					</div>
				</div>
				<div class="work-card" data-reveal>
					<div class="work-media">
						<img src="../assets/images/interests/outdoor.webp" alt="Outdoor" width="800" height="1070" loading="lazy" decoding="async">
					</div>
					<div class="work-info">
						<h3 class="work-name">Outdoor</h3>
					</div>
				</div>
			</div>
		</section>
	</main>

	<!-- ============================= FOOTER ============================= -->
	<footer class="site-footer" id="contact">
		<div class="footer-bottom">
			<p class="footer-copy">© {{ site.time | date: '%Y' }} Haoyu Chen</p>
			<a class="back-to-top" href="#top">Back to Top ↑</a>
		</div>
	</footer>

	<div class="interaction-cursor" data-interaction-cursor aria-hidden="true">
		<div class="interaction-cursor-pos">
			<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17V7h10"/><path d="M17 17 7 7"/></svg>
		</div>
	</div>

	<div class="pub-lens" data-pub-lens aria-hidden="true">
		<div class="pub-lens-media"><img alt="" data-pub-lens-img></div>
	</div>

	<div class="news-detail-shell" data-news-detail aria-hidden="true">
		<button class="news-detail-backdrop" type="button" data-news-close aria-label="Close news detail"></button>
		<article class="news-detail-panel" role="dialog" aria-modal="true" aria-labelledby="news-detail-title">
			<button class="news-detail-close" type="button" data-news-close data-news-close-primary aria-label="Close news detail">×</button>
			<div class="news-detail-media">
				<img data-news-detail-image src="../assets/images/news/wan27.avif" alt="">
			</div>
			<div class="news-detail-content">
				<p class="news-detail-kicker" data-news-detail-kicker></p>
				<p class="news-detail-date" data-news-detail-date>April 2026</p>
				<h2 class="news-detail-title" id="news-detail-title" data-news-detail-title>WAN 2.7 is launched!</h2>
				<p class="news-detail-summary" data-news-detail-summary></p>
				<div class="news-detail-body" data-news-detail-body></div>
				<div class="news-detail-meta" data-news-detail-meta></div>
			</div>
		</article>
	</div>

	<script src="https://cdn.jsdelivr.net/npm/lenis@1/dist/lenis.min.js"></script>
	<script>
(function () {
	'use strict';

	const STAGGER_STEP = 0.035; // seconds between sibling reveals
	const STAGGER_MAX = 4;      // cap so long lists never feel sluggish

	const noMotion = /(?:\?|&)noanim\b/.test(location.search) ||
		window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	/* ----------------------------------------------------------------------
	   Refined action cursor for clickable elements
	   ---------------------------------------------------------------------- */
	const interactionCursor = document.querySelector('[data-interaction-cursor]');
	const canUseInteractionCursor = interactionCursor &&
		!noMotion &&
		window.matchMedia('(hover: hover) and (pointer: fine)').matches;

	if (canUseInteractionCursor) {
		const ACTION_SELECTOR = 'a[href], button, [role="button"], [data-copy-value]';
		const DRAG_THRESHOLD = 6;
		const root = document.documentElement;
		let pointerDown = false;
		let dragged = false;
		let pressX = 0;
		let pressY = 0;
		let lastX = 0;
		let lastY = 0;

		function getActionTarget(target) {
			const el = target && target.nodeType === 3 ? target.parentElement : target;
			const action = el && el.closest ? el.closest(ACTION_SELECTOR) : null;
			if (!action || action.matches('[disabled], [aria-disabled="true"]')) return null;
			return action;
		}

		function syncSelecting() {
			const on = pointerDown && dragged;
			root.classList.toggle('is-selecting-text', on);
			if (on) root.classList.remove('is-hovering-action', 'is-pressing-action');
			return on;
		}

		function hoverFromPoint(x, y, fallback) {
			if (syncSelecting()) return;
			const hit = document.elementFromPoint(x, y) || fallback;
			root.classList.toggle('is-hovering-action', Boolean(getActionTarget(hit)));
		}

		function updateCursor(e) {
			lastX = e.clientX;
			lastY = e.clientY;
			root.style.setProperty('--cursor-x', `${e.clientX}px`);
			root.style.setProperty('--cursor-y', `${e.clientY}px`);

			if (pointerDown && !dragged) {
				const dx = e.clientX - pressX;
				const dy = e.clientY - pressY;
				if ((dx * dx + dy * dy) > DRAG_THRESHOLD * DRAG_THRESHOLD) dragged = true;
			}

			if (syncSelecting()) return;
			hoverFromPoint(e.clientX, e.clientY, e.target);
		}

		function endPointer() {
			pointerDown = false;
			root.classList.remove('is-pressing-action');
			syncSelecting();
			if (!root.classList.contains('is-selecting-text')) {
				hoverFromPoint(lastX, lastY);
			}
			dragged = false;
		}

		function clearCursor() {
			pointerDown = false;
			dragged = false;
			root.classList.remove('is-hovering-action', 'is-pressing-action', 'is-selecting-text');
		}

		root.classList.add('has-interaction-cursor');
		window.addEventListener('pointermove', updateCursor, { passive: true });
		window.addEventListener('pointerdown', (e) => {
			if (e.pointerType === 'touch' || e.button !== 0) return;
			pointerDown = true;
			dragged = false;
			pressX = lastX = e.clientX;
			pressY = lastY = e.clientY;
			root.style.setProperty('--cursor-x', `${e.clientX}px`);
			root.style.setProperty('--cursor-y', `${e.clientY}px`);
			if (!syncSelecting() && getActionTarget(e.target)) {
				root.classList.add('is-pressing-action');
			}
		}, { passive: true });
		window.addEventListener('pointerup', endPointer, { passive: true });
		window.addEventListener('pointercancel', clearCursor, { passive: true });
		window.addEventListener('blur', clearCursor);
		document.addEventListener('mouseleave', clearCursor);
		document.addEventListener('dragstart', () => {
			dragged = true;
			syncSelecting();
		});
		document.addEventListener('selectstart', () => {
			dragged = true;
			syncSelecting();
		});
		document.addEventListener('selectionchange', () => {
			if (pointerDown) return;
			syncSelecting();
			if (!root.classList.contains('is-selecting-text')) {
				hoverFromPoint(lastX, lastY);
			}
		});
	}

	/* ----------------------------------------------------------------------
	   C1 · Editorial line reveal — wrap each *visual* line of a block in a
	   .split-line so lines fade-rise in cascade. Lines are measured from the
	   live layout, re-measured once webfonts load, and re-split on resize so
	   the wrapping always matches what the reader actually sees.
	   ---------------------------------------------------------------------- */
	function splitLines(el) {
		if (el.dataset.lineText === undefined) {
			el.dataset.lineText = (el.textContent || '').replace(/[ \t\n\r\f]+/g, ' ').trim();
		}
		const text = el.dataset.lineText;
		if (!text) return;

		const wasRevealed = el.classList.contains('is-revealed');

		// 1) Lay the words out inline so we can read their vertical position.
		el.textContent = '';
		const words = text.split(' ');
		const wordSpans = words.map((word, idx) => {
			const s = document.createElement('span');
			s.style.display = 'inline-block';
			s.textContent = word;
			el.appendChild(s);
			if (idx < words.length - 1) el.appendChild(document.createTextNode(' '));
			return s;
		});

		// 2) Group words into lines by shared offsetTop.
		const lines = [];
		let curTop = null;
		for (const s of wordSpans) {
			const top = s.offsetTop;
			if (curTop === null || Math.abs(top - curTop) > 1) {
				lines.push([]);
				curTop = top;
			}
			lines[lines.length - 1].push(s.textContent);
		}

		// 3) Rebuild as masked lines.
		el.textContent = '';
		el.classList.add('has-lines');
		if (!el.hasAttribute('data-reveal')) el.setAttribute('data-reveal', '');
		const inners = [];
		lines.forEach((lineWords, idx) => {
			const lineWrap = document.createElement('span');
			lineWrap.className = 'split-line';
			const inner = document.createElement('span');
			inner.textContent = lineWords.join(' ');
			inner.style.setProperty('--line-delay', (idx * 0.06).toFixed(3) + 's');
			lineWrap.appendChild(inner);
			el.appendChild(lineWrap);
			inners.push(inner);
		});

		if (wasRevealed) {
			// Re-split (resize/font swap) while on screen: settle instantly, no
			// re-play, but keep the class so scroll-out can still reset it later.
			inners.forEach((s) => { s.style.transition = 'none'; });
			el.classList.add('is-revealed');
			requestAnimationFrame(() => requestAnimationFrame(() => {
				inners.forEach((s) => { s.style.transition = ''; });
			}));
		}
	}

	let lineEls = [];
	if (!noMotion) {
		const figure = document.querySelector('.testimonial');
		if (figure) {
			// The lines now carry the motion, so the block itself shouldn't fade.
			figure.removeAttribute('data-reveal');
			lineEls = Array.from(
				figure.querySelectorAll('.testimonial-author, .testimonial-quote p'));
			lineEls.forEach(splitLines);
		}

		// Re-measure once the webfont swaps in (metrics change line breaks).
		if (lineEls.length && document.fonts && document.fonts.ready) {
			document.fonts.ready.then(() => lineEls.forEach(splitLines));
		}

		if (lineEls.length) {
			let resizeTimer;
			window.addEventListener('resize', () => {
				clearTimeout(resizeTimer);
				resizeTimer = setTimeout(() => lineEls.forEach(splitLines), 180);
			}, { passive: true });
		}
	}

	/* ----------------------------------------------------------------------
	   Reveal-on-scroll: every [data-reveal] settles in once as it enters the
	   viewport, with a quiet per-group stagger. Captured AFTER splitting so the
	   freshly created line/character targets are included.
	   ---------------------------------------------------------------------- */
	const revealEls = Array.from(document.querySelectorAll('[data-reveal]'));

	if (revealEls.length && noMotion) {
		document.documentElement.classList.add('no-anim');
		revealEls.forEach((el) => el.classList.add('is-revealed'));
	} else if (revealEls.length) {
		// Per-group stagger: siblings cascade in one after another, just like the
		// reference template's lists and card grids.
		revealEls.forEach((el) => {
			const siblings = Array.from(el.parentElement.children)
				.filter((c) => c.hasAttribute('data-reveal'));
			const idx = siblings.indexOf(el);
			if (idx > 0) {
				const delay = Math.min(idx, STAGGER_MAX) * STAGGER_STEP;
				el.style.setProperty('--reveal-delay', delay + 's');
			}
		});

		// Direction-aware reversible reveal. Entrance and exit can't share one
		// trigger line — an inset line makes the exit visible but delays the
		// entrance (blank gap at the bottom), while an edge line does the
		// opposite. So we pick the line based on scroll direction:
		//   • scrolling DOWN  → content is ENTERING from the bottom: trigger at
		//     the very edge (top < vh) so it animates in the instant it appears.
		//   • scrolling UP    → content is LEAVING via the bottom: trigger while
		//     it's still BAND inside the viewport so the reverse (fade + sink +
		//     shrink) plays on-screen instead of after it's already gone.
		// The top edge is handled symmetrically. Toggling .is-revealed animates
		// both ways because the CSS transition is always attached.
		const BAND = 0.06; // smaller band keeps the exit closer to the viewport edge

		let lastY = window.scrollY || window.pageYOffset || 0;
		let dir = 'down';

		function update() {
			const vh = window.innerHeight || document.documentElement.clientHeight;
			for (const el of revealEls) {
				const r = el.getBoundingClientRect();
				const show = dir === 'down'
					? (r.top < vh && r.bottom > vh * BAND)
					: (r.bottom > 0 && r.top < vh * (1 - BAND));

				el.classList.toggle('is-hiding', !show);
				el.classList.toggle('reveal-exit-top', !show && dir === 'down');
				el.classList.toggle('is-revealed', show);
			}
		}

		let ticking = false;
		function onScroll() {
			const y = window.scrollY || window.pageYOffset || 0;
			if (y > lastY + 0.5) dir = 'down';
			else if (y < lastY - 0.5) dir = 'up';
			lastY = y;
			if (!ticking) {
				ticking = true;
				requestAnimationFrame(() => { update(); ticking = false; });
			}
		}

		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onScroll, { passive: true });
		update(); // reveal whatever is already above the fold on load
	}

	/* ----------------------------------------------------------------------
	   A1 · Lenis smooth inertia scroll. Anchors are routed through Lenis so
	   in-page navigation shares the same easing. Skipped entirely for
	   reduced-motion users (native scroll, no hijacking).
	   ---------------------------------------------------------------------- */
	let lenis = null;
	if (!noMotion && typeof window.Lenis === 'function') {
		lenis = new window.Lenis({ lerp: 0.2, wheelMultiplier: 0.9, smoothWheel: true });
		const raf = (time) => {
			lenis.raf(time);
			requestAnimationFrame(raf);
		};
		requestAnimationFrame(raf);

		document.querySelectorAll('a[href^="#"]').forEach((a) => {
			a.addEventListener('click', (e) => {
				const href = a.getAttribute('href');
				if (!href || href === '#') return;
				e.preventDefault();
				lenis.scrollTo(href === '#top' ? 0 : href, { offset: 0 });
			});
		});
	}

	/* ----------------------------------------------------------------------
	   Copy affordances
	   ---------------------------------------------------------------------- */
	async function copyText(value) {
		try {
			await navigator.clipboard.writeText(value);
		} catch (e) {
			const tmp = document.createElement('textarea');
			tmp.value = value;
			document.body.appendChild(tmp);
			tmp.select();
			document.execCommand('copy');
			document.body.removeChild(tmp);
		}
	}

	const copyLinks = Array.from(document.querySelectorAll('[data-copy-value]'));
	const copyRevealTimers = new WeakMap();

	copyLinks.forEach((link) => {
		const value = link.dataset.copyValue;
		const defaultLabel = link.getAttribute('aria-label') || `Copy ${value}`;

		const showCopyValue = () => {
			clearTimeout(copyRevealTimers.get(link));
			link.classList.add('is-previewing');
		};

		const queueHideCopyValue = () => {
			if (link.classList.contains('is-copied')) return;
			clearTimeout(copyRevealTimers.get(link));
			const timer = setTimeout(() => {
				link.classList.remove('is-previewing');
			}, 1000);
			copyRevealTimers.set(link, timer);
		};

		link.addEventListener('mouseenter', showCopyValue);
		link.addEventListener('focus', showCopyValue);
		link.addEventListener('mouseleave', queueHideCopyValue);
		link.addEventListener('blur', queueHideCopyValue);
		link.addEventListener('click', async (e) => {
			e.preventDefault();
			if (!value) return;

			await copyText(value);
			link.classList.add('is-copied');
			link.classList.add('is-previewing');
			link.setAttribute('aria-label', `Copied ${value}`);
			clearTimeout(copyRevealTimers.get(link));
		});

		link.addEventListener('keydown', (e) => {
			if (e.key === 'Escape' && !link.classList.contains('is-copied')) {
				link.classList.remove('is-previewing');
				link.setAttribute('aria-label', defaultLabel);
			}
		});
	});

	/* ----------------------------------------------------------------------
	   News detail experiments
	   ---------------------------------------------------------------------- */
	const NEWS_DETAILS = {
		happywan: {
			kicker: '',
			date: 'December 2026',
			title: 'HappyWan is released!',
			image: '../assets/images/news/happywan.webp',
			summary: 'HappyWan, Alibaba\u2019s next-generation video generation model, is now released.',
			body: [
				'I was one of the core contributors to the model\u2019s post-training.',
				'HappyWan generates complete 45-second videos in a single pass, guided by up to 70 omni-modal references, with precise editing and support for dozens of languages. Try it at <a class="news-talk-link" href="https://www.happywan.com/" target="_blank" rel="noopener">happywan.com</a>.'
			],
			tags: []
		},
		wan30: {
			kicker: '',
			date: 'August 2026',
			title: 'WAN 3.0 is released!',
			image: '../assets/images/news/wan3.webp',
			summary: 'WAN 3.0, our next-generation video generation model from Tongyi Lab, is now released.',
			body: [
				'I was one of the core contributors to the model\u2019s post-training.',
				'WAN 3.0 supports unified multimodal inputs and can generate coherent videos up to 30 seconds long in a single pass.',
				'<span class="news-talk-label">Invited Talk</span>Represented the Wan team at the <a class="news-talk-link" href="https://www.youtube.com/watch?v=ZNs_JhvlatY" target="_blank" rel="noopener"><svg class="news-talk-yt" viewBox="0 0 24 24" aria-hidden="true"><path fill="#FF0000" d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186 31.59 31.59 0 0 0 0 12a31.59 31.59 0 0 0 .502 5.814 3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136A31.59 31.59 0 0 0 24 12a31.59 31.59 0 0 0-.502-5.814z"/><path fill="#fff" d="M9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>Wan 3.0 Global Launch Live Session</a>.'
			],
			tags: []
		},
		wan: {
			kicker: '',
			date: 'April 2026',
			title: 'WAN 2.7 is released!',
			image: '../assets/images/news/wan27.avif',
			summary: 'WAN 2.7, our latest video generation model from Tongyi Lab, is now released.',
			body: [
				'WAN 2.7 is the newest iteration of our video generation model. As one of the core contributors to the post-training stage, I focused on improving the model\u2019s visual quality, realism, and aesthetics.'
			],
			tags: []
		}
	};

	const newsCards = Array.from(document.querySelectorAll('[data-news-card]'));
	const newsDetail = document.querySelector('[data-news-detail]');
	const newsDetailPanel = newsDetail ? newsDetail.querySelector('.news-detail-panel') : null;
	let activeNewsCard = null;
	let newsDetailTouchY = null;
	let lockedScrollY = 0;

	function getVisualScrollY() {
		if (lenis && typeof lenis.scroll === 'number') return lenis.scroll;
		if (lenis && typeof lenis.animatedScroll === 'number') return lenis.animatedScroll;
		return window.scrollY || window.pageYOffset || 0;
	}

	function lockPageScroll() {
		lockedScrollY = getVisualScrollY();
		window.scrollTo(0, lockedScrollY);
		if (lenis && typeof lenis.scrollTo === 'function') {
			lenis.scrollTo(lockedScrollY, { immediate: true, force: true });
		}
		if (lenis && typeof lenis.stop === 'function') {
			lenis.stop();
		}
	}

	function unlockPageScroll() {
		window.scrollTo(0, lockedScrollY);
		if (lenis && typeof lenis.scrollTo === 'function') {
			lenis.scrollTo(lockedScrollY, { immediate: true, force: true });
		}
		if (lenis && typeof lenis.start === 'function') {
			lenis.start();
		}
	}

	function scrollNewsPanel(deltaY) {
		if (!newsDetailPanel) return;
		newsDetailPanel.scrollTop += deltaY;
	}

	function isNewsDetailOpen() {
		return Boolean(newsDetail && newsDetail.classList.contains('is-open'));
	}

	function interceptNewsWheel(e) {
		if (!isNewsDetailOpen()) return;
		e.preventDefault();
		e.stopPropagation();
		if (typeof e.stopImmediatePropagation === 'function') {
			e.stopImmediatePropagation();
		}
		if (newsDetailPanel && newsDetailPanel.contains(e.target)) {
			scrollNewsPanel(e.deltaY);
		}
	}

	function interceptNewsTouchStart(e) {
		if (!isNewsDetailOpen()) return;
		newsDetailTouchY = e.touches && e.touches.length ? e.touches[0].clientY : null;
	}

	function interceptNewsTouchMove(e) {
		if (!isNewsDetailOpen()) return;
		e.preventDefault();
		e.stopPropagation();
		if (typeof e.stopImmediatePropagation === 'function') {
			e.stopImmediatePropagation();
		}
		if (newsDetailPanel && newsDetailPanel.contains(e.target) && newsDetailTouchY !== null && e.touches && e.touches.length) {
			const y = e.touches[0].clientY;
			scrollNewsPanel(newsDetailTouchY - y);
			newsDetailTouchY = y;
		}
	}

	function fillNewsDetail(item) {
		if (!newsDetail || !item) return;
		const media = newsDetail.querySelector('[data-news-detail-image]');
		const kicker = newsDetail.querySelector('[data-news-detail-kicker]');
		const date = newsDetail.querySelector('[data-news-detail-date]');
		const title = newsDetail.querySelector('[data-news-detail-title]');
		const summary = newsDetail.querySelector('[data-news-detail-summary]');
		const body = newsDetail.querySelector('[data-news-detail-body]');
		const meta = newsDetail.querySelector('[data-news-detail-meta]');

		if (media) {
			media.src = item.image;
			media.alt = item.title;
		}
		if (kicker) kicker.textContent = item.kicker;
		if (date) date.textContent = item.date;
		if (title) title.textContent = item.title;
		if (summary) summary.textContent = item.summary;
		if (body) body.innerHTML = item.body.map((p) => `<p>${p}</p>`).join('');
		if (meta) meta.innerHTML = item.tags.map((tag) => `<span class="news-detail-pill">${tag}</span>`).join('');
	}

	function openNewsDetail(id, card) {
		const item = NEWS_DETAILS[id];
		if (!newsDetail || !item) return;
		activeNewsCard = card || null;
		fillNewsDetail(item);
		newsDetail.classList.add('is-open');
		newsDetail.setAttribute('aria-hidden', 'false');
		newsCards.forEach((c) => c.setAttribute('aria-expanded', String(c === card)));
		document.documentElement.classList.add('news-detail-open');
		lockPageScroll();
	}

	function closeNewsDetail() {
		if (!newsDetail || !newsDetail.classList.contains('is-open')) return;
		newsDetail.classList.remove('is-open');
		newsDetail.setAttribute('aria-hidden', 'true');
		document.documentElement.classList.remove('news-detail-open');
		unlockPageScroll();
		newsCards.forEach((c) => c.setAttribute('aria-expanded', 'false'));
		activeNewsCard = null;
	}

	newsCards.forEach((card) => {
		card.addEventListener('click', (e) => {
			if (e.target.closest('a')) return;
			const sel = window.getSelection();
			if (sel && !sel.isCollapsed) return;
			openNewsDetail(card.dataset.newsId, card);
		});
		card.addEventListener('keydown', (e) => {
			if (e.key === 'Enter' || e.key === ' ') {
				e.preventDefault();
				openNewsDetail(card.dataset.newsId, card);
			}
		});
	});

	if (newsDetail) {
		newsDetail.querySelectorAll('[data-news-close]').forEach((control) => {
			control.addEventListener('click', closeNewsDetail);
		});
		window.addEventListener('wheel', interceptNewsWheel, { capture: true, passive: false });
		window.addEventListener('touchstart', interceptNewsTouchStart, { capture: true, passive: true });
		window.addEventListener('touchmove', interceptNewsTouchMove, { capture: true, passive: false });
		document.addEventListener('keydown', (e) => {
			if (e.key === 'Escape') closeNewsDetail();
		});
	}

})();
	</script>

	<!-- Publications: cursor-trailing image lens + hover-intent link reveal -->
	<script>
(function () {
	'use strict';
	const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
	const rows = Array.prototype.slice.call(document.querySelectorAll('.pub-row'));
	if (!rows.length) return;

	const DELAY = 260; // ms of hover-intent before the preview opens

	const lens = document.querySelector('[data-pub-lens]');
	const lensImg = lens ? lens.querySelector('[data-pub-lens-img]') : null;
	const brokenSrcs = new Set();
	if (lensImg) {
		lensImg.style.visibility = 'hidden';
		lensImg.addEventListener('load', () => { lensImg.style.visibility = 'visible'; });
		lensImg.addEventListener('error', () => {
			lensImg.style.visibility = 'hidden';
			brokenSrcs.add(lensImg.getAttribute('src'));
			hideLens();
		});
	}

	let tx = 0, ty = 0, cx = 0, cy = 0, active = false, raf = null;
	function loop() {
		cx += (tx - cx) * 0.16;
		cy += (ty - cy) * 0.16;
		const dx = Math.max(-6, Math.min(6, (tx - cx) * 0.5));
		lens.style.setProperty('--lx', cx + 'px');
		lens.style.setProperty('--ly', cy + 'px');
		lens.style.setProperty('--lr', (dx * 0.6) + 'deg');
		lens.style.scale = active ? '1' : '.92';
		raf = requestAnimationFrame(loop);
	}
	const anyOpen = () => document.querySelector('.list-row[data-open]');
	function showLens(src) {
		if (!lens) return;
		if (!src || brokenSrcs.has(src)) { hideLens(); return; }
		if (lensImg && lensImg.getAttribute('src') !== src) {
			lensImg.setAttribute('src', src);
			if (!lensImg.complete) lensImg.style.visibility = 'hidden';
		}
		active = true;
		lens.classList.add('show');
		if (!raf) loop();
	}
	function hideLens() {
		active = false;
		if (lens) lens.classList.remove('show');
	}

	function hideLensIfSelecting() {
		const sel = window.getSelection();
		if (sel && !sel.isCollapsed) hideLens();
	}

	window.addEventListener('pointermove', (e) => {
		if (e.pointerType === 'touch') return;
		tx = e.clientX; ty = e.clientY;
	}, { passive: true });
	document.addEventListener('selectstart', hideLens);
	document.addEventListener('selectionchange', hideLensIfSelecting);

	// build the mobile tap-to-expand panel once (hidden on pointer devices via CSS).
	// We clone the row's links so there's a single source of truth in the markup.
	function buildExpand(row, li, src) {
		const linksWrap = row.querySelector('.pub-links');
		const expand = document.createElement('div');
		expand.className = 'pub-expand';
		const inner = document.createElement('div');
		inner.className = 'pub-expand-inner';
		if (src) {
			const media = document.createElement('div');
			media.className = 'pub-expand-media';
			const img = document.createElement('img');
			img.loading = 'lazy';
			img.decoding = 'async';
			img.alt = '';
			img.addEventListener('error', () => media.remove());
			img.src = src;
			media.appendChild(img);
			inner.appendChild(media);
		}
		if (linksWrap && linksWrap.children.length) {
			const lc = document.createElement('div');
			lc.className = 'pub-expand-links';
			lc.innerHTML = linksWrap.innerHTML;
			inner.appendChild(lc);
		}
		expand.appendChild(inner);
		li.appendChild(expand);
	}

	// accordion: opening one row closes the others (good for both touch + click)
	function setOpen(li) {
		document.querySelectorAll('.list-row[data-open]').forEach((o) => {
			if (o !== li) o.removeAttribute('data-open');
		});
		li.setAttribute('data-open', '');
	}

	rows.forEach((row) => {
		const li = row.closest('.list-row');
		const src = row.getAttribute('data-img');
		let timer = null;

		buildExpand(row, li, src);

		const open = () => {
			clearTimeout(timer);
			timer = setTimeout(() => { setOpen(li); showLens(src); }, reduce ? 0 : DELAY);
		};
		const close = () => {
			clearTimeout(timer);
			li.removeAttribute('data-open');
			if (!anyOpen()) hideLens();
		};

		row.addEventListener('mouseenter', open);
		row.addEventListener('mouseleave', close);
		row.addEventListener('focus', () => { setOpen(li); });
		row.addEventListener('blur', close);

		// touch / click: toggle this row (links handle their own taps)
		row.addEventListener('click', (e) => {
			if (e.target.closest('.pub-link')) return;
			const sel = window.getSelection();
			if (sel && !sel.isCollapsed) return;
			if (li.hasAttribute('data-open')) li.removeAttribute('data-open');
			else setOpen(li);
		});
		row.addEventListener('keydown', (e) => {
			if (e.key === 'Enter' || e.key === ' ') {
				if (e.target.closest('.pub-link')) return;
				e.preventDefault();
				if (li.hasAttribute('data-open')) li.removeAttribute('data-open');
				else setOpen(li);
			}
		});
	});

	// leaving the whole list hides the lens
	const list = rows[0].closest('.list');
	if (list) list.addEventListener('mouseleave', hideLens);
})();
	</script>
<!-- </body> -->
