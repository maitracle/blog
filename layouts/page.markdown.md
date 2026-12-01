---
title: {{ .Title | jsonify }}
url: {{ .Permalink }}
published: {{ .Date.Format "2006-01-02T15:04:05Z07:00" }}
modified: {{ .Lastmod.Format "2006-01-02T15:04:05Z07:00" }}
author: {{ site.Params.author | jsonify }}
{{- with .Params.tags }}
tags: {{ . | jsonify }}
{{- end }}
{{- with .Description }}
description: {{ . | jsonify }}
{{- end }}
---

# {{ .Title }}

{{ .RawContent }}
