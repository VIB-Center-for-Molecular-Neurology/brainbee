---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
edition:                  # year of the edition this news item is about (e.g. 2027), or leave empty
draft: true               # set to false to publish
summary: ""
image: ""                 # optional thumbnail
highlight: false          # true = featured on the home page (with the edition's photos)
---

