# Autofix Torcatori Premium GLM

Versiune statica inspirata din proiectul `workspace-414c7527-0312-4622-89a6-f1047e8aaa7a`, pregatita pentru GitHub Pages.

Nu contine Next.js, API routes, Prisma, baza de date, `.env`, Grav sau PHP. Este doar HTML, CSS, JavaScript si imagini.

## Publicare pe GitHub Pages

1. Creeaza un repository nou pe GitHub.
2. Urca toate fisierele din acest folder in root-ul repository-ului.
3. Mergi la `Settings` -> `Pages`.
4. Alege `Deploy from a branch`.
5. Selecteaza branch-ul `main` si folderul `/root`.
6. Apasa `Save`.

Linkul va fi de forma:

```text
https://username.github.io/nume-repository/
```

## Structura

- `index.html` - pagina statica
- `styles.css` - design responsive
- `script.js` - meniu, reveal animations, FAQ, sticky call
- `assets/` - imagini si logo
- `.nojekyll` - servire directa pe GitHub Pages

## Pentru conversie ulterioara in Grav

Sectiunile sunt separate clar in HTML: hero, servicii, atelier, proces, galerie, pachete, recenzii, FAQ, contact. Continutul poate fi mutat ulterior in frontmatter/YAML pentru o tema Grav.
