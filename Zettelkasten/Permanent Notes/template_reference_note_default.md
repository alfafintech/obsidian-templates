---
type: reference-note
zettel_id: <% "RN"+tp.date.now("YYYYMMDDHHmmss") %>
created: {{date}} {{time}}
authors: "@"
title: ""
year: ""
publisher: ""
source_type: paper # paper, book, artigo científico, website, dataset, relatório, news técnica, preprint, PDF, aula, vídeo técnico



tags: [literature-note, zettelkasten, reference, citation]
reference_id: ""  # DOI, ISBN, arXiv ID, URL curta
link: ""
---

# 🔖 Reference Note — {{title}}

## 📚 Dados da Referência
- **Autor(es):**  
- **Ano:**  
- **Tipo:**  
- **Identificador (DOI/ISBN/arXiv):**  
- **Link:**  
<%* 
<!-- ATENÇÃO! Antes da implantação, ajustar os diretórios base do tipo de artefato -->
const DIRECTORY = "0 - Zettelkasten/Permanent Notes/Reference Notes/"
const BASE_NEW_FILENAME = "RN"


let now = tp.date.now("YYYY.MM.DD.HH.mm.ss")
let filename = BASE_NEW_FILENAME + "-" + now
while (await tp.file.exists(DIRECTORY + filename + ".md")) {
    now = Math.floor(Date.now() / 1000); 
    filename = BASE_NEW_FILENAME + " - " + now
}

const NEW_PATH = DIRECTORY + filename
await tp.file.rename(filename)
await tp.file.move(NEW_PATH)
-%>
## 📝 Resumo Curto (máx. 3–4 linhas)
- 

## 🧩 Pontos Importantes
- 

## 🌐 Área / Tema Relacionado
- 

## 🔗 Notas Conectadas
- [[Literature Note XYZ]]
- [[Permanent Note XYZ]]

