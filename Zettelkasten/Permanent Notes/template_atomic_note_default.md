---
type: zettel-atomic
zettel_id: {{date:YYMMDDHHmm}}
id: <% tp.date.now("YYYYMMDDHHmmss") %>
created: {{date}} {{time}}
tags: [zettel, atomic]
links_in: []
links_out: []
---

# 🔸 Zettel Atômico — {{title}}
<%* 
<!-- ATENÇÃO! Antes da implantação, ajustar os diretórios base do tipo de artefato -->
const DIRECTORY = "0 - Zettelkasten/Permanent Notes/Atomic Notes/"
const BASE_NEW_FILENAME = "A"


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


## 💡 Ideia Central (1 ideia por nota)
> Idéia central

## 🧠 My words (Explicação com Minhas Palavras)
- 

## 🎯 Por que esta ideia importa?
- 

## 🔗 Conexões Outgoing (para conceitos derivados)
- [[Zettel-...]]

## 🔗 Conexões Inbound (quem aponta para esta nota)
> Preenchido automaticamente conforme o Obsidian cria backlinks

## 📚 Origem (Opcional)
- Fonte direta: [[Reference Note]]  
- Literatura associada: [[Literature Note]]

## 📈 Aplicação em Engenharia Financeira / QML / Trading
- 

