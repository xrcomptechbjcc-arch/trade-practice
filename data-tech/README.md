# Tech+ (FC0-U71) question banks

This folder works exactly like the Network+ `data/` folder. The Tech+ section is
3 levels — **unit → objective → sub-unit** — so banks can live at two levels:

- **Objective level** (e.g. `2.3.json`) — the "Objective review" set: mixed questions on all of 2.3.
- **Sub-unit level** (e.g. `2.3a.json`) — questions for one topic (Volatile vs. non-volatile).

You can add either or both; whatever you add turns that item from "Coming soon"
into a live practice set. The unit exam and full exam pull from every bank you've added.

## File format
One JSON file per id, named by that id. Each file is a JSON array of questions,
and each question is an array where the FIRST option is the correct answer
(the site shuffles the order when showing it):

```
[
  ["Which storage type is non-volatile?", "SSD", "RAM", "CPU cache", "Register"],
  ["What does SSD stand for?", "Solid-state drive", "Single system disk", "Secure storage device", "Serial strip drive"]
]
```

## index.json
List every bank id you've added with its question count. Only ids listed here
appear as "ready"; everything else shows "Coming soon". Example:

```
{ "2.3": 40, "2.3a": 12, "2.3b": 12 }
```

## The ids
Objectives: 1.1–1.4, 2.1–2.9, 3.1–3.5, 4.1–4.4, 5.1–5.4, 6.1–6.5 (31 total).
Sub-units: each objective's lettered topics — 1.1a, 1.1b, … through 6.5c (154 total).
The exact sub-unit list and titles are defined in the site (TECH_UNITS); the unit
pages show every id, so the quickest reference is to open a unit page and read the codes.
