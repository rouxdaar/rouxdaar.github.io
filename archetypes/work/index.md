{{- /* Starter template for a new work project (a folder, so images can sit beside it).
Run: hugo new content work/my-project
Fields follow ARCHITECTURE.md Rule 4. This comment is not copied into the new project. */ -}}
---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
year: {{ now.Year }}
summary: ""
cover: ""
role: ""
draft: true
---
