---
type: outline-note
id: <% tp.date.now("YYYYMMDDHHmmss") %>
source_note: [[]]          # Reference note associada (opcional)
source_type: [] # paper, book, artigo científico, website, dataset, relatório, news técnica, preprint, PDF, aula, vídeo técnico

literature_notes: []       # Lista de LNs relacionadas
project: []              # Se aplicável
area: []                   # Se aplicável
tags: [outline, structure]
status: draft # draft | in-progress | complete
purpose: ""                # Objetivo do outline
created: {{date}} {{time}}
updated: {{date}} {{time}}
---

# 📘 Outline Note — {{title}}

> [!tldr] Outline Summary
> A short summary - or an abstract in 3 sentences, relating to YOU. What did YOU find interesting about this paper. 

<%*
await tp.file.set_frontmatter({
  ...tp.frontmatter,
  updated: tp.date.now("YYYY-MM-DD HH:mm:ss")
});
%>

## 1. Seção
- Ponto
- Ponto

## 2. Seção


## 🔗 Notas Conectadas
- [[Literature Note XYZ]]
- [[Permanent Note XYZ]]

## 🔗 Referência Original
- [[Reference]]