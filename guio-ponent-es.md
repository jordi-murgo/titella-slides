# Titella KVM · guía del ponente

Charla en español para Makers Lleida. Público intermedio: makers, seguridad, electrónica y programación. **35 minutos, con 6 minutos de demo; preguntas aparte.** Las tres diapositivas de anexo no entran en el tiempo principal.

## Temporización

| Diapositiva | Idea | Minutos |
|---|---|---:|
| 1 | Pregunta inicial: qué es auditar y cómo comprobamos el bastionado | 1 |
| 2 | Ciclo completo de auditoría y retorno de la remediación | 2 |
| 3 | Ejemplo: programa autorizado, programa bloqueado y comprobación del motivo | 1,5 |
| 4 | Ejemplo metodológico: almacenamiento USB | 2 |
| 5 | Reconocimiento, verificación local y privilege escalation | 2 |
| 6 | Coste manual estimado: 30 horas para 60 controles locales | 2 |
| 7 | Equipos sin conexión a IA comercial | 1,5 |
| 8 | Dos caminos físicos: acciones USB y retorno HDMI | 1,5 |
| 9 | ESP32-S3: USB, UART, Wi-Fi y BLE | 1,5 |
| 10 | Harness, MCP, firmware y proceso remoto | 2 |
| 11 | HID teclado/ratón, IO y CDC-ACM | 2 |
| 12 | Qué aporta el MCP | 1,5 |
| 13 | Qué aporta el agente | 1,5 |
| 14 | Cuatro agentes remotos y dos piezas de soporte | 1,5 |
| 15 | Inicio breve → loader → agente temporal | 1,5 |
| 16 | De las operaciones al informe | 1,5 |
| 17 | La parte incómoda: confianza y huella | 1 |
| 18 | Imagen y sonido como canales encubiertos conceptuales | 1 |
| 19 | Demo con hardware real | 6 |
| 20 | Cierre y preguntas | 0,5 |
| **Total principal** | | **35** |

## Hilo narrativo y transiciones

### De la protección al contraste

«Tenemos un documento que dice cómo debe estar protegido un equipo. Alguien lo configura. Pero ¿cómo sabemos que lo que dice el documento ocurre realmente?»

Recorrer requisitos → bastionado → checklist → verificación red team → informe → remediación. En el gráfico, Endpoint Security / IT Security ocupa la izquierda (requisitos, bastionado y remediación) y red team la derecha (checklist, verificación e informe). Remediar es corregir configuración o volver al requisito/diseño mediante una decisión aprobada; no es cambiar el criterio para hacer encajar un resultado. Después se vuelve a verificar.

### De los ejemplos al flujo y al coste

Primero, contrastar el programa permitido y el bloqueado; después, el pendrive denegado y el teclado HID admitido. Con los ejemplos establecidos, explicar las seis fases y cuánto cuesta verificarlas a mano.

Dentro de la fase red team, seguir este orden: preparación → reconocimiento → verificación de los controles → privilege escalation → evidencias → informe. La escalada de privilegios solo se prueba cuando el alcance lo autoriza, sin desactivar defensas y con condiciones de parada.

La verificación adversarial local no es una campaña sobre todo el dominio. El alcance y los permisos se acuerdan antes. Comparar un caso que se debe permitir con uno que se debe denegar, cuando el requisito lo prevea. Conservar orden, resultado, contexto, mecanismo y límites. No dar por bueno un control solo porque no se ha podido leer.

La tabla de 60 controles es **una hipótesis de planificación**, no un registro de horas ni un benchmark:

- Se usa el extremo superior de las estimaciones con el margen del 25%, redondeado a horas enteras. El margen no se vuelve a aplicar al total.
- Preparación: 1 h. Reconocimiento: 2 h. La partida conjunta se redondea de 2,5 h a 3 h y se reparte, sin duplicarla.
- Verificación: 14 h para los 60 controles locales, hipótesis de planificación y no tiempo observado.
- Privilege escalation: 5 h de reserva de planificación, no un dato medido.
- Evidencias: 3 h. Informe y revisión: 5 h.
- Total del escenario: 30 horas, sin esperas, remediación, controles centrales ni pruebas largas. El orden de las filas coincide con las seis fases de la diapositiva 5.
- No atribuir a Titella un ahorro porcentual sin una comparación de campañas equivalentes.

### Del contraste al acceso

«Ahora imaginemos que este equipo no puede conectarse a una IA comercial ni instalar un asistente. Pero sigue teniendo pantalla y aceptando periféricos.»

El modelo y el harness pueden vivir en el equipo de control. Esto **no autoriza la exportación de datos**. Si las capturas o los resultados no pueden salir, usar un modelo local o automatización determinista en el perímetro aprobado. Una IA comercial en el controlador aún necesita conexión: no prometer una demo completamente offline en ese caso.

### De los conectores al sistema

Enseñar los dos USB de la placa y el cable de vídeo. El puente USB-UART del controlador no es el puerto USB-OTG que enumera ante el destino: ese transporta teclado, ratón y datos. La capturadora convierte la salida HDMI del destino en imagen USB para el maestro; no pasa por el ESP32-S3.

Las capacidades de los periféricos no garantizan que una política, un escritorio remoto o una aplicación los admita. La probabilidad de éxito es **desconocida sin medidas**. Si se quiere cuantificar, fijar OS, políticas, permisos, transporte y caso; repetirlo y publicar éxitos/intentos, no un porcentaje inventado por tipo de canal.

Las velocidades de las diapositivas son de configuración o descriptor:

- UART: 2.000.000 baudios; a 8N1 son 10 bits por byte, techo aritmético de 200.000 B/s antes del protocolo.
- USB del S3: Full Speed, 12 Mbit/s de bus, compartidos por las funciones del dispositivo compuesto.
- Reports HID de datos: 64 bytes en el flujo; el protocolo y los ACK consumen una parte.
- UVC emulada: descriptor 320 × 240, MJPEG a 2 fps; no es una medida del ritmo de cambio de imagen desde el controlador.
- No hay caudal útil medido de CDC/HID ni de un canal acústico. El audio de entrada y salida está en preparación, todavía no implementado en el firmware; el BLE es una posible alternativa futura para el control HID, no para todas las funciones USB.

La diapositiva 18 presenta cuatro sentidos posibles, no cuatro transportes operativos. El vídeo de entrada es la webcam UVC emulada, que hoy repite un JPEG fijo porque falta el emisor en el maestro. El vídeo de salida vuelve por la pantalla del esclavo y la capturadora HDMI: el QR cromático aportado es real, pero no se ha verificado su lectura a través de ese canal ni la integración con Titella. Con 16 colores se pueden representar hasta 4 bits de color por módulo antes de sincronización, corrección de errores y compresión de vídeo; esto no es una medida de caudal. El audio de entrada (maestro → esclavo) y de salida (esclavo → maestro) solo son vías propuestas: interfaz, códec y captura aún pendientes. En RDP no dar por hecha la redirección de webcam ni de audio; depende del cliente y de la sesión.

### De las herramientas y el bootstrap en tres piezas a la evidencia

El harness conserva contexto y toma decisiones dentro de los permisos. El MCP ofrece instrucciones y herramientas y consume payloads empaquetados por el repositorio slave. El firmware ejecuta HID y encamina canales. El agente proporciona servicios remotos con los permisos reales del usuario.

Cuando el agente está en estado `ready`, `remote_shell` ejecuta órdenes y `remote_terminal_open` abre una sesión interactiva; `remote_download` baja archivos del esclavo al maestro y `remote_upload` los sube, con verificación SHA-256. Sin agente, estas herramientas no están disponibles.

En la diapositiva 14, contar los cuatro agentes por separado: Python en Linux/macOS, la versión de Python portada a Windows y C#/.NET en Windows en EXE y DLL. El firmware de la placa es C++/Arduino; el servidor MCP y los empaquetadores son Python. EXE y DLL comparten código fuente; el loader de PowerShell no es un agente adicional.

En la diapositiva 15, explicar solo las tres piezas y por qué el primer paso debe ser breve. Los números y nombres de protocolo siguientes son contexto para preguntas, no contenido para proyectar.

**Por qué el bootstrap son tres piezas (y los pasos 1–3 preparan la primera):**
- Esta separación viene del transporte HID y del límite de texto tecleado, no del hecho de que el agente sea una DLL:
  1. **Línea PowerShell inicial:** pequeño lanzador que acumula líneas cortas (200 caracteres por frame) hasta el marcador `END`, decodifica Base64, descomprime y ejecuta. Esto evita el truncamiento de 254 caracteres de `[Console]::ReadLine()` en consolas interactivas de Windows.
  2. **Pasos 2–3 (`stage-0` tecleado por HID):** máximo **3.328 caracteres** (a 8 ms/carácter). Solo contiene los 4 P/Invokes mínimos para encontrar el ESP32 (`Get-PnpDevice`) y leer el **Mailbox `0x11`** mediante reports HID Feature de 64 B (**44 B útiles**, `SET` selecciona offset y `GET` devuelve el bloque, 4 intentos, 30 s).
  3. **Paso 4 (`Loading loader …`):** el `stage-0` descarga por USB el loader completo (`windows.ps1.tmpl`) y el único archivo de transporte HID del runtime (`HidByteStream.cs` o `hid_transport.py`), comprueba su SHA-256 y los activa.
  4. **Paso 5 (`Loading agent …`):** el loader completo habla el protocolo de transferencia (`begin`/`data`/`commit`) sobre **HID `0x10`** (54 B útiles por report de 64 B) o CDC (`loader.push` de 512 caracteres / tramas JSON `data_b64` de 512 B). Se muestra un punto por cada bloque aceptado.
  5. **Relevo y ejecución:** el loader responde `commit`, **cierra el canal y libera el mutex `Local\Titella.Hid.<serial>`** antes de arrancar el agente. Compila el mismo código C# con `csc` (`/target:exe` o `/target:library`); en modo DLL, lanza un proceso PowerShell aparte (`LoadFrom`), el agente recupera el canal y la consola inicial queda libre.

**Contexto técnico para preguntas (no se proyecta):**
- **Lenguajes:** PowerShell 5.1 para el `stage-0` y el loader completo (`titella-slave/loaders/*.ps1.tmpl`), C# (.NET Framework 4.7.2) para el agente y `HidByteStream.cs`, C++/Arduino para el firmware (`HidDataProtocol.cpp`, sin PlatformIO) y Python 3 para la orquestación y el empaquetado (`bootstrap.py`, `build_support.py`).
- **Por qué no hay ventana deslizante:** el cuello de botella es la memoria y el determinismo en el microcontrolador (*nothing buffered in firmware RAM*). Aunque la capa `0x10` ya tiene secuencia de 16 bits y ACK acumulativo, una ventana deslizante exigiría memoria intermedia de recepción y retransmisión por rangos en la RAM del ESP32-S3. Por eso `HidByteStream` admite un solo `DATA` en vuelo (`_pendingValid`, `_txLength`) y espera el ACK antes de enviar el siguiente.

El MCP registra sus operaciones, no todo el sistema operativo. Un manifest con hashes ayuda a comprobar integridad respecto a los bytes conservados, no da una firma ni protección contra quien puede reescribir todo el directorio. Los informes y sus exportaciones PDF/Word se generan con herramientas externas al servidor MCP.

## Demo de seis minutos

**Estado de esta guía:** preparación de la charla, sin prueba física del rig en esta tarea. No equivale a un ensayo superado.

### Condiciones antes de salir al escenario

- Portátil de laboratorio autorizado, sin datos personales, con copia/recuperación disponibles. No usar un equipo de cliente.
- Dispositivo compuesto, señal HDMI y controlador comprobados en el mismo OS y con los mismos cables que se usarán en la sala.
- Runtime de la variante elegida disponible. No instalar Python ni desactivar restricciones durante la demo. Preferir la variante Windows DLL solo si ya se ha ensayado; no elegirla como supuesta evasión.
- Modelo local o conexión del controlador disponible y autorizada. No depender del Wi-Fi del congreso para el canal UART.
- Aplicación de cámara con permisos en el portátil. Comprobar la enumeración UVC separadamente de la visualización de un fotograma.
- El firmware implementa `video_begin`, `video_chunk`, `video_commit`, `video_status` y `video_stop`, pero **no se ha encontrado emisor, CLI ni herramienta MCP de carga de JPEG en el controlador**. Por tanto, el cambio de imagen en directo no queda listo para esta edición: solo se puede anunciar después de disponer de un emisor y de un ensayo exitoso. Sin esto, mostrar enumeración y explicar honestamente el límite; no mostrar una imagen insertada por otro camino como si fuera la webcam.

### Pasos y criterios observables

| Ventana | Acción | Qué se debe ver |
|---|---|---|
| 0:00–0:45 | Enchufar USB nativo y mostrar el gestor de dispositivos | Teclado/ratón, CDC y cámara UVC enumerados; todavía sin agente desplegado |
| 0:45–1:15 | Captura de pantalla desde el controlador | Escritorio real del destino por el camino HDMI |
| 1:15–2:00 | Escribir un texto del público en un editor vacío y mover el cursor | Efecto visible de HID, sin ejecutar órdenes del público |
| 2:00–4:30 | Desplegar la variante ensayada y ejecutar una consulta permitida | Estado `ready`, resultado estructurado e identificador de evidencia |
| 4:30–5:30 | Abrir cámara y, solo con emisor ensayado, cambiar el JPEG | Imagen sintetizada diferenciable de la pantalla; si no hay emisor, decirlo |
| 5:30–6:00 | Mostrar nota de evidencia y detener ordenadamente | Sin jobs/terminales/transferencias pendientes; parada y reserva liberadas |

La nota de evidencia puede registrar la observación del sensor EDR local. Esta lectura no prueba recepción en el SOC ni monitorización central. No prometer que un portátil limpio tenga un EDR concreto; un resultado ausente o denegado también se explica, sin fabricar una conformidad.

### Secuencia MCP del tramo con agente

1. Leer la documentación empaquetada y seleccionar instancia y auditoría de laboratorio explícitas.
2. Activar la auditoría antes de las operaciones; consultar `audit_status` y `kvm_status`.
3. Captura nueva; adquirir reserva con `lock_acquire`.
4. Verificar empíricamente la distribución del teclado en el terminal destinatario. Escribir una prueba sin Enter, capturarla y borrarla. No usar `layout_confirmed=true` como una suposición.
5. `slave_bootstrap` con plataforma, distribución e implementación ensayadas; observar el estado real.
6. Una consulta inocua autorizada con `remote_shell`; revisar resultado, errores y límites antes de avanzar.
7. `audit_note` con los identificadores devueltos por el registro; no inventarlos.
8. Terminar o cancelar operaciones pendientes, cerrar terminales y transferencias, `slave_stop`, `lock_release` y `audit_deactivate` al final.

La finalización es parte del guion, no un detalle para hacer mientras comienzan las preguntas. Un fallo de grabación exige detener las nuevas acciones auditadas y conservar el límite, no continuar aparentando una evidencia íntegra.

### Si algo falla

Detener el paso que ha fallado, liberar teclas con `release_all` si hace falta y explicar el error visible. No repetir intentos a ciegas ni modificar políticas en escena. Una grabación de reserva, si se prepara, se etiqueta como grabación; aquí no se ha creado ninguna. Nunca decir que una demo ha ido bien porque la placa ha confirmado el envío de una tecla.

## Alineación con el texto enviado al congreso

| Formulación inicial | Formulación del deck y motivo |
|---|---|
| «Un ESP32… que controla un agente de IA» | «…dirigido por un agente de IA»: la dirección del control es la contraria |
| «Cualquier ordenador» | Destino compatible y autorizado; depende de USB, políticas y runtime |
| «Sin instalar nada» | Sin servicio persistente; el modo con agente sí transfiere y ejecuta un payload temporal |
| «Protocolo serie binario» | v1: JSON UTF-8 terminado en LF y Base64; el tramo de reports HID sí es binario |
| «No deja rastro» | Limpieza de temporales propios cuando finaliza correctamente; no elimina telemetría ni garantiza ausencia de artefactos |
| «Cámara actualizada por serie en directo» | Hay canal de firmware; no se ha encontrado el emisor en el controlador. No dar el paso por ensayado |
| «Abierto / código abierto» | No se ha encontrado una licencia declarada en los archivos raíz de los tres repositorios; confirmar la licencia antes de afirmar esta condición |

No se ha enviado ni publicado ninguna modificación del texto a la organización. La diapositiva de anexo contiene una propuesta revisada para el programa.

## Fuentes técnicas consultadas

Localizadores sobre los repositorios hermanos en el momento de preparar el deck. No son verificación del estado físico del dispositivo ni de la visibilidad pública de los repositorios.

| Afirmación | Fuente |
|---|---|
| USB compuesto y UVC, JPEG fijo y descriptor | `../titella-esp32/README.md:3–7,41–80,82–89` |
| Operaciones de carga de vídeo | `../titella-esp32/README.md:48–61` |
| UART y Wi-Fi SoftAP opcional | `../titella-esp32/README.md:203–224` |
| HID de datos, reports y ACK | `../titella-esp32/README.md:290–323` |
| BLE/USB Audio no encontrados en la implementación | Contraste de `.ino`, `libraries/`, archivos HID/Video/UVC y mapa de enlaces del firmware; no equivale a ausencia de BLE en el chip |
| Herramientas, instrucciones y archivo de auditoría | `../titella-mcp-server/README.md:125–134,214–309,350–379` |
| Registro, gaps y exportación sin anonimizar | `../titella-mcp-server/src/titella/_docs/audit-mode.md` |
| Cuatro variantes y runtimes | `../titella-slave/README.md:14–29` y `docs/bootstrap-windows-python.md` |
| Framing JSON, Base64 y direcciones | `../titella-slave/docs/serial-protocol.md:75–100` |
| DLL y telemetría | `../titella-slave/docs/bootstrap-windows.md:118–138,420–426` |
| Bootstrap y limpieza | `../titella-slave/docs/bootstrap-python.md`, `docs/bootstrap-windows.md`, `docs/bootstrap-windows-python.md` |

Los remotos locales apuntan a:

- https://github.com/jordi-murgo/titella-esp32
- https://github.com/jordi-murgo/titella-mcp-server
- https://github.com/jordi-murgo/titella-slave

Algunos README citan versiones antiguas de los assets; por eso no se fija una versión en las diapositivas. Los procedimientos servidos por el MCP y el estado que responde el rig deben coincidir con el montaje del día.

## Archivos y regeneración

- `titella-auditories-es.md`: fuente Marp de esta edición, con notas por diapositiva.
- `titella-auditories-es.pdf`: copia para proyectar sin navegador.
- `titella-auditories-es.html`: presentación navegable con notas Marp.
- `diagrames/*-es.mmd`: fuentes Mermaid en español; los SVG `-es` son derivados para Marp.
- `imatges/titella-kvm-portada.png`: ilustración aportada para la portada, conservada entera.
- `imatges/esp32-s3.png`: fotografía vertical de la placa aportada para la diapositiva 9, de 295 × 624 píxeles, sin recortar.
- `imatges/qr-color-real.png`: QR cromático real aportado para la diapositiva 18, conservado entero.

Regenerar siempre en este orden: `.mmd` → `.svg` → HTML → PDF. Marp lee los SVG, no los `.mmd`; regenerar solo el HTML o el PDF mantiene los diagramas antiguos.

En esta máquina, Mermaid CLI falló al abrir Chrome. El procedimiento utilizado renderiza los SVG con Mermaid dentro de un navegador gestionado, genera el HTML con Marp CLI e imprime el PDF con `Page.printToPDF` (`preferCSSPageSize=true`, `printBackground=true`).

En un entorno donde Mermaid CLI pueda abrir Chrome, las órdenes equivalentes son:

```bash
export PUPPETEER_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
for f in diagrames/*-es.mmd; do
  mmdc -i "$f" -o "${f%.mmd}.svg" -b transparent -w 1600 -H 900
done
marp --html --output titella-auditories-es.html titella-auditories-es.md
marp --html --pdf --allow-local-files --output titella-auditories-es.pdf titella-auditories-es.md
```

Conservar las carpetas `diagrames/` y `imatges/` junto al HTML. Las notas son para el ponente; los ejemplos no incluyen evidencias, identificadores ni capturas de clientes.

## Verificación de esta edición

- Los cuatro diagramas `-es.svg` se regeneraron desde Mermaid sin `foreignObject`; HTML y PDF `-es` se generaron con Marp.
- Navegador real: portada y diapositivas 9, 12, 14, 18 y 21 revisadas; el QR cromático real y las direcciones de vídeo/audio caben. Los diagramas de las páginas 2, 8, 10 y 15 se revisaron también en PDF. La comprobación de desbordamiento de las 23 secciones devolvió `[]`.
- PDF: 23 páginas de 960 × 540 puntos (16:9). La fuente española conserva los 23 bloques de diapositiva, 23 bloques de notas, la estructura de tablas y todos los valores numéricos de la original.
- Notas: 20 diapositivas principales con tiempos que suman 35 minutos; tres anexos fuera del tiempo.
- Ninguna operación sobre un rig ni ensayo físico de la demo. La limitación del emisor UVC sigue explícita.
