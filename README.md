# ÉTHER — A Private Sound Universe

Reproductor musical local para navegador, listo para publicarse con GitHub Pages.

## Publicarlo

1. Crea un repositorio nuevo en GitHub, por ejemplo `ether-player`.
2. Sube `index.html` a la raíz del repositorio.
3. Entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
6. Cuando termine la publicación, GitHub mostrará la dirección de tu sitio en esa sección.

## Uso

Abre la página publicada en un navegador compatible y añade tus archivos de audio desde el dispositivo.

## Importante

- Es una web estática: no necesita servidor propio ni proceso de compilación.
- Los audios se guardan localmente en el navegador mediante IndexedDB; no se suben a GitHub.
- La lectura de metadatos y carátulas depende de una librería JavaScript cargada desde un CDN, así que esa función requiere conexión a internet.
- La biblioteca no se sincroniza entre dispositivos o navegadores. Si borras los datos del sitio o del navegador, puedes perder lo guardado.
- La reproducción requiere que selecciones tus propios archivos de audio.
