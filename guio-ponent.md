# Titella KVM · guió del ponent

Xerrada en català per a Makers Lleida. Públic intermedi: makers, seguretat, electrònica i programació. **35 minuts, amb 6 minuts de demo; preguntes a banda.** Les tres diapositives d’annex no entren en el temps principal.

## Temporització

| Diapositiva | Idea | Minuts |
|---|---|---:|
| 1 | Pregunta inicial: què és auditar i com comprovem el bastionat? | 1 |
| 2 | Cicle complet d’auditoria i retorn de la remediació | 2 |
| 3 | Exemple: programa autoritzat, programa bloquejat i comprovació del motiu | 1,5 |
| 4 | Exemple metodològic: emmagatzematge USB | 2 |
| 5 | Reconeixement, verificació local i privilege escalation | 2 |
| 6 | Cost manual estimat: 30 hores per a 60 controls locals | 2 |
| 7 | Equips sense connexió a IA comercial | 1,5 |
| 8 | Dos camins físics: accions USB i retorn HDMI | 1,5 |
| 9 | ESP32-S3: USB, UART, Wi-Fi i BLE | 1,5 |
| 10 | Harness, MCP, firmware i procés remot | 2 |
| 11 | HID teclat/ratolí, IO i CDC-ACM | 2 |
| 12 | Què aporta l’MCP | 1,5 |
| 13 | Què aporta l’agent | 1,5 |
| 14 | Quatre agents remots i dues peces de suport | 1,5 |
| 15 | Inici breu → loader → agent temporal | 1,5 |
| 16 | De les operacions a l’informe | 1,5 |
| 17 | La part incòmoda: confiança i petjada | 1 |
| 18 | Imatge i so com a canals encoberts conceptuals | 1 |
| 19 | Demo amb maquinari real | 6 |
| 20 | Tancament i preguntes | 0,5 |
| **Total principal** | | **35** |

## Fil narratiu i transicions

### De la protecció al contrast

«Tenim un document que diu com ha d’estar protegit un equip. Algú el configura. Però com sabem que el que diu el document passa realment?»

Recórrer requeriments → bastionat → checklist → verificació red team → informe → remediació. Al gràfic, Endpoint Security / IT Security ocupa l’esquerra (requeriments, bastionat i remediació) i red team la dreta (checklist, verificació i informe). Remediar és corregir configuració o tornar al requisit/disseny mitjançant una decisió aprovada; no és canviar el criteri per fer encaixar un resultat. Després es torna a verificar.

### Dels exemples al flux i al cost

Primer, contrastar el programa permès i el bloquejat; després, el pendrive denegat i el teclat HID admès. Amb els exemples establerts, explicar les sis fases i quant costa verificar-les a mà.

Dins la fase red team, seguir aquest ordre: preparació → reconeixement → verificació dels controls → privilege escalation → evidències → informe. L’escalada de privilegis només es prova quan l’abast ho autoritza, sense desactivar defenses i amb condicions de parada.

La verificació adversària local no és una campanya sobre tot el domini. L’abast i els permisos s’acorden abans. Comparar un cas que s’ha de permetre amb un que s’ha de denegar, quan el requisit ho prevegi. Conservar ordre, resultat, context, mecanisme i límits. No donar per bo un control només perquè no s’ha pogut llegir.

La taula de 60 controls és **una hipòtesi de planificació**, no un registre d’hores ni un benchmark:

- S’usa l’extrem superior de les estimacions amb el marge del 25%, arrodonit a hores senceres. El marge no es torna a aplicar al total.
- Preparació: 1 h. Reconeixement: 2 h. La partida conjunta s’arrodoneix de 2,5 h a 3 h i es reparteix, sense duplicar-la.
- Verificació: 14 h per als 60 controls locals, hipòtesi de planificació i no temps observat.
- Privilege escalation: 5 h de reserva de planificació, no una dada mesurada.
- Evidències: 3 h. Informe i revisió: 5 h.
- Total de l’escenari: 30 hores, sense esperes, remediació, controls centrals ni proves llargues. L’ordre de les files coincideix amb les sis fases de la diapositiva 5.
- No atribuir a Titella un estalvi percentual sense una comparació de campanyes equivalents.

### Del contrast a l’accés

«Ara imaginem que aquest equip no pot connectar-se a una IA comercial ni instal·lar-hi un assistent. Però continua tenint pantalla i acceptant perifèrics.»

El model i l’harness poden viure a l’equip de control. Això **no autoritza l’exportació de dades**. Si les captures o els resultats no poden sortir, usar un model local o automatització determinista al perímetre aprovat. Una IA comercial al controlador encara necessita connexió: no prometre una demo completament offline en aquest cas.

### Dels connectors al sistema

Ensenyar els dos USB de la placa i el cable de vídeo. El pont USB-UART del controlador no és el port USB-OTG que enumera davant del destí: aquest transporta teclat, ratolí i dades. La capturadora converteix la sortida HDMI del destí en imatge USB per al mestre; no passa per l’ESP32-S3.

Les capacitats dels perifèrics no garanteixen que una política, un escriptori remot o una aplicació els admeti. La probabilitat d’èxit és **desconeguda sense mesures**. Si es vol quantificar, fixar OS, polítiques, permisos, transport i cas; repetir-lo i publicar èxits/intents, no un percentatge inventat per tipus de canal.

Les velocitats de les diapositives són de configuració o descriptor:

- UART: 2.000.000 baud; a 8N1 són 10 bits per byte, sostre aritmètic de 200.000 B/s abans del protocol.
- USB del S3: Full Speed, 12 Mbit/s de bus, compartits per les funcions del dispositiu compost.
- Reports HID de dades: 64 bytes al fil; el protocol i els ACK en consumeixen una part.
- UVC emulada: descriptor 320 × 240, MJPEG a 2 fps; no és una mesura del ritme de canvi d’imatge des del controlador.
- No hi ha cabal útil mesurat de CDC/HID ni d’un canal acústic. L’àudio d’entrada i sortida és en preparació, encara no implementat al firmware; el BLE és una possible alternativa futura per al control HID, no per a totes les funcions USB.

La diapositiva 18 presenta quatre sentits possibles, no quatre transports operatius. El vídeo d’entrada és la webcam UVC emulada, que avui repeteix un JPEG fix perquè falta l’emissor al mestre. El vídeo de sortida torna per la pantalla de l’esclau i la capturadora HDMI: el QR cromàtic aportat és real, però no s’ha verificat la seva lectura a través d’aquest canal ni la integració amb Titella. Amb 16 colors es poden representar fins a 4 bits de color per mòdul abans de sincronització, correcció d’errors i compressió de vídeo; això no és una mesura de cabal. L’àudio d’entrada (mestre → esclau) i de sortida (esclau → mestre) només són vies proposades: interfície, còdec i captura encara pendents. En RDP no donar per feta la redirecció de webcam ni d’àudio; depèn del client i de la sessió.

### De les eines i el bootstrap en tres peces a l’evidència

L’harness conserva context i pren decisions dins dels permisos. L’MCP ofereix instruccions i eines i consumeix payloads empaquetats pel repositori slave. El firmware executa HID i encamina canals. L’agent proporciona serveis remots amb els permisos reals de l’usuari.

Quan l’agent està en estat `ready`, `remote_shell` executa ordres i `remote_terminal_open` obre una sessió interactiva; `remote_download` baixa fitxers de l’esclau al mestre i `remote_upload` els puja, amb verificació SHA-256. Sense agent, aquestes eines no estan disponibles.

En la diapositiva 14, comptar els quatre agents per separat: Python a Linux/macOS, el port Python a Windows i C#/.NET a Windows en EXE i DLL. El firmware de la placa és C++/Arduino; el servidor MCP i els empaquetadors són Python. EXE i DLL comparteixen codi font; el loader PowerShell no és un agent addicional.

En la diapositiva 15, explicar només les tres peces i per què el primer pas ha de ser breu. Els números i noms de protocol següents són context per a preguntes, no contingut per projectar.

**Per què el bootstrap són tres peces (i els passos 1–3 preparen la primera)?**
- Aquesta separació ve del transport HID i del límit de text teclejat, no del fet que l’agent sigui una DLL:
  1. **Línia PowerShell inicial:** petit llançador que acumula línies curtes (200 caràcters per frame) fins al marcador `END`, descodifica Base64, descomprimeix i executa. Això evita el truncament de 254 caràcters de `[Console]::ReadLine()` en consoles interactives de Windows.
  2. **Passos 2–3 (`stage-0` teclejat per HID):** màxim **3.328 caràcters** (a 8 ms/caràcter). Només conté els 4 P/Invokes mínims per trobar l’ESP32 (`Get-PnpDevice`) i llegir el **Mailbox `0x11`** mitjançant informes HID Feature de 64 B (**44 B útils**, `SET` selecciona offset i `GET` retorna el bloc, 4 intents, 30 s).
  3. **Pas 4 (`Loading loader …`):** el `stage-0` descarrega per USB el loader complet (`windows.ps1.tmpl`) i l’únic fitxer de transport HID del runtime (`HidByteStream.cs` o `hid_transport.py`), en comprova el SHA-256 i els activa.
  4. **Pas 5 (`Loading agent …`):** el loader complet parla el protocol de transferència (`begin`/`data`/`commit`) sobre **HID `0x10`** (54 B útils per informe de 64 B) o CDC (`loader.push` de 512 caràcters / trames JSON `data_b64` de 512 B). Es mostra un punt per cada bloc acceptat.
  5. **Relleu i execució:** el loader respon `commit`, **tanca el canal i allibera el mutex `Local\Titella.Hid.<serial>`** abans d’arrencar l’agent. Compila el mateix codi C# amb `csc` (`/target:exe` o `/target:library`); en mode DLL, llança un procés PowerShell separat (`LoadFrom`), l’agent recupera el canal i la consola inicial queda lliure.

**Context tècnic per a preguntes (no es projecta):**
- **Llenguatges:** PowerShell 5.1 per al `stage-0` i el loader complet (`titella-slave/loaders/*.ps1.tmpl`), C# (.NET Framework 4.7.2) per a l’agent i `HidByteStream.cs`, C++/Arduino per al firmware (`HidDataProtocol.cpp`, sense PlatformIO) i Python 3 per a l’orquestració i empaquetat (`bootstrap.py`, `build_support.py`).
- **Per què no hi ha finestra lliscant:** el coll d’ampolla és la memòria i el determinisme al microcontrolador (*nothing buffered in firmware RAM*). Tot i que la capa `0x10` ja té seqüència de 16 bits i ACK acumulatiu, una finestra lliscant exigiria memòria intermèdia de recepció i retransmissió per rangs a la RAM de l’ESP32-S3. Per això `HidByteStream` admet un sol `DATA` en vol (`_pendingValid`, `_txLength`) i espera l’ACK abans d’enviar el següent.

MCP registra les seves operacions, no tot el sistema operatiu. Un manifest amb hashes ajuda a comprovar integritat respecte als bytes conservats, no dona una signatura ni protecció contra qui pot reescriure tot el directori. Els informes i les seves exportacions PDF/Word es generen amb eines externes al servidor MCP.
## Demo de sis minuts

**Estat d’aquest guió:** preparació de la xerrada, sense prova física del rig en aquesta tasca. No equival a un assaig superat.

### Condicions abans de sortir a l’escenari

- Portàtil de laboratori autoritzat, sense dades personals, amb còpia/recuperació disponibles. No emprar un equip de client.
- Dispositiu compost, senyal HDMI i controlador comprovats al mateix OS i amb els mateixos cables que es faran servir a sala.
- Runtime de la variant escollida disponible. No instal·lar Python ni desactivar restriccions durant la demo. Preferir la variant Windows DLL només si ja s’ha assajat; no triar-la com a suposada evasió.
- Model local o connexió del controlador disponible i autoritzada. No dependre de Wi-Fi del congrés per al canal UART.
- Aplicació de càmera amb permisos al portàtil. Comprovar l’enumeració UVC separadament de la visualització d’un fotograma.
- El firmware implementa `video_begin`, `video_chunk`, `video_commit`, `video_status` i `video_stop`, però **no s’ha trobat emissor, CLI ni tool MCP de càrrega de JPEG al controlador**. Per tant, el canvi d’imatge en directe no queda preparat per aquest deck: només es pot anunciar després de disposar d’un emissor i un assaig reeixit. Sense això, mostrar enumeració i explicar honestament el límit; no mostrar una imatge inserida per un altre camí com si fos la webcam.

### Passos i criteris observables

| Finestra | Acció | Què s’ha de veure |
|---|---|---|
| 0:00–0:45 | Endollar USB natiu i mostrar el gestor de dispositius | Teclat/ratolí, CDC i càmera UVC enumerats; encara sense agent desplegat |
| 0:45–1:15 | Captura de pantalla des del controlador | Escriptori real del destí pel camí HDMI |
| 1:15–2:00 | Escriure un text del públic en un editor buit i moure el cursor | Efecte visible d’HID, sense executar ordres del públic |
| 2:00–4:30 | Desplegar la variant assajada i executar una consulta permesa | Estat `ready`, resultat estructurat i identificador d’evidència |
| 4:30–5:30 | Obrir càmera i, només amb emissor assajat, canviar el JPEG | Imatge sintetitzada diferenciable de la pantalla; si no hi ha emissor, dir-ho |
| 5:30–6:00 | Mostrar nota d’evidència i aturar ordenadament | Sense jobs/terminals/transferències pendents; aturada i reserva alliberada |

La nota d’evidència pot registrar l’observació del sensor EDR local. Aquesta lectura no prova recepció al SOC ni monitorització central. No prometre que un portàtil net tingui un EDR concret; un resultat absent o denegat també s’explica, sense fabricar una conformitat.

### Seqüència MCP del tram amb agent

1. Llegir la documentació empaquetada i seleccionar instància i auditoria de laboratori explícites.
2. Activar l’auditoria abans de les operacions; consultar `audit_status` i `kvm_status`.
3. Captura nova; adquirir reserva amb `lock_acquire`.
4. Verificar empíricament la distribució del teclat al terminal destinatari. Escriure una prova sense Enter, capturar-la i esborrar-la. No utilitzar `layout_confirmed=true` com una suposició.
5. `slave_bootstrap` amb plataforma, distribució i implementació assajades; observar l’estat real.
6. Una consulta innòcua autoritzada amb `remote_shell`; revisar resultat, errors i límits abans d’avançar.
7. `audit_note` amb els identificadors retornats pel registre; no inventar-los.
8. Acabar o cancel·lar operacions pendents, tancar terminals i transferències, `slave_stop`, `lock_release` i `audit_deactivate` al final.

La finalització és part del guió, no un detall per fer mentre comencen les preguntes. Una fallada de gravació exigeix aturar les noves accions auditades i conservar el límit, no continuar aparentant una evidència íntegra.

### Si alguna cosa falla

Aturar el pas que ha fallat, alliberar tecles amb `release_all` si cal i explicar l’error visible. No repetir intents a cegues ni modificar polítiques a escena. Una gravació de reserva, si es prepara, s’etiqueta com a gravació; aquí no se n’ha creat cap. Mai dir que una demo ha anat bé perquè la placa ha confirmat l’enviament d’una tecla.

## Alineació amb el text enviat al congrés

| Formulació inicial | Formulació del deck i motiu |
|---|---|
| «Un ESP32… que controla un agent d’IA» | «…dirigit per un agent d’IA»: la direcció del control és la contrària |
| «Qualsevol ordinador» | Destí compatible i autoritzat; depèn d’USB, polítiques i runtime |
| «Sense instal·lar res» | Sense servei persistent; el mode amb agent sí transfereix i executa un payload temporal |
| «Protocol sèrie binari» | v1: JSON UTF-8 acabat en LF i Base64; el tram de reports HID sí és binari |
| «No deixa rastre» | Neteja de temporals propis quan finalitza correctament; no elimina telemetria ni garanteix absència d’artefactes |
| «Càmera actualitzada per sèrie en directe» | Hi ha canal de firmware; no s’ha trobat l’emissor al controlador. No donar el pas per assajat |
| «Obert / codi obert» | No s’ha trobat una llicència declarada als fitxers arrel dels tres repositoris; confirmar la llicència abans d’afirmar aquesta condició |

No s’ha enviat ni publicat cap modificació del text a l’organització. La diapositiva d’annex conté una proposta revisada per al programa.

## Fonts tècniques consultades

Localitzadors sobre els repositoris germans en el moment de preparar el deck. No són verificació de l’estat físic del dispositiu ni de la visibilitat pública dels repositoris.

| Afirmació | Font |
|---|---|
| USB compost i UVC, JPEG fix i descriptor | `../titella-esp32/README.md:3–7,41–80,82–89` |
| Operacions de càrrega de vídeo | `../titella-esp32/README.md:48–61` |
| UART i Wi-Fi SoftAP opcional | `../titella-esp32/README.md:203–224` |
| HID de dades, reports i ACK | `../titella-esp32/README.md:290–323` |
| BLE/USB Audio no trobats en la implementació | Contrast de `.ino`, `libraries/`, fitxers HID/Video/UVC i mapa d’enllaç del firmware; no equival a absència de BLE al xip |
| Eines, instruccions i arxiu d’auditoria | `../titella-mcp-server/README.md:125–134,214–309,350–379` |
| Registre, gaps i exportació sense anonimitzar | `../titella-mcp-server/src/titella/_docs/audit-mode.md` |
| Quatre variants i runtimes | `../titella-slave/README.md:14–29` i `docs/bootstrap-windows-python.md` |
| Framing JSON, Base64 i direccions | `../titella-slave/docs/serial-protocol.md:75–100` |
| DLL i telemetria | `../titella-slave/docs/bootstrap-windows.md:118–138,420–426` |
| Bootstrap i neteja | `../titella-slave/docs/bootstrap-python.md`, `docs/bootstrap-windows.md`, `docs/bootstrap-windows-python.md` |

Els remots locals apunten a:

- https://github.com/jordi-murgo/titella-esp32
- https://github.com/jordi-murgo/titella-mcp-server
- https://github.com/jordi-murgo/titella-slave

Alguns README citen versions antigues dels assets; per això no es fixa una versió a les diapositives. Els procediments servits per l’MCP i l’estat que respon el rig han de coincidir amb el muntatge del dia.

## Fitxers i regeneració

- `titella-auditories.md`: font Marp, amb notes per diapositiva.
- `titella-auditories.pdf`: còpia per projectar sense navegador.
- `titella-auditories.html`: presentació navegable amb notes Marp.
- `diagrames/*.mmd`: fonts Mermaid; els SVG són derivats per a Marp.
- `imatges/titella-kvm-portada.png`: il·lustració aportada per a la portada, conservada sencera.
- `imatges/esp32-s3.png`: fotografia vertical de la placa aportada per a la diapositiva 9, de 295 × 624 píxels, sense retallar.
- `imatges/qr-color-real.png`: QR cromàtic real aportat per a la diapositiva 18, conservat sencer.

Regenerar sempre en aquest ordre: `.mmd` → `.svg` → HTML → PDF. Marp llegeix els SVG, no els `.mmd`; regenerar només l’HTML o el PDF manté els diagrames antics.

En aquesta màquina, Mermaid CLI va fallar en obrir Chrome. El procediment utilitzat renderitza els SVG amb Mermaid dins un navegador gestionat, genera l’HTML amb Marp CLI i imprimeix el PDF amb `Page.printToPDF` (`preferCSSPageSize=true`, `printBackground=true`).

En un entorn on Mermaid CLI pugui obrir Chrome, les ordres equivalents són:

```bash
export PUPPETEER_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
for f in diagrames/*.mmd; do
  mmdc -i "$f" -o "${f%.mmd}.svg" -b transparent -w 1600 -H 900
done
marp --html --output titella-auditories.html titella-auditories.md
marp --html --pdf --allow-local-files --output titella-auditories.pdf titella-auditories.md
```

Conservar les carpetes `diagrames/` i `imatges/` al costat de l’HTML. Les notes són per al ponent; els exemples no inclouen evidències, identificadors ni captures de clients.

## Verificació d’aquesta edició

- HTML i PDF regenerats amb Marp després de substituir la il·lustració pel QR cromàtic real; els diagrames Mermaid no han canviat.
- Diapositiva 18 revisada en un navegador real: el QR aportat i els quatre sentits de vídeo i àudio hi caben sense desbordament.
- PDF: 23 pàgines de 960 × 540 punts (16:9); text i imatge de la pàgina 18 revisats. No s’ha assajat cap transferència de dades per vídeo.
- Notes: 20 diapositives principals amb temps que sumen 35 minuts; tres annexos fora de temps.
- Cap operació sobre un rig ni assaig físic de la demo. La limitació de l’emissor UVC continua explícita.

