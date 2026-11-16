# Actividad - Dataset para un asistente con recuperación (RAG)

Nombre: Kelly Meral Rodriguez Reyna

Matrícula: 22121336

Dominio asignado: Congelados / abarrotes fríos

Decisión del recomendador: Cadena de frío o slot de entrega

## Introducción

En una tienda de congelados, responder “¿cuándo llega?” no basta si el pedido necesita conservarse frío durante el trayecto. Por eso, en este dominio el recomendador y el asistente tienen tareas relacionadas, pero distintas: el primero apoya la elección de una forma de entrega o una ventana disponible; el segundo explica productos, políticas y opciones al comprador.

Para orientar el proyecto, considero artículos como helados, verduras congeladas, comidas preparadas congeladas y productos refrigerados. Son ejemplos de categorías, no un catálogo real. Cada producto debe conservar las indicaciones de su fabricante. La tienda tendría que definir qué equipo de transporte usa, qué zonas cubre y qué horarios ofrece antes de que el sistema pueda recomendar una opción concreta.

La información oficial también requiere cuidado al interpretarse. La NOM-251-SSA1-2009 establece que los equipos de refrigeración deben mantenerse a una temperatura máxima de 7 °C y dispone que durante el transporte se mantengan las temperaturas específicas o recomendadas por el fabricante o productor. Para la recepción incluye criterios particulares, como que los congelados no presenten signos de descongelación. Estas indicaciones tienen un contexto definido; no significan que exista una sola temperatura que sirva para cualquier producto y situación. 

## A1 - Corpus frente a intenciones

| Aspecto | Dataset de intenciones | Corpus para RAG |
|---|---|---|
| Qué guarda | Mensajes de ejemplo con una categoría de acción; por ejemplo, “¿cuándo llega mi compra?” → consultar_entrega. | Texto útil del negocio, dividido en fragmentos recuperables: políticas, preguntas frecuentes y fichas de producto. |
| Qué aporta | Ayuda a decidir si hay que saludar, buscar un folio, explicar conservación o iniciar una recomendación. | Aporta el contenido necesario para contestar dudas informativas sin depender de la memoria del modelo. |
| Riesgo si está mal preparado | Una frase sobre horario puede confundirse con una pregunta sobre el estado de un pedido. | Una ficha incompleta o una política vencida puede llevar al bot a responder con información incorrecta. |

En mi caso usaría ambos. Primero identificaría qué está intentando resolver la persona y luego elegiría el origen de datos. Una duda sobre cómo conservar un artículo se responde con la ficha correspondiente; una pregunta sobre el avance de una orden necesita consultar pedidos; para saber si aún cabe una entrega en cierta franja se necesita la agenda actual. Un saludo no requiere búsqueda documental. Si el mensaje mezcla, por ejemplo, una pregunta de conservación con un reclamo de entrega, el asistente puede contestar cada parte usando su fuente.

## A2 - Autopsia del material de ejemplo

### DOC-A: politica_envio.txt

**Utilidad para un comprador de productos fríos:** No lo pondría en el índice en su estado actual.

**Qué problema tiene:** “Llegan rápido” no permite saber qué esperar y “enviamos a todo el país” podría ser incompatible con una operación que dependa de mantener temperatura. Además, el documento se reconoce como antiguo.

**Qué haría:** Lo reemplazaría por una política vigente y concreta. Para este dominio tendría que aclarar zonas cubiertas, cómo se conserva el pedido, condiciones de entrega y qué ocurre si no hay capacidad adecuada. Hasta contar con esos datos, lo excluiría.

### DOC-B: faq.md

**Utilidad:** Puede rescatarse parcialmente.

**Qué problema tiene:** La respuesta sobre por qué se eligió una camioneta no explica el criterio y “cuando se pueda” no da un horario útil. Una FAQ tampoco puede saber en qué etapa está una orden específica.

**Qué haría:** Separaría las preguntas generales y redactaría respuestas que el negocio pueda sostener. La consulta individual de un folio iría a pedidos; el horario disponible se obtendría de la agenda. Las referencias a drones solo se conservarían si forman parte de la operación real.

### DOC-C: producto_cafe.json

**Utilidad:** No corresponde al catálogo de este proyecto.

**Qué problema tiene:** Describe café y su campo de descripción no aporta información sobre el producto. No permite responder cómo se conserva o entrega una compra fría.

**Qué haría:** Lo retiraría de este corpus y lo sustituiría por una ficha por artículo del catálogo asignado, por ejemplo un alimento congelado o refrigerado. Si el catálogo se guarda en JSON, sus campos tendrían que convertirse a texto comprensible y conservar la identificación del producto.

### DOC-D: reglas_internas.txt

**Utilidad para el comprador:** No debe aparecer en el índice público.

**Qué problema tiene:** El propio texto avisa que es confidencial y revela reglas internas de decisión. Además, sus reglas de peso y bicicleta no describen necesariamente cómo se resuelve la cadena de frío.

**Qué haría:** Mantendría las políticas internas dentro del backend con acceso limitado. El asistente público consultaría una explicación aprobada para clientes, no el archivo confidencial ni la puntuación del modelo.

### DOC-E: fragmento_wiki_copiado.txt

**Utilidad:** No es adecuado para responder al comprador.

**Qué problema tiene:** La definición genérica de un modelo de lenguaje no ayuda a elegir una franja, conocer la conservación de un artículo ni resolver una entrega.

**Qué haría:** No lo indexaría. Si el curso necesita esa definición, la dejaría como material de estudio separado del conocimiento de la tienda.

### DOC-F: horario_reparto.md

**Utilidad:** Podría aportar, pero todavía no se puede tratar como política de este proyecto.

**Qué problema tiene:** No sabemos si ese horario aplica al negocio, a qué zona corresponde ni cuándo se revisó. El folio de ejemplo tampoco debe confundirse con una orden real.

**Qué haría:** Confirmaría horarios, cobertura y excepciones con la operación; después pondría esa información en un documento separado del seguimiento de pedidos. La disponibilidad en tiempo real debe consultarse, no inferirse del horario escrito.

Para el índice dirigido al comprador excluiría DOC-C por pertenecer a otro giro, DOC-D por su carácter interno y DOC-E por no resolver una necesidad de la tienda. DOC-A también queda fuera hasta actualizarlo. DOC-B y DOC-F necesitan revisión antes de poder reutilizarse.

## A3 - Diseño del corpus del dominio

### 1. Fuentes que necesitaría el proyecto

La propuesta separa lo que puede leer el comprador de lo que debe permanecer operativo o consultarse en vivo. Los documentos marcados como pendientes requieren datos del negocio; no contienen políticas inventadas.

**F01 - catalogo_abarrotes_frios.md**  
Origen: catálogo aprobado por la tienda.  
Audiencia: comprador.  
Contenido esperado: nombre, presentación, descripción y categoría de conservación. Precio y existencias pueden cambiar, así que se consultarían en el sistema.

**F02 - ficha_por_producto/**  
Origen: etiqueta o ficha técnica del fabricante/proveedor, una por producto.  
Audiencia: comprador, en la parte autorizada para publicación.  
Contenido esperado: instrucciones propias de conservación y manejo. Si la fuente no indica un dato, el asistente no lo completa por su cuenta.

**F03 - politica_de_entrega_refrigerada.md**  
Origen: procedimiento comercial y operativo aprobado.  
Audiencia: comprador.  
Contenido esperado: cobertura, preparación y condiciones de entrega fría. Es un documento pendiente hasta que el negocio defina el proceso.

**F04 - horarios_y_zonas_de_entrega.md**  
Origen: calendario de reparto validado por operaciones.  
Audiencia: comprador.  
Contenido esperado: horarios generales, zonas y excepciones con fecha. La lista de espacios todavía libres se consulta por API.

**F05 - ayuda_para_seguimiento.md**  
Origen: instrucciones de atención al cliente.  
Audiencia: comprador.  
Contenido esperado: dónde localizar un folio y cómo pedir ayuda. No guardaría folios ni estados individuales.

**F06 - incidencias_de_entrega.md**  
Origen: política de atención aprobada por la tienda.  
Audiencia: comprador.  
Contenido esperado: qué canal usar ante retraso, empaque dañado o pedido recibido en condiciones distintas a las esperadas. Falta definir la solución real, por lo que no se prometen cambios ni reembolsos.

**F07 - procedimiento_de_cadena_de_frio.md**  
Origen: documento interno de operaciones y responsable de inocuidad.  
Audiencia: personal autorizado.  
Contenido esperado: controles internos y escalamiento. No se incluiría en el índice del comprador sin una versión pública aprobada.

### 2. Preguntas que podría hacer un comprador

**“¿Cómo mantienen frío mi pedido mientras lo traen?”**  
El asistente buscaría F03. El procedimiento concreto de empaque y transporte todavía es un hueco; debe contestar que la política está pendiente si el documento no está disponible.

**“¿Cómo guardo estas verduras congeladas cuando lleguen?”**  
Necesita identificar el artículo y recuperar su ficha en F02. La respuesta debe seguir la etiqueta del producto; sin ficha o identificación, pediría más información.

**“¿Todavía puedo recibirlo hoy en la tarde?”**  
F04 puede explicar los horarios generales, pero la agenda de hoy y la dirección requieren una consulta en vivo por API.

**“La bolsa llegó rota. ¿Qué hago?”**  
Buscaría F06. Como el procedimiento aún no está definido, el asistente no debe inventar compensaciones ni afirmar que el producto está bien; debe dar el canal de atención aprobado cuando exista.

**“¿Ya salió mi pedido? Tengo el folio ABC123.”**  
Debe consultar el servicio de pedidos. F05 solo puede explicar cómo se usa el folio, no responder el estado actual.

### 3. Cómo dividiría los documentos

Usaría la estructura propia de cada fuente: una ficha por producto, una sección por política y una pregunta con su respuesta en cada entrada de FAQ. Los fragmentos deben llevar un identificador, el título de origen, la versión, la fecha de vigencia, la audiencia y la fuente.

Como tamaño inicial probaría alrededor de 150–300 palabras por fragmento, procurando conservar el tema completo. Si una sección combina una regla y una excepción, no las separaría aunque el chunk quede más largo. Por ejemplo, una indicación de conservación sin el nombre del producto al que aplica puede convertirse en una recomendación general que el fabricante nunca dio. En fragmentos extensos repetiría el encabezado o una frase breve para no perder contexto.

## A4 - Casos límite

### 1. Aparecen dos políticas incompatibles

No elegiría automáticamente el fragmento que tenga mayor similitud con la pregunta. El sistema debería revisar primero cuál documento está vigente y aprobado. Si los metadatos no permiten resolverlo, el bot diría que encontró información que no coincide y pediría confirmación a la tienda. La operación debe mantener sus políticas; quien administra el índice debe retirar versiones sustituidas, y el orquestador debe tratar la contradicción como una condición de incertidumbre.

### 2. La respuesta depende de un dato actual

Folio, estado de preparación, disponibilidad de un horario y resultado asignado a un pedido no son conocimiento documental estable. Se consultan en el sistema correspondiente por API, comprobando que quien pregunta pueda acceder al pedido. El RAG sí puede explicar qué significa un estado o dónde encontrar el folio, pero no reemplaza la consulta.

Si la API no responde, el asistente debe reconocer que no pudo obtener el dato. No debe usar una respuesta antigua del corpus para simular seguimiento.

### 3. Se indexa un archivo .joblib o una copia de la base

Un archivo .joblib representa un modelo que usa el backend; no contiene explicaciones listas para el comprador. Meterlo al índice no vuelve al sistema más capaz de contestar y cargar serializaciones desconocidas puede ser riesgoso.

Una copia de la base podría exponer datos personales y pedidos. También quedaría obsoleta en cuanto cambiara una orden. El archivo del modelo debe permanecer en el backend y los datos de pedido deben consultarse por API con autorización. Ninguno pertenece al corpus público.

## A5 - Criterios para aceptar un fragmento

Antes de indexar un chunk público comprobaría lo siguiente:

1. Tiene una fuente identificable y vigente.
2. Está preparado para la audiencia correcta y no expone datos personales o contenido interno.
3. Trata una sola pregunta o tema del negocio y resulta útil para quien compra.
4. Conserva las condiciones y excepciones junto a la afirmación principal.
5. Distingue una regla documentada de un dato que debe consultarse en vivo o que todavía no se ha definido.

### Ejemplo que aceptaría para pruebas

    Documento: F02, ficha de producto
    Audiencia: comprador
    Fuente: etiqueta del producto identificado
    Vigencia: la indicada en la versión revisada de la ficha
    Contenido: “Consulta las instrucciones de conservación impresas en el
    envase de este producto. Si no encuentras la etiqueta o no puedes
    identificar el artículo, contacta a atención al cliente antes de
    seguir una indicación general.”

Lo aceptaría como ejemplo de respuesta porque no inventa una temperatura y limita la indicación al producto identificado. Para entrar al corpus real todavía debe reemplazarse por el texto verificado de la ficha y confirmar el canal de atención.

### Ejemplo que rechazaría

    “Todos los congelados pueden pasar 30 minutos fuera del congelador.
    Si el modelo recomienda entrega prioritaria, el producto es seguro.
    Pedido ABC123, teléfono 555-0101.”

Lo rechazaría porque el tiempo no tiene fuente, una recomendación del modelo no determina inocuidad y el texto mezcla una afirmación general con datos de pedido. También podría exponer información identificable.

## A6 - Desacoplamiento por API

### 1. Recorridos de información

**Mensaje del comprador**

    Flutter → POST /api/asistente/ {mensaje}
            → backend del asistente
            → respuesta JSON {intencion, respuesta, fuentes}
            → Flutter presenta el resultado

Flutter administra la conversación en pantalla. El backend decide qué servicio consultar y redacta la respuesta. La ruta es ilustrativa y se confirmará al crear la API.

**Búsqueda en documentos**

    Backend del asistente → retriever del servidor
                           → índice y fragmentos aprobados
                           → evidencia recuperada
                           → respuesta con fuente

El negocio es responsable del contenido aprobado y el backend del índice y su actualización. La app recibe la respuesta; no abre los documentos ni descarga el índice.

**Consulta de entrega o pedido**

    Flutter → endpoint de asistente/seguimiento
            → servicio de pedidos y agenda
            → verificación de acceso + consulta de datos actuales
            → JSON autorizado
            → Flutter presenta el estado o las opciones disponibles

Pedidos y agenda son dueños de sus datos vivos. El corpus puede explicar el procedimiento general, no afirmar que un espacio continúa libre ni que una orden ya salió.

### 2. ¿Conviene incluir el índice en el APK?

No para este proyecto. El índice podría contener documentos que cambian o que no son públicos, y una copia dentro de la aplicación no se actualizaría al mismo tiempo para todos. El tamaño de la app también crecería. Mantener corpus, índice y modelo en el servidor permite corregir o retirar una fuente y conservar una sola versión operativa. Flutter los consulta mediante la API.

### 3. Uso de gateway si el sistema crece

Si más adelante se separan pedidos, agenda y asistente en servicios, Flutter debería comunicarse con el gateway o BFF. El gateway enruta la petición al asistente y este coordina las consultas internas necesarias. Así la app no depende de direcciones internas ni necesita conocer cómo se distribuye el backend.

## Conclusión

El corpus para este dominio debe estar construido alrededor de las fichas reales de productos, las políticas aprobadas de entrega fría y las dudas frecuentes de compradores. El recomendador puede apoyar la selección de cadena de frío o slot, pero necesita variables y capacidades definidas por la operación. Los estados de pedido y la disponibilidad actual se resuelven mediante API. Mientras falten documentos o reglas del negocio, el asistente debe señalar esa falta en lugar de completar la respuesta con datos inventados.

