# Guía táctil - Avanzado

[Todos los idiomas](README.md) · [Simplificado](simplified-es.md) · Generals Δ 1.2.0

> [!IMPORTANT]
> Te recomendamos encarecidamente leer esta guía antes de tu primera partida. Practica en una escaramuza cómo mover la cámara, seleccionar unidades y abrir el menú radial.

[Cámara](#guide-1) · [Selección](#guide-4) · [Halo y cancelación](#guide-9) · [Grupos](#guide-12) · [Conducir un Humvee](#drive) · [Diseño de botones](#layout)

## antes de empezar

Abre Ajustes > Controles > Guía: Simplificado o Avanzado. Elige el idioma y después Leer sin conexión o Guardar PDF. Los manuales describen los perfiles fijos; Controles aplicados muestra la configuración activa y las órdenes del objeto seleccionado. El idioma de la guía no cambia las voces.

<a name="layout"></a>

## Diseño de botones

**Ajustes de Android → Controles → Diseño de botones**

Arrastra un botón para moverlo y usa dos dedos para cambiar su tamaño. Separa los números para colocarlos uno a uno y guarda los cambios. Puedes restablecer un botón o todo el diseño de la orientación actual.

- **Tamaño** · 50–200%
- **Opacidad** · 0–100%
- **Separar números** ↔ **Agrupar números**
- **Restablecer botón** · **Restablecer todo** · **Guardar**

## Control personalizado

**gesto:** Elige y aplica Simplificado, Avanzado o Personalizado en Controles. Vuelve a abrir Controles aplicados tras los cambios. La lista depende del dispositivo, las asignaciones y la selección; los tiempos están en milisegundos. El manual fijo no sustituye las asignaciones personalizadas.

**Resultado:** Cambiar el perfil nunca cambia las reglas de combate originales.

<a name="guide-9"></a>

## Halo y cancelación

![Halo y cancelación](ring.svg)

**gesto:** Con unidades aptas seleccionadas, mantén una unidad seleccionada o suelo vacío durante 200 ms, arrastra hacia una orden radial y suelta. Vuelve al centro para cancelar o sal del anillo para dibujar una ruta. El atajo sobre suelo corresponde a los perfiles fijos; Personalizado usa sus asignaciones.

**Resultado:** Actúa sobre la selección válida; elige después un objetivo si hace falta.

**Ejemplo:** Abre el halo y cancela sin dar orden.

En el halo solo aparecen los comandos admitidos por las unidades seleccionadas. Una topadora no tiene comando de ataque. Las selecciones mixtas mantienen las reglas de elegibilidad originales del juego.

## Seis órdenes del halo

**gesto:** Avanzar atacando, guardia, ataque forzado, dispersar, mismo tipo en mapa, movimiento forzado.

**Resultado:** Guardia admite suelo o aliado; dispersar es inmediato; rigen reglas originales.

**Ejemplo:** Protege un aliado; movimiento forzado no permite terreno ilegal.

## Ruta y formación

**gesto:** Arrastra fuera del halo, dibuja ruta y suelta; desliza arriba sobre retratos seleccionados para formación.

**Resultado:** La ruta dibujada pone en cola únicamente los puntos de ruta de movimiento. No pone en cola ataques ni órdenes de construcción.

**Ejemplo:** Rodea un edificio y activa formación.

<a name="guide-12"></a>

## Grupos

> **Para guardar un grupo con la velocidad predeterminada, mantén el dedo quieto sobre un número durante 250 ms. Toca el número para volver a seleccionar el grupo.**

**gesto:** Toca número para seleccionar; mantén 250 ms para guardar; doble toque para seleccionar/centrar; desliza arriba brevemente solo para mirar. Desliza sobre un número a la derecha para unidades de combate en pantalla o a la izquierda para aeronaves. Repite la dirección en 300 ms para todo el mapa. Doble toque: grupos 300 ms; botones Ejército y Aeronaves 350 ms. + añade grupos y desactiva su centrado por doble toque. Puedes asignar un edificio de producción apto individual a un número.

**Resultado:** Mirar conserva la selección; 10 equivale al grupo original 0.

**Ejemplo:** Guarda dos tanques en 1 y míralos.

Los números de grupo 1–10 y + permanecen disponibles sin selección. Guarde una fábrica de tanques en un número para recuperarla y entrenar unidades rápidamente. El 10 mostrado representa el grupo 0 original.

### Grupos de control · 1–10

**Ajustes de Android → Controles → Grupos de control 1–10**

Toca un número para elegir su función. La primera opción asigna una unidad o edificio sin número. La segunda selecciona todas las unidades del tipo elegido cada vez.

**Elegir unidades y edificios**

Elige ejército, general y número. Indica de 1 a 99 por tipo o **∞** para seleccionar todos los que coincidan. Con una cantidad fija, la reposición cubre las bajas al llamar al grupo usando unidades disponibles, sin producir otras.

- **− / +** · 1–99
- **∞** · Todos del tipo
- **↻** · Reponer bajas al llamar al grupo

En partida, mantén pulsado el número con una selección para asignarla o sin selección para liberarlo. El nuevo rol se aplica al quedar libre el número o perderse todo el grupo.

## Tropas y aviones

**gesto:** Toque el botón Ejército una vez para las unidades en pantalla, o dos veces en un plazo de 350 ms para todo el mapa. Utilice el botón Avión de la misma manera. Ambos botones funcionan sin una selección existente.

**Resultado:** El ejército incluye unidades terrestres y aviones elegibles; Se excluyen estructuras, constructores y recolectores. Aeronave selecciona aeronaves únicamente.

**Ejemplo:** Toca dos veces Aeronave para seleccionar aeronaves en el mapa.

## Modo +

Toque + junto a los grupos, luego toque unidades o números de grupo para agregarlos. Toque + nuevamente para salir del modo de suma. Atrás cancela las vistas previas y borra la selección.

Mientras + está activo, los toques en terreno vacío no emiten órdenes de movimiento.

Selecciona el grupo 1, activa **+** y toca 2. Ambos grupos quedan seleccionados. Desactiva **+** antes de dar una orden sobre el terreno.

<a name="guide-1"></a>

## Cámara

![Cámara](camera.svg)

**gesto:** En ambos perfiles, mueve dos dedos para desplazar la cámara y júntalos o sepáralos para ajustar el zoom. Arrastra cuatro dedos horizontalmente para girar y verticalmente para inclinar; toca con cuatro para restablecer. El giro con dos dedos no está implementado en esta versión.

## Inclinación y reinicio

**gesto:** Arrastra cuatro dedos verticalmente; toca con cuatro dedos sin moverlos para reiniciar.

**Resultado:** Vuelven inclinación, giro y zoom; se conservan lugar y selección.

**Ejemplo:** Reinicia solo una vista dividida.

## Radar

**gesto:** Toca el radar disponible para mover la cámara. Mantén 200 ms y suelta para volver al centro de mando; desliza arriba para el héroe y abajo para el siguiente constructor inactivo. Toca una alerta para ir a su posición.

**Resultado:** Se mueve la cámara activa; héroe y constructor también se seleccionan.

<a name="guide-4"></a>

## Selección

![Selección](selection.svg)

**gesto:** Toca una unidad amiga o dibuja un recuadro inmediatamente con un dedo.

**Resultado:** Sustituye la selección, salvo con +.

**Ejemplo:** Rodea a dos soldados.

## Mismo tipo

**gesto:** Toca dos veces una unidad amiga ya seleccionada o su retrato seleccionado en 300 ms para seleccionar las del mismo tipo en pantalla. Elige Mismo tipo en el menú radial para todo el mapa. Los controles personalizados pueden variar.

**Resultado:** El primer toque selecciona al instante; se eligen unidades válidas del mismo tipo.

**Ejemplo:** Selecciona tanques visibles del mismo tipo.

## Deseleccionar

**gesto:** Atrás cierra primero el chat o el panel del general. Durante la partida cancela órdenes pendientes, borra la selección y sale de + sin detener unidades; si no hay nada que cancelar, abre el menú. Avanzado también permite mantener el suelo 200 ms y soltar, pero el menú radial tiene prioridad con unidades aptas. Simplificado genera un clic derecho tras 600 ms donde el menú radial no tenga prioridad.

**Resultado:** La selección se borra mientras continúan los pedidos existentes.

## Mover, atacar, detener

**gesto:** Toca suelo para mover, enemigo para atacar o Stop original para detener.

**Resultado:** Se aplican las reglas originales de unidades y objetivos.

**Ejemplo:** Avanza hasta la bandera y detente.

## Avanzar atacando

**gesto:** Toca con tres dedos sin moverlos y luego el destino con uno; también sirve el halo.

**Resultado:** Se ejecuta una vez y vuelve el movimiento normal.

**Ejemplo:** Envía soldados por el campo de objetivos.

## Producción y reunión

**gesto:** Elige fábrica y toca suelo para punto de reunión; toca icono de unidad o mantén 200 ms, repitiendo cada 200 ms.

**Resultado:** Acepta según dinero, requisitos y espacio; soltar no añade otra. Toca un icono para ver su descripción inmediata y ejecutar su acción habitual. Mantener repite la producción de unidades, no las mejoras. Toca un retrato en la cola para cancelar esa solicitud. Se mantienen costes, requisitos y capacidad. Los preajustes solicitan unidades en el orden guardado y pueden completarse parcialmente; no encolan edificios.

## Cola y mejoras

**gesto:** Toca retrato en cola para cancelar una solicitud; compra mejora en su icono y cancélala en su retrato en cola.

**Resultado:** Reglas originales, sin confirmación extra.

**Ejemplo:** Cancela el último soldado y conserva los demás.

## Construir y girar

**gesto:** Elige icono, toca lugar, arrastra un dedo para girar y suelta; suelta sobre la barra o Atrás para cancelar vista previa.

**Resultado:** Soltar en lugar válido construye; girar no necesita espera.

**Ejemplo:** Gira cuartel; lugar inválido no da una orden alternativa.

## Obras, reparar y vender

**gesto:** Cancela obra con su icono; Stop solo detiene constructor. Con constructor toca edificio para continuar/reparar; usa centro adecuado para curar; vende con icono original.

**Resultado:** Rigen reglas originales; venta directa.

**Ejemplo:** Detén y reanuda la misma obra.

## Entrar y evacuar

**gesto:** Selecciona infantería y toca transporte/edificio válido; evacuación saca a todos, retrato a uno cuando se admite.

**Resultado:** Capacidad y restricciones originales.

**Ejemplo:** Mete dos soldados en Humvee y saca uno.

<a name="drive"></a>

## Conducir un Humvee

Selecciona al menos un Humvee. Solo puedes añadir ambulancias a esa selección. Toca el botón de conducción y arrastra la palanca de la izquierda. La cámara sigue a los vehículos. Suelta para detenerlos.

## Habilidades y objetivos

**gesto:** Toca icono y objetivo o arrastra icono al objetivo; mueve vista previa de área y suelta; vuelve a barra o Atrás para cancelar. Cambia arma con su icono.

**Resultado:** Objetivo inválido deja orden preparada; soltar en válido ejecuta sin confirmación extra.

**Ejemplo:** Prueba objetivo inválido y luego válido.

## Poderes especiales

**gesto:** Dirige Particle Cannon tocando suelo; coloca/gira Sneak Attack como edificio; abre estrella y compra mejora con puntos originales.

**Resultado:** Atrás cierra primero ese panel; no se promete elegir ángulo de vuelo de A-10/Carpet Bomb normales.

**Ejemplo:** Compra una mejora disponible de la estrella.

## Vista dividida

**gesto:** Toca las tarjetas reales de la interfaz; los huecos transparentes pueden transmitir el toque al campo. Empieza en la vista dividida deseada; la selección es compartida. Un segundo dedo cancela el recuadro o arrastre sin confirmar y activa la cámara cuando esté disponible. Levanta todos los dedos antes del siguiente gesto. Perder el foco cancela entradas pendientes, sin garantizar una pausa en línea.

**Resultado:** Gesto queda en su vista; mover cámara no confirma construcción/habilidad preparada.

## Preajustes de producción

Abre Grupos de producción en Controles o pulsa 4 veces seguidas el botón de subir volumen durante la partida. Cambia de general o edificio arriba. Ajusta la cantidad con +/− (mantén para repetir). Toca el retrato para ver detalles y el lápiz para renombrar. Ordena y guarda. Toca para producir o mantén para editar. El dinero y la cola limitan el pedido. En vertical, si las dos filas están llenas, busca Detener en la cabecera del panel de la excavadora o del trabajador.

Aceptación parcial legal en orden guardado; sin reparto ni reintento automático.

## Teclado y ratón

Ajustes de Android → Controles → Teclado y ratón. Elige general, edificio o unidad y, después, la orden. Toca una letra A–Z o pulsa la tecla. Confirma el intercambio si hace falta. Elige control táctil, ratón, teclado o ambos. Con ambos, oculta los botones Android para usar la barra de PC con micrófono. Asigna por separado los botones laterales 4 y 5 del ratón a órdenes globales.

Al desconectar se sueltan las teclas. Con un dispositivo sigue el control táctil. Solo se reactivan los tipos permitidos al inicio.

Desplaza listas con la rueda. Como espectador, arrastra con el botón derecho para dejar de seguir y mover la cámara.

## Chat y desconexiones

Para jugar en línea debes vincular tu perfil a una cuenta de Google. Cuando se te pida, elige el nombre que verán los demás jugadores (máximo 20 caracteres). En multijugador, toca el bocadillo, elige Todos o Aliados, escribe y envía. Cerrar o Atrás cierra la entrada. La pantalla de desconexión tiene su chat y botones de votación; Atrás cierra primero su entrada. Un jugador desconectado puede no recibir mensajes. Los grupos y contadores de diagnóstico se ocultan allí. Las mediciones no demuestran quién provocó el fallo.

En horizontal, el chat aparece bajo la lista de jugadores, junto a la tabla de salas. Si hay poca altura, las filas se distribuyen en dos grupos contiguos. En vertical, cambia de pestaña. Toca un título para ampliar el panel y Atrás para volver. Arrastra el separador para ajustar el tamaño o tócalo dos veces para restablecerlo. Desplázate o busca por sala, mapa o jugador y ordena o filtra los resultados. Al acortar nombres se da prioridad a etiquetas como 3v3 y FFA.

[Online](../ONLINE.md) · [Maps](../MAPS.md) · [Ranked](../RANKED.md) · [Observer](../SPECTATOR.md)

## Botones del teléfono y menús

Durante una partida con el juego en primer plano, pulsa y suelta Subir volumen tres veces en 1,6 segundos para abrir la calidad de conexión. Cada pulsación dura como máximo 500 ms; mantener no sirve. El volumen sigue ajustándose normalmente. Atrás cierra primero este panel. Arrastra verticalmente las listas para desplazarte sin seleccionar; toca una fila para elegirla. Las guías se desplazan verticalmente. Tab abre y cierra la lista de jugadores. F10 o tres pulsaciones de subir volumen en 1,6 s abren el ping y los detalles. Cuatro pulsaciones rápidas abren los grupos de producción. Un guion indica que no hay datos. Los FPS ajenos dependen del servidor.

## Habilidades del general

Toca el botón de estrella para abrir las habilidades de tu comandante militar. Toca una habilidad disponible para comprarla con tus puntos de habilidad. Las habilidades disponibles tienen un borde dorado; las habilidades bloqueadas son grises; Las habilidades adquiridas tienen una marca de verificación verde. Las habilidades y los requisitos dependen del comandante militar con el que juegues. Presione el botón Atrás del teléfono para cerrar esta ventana.

## Añadir mapa

1. Guarda el archivo .map o .zip en el teléfono. Conserva las imágenes y los archivos de la carta juntos en el ZIP.
2. Ajustes de Android / Herramientas / Añadir mapa
3. En Descargas, mantén pulsado un archivo para seleccionar varios mapas o elige un ZIP. Guarda cada mapa y sus archivos en su propia carpeta dentro del ZIP.
4. Cuando aparezca el nombre, cierra y vuelve a abrir el juego. Elige Escaramuza y selecciona el mapa.

---

[Todos los idiomas](README.md) · [Simplificado](simplified-es.md)
