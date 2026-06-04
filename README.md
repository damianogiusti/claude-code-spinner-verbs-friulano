# Claude Code Spinner Verbs — Furlan 🌾

*Intant bundi.* Mentre Claude pensa, tanto vale che parli come un friulano.

Questo repo contiene due set di spinner verbs per Claude Code ispirati al friulano e alla parlata nordestina di Udine e Pordenone.

---

## Le due varianti

### `spinner-verbs-furlan.json` — friulano autentico

Gerundi in friulano puro. Se conosci la lingua, ogni voce ti sembrerà familiare:

```
Cjatant...        Fasint sù...      Intant bundi...
Lant indenant...  Metint dongje...  Vin e amîs, un paradîs...
```

### `spinner-verbs-furlan-italianizzat.json` — italianizzato

La stessa roba tradotta letteralmente parola-per-parola dal friulano stretto in italiano. Il friulano usa particelle direzionali separate (`sù`, `jù`, `fûr`, `dongje`, `daûr`) e costruzioni verbali che non esistono in italiano. Il risultato sono gerundi e frasi che *non esistono* ma si capiscono benissimo — e ti fanno sorridere.

```
Chiatando...              Chiapando...
Facendo su...             Mettendo vicino...
Stando dietro...          Buttando giù...
Intanto buongiorno...     Tutto bene, tutto bene...
Il farò è fratello del non fare mai...
```

E l'immancabile serie **combinare**, iconica della parlata di Pordenone e Udine bassa:

```
Combinando...     Sto combinando...    Combinandola...
Combinando su...  Cosa combino...      Combinando roba...
```

---

## Installazione

Hai due strade.

**Quick & dirty** — incolla in `~/.claude/settings.json`:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["..."]
  }
}
```

**Più pulita** — file dedicato + alias:

```bash
cp spinner-verbs-furlan-italianizzat.json ~/.claude/spinner-verbs-furlan-italianizzat.json
```

Nel tuo `.zshrc` o `.bashrc`:

```bash
alias claude='claude --settings ~/.claude/spinner-verbs-furlan-italianizzat.json'
```

Riavvia Claude Code. Versione minima richiesta: **2.1.23**.

---

## Piccolo glossario

| Friulano | Italianizzato | Significato |
|---|---|---|
| Cjatant | Chiatando | Trovando (`cjatâ` = trovare) |
| Cjapant | Chiapando | Prendendo (`cjapâ` = afferrare) |
| Jemplant | Jemplando | Riempiendo |
| Fasint | Fasendo | Facendo (irregolare) |
| Stant daûr | Stando dietro | Seguendo / tenendo il passo |
| Metint dongje | Mettendo vicino | Mettendo insieme |
| Intant bundi | Intanto buongiorno | Saluto friulano: si dice entrando mentre si fa altro |
| Mandi | — | Congedo tipicamente friulano, da *in manus Dei* |
| Tiliment | Tagliamento | Il fiume simbolo del Friuli |

---

## Ispirazione

[claude-code-spinner-verbs-sicilian](https://github.com/acadevmy/claude-code-spinner-verbs-sicilian) di acadevmy · articolo originale di [Daniel Miessler](https://danielmiessler.com/blog/customized-spinner-verbs-in-claude-code)

---

MIT License
