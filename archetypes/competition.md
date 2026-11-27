---
# Create with:  hugo new content competition/<year>/index.md
# Fill in the fields as information becomes available. Empty fields are
# simply hidden (or shown as "to be announced") on the website.
# See README.md for the field reference, and competition/2026/index.md for a
# fully filled-in example.
{{- $year := path.Base .File.Dir }}
title: "Brain Bee Belgium {{ $year }}"
year: {{ $year }}
edition: ""               # e.g. "3rd"
date: {{ .Date }}         # publish date of this page (keep in the past)
eventDate: {{ $year }}-01-01     # the actual competition day — CHANGE ME
summary: ""
image: ""                 # card image on the competition page

venue:
  name: ""                # empty = "location to be announced"
  city: ""
  address: ""
  rooms: ""
  mapURL: ""
  directions: ""          # markdown; use `|` for multiple lines

capacity:

schedule: []              # - time: "13:30 – 14:20"
                          #   activity: "Registration desk open"
scheduleNote: ""

importantDates: []        # - milestone: "📝 Registration deadline"
                          #   date: "1 March {{ $year }}"
                          #   details: "Via the registration form"

registration:
  status: soon            # soon | open | waitlist | closed
  formURL: ""
  deadline: ""
  recommendationPDF: ""   # e.g. /{{ $year }}/brainbee_belgium_recommendation.pdf (file in static/{{ $year }}/)
  recommendationDOCX: ""
  notes: ""               # optional extra markdown shown in the registration box

prizes: ""                # markdown
judges: []                # - name: "…"
                          #   image: /images/judges/….jpg
                          #   bio: "…"
                          #   url: "https://…"
sponsors: []              # - tier: "Cortex sponsors"
                          #   symbol: "◆"
                          #   color: "#f0b900"
                          #   logos:
                          #     - { name: "…", logo: /images/sponsors/….png, url: "https://…" }
winners: []               # - { rank: 1, name: "…", image: /images/editions/{{ $year }}/….jpg }
photos: []                # - { src: /images/editions/{{ $year }}/….jpg, alt: "…" }
---

Short introduction to the {{ $year }} edition.
