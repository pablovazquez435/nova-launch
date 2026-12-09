NOVA LAUNCHER 0.1 — PROYECTO INICIAL

Qué incluye:
- Interfaz HTML oscura y sencilla.
- Botón para elegir aplicaciones instaladas mediante un selector nativo de Android.
- Guarda las aplicaciones elegidas.
- Abre la aplicación seleccionada.
- Controles enfocables para navegación con control remoto.
- Actividad declarada como HOME para que Android pueda ofrecer NOVA como pantalla de inicio.

IMPORTANTE:
Este ZIP contiene el PROYECTO FUENTE, no un APK ya compilado.
Para generar el APK hace falta compilar el proyecto con Android Studio/Gradle en un entorno compatible.
No se puede instalar este ZIP directamente.

Estructura:
- app/src/main/assets/index.html: interfaz y lógica HTML/JavaScript.
- app/src/main/java/com/nova/launcher/MainActivity.java: puente nativo Android.
- app/src/main/AndroidManifest.xml: permisos de visibilidad de apps e inicio HOME.

Primera versión:
- El selector lista aplicaciones que Android expone como actividades de inicio.
- Algunas apps del sistema/TV pueden no aparecer si no ofrecen una actividad de inicio.
- Al instalar, Android puede preguntar qué aplicación usar como pantalla de inicio. Elegí NOVA solo si querés probarlo como launcher; podés volver al launcher anterior desde Ajustes.

Proyecto preparado con Java y WebView. No requiere Sketchware.


COMPILAR CON GITHUB ACTIONS (SIN PC):
1. En GitHub, crea un repositorio nuevo (por ejemplo: nova-launcher).
2. Sube TODO el contenido de este ZIP al repositorio, incluida la carpeta oculta .github/workflows.
3. Abre la pestaña Actions del repositorio.
4. Si GitHub pide habilitar Actions, aceptá.
5. Ejecutá "Build NOVA APK" con Run workflow, o subí un cambio a la rama main para que se ejecute automáticamente.
6. Cuando termine, abrí la ejecución y descargá el artefacto "NOVA-debug-APK".
7. Extraé el ZIP descargado: adentro estará app-debug.apk.

La compilación se realiza en los servidores de GitHub. El APK debug sirve para instalar y probar; no es una versión firmada para publicar en Play Store.
