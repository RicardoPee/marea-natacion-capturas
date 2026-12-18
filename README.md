# Marea · capturas de la web y del panel

Capturas de **Marea**, la web de una academia de natación con inscripción al verano y un panel para el dueño.

La página es **un largo de piscina de 25 m**. Empieza fuera del agua, con el nombre de la academia en mosaico en el fondo. Al bajar te zambulles y avanzas por el carril mientras pasan las secciones. Al final tocas la pared y sales a respirar frente al mar, que es donde está la inscripción. El agua no es un video: es una simulación en WebGL que se mueve con cada clic.

> **Es una página de muestra.** "Marea", los nombres, las cifras, los precios, las fechas, la dirección y los horarios son inventados, y no tiene relación con ninguna academia real. Las solicitudes del panel también son de muestra. Aun así, los números de celular están borroneados. El código es privado; aquí solo están las capturas.

## La página

| Sección | Computadora (1440 px) | Celular (390 px) |
|---|---|---|
| **Inicio**, fuera del agua | <img src="computadora/01-inicio.jpg" width="520"> | <img src="celular/01-inicio.jpg" width="180"> |
| **La academia**, a 5 m | <img src="computadora/02-academia.jpg" width="520"> | <img src="celular/02-academia.jpg" width="180"> |
| **Programas**, un carril por edad | <img src="computadora/03-programas.jpg" width="520"> | <img src="celular/03-programas.jpg" width="180"> |
| **Programas** (continúa) | <img src="computadora/04-programas-b.jpg" width="520"> | <img src="celular/04-programas-b.jpg" width="180"> |
| **Método**: cinco etapas | <img src="computadora/05-metodo.jpg" width="520"> | <img src="celular/05-metodo.jpg" width="180"> |
| **Método** y seguridad | <img src="computadora/06-metodo-b.jpg" width="520"> | <img src="celular/06-metodo-b.jpg" width="180"> |
| **Instalaciones** | <img src="computadora/07-instalaciones.jpg" width="520"> | <img src="celular/07-instalaciones.jpg" width="180"> |
| **Equipo** | <img src="computadora/08-equipo.jpg" width="520"> | <img src="celular/08-equipo.jpg" width="180"> |
| **Tocaste la pared**, a 25 m | <img src="computadora/09-pared.jpg" width="520"> | <img src="celular/09-pared.jpg" width="180"> |
| **Un día, el mar** | <img src="computadora/10-mar.jpg" width="520"> | <img src="celular/10-mar.jpg" width="180"> |
| **Verano 2027** | <img src="computadora/11-verano.jpg" width="520"> | <img src="celular/11-verano.jpg" width="180"> |
| **Pie de página** | <img src="computadora/12-pie.jpg" width="520"> | <img src="celular/12-pie.jpg" width="180"> |

## El flujo de inscripción

Se elige el verano, se dice quién va a nadar y cómo se paga. El resumen de la derecha calcula solo el precio, la primera y la última clase. Al enviar, la solicitud se guarda y se arma el mensaje de WhatsApp para la academia.

| Paso | |
|---|---|
| **1. Elige tu verano:** fecha de inicio, turno, días, tiempo y paquete. Si un paquete no alcanza a terminar antes del fin de temporada, no deja elegirlo. | <img src="inscripcion/01-elige-tu-verano.jpg" width="560"> |
| **2. ¿Quién va a nadar?** Con la edad, elige solo el programa que le corresponde. | <img src="inscripcion/02-quien-va-a-nadar.jpg" width="560"> |
| **3. Pago:** transferencia, Yape o Plin, o en la academia con adelanto. | <img src="inscripcion/03-pago.jpg" width="560"> |
| **4. Recibimos tu solicitud:** el mensaje que se envía por WhatsApp. | <img src="inscripcion/04-mensaje-armado.jpg" width="560"> |

## El panel del dueño

Las solicitudes llegan a un panel con clave, pensado para atenderlas desde el celular.

| | Computadora | Celular |
|---|---|---|
| **Entrar** con la clave | <img src="panel/computadora/01-entrar.png" width="520"> | <img src="panel/celular/01-entrar.png" width="180"> |
| **Solicitudes:** cuatro cuadros (nuevas, en conversación, aceptadas con el total en soles, no alcanzaron) y una tarjeta por alumno, con el apoderado resaltado y botones de un toque: *Llamar*, *Hay vacante* (abre WhatsApp con el mensaje escrito), *Aceptar* y *No alcanzó* | <img src="panel/computadora/02-solicitudes.png" width="520"> | <img src="panel/celular/02-solicitudes.png" width="180"> |
| **Aceptar sin haber hablado:** si no hubo llamada ni mensaje, primero pide la razón, y la razón queda anotada | <img src="panel/computadora/03-aceptar-sin-haber-hablado.png" width="520"> | <img src="panel/celular/03-aceptar-sin-haber-hablado.png" width="180"> |
| **Horarios:** por tramo de fechas, cuántos alumnos hay en cada turno, cuántos lugares quedan y cuántas solicitudes esperan; el cupo del profesor se cambia con − y + | <img src="panel/computadora/04-horarios.png" width="520"> | <img src="panel/celular/04-horarios.png" width="180"> |
| **Quiénes están** en cada horario, con su botón para llamar | <img src="panel/computadora/05-horario-abierto.png" width="520"> | <img src="panel/celular/05-horario-abierto.png" width="180"> |

El panel también anota los pagos, como el adelanto o el pago completo, y manda recordatorios por WhatsApp a quien todavía debe. Con la campana, avisa al celular cada vez que llega una solicitud nueva, aunque el panel esté cerrado. Aceptar y cancelar se pueden deshacer.

## Cómo está hecha

- **El agua:** three.js con WebGL2. La superficie es una simulación de ondas que corre en la tarjeta de video. Las cáusticas del piso se calculan lanzando rayos de luz a través de esa superficie, y hay rayos de luz con volumen bajo el agua, además de un nadador que hace crol.
- **El recorrido:** GSAP y Lenis mueven la cámara y el texto mientras bajas.
- **Si algo falla, la página sigue entera:**
  - sin WebGL, el fondo es CSS y el contenido no cambia;
  - sin JavaScript, el HTML trae todo;
  - con "reducir movimiento", el agua queda quieta;
  - en un equipo lento, baja sola la calidad.
- **El servidor:** las solicitudes y el panel corren en Cloudflare Pages Functions con una base D1.
  - El servidor recalcula el precio y no le cree al navegador.
  - La clave vive en un secreto, no en el código.
  - La sesión usa una cookie que JavaScript no puede leer.
  - Hay un freno contra intentos repetidos y un campo trampa contra robots.
- **Pruebas automáticas:**
  - el recorrido de la página en Chrome, Firefox y Safari (WebKit);
  - el panel de punta a punta.
