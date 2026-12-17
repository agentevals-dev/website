{{- /* A page's Markdown source with site-absolute links made fully qualified. */ -}}
{{- replace .RawContent "](/" (printf "](%s" site.BaseURL) -}}
