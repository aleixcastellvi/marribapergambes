# M’arriba per gambes?

Una pregunta. Una resposta. Probablement, no.

**Web:** https://marribapergambes.cat · **En castellano:** https://mellegaparagambas.com

## Provar en local

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Obre http://localhost:8000.

## Actualitzar el preu

A `index.html`, canvia els dos llocs perquè coincideixin:

1. **La calculadora:** `GAMBA` i `LANGOSTINO`, en €/kg i amb punt decimal (`11.13`).
2. **El text del peu:** busca `A 200 g per cap` i canvia el preu (amb coma, `11,13`), l’enllaç a la font, el mercat i la data.
