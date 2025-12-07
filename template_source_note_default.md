---
type: source-note
zettel-type: atomic
Title: "{TITLE}"
ShortSummary: "{SUMMARY}"
source_type: ""  # paper, book, lecture, artigo científico, website, dataset, relatório, news técnica, preprint, PDF, aula, vídeo técnico, etc.
authors: ""             # string ou lista
year: ""
date: ""                # data da publicação OU data do acesso
short_summary: ""       # resumo pessoal (3–5 linhas)
tags: []
rating: 0/5
url: ""
pdf: ""                 # path ou link
DOI: {DOI}
Rating: 0/5
created: {{date}} {{time}}
updated: {{date}} {{time}}
---
{TAGS}

# {TITLE}
*Authors*

> [!tldr] Summary
> A short summary - or an abstract in 3 sentences, relating to YOU. What did YOU find interesting about this paper. 

> [!quote] Quotable
> Imagine you would quote this paper in your publication. How would you do it? It is probably just one sentence followed by the reference. It is the most intense condensation of the information in this paper and forces you to be on point. 
> 
> You can have multiple alternatives. 

<%*
await tp.file.set_frontmatter({
  ...tp.frontmatter,
  updated: tp.date.now("YYYY-MM-DD HH:mm:ss")
});
%>

### Aim of Paper
-

#### Key insights
-



{PDF}