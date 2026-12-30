# Aguilar OCR para Windows x64

Canal oficial de versiones estables, avisos de cambios y archivos de verificación. El reconocimiento de texto en español funciona en el equipo, sin conexión a Internet.

## Instalación

En [Versiones](https://github.com/hadrielpa/AguilarOCR-Releases/releases) elige el ZIP de Windows x64 de la última versión estable. Extrae todo su contenido en una carpeta local exclusiva donde tengas permiso de escritura. Abre **AguilarOCR.exe**. Conserva los documentos fuera de la carpeta de la aplicación.

A partir de la versión 0.6.0, pulsa **Buscar actualizaciones** cuando no haya ningún lote activo. La aplicación consulta GitHub por HTTPS y pide confirmación antes de descargar e instalar. El cambio conserva las preferencias y los informes. Las versiones anteriores requieren una primera instalación manual.

## Verificación y fuentes

Cada versión incluye un manifiesto con firma Ed25519, la clave pública, huellas SHA-256 y el archivo **Fuentes** con el código correspondiente bajo AGPL v3, las dependencias de MuPDF y las instrucciones de compilación y verificación. Utiliza el archivo **Fuentes** adjunto a la versión. Los archivos automáticos «Source code» de GitHub contienen únicamente este repositorio de distribución.

En la primera instalación, contrasta la huella de la clave pública con el responsable de distribución por un canal de confianza. Las siguientes actualizaciones se verifican con la clave de la instalación existente.
