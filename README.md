# 📦 Centro de Distribución de APk de Pruebas

Este repositorio actúa como el servidor de almacenamiento de versiones (Releases) para la aplicación móvil.

## 🚀 Última Versión Estable
> [!TIP]
> Puedes descargar siempre la última versión directamente desde el apartado de **[Releases](https://github.com/DevMinds-Development-Group/devminds-apk-releases/releases/latest)**.

---
## 🛠 Proceso de Actualización Manual

Si vas a subir una versión de prueba manualmente, sigue estos pasos para asegurar que el sistema de actualización no se rompa:

1. **Generar el APK:** Asegúrate de que el APK esté firmado con la llave de producción (`upload-keystore.jks`).
2. **Crear Release:** Ve a [New Release](https://github.com/DevMinds-Development-Group/devminds-apk-releases/releases/new).
3. **Tag de Versión:** El Tag debe ser exactamente igual al de tu `pubspec.yaml` (ejemplo: `v1.0.5`).
4. **Adjuntar Archivo:** Sube el archivo con el nombre `app-release.apk`.
5. **Publicar:** Marca la opción "Set as the latest release".

---
© 2026 - Sistema de Gestión de Versiones De Pruebas
