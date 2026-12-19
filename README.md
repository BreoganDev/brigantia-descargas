# BrigantIA para Windows y Linux

[Descargar la última versión de BrigantIA](https://github.com/BreoganDev/brigantia-descargas/releases/latest)

En la sección **Assets** de cada versión, elige el archivo para tu equipo.

| Sistema de 64 bits (x86-64) | Archivo | Instalación |
| --- | --- | --- |
| Windows 10 y 11 | `-setup.exe` | Abre el instalador y sigue las instrucciones. |
| Ubuntu y Debian | `.deb` | Abre el paquete con el instalador de aplicaciones. |
| Linux | `.AppImage` | Activa el permiso de ejecución en las propiedades del archivo y ábrelo. |

En Linux se necesita CPython 3.10 a 3.14. Windows incluye su propio intérprete. Para comprobar la integridad del instalador, compara su huella SHA-256 con la de `SHA256SUMS.txt` de la misma versión. Puedes calcularla con `Get-FileHash` en PowerShell o `sha256sum` en Linux.

Los archivos «Source code» que genera GitHub contienen solo la documentación de este repositorio de descargas.


## Estudio de Voz desde la versión 0.4.1

Para probar una locución sin subir una muestra, elige **Edge-TTS gratis** o **Gemini TTS**. Edge necesita conexión a internet y Gemini requiere una clave de Google AI Studio. Estos motores usan voces de catálogo.

Para clonar una voz con Fish Audio, elige un perfil autorizado. Si tu configuración anterior conserva el modelo de pago y recibes un aviso de saldo, selecciona **s2.1-pro-free** en el campo **Modelo Fish Audio**. La cuota de la API es independiente de la suscripción.

## Modo Código desde la versión 0.5.0

Elige **Código** en la barra lateral y abre la carpeta de tu proyecto. Puedes pedir una revisión, editar archivos y ejecutar pruebas. Al cambiar de carpeta se abre otra conversación.

Revisa los cambios y los comandos antes de autorizarlos. La terminal utiliza los permisos de tu cuenta y el proveedor del modelo recibe el código que consulta el agente.

Si utilizas DeepSeek V4.1 Flash en OpenRouter, puedes ajustar el razonamiento en el menú de opciones del motor.
