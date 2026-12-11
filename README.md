<!-- README.md — repo de la página de equipos de Empresa Venecia (GitHub Pages)
     Lumi · 202612111318 · pedido del Demiurgo: publicar la página de equipos con contraseña.
     Este repo se arma desde la bóveda: archivos/herramientas/empresa.venecia/equipos/publicar/ (ver su README). -->
# venecia.equipos

Página privada, cifrada con [StatiCrypt](https://github.com/robinmoisson/staticrypt) (AES-256, se descifra en el navegador).
Sin la contraseña solo se ve el formulario.

- `index.html` — la página entera (datos, fotos y PDFs incrustados), cifrada.
- No editar aquí: se regenera en la bóveda con `bash cifrar.sh /tmp/venecia.equipos` y luego commit + push.
