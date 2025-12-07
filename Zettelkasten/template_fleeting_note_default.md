---
type: fleeting
zettel-type: atomic
created: {{date}} {{time}}
process_by: {{date+1d}}
source: 
status: inbox # inbox, processing, resolved
tags: [fleeting]
---

<%* 
<!-- ATENÇÃO! Antes da implantação, ajustar os diretórios base do tipo de artefato -->

const DIRECTORY = "0 - Zettelkasten/"
const BASE_NEW_FILENAME = "FleetingNote"

let id = 1
let now = moment().format("YYYY-MM-DD-HHmmss");
let filename = BASE_NEW_FILENAME + " - " + now
while (await tp.file.exists(DIRECTORY + filename + ".md")) {
    now = moment().format("YYYY-MM-DD-HHmmss");
    filename = BASE_NEW_FILENAME + " - " + now
}

const NEW_PATH = DIRECTORY + filename
await tp.file.rename(filename)
await tp.file.move(NEW_PATH)
-%>

# 📘 Fleeting Note — {{title}}

# ✨ Fleeting Note  
> Nota rápida e descartável — transformar em Literature ou Permanent Note se for relevante.

## 🧩 Ideia / Observação
- 

## 🔗 Source
- 

## ❓ Dúvida ou Insight
- 

## 📍 Situação em que ocorreu
- 

## 🔄 Próximos Passos
- [ ] Revisar esta nota nas próximas 24–48h  
- [ ] Transformar em Literature Note ou Permanent Note (se fizer sentido)