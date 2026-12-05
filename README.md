# Aplicacions web

Pàgina principal que reuneix totes les aplicacions web del projecte. Mostra una quadrícula d'icones; cada icona porta directament a l'app corresponent, allotjada a GitHub Pages.

## Estructura

```
index.html      Pàgina principal (quadrícula d'icones)
icons/          Icones SVG de cada app (reutilitzables a les capçaleres)
README.md       Aquest arxiu
```

## Com publicar-la

1. Crea un repositori a GitHub (per exemple `EL-TEU-USUARI.github.io` per tenir-la com a pàgina principal).
2. Puja-hi `index.html`, la carpeta `icons/` i aquest `README.md`.
3. A *Settings → Pages*, activa la publicació des de la branca principal.

## Com afegir o canviar una app

Obre `index.html` i edita la llista `apps` dins de l'etiqueta `<script>`:

- `nom`: text que es mostra sota la icona.
- `icona`: ruta de la imatge a la carpeta `icons/`.
- `url`: adreça de l'app a GitHub Pages.

## Icones

Són arxius SVG de 256×256 amb cantonades arrodonides. Es poden fer servir com a imatge a la capçalera de cada web.

---

Autoria: Albert Saragossa Alòs
