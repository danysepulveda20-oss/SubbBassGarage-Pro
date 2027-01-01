# Dano UI 2027 — SubbBassGarage-Pro

Rama experimental de revisión. No publicar ni sustituir una instalación estable antes de superar las pruebas de aceptación.

## Rediseño

Paneles técnicos oscuros, valores numéricos y controles con acentos cálidos.

Las capas CSS son originales, conservan las hojas y marcado anteriores y no cambian controladores, autenticación, almacenamiento, cálculos ni reglas de acceso. Los estados, nombres de clases e IDs existentes se mantienen. No se incorporan librerías nuevas.

## Principios de interacción

Inspirados en el método de referencia de [Open UI](https://github.com/21ar/open-ui): observar patrones, no copiar productos; distinguir estados activos, deshabilitados y de error; conservar puntos de anclaje durante cambios; mantener foco visible; usar transiciones discretas e implementar preferencia de movimiento reducido donde el navegador lo admita. Priorizar lectura y acción sobre ornamentación. Diseñar primero para el contexto y dispositivos reales.

## Integración futura de IA

Referencia de descubrimiento: [awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis). El catálogo no garantiza vigencia, disponibilidad, gratuidad ni tratamiento de datos. Verificar términos, límites, modelos, residencia y precios de cada proveedor. No instalar ni activar proveedores solo por aparecer en la lista.

Arquitectura recomendada: aplicación → backend autenticado → validador de entrada y permisos → proveedor local aprobado (si está disponible) → único proveedor remoto permitido, si el usuario lo autoriza. Configurar límites, tiempo de espera, concurrencia, presupuestos y registro sin contenido sensible. Hacer failover solo por errores transitorios autorizados y sin reenviar datos privados a un proveedor distinto. Si no hay proveedor seguro o la cuota se agota, devolver un error comprensible y mantener el flujo manual. Claves exclusivamente en servidor; ninguna clave en JavaScript, APK, Git o logs. La IA no ejecuta acciones críticas ni opera sobre bases de datos directamente.

IA opcional: ayuda documental; no alterar ecuaciones, dimensiones ni resultados de cálculo.

No se han activado APIs, modelos, claves ni integraciones remotas en esta rama.

## Aceptación antes de integrar

- Pruebas obligatorias: simulación, cálculos, guardado, gráficos y exportación.
- Revisar contraste, foco, navegación por teclado, estados vacíos/cargando/error y tamaños 390, 1024 y 1440 px.
- Revisar con movimiento reducido y dispositivos reales. Validar ausencia de regresiones en móvil.
- Inspección estática realizada: capa CSS delimitada, código previo conservado, sin URL de recursos externos agregadas ni código ejecutable agregado. El navegador Chromium del entorno no pudo ejecutarse: **prueba visual y funcional pendiente**.
- Integrar a la rama principal únicamente después de aprobación de Dano y pruebas con una copia de datos de ensayo.
