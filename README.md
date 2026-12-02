# Microbiology MCQ Bank

بانکی پرسیاری مایکرۆبایۆلۆجی بۆ ڕاهێنان

Interactive multiple-choice practice for microbiology: 273 questions in 9 modules. Each module lists the lecture PDF it was based on.

**Live site:** `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## Project structure

| File | What it does |
|------|--------------|
| `index.html` | Main page (this is the file GitHub Pages opens) |
| `style.css` | Design and layout |
| `app.js` | Quiz logic: modules, answers, saved progress |
| `questions.js` | All the questions, one per line |
| `README.md` | This file |

All files sit in the repository root (no folders), so they can be uploaded together from a phone. Keep them in the same place.

## Modules

| # | Module | Questions |
|---|--------|-----------|
| 1 | General microbiology | 40 |
| 2 | Growth requirements, pathogenicity and normal flora | 32 |
| 3 | Antibiotics, resistance and susceptibility testing | 33 |
| 4 | Staphylococcus | 25 |
| 5 | Streptococcus and Enterococcus | 27 |
| 6 | Gram-positive bacilli | 28 |
| 7 | Enterobacteriaceae / enteric Gram-negative rods | 42 |
| 8 | Pseudomonas and Acinetobacter | 22 |
| 9 | Vibrio | 24 |

## Publish on GitHub Pages

1. Upload all the files to a **Public** repository
2. Open **Settings → Pages**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and press **Save**
3. After a minute or two the site is live at the address above

## Add or edit questions

Edit `questions.js` only. Every question is one line inside its module:

```json
{"p":"3","q":"Question text?","o":["Option A","Option B","Option C","Option D"],"a":0,"why":"Short explanation."}
```

- `p`: source page
- `q`: question
- `o`: the 4 options
- `a`: index of the correct option (0 = first)
- `why`: explanation
