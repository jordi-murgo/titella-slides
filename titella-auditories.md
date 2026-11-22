---
marp: true
theme: default
size: 16:9
paginate: true
title: Titella KVM · quan el teu teclat és programari
description: Xerrada de Makers Lleida sobre ESP32-S3, USB i automatització d’auditories autoritzades.
lang: ca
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

<p class="eyebrow">Makers Lleida · maquinari + seguretat + IA</p>

# Titella KVM

Un ESP32-S3 per USB que fa de teclat, ratolí i transport de dades, **dirigit per un agent d’IA**.

<!--
01 · 1 min. Començar amb la pregunta: què és auditar un equip i com comprovem que el bastionat funciona?
La portada mostra la placa com a avançament; explicar-ne el paper després dels exemples, el flux i el cost.
Guió complet i fonts a guio-ponent.md. Les tres últimes diapositives són annexos.
-->

---

<!-- _class: diagram -->

<p class="kicker">01 · Metodologia d’auditoria</p>

## Auditar no és passar un escàner

![w:1150 h:390](diagrames/cicle-auditoria.svg)

L’informe no tanca el cicle: cada troballa torna al requisit o al bastionat i després es torna a provar.

<!--
02 · 2 min. A l’esquerra, Endpoint Security / IT Security: requeriments,
bastionat i remediació. A la dreta, red team: checklist, verificació i informe.
El bastionat es contrasta; les troballes tornen a l’equip que les ha de remediar.
Si el requisit és inviable o ambigu, es revisa formalment; no s’abaixa per donar el control per bo.
-->

---

<p class="kicker">01 · Metodologia d’auditoria</p>

## Exemple 1: control d’execució d’aplicacions

El requisit diu que l’usuari estàndard només pot executar binaris i llibreries autoritzats (AppLocker / WDAC).

1. **Cas positiu:** executem una aplicació permesa i comprovem que arrenca normalment.
2. **Cas negatiu:** provem un `.exe` o una `.dll` fora de llista (compilats per a la prova) i comprovem que es bloquegen.
3. **Atribució al log:** verifiquem l’esdeveniment de bloqueig al visor d’esdeveniments per confirmar quina regla ha actuat.

<p class="small">Si el binari falla perquè li falta una dependència o el runtime no coincideix, la prova no demostra que la política el bloquegi.</p>

<!--
03 · 1,5 min. Exemple conceptual, no resultat d’un client. Comparar un programa
autoritzat amb un de no autoritzat, dins l’abast acordat. Explicar com el registre
permet atribuir el bloqueig a la política. Un error d’arrencada no és una prova superada.

Si algú pregunta què són: AppLocker és el control d’aplicacions clàssic de Windows,
amb regles per ruta, editor o hash, aplicades pel servei AppIDSvc en mode usuari; si
aquest servei no corre, la política no s’aplica. WDAC és la integració de codi al
nucli: la política la imposa Code Integrity, no hi ha cap servei a aturar, i admet
mode auditoria. Els registres són Microsoft-Windows-AppLocker/EXE and DLL (8003
bloqueig, 8004 permís) i Microsoft-Windows-CodeIntegrity/Operational (3077 bloqueig,
3076 auditoria).
-->

---

<p class="kicker">01 · Metodologia d’auditoria</p>

## Exemple 2: bloquejar memòries USB (però no el teclat)

- **Requisit:** impedir la lectura i l’escriptura en emmagatzematge USB extraïble (`USBSTOR`).
- **Prova:** connectem un pendrive, consultem la política aplicada al registre i intentem llegir-ne un fitxer.
- **Evidència:** el dispositiu s’enumera al bus USB, el sistema denega el muntatge i en queda l’esdeveniment registrat.
- **El matís clau:** la política bloqueja la classe *Mass Storage*, però l’equip continua acceptant un **teclat USB (HID)**.

<p class="small">Aquesta separació per classes USB és el que permet controlar l’equip des de fora amb un ESP32-S3.</p>

<!--
04 · 2 min. Exemple de mètode, sense cap sortida ni dada real d’un client.
Un disc desconnectat no acredita bloqueig; una denegació de lectura de la política
tampoc. Diferenciar emmagatzematge USB de teclat HID: bloquejar un pendrive no
implica bloquejar totes les classes USB. Recuperar aquest contrast en presentar l’ESP32-S3.
-->

---

<p class="kicker">01 · Metodologia d’auditoria</p>

## Com treballem a la fase red team

1. **Preparació** — abast, compte de prova i regles d’aturada.
2. **Reconeixement** — usuaris, permisos i configuració que veiem des de l’equip.
3. **Verificació** — provem que cada control funcioni com diu la política.
4. **Privilege escalation** — mirem si es poden guanyar permisos dins l’abast autoritzat.
5. **Evidències** — guardem ordres, sortides, captures i hora exacta.
6. **Informe** — què falla, per què falla i com arreglar-ho.

<p class="small">Aquí «red team» vol dir verificar el bastionat de l’equip des de dins, no atacar tota l’organització.</p>

<!--
05 · 2 min. Després del reconeixement, verificar els controls i després provar
l’escalada de privilegis. Només proves autoritzades, amb condicions de parada i sense desactivar defenses.
Conservar els intents fallits i els errors. Una consulta denegada no demostra una protecció.
-->

---

<!-- _class: compact -->

<p class="kicker">01 · Metodologia d’auditoria</p>

## Quant costa fer-ho a mà?

| Fase (exemple amb 60 controls locals) | Hores | Què hi fa l’automatització |
|---|---:|---|
| Preparació | 1 | Carregar guions de prova ja validats |
| Reconeixement | 2 | Llistar usuaris, grups, serveis i polítiques |
| Verificació | 14 | Executar les comprovacions i recollir les respostes |
| Privilege escalation | 5 | Passar les proves d’escalada autoritzades |
| Evidències | 3 | Desar captures, sortides i hashes amb un ID únic |
| Informe | 5 | Generar l’esborrany amb referències a cada prova |
| **Total estimat** | **30** | **Menys feina mecànica; el criteri continua sent humà** |

<p class="small">Estimació de planificació (inclou un +25% de marge). No compta esperes, remediació ni proves de xarxa.</p>

<!--
06 · 2 min. Escenari de planificació de 60 controls amb un 25% de marge, no hores mesurades.
Preparació i reconeixement: 3 h en total, repartides en 1 h i 2 h.
Verificació: 14 h; privilege escalation: 5 h; evidències: 3 h; informe: 5 h.
Total: 30 h. A partir d’aquí, plantejar com automatitzar el treball sense perdre el criteri humà.
-->

---

<p class="kicker">02 · Aïllament i pont físic</p>

## I si l’equip auditat no té accés a la IA?

- En un equip bastionat no hi podem instal·lar eines pròpies ni obrir connexions cap a una IA al núvol.
- Però l’equip sempre té **sortida de vídeo** i **ports USB**.
- Posem l’agent d’IA i el servidor MCP a **l’equip mestre**, fora de la màquina auditada.
- Si les captures contenen dades sensibles, el mestre fa servir un **model local** dins del perímetre autoritzat.

<!--
07 · 1,5 min. USB no és una excepció a la política d’informació. El model pot
ser comercial només si el tractament està autoritzat. «Sense xarxa al destí»
no vol dir «sense xarxa enlloc»: el controlador podria necessitar-ne. La demo
pot ser local, però no prometre funcionament offline d’un model remot.
-->

---

<!-- _class: diagram -->

<p class="kicker">02 · Aïllament i pont físic</p>

## Connectar sense instal·lar res: vídeo + USB

![w:1090 h:360](diagrames/camins-fisics.svg)

Les ordres entren per USB a través de l’ESP32-S3; la imatge de la pantalla torna al mestre per una capturadora HDMI.

<!--
08 · 1,5 min. Seguir el recorregut dels cables reals. UART al costat del
controlador, USB natiu al destí per a teclat, ratolí i dades. HDMI surt del destí
i entra en una capturadora HDMI a USB connectada al mestre. En aquest muntatge
no s’ha de donar per garantida la imatge pre-OS.
-->

---

<!-- _class: hardware -->

<p class="kicker">03 · Maquinari i arquitectura</p>

## Per què un ESP32-S3?

![h:380 Placa de desenvolupament ESP32-S3](imatges/esp32-s3.png)

- **CPU Xtensa LX7:** 2 nuclis de 32 bits a 240 MHz, 512 KB de SRAM i 8 MB de PSRAM.
- **USB-OTG natiu (TinyUSB):** teclat i ratolí (HID), port sèrie (CDC) i webcam (UVC) actius; **àudio d’entrada i sortida en preparació**.
- **Dos ports USB-C a la placa:** un per a l’UART del mestre (2 Mbaud) i l’altre per a l’USB natiu de l’esclau.
- **Wi-Fi integrat:** mode SoftAP/TCP opcional al firmware; a la demo fem servir cable UART.
- **Bluetooth Low Energy (BLE):** alternativa futura al cable USB per al control HID; requereix aparellament.

<p class="small">L’USB de l’ESP32-S3 és Full Speed (12 Mbit/s): dóna de sobres per a control i dades, però no pot capturar HDMI.</p>

<!--
09 · 1,5 min. Distingir l’USB-Serial/JTAG fix de l’USB-OTG programable.
Al firmware actual, HID, CDC i UVC funcionen; l’àudio d’entrada i sortida
és en preparació, no una interfície USB Audio disponible. El Wi-Fi permet
SoftAP/TCP; el BLE seria un futur camí de control HID, no un substitut de CDC o UVC.
-->

---

<!-- _class: diagram -->

<p class="kicker">03 · Maquinari i arquitectura</p>

## Arquitectura: del model d’IA a l’equip auditat

![w:1150 h:390](diagrames/arquitectura.svg)

<p class="small">Tres repositoris independents: <code>titella-mcp-server</code> (mestre), <code>titella-esp32</code> (firmware) i <code>titella-slave</code> (agents).</p>

<!--
10 · 2 min. Harness: context, model, permisos i bucle d’eines. MCP: procediments,
tools i distribució dels payloads produïts pel repo slave. Firmware: executa
HID localment i encamina els altres canals. Agent: serveis al runtime del destí.
La captura HDMI és un retorn separat ja explicat; no passa per l’agent ni per l’ESP32.
-->

---

<!-- _class: compact -->

<p class="kicker">03 · Maquinari i arquitectura</p>

## Canals USB entre mestre i esclau

| Canal | Sentit | Per a què serveix | Què cal tenir en compte |
|---|---|---|---|
| HID teclat | Mestre → Esclau | Escriure text i dreceres | Teclat actiu (`es_ES` / `en_US`), focus i velocitat |
| HID ratolí | Mestre → Esclau | Moure el cursor i fer clics | Resolució de pantalla i coordenades |
| HID dades (IO) | Mestre ⇄ Esclau | Intercanviar trames amb l’agent | Paquets de 64 B, ACK i suport del runtime |
| CDC-ACM (sèrie) | Mestre ⇄ Esclau | Enviar el payload i executar ordres | Port COM lliure i polítiques del sistema |

<p class="small">L’enllaç físic entre el mestre i l’ESP32-S3 és un UART a 2 Mbaud (200 kB/s bruts a 8N1 abans del protocol).</p>

<!--
11 · 2 min. Mestre/esclau són rols de Titella. IN/OUT USB es defineixen des de
l’host USB, aquí l’esclau. El canal HID de dades no és
teclejar ni és CDC: usa reports interpretats pel procés remot. Els 2 Mbaud
pertanyen al tram UART; ACK, serialització i latència redueixen el rendiment.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · Servidor MCP i agent remot</p>

## Què fa el servidor MCP (al mestre)

| Àmbit | Eines principals | Funció |
|---|---|---|
| Documentació | `docs_index`, `docs_read` | Guies d’ús i procediments integrats al servidor |
| Estat i bloqueig | `kvm_status`, `lock_acquire` | Comprovar el maquinari i reservar el control d’HID |
| Teclat i ratolí | `type`, `key`, `mouse_abs`, `click` | Enviar pulsacions i moviments validant l’idioma del teclat |
| Pantalla | `screen`, `screen_diff`, `screen_ocr` | Capturar vídeo, detectar canvis i llegir text amb un model local |
| Agent remot | `slave_bootstrap`, `slave_stop` | Desplegar l’agent adequat i aturar-lo en acabar |
| Shell remot | `remote_shell`, `remote_terminal_open` | Executar ordres i obrir terminals amb l’agent actiu |
| Fitxers | `remote_download`, `remote_upload` | Baixar fitxers de l’esclau al mestre i pujar-ne, amb SHA-256 |
| Auditoria | `audit_activate`, `audit_note`, `audit_export` | Gravar cada acció amb hash i exportar les proves |

<!--
12 · 1,5 min. MCP no és només una llista de tools. Les instruccions expliquen
com usar-les, i els payloads fan possible desplegar l’agent correcte. La reserva
és lògica, no un mecanisme de seguretat del sistema operatiu. L’OCR necessita
endpoint configurat i tractament aprovat. Les ordres retornades no són instruccions de confiança.
Les ordres i els fitxers requereixen l’agent en estat `ready`; `remote_shell_result`
recupera la sortida d’una ordre que continua executant-se. `remote_fs_read`
permet llegir fragments sense descarregar el fitxer complet.
-->

---

<p class="kicker">04 · Servidor MCP i agent remot</p>

## Què aporta l’agent temporal (a l’esclau)

- **Sense agent:** només veiem la pantalla (HDMI) i enviem teclat i ratolí a cegues.
- **Amb agent:** executem ordres (`remote_shell`), obrim terminals interactius i llegim o pugem fitxers rebent respostes estructurades.
- **Execució en memòria o temporal:** corre amb els permisos de l’usuari actual, sense instal·lar cap servei ni obrir ports de xarxa.
- **Neteja en sortir:** `slave_stop` tanca els processos fills, esborra els temporals i allibera el port sèrie.

<!--
13 · 1,5 min. El runtime ha d’existir i les polítiques han de permetre executar
el payload. No cal instal·lar un servei permanent ni obrir sockets al destí.
Un timeout és un resultat, no una sortida buida ni una autorització per repetir.
La captura per agent no substitueix automàticament la capturadora física.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · Servidor MCP i agent remot</p>

## Quatre agents remots i dues peces de suport

| On | Llenguatge / runtime | Què s’executa |
|---|---|---|
| Esclau · Linux/macOS | Python ≥ 3.9 | Agent Python (variant POSIX) |
| Esclau · Windows | Python ≥ 3.9 | Agent Python portat a Windows |
| Esclau · Windows | C# / .NET Framework 4.7.2+ | Agent EXE, si la política el permet |
| Esclau · Windows | C# / .NET Framework 4.7.2+ | Agent DLL, amb el mateix codi font |
| Placa ESP32-S3 | C++ / Arduino | Firmware USB i pont UART |
| Mestre | Python 3 | Servidor MCP i empaquetadors dels payloads per a l’esclau |

<p class="small">El <code>stage-0</code> i el loader de Windows són PowerShell 5.1; no són variants addicionals d’agent. EXE i DLL comparteixen el mateix C#.</p>

<!--
14 · 1,5 min. Comptar quatre agents a l’esclau: Python POSIX (Linux/macOS),
el port Python a Windows i el mateix agent C# compilat com a EXE o DLL.
Separar-los del firmware C++/Arduino de la placa i del servidor MCP i els
empaquetadors Python que preparen els payloads transferits a l’esclau.
El loader PowerShell fa el bootstrap; no és un cinquè agent.
-->

---

<!-- _class: diagram compact -->

<p class="kicker">04 · Servidor MCP i agent remot</p>

## Com arriba l’agent a l’equip auditat?

![w:1150 h:280](diagrames/bootstrap.svg)

<p class="callout">No teclegem l’agent sencer: només l’inici és breu. Les peces grans arriben per USB i se’n comprova la integritat abans d’executar-les.</p>

<!--
15 · 1,5 min. Explicar tres peces: un inici breu teclejat, un loader
transferit i l’agent temporal. El motiu és evitar teclejar el payload
sencer; el loader comprova la integritat abans d’engegar l’agent.
Reservar números, noms de reports i detalls del relleu per a les preguntes.
-->

---

<p class="kicker">05 · Evidències, límits i demo</p>

## Com es registren les evidències per a l’informe

1. **Activació explícita (`audit_activate`):** s’obre un arxiu d’auditoria abans de començar les proves.
2. **Captura automàtica:** cada ordre, sortida de terminal i captura de pantalla es desa amb hora UTC i hash SHA-256.
3. **Notes de l’operador (`audit_note`):** enllacem els IDs d’evidència amb el control que estem verificant.
4. **Exportació (`audit_export`):** empaquetem les proves seleccionades per redactar l’informe i generar el PDF/Word.

<p class="small">Si una operació falla o un control no es pot llegir, l’error també queda registrat com a evidència.</p>

<!--
16 · 1,5 min. Els originals poden contenir informació sensible i l’exportació
no l’anonimitza automàticament. El manifest aporta hashes i completitud però no
una signatura amb garantia contra la reescriptura de tot l’arxiu. L’informe i la
conversió a PDF/Word són eines externes, no una funció nativa del MCP.
-->

---

<p class="kicker">05 · Evidències, límits i demo</p>

## Límits reals i consideracions de seguretat

- **Per al defensor:** un port USB obert a teclats (HID) i ports sèrie (CDC) és una superfície d’entrada programable.
- **Rastre al sistema:** que l’agent sigui efímer i netegi els seus fitxers no el fa invisible davant d’un EDR o dels logs del sistema.
- **Protocol en clar:** les dades entre el mestre i l’esclau viatgen sense xifrar.
- **Ús autoritzat:** l’eina no salta permisos per si sola; serveix per reproduir proves dins d’una auditoria acordada.

<!--
17 · 1 min. Recuperar la frase del programa amb precisió: HID/captura no
requereixen l’agent; shell i fitxers sí. La neteja elimina temporals propis quan
funciona, no els registres del sistema ni tota petjada forense. Aturada segura,
neteja de temporals, alliberar reserva i desactivar registre al final.
-->

---

<!-- _class: qr-channel -->

![bg right:40% contain](imatges/qr-color-real.png)

<p class="kicker">05 · Evidències, límits i demo</p>

## Canals encoberts: imatge i so

- **Vídeo in · Mestre → Esclau:** webcam UVC amb fotogrames generats; emissor pendent.
- **Vídeo out · Esclau → Mestre:** QR cromàtic a la pantalla; captura HDMI operativa, descodificació pendent.
- **Àudio in · Mestre → Esclau:** dades en un senyal d’entrada; interfície i còdec pendents.
- **Àudio out · Esclau → Mestre:** dades en un senyal de sortida; captura i còdec pendents.

<p class="small">QR cromàtic real: 16 colors = fins a 4 bits de color per mòdul. La transferència pel canal de vídeo encara no s’ha validat.</p>

<!--
18 · 1 min. La webcam UVC injecta imatges cap a l’esclau: no captura la seva pantalla.
El camí de tornada fa servir la pantalla i la capturadora HDMI, no la webcam
en sentit invers. El QR cromàtic aportat és real, però mostrar-lo en una imatge
no prova la transferència pel canal: la integració i la lectura automàtica
encara no s’han validat. Fins a 4 bits de color per mòdul no són cabal útil mesurat.
Àudio in/out són altres dos canals possibles, encara no implementats al firmware.
No prometre cap d’aquests canals a la demo; la UVC només enumera i emet un
fotograma fix fins que hi hagi un emissor preparat i assajat.
-->

---

<p class="kicker">05 · Evidències, límits i demo</p>

## Demo en viu (6 minuts)

1. **Connexió física:** punxem l’ESP32-S3 i comprovem que l’equip detecta teclat, ratolí, port sèrie i webcam.
2. **Vista i control bàsic:** capturem la pantalla per HDMI i escrivim un text per HID sense cap agent instal·lat.
3. **Desplegament (`slave_bootstrap`):** comprovem l’idioma del teclat, injectem l’agent pel canal sèrie i esperem l’estat `ready`.
4. **Verificació amb evidència:** executem una consulta de seguretat, enregistrem la prova amb `audit_note` i aturem l’agent (`slave_stop`).

<p class="small">Feta sobre un portàtil de laboratori, sense elevar privilegis ni tocar les defenses del sistema.</p>

<!--
19 · 6 min. Pla detallat i criteris de pas a guio-ponent.md. Mostra primer
HID sense agent i després diferencia el desplegament temporal. Ensenya un ID
d’evidència i la nota associada. La webcam necessita emissor preparat; aquesta
diapositiva descriu el guió, no certifica que avui el muntatge s’hagi provat.
-->

---

<!-- _class: lead -->

<!-- _backgroundColor: '#001326' -->

<p class="eyebrow">Makers Lleida · conclusió</p>

# Quan el teu teclat<br>és programari

Un ESP32-S3, una capturadora HDMI i un servidor MCP<br>per automatitzar auditories d’equips de forma traçable.

`titella-esp32` · `titella-mcp-server` · `titella-slave`

**Preguntes?**

<!--
20 · 0,5 min. Tancar sense una llista de funcions nova. Total previst del tram
principal: 35 minuts, inclosos 6 de demo; preguntes a banda. Els tres annexos
següents són material de suport, no formen part del temps de la xerrada.
-->

---

<!-- _class: annex compact -->

<p class="kicker">Annex</p>

## Annex · Vídeo i àudio: què tenim i què és experimental

| Canal | Sentit | Estat actual | Condicions d’ús |
|---|---|---|---|
| HDMI → capturadora | Esclau → Mestre | Operatiu (captura sota demanda) | Senyal de vídeo actiu a l’esclau |
| Webcam UVC emulada | Mestre → Esclau | Operatiu al firmware (320×240 MJPEG, 2 fps) | Falta l’eina d’enviament al mestre |
| Àudio cap a l’esclau | Mestre → Esclau | En preparació (no implementat al firmware) | Útil per a confirmacions acústiques (beeps) |
| Àudio des de l’esclau | Esclau → Mestre | En preparació (no implementat al firmware) | Dependria de micròfon/loopback i permisos |

<p class="small">En sessions remotes (RDP o Citrix) la redirecció de vídeo i d’àudio depèn de com estigui configurat el client.</p>

<!--
Annex fora de temps. Exemples conceptuals d’àudio: un beep com a confirmació o dades
codificades amb un còdec específic. Ni el còdec ni una interfície USB Audio es
prometen com a funcions actuals de Titella. RDP/Citrix poden redirigir canals de
manera diferent: no garantir webcam o micròfon al destí final. No inventar %.
-->

---

<!-- _class: annex -->

<p class="kicker">Annex</p>

## Annex · resum per al programa

Titella és un KVM sobre ESP32-S3 que s’identifica per USB com a teclat, ratolí, port sèrie i webcam. Combinat amb una capturadora HDMI i un servidor MCP, permet que un agent d’IA operi un ordinador en una auditoria de seguretat: llegeix la pantalla, escriu pel teclat i desplega un agent temporal per executar comprovacions sense instal·lar cap servei permanent ni obrir ports de xarxa.

A la xerrada veurem com encaixa aquesta eina dins del cicle real d’una auditoria (requeriments, bastionat, checklist, verificació red team i informe), per què l’ESP32-S3 ens permet separar l’equip de control de l’equip auditat, com funciona el bootstrap en dues fases i quins límits tècnics i de detecció té aquest enfocament.

<!--
Annex fora de temps. Versió ajustada de la proposta: sense universalitat,
zero rastre ni confusió entre càmera d’entrada i captura HDMI de sortida.
-->

---

<!-- _class: annex -->

<p class="kicker">Annex</p>

## Annex · repositoris i referències

- **`titella-esp32`** — Firmware per a ESP32-S3 (TinyUSB HID, CDC-ACM, UVC i pont UART a 2 Mbaud).
- **`titella-mcp-server`** — Servidor MCP en Python: control HID, captura de pantalla, OCR local i arxiu d’evidències.
- **`titella-slave`** — Agents temporals en Python (POSIX / Windows) i C#/.NET (EXE i DLL en memòria).
- **Guió del ponent (`guio-ponent.md`)** — Temporització detallada, seqüència de la demo i referències al codi font.

<!--
Annex fora de temps. Vegeu guio-ponent.md per a localitzadors exactes,
temporització, guió de demo, límits de verificació i ordres de regeneració.
-->
