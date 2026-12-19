{{- /* Starter template for a new writing post. Run: hugo new content writing/my-post.md
Fields follow ARCHITECTURE.md Rule 4. This comment is not copied into the new post. */ -}}
---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
summary: ""
tags: []
status: seedling
draft: true
---
