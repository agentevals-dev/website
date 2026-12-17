# agentevals documentation

> {{ .Description }}

Each page is also available as Markdown at the linked address. The whole documentation in one file: {{ "llms-full.txt" | absURL }}

{{ range .Pages.ByWeight -}}
- [{{ .Title }}]({{ .Permalink }}index.md): {{ .Description }}
{{ end -}}
