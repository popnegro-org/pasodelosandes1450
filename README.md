# Paso de los Andes 1450 · Mendoza Suites

Migración estática a Astro con componentes por sección. Mantiene el contenido en español, inglés y portugués, enlaces de WhatsApp, Booking.com, Google Maps, correo y teléfono, además de galería y copia del número.

## Estado de esta PR
- Arquitectura Astro y componentes: incorporados.
- Fotografías originales: **pendientes de incorporar al repositorio**; deben estar en `public/images/*.jpg` antes de publicar.
- Build, typecheck y QA visual: pendientes de ejecutar en CI/preview.

## Requisitos y comandos
- Node.js 20.3+

```bash
npm install
npm run check
npm run build
npm run preview
```

La salida estática se genera en `dist/`. Esta PR no modifica dominios ni despliega a producción.