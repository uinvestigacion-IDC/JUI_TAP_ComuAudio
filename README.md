# Plan del TAP · Comunicación Audiovisual · IDC

Generador web del Plan del Trabajo de Aplicación Profesional (TAP) del Programa de Estudios de Comunicación Audiovisual, sobre la plantilla institucional `PLANTILLA_TAP_Comunicacion_Audiovisual_2027-I.dotx`.

## Archivos

| Archivo | Función |
|---|---|
| `index.html` | Página completa: guía del Manual del TAP (Partes I a VIII) y formulario de 17 campos. Funciona sin conexión salvo las fuentes y Bootstrap. |
| `sw.js` | Service worker (caché `idc-tap-ca-v1`). Solo se registra por http(s). |
| `manifest.webmanifest` | Manifiesto de la aplicación instalable. |
| `icon-192.png`, `icon-512.png` | Iconos. |

## Formulario

- 17 campos con ayuda emergente («?») en cada uno.
- Simulador: 100 casos ficticios, 20 por línea CA-L1 a CA-L5.
- Máximo dos integrantes (RVM N.° 049-2022-MINEDU, 15.2.1).
- Botones: «Editar en LaTeX y convertir a Word», «Descargar la plantilla en blanco (Word)», «Limpiar formulario».
- El Word se arma sobre la plantilla institucional y conserva sus estilos, colores, encabezados y pies. Al abrirlo, Word pregunta si desea actualizar los campos: responder «Sí» actualiza el índice.
- El editor LaTeX tiene un bloque de datos (`INICIO DE DATOS … FIN DE DATOS`). «Convertir a Word» lee ese bloque. El paquete .zip trae `plan-tap.tex`, `LEEME.txt` y `logo-idc.jpg`; compila con pdfLaTeX u Overleaf.
- Borrador y avance de los checklists se guardan en el navegador (`idc_tap_ca_borrador_v1`, `idc_tap_ca_checklists_v1`).

## Cambios aplicados a la plantilla al generar

- Índice y título del Plan: «PLAN DEL PROYECTO DE APLICACIÓN PROFESIONAL» → «PLAN DEL TRABAJO DE APLICACIÓN PROFESIONAL (TAP)» (también en la entrada del índice).

- «PLAN DEL PROYECTO DE APLICACIÓN PROFESIONAL» → «PLAN DEL TRABAJO DE APLICACIÓN PROFESIONAL (TAP)».
- «Plan del PAP» → «Plan del TAP»; «Guía PAP 2026» → «Manual del TAP 2026».
- Apartado 10: «Normas APA 7.ª edición… cinco (10) años (2016–2026)» → formato autor-fecha ISO 690:2021 del Manual, antigüedad máxima de cinco (5) años salvo clásicos.

## Publicación

GitHub Pages o cualquier servidor http(s): subir los cinco archivos a la misma carpeta.
