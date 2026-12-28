# Registro de Certificados de Defunción

[![Licencia MIT](.github/badges/licencia-mit.svg)](LICENSE)
![Google Apps Script](.github/badges/google-apps-script.svg)
![Sin dependencias](.github/badges/sin-dependencias.svg)

Herramienta para llevar el control de los certificados de defunción que llegan al archivo clínico con las historias de Hospitalización y Emergencia, y de los envíos de sus copias escaneadas por correo institucional.

Registra cada certificado con un nombre de PDF estandarizado, y prepara el correo de envío con un código único que queda en el correo y en la hoja. Funciona con Google Sheets y Apps Script, sin instalar software.

> [!NOTE]
> Recién implementado (noviembre de 2026). No es un desarrollo oficial de ninguna institución.

## Contenido

- [Cómo funciona](#cómo-funciona)
- [Qué hace](#qué-hace)
- [Hojas](#hojas)
- [Instalación](#instalación)
- [Uso](#uso)
- [Arquitectura](#arquitectura)
- [Estructura](#estructura)
- [Versiones](#versiones)
- [Datos](#datos)
- [Caso de estudio](#caso-de-estudio)
- [Licencia](#licencia)

## Cómo funciona

```mermaid
flowchart LR
    A[Llega la historia<br>con el certificado] --> B[Copia física<br>con cargo firmado]
    A --> C[Escanear y registrar<br>en Certificados]
    C --> D{¿Alguien pide<br>una copia?}
    D -- Sí --> E[Preparar correo<br>con código de envío]
    E --> F[Enviar por correo<br>institucional]
    F --> G[Queda anotado<br>en Envíos]
```

1. Cada certificado (o informe de defunción) se escanea y se registra en la hoja Certificados, que genera el nombre del PDF.
2. Cuando un médico o un área pide copias, se seleccionan las filas y el diálogo arma el correo con un código único (`ENV-2026-0001`).
3. El envío se hace solo por correo institucional, con copia al correo de la unidad y a la jefatura, y queda anotado en la hoja Envíos.

## Qué hace

- Completa la fecha de recepción al escribir el DNI.
- Genera el nombre del PDF sin tildes ni Ñ: `APELLIDOS-NOMBRES_HC_DNI_AAAA-MM-DD` (fecha de fallecimiento; la extensión `.pdf` la agrega el escáner).
- Asigna un código de envío correlativo por año y evita códigos duplicados cuando registran varias personas a la vez.
- Arma el asunto y el cuerpo del correo a partir de los certificados seleccionados, agrupados por fecha de fallecimiento, y de los datos del pedido.
- Prepara el envío diario a Epidemiología con los certificados recibidos en una fecha, agrupados por fecha de fallecimiento y sin seleccionar filas; si ese día no hubo certificados, no deja enviar nada.
- Crea el borrador en el Gmail de quien envía, con su firma configurada en Gmail.
- Recuerda a los solicitantes: el que se registra una vez completa solo su área y su correo la próxima vez.
- Cuenta en el Resumen los certificados recibidos por tipo y origen, los escaneados, los entregados y los correos enviados de cualquier mes.
- Permite copiar el nombre del PDF con un botón aunque el archivo no deje copiar ni descargar a los editores.
- Protege las hojas de configuración y avisa antes de editar a mano las hojas que llena el diálogo.

## Hojas

| Hoja | Contenido | Se edita a mano |
| --- | --- | --- |
| Instrucciones | Pasos de uso y reglas | No |
| Certificados | Un registro por certificado recibido | Sí |
| Envíos | Un registro por certificado enviado, con su código de envío | Solo para corregir errores |
| Solicitantes | Médicos o áreas que piden copias, con su correo | Solo para corregir errores |
| Resumen | Totales del mes elegido | Solo el mes y el año |
| Listas | Opciones de las listas desplegables y correos de CC | Solo el propietario |

## Instalación

1. Crear una hoja de Google Sheets en blanco con la cuenta que será propietaria.
2. En <kbd>Extensiones</kbd> → <kbd>Apps Script</kbd>, pegar [`src/Codigo.gs`](src/Codigo.gs) en `Código.gs` y crear un archivo HTML llamado `Correo` con el contenido de [`src/Correo.html`](src/Correo.html).
3. En <kbd>Servicios</kbd>, agregar **Gmail API** (identificador `Gmail`). Se usa para poner la firma en el borrador.
4. Ejecutar la función `configurar` desde el editor: crea las seis hojas. Solo funciona con la hoja vacía.
5. En la hoja Listas, escribir el personal del área, los dos correos de CC y, en H4, el destinatario del envío diario tal como figura en Solicitantes.

<details>
<summary>Alternativa: subir el código con clasp</summary>

Con [clasp](https://github.com/google/clasp) instalado y la sesión iniciada, crear un `.clasp.json` con el ID del script y `"rootDir": "src"`, y luego:

```bash
clasp push
```

`.clasp.json` está en `.gitignore`: no se sube al repositorio.

</details>

<details>
<summary>Permisos que solicita el script</summary>

La primera vez, Google pide a cada persona autorizar el script. Los necesita para:

- leer y escribir la hoja de cálculo;
- crear el borrador del correo en el Gmail de quien envía;
- leer la firma de Gmail de quien envía.

En la pantalla de permisos hay que marcar **Seleccionar todo** y pulsar **Continuar**; sin los permisos de Gmail no se puede crear el borrador.

</details>

## Uso

Todo se hace desde el menú <kbd>Registro</kbd> de la hoja:

| Opción | Qué hace |
| --- | --- |
| Nuevo certificado | Lleva a la primera fila libre de Certificados |
| Copiar nombre del PDF | Muestra el nombre del PDF de las filas seleccionadas con un botón para copiarlo |
| Preparar correo de envío | Abre el diálogo con los certificados seleccionados |
| Envío diario a Epidemiología | Abre el diálogo con los certificados recibidos en la fecha elegida (por defecto, hoy), para el destinatario de Listas!H4 |
| Ver envíos | Lleva a la primera fila libre de Envíos |

En el diálogo, completar el solicitante, el medio y la fecha del pedido, el correo de destino y quién envía. El botón principal avanza en dos pasos:

1. <kbd>1. Crear borrador en Gmail</kbd>: deja el correo en Borradores y bloquea los datos del pedido.
2. Adjuntar en Gmail los PDF que lista el diálogo y enviar.
3. <kbd>2. Registrar envío</kbd>: anota el envío y cierra el diálogo.

La vista previa del correo está plegada; ahí se puede copiar cada parte si Gmail falla.

<img src="docs/dialogo-paso1.png" alt="Diálogo para preparar el correo de envío, paso 1 de 2" width="620">

Las capturas usan datos ficticios. Se regeneran con `python docs/capturas/generar.py`, que carga el diálogo real de `src/Correo.html`.

> [!TIP]
> Para ubicar un envío, busque su código en la hoja Envíos o en el correo enviado.

## Arquitectura

[![Personas, hoja de cálculo, script, diálogo de envío y Gmail](docs/arquitectura/1-uso-del-registro.png)](docs/arquitectura/1-uso-del-registro.png)

| Diagrama | Qué responde |
| --- | --- |
| [Uso del registro](docs/arquitectura/1-uso-del-registro.png) | Qué partes tiene y qué ocurre al usarlo (C4, contenedores) |
| [Desarrollo y publicación](docs/arquitectura/2-publicacion.png) | Cómo llega un cambio a la hoja en uso |

Se editan en [`arquitectura.drawio`](docs/arquitectura/arquitectura.drawio), una página por diagrama.

## Estructura

```text
.
├── src
│   ├── Codigo.gs          Menú, registro de envíos, borrador en Gmail y configuración inicial
│   ├── Correo.html        Diálogo para preparar el correo de envío
│   └── appsscript.json    Manifiesto de Apps Script (zona horaria, entorno y servicio de Gmail)
└── docs                   Capturas del diálogo y de la autorización (datos ficticios)
    └── capturas           Script que genera las capturas del diálogo
```

## Versiones

Se usa [versionado semántico](https://semver.org/lang/es/): `MAYOR.MENOR.PARCHE`.

| Cambio | Ejemplo | Sube |
| --- | --- | --- |
| Obliga a cambiar las hojas o los datos ya registrados | Una columna nueva en Certificados | MAYOR |
| Función nueva o cambio visible que no toca los datos | Rediseño del diálogo | MENOR |
| Corrección sin funciones nuevas | Un texto mal escrito | PARCHE |

Los cambios de cada versión están en [Releases](../../releases).

## Datos

Los certificados, envíos y solicitantes viven en la hoja y en el Drive de quien la usa; el repositorio no contiene datos.

> [!WARNING]
> Los certificados de defunción contienen datos personales y de salud. Los PDF escaneados no deben subirse aquí.

## Caso de estudio

El problema, las decisiones, los resultados y los límites de este proyecto están explicados en [su caso de estudio](https://yersongallardo.com/proyectos/registro-certificados-defuncion/), en mi sitio [yersongallardo.com](https://yersongallardo.com/).

## Licencia

[MIT](LICENSE)
