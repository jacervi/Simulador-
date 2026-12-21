# Loring P92S - app Android

Proyecto Android (WebView a pantalla completa, apaisado, sin internet).
Todo el simulador esta en app/src/main/assets/index.html (+ three.min.js).

## Opcion A: Android Studio (PC)
1. Abre esta carpeta en Android Studio (File > Open).
2. Espera a que sincronice Gradle (JDK 17).
3. Build > Build APK(s). El APK queda en app/build/outputs/apk/debug/app-debug.apk.

## Opcion B: GitHub Actions (sin instalar nada)
1. Crea un repositorio en GitHub y sube TODO el contenido de esta carpeta (incluida .github).
2. Pestana Actions > "Build APK" > Run workflow.
3. Al terminar, descarga el artefacto LoringSim-apk (contiene app-debug.apk).

## Instalar en el movil
Copia el APK al telefono y abrelo; permite "instalar apps desconocidas" si lo pide.
