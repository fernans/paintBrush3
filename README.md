# paintBrush3

Interactive digital painting application written in ActionScript 3 for Adobe Flash, intended for touchscreen/kiosk use: it paints brush strokes, stencils and backgrounds on a large canvas and can save snapshots or e-mail them through an external SMTP helper. This repository preserves the original Flash source (`PaintBrush.fla`, `.as` files), exported SWF/EXE builds, configuration variants and the accompanying artwork. Prepared for publication by Fernans.

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

For security reasons, some parts of the project may have been edited or removed (for example, credentials in the e-mail configuration files and personal data in the log files). A nested copy of an older sibling project (`old_estable/`) is excluded through `.gitignore`.

## Requirements / How to run

- Language: ActionScript 3 (AS3); authoring file `PaintBrush.fla` (Adobe Flash Professional / Animate).
- Libraries bundled in the repository: `as3corelib.swc`, `coreAS3Definitions.swc`, `greensock.swc`, `NorthcodeAS3Lib.swc`.
- Target environment: Windows; `PaintBrush.exe` and `PaintBrush3.42.exe` were packaged with SWF Studio (Northcode) using `PaintBrush.spf`.
- No command-line build is required: open `PaintBrush.fla` in the Flash IDE, select one of the `*_config.xml` files as runtime configuration and publish/test the SWF; regenerate the EXE with SWF Studio if needed.
- The optional e-mail feature relies on the external BLAT/SMTP utilities documented in `docs/smtp`; credentials in those sample configurations are anonymized placeholders.

## Disclaimer

This software is provided "as is", without warranty of any kind. No liability is accepted for any errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

---

# paintBrush3 (español)

Aplicación interactiva de pintura digital escrita en ActionScript 3 para Adobe Flash, pensada para pantallas táctiles/kiosco: dibuja trazos, plantillas y fondos sobre un lienzo de gran formato y permite guardar capturas o enviarlas por correo mediante un utilitario SMTP externo. Este repositorio conserva el código fuente Flash original (`PaintBrush.fla`, archivos `.as`), las versiones SWF/EXE exportadas, las distintas configuraciones y los recursos gráficos. Preparado para su publicación por Fernans.

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas (por ejemplo, credenciales en los archivos de configuración de correo y datos personales en los archivos de registro). Una copia anidada de un proyecto hermano antiguo (`old_estable/`) se excluye mediante `.gitignore`.

## Requisitos / Cómo ejecutar

- Lenguaje: ActionScript 3 (AS3); archivo de autoría `PaintBrush.fla` (Adobe Flash Professional / Animate).
- Librerías incluidas en el repositorio: `as3corelib.swc`, `coreAS3Definitions.swc`, `greensock.swc`, `NorthcodeAS3Lib.swc`.
- Entorno de destino: Windows; `PaintBrush.exe` y `PaintBrush3.42.exe` se empaquetaron con SWF Studio (Northcode) mediante `PaintBrush.spf`.
- No se requiere compilación por línea de comandos: abrir `PaintBrush.fla` en el IDE de Flash, seleccionar uno de los archivos `*_config.xml` como configuración en ejecución y publicar/probar el SWF; regenerar el EXE con SWF Studio si es necesario.
- La función opcional de correo se apoya en las utilidades BLAT/SMTP documentadas en `docs/smtp`; las credenciales de esas configuraciones de ejemplo están anonimizadas.

## Aviso

El software se proporciona «tal cual», sin ningún tipo de garantía. No se acepta responsabilidad alguna por los errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).
