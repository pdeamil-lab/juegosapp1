# Juegos Deamil – app Android

App mínima que abre https://juegos.deamil.com a pantalla completa:
- La pantalla no se apaga mientras la app está abierta.
- Guarda cookies y localStorage (el progreso de los juegos se mantiene).
- Girar el móvil no recarga la página.
- El botón "atrás" vuelve a la página anterior; en la portada manda la app al fondo en vez de cerrarla.
- Los enlaces a otras webs se abren en el navegador.

## Cómo conseguir el APK (sin instalar nada)
1. Crea una cuenta gratis en https://github.com e inicia sesión.
2. Crea un repositorio nuevo (botón "New"), por ejemplo `juegos-deamil`. Puede ser privado.
3. En el repositorio: "Add file" → "Upload files" y arrastra TODO el contenido de esta carpeta
   (incluida la carpeta oculta `.github`). Pulsa "Commit changes".
4. Ve a la pestaña "Actions": se compila solo (unos 3-4 minutos).
5. Cuando termine, el APK aparece en la sección "Releases" del repositorio → descarga `JuegosDeamil.apk` desde el móvil.
6. Ábrelo en el móvil y permite "instalar apps de origen desconocido" cuando lo pida.

## Alternativa: Android Studio
Abre esta carpeta con Android Studio y pulsa Run, o Build → Build APK(s).

Para cambiar la web, edita `HOME_URL` y `ALLOWED_DOMAIN` en
`app/src/main/java/com/deamil/juegos/MainActivity.java`.
