# Pécs – János utca · Ingatlan weboldal

Egyoldalas, önálló HTML-fájl. Nincs build eszköz, nincs szerver szükséges – egyszerűen nyissa meg a `index.html` fájlt böngészőben, vagy töltse fel egy tárhelyre.

---

## Képek cseréje

Tegye a fotókat az `images/` mappába, a következő neveken:

| Fájlnév | Tartalom |
|---|---|
| `foter.jpg` | Főkép (hero + galéria 1. képe) |
| `nappali.jpg` | Nappali–étkező–konyha |
| `haloszoba.jpg` | Hálószoba |
| `konyha.jpg` | Konyha közelkép |
| `furdo.jpg` | Fürdőszoba |
| `terasz.jpg` | Terasz |
| `udvar.jpg` | Közös udvar |
| `tarlolo.jpg` | Saját tároló |

**Ajánlott méret:** legalább 1600 × 1067 px (3:2 arány), JPEG, max. ~300 KB/kép (ImageOptim / Squoosh segítségével tömörítve).

A hero háttérkép az `images/foter.jpg` fájlt veszi. Ha más fájlnevet szeretne használni, a CSS-ben keresse meg ezt a sort és módosítsa:

```css
background: url('./images/foter.jpg') center / cover no-repeat;
```

---

## Kapcsolati adatok beállítása

Keresse meg a következő placeholder értékeket az `index.html`-ben és cserélje le:

| Placeholder | Mit írjon ide |
|---|---|
| `[TELEFON]` | pl. `+36 30 123 4567` |
| `[EMAIL]` | pl. `info@pelda.hu` |

Két helyen szerepelnek: a kapcsolati linkekben (`href="tel:..."` és `href="mailto:..."`) és a megjelenített szövegben. Mindkét előfordulást cserélje le.

---

## Canonical URL és Open Graph

A `<head>`-ben cserélje le ezt:

```
https://CSERE-RA-A-SAJAT-URL.hu
```

…a weboldal valódi URL-jére (pl. `https://janositca-pecs.hu`). Ez háromszor szerepel:
- `<link rel="canonical">`
- `<meta property="og:url">`
- A JSON-LD `"url"` mezőjében

---

## Google Maps embed frissítése

Az aktuális térkép egy általános query-alapú embed, ami egyes böngészőkben figyelmeztető üzenetet jeleníthet meg. Javasolt saját embed kód generálása:

1. Nyissa meg: **https://www.google.com/maps**
2. Keresse meg a pontos helyszínt
3. Kattintson: **Megosztás → Térkép beágyazása → HTML másolása**
4. Cserélje le az `index.html`-ben lévő `<iframe src="...">` sort a kapott kódra

---

## Egyéb testreszabás

**Ár módosítása** – keresse meg a `49,99 M Ft` szöveget (3 helyen szerepel: highlights sáv, befektetési kártya, lábléc), és a JSON-LD `"price": "49990000"` mezőt.

**Cím módosítása** – keresse meg a `János utca` szöveget.

**Szín** – az `--accent` CSS változó (`#B5714F`) adja az egész oldal terrakotta akcentszínét. Egyszerre átírható a `:root` blokkban.

**Google Fonts** – ha offline használatot szeretne, töltse le a `Playfair Display` és `Inter` fontokat, és a két `<link>` sort cserélje le lokális `@font-face` definíciókra.

---

## Tárhelyre töltés

Az oldal egyetlen fájlból áll (`index.html`) + az `images/` mappából. Egyszerű statikus tárhelyre (pl. Netlify Drop, GitHub Pages, NFS, cPanel) közvetlenül feltölthető, semmilyen szerver oldali konfiguráció nem szükséges.
