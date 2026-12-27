---
name: Stage-Ready
description: Competition photography and interactive training records for coaches and athletes.
colors:
  background: "#080a0d"
  surface: "#11151a"
  text: "#f8f9fb"
  accent: "#77baff"
  light-background: "#f3f6f9"
  light-surface: "#ffffff"
  light-text: "#101e30"
  light-accent: "#0758ae"
typography:
  display:
    fontFamily: "Alumni Sans, Arial Narrow, sans-serif"
    fontWeight: 800
  body:
    fontFamily: "Instrument Sans, Arial, sans-serif"
    fontWeight: 400
rounded:
  button: "7px"
  chart: "12px"
---

## Overview

Stage-Ready opens with a competition photograph and an example of a client's
progress. Visitors can inspect each week, explore the coaching tools and select
a discipline. Inside the workspace, the selected client and the day's work
take priority. Keep campaign imagery on public and account pages.

## Colors

Dark mode is the default. The header switch saves the chosen theme in the
browser. Use the semantic colours in
[`foundation.css`](pt-tracker/resources/css/foundation.css) so fields, status
messages and charts stay legible in both themes. Preserve the original colours
of all photos. Blend public artwork into dark backgrounds with edge fades.

## Typography

Use condensed uppercase Alumni Sans for the wordmark and major headings.
Set instructions, navigation, record titles and controls in sentence case
using Instrument Sans. Keep units next to values and use tabular numerals for
readings that change or line up in columns.

## Layout

The public header stays visible while visitors explore the homepage. At narrow
widths the photograph moves above the headline, examples stack below their
controls and the coach plans become a single column. The dashboard uses a
side navigation rail on desktop and a section menu on smaller screens.
Wide tables scroll within their own region.

## Components

- Use `SiteHeader` for account navigation, theme selection and the skip link.
- Keep form labels visible and use native inputs, radios and disclosure controls.
  Use a text label alongside colour for status and validation.
- Show examples as examples. Use a range control for inspecting individual
  chart readings with a pointer, touch or keyboard. Missing readings remain
  gaps. Keep the underlying values accessible in the history view.
- Reserve the longest movement for the homepage photo reveal. Keep changes of
  section, selection and focus brief. All controls and content remain available
  with reduced motion enabled.
