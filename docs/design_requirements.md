# Requisitos de diseño

Fijados por el usuario el 2026-12-29, antes de escribir código.

## Principio

«Lo fácil es hacerlo complicado y lo complicado es hacerlo sencillo.» La solución más simple que
funcione; sin ruido ni funciones inútiles.

## Antes del primer código

- Arquitectura de front y back definida, incluida la base de datos y si se usan contenedores.
- Modelo de datos definido.
- Skills de diseño y de arquitectura instaladas solo en este proyecto.

## Front: moderno y propio, nada genérico

### Reglas de [@gkurttech](https://x.com/gkurttech/status/2136014514784989589), a seguir al pie de la letra

Tomadas del vídeo «How to unslop your UI, part 1».

1. Sin bordes izquierdos de color.
2. Borrar el texto sobrante.
3. Nunca anidar modales.
4. Textos en lenguaje llano.
5. Criticar la pantalla y después borrar más.
6. Las etiquetas (*badges*) son solo para excepciones.
7. Sin saltos de maquetación al cargar.
8. La fila entera es pulsable.
9. Estudiar aplicaciones reales.
10. Un único esqueleto de carga.

### [Apple HIG, Layout](https://developer.apple.com/design/human-interface-guidelines/layout)

Aplicado a la web (la adaptación es nuestra; la guía es para plataformas Apple): lo importante
arriba y al principio; agrupar con espacio; revelar el detalle de forma progresiva; adaptarse al
espacio disponible y no al tipo de dispositivo; márgenes coherentes y líneas de lectura cortas;
probar primero el tamaño mínimo y el máximo.

## Skills citadas

[unslop](https://github.com/heydamir/unslop), [impeccable](https://github.com/pbakaus/impeccable),
[taste-skill](https://github.com/Leonxlnx/taste-skill),
[superpowers](https://github.com/obra/superpowers),
[agent-skills de Addy Osmani](https://github.com/addyosmani/agent-skills). Selección pendiente.

## Precios de portales inmobiliarios

El usuario quiere precios actuales (Idealista y similares), quizá con
[Firecrawl](https://github.com/firecrawl/firecrawl).

- Según extractos de buscador de las condiciones de Idealista (la página rechaza el acceso
  automático), se prohíbe copiar o extraer datos por medios automáticos o manuales sin permiso
  escrito. Firecrawl no concede ese permiso.
- Vía posible: pedir [acceso a la API](https://developers.idealista.com/access-request). Cuotas y
  condiciones de publicación sin verificar.

## Sin decidir

Arquitectura, base de datos, contenedores, modelo de datos, framework web y cálculo de la
puntuación. `spec.md`, sección 8, es solo una propuesta.
