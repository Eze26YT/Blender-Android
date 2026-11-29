# Blender Android

Proyecto independiente para construir y probar una versión Android nativa de Blender para dispositivos ARM64.

## Estado

En preparación. Este repositorio contiene la automatización y documentación del proyecto; no contiene todavía un APK compilado.

## Base técnica

- Proyecto fuente: [Blender](https://projects.blender.org/blender/blender)
- Rama de trabajo: `android`
- ABI objetivo: `arm64-v8a`
- Herramientas: Android NDK, CMake, Ninja, Java/Gradle y Git
- Dispositivo de prueba inicial: Samsung Galaxy A16

## Compilación oficial

Las instrucciones de Blender indican este flujo en Linux/macOS:

1. Obtener el código fuente y cambiar a la rama `android`.
2. Ejecutar `make update` para obtener las bibliotecas Android precompiladas/submódulos.
3. Ejecutar `make android release ninja ccache` para generar el árbol de compilación y el binario Android.
4. Dentro de `build_android_release`, ejecutar `ninja gradle_assemble` para construir el APK.

Referencia: [Android Build Instructions](https://notes.blender.org/s/NCSKv4Bvvy).

## Advertencias

- El soporte Android de Blender está en desarrollo experimental; no es una versión estable oficial.
- Compilar Blender requiere bastante almacenamiento, memoria y tiempo. La disponibilidad de recursos del runner de GitHub Actions debe verificarse antes de prometer una compilación completa.
- Un APK que compile todavía debe instalarse y probarse en un dispositivo real.
- La compatibilidad gráfica, la interfaz táctil, el acceso a archivos y las funciones de Blender deben validarse por separado.

## Licencia

Blender está licenciado principalmente bajo GNU GPL v3. Consulta los archivos de licencia del proyecto original y conserva los avisos de copyright y atribución al redistribuir cualquier compilación.
