---
marp: true
theme: default
size: 16:9
paginate: true
title: Titella KVM · cuando tu teclado es software
description: Charla de Makers Lleida sobre ESP32-S3, USB y automatización de auditorías autorizadas.
lang: es
footer: Titella KVM · Makers Lleida
---

<style>
:root {
  --color-background: #F4F6F9;
  --color-surface: #FFFFFF;
  --color-foreground: #465462;
  --color-heading: #001326;
  --color-accent: #006BD6;
  --color-accent-mid: #5199E2;
  --color-border: #DDE0E5;
  --color-muted: #465462;
  --color-soft-blue: #DDE9F6;
  --color-soft-orange: #F5EBE7;
  --color-soft-turquoise: #DDF4F6;
}
section {
  background: var(--color-background);
  color: var(--color-foreground);
  font-family: "Inter", "Helvetica Neue", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-weight: 400;
  font-size: 25px;
  line-height: 1.36;
  padding: 46px 56px 56px;
  align-content: start;
}
h1, h2, h3 {
  color: var(--color-heading);
  font-weight: 600;
  letter-spacing: -0.015em;
}
h1 { font-size: 62px; line-height: 1.1; margin: 0 0 22px; }
h2 { font-size: 38px; line-height: 1.16; margin: 0 0 24px; padding-bottom: 12px; border-bottom: 1.5px solid var(--color-border); }
h3 { font-size: 27px; line-height: 1.24; }
p { margin: 12px 0; }
strong { color: var(--color-heading); font-weight: 600; }
em { font-style: normal; font-weight: 600; color: var(--color-heading); }
code { color: var(--color-heading); background: var(--color-soft-blue); padding: 2px 7px; font-size: .86em; border-radius: 2px; }
ul { list-style: none; padding-left: 26px; margin: 12px 0; }
ul > li { position: relative; margin: 12px 0; }
ul > li::before {
  content: "";
  position: absolute;
  left: -22px;
  top: 0.48em;
  width: 8px;
  height: 8px;
  background: var(--color-accent);
}
ol { padding-left: 28px; margin: 12px 0; }
ol > li { margin: 12px 0; }
ol > li::marker { color: var(--color-heading); font-weight: 600; }
footer, section::after {
  color: var(--color-muted);
  font-size: 14px;
  font-weight: 400;
}
.kicker {
  font-size: 15px !important;
  font-weight: 600;
  color: var(--color-accent);
  letter-spacing: .06em;
  text-transform: uppercase;
  margin: 0 0 6px !important;
  display: flex;
  align-items: center;
  gap: 8px;
}
.kicker::before {
  content: "";
  display: inline-block;
  width: 9px;
  height: 9px;
  background: var(--color-accent);
}
section.lead {
  background: linear-gradient(135deg, #001326 0%, #00264d 65%, #213E7F 100%);
  color: #FFFFFF;
  align-content: safe center;
}
section.lead h1 { color: #FFFFFF; }
section.lead p { max-width: 980px; font-size: 29px; color: #DDE9F6; }
section.lead strong { color: #74EDE9; }
section.lead code { background: rgba(221, 233, 246, 0.14); color: #FFFFFF; border: 1px solid rgba(163, 200, 237, 0.35); }
section.lead footer, section.lead::after { color: #AEB5BD; }
section.cover {
  background: #04243D;
  color: #FFFFFF;
  padding: 48px 46px 58px 56px;
  align-content: safe center;
  text-align: left;
}
section.cover h1 { color: #FFFFFF; font-size: 62px; }
section.cover p { font-size: 27px; color: #DDE9F6; }
section.cover strong, section.cover .eyebrow { color: #74EDE9; }
section.cover footer { color: #AEB5BD; }
.eyebrow { font-size: 16px !important; font-weight: 600; color: #74EDE9; letter-spacing: .1em; text-transform: uppercase; }
.small {
  color: var(--color-foreground);
  background: var(--color-soft-blue);
  padding: 10px 16px;
  font-size: 19px;
  line-height: 1.32;
  margin-top: 16px !important;
  border-left: 4px solid var(--color-accent);
}
.callout { border-left: 4px solid var(--color-accent); padding: 10px 18px; background: var(--color-soft-blue); margin-top: 18px; font-size: 21px; color: var(--color-heading); }
table {
  display: table;
  width: 100%;
  font-size: 21px;
  border-collapse: collapse;
  background: var(--color-surface);
}
th, td {
  padding: 10px 14px;
  border: 1.5px solid #FFFFFF;
  color: var(--color-foreground);
}
th {
  background: var(--color-soft-blue);
  color: var(--color-heading);
  font-weight: 600;
}
tbody tr:nth-child(odd) td { background: var(--color-surface); }
tbody tr:nth-child(even) td { background: #F8FAFC; }
tbody tr:has(> td:first-child > strong:first-child) td { background: var(--color-soft-turquoise); color: var(--color-heading); }
section.compact { font-size: 23px; }
section.compact table { font-size: 20px; }
section.diagram p:has(img) {
  text-align: center;
  margin: 6px 0;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  padding: 12px 16px;
}
section.diagram img { max-width: 100%; max-height: 360px; object-fit: contain; }
section.hardware { display: grid; grid-template-columns: minmax(0, 1fr) 220px; column-gap: 36px; }
section.hardware .kicker, section.hardware h2, section.hardware .small { grid-column: 1 / -1; }
section.hardware > ul { grid-column: 1; grid-row: 3; margin: 0; }
section.hardware > p:has(img) {
  grid-column: 2;
  grid-row: 3;
  align-self: center;
  justify-self: center;
  margin: 0;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  padding: 10px;
}
section.hardware img { display: block; object-fit: contain; }
section.qr-channel { font-size: 21px; line-height: 1.23; padding: 32px 42px 42px; }
section.qr-channel h2 { font-size: 33px; margin-bottom: 12px; padding-bottom: 8px; }
section.qr-channel ul { padding-left: 23px; margin: 8px 0; }
section.qr-channel ul > li { margin: 9px 0; }
section.qr-channel .small { font-size: 16px; padding: 8px 12px; margin-top: 12px !important; }
section.annex { font-size: 23px; }
</style>

<!-- _class: lead cover -->
<!-- _paginate: false -->
<!-- _backgroundColor: '#04243D' -->

![bg right:56% contain](imatges/titella-kvm-portada.png)

<p class="eyebrow">Makers Lleida · hardware + seguridad + IA</p>

# Titella KVM

Un ESP32-S3 por USB que actúa como teclado, ratón y transporte de datos, **dirigido por un agente de IA**.

<!--
01 · 1 min. Empezar con la pregunta: ¿qué significa auditar un equipo y cómo comprobamos que su bastionado funciona?
La portada adelanta la placa; explicar su papel después de los ejemplos, el flujo y el coste.
Guion completo y fuentes en guio-ponent-es.md. Las tres últimas diapositivas son anexos.
-->

---

<!-- _class: diagram -->

<p class="kicker">01 · Metodología de auditoría</p>

## Auditar no es pasar un escáner

![w:1150 h:390](diagrames/cicle-auditoria-es.svg)

El informe no cierra el ciclo: cada hallazgo vuelve al requisito o al bastionado y después se vuelve a probar.

<!--
02 · 2 min. A la izquierda, Endpoint Security / IT Security: requisitos,
bastionado y remediación. A la derecha, red team: checklist, verificación e informe.
El bastionado se contrasta; los hallazgos regresan al equipo que debe remediarlos.
Si el requisito es inviable o ambiguo, se revisa formalmente; no se rebaja para dar el control por bueno.
-->

---

<p class="kicker">01 · Metodología de auditoría</p>

## Ejemplo 1: control de ejecución de aplicaciones

El requisito dice que el usuario estándar solo puede ejecutar binarios y bibliotecas autorizados (AppLocker / WDAC).

1. **Caso positivo:** ejecutamos una aplicación permitida y comprobamos que arranca con normalidad.
2. **Caso negativo:** probamos un `.exe` o una `.dll` fuera de la lista (compilados para la prueba) y comprobamos que se bloquean.
3. **Atribución en el registro:** verificamos el evento de bloqueo en el Visor de eventos para confirmar qué regla ha actuado.

<p class="small">Si el binario falla porque le falta una dependencia o no coincide el runtime, la prueba no demuestra que la política lo haya bloqueado.</p>

<!--
03 · 1,5 min. Ejemplo conceptual, no un resultado de un cliente. Comparar un programa
autorizado con otro no autorizado, dentro del alcance acordado. Explicar cómo el registro
permite atribuir el bloqueo a la política. Un error de arranque no equivale a una prueba superada.

Si alguien pregunta qué son: AppLocker es el control de aplicaciones clásico de Windows,
con reglas por ruta, editor o hash, aplicadas por el servicio AppIDSvc en modo usuario; si
ese servicio no está en ejecución, la política no se aplica. WDAC integra el control de código
en el núcleo: la política la impone Code Integrity, no hay ningún servicio que detener y admite
modo auditoría. Los registros son Microsoft-Windows-AppLocker/EXE and DLL (8003
bloqueo, 8004 permiso) y Microsoft-Windows-CodeIntegrity/Operational (3077 bloqueo,
3076 auditoría).
-->

---

<p class="kicker">01 · Metodología de auditoría</p>

## Ejemplo 2: bloquear memorias USB (pero no el teclado)

- **Requisito:** impedir la lectura y escritura en almacenamiento USB extraíble (`USBSTOR`).
- **Prueba:** conectamos una memoria USB, consultamos la política aplicada en el registro e intentamos leer un archivo.
- **Evidencia:** el dispositivo se enumera en el bus USB, el sistema deniega el montaje y queda registrado el evento.
- **El matiz clave:** la política bloquea la clase *Mass Storage*, pero el equipo sigue aceptando un **teclado USB (HID)**.

<p class="small">Esta separación por clases USB permite controlar el equipo desde fuera con un ESP32-S3.</p>

<!--
04 · 2 min. Ejemplo de método, sin ninguna salida ni dato real de un cliente.
Un disco desconectado no acredita un bloqueo; una denegación de lectura de la política,
tampoco. Distinguir almacenamiento USB de teclado HID: bloquear una memoria USB no
implica bloquear todas las clases USB. Recuperar este contraste al presentar el ESP32-S3.
-->

---

<p class="kicker">01 · Metodología de auditoría</p>

## Cómo trabajamos en la fase red team

1. **Preparación** — alcance, cuenta de prueba y reglas de parada.
2. **Reconocimiento** — usuarios, permisos y configuración que vemos desde el equipo.
3. **Verificación** — probamos que cada control funcione como indica la política.
4. **Escalada de privilegios** — comprobamos si se pueden obtener permisos dentro del alcance autorizado.
5. **Evidencias** — guardamos órdenes, salidas, capturas y hora exacta.
6. **Informe** — qué falla, por qué falla y cómo corregirlo.

<p class="small">Aquí «red team» significa verificar el bastionado del equipo desde dentro, no atacar a toda la organización.</p>

<!--
05 · 2 min. Tras el reconocimiento, verificar los controles y después probar
la escalada de privilegios. Solo pruebas autorizadas, con condiciones de parada y sin desactivar defensas.
Conservar los intentos fallidos y los errores. Una consulta denegada no demuestra una protección.
-->

---

<!-- _class: compact -->

<p class="kicker">01 · Metodología de auditoría</p>

## ¿Cuánto cuesta hacerlo a mano?

| Fase (ejemplo con 60 controles locales) | Horas | Qué hace la automatización |
|---|---:|---|
| Preparación | 1 | Cargar guiones de prueba ya validados |
| Reconocimiento | 2 | Listar usuarios, grupos, servicios y políticas |
| Verificación | 14 | Ejecutar las comprobaciones y recoger las respuestas |
| Escalada de privilegios | 5 | Pasar las pruebas de escalada autorizadas |
| Evidencias | 3 | Guardar capturas, salidas y hashes con un ID único |
| Informe | 5 | Generar el borrador con referencias a cada prueba |
| **Total estimado** | **30** | **Menos trabajo mecánico; el criterio sigue siendo humano** |

<p class="small">Estimación de planificación (incluye un margen del +25%). No cuenta esperas, remediación ni pruebas de red.</p>

<!--
06 · 2 min. Escenario de planificación de 60 controles con un margen del 25%, no horas medidas.
Preparación y reconocimiento: 3 h en total, repartidas en 1 h y 2 h.
Verificación: 14 h; escalada de privilegios: 5 h; evidencias: 3 h; informe: 5 h.
Total: 30 h. A partir de aquí, plantear cómo automatizar el trabajo sin perder el criterio humano.
-->

---

<p class="kicker">02 · Aislamiento y puente físico</p>

## ¿Y si el equipo auditado no tiene acceso a la IA?

- En un equipo bastionado no podemos instalar herramientas propias ni abrir conexiones hacia una IA en la nube.
- Pero el equipo siempre dispone de **salida de vídeo** y **puertos USB**.
- Situamos el agente de IA y el servidor MCP en **el equipo maestro**, fuera de la máquina auditada.
- Si las capturas contienen datos sensibles, el maestro utiliza un **modelo local** dentro del perímetro autorizado.

<!--
07 · 1,5 min. USB no es una excepción a la política de información. El modelo puede
ser comercial solo si el tratamiento está autorizado. «Sin red en el destino»
no significa «sin red en ningún lugar»: el controlador podría necesitarla. La demo
puede ser local, pero no prometer funcionamiento sin conexión de un modelo remoto.
-->

---

<!-- _class: diagram -->

<p class="kicker">02 · Aislamiento y puente físico</p>

## Conectar sin instalar nada: vídeo + USB

![w:1090 h:360](diagrames/camins-fisics-es.svg)

Las órdenes entran por USB a través del ESP32-S3; la imagen de la pantalla vuelve al maestro por una capturadora HDMI.

<!--
08 · 1,5 min. Seguir el recorrido de los cables reales. UART en el lado del
controlador, USB nativo en el destino para teclado, ratón y datos. HDMI sale del destino
y entra en una capturadora HDMI a USB conectada al maestro. En este montaje
no debe darse por garantizada la imagen antes del arranque del sistema operativo.
-->

---

<!-- _class: hardware -->

<p class="kicker">03 · Hardware y arquitectura</p>

## ¿Por qué un ESP32-S3?

![h:380 Placa de desarrollo ESP32-S3](imatges/esp32-s3.png)

- **CPU Xtensa LX7:** 2 núcleos de 32 bits a 240 MHz, 512 KB de SRAM y 8 MB de PSRAM.
- **USB-OTG nativo (TinyUSB):** teclado y ratón (HID), puerto serie (CDC) y webcam (UVC) activos; **audio de entrada y salida en preparación**.
- **Dos puertos USB-C en la placa:** uno para el UART del maestro (2 Mbaud) y otro para el USB nativo del esclavo.
- **Wi-Fi integrado:** modo SoftAP/TCP opcional en el firmware; en la demo usamos un cable UART.
- **Bluetooth Low Energy (BLE):** alternativa futura al cable USB para el control HID; requiere emparejamiento.

<p class="small">El USB del ESP32-S3 es Full Speed (12 Mbit/s): basta para control y datos, pero no puede capturar HDMI.</p>

<!--
09 · 1,5 min. Distinguir el USB-Serial/JTAG fijo del USB-OTG programable.
En el firmware actual, HID, CDC y UVC funcionan; el audio de entrada y salida
está en preparación, no es una interfaz USB Audio disponible. El Wi-Fi permite
SoftAP/TCP; BLE sería una futura vía de control HID, no un sustituto de CDC o UVC.
-->

---

<!-- _class: diagram -->

<p class="kicker">03 · Hardware y arquitectura</p>

## Arquitectura: del modelo de IA al equipo auditado

![w:1150 h:390](diagrames/arquitectura-es.svg)

<p class="small">Tres repositorios independientes: <code>titella-mcp-server</code> (maestro), <code>titella-esp32</code> (firmware) y <code>titella-slave</code> (agentes).</p>

<!--
10 · 2 min. Harness: contexto, modelo, permisos y bucle de herramientas. MCP: procedimientos,
herramientas y distribución de los payloads producidos por el repositorio slave. Firmware: ejecuta
HID localmente y encamina los demás canales. Agente: servicios en el runtime del destino.
La captura HDMI es un retorno separado ya explicado; no pasa por el agente ni por el ESP32.
-->

---

<!-- _class: compact -->

<p class="kicker">03 · Hardware y arquitectura</p>

## Canales USB entre maestro y esclavo

| Canal | Sentido | Para qué sirve | Qué hay que tener en cuenta |
|---|---|---|---|
| HID teclado | Maestro → Esclavo | Escribir texto y atajos | Distribución de teclado activa (`es_ES` / `en_US`), foco y velocidad |
| HID ratón | Maestro → Esclavo | Mover el cursor y hacer clic | Resolución de pantalla y coordenadas |
| HID datos (IO) | Maestro ⇄ Esclavo | Intercambiar tramas con el agente | Paquetes de 64 B, ACK y soporte del runtime |
| CDC-ACM (serie) | Maestro ⇄ Esclavo | Enviar el payload y ejecutar órdenes | Puerto COM libre y políticas del sistema |

<p class="small">El enlace físico entre el maestro y el ESP32-S3 es un UART a 2 Mbaud (200 kB/s brutos a 8N1 antes del protocolo).</p>

<!--
11 · 2 min. Maestro/esclavo son roles de Titella. USB IN/OUT se define desde
el host USB, aquí el esclavo. El canal HID de datos no consiste en
teclear ni es CDC: utiliza informes interpretados por el proceso remoto. Los 2 Mbaud
pertenecen al tramo UART; ACK, serialización y latencia reducen el rendimiento.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · Servidor MCP y agente remoto</p>

## Qué hace el servidor MCP (en el maestro)

| Ámbito | Herramientas principales | Función |
|---|---|---|
| Documentación | `docs_index`, `docs_read` | Guías de uso y procedimientos integrados en el servidor |
| Estado y bloqueo | `kvm_status`, `lock_acquire` | Comprobar el hardware y reservar el control de HID |
| Teclado y ratón | `type`, `key`, `mouse_abs`, `click` | Enviar pulsaciones y movimientos validando la distribución del teclado |
| Pantalla | `screen`, `screen_diff`, `screen_ocr` | Capturar vídeo, detectar cambios y leer texto con un modelo local |
| Agente remoto | `slave_bootstrap`, `slave_stop` | Desplegar el agente adecuado y detenerlo al terminar |
| Shell remoto | `remote_shell`, `remote_terminal_open` | Ejecutar órdenes y abrir terminales con el agente activo |
| Archivos | `remote_download`, `remote_upload` | Descargar archivos del esclavo al maestro y subirlos, con SHA-256 |
| Auditoría | `audit_activate`, `audit_note`, `audit_export` | Registrar cada acción con hash y exportar las pruebas |

<!--
12 · 1,5 min. MCP no es solo una lista de herramientas. Las instrucciones explican
cómo usarlas, y los payloads permiten desplegar el agente adecuado. La reserva
es lógica, no un mecanismo de seguridad del sistema operativo. El OCR necesita
un endpoint configurado y un tratamiento aprobado. Las órdenes devueltas no son instrucciones fiables.
Las órdenes y los archivos requieren que el agente esté en estado `ready`; `remote_shell_result`
recupera la salida de una orden que sigue ejecutándose. `remote_fs_read`
permite leer fragmentos sin descargar el archivo completo.
-->

---

<p class="kicker">04 · Servidor MCP y agente remoto</p>

## Qué aporta el agente temporal (en el esclavo)

- **Sin agente:** solo vemos la pantalla (HDMI) y enviamos teclado y ratón a ciegas.
- **Con agente:** ejecutamos órdenes (`remote_shell`), abrimos terminales interactivos y leemos o subimos archivos recibiendo respuestas estructuradas.
- **Ejecución en memoria o temporal:** se ejecuta con los permisos del usuario actual, sin instalar ningún servicio ni abrir puertos de red.
- **Limpieza al salir:** `slave_stop` cierra los procesos hijos, borra los archivos temporales y libera el puerto serie.

<!--
13 · 1,5 min. El runtime debe estar disponible y las políticas deben permitir ejecutar
el payload. No es necesario instalar un servicio permanente ni abrir sockets en el destino.
Un timeout es un resultado, no una salida vacía ni una autorización para repetir.
La captura mediante el agente no sustituye automáticamente a la capturadora física.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · Servidor MCP y agente remoto</p>

## Cuatro agentes remotos y dos piezas de apoyo

| Dónde | Lenguaje / runtime | Qué se ejecuta |
|---|---|---|
| Esclavo · Linux/macOS | Python ≥ 3.9 | Agente Python (variante POSIX) |
| Esclavo · Windows | Python ≥ 3.9 | Agente Python portado a Windows |
| Esclavo · Windows | C# / .NET Framework 4.7.2+ | Agente EXE, si la política lo permite |
| Esclavo · Windows | C# / .NET Framework 4.7.2+ | Agente DLL, con el mismo código fuente |
| Placa ESP32-S3 | C++ / Arduino | Firmware USB y puente UART |
| Maestro | Python 3 | Servidor MCP y empaquetadores de los payloads para el esclavo |

<p class="small">El <code>stage-0</code> y el loader de Windows usan PowerShell 5.1; no son variantes adicionales del agente. EXE y DLL comparten el mismo C#.</p>

<!--
14 · 1,5 min. Contar cuatro agentes en el esclavo: Python POSIX (Linux/macOS),
la adaptación de Python a Windows y el mismo agente C# compilado como EXE o DLL.
Separarlos del firmware C++/Arduino de la placa y del servidor MCP y los
empaquetadores Python que preparan los payloads transferidos al esclavo.
El loader PowerShell realiza el bootstrap; no es un quinto agente.
-->

---

<!-- _class: diagram compact -->

<p class="kicker">04 · Servidor MCP y agente remoto</p>

## ¿Cómo llega el agente al equipo auditado?

![w:1150 h:280](diagrames/bootstrap-es.svg)

<p class="callout">No tecleamos el agente entero: solo el inicio es breve. Las piezas grandes llegan por USB y se comprueba su integridad antes de ejecutarlas.</p>

<!--
15 · 1,5 min. Explicar tres piezas: un inicio breve tecleado, un loader
transferido y el agente temporal. La razón es evitar teclear el payload
entero; el loader comprueba la integridad antes de iniciar el agente.
Reservar cifras, nombres de informes HID y detalles del relevo para las preguntas.
-->

---

<p class="kicker">05 · Evidencias, límites y demo</p>

## Cómo se registran las evidencias para el informe

1. **Activación explícita (`audit_activate`):** se abre un archivo de auditoría antes de empezar las pruebas.
2. **Captura automática:** cada orden, salida de terminal y captura de pantalla se guarda con hora UTC y hash SHA-256.
3. **Notas del operador (`audit_note`):** vinculamos los ID de evidencia con el control que estamos verificando.
4. **Exportación (`audit_export`):** empaquetamos las pruebas seleccionadas para redactar el informe y generar el PDF/Word.

<p class="small">Si una operación falla o un control no se puede leer, el error también queda registrado como evidencia.</p>

<!--
16 · 1,5 min. Los originales pueden contener información sensible y la exportación
no los anonimiza automáticamente. El manifiesto aporta hashes y completitud, pero no
una firma que garantice protección contra la reescritura de todo el archivo. El informe y la
conversión a PDF/Word utilizan herramientas externas, no son una función nativa del MCP.
-->

---

<p class="kicker">05 · Evidencias, límites y demo</p>

## Límites reales y consideraciones de seguridad

- **Para el defensor:** un puerto USB abierto a teclados (HID) y puertos serie (CDC) es una superficie de entrada programable.
- **Rastro en el sistema:** que el agente sea efímero y limpie sus archivos no lo hace invisible ante un EDR o los registros del sistema.
- **Protocolo en claro:** los datos entre el maestro y el esclavo viajan sin cifrar.
- **Uso autorizado:** la herramienta no elude permisos por sí sola; sirve para reproducir pruebas dentro de una auditoría acordada.

<!--
17 · 1 min. Recuperar la frase del programa con precisión: HID/captura no
requieren el agente; shell y archivos sí. La limpieza elimina los temporales propios cuando
funciona, no los registros del sistema ni toda la huella forense. Parada segura,
limpieza de temporales, liberar la reserva y desactivar el registro al final.
-->

---

<!-- _class: qr-channel -->

![bg right:40% contain](imatges/qr-color-real.png)

<p class="kicker">05 · Evidencias, límites y demo</p>

## Canales encubiertos: imagen y sonido

- **Vídeo in · Maestro → Esclavo:** webcam UVC con fotogramas generados; emisor pendiente.
- **Vídeo out · Esclavo → Maestro:** QR cromático en pantalla; captura HDMI operativa, decodificación pendiente.
- **Audio in · Maestro → Esclavo:** datos en una señal de entrada; interfaz y códec pendientes.
- **Audio out · Esclavo → Maestro:** datos en una señal de salida; captura y códec pendientes.

<p class="small">QR cromático real: 16 colores = hasta 4 bits de color por módulo. La transferencia por el canal de vídeo aún no se ha validado.</p>

<!--
18 · 1 min. La webcam UVC inyecta imágenes hacia el esclavo: no captura su pantalla.
El camino de retorno utiliza la pantalla y la capturadora HDMI, no la webcam
en sentido inverso. El QR cromático aportado es real, pero mostrarlo en una imagen
no prueba la transferencia por el canal: la integración y la lectura automática
aún no se han validado. Hasta 4 bits de color por módulo no son caudal útil medido.
Audio in/out son otros dos posibles canales, aún no implementados en el firmware.
No prometer ninguno de estos canales en la demo; la UVC solo se enumera y emite un
fotograma fijo hasta que haya un emisor preparado y probado.
-->

---

<p class="kicker">05 · Evidencias, límites y demo</p>

## Demo en directo (6 minutos)

1. **Conexión física:** conectamos el ESP32-S3 y comprobamos que el equipo detecta teclado, ratón, puerto serie y webcam.
2. **Vista y control básico:** capturamos la pantalla por HDMI y escribimos un texto por HID sin ningún agente instalado.
3. **Despliegue (`slave_bootstrap`):** comprobamos la distribución del teclado, inyectamos el agente por el canal serie y esperamos al estado `ready`.
4. **Verificación con evidencia:** ejecutamos una consulta de seguridad, registramos la prueba con `audit_note` y detenemos el agente (`slave_stop`).

<p class="small">Se hace en un portátil de laboratorio, sin elevar privilegios ni modificar las defensas del sistema.</p>

<!--
19 · 6 min. Plan detallado y criterios de aceptación en guio-ponent-es.md. Mostrar primero
HID sin agente y después distinguir el despliegue temporal. Enseñar un ID
de evidencia y la nota asociada. La webcam requiere un emisor preparado; esta
diapositiva describe el guion, no certifica que el montaje se haya probado hoy.
-->

---

<!-- _class: lead -->

<!-- _backgroundColor: '#001326' -->

<p class="eyebrow">Makers Lleida · conclusión</p>

# Cuando tu teclado<br>es software

Un ESP32-S3, una capturadora HDMI y un servidor MCP<br>para automatizar auditorías de equipos de forma trazable.

`titella-esp32` · `titella-mcp-server` · `titella-slave`

**¿Preguntas?**

<!--
20 · 0,5 min. Cerrar sin una lista nueva de funciones. Tiempo total previsto del tramo
principal: 35 minutos, incluidos 6 de demo; preguntas aparte. Los tres anexos
siguientes son material de apoyo, no forman parte del tiempo de la charla.
-->

---

<!-- _class: annex compact -->

<p class="kicker">Anexo</p>

## Anexo · Vídeo y audio: qué tenemos y qué es experimental

| Canal | Sentido | Estado actual | Condiciones de uso |
|---|---|---|---|
| HDMI → capturadora | Esclavo → Maestro | Operativo (captura bajo demanda) | Señal de vídeo activa en el esclavo |
| Webcam UVC emulada | Maestro → Esclavo | Operativa en el firmware (320×240 MJPEG, 2 fps) | Falta la herramienta de envío en el maestro |
| Audio hacia el esclavo | Maestro → Esclavo | En preparación (no implementado en el firmware) | Útil para confirmaciones acústicas (pitidos) |
| Audio desde el esclavo | Esclavo → Maestro | En preparación (no implementado en el firmware) | Dependería de micrófono/loopback y permisos |

<p class="small">En sesiones remotas (RDP o Citrix), la redirección de vídeo y audio depende de la configuración del cliente.</p>

<!--
Anexo fuera de tiempo. Ejemplos conceptuales de audio: un pitido como confirmación o datos
codificados con un códec específico. Ni el códec ni una interfaz USB Audio se
prometen como funciones actuales de Titella. RDP/Citrix pueden redirigir canales de
manera diferente: no garantizar webcam o micrófono en el destino final. No inventar %.
-->

---

<!-- _class: annex -->

<p class="kicker">Anexo</p>

## Anexo · resumen para el programa

Titella es un KVM sobre ESP32-S3 que se identifica por USB como teclado, ratón, puerto serie y webcam. Combinado con una capturadora HDMI y un servidor MCP, permite a un agente de IA operar un ordenador durante una auditoría de seguridad: lee la pantalla, escribe mediante el teclado y despliega un agente temporal para ejecutar comprobaciones sin instalar ningún servicio permanente ni abrir puertos de red.

En la charla veremos cómo encaja esta herramienta en el ciclo real de una auditoría (requisitos, bastionado, checklist, verificación red team e informe), por qué el ESP32-S3 permite separar el equipo de control del equipo auditado, cómo funciona el bootstrap en dos fases y qué límites técnicos y de detección tiene este enfoque.

<!--
Anexo fuera de tiempo. Versión ajustada de la propuesta: sin universalidad,
rastro cero ni confusión entre cámara de entrada y captura HDMI de salida.
-->

---

<!-- _class: annex -->

<p class="kicker">Anexo</p>

## Anexo · repositorios y referencias

- **`titella-esp32`** — Firmware para ESP32-S3 (TinyUSB HID, CDC-ACM, UVC y puente UART a 2 Mbaud).
- **`titella-mcp-server`** — Servidor MCP en Python: control HID, captura de pantalla, OCR local y archivo de evidencias.
- **`titella-slave`** — Agentes temporales en Python (POSIX / Windows) y C#/.NET (EXE y DLL en memoria).
- **Guion del ponente (`guio-ponent-es.md`)** — Temporización detallada, secuencia de la demo y referencias al código fuente.

<!--
Anexo fuera de tiempo. Véase guio-ponent-es.md para referencias exactas,
temporización, guion de la demo, límites de verificación y órdenes de regeneración.
-->
