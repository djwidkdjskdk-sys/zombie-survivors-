ZOMBIE SURVIVORS - LISTO PARA GENERAR APK

1. En GitHub crea un repositorio nuevo llamado zombie-survivors.
2. Sube TODOS los archivos y carpetas de este paquete, incluyendo .github/workflows/apk.yml.
   Si no ves .github, activa mostrar archivos ocultos o crea la ruta manualmente.
3. En GitHub abre la pestaña Actions.
4. Elige "Crear APK" y toca "Run workflow".
5. Espera que termine con estado verde, abre la ejecución y baja el Artifact "zombie-survivors-apk".
6. Extrae el archivo descargado y abre app-debug.apk para instalarlo.

No se puede compilar directamente aquí porque este entorno no tiene Android SDK/Gradle instalado.
El APK se compila automáticamente en GitHub Actions (servidores de GitHub).
