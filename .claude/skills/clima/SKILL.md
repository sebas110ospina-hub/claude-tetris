---
name: clima
description: Obtiene el clima actual de una ciudad usando la API pública wttr.in (sin API key). Por defecto consulta Medellin, Colombia. Úsala cuando el usuario pida el clima, temperatura o pronóstico con /clima [ciudad].
---

# Clima

Consulta el clima actual de una ubicación usando `wttr.in`, un servicio público que no requiere API key.

## Uso

`/clima [ciudad]` — si no se indica ciudad, usa **Medellin, Colombia** por defecto. Ejemplos: `/clima` (Medellin), `/clima Bogota`.

## Pasos

1. Toma la ciudad de los argumentos (`args`). Si viene vacía, usa `Medellin` como ciudad por defecto (no preguntes al usuario, no uses detección por IP).
2. Ejecuta con la herramienta Bash (reemplazando espacios por `+` y escapando correctamente):

```bash
curl -s "wttr.in/<ciudad>?format=%l:+%c+%t+(sensacion+%f)+humedad+%h+viento+%w&lang=es"
```

   Ejemplo real:

```bash
curl -s "wttr.in/Medellin?format=%l:+%c+%t+(sensacion+%f)+humedad+%h+viento+%w&lang=es"
```

3. Si el usuario pide más detalle (pronóstico de varios días), usa el formato completo sin `format=`:

```bash
curl -s "wttr.in/<ciudad>?lang=es"
```

   (esto devuelve un reporte ASCII de 3 días; añade `&T` si el terminal no soporta color, o usa el bash tool tal cual ya que no soporta ANSI — en ese caso prefiere el formato corto de un línea del paso 2, o pide el reporte en formato `j1` y resúmelo tú mismo en texto plano.)

4. Muestra el resultado al usuario en texto plano, resumido en 1-2 líneas. No repitas literalmente el string crudo si contiene caracteres ANSI o de formato raros; reescríbelo de forma legible.

## Notas

- No requiere autenticación ni API key.
- Si `curl` falla o `wttr.in` no responde, informa al usuario en vez de reintentar en bucle.
- No inventes datos de clima si la petición falla.
