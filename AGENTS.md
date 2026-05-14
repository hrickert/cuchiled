# AGENTS.md — Rediseño UX/UI del simulador COLED

## Contexto del proyecto

Este proyecto es una landing/interfaz web para **COLED Comunicación Led**.  
El objetivo es que cualquier cliente pueda subir una imagen, logo o flyer y ver rápidamente cómo quedaría anunciado en una pantalla LED gigante ubicada en la vía pública.

La pantalla está ubicada en:

- **Esquina 9 de Julio y Misiones**
- **Crespo, Entre Ríos**
- Pantalla LED / DOOH

Datos comerciales que deben mantenerse como refuerzo:

- Más de **350.000 vehículos mensuales**
- Aproximadamente **110 a 125 impactos diarios**
- Frecuencia estimada de emisión: cada **9 minutos**
- En 30 días: más de **3.300 impactos**

El archivo actual es un HTML estático con CSS y JS embebido.  
La app permite subir una imagen, generar un mockup en una pantalla LED y luego contactar por WhatsApp.

---

## Objetivo principal de UX

Rediseñar la experiencia para que sea:

- Muy simple
- Rápida
- Dinámica
- Mobile-first
- Sin mucha explicación
- Sin fricción previa
- Fácil de usar para personas sin conocimiento técnico
- Orientada a conversión por WhatsApp

El usuario debería entender en menos de 3 segundos qué tiene que hacer:

> Subir una imagen y ver cómo quedaría en la pantalla LED.

---

## Problema detectado en la versión actual

La interfaz actual funciona, pero tiene demasiada información antes de la acción principal.

Actualmente el usuario ve:

1. Header
2. Texto largo comercial
3. Estadísticas
4. Consejo de formato
5. Ejemplos de formato
6. Upload
7. Datos personales
8. Botón de generar

Esto genera más carga cognitiva de la necesaria.

Para este tipo de experiencia conviene priorizar:

1. Promesa clara
2. Subida de imagen
3. Vista previa / mockup
4. Contacto por WhatsApp
5. Datos de impacto como refuerzo comercial

---

## Principio rector

La experiencia no debe sentirse como un formulario.

Debe sentirse como un **simulador instantáneo**.

Flujo deseado:

```text
Subo mi imagen → veo cómo queda → consulto por WhatsApp
```

---

## Nuevo flujo recomendado

### Paso 1 — Hero inicial

Mostrar una pantalla inicial clara y breve.

Copy sugerido:

```text
Probá tu aviso en pantalla LED
```

Subtítulo:

```text
Subí tu logo, flyer o imagen y mirá en segundos cómo se vería en nuestra pantalla gigante de Crespo.
```

Debajo, como texto secundario:

```text
Pantalla ubicada en 9 de Julio y Misiones · Crespo, Entre Ríos
```

No mostrar el texto largo de estadísticas arriba de todo.  
Los datos comerciales deben aparecer después o como pequeños chips secundarios.

---

### Paso 2 — Subida de imagen

La acción principal inicial debe ser subir la imagen.

Texto recomendado:

```text
Subí tu logo, flyer o imagen
```

Hint recomendado:

```text
JPG o PNG · Ideal horizontal 16:9
```

Importante:

- No prometer PDF si no se va a soportar realmente.
- Actualmente el input acepta `image/*` y el JS rechaza archivos que no sean imagen.
- Por lo tanto el copy no debe decir “PDF” ni “cualquier formato”, salvo que se implemente soporte real para PDF.

---

### Paso 3 — Generación del mockup

Opciones válidas:

#### Opción A — Automática

Luego de subir una imagen válida, generar automáticamente el mockup.

Flujo:

```text
Imagen cargada → Generando vista previa → Resultado
```

Esta es la opción más dinámica y recomendada.

#### Opción B — Con botón

Si se mantiene un botón, debe cambiar su texto según estado.

Estado inicial deshabilitado:

```text
Primero subí una imagen
```

Estado habilitado:

```text
Ver mi aviso en pantalla
```

Evitar que el botón simplemente esté deshabilitado sin explicar por qué.

---

### Paso 4 — Resultado

Mostrar el mockup generado de forma protagonista.

Título sugerido:

```text
Así se vería tu aviso
```

Texto de refuerzo:

```text
Tu anuncio podría verse más de 110 veces por día en la pantalla ubicada en 9 de Julio y Misiones.
```

Luego mostrar datos comerciales de forma visual:

```text
+350.000 vehículos mensuales
110+ impactos diarios
Emisión cada ~9 minutos
```

---

### Paso 5 — Conversión

La acción principal después del resultado debe ser WhatsApp.

CTA principal recomendado:

```text
Consultar precio por WhatsApp
```

Alternativa más directa:

```text
Quiero anunciar este mes
```

CTA secundaria:

```text
Guardar imagen
```

Orden recomendado:

1. WhatsApp
2. Guardar imagen
3. Compartir imagen

El botón de WhatsApp debe ser el más importante visualmente.

---

## Cambios de estructura recomendados

### Estructura ideal del HTML

```html
<header>
  Logo COLED
  Texto breve: Pantalla LED Crespo
</header>

<main>
  <section class="hero">
    <h1>Probá tu aviso en pantalla LED</h1>
    <p>Subí tu logo, flyer o imagen y mirá en segundos cómo se vería en nuestra pantalla gigante de Crespo.</p>
  </section>

  <section class="upload-card">
    Upload de imagen
    Hint de formato
    Preview de archivo cargado
  </section>

  <button>
    Ver mi aviso en pantalla
  </button>

  <section class="result">
    Mockup generado
    Datos de impacto
    CTA WhatsApp
    CTA guardar imagen
  </section>
</main>
```

---

## Qué contenido debe pasar a segundo plano

Mover más abajo o compactar:

- Texto largo de “Durante el mes en curso...”
- Estadísticas comerciales
- Consejo de formato extenso
- Ejemplos visuales de formato

Estos elementos son útiles, pero no deben bloquear la acción principal.

---

## Recomendaciones de copy

### Header

Reemplazar:

```text
Probá tu publicidad
Pantalla DOOH — Crespo, Entre Ríos
```

Por:

```text
Probá tu aviso en pantalla LED
Crespo, Entre Ríos
```

Evitar “DOOH” como término principal porque puede ser poco claro para usuarios comunes.

---

### Hero

Usar:

```text
Probá tu aviso en pantalla LED
```

```text
Subí tu logo, flyer o imagen y mirá en segundos cómo se vería en nuestra pantalla gigante de Crespo.
```

---

### Upload

Usar:

```text
Subí tu logo, flyer o imagen
```

```text
JPG o PNG · Ideal horizontal 16:9
```

No usar:

```text
PNG, JPG, PDF — cualquier formato
```

Salvo que se implemente soporte real para PDF.

---

### Botón de generación

Usar una de estas opciones:

```text
Ver mi aviso en pantalla
```

```text
Ver cómo queda
```

Evitar textos excesivamente largos.

---

### Resultado

Usar:

```text
Así se vería tu aviso
```

```text
Tu anuncio podría verse más de 110 veces por día en la pantalla ubicada en 9 de Julio y Misiones.
```

---

### CTA WhatsApp

Usar:

```text
Consultar precio por WhatsApp
```

o:

```text
Quiero anunciar este mes
```

---

## Mejoras visuales

### Mobile-first

Priorizar que funcione excelente en celular.

Revisar:

- Tamaño del header sticky
- Espaciado vertical
- Altura del hero
- Tamaño del botón principal
- Que el upload esté visible sin hacer demasiado scroll
- Que el resultado se vea inmediatamente después de generar
- Que WhatsApp quede muy visible luego del resultado

---

### Jerarquía

Antes de la primera acción, mantener solo:

1. Título
2. Subtítulo
3. Upload
4. Botón o generación automática

No mostrar demasiadas cards antes del upload.

---

### Botón principal

Debe tener alto contraste y texto directo.

Usar una jerarquía clara:

- Primary: WhatsApp
- Secondary: Guardar imagen
- Tertiary: Compartir

---

### Datos de impacto

Mostrar como chips o mini cards, pero después del resultado.

Ejemplo:

```text
+350K vehículos/mes
110+ impactos/día
Cada ~9 min
```

No usar bloques de texto largos antes de que el usuario suba la imagen.

---

## Mejoras de interacción

### 1. Feedback de archivo inválido

Actualmente si el archivo no es imagen, el JS simplemente retorna.

Agregar mensaje visible:

```text
Ese archivo no se pudo cargar. Probá con una imagen JPG o PNG.
```

Ejemplo:

```js
if (!file.type.startsWith('image/')) {
  fileName.textContent = 'El archivo no es válido. Subí una imagen JPG o PNG.';
  fileName.style.color = '#c62828';
  return;
}
```

---

### 2. Detectar imagen vertical

Si el usuario sube una imagen vertical, no bloquearlo, pero mostrar una recomendación:

```text
Tu imagen es vertical. Va a funcionar, pero se verá mejor con una imagen horizontal.
```

Criterio técnico:

```js
const isVertical = img.height > img.width;
```

---

### 3. Estados de carga

Agregar estado mientras se genera el canvas/mockup:

```text
Generando vista previa...
```

Luego:

```text
Vista previa lista
```

---

### 4. Scroll automático al resultado

Después de generar el mockup, hacer scroll suave a la sección de resultado.

Ejemplo:

```js
resultSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
```

---

### 5. No usar cursor pointer en elementos no clickeables

Actualmente los ejemplos visuales de formato parecen clickeables pero no hacen nada.

Si no van a tener acción, usar:

```css
.format-ex {
  cursor: default;
}
```

---

## Correcciones técnicas necesarias

### 1. Inconsistencia con PDF

Problema:

```html
<input type="file" accept="image/*">
```

Y:

```js
if (!file.type.startsWith('image/')) return;
```

Pero el texto dice:

```text
PNG, JPG, PDF — cualquier formato
```

Solución recomendada:

- Cambiar el texto a `JPG o PNG`
- No mencionar PDF

---

### 2. Bug en mensaje de WhatsApp

Problema:

```js
const waMsg = encodeURIComponent(msg + '\n\nContactá a COLED: https://wa.me/${WA}');
```

Como está entre comillas simples, `${WA}` no se interpola.

Corregir por:

```js
const waMsg = encodeURIComponent(`${msg}\n\nContactá a COLED: https://wa.me/${WA}`);
```

---

### 3. Validación clara del botón

Si no hay imagen cargada, el botón no debe quedar solo deshabilitado sin explicación.

Estados sugeridos:

```js
btnGenerate.disabled = true;
btnGenerate.textContent = 'Primero subí una imagen';
```

Cuando hay imagen:

```js
btnGenerate.disabled = false;
btnGenerate.textContent = 'Ver mi aviso en pantalla';
```

---

## Recomendación sobre campos de datos

Actualmente se piden:

- Nombre del negocio
- Teléfono opcional
- Email opcional

Recomendación UX:

### Antes del mockup

Pedir como máximo:

- Imagen
- Nombre del negocio opcional

### Después del mockup

Pedir contacto o llevar directo a WhatsApp.

Razonamiento:

El usuario primero debe recibir valor.  
Después de ver el resultado, está más predispuesto a consultar.

No hacer que el formulario parezca obligatorio antes de ver el mockup.

---

## WhatsApp

El botón final debe abrir WhatsApp con un mensaje prellenado.

Mensaje sugerido:

```text
Hola COLED, quiero consultar por publicidad en la pantalla LED de Crespo.
Ya probé cómo quedaría mi aviso y me interesa recibir información de precios y disponibilidad.
```

Si hay nombre del negocio:

```text
Negocio: [nombre]
```

Si se puede compartir la imagen generada, mantener opción de compartir.

---

## Criterios de aceptación

El rediseño se considera correcto si cumple:

- El usuario entiende la acción principal en menos de 3 segundos.
- En mobile se puede subir una imagen sin hacer mucho scroll.
- No se piden datos de contacto antes de mostrar valor.
- El mockup se genera correctamente.
- El resultado aparece de forma clara y protagonista.
- WhatsApp es la CTA principal después del resultado.
- No se menciona PDF si no está soportado.
- El botón deshabilitado explica qué falta.
- Hay mensaje visible para archivos inválidos.
- El flujo se siente como simulador, no como formulario.
- Los datos de impacto siguen presentes, pero como refuerzo comercial.
- La experiencia funciona bien en celular.
- Se corrige el bug de interpolación de `${WA}` en el mensaje compartido.

---

## Prioridad de implementación

### Prioridad alta

1. Reordenar el flujo.
2. Simplificar hero.
3. Mover estadísticas debajo del resultado.
4. Eliminar pedido temprano de teléfono/email.
5. Corregir copy de formatos soportados.
6. Corregir bug de WhatsApp.
7. Agregar feedback de archivo inválido.

### Prioridad media

1. Generación automática después de subir imagen.
2. Detectar imagen vertical.
3. Scroll automático al resultado.
4. Mejorar estados de carga.
5. Hacer más visible WhatsApp.

### Prioridad baja

1. Animaciones suaves.
2. Chips visuales de impacto.
3. CTA sticky inferior en mobile.
4. Mejorar ejemplos visuales de formato.

---

## Resultado esperado

El resultado final debe ser una landing/simulador muy directo:

```text
Probá tu aviso en pantalla LED

Subí una imagen y mirá cómo quedaría en la pantalla gigante de Crespo.

[Subir imagen]

[Vista previa generada]

[Consultar precio por WhatsApp]
[Guardar imagen]
```

La experiencia debe sentirse rápida, visual y comercial.

No debe parecer una herramienta técnica ni un formulario largo.
