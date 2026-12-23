# DESIGN.md : Cuaderno de Ingreso UPC 2027

## 1. Design Read y Dirección Visual

> Reading this as: Cuaderno interactivo de ingreso universitario (calendario, checklist persistente y planes de estudio) para uso diario desde el celular y escritorio, en un estilo Cuaderno Editorial de Papel Marfil y Tinta Carbón (Swiss Warm Paper), dial ENERGY 2 / RHYTHM 2 / MOTION 1.

- **Producto:** Seguimiento personal e interactivo de preinscripción, CIEU, legajo físico y planes de estudio de las 4 tecnicaturas universitarias elegidas en la Universidad Provincial de Córdoba (Ciclo Lectivo 2027), con persistencia local (`localStorage`) y formato imprimible A4.
- **Identidad estética:** *Cuaderno Editorial de Papel y Carbón*. Superficies cálidas de papel marfil en modo claro y grafito tierra en modo oscuro, sin tintes azulados fríos, sin verdes esmeralda de estado completado y sin pastillas multicolor tipo semáforo. Las tareas completadas se atenúan con sobriedad editorial para destacar únicamente lo pendiente.
- **Three Dials (`antislop` Part 3):** `ENERGY 2 / RHYTHM 2 / MOTION 1`
  - **ENERGY 2 (Editorial cálido con jerarquía marcada):** Títulos en serif editorial (`Newsreader`), cuerpo humanista (`Plus Jakarta Sans`) y datos técnicos en monoespaciada (`JetBrains Mono`), con un único acento terracota ladrillo reservado a controles activos y alertas reales.
  - **RHYTHM 2 (Composición adaptada a cada tipo de dato):** Alterna paneles asimétricos de alertas prioritarias, cronología, agenda/grilla de marzo, acordeones interactivos de checklist por etapa, fichas desplegables de planes de estudio y directorio de sedes.
  - **MOTION 1 (Respuesta táctil sobria):** Estados `:hover`, `:active` y `:focus-visible` inmediatos y transición breve de barra de progreso, respetando `prefers-reduced-motion: reduce`.

## 2. Decisiones Fundamentales (Razones en 1 línea, `R-31`)

- **Paleta Papel Marfil + Grafito Tierra + 1 único acento Terracota (`R-29`):** Elimina el ruido cromático de azules, verdes menta y naranjas simultáneos, dejando que el único color de acento marque el filtro activo, el progreso y las alertas prioritarias.
- **Tareas completadas atenuadas en tono neutro en vez de fondo verde (`R-01`, `R-31`):** En una lista larga de trámites, lo ya resuelto debe correrse visualmente a segundo plano para que el ojo encuentre al instante lo que falta hacer.
- **Tipografía `Newsreader` + `Plus Jakarta Sans` + `JetBrains Mono` (`R-06`):** Otorga carácter de publicación académica legible en móvil y alinea códigos, fechas, correos y cargas horarias con precisión tabular.
- **Tablas que se transforman en fichas apiladas en móvil (`R-03`, `antislop-layoutmobile`):** Evita el scroll horizontal en pantallas chicas convirtiendo cada fila de fechas, comparativa y materias en una tarjeta compacta de ancho completo.
- **Grilla de marzo de 7 columnas en escritorio que pasa a agenda de días activos en móvil (`R-03`):** En teléfonos muestra solo las fechas de marzo con eventos reales en formato vertical legible, conservando la grilla mensual completa en escritorio e impresión A4.
- **Acordeones nativos `<details>` por etapa y por plan de estudio + filtro "Ocultar completadas" (`R-26`, `R-32`):** Reduce el recorrido vertical en el celular permitiendo plegar etapas terminadas o carreras secundarias sin perder acceso por teclado.
- **Barra de navegación inferior fija en móvil con `safe-area-inset-bottom` (`R-03`):** Pone las 5 secciones principales al alcance del pulgar reservando espacio inferior en el documento para no tapar jamás el último bloque.
- **Monograma tipográfico `U27` como ícono de app (`R-23`):** Usa iniciales tipográficas honestas en lugar de inventar un escudo o logotipo institucional no solicitado.

## 3. Tokens de Color Verificados (`contrast-check.py` WCAG AA)

### Modo Claro (Papel Marfil y Tinta Carbón)
- **Texto principal sobre lienzo (`#1A1816` sobre `#F5F2EB`):** `15.84:1` (PASS AA/AAA).
- **Texto principal sobre tarjeta (`#1A1816` sobre `#FCFBF8`):** `17.11:1` (PASS AA/AAA).
- **Texto secundario sobre lienzo (`#4F4A43` sobre `#F5F2EB`):** `7.85:1` (PASS AA/AAA).
- **Texto secundario sobre tarjeta (`#4F4A43` sobre `#FCFBF8`):** `8.48:1` (PASS AA/AAA).
- **Texto secundario sobre superficie atenuada (`#4F4A43` sobre `#ECE7DD`):** `7.12:1` (PASS AA/AAA).
- **Texto de tarea completada (`#59534B` sobre `#ECE7DD`):** `6.17:1` (PASS AA).
- **Acento terracota sobre tarjeta (`#9E341E` sobre `#FCFBF8`):** `6.85:1` (PASS AA).
- **Texto claro sobre botón de acento (`#FCFBF8` sobre `#9E341E`):** `6.85:1` (PASS AA).
- **Etiqueta de prioridad sobre fondo acento suave (`#7F2816` sobre `#F7EAE6`):** `8.06:1` (PASS AA/AAA).
- **Borde de controles interactivos (`#7A7267` sobre `#FCFBF8`):** `4.58:1` (PASS contraste no textual `>= 3.0:1`).

### Modo Oscuro (Grafito Tierra y Tinta Hueso, cero tinte azul ni verde)
- **Texto principal sobre lienzo (`#EFECE6` sobre `#151412`):** `15.61:1` (PASS AA/AAA).
- **Texto principal sobre tarjeta (`#EFECE6` sobre `#1E1C19`):** `14.42:1` (PASS AA/AAA).
- **Texto secundario sobre lienzo (`#B8B1A6` sobre `#151412`):** `8.66:1` (PASS AA/AAA).
- **Texto secundario sobre tarjeta (`#B8B1A6` sobre `#1E1C19`):** `8.00:1` (PASS AA/AAA).
- **Texto secundario sobre superficie atenuada (`#B8B1A6` sobre `#282521`):** `7.17:1` (PASS AA/AAA).
- **Texto de tarea completada (`#A39B8E` sobre `#181715`):** `6.51:1` (PASS AA).
- **Acento terracota claro sobre tarjeta (`#E57A61` sobre `#1E1C19`):** `5.90:1` (PASS AA).
- **Texto oscuro sobre botón de acento (`#151412` sobre `#E57A61`):** `6.39:1` (PASS AA).
- **Etiqueta de prioridad sobre fondo acento suave (`#F7C6B9` sobre `#2E1D19`):** `10.52:1` (PASS AA/AAA).
- **Borde de controles interactivos (`#8E8679` sobre `#1E1C19`):** `4.75:1` (PASS contraste no textual `>= 3.0:1`).

## 4. Ergonomía Móvil y Accesibilidad (`R-03`, `R-27`, `R-32`, `R-39`)

- **Tres estados responsivos reales:** Escritorio (`> 980px`), Tablet (`681px a 980px`) y Móvil (`<= 680px`), con reflujo completo de tablas a tarjetas antes de que las columnas pierdan legibilidad (`820px` y `760px`).
- **Objetivos táctiles:** Área mínima de `44x44px` con separación mínima de `8px` en filtros, botones de acción, casillas de checklist, cabeceras de acordeón y barra inferior móvil.
- **Estados de interfaz (`R-27`):** Mensajes explícitos con acción sugerida cuando un filtro no tiene eventos en marzo (Videojuegos) o cuando todas las tareas visibles están completadas y el filtro "Ocultar completadas" está activo.
- **Tono verbal:** Español rioplatense natural con voseo (*marcá*, *elegí*, *podés*, *tenés*), libre de *em dashes* (`R-02`), emojis decorativos (`R-04`) y frases hechas de IA (`R-16`).
