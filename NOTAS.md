# Notas de este fork

Este es un fork personal de
[v-n7k/plasma6.6-desktopindicator-gnome](https://github.com/v-n7k/plasma6.6-desktopindicator-gnome)
(NakDI, ver `README.md` para la descripción del proyecto original). El
`README.md` de esta carpeta es el del autor original, sin tocar.

## Qué cambia en la rama `fix-scroll-and-qdbus6`

- **Fix de scroll**: el scroll sobre el paginador no cambiaba de
  escritorio virtual correctamente.
- **Fix de `qdbus`/`qdbus6`**: el widget invocaba `qdbus` a secas,
  que no existe en sistemas donde el binario se llama `qdbus6` (como
  CachyOS/Arch) — se agregó un fallback automático que prueba ambos.
- **Clic central** agrega un escritorio virtual nuevo, **Ctrl+clic**
  quita el actual.
- **Traducción al español**.

## Estado

PR abierto contra el repo original:
[v-n7k/plasma6.6-desktopindicator-gnome#1](https://github.com/v-n7k/plasma6.6-desktopindicator-gnome/pull/1).
