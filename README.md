# Herramientas PDF (Android)
1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta (incluida .github).
2. Ve a la pestaña Actions > Build APK y espera a que termine (unos 5 min).
3. Abre la ejecución y descarga el artefacto PdfDiv (zip con app-debug.apk).
4. Copia el APK al móvil e instálalo (permite instalar apps de origen desconocido).

Compilar en tu PC: npm install && npm run prep && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug
