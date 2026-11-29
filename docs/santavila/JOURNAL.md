# JOURNAL — Santavila / Transformación ecommerce

> Bitácora de ejecución del plan documentado en [`../../Agents-IA/plan_santavila.md`](../../Agents-IA/plan_santavila.md).
> Una entrada por hito. Cada entrada deja claro: **qué se hizo, qué hay que tener en cuenta y qué bloquea lo siguiente.**

---

## Cómo se usa este journal

- Entradas **en orden cronológico inverso** (lo más reciente arriba).
- Cada entrada lleva: fecha, paso del flujo (ver [`../../Agents-IA/INDEX.md`](../../Agents-IA/INDEX.md)), qué se ejecutó, entregables, hallazgos clave, prioridades vivas, decisiones pendientes y siguiente paso recomendado.
- Cuando el paso siguiente se ejecuta, se añade una entrada nueva arriba — **no se reescribe la anterior**.

---

## 2026-11-29 — CHAT DE SHOPIFY INBOX ACTIVADO

Corrige una decisión del 28-11: la atención ya no es «solo por email», es **por email y chat**.
WhatsApp sigue fuera.

- **Qué había:** Inbox estaba instalado pero el chat figuraba «Inactivo»; nunca se había añadido
  al tema, así que la burbuja no salía en la web.
- **Qué se hizo:** se activó la incrustación «Chat de la tienda online» en el tema en vivo, con
  fondo crema `#F7F4EC` y texto `#23251D`. La burbuja ya sale en santavila.com (comprobado).
- **Ajustes de Inbox:**
  - Agente de IA: **apagado**. Estaba encendido para todas las conversaciones y sin entrenar.
  - Acceso al chat: de «iniciar sesión» a **nombre y correo**, sin casilla de suscripción a marketing.
  - Horario de atención: **lunes a sábado, de 10:00 a 20:00**; domingo sin atención (zona horaria
    de Madrid). Atiende Sergio desde la app del móvil.
  - Primera respuesta automatizada: **activada**, con dos mensajes propios. En horario: «¡Gracias por
    escribirnos! Te contestamos enseguida. Si tienes que irte, te respondemos al correo que nos has
    dejado.» Fuera de horario: «Ahora mismo no estamos, pero leemos todos los mensajes. Atendemos de
    lunes a sábado, de 10:00 a 20:00. Cuéntanos qué necesitas y te respondemos al correo que nos
    has dejado.» Si cambia el horario, hay que cambiar también este segundo mensaje.
- **Textos:** vuelve «email y chat» a ficha, carrito, menú móvil, franja de confianza, servicios,
  acordeón, sello de atención y `llms.txt`, y la tarjeta «Chat en directo» a la página de contacto.
  En `index.json` y `product.json`, parche en vivo de una frase en cada uno.

**Manu:** la incrustación se guarda en `config/settings_data.json` del tema en vivo. Es un tercer
fichero del editor que ya no coincide con git, junto a `index.json` y `product.json` (R-03).
En la home, la burbuja queda pegada al botón «Amueblar por espacio» y al sello circular; revisar
la posición si molesta.

---

## 2026-11-28 — PRIMER PEDIDO, TIENDA PREPARADA PARA DROPSHIPPING Y RELEVO A MANU

> **Punto de entrada para Manu.** Lo que hay que hacer ahora está en
> [`BACKLOG_SANTAVILA.md`](BACKLOG_SANTAVILA.md), bloque «Relevo 2026-11-28». Esta entrada cuenta
> qué pasó, qué se cambió en la tienda y qué se decidió, para que nada te pille por sorpresa.
> Todo lo de aquí está comprobado contra la Admin API el 28-11-2026.

### Qué pasó

El 27-11 entró **el primer pedido**, `#SANTAVILA1001`: una mesa Nora de Balliu, 282,90 € (224,95 € +
57,95 € de envío). **Nadie se enteró.** La tienda llevaba sin tocarse desde octubre y tenía dos
fallos que se sumaron:

1. **No había ningún destinatario de avisos de pedido nuevo** (Configuración → Notificaciones →
   Empleados). Nadie recibía correo al entrar un pedido.
2. **La preparación automática estaba activada.** Shopify marcó el pedido como preparado y lo
   archivó solo, sin seguimiento y sin que nadie lo hubiera pedido al proveedor.

Sergio lo vio al revisar la tienda. El pedido a Balliu lo envía él por correo; cuando Balliu dé
número de seguimiento hay que añadirlo al pedido en Shopify.

A partir de ahí Sergio pidió revisar la tienda entera con una idea: **trabajar en dropshipping sin
que el cliente lo perciba**.

### Decisiones de negocio (de Sergio, 28-11)

| Tema | Decisión |
|---|---|
| Plazo de entrega | Mínimo 7 días. En la tienda se escribe **«entre 7 y 30 días»**; el tope de 30 es el que ya figuraba y Sergio no lo ha cambiado. |
| Dónde se entrega | **Solo España peninsular.** Ni Baleares, ni Canarias, ni Ceuta, ni Melilla. |
| Marcas | Balliu y Hevea **se siguen mostrando**, con sus landings y el «somos distribuidor online». Enseñar la marca no delata el dropshipping; lo delataba la palabra «proveedor». |
| Atención al cliente | **Solo por email.** Se quitan WhatsApp y chat de todos los textos: no hay número configurado ni chat atendido. |

### Qué se cambió en la tienda

**Configuración (no pasa por git):**

- Preparación automática de pedidos: **desactivada**. Los pedidos nuevos quedan como «No preparado».
- Avisos de pedido nuevo: añadido `hola@santavila.com` para todos los pedidos.
- Envíos: del perfil general se eliminan las zonas «UE» (8,99 €) e «Internacional» (12,99 €), que
  permitían comprar un mueble de 2.800 € desde Japón pagando 12,99 € de portes. Baleares sale de
  los cuatro perfiles con productos. Las zonas se llaman ahora «España peninsular»; las tarifas no
  cambian.
- Mercados: «European Union» y «Ceuta, Las Palmas, Melilla y Tenerife» pasan a **borrador**.
  Baleares sale del mercado peninsular. «Spain» sigue activo.
- Inventario: se quita el rastreo en las 122 variantes que lo tenían (111 fichas de Hevea con un
  stock ficticio de 10, que habrían dejado de venderse al décimo pedido, y 5 de Balliu). Había
  **11 variantes que no se podían comprar** por estar a 0 con la venta bloqueada; ya se venden.

**Contenido (datos de la tienda, tampoco pasa por git):**

- Preguntas frecuentes de ficha, metafield `santavila.faq`, **163 productos**: cambia la respuesta a
  «¿Cuánto tarda en llegar el pedido?». Ya no dice «según disponibilidad del proveedor».
- Página `/pages/envio`: plazo nuevo y un apartado «Dónde entregamos».
- Página `/pages/sobre-santavila`: «proveedores especializados» pasa a «fabricantes especializados».
- Colecciones `balliu` y `hevea`: cambia la frase del plazo en sus preguntas frecuentes. Nada más.

**Tema (en producción y en git, commits `5e85cc8` y `3fcbf33`):**

- Plazo y ámbito: `santavila-product`, `santavila-trust`, `santavila-pdp-accordions`,
  `santavila-services`, `santavila-spain`, `cart-summary` y `llms.txt`.
- WhatsApp y chat fuera: los anteriores más `santavila-pdp-social`, `header-drawer` y
  `santavila-contact`. En `page.contact.json` se oculta la tarjeta «Chat en directo».

### Manu: tres cosas tuyas que se tocaron

1. **`templates/index.json` y `templates/product.json` se parchearon en vivo.** Se leyó la versión
   publicada, se cambiaron tres frases y se volvió a subir; el resto de tu trabajo del editor quedó
   igual. Las frases:
   - Home, bloque «España»: «con proveedores nacionales» → «de la mano de fabricantes nacionales».
   - Home, bloque de servicios: plazo → «Plazo de entrega de 7 a 30 días, visible antes de comprar.»
     y atención → «Por email. Te ayudamos con medidas, combinaciones y proyectos de terraza.»
   - Plantilla de producto: dos frases que invitaban a escribir por WhatsApp o chat ahora remiten a
     `hola@santavila.com`.

   **Las copias de esos dos ficheros en git no se han tocado y no coinciden con producción** (ya
   diferían antes). Si subes la copia local, pisas el cambio.
2. **Los textos nuevos de FAQ, colecciones y páginas no han pasado por ti.** Están redactados para
   quitar «proveedor» y unificar el plazo, no optimizados. Revísalos con criterio SEO y GEO.
3. **`llms.txt`** dice ahora «atención por email, y entrega en España peninsular con un plazo
   estimado de entre 7 y 30 días».

### Lo que quedó sin hacer

- **Políticas legales: aplicadas por Sergio el 28-11 por la noche** (pegadas a mano en el panel y
  comprobadas después por API: las cinco coinciden con `content/politicas/`, sin rastro del Gmail,
  y la de envíos ya dice península y «entre 7 y 30 días»). Lo que sigue describe por qué no se
  pudieron aplicar por script. La API no deja escribirlas (falta el permiso
  `write_legal_policies`) y el editor del panel se colgó al pegar el texto. Los cinco HTML están
  listos en [`content/politicas/`](../../content/politicas/): `envios.html` reescrita (península,
  7 a 30 días, sin la frase de «distintos centros logísticos») y las otras cuatro con el Gmail
  cambiado por `hola@santavila.com`. Mientras no se peguen, **la política de envíos publicada sigue
  diciendo «3 a 10 días laborables» y «Baleares: consultar»**, en contradicción con el resto.
- **Burbuja de chat:** no se comprobó si la de Shopify Inbox está activa en la web. Si lo está,
  sigue saliendo aunque los textos ya no la mencionen.
- **Sin revisar:** plantillas de correo al cliente y métodos de pago.

### Hallazgos de la revisión que siguen abiertos

- **Legal:** la cláusula de «24 horas» para reclamar daños de transporte es difícil de sostener
  frente a un consumidor. En el pie, «Política de Cookies» enlaza al aviso legal y no hay enlace a
  devoluciones. El dominio del remitente no tiene DMARC. Las cuentas de cliente se sirven desde
  `shopify.com`, no desde `santavila.com`.
- **Claims:** «Hecho en España / Diseño y fabricación en España» aparece en todas las fichas y en
  la home. Hay que confirmarlo con Balliu y Hevea producto a producto o matizarlo.
- **Envíos:** ninguna variante tiene peso (hoy no rompe nada: las tarifas van por precio). El envío
  es gratis desde 500 € sin saber qué cobra el proveedor de portes. Entre 499,01 € y 499,99 € el
  perfil general no ofrece ninguna tarifa. El perfil «Envio Hevea Standard» está vacío.
- **Rastro del proveedor que se decidió no tocar:** 60 URL de producto empiezan por `balliu-`, 34
  ficheros de imagen llevan «balliu» en el nombre y 4 textos alternativos citan «el catálogo del
  fabricante».
- **Catálogo:** siguen las 5 fichas activas sin publicar (6.091,95 €) y la funda de parasol con la
  foto equivocada, ya señaladas el 08-09. La mesa Nora se vende como «72×72 cm» y su title tag dice
  «72 cm»; la tarifa de Balliu la da como Ø70 y grupo G2, y el metafield dice G1.

### Sobre los documentos y las herramientas

- `ESTADO_PROYECTO.md` decía «sin ventas aún». Ya hay una. Se ha corregido la cabecera; el resto
  del documento sigue siendo la foto del 15-09.
- **Los backups de hoy no están en git** (`backups/` está en `.gitignore`): estado anterior de
  envíos, mercados, inventario, textos, políticas y plantillas JSON. Están en el portátil de Sergio.
- En el portátil de Sergio **faltan las credenciales de Google** (`token.json`, `client_secret*.json`)
  y el `.venv`: desde ahí no se puede consultar Search Console, GA4 ni Merchant. Por eso el repaso
  de SEO, GEO y Search Console no se ha empezado y pasa a Manu.
- Metricool no está autorizado en esa máquina. Sergio revisará él las redes.

---

## 2026-09-08 (G) — CIERRE DE SESIÓN · AUDITORÍA FINAL Y TRASPASO

> **Punto de entrada para quien siga:**
> [`ESTADO_Y_TRASPASO_2026-09-08.md`](ESTADO_Y_TRASPASO_2026-09-08.md).
> Ese documento tiene el estado verificado, los pendientes por dueño y cómo continuar sin romper
> nada. Esta entrada solo resume qué encontró la auditoría de cierre.

Se lanzó una auditoría en seis frentes (tienda, documentación, skills, herramientas, pendientes
del compañero y git) más un crítico de completitud. Encontró **tres cosas que ninguna revisión
anterior había visto**:

### 1 · Cinco fichas ACTIVE que el cliente no puede ver — 6.091,95 €

`publishedAt = null`, **0 canales de venta**, sin `onlineStoreUrl`: en la web dan 404. Dos camas
balinesas (2.815 € y 1.999 €), dos sofás (685 € y 525 €, con 13 y 16 imágenes) y una pieza de
resina. **Dos de ellas se retocaron el 07-09 sin que nadie notara que apuntaban a ninguna parte.**

No se han tocado —publicar es decisión de negocio— y **no hay ninguna nota que explique por qué
están así**, así que ni siquiera se sabe si fue deliberado. Es lo primero que hay que preguntar.

### 2 · El publicador se quedaba armado

`ACTIVA` apuntaba a la tanda recién publicada. Un `--apply` **sin** `--anadir` borra los media
previos, y esas 8 fichas declaran **un solo fichero** cada una: se habrían quedado con una única
imagen, y encima una hoja de medidas. El dry-run no avisa. **Se deja `ACTIVA = {}`.**

### 3 · El registro de deshacer mentía

En modo `--anadir` no se borra nada, pero el registro guardaba igualmente la lista de media
«borrados». El fichero que existe para poder revertir daba por borrados 9 media que seguían vivos.
Corregido: ahora anota lo que realmente se borró.

### Dos cifras nuestras que estaban mal

- **«~200 descripciones con claims no sostenibles» es falso: son 3.** Lo que sí existe, y es
  mayor, son **101 descripciones que no nombran ningún material** — que es justo lo que busca el
  cliente. Corregido en el traspaso para que el compañero no dimensione mal su trabajo.
- **El importe del lote Balliu.** Circulaban 20.130 €, 17.699 € y 16.979 €. El primero es la suma
  del precio **máximo** de variante; por precio de entrada son **16.933,60 €**. Lo único sólido es
  el recuento: **50 fichas**.

### Y un contexto que recalibra la urgencia de todo

**La tienda tiene 0 pedidos.** Nadie ha comprado la funda con la foto equivocada: no hay daño
consumado. Todo lo urgente es riesgo prospectivo — y tampoco hay ninguna señal de conversión que
valide todavía ni el trabajo de imagen ni el de GEO.

### También se corrigió

Dos alt nuestros decían **«impermeable»**, un claim absoluto que no podemos sostener: el catálogo
dice *«tejido acrílico resinado»* y *«protección eficaz contra la lluvia»*, que no es lo mismo.
Retirado de los dos. Y se actualizaron dos avisos del catálogo que ya describían problemas
resueltos.

### Estado al cerrar

**171 ACTIVE · 170 con 3 o más imágenes · 0 sin coste · 0 alt vacíos · 0 violaciones de reglas**
(+1 excepción documentada). Hevea **111 de 111** en alta; Balliu **10 de 60**, que es la
consecuencia aceptada de la decisión del 22-08. **453 créditos. 17 commits pendientes de push.**

---

## 2026-09-08 (F) — LAS 9 FICHAS CORTAS SUBEN A 3 TOMAS · 170 DE 171

Quedaban 9 fichas con solo packshot + ambiente. **Ocho ya tienen su tercera toma**; la novena se
ha dejado a 2 a propósito y merece leerse (abajo).

### La tercera toma no es siempre una cota

Se decidió producto a producto, y el reparto salió casi a la mitad:

| Ficha | Tercera toma | Por qué |
|---|---|---|
| Silla Janeiro (200 €) | **medidas** 55 × 50 × 107, asiento 44 | CSV y catálogo p.81 coinciden |
| Base parasol Hevea (79 €) | **peso** 25 kg | aquí el dato que decide no son los cm |
| Base hormigón Balliu (52 €) | **peso** 25 / 30 kg | dos variantes, confirmadas en tarifa |
| Taburete Etna (187 €) | detalle del **reposapiés** | cotas solo en dibujo, no en texto |
| Silla Venus (66 €) | detalle del **asiento** | ídem |
| 3 fundas (130, 85, 80 €) | detalle de **costura, dobladillo y cremallera** | **sin ninguna medida** en CSV, tarifas ni catálogo |

**Las fundas no tienen cota en ninguna fuente.** El catálogo (pág. 196) solo da la medida de la
**caja de embalaje** —42×56×20 cm—, que no es el producto. Sin dato verificado no se dibuja cota:
se enseña una **feature real** (la costura reforzada, el dobladillo elástico, la cremallera y su
cordón), nunca un macro de tejido inventado.

### Leer mal el catálogo por poco cuesta una cota falsa

Un `grep` mostró junto a *«JANEIRO -3 SILLÓN NB165»* la cifra `55 x 50 x 44 / 90`, y como la foto
de la ficha **tiene brazos** (o sea, es un sillón), todo encajaba para publicar 90 cm de alto.
Al leer **la página entera** se vio que esa página tiene dos bloques distintos: uno de cotas y
otro de precios. El `/90` era de **Moasis-3 y Córcega-3**; `NB165` es un **código de tarifa**, no
una medida. La única línea "Janeiro-3" dice `55 x 50 x 44 / 107`, que además coincide con el CSV.

**Un grep devuelve líneas, no relaciones.** Para una cota hay que leer el contexto.

### Un prompt puede inventar el material citando el propio catálogo

El primer detalle del taburete Etna salió con la **barra reposapiés cromada**. El fallo fue del
prompt: el catálogo dice *«tornillería en acero inoxidable»* —los tornillos— y eso se escribió
como `stainless steel footrest bar`. En la foto real la barra es **del mismo aluminio blanco**.
**Para el acabado manda la foto, no el texto del catálogo.**

### La novena: una foto de otro producto

**Funda acrílico (37 €).** El SKU (`..._FUNDA_PARASOL_...`), el CSV y las dos tarifas dicen
**funda de PARASOL**; nuestra imagen muestra una **funda de tumbona**. El catálogo no ilustra la
de parasol y la única foto original de la ficha se borró al publicar la galería nueva.
**Sin foto real no se genera** — sería inventar el producto. Se deja en 2 imágenes a propósito,
en vez de reforzar con una tercera toma un producto equivocado.
Detalle y decisión pendiente en [`AVISOS_CATALOGO_2026-09-07.md`](AVISOS_CATALOGO_2026-09-07.md).

### Estado

**171 ACTIVE · 170 con 3 o más imágenes · 0 violaciones de reglas · 0 alt vacíos.**
La posición 0 sigue siendo el packshot en todas. Créditos: quedan **~465**.

---

## 2026-09-07 (E) — EL AUDITOR DABA CERO Y HABÍA COMIDA EN LA FICHA MÁS CARA

Se cerró la mesa Córcega (Fase 2) y, en vez de seguir generando, se hizo la auditoría profunda
que faltaba. **Merecía la pena: el informe de reglas decía 0 violaciones y había 2.**

### Lo que estaba mal

| | Qué | Valor |
|---|---|---|
| **Comida publicada** | *«Granada partida y vaso de agua con hielo»* — ASMR del set Diva | **4.405 €**, la ficha más cara |
| **Vídeo con bebida** | *«…junto al mar: bebida fría sobre la mesa»* — set Leisa | 2.899 € |
| **Vídeo en posición 0** | en dos fichas: desplazaba al packshot de la miniatura y de la `og:image` | Leisa y Tumbona |

### Por qué el auditor no lo veía — dos capas

**1 · Un medio que no se pide es un medio que no se audita.** La consulta pedía
`... on MediaImage` y nada más: **los vídeos nunca llegaban**. Ahora pide también `... on Video`.

**2 · Enumerar casos concretos nunca cierra la puerta.** La lista `COMIDA` tenía higo, melocotón,
sandía, limonada… pero no **granada**, ni el hiperónimo **«bebida»**. Falta siempre el caso que no
se te ocurrió.

Por eso el alt ya no es la única prueba: se añadió el cruce por **nombre de fichero**, que nadie
reescribe a posteriori (`05_asmr_granada.jpg`). **Las dos pruebas señalaron exactamente lo mismo**
—una sola imagen— y esa coincidencia es lo que permite cerrar el tema con confianza. De 8 masters
con nombre de comida, 7 ya estaban retirados desde la barrida de agosto; solo la granada seguía
publicada.

Se comparan **tokens exactos, nunca subcadenas**: el barrido por subcadena dio 18 avisos y **17
eran falsos** (`sal` en *Salamanca* y *Universal*, `te` en *ambiente*, `jarra` en *Alpujarra*,
`limon` en *limonero*, `pescado` en *casa de pescadores*, `naranja` como color de lona).

### Qué se hizo

- **Set Diva (4.405 €)**: regenerado el mismo encuadre con el tablero **vacío**. Se sustituyó solo
  esa imagen —con `--anadir`, reorden y borrado puntual— para **no reescribir las URL** de las
  otras cuatro. La ficha sigue con 5 imágenes, packshot en pos 0.
- **Leisa y Tumbona**: reordenadas, **el packshot vuelve a la posición 0**.
- **Auditor**: pide vídeos, lista ampliada, cruce por nombre de fichero y transporte por `curl`
  (con vídeos la respuesta creció y `urllib` empezó a cortar con `IncompleteRead` — un auditor que
  casca a mitad da un falso «todo bien»).

### Estado

**171 ACTIVE · 0 sin foto · 0 sin coste · 0 alt vacíos · 0 imágenes que incumplan reglas.**
Hevea: **111 de 111** con todas sus imágenes ≥2.000 px. Balliu: 60 fichas, según lo decidido
(ambiente nuevo delante, fotos de acabado del proveedor conservadas).

### Decisión pendiente de Sergio

Queda **un vídeo** (set Leisa) que muestra una bebida fría: incumple la regla igual que la imagen
de la granada, pero **borrar un vídeo no se hace sin su visto bueno**. Ya está fuera de la pos 0.

---

## 2026-09-07 (D) — LA TIENDA ENTERA CON LA PRIMERA IMAGEN EN ALTA: 170 DE 171 FICHAS

Sergio: *«sigue pero con las premisas que definimos, no falles adelante!!!»* — y antes:
*«sigue con orden, acaba el A y después el resto… no me valen fallos, quiero clientes que
compren y resultados»*.

Se cerraron **la fase 2 y la fase 3 enteras** en una jornada. La tienda pasa de 120 a **170 de
171 fichas con la primera imagen en alta resolución**, y la única que falta está fuera a
propósito.

### Lo que se hizo

| | Fichas | Valor |
|---|---|---|
| Fase 2 · mesa Córcega (cierra Hevea) | 1 | 720 € |
| Fase 3 · Balliu, en ocho tandas | 49 | 16.597 € |
| **Publicado hoy** | **50** | **17.317 €** |

**Coste: ~325 créditos** (saldo 812 → 487). En Balliu salieron a **6,2 créditos por ficha**, por
debajo de los 8,4 teóricos.

Modo nuevo en el publicador: **`--anadir`**, que sube las tomas premium, las pone delante y
**conserva las fotos del proveedor**. En Balliu esas fotos de 800 px *son* las fotos de variante
—hasta 96 combinaciones en una ficha—; sustituirlas habría dado belleza a costa de la
información que el cliente necesita para elegir. Es la opción 1 que decidió Sergio el 22-08.

### Los seis fallos que se cazaron, y qué enseñan

**1 · El tablero HPL que se volvió cristal.** El packshot de la mesa Córcega, aislado sobre bone,
convirtió un tablero opaco en un **vidrio transparente apoyado encima del marco**; el ambiente
heredó el fallo. Se vio comparando el canto **a tamaño real** contra la foto del proveedor —en
la miniatura no se nota— y se arregló nombrando material y construcción en el prompt.

**2 · La resolución no elige el ancla; lo hace ver la pieza.** Tres veces la foto de más píxeles
no era del producto: **solo el pie** de la mesa alta (2.480 px), **tres adaptadores de mástil**
en vez del pie de parasol (2.312 px), y **otro producto** en la Eva Pro T. Vale más una foto de
800 px que enseña la pieza entera.

**3 · El ambiente se ancla al packshot validado, no al original.** Generando ambos a la vez
desde la foto de 800 px fallaba **uno de cada cuatro** —la tumbona Iris perdió su bastidor
arqueado, la mesa Altea aclaró el tablero topo a beige y perdió el canto negro—. Con el flujo en
dos pasos, la tanda siguiente salió con **cero regeneraciones**.

**4 · El conteo 1:1 vale para listones y para tramas.** El modelo ensanchó los listones de la
mesa Atlanta (12 en vez de 30 y pico) y le inventó a la colchoneta un **acolchado en rombos**
teniendo el original costuras rectas.

**5 · La pieza de más también la inventa el modelo.** Dos ambientes duplicaron el producto en
fichas de una sola unidad; en uno la segunda salía **cortada por el borde**. Cortada cuenta.

**6 · El auditor tiene un punto ciego.** Solo mira los ALT, y las fotos de Balliu los tienen
genéricos («vista 3»). Dos fotos con comida —un bodegón de fruta, unas manzanas sobre una mesa—
le pasaban desapercibidas. Se encontraron **mirándolas**, y se retiraron.

### Hay que tener en cuenta

Fotografiar 50 fichas una a una destapó **cosas del catálogo que no cuadran**, ninguna de imagen.
Están todas en [`AVISOS_CATALOGO_2026-09-07.md`](AVISOS_CATALOGO_2026-09-07.md). Las dos que
necesitan respuesta del proveedor:

- **Parasol «Ocean tela» (382 €)** — título Ø200/Ø250 (redondo), fotos de un parasol
  **cuadrado**. Es la única ficha sin imagen nueva: no se inventa la forma de un producto.
- **Mesa Córcega (720 €)** — el CSV da **alto 90 cm**, imposible en una mesa de comedor (en su
  propia foto los respaldos superan el tablero) y el catálogo no lista esa referencia. Su ficha
  de medidas declara **solo el tablero**, que sí está verificado por triplicado.

Y tres títulos que no describen el producto —una **caja de seguridad** titulada «Mobiliario
exterior resina», una mesa **redonda** titulada «72×72 cm», una «Mesa alta 110 cm» donde 110 es
la altura—: eso lo lleva el compañero de SEO, no se ha tocado.

### Decisiones pendientes

- Los **dos vídeos en posición 0** (set Leisa 2.899 € y tumbona Hevea) — ¿deliberado? Es la
  imagen del listado y la `og:image`.
- **Pedir a Balliu las fotos en alta** sigue siendo gratis y convertiría estas 50 fichas en
  galerías completas de verdad, no solo con la primera imagen premium.

### Siguiente paso recomendado

Con 487 créditos y el frente de resolución cerrado, lo que más mueve la aguja ya no es la
imagen: es la **honestidad de las ~200 descripciones** con claims no verificables (UV,
«no almacenamiento en invierno»), pendiente desde hace tiempo y con solo la tumbona corregida.

---

## 2026-08-22 (L) — SE EXTRAE UN SKILL PORTABLE DE FOTOGRAFIA DE PRODUCTO

Sergio: *«esta skill podria exportarla y llevarla a otro proyecto, que sea otro tipo de producto…
sin estropear nada de lo que esta»*.

Hecho: **`foto-producto-ia`**, skill generico e independiente. **El skill de Santavila NO se ha
tocado** — verificado por md5: `a6cddcf9db2edb1e16c41772445511ec` antes y despues.

### Donde vive
| Ruta | Que es |
|---|---|
| `~/.claude/skills/foto-producto-ia/` | **instalacion** — activa en todos los proyectos de esta maquina |
| `skills-exportables/foto-producto-ia/` | **copia canonica y versionada** — la que se toca y se comparte |

Si se edita, se edita en el repo y se reinstala con `cp -r`. Lo comprueba un `diff -r`.

### Que se llevo y que se quedo
**Se llevo** (vale para cualquier producto fisico): las cinco leyes (fidelidad, LEY 0, lo que no se
vende no se dibuja, la metrica rechaza pero no acepta, lo que no se ha mirado no ha medido nada) ·
el cuestionario de arranque · la mecanica del generador (prompt corto, 1k + upscale, fisica y no
adjetivos) · las dos frases que rompen la fidelidad · la formula de composicion contra la pieza
fantasma · el QA de 4 bloques · las cuatro trampas · auditar hacia atras · el calculo de coste.

**Se quedo en Santavila** (y por eso el skill de proyecto sigue siendo necesario): los habitats
españoles y el registro de localizaciones · la paleta y el fondo bone · Hevea y Balliu · el
publicador de Shopify · las reglas de marca (nada de comida, nada de chalet de lujo, no montamos
a domicilio) · los scripts.

### El cuestionario, que es lo que lo hace portable
12 preguntas en 4 bloques. **Los bloques 1 (el producto) y 4 (lo prohibido) son obligatorios**:
son los que impiden inventar el producto y prometer de mas. Los bloques 2 y 3 traen valores por
defecto, pero se enseñan y se confirman — *un defecto aceptado a sabiendas es una decision; uno
aplicado en silencio es una suposicion*. Incluye una tabla de **que comprobar cuando el cliente no
sabe responder**, que pasa en la mitad de los proyectos.

### La prueba destapo un hueco real
Se recorrio el cuestionario con cuatro productos que NO son muebles: zapatilla, crema de 50 ml,
lavavajillas y anillo. **La toma 5 asumia centimetros** y ahi se rompia: en calzado el dato que
decide es la TALLA y la horma; en cosmetica el formato; en joyeria la ESCALA. Corregido: la toma 5
pasa a ser **"el dato por el que se devuelve el producto si falla"**, con una tabla por categoria.

*(Y al verificar que el exportable no arrastraba nada del proyecto, el filtro marco "Shopify"… en
la frase "Subir a Shopify, WooCommerce, PrestaShop o un PIM", donde es un ejemplo legitimo. Falso
positivo de manual, y justo la trampa que el propio skill documenta.)*

---

## 2026-08-22 (CIERRE) — LIMPIEZA, ESTADO DEL PROYECTO Y TRASPASO AL COMPAÑERO

Se acaban los creditos de imagen (quedan 7). Este es el punto de parada: que hay, que se ha
hecho, y **que le toca a quien siga**.

---

### 1 · DONDE ESTA EL PROYECTO (datos verificados hoy)

| | |
|---|---|
| Fichas ACTIVE | **171** |
| Con galeria completa (≥3 imagenes, todas ≥2.000 px) | **106** |
| Pendientes (≤2 imagenes) | **14 fichas · 2.764 EUR** |
| **Con galeria pero en BAJA RESOLUCION** (≥3 imagenes, alguna <2.000 px) | **51 fichas · 17.699 EUR** |
| Imagenes publicadas | **810** |
| Imagenes por debajo de 2.000 px | **386** |
| Violaciones de regla de marca | **0** |
| Alt vacios | 356 imagenes en 59 fichas |
| Creditos Higgsfield | **7** |

> **⚠️ El tercer grupo es el que faltaba en la primera version de este cierre.** 171 = 106 + 14 + 51.
> Esas **51 fichas (17.699 EUR)** tienen galeria, pero con imagenes por debajo de 2.000 px.
> **50 de las 51 son de BALLIU** — el otro proveedor, que en estas dos jornadas **no se ha tocado**:
> todo el trabajo ha sido Hevea. Y encajan con los alt vacios: 346 de los 356 son de Balliu, y 375
> de las 386 imagenes pequeñas tambien. **Son las mismas fichas**: galerias del proveedor, con
> varias fotos pequeñas y sin alt.
>
> La unica de Hevea en ese grupo es **`mesa-comedor-exterior-hpl-13590-cm` (mesa Corcega, 720 EUR)**:
> sus 3 imagenes son de 1.536x1.024 y 1.600x1.197, y 2 de las 3 estan sin alt. Esa si es nuestra y
> deberia entrar en la proxima tanda junto a las 14 pendientes.

En dos jornadas se ha pasado de 61 fichas con una sola foto a 106 con galeria completa.
**Ya no queda ninguna ficha bloqueada por falta de material**: lo ultimo que lo estaba —las
cuatro de "la modelo sentada"— se resolvio el 22-08 partiendo de fotos de 1080 px.

---

### 2 · LIMPIEZA HECHA HOY

**Borrado (48,3 MB), con registro en `images_generated/_limpieza_20260822.json`:**
- **131 ficheros `_raw*`** — capturas a 1024 px ANTES del upscale. Solo se borro cada una tras
  comprobar que en su misma carpeta existe un master ≥2.000 px. Uno se conservo por ser
  huerfano (`mundra_mesa/_raw01.jpg`).
- **12 ficheros `_RETIRADA_*.bak`** — tomas de consumible apartadas al derogarse la comida.
- `__pycache__/` y los `.pyc`.

Herramienta: `scripts/limpiar_intermedios.py` (dry-run por defecto).

**NO se ha borrado, y conviene saber por que:**

| Que | Por que se queda |
|---|---|
| `_foto_oficial_proveedor.*`, `_foto_catalogo_*` | Son la **referencia de fidelidad**: sin ellas no se puede auditar despues si el mueble se respeto |
| `images_generated/brand/` | **La usa `theme/templates/product.json`** |
| `images_generated/leisa/` y `tumbona/` | **Siguen publicadas en Shopify** (y ambas fichas llevan VIDEO en la posicion 0, de `spot-leisa/`) |
| `spot-leisa/` (88 MB) | Produce ese video, que esta **en produccion** |
| `_BORRADAS_consumibles_20260822/` | Backup reversible del borrado de hoy |
| Los `.csv` / `.json` de la raiz | O los usa un script, o son **evidencia citada en este JOURNAL** (backups de precios, auditorias) |

> **Aviso:** el primer barrido de limpieza iba a borrar `leisa/`, `tumbona/` y `brand/` por
> "no declaradas en el publicador". Las tres estaban VIVAS. **Que una carpeta no aparezca en el
> publicador no significa que no se use**: puede estar publicada desde una tanda antigua, o
> usarla el tema. Comprobar SIEMPRE contra Shopify y contra `theme/` antes de borrar.

---

### 3 · DEUDA CONOCIDA: los dicts antiguos del publicador

`scripts/publicar_galeria_producto.py` acumula **40 dicts y 481 ficheros declarados**. De esos,
**31 ficheros ya no existen** y es ESPERADO:
- las tomas `05_asmr_<consumible>` se retiraron el 03-08-2026 al derogarse la comida;
- las carpetas `brandon/`, `brandon2p/` y `albania/` se rehicieron con otro nombre.

**No se han borrado los dicts**: son la trazabilidad de que se publico, con que alt y cuando.
Para verlo en cualquier momento:

```
python3 scripts/publicar_galeria_producto.py --verificar
```

⚠️ **No reactives un dict antiguo poniendolo en `ACTIVA`.** El guardia lo abortara (para eso
esta). Si hay que republicar una de esas fichas, se crea un dict NUEVO con los ficheros que
existan hoy.

---

### 4 · PARA EL COMPAÑERO (GEO/SEO) — tres cosas, por orden de importancia

#### 4.1 · Cinco fichas donde el TITULO y la ficha de medidas NO dicen lo mismo
El titulo lo generaste tu (SEO) a partir del CSV; la imagen de medidas sale del **catalogo PDF**,
que es la fuente que manda cuando discrepan (regla de Sergio, 21-08-2026). **Las cinco tienen el
ANCHO mal en el titulo:**

| € | Handle | Titulo dice | Catalogo dice |
|---|---|---|---|
| 2.109 | `sofa-terraza-3-plazas-estilo-contemporaneo-215104-cm` | 215×104 | **200**×104 |
| 1.805 | `balancin-jardin-exterior-148194-cm` | 148×194 | 148×**207** |
| 1.580 | `sofa-terraza-2-plazas-estilo-contemporaneo-164104-cm` | 164×104 | **141**×104 |
| 1.019 | `sillon-exterior-estilo-elegante-80104-cm` | 80×104 | **78**×104 |
| 559 | `sillon-exterior-estilo-contemporaneo-68115-cm` | 68×115 | **60**×115 |

Las tres primeras son la serie **BOLONIA XL** (catalogo pag. 30: XL-1 78×84×104, XL-2
141×84×104, XL-3 200×84×104) y la ultima es **HASTON-1** (pag. 32: 60×62×115). El titulo lleva
la cota vieja del CSV. **Yo no toco titulos: son tuyos.** Pero el handle tambien lleva el numero,
asi que cambiarlo implica redireccion — decide tu como hacerlo.

*(Ojo con los reposapies: sus titulos llevan TRES cotas —"70×45×44"— y parecen discrepar cuando
no lo hacen. Estan bien.)*

#### 4.2 · Los 356 alt vacios NO son donde parece
**346 de los 356 son de BALLIU**, no de Hevea. De los 10 de Hevea, 7 estan en fichas todavia
pendientes de galeria: **se resolveran solos** cuando se completen. En fichas Hevea ya
terminadas solo quedan **3**.

O sea: el trabajo de alt es practicamente todo **Balliu**, y son fichas con foto original del
proveedor, no galerias generadas. Cuesta 0 creditos.

#### 4.3 · Pregunta pendiente al proveedor (Hevea) — el YULIEN
El catalogo (pags. 64 y 104) describe el **YULIEN Banco con mesa** como *"Blanco / White /
Blanc"*, pero **su unica foto —la del propio catalogo— es NEGRA**. Esa etiqueta "Blanco" aparece
identica en la Kavana, la Venecia, la Boston y el Gulliver de la misma pagina, asi que parece
heredada de la plantilla. **Se publico en negro**, que es lo que muestra su foto (la ley de
fidelidad manda sobre la etiqueta). **Si existe acabado blanco, necesita su propia foto.**

---

### 5 · LO QUE QUEDA POR PRODUCIR (cuando haya creditos)

14 fichas, **2.764 EUR**, todas por debajo de 570 EUR:

| € | Ficha | Nota |
|---|---|---|
| 569 | mesa de centro 125 (BOLONIA-4) | cota **doble fuente** 125×65×42; su foto tiene vasos que hay que quitar |
| 400 | reposapies 85×50×43 | |
| 339 | mesa de centro 90 (UNIVERSAL-80) | |
| 323 | mesa de centro 120 | |
| 218 | set losas cemento | el CSV le asigna la foto de OTRO producto — mirar antes |
| 200 | silla Janeiro | catalogo pags. 67/81, la imagen embebida salio a 167×216 px |
| 187 | taburete Etna | |
| resto | fundas, bases de parasol, silla Venus | piezas de <130 EUR |

**Coste estimado: ~110 creditos** (8 por ficha: 2 generaciones + 2 upscales + la ficha de
medidas, que es overlay y no gasta).

**Mas la mesa Corcega (720 EUR)**, unica ficha Hevea del grupo de baja resolucion: 8 creditos mas.

### PRESUPUESTO DE LO QUE QUEDA *(medido, no estimado — 22-08-2026)*

**Coste unitario real:** en la sesion de hoy se gastaron **268 creditos** para **65 imagenes IA
publicadas** = **4,12 creditos por imagen**. El teorico es 4,00 (2 de generacion + 2 de upscale,
confirmado en el historico de transacciones); el 0,12 extra son los rechazos, ya descontados los
refunds de los jobs que fallan solos.

**Una ficha de pieza suelta = 2 imagenes IA + la de medidas (overlay, 0 creditos) = 8,2 creditos.**

| Bloque | Fichas | Creditos | € |
|---|---|---|---|
| A · 14 pendientes (mesas de centro, fundas, sillas, accesorios) | 14 | 129 | 6,34 |
| B · mesa Corcega — la unica Hevea en baja resolucion | 1 | 8 | 0,40 |
| C · 50 fichas BALLIU, receta de 3 tomas | 50 | 412 | 20,20 |
| **TOTAL minimo viable** | **65** | **~550** | **~27 €** |
| *variante: Balliu con receta completa de 4 tomas* | 65 | ~960 | ~47 € |

*(al precio del pack de 1.000 creditos: 49 € = 0,049 €/credito)*

**Lo importante: el plan PLUS ya incluye 1.000 creditos al mes**, o sea **~121 fichas mensuales
sin pagar nada extra**. Los ~550 creditos que faltan **caben de sobra en una sola renovacion**.
Comprar solo tiene sentido si hay prisa por cerrarlo antes de que renueve.

**Coste por ficha: 0,40 €.** Puesto al lado del valor de catalogo que mueve (fichas de 300 a
1.500 €), la produccion de imagen no es el cuello de botella economico — lo es el tiempo y los
creditos disponibles en el mes.

### Antes de gastar en BALLIU, dos comprobaciones hechas hoy
1. **Su catalogo NO trae formulas de composicion** (212 paginas, cero patrones `NxA+B+...`): la
   auditoria de pieza fantasma que tan bien funciono en Hevea **no se puede portar tal cual**.
2. **Su catalogo tampoco trae fotos mejores**: las imagenes embebidas llegan como mucho a
   **1.119 px** de lado menor y la mayoria no pasa de 600. Se llama *"Baja resolución"* con razon.
   Las fotos ya publicadas (mediana **921 px**) son lo mejor que hay.

Conclusion: para Balliu **no hay atajo gratis**. O se genera (412 creditos) o **se le piden las
fotos en alta al proveedor** — que es gratis y deberia intentarse primero.

### El frente BALLIU — sin abrir
**50 fichas, 17.699 EUR.** No se ha tocado en estas dos jornadas. Antes de decidir nada hay que
mirar dos cosas, porque **no se parece al frente Hevea**:
1. **De donde salen sus fotos.** Son galerias del proveedor (hasta 14 imagenes por ficha), no la
   foto unica que teniamos en Hevea. Puede que baste con pedir material mejor a Balliu.
2. **Si Balliu tiene catalogo con formula de composicion**, como Hevea. **COMPROBADO HOY: NO.**
   Su catalogo (`proveedores_raw/balliu/2025 CATALOGO GENERAL - Baja resolución.pdf`, 212 paginas)
   tiene **cero** lineas con el patron `NxA+B+...`. Es decir: **la auditoria de pieza fantasma que
   tan bien funciono en Hevea NO se puede aplicar igual en Balliu**; habra que deducir la
   composicion de otra forma (tarifa por piezas, `balliu_smart_mapping.json`, o preguntando).

A ojo, rehacerlas con el metodo Hevea serian **~400 creditos**. Antes de gastarlos, conviene la
conversacion con Sergio: quiza para Balliu la respuesta no sea generar, sino **pedir las fotos en
alta al proveedor**.

---

### 6 · COMO SEGUIR (el metodo, en cuatro lineas)

1. **Antes de generar un SET**, buscar su serie en el catalogo y leer la **formula**
   (`2xA+B+D`). Lo que no este en la formula **no se vende**: no se dibuja.
2. **Anclar siempre** a la foto oficial y **CONTAR** los cojines contra ella antes de aceptar.
3. **Mirar en grande.** Hoy, cuatro veces, una caja de muestreo / un filtro / una miniatura
   dieron un falso positivo. *Un filtro que no se ha mirado no ha filtrado nada.*
4. Tras cada cambio de regla, pasar **`python3 scripts/auditar_reglas_galeria.py`**: una norma
   nueva no limpia sola lo ya publicado (asi aparecieron 8 imagenes de comida tres semanas
   despues de prohibirla).

**Herramientas** (todas con dry-run):
| Script | Para que |
|---|---|
| `publicar_galeria_producto.py` | publica una tanda · `--verificar` para la integridad de los dicts |
| `auditar_reglas_galeria.py` | formulas del catalogo + reglas de marca sobre los alt |
| `bbox_producto.py` | contorno del producto · **siempre con `--hoja`, y mirar la hoja** |
| `overlay_medidas_producto.py` / `ficha_medidas_set.py` | toma 5, determinista, 0 creditos |
| `borrar_media_consumibles.py` | borra media de Shopify con backup local previo |
| `limpiar_intermedios.py` | limpia `_raw*` y `_RETIRADA_*` comprobando que hay master |

---

## 2026-08-22 (K) — el sillon y las dos mesas · 2.403 EUR · se acaban los creditos

Tres fichas mas, y con ellas se agota el saldo (7 creditos).

| Ficha | € | Mundo |
|---|---|---|
| Cupra-1 sillon | 1.019 | **C15 cigarral toledano** (mundo de Cupra-8, mismo blanco+salvia... ver abajo) |
| Mesa centro bicolor 120 | 715 | **B6 Casa payesa de Ibiza** |
| Mesa Mundra 150 | 669 | **C6 Azotea de Salamanca** (mundo de la Mundra redonda) |

**Pieza fantasma fuera:** la foto oficial de la Mundra 150 (5.494x4.300, en la playa) sale con
**seis sillas** que no se venden con la mesa. Borradas. El alt lo dice: *"se vende solo la mesa,
sin sillas"*.

### La caja de muestreo vuelve a mentir (cuarta vez en el dia)
El packshot de CUPRA-1 devolvio la estructura **tortola** y parecia un fallo de acabado. La
metrica lo confirmaba: **L=209 en la oficial frente a L=151 en la generada**. Pero al ampliar la
foto oficial, **la estructura ES tortola**: mi caja habia caido en el SUELO claro, no en el
brazo. El generado era fiel. Corregido el alt para que diga "tortola" y no "blanco".

Cuatro veces hoy: cajas fuera del mueble (Loira-8), filtro por subcadena (buganVILLA), miniatura
(Cupra-7 "con dos mesas") y ahora otra vez la caja. **Siempre el mismo antidoto: mirar en grande.**

### Y el propio auditor cayo en su trampa
Tras publicar, `auditar_reglas_galeria.py` marco la Mundra como COMIDA por *"una **jarra de**
gres con romero"* — que es ceramica con una planta, atrezzo permitido. Se ha añadido al script
una lista `NO_ES_COMIDA` (jarra de gres/barro, bucaro, tinaja, maceta...) y se reescribio el alt
a "bucaro de gres". **Un filtro de reglas necesita su propia lista de excepciones, o genera el
mismo ruido que pretende cazar.**

### Cierre del dia
- **106 fichas con galeria completa** (>=3 imagenes, todas >=2.000 px).
- **Pendientes: 14 fichas, 2.764 EUR** — todas por debajo de 570 EUR. Se empezo el dia con
  **25 fichas y 15.475 EUR**.
- **0 violaciones de regla** en las imagenes publicadas.
- Alt vacio: 356 imagenes en 66 fichas — sigue pendiente (SEO del compañero).
- **Creditos: 7.** Hasta aqui llega la produccion.

---

## 2026-08-22 (J) — CUATRO MAS DESDE 1536x1024 · 6.603 EUR

Con la formula del catalogo en la mano y la tecnica de anclaje ya probada, cuatro fichas mas
cuyo unico material era **una foto de 1536x1024**:

| Ficha | € | Fórmula / pieza | Mundo |
|---|---|---|---|
| Odin-7 set | 2.239 | **2xA+B+D** (p42): 2 sillones + sofa 2pl + SAIPROS-90 | **C11 Lanzarote** |
| Cupra-3 sofa 3pl | 1.840 | pieza suelta | **B15 Costa Daurada** |
| Bellagio-3 sofa 3pl | 1.489 | pieza suelta | **B10 Cabo de Gata** |
| Bellagio-2 sofa 2pl | 1.055 | pieza suelta | **B10 Cabo de Gata** |

**Odin-7 es el hermano BLANCO de Odin-8 (antracita)**, asi que NO hereda el mundo del set sino
el de **Odin-1 y Odin-2, los otros dos blancos**: C11 Lanzarote. La regla del habitat va por
ACABADO, no por familia.

**Pieza fantasma evitada:** en la foto de Cupra-3 salia una mesa de centro que no se vende con
el sofa. Borrada.

### Una discrepancia de cotas que NO era discrepancia
En BELLAGIO el catalogo da **"43/39"** y el CSV **"82"**. Parecia el caso clasico de "manda el
catalogo"... pero **no miden lo mismo**: 43/39 es la altura del **ASIENTO** (el Bellagio es un
lounge bajo) y 82 la altura **total**. Un sofa con respaldo de 43 cm de alto total no existe
(LEY 0: *si no soy capaz de creerlo, no lo creo*). Lo que valida la lectura es que **ancho y
fondo SI coinciden** en las dos fuentes (198x75 y 150x75): estoy mirando la pieza correcta.
Se publica **82**, que es la cota comparable y la que coincide con el titulo.

**"Manda el catalogo" presupone que las dos fuentes miden LA MISMA cota.** Antes de aplicar la
regla hay que comprobar que ancho y fondo cuadran; si solo baila el alto, probablemente sean
cotas distintas, no una contradiccion.

En CUPRA, en cambio, CSV y catalogo coinciden al centimetro (185x75x90 y 65x75x90): doble
fuente.

### Estado del catalogo al cierre
- **103 fichas con galeria completa** (>=3 imagenes, todas >=2.000 px).
- **Pendientes: 17 fichas, 5.167 EUR** (se empezo el dia con 25 y 15.475 EUR).
- **0 violaciones de regla** en las 807 imagenes.
- Alt vacio: 359 imagenes en 66 fichas — sigue pendiente, es SEO del compañero.

**Coste:** 10 generaciones + 9 upscales = **~38 creditos** (63 -> ~31). Dos generaciones
fallaron con "out of credits" en pleno lote y hubo que relanzarlas: **con el saldo bajo conviene
lanzar de 4 en 4, no de 8 en 8**, y upscalear lo aprobado antes de generar mas (el upscale es lo
que convierte una imagen en publicable).

---

## 2026-08-22 (I) — CAEN LAS CUATRO DE "LA MODELO SENTADA" · 3.685 EUR

Las unicas cuatro fichas que quedaban **bloqueadas por falta de material**: en su UNICA foto
(1080 px) la modelo se sienta EXACTAMENTE sobre el sofa que se vende, y al borrarla el modelo
rehacia el asiento como **un cojin corrido** donde hay varios.

La formula que funciono el 21-08 en Loira-8 las abre las cuatro:

> *"remove the seated person completely and restore the empty seat cushions as separate
> individual cushions, never one continuous pad"*

...y despues **contar** contra la foto: **3 respaldos + 3 asientos** en Dounvil-3, **2 + 2** en
Albania-2, Acapulco-2 y Manhatan-2. Las cuatro salieron bien **a la primera**, partiendo de
1080 px. Ademas se limpiaron los consumibles de las fotos originales (una copa de vino en
Acapulco-2) y el atrezzo ajeno (mesas, reposapies, libros, sombrero).

| Ficha | € | Mundo (heredado de su hermana del mismo acabado) |
|---|---|---|
| Dounvil-3 | 1.175 | **A11 Costa da Morte** — granito, tojo en flor, brezo, el Atlantico |
| Albania-2 | 950 | **A10 Puerto pesquero asturiano** — casas de colores, barcos, granito mojado |
| Acapulco-2 | 845 | **C6 Azotea de Salamanca** — piedra de Villamayor, la catedral al atardecer |
| Manhatan-2 | 715 | **C5 Pirineo aragones** — muro de piedra seca, lavanda, pizarra |

Las cuatro son **antracita**, y las cuatro heredan el habitat de la pieza hermana con ese mismo
acabado. Cotas del CSV (estas series no estan en el catalogo PDF), verificadas una a una contra
el titulo de Shopify: 190x85, 145x100, 131x70 y 133x70. Contorno comprobado con `--hoja` en las
cuatro antes de dibujar.

**Ya no queda ninguna ficha bloqueada por falta de material.** Lo que queda son 21 fichas
(~11.790 EUR) cuyo original esta por debajo de 1.100 px — el mismo caso que estas cuatro, que
han demostrado que **1080 px bastan** si el anclaje y el conteo se hacen bien.

**Nota de incidencia:** Acapulco-2 corto con un error SSL DESPUES de subir las 3 imagenes; las
nuevas estaban dentro pero la foto vieja seguia en pos 0. Se completo a mano (borrado +
reorder) y se verifico. **Un fallo de red tras "todas READY" deja la ficha a medias, no vacia:
hay que mirar el estado real antes de reintentar.**

**Coste:** 8 generaciones + 8 upscales = **32 creditos** (95 -> 63).

---

## 2026-08-22 — AUDITORIA POR FORMULA: 98 formulas del catalogo contra todo lo publicado

Sergio: *«gracias a esta formula haz auditoria de lo hecho por si hay alguna discrepancia»*.
Si la formula de composicion existe para HASTON, existe para todas las series. Se extrajeron
**100 formulas** del catalogo y se cruzaron con las **795 imagenes** de las 171 fichas ACTIVE.
Herramienta nueva y reutilizable: `scripts/auditar_reglas_galeria.py`.

### Resultado

| Bloque | Resultado |
|---|---|
| **Composicion** (formula vs. piezas dibujadas) | **15 / 15 correctas** |
| **Cotas** (alt vs. catalogo) | **6 / 6 exactas** |
| **Reglas de marca** sobre los alt | **13 incumplimientos** -> corregidos |

**La composicion y las cotas estaban limpias.** Ni un reposapies fantasma mas alla de los tres
que ya se corrigieron el 21-08 (Bellagio-8, Haston-7 y Haston-8). Las 6 fichas de medidas
auditables coinciden **al centimetro** con el catalogo: Bolonia XL-8 (200x84x104 / 78x84x104 /
mesa 125x65x42), Odin-8, Brandon-8 (mesas 80 y 60 Ø), Bellagio-7, Yina-7 y Yina-8.

### Lo que SI aparecio: 13 imagenes que incumplian reglas nuestras

**a) Comida y bebida — 8 imagenes.** La derogacion del 03-08-2026 (*"nada de comida ni bebida"*)
nunca se aplico hacia atras: seguian vivas 8 tomas de consumible en fichas ACTIVE por valor de
**17.082 EUR** — queso y pan (Damasco-7), limonada y sandia (Loira-7), te helado (Leisa-8),
sidra (Albania-7), albariño y berberechos (Dounvil-8), gazpacho (Manhatan-8), melocoton
(Manhatan-7) y agua con gas (tumbona).

**b) Macro de tejido — 1.** Leisa-8 pos4, *"detalle macro del tejido"*: mostraba una trama
gruesa tipo tweed. Es exactamente lo que prohibe la §15 (el macro extremo empuja al modelo a
fabricar textura).

**c) Chalet de lujo y piscina — 3.** LOIRA-7 (2.899 EUR) tenia sus **dos** ambientes en *"una
villa de la Costa Blanca con piscina"* y *"un porche abierto a la piscina"*; la cama balinesa de
198 cm, en *"una villa mallorquina"*.

**d) Alt vacio — 363 imagenes** en 66 fichas. Anotado, no tocado: es SEO, territorio del
compañero.

### Correcciones aplicadas
- **9 borradas** (8 de comida + el macro) con `scripts/borrar_media_consumibles.py`. Las fichas
  bajan de 5-6 a 4-5 imagenes, que es **la receta canonica** (packshot + 2 ambientes + ASMR):
  esa quinta toma de consumible era un extra del sistema viejo. Coste: **0 creditos**.
  Reversible: cada imagen se descargo antes a `images_generated/_BORRADAS_consumibles_20260822/`.
- **LOIRA-7 rehecha** en **C21 Albarracin (Teruel)** — rodeno rosado, la muralla en la ladera,
  balcon de madera. Estrena Aragon interior. Conteo verificado: 6 respaldos, igual que su foto.
- **Cama balinesa 198**: la "villa mallorquina" pasa a **casa de campo mallorquina** — piedra
  seca, olivos, barro cocido.
- **DAMASCO-7**: se le añade la ficha de MEDIDAS que le faltaba, con las cotas del catalogo p35
  y **la composicion declarada** ("1 sofa de 2 plazas · 2 sillones · 1 mesa"). **0 creditos.**

**Verificacion final: 0 violaciones en las 791 imagenes.**

### Dos trampas de metodo que la auditoria se comio (y que el script ya evita)
1. **Buscar `villa` por subcadena da 25 falsos positivos de 29**: buganVILLA, seVILLAna,
   VILLAmayor. Hay que usar `\bvilla\b`. Es el mismo error que las cajas de muestreo fuera del
   mueble: **un filtro que no se ha mirado no ha filtrado nada.**
2. **`BOLONIA XL-8` casaba con `BOLONIA-8`**, que es otra serie en otra pagina (hay **5** series
   Bolonia: normal, XL, reclinable, cuerda reclinable y rinconera). Aqui las formulas coincidian
   por suerte. El script prueba ahora el nombre **mas largo primero**.
3. Y una tercera, visual: en el mosaico pequeño **CUPRA-7 parecia tener dos mesas**. En grande
   eran dos sillones a la derecha y una sola mesa. **La miniatura no decide.**

**Coste total de la auditoria + correcciones:** 3 generaciones + 3 upscales = **12 creditos**.

---

## 2026-08-21 (F+G) — LA FORMULA DEL CATALOGO CONTRA LA PIEZA FANTASMA · 8 sets mas

Ocho fichas mas, **26.109 EUR**, en dos tandas. Con la (E) de esta misma tarde: **12 fichas y
40.847 EUR** verificados (media>=4, min_lado>=2000 px, 0 alt vacios).

### (F) Completar lo empezado — 15.885 EUR por la mitad de creditos
Cuatro sets tenian **packshot + un ambiente** publicados y se habian quedado a medias. Solo
faltaban la toma 3 y el ASMR: **2 tomas por ficha en vez de 4**.

| Ficha | € | Mundo (ya fijado por su serie) |
|---|---|---|
| Cupra 3 pl. | 4.345 | C15 cigarral toledano |
| Bolonia XL 2 pl. | 4.175 | C8 Cadaques |
| Cupra 2 pl. | 3.825 | C15, otro rincon |
| Damasco | 3.540 | B2 cortijo sevillano |

**Lo que hay que mirar antes de abrir un frente nuevo:** cuantas fichas estan a medias. Salen
mucho mas baratas que empezar de cero y ademas heredan su mundo, asi que la coherencia de
secuencia sale gratis.

### (G) La formula del catalogo desmonta una pieza fantasma
Catalogo **pagina 32**, serie HASTON, literal:

```
A=HASTON-1 sillon   B=HASTON-2 sofa 2pl   C=HASTON-3 sofa 3pl
D=SAIPROS-90 mesa   E=SAIPROS-120 mesa    F=LIEVAN-5 REPOSAPIES
HASTON-7 = 2xA + B + D          HASTON-8 = 2xA + C + E
```

**La F no entra en ninguna de las dos formulas.** Los **dos reposapies** que salen en las fotos
del proveedor de Haston-7 y Haston-8 **no se venden con el set**: son un articulo aparte con su
propio codigo. Se han borrado de todas las tomas. Lo mismo en **Leisa-7** (misma estructura de
set y el titulo tampoco los incluye; Leisa no esta en el catalogo, asi que se aplica el criterio
que no promete de mas).

Ademas se quito la modelo sentada de Haston-7, Leisa-7 y Adel-7 —ya con la formula que funciono
en Loira-8— y los consumibles de las fotos originales (dos copas de vino en Leisa-7, una vela en
Haston-7).

| Ficha | € | Mundo |
|---|---|---|
| Haston-8 | 2.755 | C13 carmen del Albaicin |
| Adel-7 | 2.579 | C17 azotea de Cartagena |
| Leisa-7 | 2.535 | C14 sobre la hoz del Huecar |
| Haston-7 | 2.355 | **C20 La Alberca (Salamanca)** — estrena Castilla y Leon rural |

### Un rechazo objetivo mas
El ambiente A de Adel-7 saco **la mitad izquierda de los cojines en beige** y la derecha en gris.
Medido: oficial **R−B = +10**, packshot generado **+0,6**, y ese lado izquierdo **+48,4** con el
doble de luminancia. No era la luz, era otro tejido. Regenerado diciendo *"ALL the seat and back
cushions are the SAME DARK GREY fabric — none of them beige, cream or tan"* -> **+0,5 / −21**.

### Nota de proceso
Un packshot de producto **blanco sobre fondo bone** da **std ~26**, cerca del umbral de "imagen
vacia" (~15). No es un fallo: el std detecta el gradiente en blanco, **no juzga la calidad**. Hay
que mirarla igual.

**Coste de las dos tandas:** 25 generaciones + 25 upscales ≈ **98 creditos** (205 → 107).

**Siguiente:** quedan ~21 fichas ACTIVE con <=2 imagenes (unos 15.400 EUR), casi todas por debajo
de 1.100 px de origen. Ahi la foto del proveedor ya no da para 2.000 px y habra que decidir si se
acepta menos resolucion o se pide material.

---

## 2026-08-21 (E) — LOS SETS GRANDES: 14.738 € que solo tenian la foto del proveedor

Cuatro fichas de alto ticket del frente de baja resolucion, publicadas con galeria completa:

| Ficha | € | Habitat estrenado | Tomas |
|---|---|---|---|
| Loira-30 rinconera HPL | 4.225 | **C16 patio de casona, Caceres** | 4 |
| Adel-30 rinconera | 3.819 | **C17 azotea de Cartagena** | 4 |
| Loira-8 rinconera HPL | 3.795 | **C18 terraza de laja, Cangas de Onis** | 4 |
| Banco Yulien con mesa | 2.899 | **C19 huerto de La Vera, Extremadura** | 5 (con medidas) |

Caen tres de las cuatro zonas infrautilizadas del registro: Extremadura, Murcia capital y
Asturias interior.

### Tres rechazos objetivos, y por que
1. **El aluminio antracita se volvio laton.** Los dos ASMR (Loira-30 y Adel-30) salieron con el
   faldon de la mesa dorado. Medido sobre los pixeles del mueble: el aluminio oficial da
   **R−B = −7 a −23** (frio) y el generado **+67 / +60**. Lo causaba la frase `warm raking
   afternoon light` del prompt. Corregido nombrando el color y fijando balance neutro
   (`the aluminium must stay dark neutral anthracite grey — never golden, brass or bronze`):
   los regenerados dan **+1,1 y −19**. Aceptados.
2. **El tablero de la mesa de centro cambio de acabado.** El packshot de Loira-8 devolvio un
   tablero **beige claro tipo madera** donde el original es **gris pizarra oscuro**. Aqui la
   metrica no valio: mis cajas de muestreo cayeron fuera del mueble (fondo bone y suelo) y
   daban numeros sin sentido — el mismo error del "brazo alu" de la manana. **Decidio el
   recorte lado a lado.** Corregido nombrando el material.
3. **La modelo sentada, resuelta.** Loira-8 y Adel-7 traen una modelo sentada ENCIMA del sofa.
   En Loira-8 funciono pedir de forma explicita *"restore the empty seat cushions as separate
   individual cushions, never one continuous pad"*: se conto **7 respaldos** contra la foto
   oficial antes de aceptar. Es la primera vez que el fallo "modelo sentada" se supera sin
   necesidad de otra foto.

### El catalogo, otra vez, decide
- **El Yulien no tenia cotas** en el CSV (vacias). Estan en el catalogo, **paginas 64 y 104**:
  mesa 150×80×75 H, **totales 220×150×75 H**. Con eso se dibujo la toma 5.
- **El cojin de banco NO esta incluido** (COD LUX BN95 aparte). Se declara en el alt de la
  ficha de medidas, sin dibujarlo. Pieza fantasma evitada.
- **Los tres sets rinconera NO llevan ficha de medidas**: el CSV trae las cotas vacias y la
  serie no aparece en el catalogo PDF. Sin dato verificado, no se dibuja. 4 tomas y punto.

### ⚠️ Discrepancia que hay que preguntar al proveedor
El catalogo describe el **YULIEN Banco con mesa** como *"Blanco / White / Blanc"*, pero **su
unica foto —la del propio catalogo— es NEGRA**. La etiqueta "Blanco" aparece identica en la
Kavana, la Venecia, la Boston y el Gulliver de esa misma pagina, asi que parece heredada de la
plantilla. Se genero **en negro**, que es lo que muestra su foto: la ley de fidelidad manda
sobre la etiqueta (*variante = su propia foto*), y pintarlo de blanco habria sido inventar el
mueble. **Pendiente de confirmar con Hevea si existe acabado blanco**; si existe, necesita su
propia foto.

*(Nota aparte: la foto oficial del Yulien es ella misma un render con comida y un chalet de
lujo. No hay otra. Se uso como ancla de geometria y se limpio la escena entera: mesa vacia y
huerto extremeno.)*

**Coste:** 19 generaciones + 16 upscales ≈ **70 creditos** (275 → 205).

**Siguiente en este frente:** Adel-7 (2.579 €) — misma familia, misma modelo sentada, y ahora
sabemos como quitarla. Despues siguen ~88 fichas por debajo de 2.000 px.

---

## 2026-08-21 (D) · EL CATÁLOGO TENÍA LAS FOTOS — 5 rescates, 4.558 €

Sergio: *«revisa el catálogo, ahí lo tienes todo, todo todo... no tengo fotos de las que me
solicitas, tienes que buscarlas dentro del catálogo, o revísalas en todas las carpetas de
proveedores»*. Tenía razón. **Cinco de las siete fichas bloqueadas se desbloquearon sin pedir
una sola foto nueva.**

| Ficha | € | Qué lo resolvió |
|---|---|---|
| **Pérgola Venecia** | 2.045 | catálogo pág. 207 |
| Diva-1 bicolor | 945 | foto oficial del set Diva-7 |
| Mesa Mundra Ø100 | 585 | catálogo HORECA pág. 13 |
| Haston-1 | 559 | catálogo pág. 32 |
| Banco Gulliver | 424 | catálogo pág. 207 |

### La pérgola: lo decidió una línea de tarifa

> *Pérgola VENECIA · 300×300×250 H · COD VC1690 · **Opcional: anclaje en patas para sujetar
> al suelo** (COD: AJ30)*

Ofrecer anclaje **opcional en las patas** solo tiene sentido en una estructura **exenta**. La
foto de la misma página lo confirma: autoportante, seis patas sobre dados de hormigón, en
mitad de un césped, sin tocar fachada. Y aparece junto a la Kavana y la Boston, que llevan
cuatro jardineras de lastre — el mismo concepto.

**El packshot que dormía en cuarentena era el correcto.** Sus cuatro imágenes se publicaron
**con coste cero de créditos**; solo hubo que añadirle la ficha de medidas.

### Lo que enseñó cada rescate

- **Haston-1**: la pág. 32 trae la serie completa **sin modelo**. El sillón, entero y de
  frente. La foto que el CSV le asigna (`reposapies haston.jpg`) tiene una modelo sentada
  encima; la del catálogo, no.
- **Diva-1**: la foto oficial del **set** Diva-7 tiene un sillón libre a la derecha, de
  frente. La del SKU lo muestra de espaldas.
- **Mundra**: el catálogo HORECA permite **contar las patas**: son **CUATRO**. El modelo había
  dibujado tres y por eso se rechazó — el rechazo era correcto y ahora se puede regenerar bien.
- **Gulliver**: la pág. 207 trae el banco limpio y **en color**, no el montaje roto en blanco
  y negro con recortes superpuestos que da el CSV.

### Regla que sale de aquí

**Cuando la foto del SKU no sirve, el catálogo es la segunda fuente — y muchas veces la
buena.** Antes de mandar una ficha a cuarentena hay que mirar: (1) el catálogo PDF general,
(2) el catálogo HORECA, (3) la foto oficial del SET al que pertenece la pieza. Las tres
existían y ninguna se había peinado.

### Estado

**57 fichas publicadas hoy · 59.212 € de catálogo.** De las 13 que quedaban con una sola foto
se bajó a **8**; y de esas, cuatro son las de la modelo sentada en el sofá (Dounvil-3,
Albania-2, Acapulco-2, Manhatan-2 = 3.685 €), donde ni el catálogo ni las fotos de set
resuelven: en todas la modelo se sienta justo en el sofá que hace falta.

---

## 2026-08-21 (C) · SE ABRE EL FRENTE DE LA BAJA RESOLUCIÓN — 52 fichas, 54.654 €

Con las 13 de una sola foto bloqueadas por falta de material, se pasó al **frente grande**:
las fichas que tienen galería pero con las fotos viejas del proveedor **por debajo de
2.000 px**. Eran 96 al empezar la jornada (85.949 €).

Los primeros cuatro son los de más valor de todo el catálogo pendiente: **sets de 3.500 a
4.345 € que solo tenían DOS imágenes**, una de ellas a 977–1.333 px.

| Set | € | Hábitat |
|---|---|---|
| Cupra-8 (3 pl. + 2 sillones + mesa) | 4.345 | C15 cigarral toledano |
| Bolonia XL-7 (2 pl. + 2 sillones + mesa) | 4.175 | C8 Cadaqués |
| Cupra-7 (2 pl. + 2 sillones + mesa) | 3.825 | C15 cigarral toledano |
| Damasco-8 (3 pl. + 2 sillones + mesa) | 3.540 | B2 cortijo sevillano |

Sus fotos oficiales son las mejores del catálogo: **5.000–6.000 px y limpias**. Ninguno lleva
imagen de medidas: los sets no traen cotas en el CSV.

El filtro de contenido bloqueó dos generaciones por mencionar a la modelo de la foto de
referencia; se resolvió redactando el prompt sin nombrarla («remove everything else»).

**Total de la jornada: 52 fichas, 54.654 € de catálogo.** Créditos 707 → ~290.

**Siguiente en este frente:** Loira-30 (4.225), Adel-30 (3.819), Loira-8 (3.795) y el banco
Yulien (2.899) — los cuatro con foto oficial limpia y en alta resolución, unos 48 créditos.

---

## 2026-08-21 (B) · HASTA DONDE LLEGA EL MATERIAL — 48 fichas, 38.769 €

Sergio: *«continua generando imagenes hasta acabar los creditos»*. No se acabaron: **quedan 339**.
Lo que se acabó fue el **material utilizable**. Las 13 fichas que siguen con una sola foto no
esperan créditos — esperan una foto que se pueda usar.

### Lo que desbloqueó la regla del catálogo

Sergio fijó hoy: **si el CSV y el catálogo discrepan, manda el catálogo**. Con eso cayó el
bloqueo de **Bolonia XL** (4.708 €), parado desde ayer por 215/164/80 contra 200/141/78.
Publicadas con la cota del PDF.

Y al ir a por ellas apareció otra cosa: **el CSV asigna a BOLONIA XL-3 —el sofá de 3 plazas—
la foto de un sofá de DOS plazas**, la misma pieza que XL-2. Se resolvió usando la foto
oficial del set XL-8, donde sí aparece el de tres plazas real. De paso se verificó que el set
publicado ayer estaba bien: su packshot coincide con la foto oficial, tres cojines y tres
asientos.

### Publicado en esta segunda vuelta (13 fichas, 7.695 €)

Bolonia XL ×3 (4.708) · Haston-2 (909) · Leisa-1 (645) · sillas Córcega y Avalon (291) ·
mesa centro 90 (333) · funda de tumbona (330) · funda de sofá (228) · base de parasol (100) ·
funda de sillas (85) · silla Venus (66).

### Las 13 que quedan, y por qué ninguna es cuestión de créditos

| Motivo | Fichas | € |
|---|---|---|
| Una modelo sentada tapa el asiento | Dounvil-3, Albania-2, Acapulco-2, Manhatan-2, **Haston-1** | 4.244 |
| Única foto de espaldas | Diva-1 | 945 |
| Foto de catálogo rota (montaje con recortes) | Gulliver, Janeiro | 624 |
| **No se pueden contar las patas** | mesa Mundra | 585 |
| Foto equivocada en el catálogo | funda de parasol acrílico, losas de cemento | 255 |
| Identidad sin confirmar (¿exenta o adosada?) | Pérgola Venecia | 2.045 |

**Haston-1** es la quinta con modelo sentada. **Mundra** entra hoy en la lista por un motivo
nuevo: su foto oficial la rodean cuatro sillas y no hay manera de contar cuántas patas tiene
la mesa. El modelo dibujó tres. Podrían ser tres o cuatro — y por eso no se publica.

### La cuenta

**171 fichas ACTIVE · 48 publicadas hoy · 38.769 € de catálogo.** De 61 fichas con una sola
foto al empezar la jornada a **13**. Créditos: 707 → **339**, unos **7,5 por ficha**.

Gastar los 339 restantes exigiría inventar producto en las 13 que quedan. No se hace.

**Lo que sí desbloquearía trabajo:** pedirle al proveedor cinco fotos sin modelo (4.244 €),
una foto frontal del Diva-1 (945 €), fotos limpias de Gulliver y Janeiro (624 €), una de la
Mundra sin sillas (585 €), y confirmar si la pérgola de 300×300×250 es exenta o adosada
(2.045 €). Son **8.443 €** de catálogo a cambio de siete fotos.

---

## 2026-08-21 (A) · PRODUCCIÓN A FONDO — 23 fichas publicadas, 26.101 € de catálogo

Sergio: *«adelante producción a fondo»*. Punto de partida: la auditoría dejó **61 fichas ACTIVE con
UNA sola foto** (47.653 € de catálogo). Se atacaron por valor, empezando por las **24 con cotas
confirmadas por doble fuente** (CSV maestro Hevea **==** catálogo PDF), que es lo único que permite
dibujar una cota sin inventarla.

### Publicadas (23 fichas · 26.101 €)

| Familia | Fichas | € | Hábitat |
|---|---|---|---|
| Odin | 175×78 · 120×78 · 65×78 | 2.535 | C2 Segovia (antracita) · **C11 Lanzarote** (blancos) |
| Damasco | 194×75 · 135×75 | 2.654 | B2 cortijo sevillano |
| Acapulco | 185×70 · 64×70 | 1.739 | B12 Valencia · C6 Salamanca |
| Cloe | 162×69 · 70×69 | 2.364 | **C12 Altea** |
| Haston | 188×115 | 1.199 | **C13 carmen del Albaicín** |
| Diva bicolor | 200×76 · 140×76 | 3.050 | B6 Ibiza · B1 patio cordobés |
| Albania | 212×100 · 76×100 | 1.804 | B4 huerta de Murcia · A10 puerto asturiano |
| Leisa | 196×85 · 137×85 | 2.084 | **C14 Cuenca** |
| Dounvil | 150×85 · 70×85 | 1.494 | C3 La Rioja · A11 Costa da Morte |
| Manhatan | 187×70 · 66×70 | 1.479 | B13 Sevilla · C5 Pirineo |
| **Bellagio** | **set 3 pl.** · sillón 75×82 | **4.244** | B10 Cabo de Gata |
| Cupra | 130×90 | 1.455 | **C15 cigarral toledano** |

Cinco localizaciones nuevas al roster (C11–C15). Receta por ficha: packshot bone · ambiente ·
ASMR de **feature verificable** · medidas. Coste ≈ 12 créditos por ficha.

### Un SKU, una foto, un acabado

Odin, Diva, Albania, Acapulco y Dounvil **existen en dos acabados** y el CSV no lo declara: la única
fuente es la foto del SKU. Por eso Odin-3 sale antracita y Odin-1/-2 blancos, o Diva-3 blanco y
Diva-2 tórtola. No es incoherencia: es lo único verificable.

### Lo que NO se publicó, y por qué

**Cuando una persona sentada tapa el asiento, el modelo lo reconstruye como una pieza continua.**
Se detectó comparando el conteo de cojines contra la foto oficial:

| Ficha | € | Motivo |
|---|---|---|
| Acapulco-2 | 845 | asiento real de DOS cojines → salió de una pieza |
| Albania-2 | 950 | ídem |
| Dounvil-3 | 1.175 | persona sentada en su única foto |
| Manhatan-2 | 715 | ídem |
| Diva-1 | 945 | su única foto lo muestra **de espaldas** |
| Bolonia XL (×3) | 4.708 | **CSV y PDF se contradicen** en el ancho (215 vs 200) |

Un conteo mal es un mueble que no es el que se vende. Total en cuarentena: **9.338 €**.

### Herramienta nueva: `scripts/bbox_producto.py`

El detector de contorno del overlay **fallaba en silencio** con los packshots nuevos: devolvía un
bbox pegado al borde del cuadro, así que la cota de alto arrancaba del cielo y la de ancho se
pasaba de largo. Nadie lo ve si no se mira. Cuatro detectores se descartaron por el camino
(neutralidad, mediana de bordes, umbral global, solo oscuridad) y cada uno está anotado en el skill.
El que funciona combina dos hechos que sí se cumplen siempre — *el fondo es, en su vecindad, lo más
claro **y** lo más cálido* — y trata los dos ejes distinto:

- **ancho**: corte sobre el máximo de la columna → la sombra blanda lateral queda fuera
- **alto**: filas medidas solo dentro del ancho hallado, con umbral absoluto bajo → las **patas**
  (finas, blancas, casi del color del fondo) vuelven a contar

Regla añadida al skill: **un detector que no se ha mirado no ha detectado nada.** Se ejecuta con
`--hoja`, se mira la hoja, y solo entonces se pasa el bbox al overlay.

### Segunda mitad de la jornada: mesas, bancos y reposapiés (12 fichas más)

| Pieza | € | Hábitat |
|---|---|---|
| Mesa centro bicolor 135 | 835 | B6 Ibiza |
| Mesa Saipros-120 antracita | 450 | C2 Segovia |
| Mesa Universal-120 antracita | 442 | C5 Pirineo |
| Mesa HPL-120 antracita | 442 | C2 Segovia |
| Mesa Bellagio-4 (125) | 376 | B10 Cabo de Gata |
| Mesa Saipros-90 blanca | 339 | B12 Valencia |
| Mesa HPL-90 blanca | 333 | B13 Sevilla |
| Banco Sevilla | 382 | jardín de grava |
| Reposapiés bicolor | 509 | B6 Ibiza |
| Reposapiés Standard XL | 350 | A10 puerto asturiano |
| Reposapiés Standard | 327 | B2 cortijo sevillano |
| Reposapiés Cloe | 188 | C12 Altea |

**Ninguna de estas piezas la fotografía el proveedor sola**: salen dentro del set, con un
sofá detrás, vajilla encima o el sillón al lado. Se aislaron todas sin tocar su geometría,
y cada una va al hábitat de SU familia — quien compre el conjunto y luego la pieza suelta
ve el mismo mundo.

### Estado al cierre

**171 fichas ACTIVE · 35 publicadas hoy · 31.074 € de catálogo** que pasan de una foto a
galería. Quedan **26 fichas** con una sola imagen (16.579 €), y de esas la mitad están
bloqueadas por un motivo concreto, no por falta de créditos:

| Bloqueo | Fichas | € |
|---|---|---|
| Persona sentada tapando el asiento | Acapulco-2, Albania-2, Dounvil-3, Manhatan-2 | 3.685 |
| Única foto de espaldas | Diva-1 | 945 |
| Foto de catálogo rota (montaje con recortes) | Gulliver, Janeiro | 624 |
| **CSV y PDF se contradicen en el ancho** | Bolonia XL ×3 | 4.708 |
| Identidad sin confirmar (¿exenta o adosada?) | Pérgola Venecia | 2.045 |

**Créditos: 707 → 455.** Coste real de la jornada: ~252 créditos para 35 fichas ≈ **7 por
ficha**, menos de lo previsto porque las piezas pequeñas llevan 2 generaciones en vez de 3.

**Decisión pendiente de Sergio:** Bolonia XL — el CSV maestro dice 215/164/80 y el catálogo
PDF dice 200/141/78 para las mismas tres referencias. Son 4.708 € esperando a saber cuál de
las dos fuentes del proveedor manda.

---

## 2026-08-20 (H) · AUDITORÍA DE IDENTIDAD — 19 revisadas, 19 correctas, y el caso «albania» resuelto

Herramienta nueva: **`scripts/auditar_identidad.py`**. Para cada carpeta con galería, resuelve
handle → SKU → producto y foto oficial del catálogo, y compara el **color del producto** (no el del
fondo) entre la foto oficial y nuestro packshot. Marca sospechosas; el veredicto es visual.

**Resultado: 19 marcadas, 19 correctas.** Los desvíos altos venían del fondo — un render de lago
verde contra un estudio gris da ΔRGB 62 aunque el mueble sea idéntico. La métrica sirve para
priorizar la mirada, no para juzgar. *(La lección del 20-08 otra vez: un número señala, no decide.)*

### El caso «albania», resuelto

La galería en cuarentena era de un conjunto **verde salvia con patas en A**. El catálogo tiene la
familia ALBANIA completa, y su set de 3 plazas (`ALBANIA-8`, SKU 557-010730) vive en el handle
`set-jardin-3-plazas-sofisticado-...-**mesa-4**` (3.140 €). La galería estaba mapeada a
`...-**mesa-3**`, que es BELLAGIO-8. **Un dígito.**

La foto oficial del ALBANIA-8 coincide pieza por pieza con el packshot en cuarentena. Sale de
cuarentena, se corrige el handle y **se publica**. La ficha de medidas había que rehacerla: llevaba
las cotas de Bellagio. Las buenas son sofá **212 × 70 × 100** y sillón **76 × 70 × 100**.

Su ambiente exterior se retira: llevaba **aceitunas y almendras**. Se publica con cuatro imágenes.

**Queda una sola cuarentena:** la pérgola Venecia, pendiente de saber si la 300×300×250 es exenta o
adosada.

---

## 2026-08-20 (G) · FAMILIA YINA CERRADA — cinco piezas sueltas a 8 créditos cada una

Publicadas las **cinco fichas de piezas sueltas Yina**, todas partían de una sola imagen:

| Ficha | € | media |
|---|---|---|
| Sofá 3 plazas · 185×83 | 1.775 | 3 |
| Sofá 2 plazas · 143×83 | 1.399 | 3 |
| Sillón · 77×83 | 959 | 3 |
| Mesa de centro HPL 70 | 505 | 3 |
| Reposapiés · 73×46×40 | 388 | 3 |

**Receta corta para pieza suelta:** packshot · ambiente · medidas. Tres imágenes bien hechas valen
más que cinco forzadas, y para un reposapiés de 388 € la quinta toma no aporta nada.

### Coste

**10 generaciones + 10 upscales = ~40 créditos para cinco fichas: 8 por ficha.** Es el mejor número
de la jornada, y confirma la palanca de familia: el hábitat (**B5 porxada de marés menorquina**, ya
usado en los dos sets Yina), el prompt del material y las cotas del catálogo se reutilizaron enteros.
Se lanzaron en **dos lotes de cinco** con `generate_image_batch`, no de una en una.

### Lo que enseñó el Paso 0

Las **cinco fotos oficiales** de estas piezas muestran piezas que no entran: el sillón sale con
reposapiés, los sofás con mesa y reposapiés. Por eso cada packshot se generó con la pieza **sola**,
y la ficha de medidas lo dice en letra: *«Se vende solo el sillón»*.

**Nota de catálogo:** el pictograma llama a la mesa `YINA-70` y la tarifa `YINA-60`. La medida
(70 Ø × 45) coincide con el título de la ficha, así que el dato es bueno; la discrepancia está solo
en la referencia.

---

## 2026-08-20 (F) · RESCATE COMPLETADO — 9 fichas publicadas sin generar una sola imagen nueva

Cerrado el repaso de las **11 galerías generadas y sin publicar**. Nueve se han publicado; dos
quedan en cuarentena por identidad.

| Ficha | € | resultado |
|---|---|---|
| Yina 3 plazas | 4.195 | 5 imágenes |
| Diva bicolor 2 plazas | 3.965 | 4 |
| Yina 2 plazas | 3.819 | 5 |
| Bellagio 2 plazas | 3.015 | 5 |
| Acapulco 3 plazas | 2.765 | 4 |
| Odin 3 plazas | 2.645 | 5 |
| Dounvil 2 plazas | 2.405 | 4 |
| Acapulco 2 plazas | 2.349 | 4 |
| Balancín Sidney | 1.805 | 4 |
| «Albania» 3 plazas | 3.449 | **cuarentena — no es el mismo mueble** |
| Pérgola Venecia | 2.045 | **cuarentena — variante sin confirmar** |

**26.963 € de catálogo** que pasan de una sola foto a galería, **sin gastar un crédito**.

### Por qué se habían quedado fuera

En siete de las nueve, el problema era **solo la quinta imagen**: el consumible que la receta de
julio pedía y que quedó prohibido el 03-08 — naranjas y zumo, horchata, vino y uvas, sandía, botijo,
tinto de verano, tomate raf, vino con higos. Se retira y, donde hay **cotas verificadas del
catálogo**, se sustituye por la ficha de medidas. Donde no las hay (DIVA, ACAPULCO y DOUNVIL no
aparecen en el PDF), la ficha se publica con **cuatro imágenes** y la de medidas queda pendiente:
cuatro buenas valen más que cinco con una prohibida.

El **balancín Sidney** tenía además dos fallos ya documentados: los **grilletes cromados inventados**
(la foto real no los enseña) y una **hoja seca de morera** sobre el asiento, que es otoño en agosto.
Se publican tres imágenes y las medidas.

### Las dos cuarentenas

- **`_CUARENTENA_albania_identidad/`** — galería de un conjunto verde salvia con patas en A, mapeada
  a un handle cuyo SKU (BELLAGIO-8) corresponde a un conjunto gris antracita de patas rectas.
- **`_CUARENTENA_pergola_identidad/`** — el packshot es una pérgola **autoportante de cuatro patas**;
  la foto oficial del proveedor para ese SKU es la **4×3 adosada**. Sin saber si la 300×300×250 es
  exenta o adosada, no se publica: es exactamente la LEY 0.

---

## 2026-08-20 (E) · RESCATE DE GALERÍAS HECHAS — tres publicadas con cero créditos, una en cuarentena

De las **11 galerías generadas y sin publicar**, se abordan las cuatro de mayor ticket. El diagnóstico
es el mismo en todas: **solo la quinta imagen falla**, y falla por la misma razón — lleva el
consumible que la receta de julio pedía y que quedó prohibido el 03-08 (vino y higos, tinto de
verano, tomate raf, té helado). Las otras cuatro imágenes de cada galería están bien.

**La reparación no cuesta un crédito:** la quinta se sustituye por la **ficha de medidas**, que es
overlay determinista. Y las cotas salen del catálogo PDF, no de deducirlas.

| Ficha | € | resultado |
|---|---|---|
| Yina 3 plazas | 4.195 | publicada, 1 → 5 imágenes |
| Yina 2 plazas | 3.819 | publicada, 1 → 5 |
| Bellagio 2 plazas | 3.015 | publicada, 1 → 5 |
| «Albania» 3 plazas | 3.449 | **cuarentena: no es el mismo mueble** |

### La puerta de identidad ha cazado un fallo real

La carpeta `albania/` está mapeada al handle `set-jardin-3-plazas-sofisticado-...-mesa-3`, cuyo SKU
es **BELLAGIO-8**. Pero la galería muestra un conjunto **verde salvia con patas en A**, y la foto
oficial de ese SKU es un conjunto **gris antracita con cojines blancos y patas rectas**. No es el
mismo producto. La carpeta pasa a `_CUARENTENA_albania_identidad/` hasta saber de qué ficha es.

### Herramienta nueva

`scripts/cotas_catalogo_hevea.py` extrae del PDF las cotas de cada pieza y la fórmula de composición
de cada set — el dato que los CSV dan como «xx». Verificado con dos series: **YINA** (790×2 + 1.465
+ 415 = 3.460 ≈ 3.465 de tarifa) y **BELLAGIO** (655×2 + 1.230 + 310 = 2.850, exacto).

**Dato para el resto del catálogo:** las fotos oficiales de Yina llevan **dos reposapiés** que no
entran en la fórmula `2xA+C+D`. Los packshots generados no los llevan, así que la ficha ya es
honesta, pero conviene la nota de texto cuando se toquen las descripciones.

---

## 2026-08-20 (D) · FAMILIA BRANDON CERRADA — y 12 galerías que estaban hechas y sin publicar

**Las cinco fichas Brandon, completas y verificadas:**

| Ficha | € | media |
|---|---|---|
| Set 3 plazas | 5.249 | 6 |
| Set 2 plazas | 4.679 | 5 |
| Sofá 3 plazas | 2.349 | 5 |
| Sofá 2 plazas | 1.779 | 5 |
| Sillón | 1.189 | 5 |

Todas `ACTIVE · READY · ≥2000 px · 0 alt vacíos`. Las tres últimas partían de **una sola imagen**.

### El hallazgo: 12 galerías generadas y nunca publicadas

Al cruzar `images_generated/` contra la tienda aparecieron **12 carpetas con galería completa cuyo
handle sigue con 1 sola imagen**. Están pagadas y hechas. La del sofá 3 plazas Brandon explica por
qué se quedaron fuera: su ambiente interior llevaba **copa de vino y uvas** (prohibido desde el
03-08) y enseñaba **las mesas nido, que no entran** con el sofá suelto; su cuarta imagen era un
**macro de tejido** (prohibido por §15). No pasaban el QA de hoy.

**Se reparan, no se rehacen:** regenerar el interior costó 2 créditos y el macro se sustituyó por la
imagen de medidas. Total de la ficha: **4 créditos** frente a los ~40 de hacerla de cero.

### Coste real de cerrar la familia

| | créditos |
|---|---|
| Sofá 3 plazas (reparación) | 4 |
| Sofá 2 plazas (de cero, reutilizando hábitat y detalle) | 12 |
| Sillón (de cero, con un descarte por localización) | 14 |

**30 créditos para tres fichas** — 10 de media, frente a los 22–64 de una ficha aislada. Es la
palanca de familia funcionando: el hábitat (azotea + mirador madrileños), el prompt del jacquard y
el detalle de aluminio se reutilizan enteros.

**Descarte de la sesión:** el primer ambiente del sillón salió con tejados de zinc y chimeneas de
cerámica en hilera — **París, no Madrid**. Corregido pidiendo teja árabe y torre con chapitel.

### Limpieza

Fuera las carpetas `brandon/` y `brandon2p/`, sustituidas por las galerías publicadas hoy.
`images_generated`: **344 → 209 MB** en la jornada.

**Pendiente:** hay una ficha en DRAFT con el mismo SKU `557-010884` del set de 2 plazas, a 349,90 €.
Es un duplicado del catálogo, no una galería. Decisión de Sergio.

---

## 2026-08-20 (C) · PUNTO DE INFLEXIÓN — el auditor, la limpieza y el coste de terminar

**Brandon 7 publicado** (`set-jardin-aluminio-2-plazas-...`, 4.679 €): pasa de **1 imagen a 5**.
`ACTIVE · READY · 0 alt vacíos`. Localización nueva **C9 La Concha, San Sebastián**.
Y al **Brandon 8** se le ha añadido la imagen de medidas que le faltaba (pasa a 6), con las cotas
del catálogo que aparecieron al trabajar su ficha hermana: sofá 220×90×90, sillón 98×90×90,
mesas Ø80 y Ø60 × 40.

### La ley del auditor

Sergio: *"no puede ser que tengamos que volver atrás"*. La causa real: **lo publicado no dejaba
rastro de qué se le verificó**. Ahora:
- `scripts/auditar_galerias.py` recorre las **171 fichas activas** y aplica todos los criterios.
- `docs/santavila/_verificaciones.json` lo escribe el publicador solo, en cada publicación.
- **Regla:** un criterio que no está en el auditor no existe. Primero se programa y se pasa sobre
  todo el catálogo; después se sigue con la ficha en curso.

### Auditoría del catálogo

171 activas · 55 con galería completa · **79 con una sola imagen** (88.099 €) · 143 con alguna
imagen bajo 2000 px · 80 con algún alt vacío. Y **cuatro ceros**: sin imagen, duplicadas dentro de
la ficha, media no-READY y fotos compartidas entre fichas. Esa deuda ya estaba saldada.

### Limpieza

`images_generated` pasa de **344 MB a 222 MB**: 37 ficheros de trabajo y rechazados, 13 `.DS_Store`
y 8 PNG redundantes que ya tenían su JPG idéntico. No se ha tocado ninguna galería publicada ni la
carpeta `brand` (dos imágenes de marca, no basura).

### Coste de terminar

Medido: **22 créditos** una ficha de tela lisa (Bolonia), **64** una con jacquard (Brandon). Lo
manda el material. ~142 fichas pendientes × ~40 = **~5.700 créditos**, o **~3.900** trabajando por
familia en vez de por ticket. Saldo actual 921.

Todo el detalle en [`PUNTO_DE_INFLEXION_2026-08-20.md`](PUNTO_DE_INFLEXION_2026-08-20.md).

---

## 2026-08-20 (B) · BOLONIA XL-8 PUBLICADA — y una pieza que se vendía sin venderse

**Ficha:** `set-jardin-3-plazas-contemporaneo-...-mesa-2` · 4.709 € · Hevea 557-010483. **PUBLICADA y verificada:**
`ACTIVE · 5 media · READY · ≥2000 px · 0 alt vacíos`. Antes tenía **dos fotos que eran la misma imagen** duplicada
en PNG y JPG, una sin alt.

### El hallazgo del PASO 0

La foto del proveedor incluye un **reposapiés que no entra en el lote**. Lo confirma el catálogo Hevea 2026,
pág. 58, al pie de la foto: *"Set BOLONIA XL - 8 · Artic Lux · **(Sin reposapiés)**"*, con el `STANDARD XL - 5`
listado como pieza aparte (340 €). Y la aritmética cuadra al euro: `2XA+C+D` → 1.740 + 840×2 + 470 = **3.890 €**,
el PVP del set. Es la convención del catálogo: la misma nota aparece en el JAVA-8 y en el ARIZONA-18.

**Ninguna de las cinco imágenes lo enseña.** Decisión de Sergio: fuera de las fotos **y** cross-sell del
reposapiés desde la ficha.

### Las cotas del proveedor se contradicen

| | Catálogo PDF (ene) | Los 5 CSV (mar–may) |
|---|---|---|
| Sillón XL-1 | **78** × 84 × 104 | 80 × 84 × 104 |
| Sofá 2 pl. XL-2 | **141** × 84 × 104 | 164 × 84 × 104 |
| Sofá 3 pl. XL-3 | **200** × 84 × 104 | 215 × 84 × 104 |
| Mesa BOLONIA-4 | 125 × 65 × 42 | 125 × 65 × 42 ✓ |

Manda el catálogo: la **serie Bolonia Reclinable** de la misma página usa el mismo chasis **78/141/200**. Los CSV
arrastran un error copiado entre ellos. **Pendiente:** los títulos publicados de las piezas sueltas dicen 215 y 80 cm.

### Dos cosas que el modelo inventa (ya escritas en el SKILL)

1. **Si le pides recolocar, redibuja — y al redibujar, inventa.** Cinco descartes con un *respaldo de lamas* que
   el sillón no tiene. Swap de fondo puro y respeta la geometría.
2. **La cara que el proveedor no fotografió, se la inventa.** Ninguna foto enseña la trasera del sillón; todo
   encuadre que dejaba uno de espaldas volvía con lamas. El interior se resolvió con **solo el sofá y la mesa**.

### La galería

`01` packshot 4096 · `02` terraza de Cadaqués 4096 · `03` interior de casa de pescadores 3311×4096 ·
`04` brazo y patín 4096 · `05` medidas 2400 (overlay determinista). Color de la tapicería contra la referencia
(R−B −41,1): **−38,5 · −45,4 · −38,1 · −31,4**. El packshot se rehízo entero: el primero perdía 15 puntos de azul
contra el fondo cálido.

**Localización nueva: C8 Cadaqués (Cap de Creus)**, registrada. Coste: 22 créditos con los descartes.

**Pendiente:** enlazar el reposapiés desde la ficha y añadir el texto de composición. Toca la descripción, y
Sergio ha pedido dejar SEO/GEO para después.

---

## 2026-08-20 · VUELTA ATRÁS EN EL BRANDON — la métrica no aprueba una foto

**Qué pasó.** El 19-08 sustituí la galería del Brandon (la del 09-08, que estaba bien) por cinco imágenes
hechas con el *método A1*: el producto recortado de la foto del proveedor y **compuesto** sobre las escenas.
Perseguía una métrica —el color del jacquard medido punto a punto— y la conseguí: R−B entre −3,9 y −6,7 frente
a −4,7 del real. Sergio, al verlas: *"está fatal… es horrible… no tiene sentido ni coherencia"*. Tenía razón.
Habían dejado de ser fotografías: el mueble flotaba, sin sombra de contacto, con luz de estudio sobre escenas
de exterior, y en la 03 faltaba uno de los dos sillones.

**La causa, con nombre.** Convertí un criterio de rechazo en un criterio de aceptación. Un número puede tumbar
una imagen; ninguno puede aprobarla. Y sustituí en silencio unas fotos ya aprobadas por otras peores, sin
comparar y sin preguntar.

**Qué se recupera.** Las cuatro buenas del 09-08, con sus dos defectos reales corregidos:

| Defecto | Cómo se arregló |
|---|---|
| Dos bandas beige cruzando el packshot (un letterbox que pegué yo) | Prolongando el gradiente de la pared y estirando el suelo en perspectiva. Determinista, sin IA, sin tocar el mueble |
| Libro de 28 cm con letras inventadas sobre una mesa de 80 | **No** se borró: el libro tapaba el canto trasero de la mesa y quitarlo obligaba a repintarlo — eso es inventar mueble. La toma 05 pasa a ser un reencuadre cerrado de la 02, donde los libros ya están a escala |

**Lo que queda escrito para el resto del catálogo** (SKILL v5, `qa-checklist.md`, ROL):
- **Ley:** una métrica rechaza, nunca acepta.
- **Prohibido** componer el producto sobre la escena (método A1 retirado). Se genera anclado a la foto real.
- **Test de collage** (bloque J): sombra de contacto, sombra proyectada, oclusión ambiental, rebote de color,
  grano coherente, borde al 200 % — y la *prueba de los dos tapados*.
- **Las tres promesas** (bloque K, palabras de Sergio): **vida** (rastro reciente de alguien), **lujo** (nace de
  la luz y la sombra, no del precio del atrezzo), **deseo** (*¿me dan ganas de sentarme ahí?*). Se responden
  por escrito antes de presentar cada imagen.
- **Atrezzo medido** (bloque L): todo prop se mide en cm reales con una cota del mueble como regla. 0 texto en props.
- **Reparar sin regenerar:** reencuadrar → reparación local solo sobre fondo liso → regenerar como último
  recurso. Línea roja: si tapar el defecto obliga a repintar geometría del producto, no se repara.
- **Sustituir una imagen ya aprobada** exige comparación directa a tamaño real y el ok de Sergio.

**Estado: PUBLICADA y verificada** con el ok de Sergio. `ACTIVE · 5 media · todas READY · ≥2000 px · 0 alt
vacíos · pos 0 = packshot`. Los cinco media del A1 se borraron **después** de que los nuevos llegaran a READY;
sus IDs quedan en `images_generated/_backup_media_borrados.json`.

---

## 2026-08-09 · GALERÍA DEL BRANDON REHECHA — ahora sí es España, en agosto y con el jacquard

Regeneradas las tres imágenes que la auditoría tumbó (02, 03 y 05), aplicando las reglas nuevas. **Las 5 están
en 4K y sin publicar.**

| Antes (rechazado) | Ahora |
|---|---|
| Muro de piedra seca de cantos redondeados = *cornish hedge* irlandés | **Mampostería de caliza gris angular con mortero y esquinas de sillar** |
| Terraza flotando en un prado, sin casa | **La casona en cuadro**: fachada de piedra, alero de teja curva, galería blanca |
| Horizonte recto y vacío | **Los Picos de Europa al fondo**, robles y eucaliptos |
| Llueve: suelo mojado, charcos, hojas secas | **Suelo seco, cielo claro, hortensias en flor** — agosto |
| *Conservatory* inglés con techo de cristal | **Galería del norte**: ventanales verticales de carpintería blanca, **techo sólido con viga**, la fachada de piedra dentro |
| Jarra de terracota naranja en escena fría | Maceta de **gres gris** |
| Caldo y pan | **Libro y romero** |
| Tejido liso / nudoso | **Jacquard presente, verificado a igual escala cm/px** |

### El fallo que casi se cuela otra vez: el color
Con el primer intento de verano, el **gris viraba a beige** por la luz cálida — el fallo A7. Medido por
piezas (índice R−B, el real está en −4,6 / −7,0):

| | Sofá | Sillón dcho | Sillón izdo |
|---|---|---|---|
| 1er intento | −6,3 | +3,8 | **+13,6 ⚠️** |
| Corregido | −3,8 | −1,3 | +2,5 |

Veinte puntos de diferencia entre dos piezas de la **misma tela** en la misma foto. La causa fue mi propio
prompt: pedí *"warm dry air"*. Se arregló exigiendo **5400 K neutros y el mismo gris en las tres piezas**.
**Regla práctica:** al pedir luz de verano, decir siempre *"no golden or amber cast on the furniture"*.

**Estado:** 5 imágenes listas, ninguna publicada. Créditos renovados (1.046).
**Sigue pendiente** el trozo de auditoría que el límite de sesión dejó sin correr: coherencia de secuencia y
tells de IA sobre las 5 definitivas.

---

## 2026-08-19 (D) · ✅ PUBLICADA — Brandon 3 pl. (5.249 €), la ficha de mayor ticket

**En producción y verificada:** `ACTIVE · 5 media · todas READY · ≥2000 px · pos 0 = packshot · 0 alt vacíos`.
https://santavila.com/products/set-jardin-aluminio-3-plazas-contemporaneo-sofa-3-plazas-2-sillones-mesa

**Puerta de identidad (PASO 7.a) superada** antes de subir: foto real del handle destino junto al packshot,
afirmado por escrito que es el mismo mueble — sofá de 3 plazas con brazos de rulo, dos sillones idénticos,
dos mesas nido de distinto diámetro, marco de aluminio antracita en U y el tejido con jacquard.

### ⛔ El dry-run evitó publicar 30 ficheros en vez de 5
`publicar_galeria_producto.py` subía **todo lo que hubiera en la carpeta**: las 13 rechazadas, los cinco
comparadores de QA, las escenas vacías y el recorte del producto — 30 imágenes, casi todas **sin alt**.
Era el hallazgo que la auditoría había marcado y que aún no se había corregido.

**Corregido:** el script ahora sube **solo los ficheros del diccionario**, y se planta si falta alguno o si
alguno va sin alt. Dos guardas nuevas, las dos bloqueantes.

*Lección: el dry-run no es un trámite. Aquí valía por sí solo toda la sesión.*

### Estado final de la ficha
| # | Toma | px |
|---|---|---|
| 0 | Packshot, conjunto en U sobre bone | 4096² |
| 1 | Terraza de casona cántabra | 4096² |
| 2 | Galería acristalada del norte | 2160×2672 |
| 3 | Detalle del canto de las mesas | 4096² |
| 4 | Las mesas nido en la terraza | 2400² |

El producto de las cinco es el **mismo recorte de la foto del proveedor**. La foto antigua se borró solo
después de que las cinco llegaran a READY; su ID está en `_backup_media_borrados.json`.

**Créditos: ~1.020 restantes.** La galería entera con el método A1 costó ~12.

---

## 2026-08-19 (C) · ✅ LAS 5 IMÁGENES, CON PRODUCTO REAL

Método A1 aplicado a toda la galería. **El producto de las cinco es el mismo recorte de la foto del
proveedor**: su tejido, su color y su geometría son los reales por construcción, no por suerte del modelo.

| # | Toma | px | R−B tapicería |
|---|---|---|---|
| 01 | Packshot bone, conjunto en U | 4096² | **−6,7** |
| 02 | Terraza de casona cántabra | 4096² | **−4,8** |
| 03 | Galería acristalada de fachada | 2160×2672 | **−3,9** |
| 04 | Detalle del canto de las mesas | 4096² | −4,4 *(tableros)* |
| 05 | Las mesas nido en la terraza | 2400² | **−4,9** |

**Referencia real: −4,7.** Las cinco dentro de tolerancia, y tres de ellas a menos de un punto. Antes, las
generadas iban de +23,9 a −16,9.

### Lo que ha cambiado en el método
- **La escena se genera VACÍA y el producto se compone encima.** Sin un mueble que respetar, el modelo dibuja
  arquitectura española de verdad: la galería salió con ventanales verticales, carpintería blanca, **techo
  sólido con vigas** y zócalo de balaustres — una galería del norte, no un conservatory inglés.
- **La toma 5 no gasta generación:** es un reencuadre de la 02 sobre las mesas. Mismo hábitat garantizado y
  coherencia de secuencia por construcción.
- **La 04 es la única generada que sobrevive**, y sobrevive porque su sujeto son los tableros, no el tejido:
  su color da −4,4 contra −3,7 del tablero real.

### De la auditoría, resuelto
libro de 45 cm → **fuera** (ya no hay libro) · texto inventado en los libros → **fuera** · bandas del
packshot → **fuera** · conservatory inglés → **galería del norte** · muro irlandés → **mampostería con
sillar** · lluvia en agosto → **suelo seco y cielo claro** · jacquard → **el real**.

**Coste total del método A1: ~12 créditos** (3 upscales, 1 remove_background, 2 escenas). Los cinco intentos
de generar el tejido habían costado ~60 sin resultado.

**Sigue sin publicar**: falta el "ok" de Sergio y la puerta de identidad del PASO 7.a.

---

## 2026-08-19 (B) · ✅ MÉTODO A1 — el tejido deja de generarse y pasa a copiarse

Tras los cinco intentos fallidos de la mañana, Sergio da luz verde a probar el **método A1**, que estaba en el
`ROL_FOTOGRAFO_SENIOR.md` §7.1 desde junio y **nunca se había aplicado**. Funciona.

**La idea:** el producto no se genera, **se recorta de la foto del proveedor y se compone**. La fidelidad del
material deja de depender de que el modelo sepa dibujarlo.

### El hallazgo que lo hace viable
**El upscale PRESERVA el jacquard, y además lo afila.** La foto del proveedor pasa de 1536 px (3,4 px/cm) a
4096 px (9 px/cm) y el motivo se lee mejor que en el original. Sin esto el método no habría servido, porque la
foto de origen era demasiado pequeña para un packshot 4K.

### Los pasos (2 llamadas a la API, el resto procesado local)
1. `upscale_image` de la foto del proveedor → 4096×2737, jacquard intacto
2. `remove_background` → producto recortado con su tejido real
3. Limpieza sin IA: alpha estricto contra halos · descarte de componentes conectados pequeños (manchas de
   sombra) · **clonado** de zonas limpias sobre la copa y el cuenco de uvas del proveedor
4. **El sillón izquierdo tenía a la mujer sentada** → se espeja el **derecho**, que está limpio. Es la misma
   pieza: no se inventa nada
5. Composición sobre fondo bone con degradado procedural + sombras de contacto elípticas

### Resultado — packshot con producto 100% real
| | Generado (5 intentos) | **A1** |
|---|---|---|
| Jacquard | ausente / exagerado / trama | **el real, por construcción** |
| Color sofá (R−B) | +9,5 … −16,9 | **−6,8** (real −4,7) |
| Color sillones | +23,9 | **−7,8** |
| Bandas pegadas | salto 85 | **6,7** |
| Producto en el cuadro | — | **89% del ancho** |

Prueba lado a lado con normalización local en `_QA_A1_jacquard_copiado_vs_generado.jpg`: el copiado y el real
son el mismo tejido; el generado es otro. El recorte queda guardado como `_recorte_producto_real_4k.png` y
**sirve para las cuatro imágenes restantes**.

**Coste: ~4 créditos.** Frente a los ~60 quemados en los cinco intentos de generación.

### Lo que se pierde
La perspectiva es la de la foto del proveedor y no se puede cambiar. Con un conjunto de 3,5 m de ancho, en
formato cuadrado quedan 42% de aire arriba: es geometría, no un defecto. Grabado en el skill.

**Siguiente:** aplicar el mismo método a los ambientes — generar la escena **vacía** y componer el producto
encima con su sombra.

---

## 2026-08-19 · ⛔ EL JACQUARD NO SALE — 5 intentos y hay que parar

Verificación al 100% pedida por Sergio: 7 lentes sobre las 5 definitivas, 26 hallazgos revisados,
**5 confirmados**. Uno es bloqueante y obliga a parar.

### El tejido: la trama no es el motivo
El jacquard **no está** en 01, 02, 03 ni 05. Y lo importante es **por qué me equivoqué al aprobarlo**:
comparé a igual escala —bien— pero lo que vi e interpreté como jacquard era **la trama del tejido (los
hilos)**, no el motivo. En la foto del proveedor están las DOS cosas: la trama fina y, encima, los trazos
caligráficos irregulares. En las generadas solo está la trama.

**El test que lo separa** (ya en el skill): recortar el mismo nº de centímetros reales, llevarlos al mismo
tamaño **y aplicar normalización local** (restar un desenfoque gaussiano). Eso elimina iluminación y pliegues
y deja solo el motivo. Si tras normalizar solo aparece una retícula regular de hilos, **el jacquard no está**.
Comparador: `_QA_DEFINITIVO_jacquard.jpg`.

### Cinco intentos, tres resultados, ninguno bueno
| Intento | Resultado |
|---|---|
| v1 | jacquard borrado en los asientos |
| v2 | exagerado a estampado gráfico de trazos gruesos |
| v3 "muy sutil" | borrado |
| ambientes por swap | solo trama |
| packshot v2 | solo trama |

**El modelo no reproduce este jacquard tono sobre tono.** O lo borra, o lo grita, o lo sustituye por trama.

### Lo que SÍ se arregló en esta ronda
- **Packshot rehecho:** sin las bandas pegadas (salto de luminancia 85 → 5), **color corregido**
  (sofá R−B +9,5 → −6,2; sillón +23,9 → −0,6, contra −4,7 del real) y **composición en U** que llena el cuadro.
- **02 sin libro:** cuenco de gres vacío a escala en su lugar. Pero la regeneración **rompió el color del
  sillón izquierdo** (+19 a +29 de R−B por el rebote del muro de caliza): esa versión no se usa.

### Otros confirmados
- **Libro sobredimensionado** en 05 (~30-33 cm frente a 22-25) y en 03. El auditor exageró la magnitud
  (+56/+72%); la real es +25/+35%, pero se sale igual.
- **Texto inventado** en portada y lomo de los libros: garabatos que a 4096 px el cliente ve al hacer zoom.
- La **02 vende mejor que la 01** en la rejilla de colección.

### Decisión pendiente de Sergio — se para aquí
Aplica la LEY 0: *"Si no sé hacerlo, no lo hago."* Queda **una vía sin probar**, y está en el ROL §7.1 desde
el principio: el **método A1 de verdad** — generar la escena y **compositar encima el recorte del producto
real**. No genera el tejido: lo copia. Es la única forma de garantizar la trama píxel a píxel.

---

## 2026-08-16 · Brandon 3 pl. · galería rehecha, ficha corregida y verificación en curso

**Las tres imágenes rechazadas, regeneradas** con todo lo aprendido. La 02 ahora es una casona cántabra de
verdad: mampostería de caliza gris angular con mortero y esquinas de sillar, la esquina de la casa con su
galería blanca en cuadro, alero de teja, **sierra al fondo**, eucaliptos y hortensias en flor. Y **en agosto**:
suelo seco, cielo claro, cero charcos, cero hojas caídas.

**El jacquard, verificado con el método correcto** (px/cm calculados, mismos 28 cm reales, pieza más cercana):
está presente en el panel lateral y el brazo. La versión anterior era una rejilla ortogonal perfecta; esta
tiene el motivo irregular. Comparador en `_QA_02_jacquard_igual_escala.jpg`.

**Ficha corregida en producción** — las dos mesas, como se decidió:
- *"…sofá de 3 plazas, dos sillones y **dos mesas nido**"*
- *"…las dos mesas nido, de 80 y 60 cm, se separan o se recogen una bajo otra según haga falta"*
- *"Incluye: sofá de 3 plazas, dos sillones y **dos mesas nido (80 y 60 cm)**"*

⚠️ **El título sigue diciendo "+ mesa" en singular.** No lo he tocado: cambiar títulos afecta al SEO y al
trabajo GEO del compañero. Pendiente de decisión.

**Entrada de publicación preparada** en `publicar_galeria_producto.py` (`GALERIAS_BRANDON_3P`), con los cinco
alt en español. No se publica hasta el "ok" de Sergio y la puerta de identidad del PASO 7.a.

**Verificación al 100% en curso:** 7 lentes sobre las 5 definitivas, incluidas las dos que el límite de sesión
dejó sin correr (coherencia de secuencia y tells de IA), más color medido por pieza y textos alternativos.

---

## 2026-08-04 · AUDITORÍA INTEGRAL — el jacquard se volvió a perder y yo lo aprobé

Sergio, con razón: *"siempre encuentras fallos, siempre revisas y encuentras fallos... ¿no puedes hacer una
auditoría entera ahora que tienes la galería y el skill hechos?"*. Siete lentes independientes sobre las 5
imágenes y el skill, con un escéptico por hallazgo. **8 confirmados.** Dos son bloqueantes y me señalan a mí.

### ⛔ El fallo histórico nº1, repetido — y aprobado por mi QA
| Imagen | Tejido real | Lo generado |
|---|---|---|
| **02 exterior** | chenille con jacquard de trazos | **rejilla ortogonal lisa** tipo lino/tweed |
| **03 interior** | chenille con jacquard de trazos | **trama nudosa** tipo tweed — otro material |

**Por qué mi QA lo dejó pasar** (esto es lo importante): comparé los dos recortes *a tamaño de pantalla*, a
escalas distintas, y **recorté el sofá — la pieza más lejana y con menos píxeles por centímetro — en vez del
sillón de primer plano.** A tamaño completo el jacquard "parece que está" siempre.
El verificador lo demostró midiendo: la foto del proveedor tiene **menos** px/cm que la generada y en ella el
motivo se ve sin discusión. La excusa de la resolución no existía.

**Método correcto, ya grabado en el skill:** calcular px/cm con una cota conocida → recortar **los mismos
centímetros reales** en las dos → llevarlos al **mismo tamaño** → mirar la pieza **más cercana** a cámara.
Si a igual escala el motivo no aparece, **no está**. Comparador nuevo: `_QA_CORRECTO_jacquard_igual_escala.jpg`.

### El lugar no es España
- El muro de las tomas 2 y 5 es un **muro de piedra seca de cantos redondeados con líquenes naranjas**:
  tipología *cornish hedge* irlandesa/córnica. En el norte de España es **mampostería de caliza gris angular
  trabada con mortero**, con esquinas de sillar.
- **No hay ni un metro de arquitectura española en cuadro.** La terraza flota en un prado: sin casa, sin
  fachada, sin alero. Y el horizonte es recto y vacío — **la costa cantábrica siempre tiene sierra detrás**.

### Huecos del skill (los tres cerrados)
1. La derogación de la comida vivía en **un solo bloque**; los references seguían pidiendo copas y tazas.
2. Estación y veracidad del lugar estaban como comprobación **antes** de generar, y no había ni un ítem que
   las mirara **en la imagen ya hecha**. Añadidos como bloques **G** y **H** del QA.
3. El swap de fondo (única defensa mecánica contra la pérdida de trama) estaba en un blockquote mientras el
   runbook mandaba lo contrario. Ahora es el **paso 1.bis** numerado.

### Estado de la galería
**Se salvan 2 de 5:** `01_packshot` y `04_asmr_mesas_canto`. **Rehacer 02, 03 y 05.**
Restaurada `_foto_oficial_proveedor.png`, que había borrado con un `rm *.png` — la referencia del QA.

**La auditoría quedó incompleta:** el límite de sesión mató 24 agentes, entre ellos las lentes de
**coherencia de secuencia** y **tells de IA**, y el informe final. Faltan por pasar sobre 01 y 04.

---

## 2026-08-03 · PRIMERA GALERÍA CON EL SKILL v4 — Brandon 3 pl. (5.249 €, el de mayor ticket)

Estreno del pipeline v4 con el producto más caro del catálogo, que además es **el del jacquard**: el tejido
que se publicó liso en tres fichas. Galería lista en `images_generated/brandon3p_2026-08/`, **sin publicar,
esperando el ok de Sergio**.

| # | Toma | px |
|---|---|---|
| 1 | Packshot bone (recorte aprobado) | 4096² |
| 2 | Ambiente exterior · A3 Villa cántabra | 4096² |
| 3 | Ambiente interior · galería acristalada con lluvia | 2160×2672 |
| 4 | ASMR de feature · canto de las mesas nido | 4096² |
| 5 | ASMR de consumible · caldo + pan de nueces, con manos | 4096² |

Sin imagen de medidas: **el proveedor no da cotas de este SKU** (Paso 0 → `NO HAY`).

### Lo que el QA rechazó — 4 tomas que en julio se habrían publicado
1. **Packshot v1: jacquard BORRADO en los cojines de asiento.** Presente en respaldos, ausente en asientos.
2. **Packshot v2: jacquard EXAGERADO** a estampado gráfico de trazos gruesos. El modelo o lo borra o lo grita;
   acertó a la tercera con *"VERY SUBTLE, LOW-CONTRAST tone-on-tone"*.
3. **Detalle con TORNILLOS ALLEN inventados.** En la foto real, ampliada al máximo, se ven puntos oscuros en
   las esquinas del marco pero **no se puede determinar el tipo de fijación**. Era el fallo A8 otra vez.
4. **Canto del tablero con un RIBETE DORADO** que no existe: en el real el canto es del mismo gris.

### Dos hallazgos técnicos
- **⛔ Los ambientes generados desde la foto del proveedor PIERDEN el jacquard.** A la escala del ambiente el
  sofá ocupa menos cuadro y el modelo simplifica el tejido a liso. **Solución: swap de fondo desde el packshot
  ya aprobado** (flujo validado el 22-06). Así parte de un tejido correcto y lo conserva. Verificado en las
  tomas 2, 3 y 5. **Es la técnica por defecto para ambientes a partir de ahora.**
- El upscale a **4k falla en ratio 4:5**; a `2k` funciona (2160×2672, por encima del mínimo de 2000 px).

### Piezas del lote — resuelto con Sergio
La foto muestra **2 mesas nido**, la descripción dice *"y mesa"* en singular, y el SKU hermano 557-010884
(Brandon-7, 2 pl.) **sí** lista `LUNA-44 SET MESAS CENTRO 80 + 60` como segunda fila. Decisión: **son 2 mesas**
y hay que corregir el texto de la ficha.

**Coste real: 52 créditos** (216,5 → 164,5) para 5 imágenes válidas. Muy por encima de los ~34/galería de julio,
y el motivo es el QA: 3 rondas de packshot, 3 detalles rechazados y un upscale fallido. **El rigor cuesta
créditos; publicar una imagen falsa cuesta más.**
---

## 2026-08-03 · RRSS — MCP de Metricool CONECTADO (vía mcp-remote) + arranque del plan social

Se retoma el pendiente del 24-07 ("autenticar el MCP de Metricool") y **queda RESUELTO**, aunque no por el
camino previsto. Con esto arranca la fase de redes sociales: **Sergio ya creó los perfiles de Santavila
(Instagram, Facebook, Pinterest) y los cargó en Metricool.**

### El OAuth nativo NO funciona — y no es cosa nuestra
- El flujo previsto (`/mcp` → metricool → Authenticate contra `https://ai.metricool.com/mcp`) falla en la
  pantalla de Metricool con un error genérico ("Autentificación de la aplicación — ha ocurrido un error").
  Es un **error externo CONOCIDO, reconocido en la propia ayuda de Metricool**. Reintentar no sirve.
- La alternativa por clave API (cabecera `X-Mc-Auth`, la que documentan para n8n) **es solo del plan
  Advanced (de pago)** → descartada.

### Lo que SÍ funcionó (dejar de referencia para cualquier MCP con OAuth roto)
1. Lanzar el puente oficial en segundo plano: `npx -y mcp-remote https://ai.metricool.com/mcp`
   → **imprime la URL de autorización en la terminal** (además de abrir el navegador por defecto).
2. Pegar esa URL en el navegador **donde está la sesión de Metricool** (útil si el navegador por defecto
   no es el conectado). El callback va a `localhost` y lo captura el proceso; los tokens quedan cacheados
   en `~/.mcp-auth` y **se renuevan solos**.
3. Registrar el MCP apuntando al puente, no al HTTP directo:
   ```
   claude mcp add -s user metricool -- npx -y mcp-remote https://ai.metricool.com/mcp
   ```
   Estado verificado: `✔ Connected`. Scope *user* → vale para todos los proyectos de esa máquina.

**Trucos aprendidos por el camino:** `claude mcp login <name> --no-browser` imprime la URL del OAuth en vez
de abrir navegador; y si se abre el navegador equivocado, vale copiar la URL de su barra al navegador
correcto (mismo equipo → el callback `localhost` funciona igual).

**Ojo (igual que el MCP del 24-07):** esto vive en `~/.claude.json` + `~/.mcp-auth`, **no viaja por git**.
En otra máquina hay que repetir el proceso (pasos 1–3 de arriba).

### Plan RRSS propuesto (pendiente de ejecutar)
Objetivo: tráfico a santavila.com y primera venta asistida por social. Resumen de lo acordado:
- **Canales:** Instagram (marca + Reels), Pinterest (tráfico evergreen, prioritario para ticket 2-5 k€),
  Facebook (soporte del catálogo).
- **Tienda en Instagram:** vía canal *Facebook & Instagram* de Shopify → catálogo sincronizado + etiquetas
  de producto que llevan a la ficha (en España no hay checkout in-app: el tráfico acaba en nuestra web, mejor).
- **3 pilares de contenido, todo con material YA producido:** (1) "un mueble en su sitio" — las galerías
  renovadas por región (Menorca, Cádiz, Alpujarra…); (2) carruseles educativos del
  [`GEO-SOCIAL-CONTENT-PACK.md`](GEO-SOCIAL-CONTENT-PACK.md) (junio, sin estrenar) → tráfico a las guías;
  (3) Reels con los clips ASMR del `spot-leisa/` (el export 1080 está listo).
- **Cadencia:** IG 4 piezas/semana (2 Reels + 2 carruseles) · Pinterest 8-10 pines/semana · programación
  por lotes mensuales en Metricool.
- **Medición:** UTMs automáticas de Metricool + SmartLink en bio → sesiones/carritos/ventas en GA4.

### Siguiente paso recomendado
1. En sesión nueva de Claude: listar marcas vía MCP y **verificar que se ven los 3 perfiles** de Santavila.
2. Cerrar el bucle GEO: URLs reales de los perfiles al footer del tema + `sameAs` (pendiente de
   `GEO-BRAND-MENTIONS.md` desde junio).
3. Calendario del primer mes (16 piezas IG + ~30 pines con copys e imagen asignada) → aprobar → programar.
4. Sigue vivo: el tracker de Metricool del tema debería quedar bajo el consentimiento de cookies (UE) —
   más urgente ahora que vamos a meter tráfico social.

---

## 2026-08-01 (B) · 6 FICHAS SE VENDÍAN SIN NINGUNA FOTO — repuestas

Al ir a arrancar la galería del producto de mayor ticket apareció algo peor: **6 fichas ACTIVE estaban en
producción con CERO imágenes**, 17.578 € de ticket acumulado. Son galerías retiradas por los fallos de
fidelidad a las que **nunca se les repuso la foto del proveedor**. Ninguna auditoría previa lo detectó porque
todas miraban la *pos-0* — y estas no tenían pos-0 que mirar.

| € | Ficha | Repuesta con |
|---|---|---|
| 4.195 | Set Yina 3 pl. | foto oficial Hevea |
| 3.819 | Set Yina 2 pl. | foto oficial Hevea |
| 2.765 | Set Acapulco 3 pl. | **`images_optimized/` del repo** — la del proveedor no mostraba los 2 sillones |
| 2.405 | Set Dounvil 2 pl. | foto oficial Hevea |
| 2.349 | Set Acapulco 2 pl. | foto oficial Hevea ⚠️ *ver deuda abajo* |
| 2.045 | Pérgola 300×300×250 | foto oficial Hevea |

**Verificado: 171 ACTIVE · 0 sin imagen · 0 media en FAILED.** Coste: 0 créditos.

### ⛔ Hallazgo técnico nuevo — Shopify tiene un límite de ~20 MEGAPÍXELES
El primer intento **falló en silencio**: `productCreateMedia` respondió `201 OK` y las imágenes quedaron en
`status: FAILED` con `image: null`. Las fotos de Hevea vienen a **35–39 MP** (9190×4267) y Shopify no las
procesa. Es un límite **distinto** del de 20 MB que ya conocíamos por el balancín.
**Regla nueva:** redimensionar a ≤18 MP antes de subir **y comprobar el `status` de cada media después** — un
201 no significa que la imagen exista. Grabado en el PASO 7 del skill.

### Deuda anotada
- **Acapulco 2 pl.**: la única foto disponible del proveedor lleva una modelo con **camiseta de logo GUESS**
  visible (logo de tercero, prohibido por Ley 4). Se ha subido igual —una ficha sin foto es peor— pero debe
  sustituirse cuando se genere su galería.
- **83 fichas ACTIVE tienen algún `alt` vacío.** No bloquea, pero es deuda de accesibilidad y SEO.

---

## 2026-08-01 · AUDITORÍA ADVERSARIAL DEL SKILL v4 — 17 fallos, corregidos

El v4 se sometió a una auditoría de 6 lentes independientes (contra el ROL, contra las auditorías de fallos,
contra las decisiones del JOURNAL, contra el código real, contra la propagación en el repo y contra los datos),
con un escéptico por hallazgo intentando refutarlo. **17 sobrevivieron.** Todos corregidos. Los que importan:

**⛔ Foto oficial COMPARTIDA — el agujero que quedaba.** De los 132 handles de Balliu con foto,
**105 comparten imagen con otra ficha**: hay una sola foto para 10 mesas HPL de medidas distintas. La ficha
`Mesa exterior HPL 70×70` (SKU **SOFIA**) trae como referencia `Balliu_MesaCentral-**Etna**_blanco.jpg`.
Se podía generar una galería impecablemente fiel **a la mesa equivocada** — el fallo A0 del Bellagio, en origen.
`fuente_verdad_producto.py` ahora avisa (`⚠️ esa foto la comparten N fichas`) y el skill exige confirmarlo con
Sergio antes de gastar un crédito. **Cobertura real: 135 fichas con foto propia, no 167.**

**⛔ Faltaba la puerta de IDENTIDAD antes de publicar.** La v3 la tenía como "PASO 0.bis" y la v4 la había
perdido. Restaurada como PASO 7.a bloqueante: reejecutar el Paso 0 sobre el handle **destino** y afirmar por
escrito "es el mismo mueble".

**⛔ Yo había escrito el orden de publicación al revés.** El skill decía "borrar primero, reponer después";
`publicar_galeria_producto.py` hace lo correcto (subir → READY → reordenar → borrar, y si algo no llega a READY
no borra nada). Seguir el skill al pie de la letra dejaba fichas sin imagen. Corregido.

**⚠️ El upscale iba después del "ok" de Sergio** → el QA anatómico de manos a 4K no se hacía nunca (a 1k una
mano son ~40 px). Reordenado: 1k → QA → upscale → **re-QA de manos sobre el 4k** → validación.

**⚠️ La cota se dibujaba sobre el packshot en 3/4**, donde el ancho proyectado no son los centímetros reales.
Ahora va sobre una vista frontal casi ortográfica generada aparte.

También: el ejemplo de prompt de ambiente pedía **vapor en escenas sin personas** (tell de IA bloqueante);
`FLUJO_IMAGEN_PRODUCTO.md` seguía sin marca prescribiendo la receta vieja; y las cifras del skill salían de un
snapshot del 18-06 presentado como "hoy" — `--cobertura` ahora avisa de su antigüedad.

### Hallazgo en producción — pendiente de decisión de Sergio
Revisadas las galerías vivas de las 3 fichas **sin foto oficial**:
- **Parasol Roma · `04_asmr_lona.jpg`** → ⛔ **es un macro de trama**: el 80% del cuadro es la lona a contraluz
  con la trama fabricada por el modelo, y no hay foto del proveedor contra la que auditarla. **Propuesta: retirar.**
- **Balinesa 198 · `04_asmr_tejido.jpg`** → ✅ falsa alarma: es un detalle de esquina (poste, remate, tope de
  aluminio). Lo que está mal es el **alt**, que dice "la trama del tejido". Corregir el texto, no la imagen.
- Balinesa 160 → sus dos detalles son features correctas.

---

## 2026-07-31 · BARRIDO DE CONOCIMIENTO + el Paso 0 pasa del 61% al 95% de cobertura

Sergio pregunta si he tomado **todo** el conocimiento del proyecto (`.md`, `.json`, `Santavila.xlsx`) o si me
quedan dudas. Barrido completo: `ROL_FOTOGRAFO_SENIOR.md` (1.362 líneas, **nunca leído entero hasta hoy**),
`JOURNAL.md`, las 13 hojas del Excel, los JSON de estado/auditoría y las 5 carpetas `images_*`.

**Agujero encontrado y tapado — el Paso 0 no cubría Balliu.** `fuente_verdad_producto.py` leía la foto oficial
solo de los CSV de Hevea, así que **58 de 176 fichas ACTIVE salían sin referencia de QA** — y la referencia es
justo lo que evita repetir el fallo del tablero. El dato ya existía en el repo desde junio:
`balliu_smart_mapping.json` (137 handles con `primary_image` + galería + variante).

| | antes | ahora |
|---|---|---|
| ACTIVE con foto oficial | 108 / 176 (61%) | **167 / 176 (95%)** |
| Fuentes del Paso 0 | 4 | 6 (+ smart_mapping, + galería del proveedor) |

Además: la hoja consolidada del Excel es **`20260508 -Todos`** (284 filas, Hevea+Balliu, cabecera en la fila 2);
las hojas `Hevea`/`Balliu` son el respaldo. El Excel **no tiene ninguna columna de imagen** — lo que se llamaba
"imagen value/lifestyle/optimizer" son las carpetas `images_optimized/`, `images_lifestyle/` y `images_cutout/`.
Nuevo flag `--cobertura` para listar en cualquier momento qué fichas se pueden trabajar y cuáles no.

**Las 9 fichas ACTIVE que siguen SIN foto oficial** (no se genera nada para ellas hasta tener el dato):
set jardín contemporáneo 2 pl. · mesa de centro 120 cm · **cama balinesa 160** · **cama balinesa 198** ·
**parasol Roma 300** · parasol Ágora 200×200 · tumbona Carmen T · tumbona Lola T · mesa Capri Doble.
Las tres en negrita **ya tienen galería generada** — coinciden con el bloque B ("no verificables") de la
[`AUDITORIA_FIDELIDAD_2026-07-29.md`](AUDITORIA_FIDELIDAD_2026-07-29.md): se generaron sin referencia contra la
que auditar. **103 fichas siguen sin cotas reales** → esas no llevan toma de medidas.

**Contradicciones detectadas entre el ROL y el SKILL v3** (pendientes de decisión de Sergio, ninguna resuelta
por mi cuenta): nº de tomas de la receta · personas sí/no · macro de tejido prohibido vs. moderado ·
toma de medidas dentro o fuera de la galería. Detalle en la conversación del 31-07.

**Generación sigue PARADA.** Créditos Higgsfield ~200, intactos.

---

## 2026-07-29 (E) · ⛔ INCIDENTE DE FIDELIDAD: la mesa que dejó de ser HPL

**Sergio detectó una imagen publicada que cambiaba el material del producto.** En el ASMR de la sandía del
Acapulco 2 pl., la mesa de centro —**HPL gris liso de canto fino**— aparecía como **piedra caliza rugosa y
beige**. Es una violación directa de la ley suprema de fidelidad y **la aprobé yo**.

**Acciones inmediatas:** imagen retirada de producción · regenerada con el material declarado y negado
explícitamente (*"FLAT SMOOTH LIGHT-GREY HPL — not stone, not travertine, not concrete, not wood"*) ·
verificada contra el packshot · repuesta en la posición 5.

### Auditoría de las 25 galerías publicadas
Se descargó la **foto original del proveedor** de cada ficha (`shopify_products.csv` → `hevea.es`) y se
comparó **tablero por tablero a resolución nativa** contra las imágenes publicadas:

| Resultado | Nº | Fichas |
|---|---|---|
| ✗ Fallo confirmado | **1** | Acapulco 2 pl. (corregido) |
| ✓ Verificadas correctas | 20 | resto de la producción |
| ⚠️ No concluyente | 1 | Albania 3 pl. — el export de imágenes apunta a otra foto |
| ⚠️ Sin original localizable | 3 | balinesa 198, balinesa 160, parasol Roma |

**Falsa alarma que conviene registrar:** estuve a punto de dar por malas las mesas de lamas de Albania 2 pl.,
Dounvil 2 y 3 pl., Manhattan 2 y 3 pl. y Odin. Ampliadas a resolución nativa, **esas mesas SON de lamas en el
producto real**. A tamaño tira no se distingue una lama de una veta: el zoom no es opcional, en ninguna de las
dos direcciones.

### Causa raíz y regla nueva en el skill
El QA verificaba **el mueble** (plazas, chasis, tejido, color) y leía el tablero de la mesa como **atrezzo**.
En el ASMR del consumible la mesa ocupa ~70 % del encuadre: es el sitio con más superficie de producto de toda
la galería y el que menos se miraba. Añadido al skill como puerta bloqueante —
**«La SUPERFICIE que sostiene el atrezzo ES PRODUCTO»**: recortar el tablero real a resolución nativa,
verificar material + acabado + canto por separado, y **nombrar el material en el prompt negando el que el
modelo tiende a inventar**. Es la §15 (línea roja de texturas) extendida de los tejidos a las superficies
horizontales.

---

## 2026-07-29 (D) · Acapulco 2 pl. y balancín Sidney (25 fichas renovadas)

| Ficha | € | Hábitat (exterior → interior) | ASMR |
|---|---|---|---|
| Set Acapulco 2 pl. (antracita) | 2.349 | Azotea de Salamanca con las torres de la catedral al atardecer → soportal de arcos de piedra dorada | Perfil de aluminio antracita + **sandía cortada** y vaso de agua |
| Balancín Sidney 148×194 | 1.805 | Terraza de piedra de la Alpujarra granadina, morera y Sierra Nevada → porche encalado con vigas | Herraje de suspensión (grilletes) + trama del tejido con hoja de morera |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos**.

**Tipología nueva — BALANCÍN.** No tiene consumible natural (nadie deja un vaso en un asiento que se mueve), así que los dos ASMR son **estructurales**: el punto de suspensión —los grilletes cromados colgando del travesaño blanco, que es lo que un cliente quiere ver para juzgar la calidad— y la trama del tejido con una hoja caída. Es la misma lógica que el parasol: cuando la pieza no invita a la mesa, el ASMR va al mecanismo y al textil.

**Reincidencia del fondo heredado.** El ASMR textil salió con un palmito arrastrado de la foto original del proveedor — el mismo fallo exacto que en Diva 2 pl. Se regeneró nombrando el fondo deseado *y* prohibiendo explícitamente lo que arrastra (*"whitewashed lime wall and dry-stone wall — NO palm trees, no tropical plants, no concrete"*). **Conclusión operativa: en los ASMR de una foto de proveedor con vegetación tropical, la prohibición explícita no es opcional, va desde el primer intento.**

La cota del balancín (148×194) es ambigua igual que los casos anteriores, así que **no se dibujó**: la quinta imagen es ASMR.

---

## 2026-07-29 (C) · Sofá 220×69 y parasol Roma (23 fichas renovadas)

| Ficha | € | Hábitat | ASMR |
|---|---|---|---|
| Sofá terraza 3 pl. 220×69 | 1.919 | Terraza encalada de la Axarquía con buganvilla → sala con ventana de madera al mar | Cuerda gris enrollada en el tubo blanco |
| Parasol lateral Roma 300×300 | 1.899 | Terraza entre pinos, Costa Daurada → **bajo el parasol** | Lona a contraluz + manivela y herraje |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos**.

**Receta nueva para PARASOL (tipología distinta).** Un parasol no se fotografía como un sofá: no tiene "interior" ni consumible. La receta que funcionó es **packshot bone → ambiente dando sombra sobre una mesa → vista DESDE DEBAJO (varillas radiando, lona antracita, terraza soleada más allá) → ASMR de la lona a contraluz → ASMR del mecanismo (manivela y herraje)**. La toma desde debajo es la que explica el producto: enseña el vuelo, la estructura y la sombra que crea. Reutilizable para el resto de parasoles y pérgolas del catálogo.

### ⚠️ Hallazgo: el "69" del sofá 220×69 no es el alto
Se generó la elevación frontal para acotar. Midiendo la proporción, con 220 cm de ancho el alto saldría **~91 cm**, no 69 — lo que apunta a que **69 es el FONDO**. El skill prohíbe deducir de la foto qué medida es cuál, así que **no se dibujó la cota** y la quinta imagen es la **vista frontal limpia**. Pendiente de confirmar con Sergio para poder acotar.

---

## 2026-07-29 (B) · Balinesa 160 y Manhattan 2 pl. (21 fichas renovadas)

| Ficha | € | Hábitat (exterior → interior) | ASMR |
|---|---|---|---|
| Cama balinesa Aura 160 cm | 1.999 | Piscina en la dehesa extremeña → porche encalado con vigas | Toalla de lino y sombra moteada de encina |
| Set Manhattan 2 pl. | 1.995 | Terraza de pizarra, Pirineo aragonés → galería acristalada de piedra | Melocotón partido + agua fría |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos**.

### ⚠️ Hallazgo: la cota "Alto 32 cm" de la balinesa 160 no cuadra
La ficha da `Largo 190 · Ancho 160 · Alto 32 cm`, así que iba a llevar Toma 5. Se generó una **elevación lateral pura** (cámara a la altura del colchón, 200 mm, sin ver la cara superior) y al medir el contorno la proporción sale **ancho/alto ≈ 2,5**, cuando con 160×32 debería ser **5,0**: el producto se ve el doble de alto de lo que dice la ficha. O el dato de 32 cm se refiere sólo a la altura del asiento sin colchón, o está mal transcrito. **No se dibujó la cota** — regla del skill: si la cota mentiría, no se pone. En su lugar, la quinta imagen es esa **elevación lateral limpia**, que informa del perfil real (grosor de colchón + base) sin afirmar un número. Pendiente de verificar el dato con el proveedor.

---

## 2026-07-29 (A) · Dounvil 2 pl. publicada (19 fichas) + 2 hallazgos de catálogo

**Set Dounvil 2 pl. (2.405 €)** — variante **blanca con cojines arena** de la familia (la 3 pl. es antracita). Hábitat: **terraza de piedra sobre los viñedos de La Rioja** con la Sierra de Cantabria → **sala abovedada de arenisca** con el arco abierto al viñedo. ASMR: **copa de tinto joven + racimo de uvas** con el polvillo intacto. Las cinco tomas salieron aprobadas a la primera. Verificado: ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos.

### ⚠️ Hallazgo: ficha con foto que no corresponde al producto
**`sofa-terraza-3-plazas-estilo-contemporaneo-215104-cm`** (2.109 €) se titula y describe como **sofá de 3 plazas**, pero la foto del proveedor (`bolonia_20xl_20_2.jpg`) muestra claramente un **sofá de 2 plazas** (2 cojines de asiento, 2 de respaldo). **No se ha generado galería**: inventar la tercera plaza rompe la ley de fidelidad, y publicar un 2 plazas en una ficha que vende 3 induciría a error al comprador. Hace falta contrastar con el catálogo del proveedor y corregir la ficha o la foto. Es el mismo tipo de fallo que recoge el QA del rol ("confusiones de SKU auditadas").

### Medidas disponibles para la próxima balinesa
**`balliu-cama-balinesa-...-160-cm`** (1.999 €) trae cotas en ficha: **Largo 190 · Ancho 160 · Alto 32 cm** → lleva Toma 5. Ojo: es una tumbona doble baja **sin dosel** (distinta de la Alma de 198 cm); la cota debe hacerse con los respaldos **planos** para que el Alto de 32 cm sea real.

---

## 2026-07-28 (noche) · TANDA D — 2 galerías más (18 fichas ya renovadas)

| Ficha | € | Hábitat (exterior → interior) | ASMR de consumible |
|---|---|---|---|
| Set Odin 3 pl. | 2.645 | Terraza de sillar, Segovia → soportal de arcos de granito | **Botijo de barro sudando** + vaso de agua |
| Set Manhattan urbano 3 pl. | 2.405 | Azotea sevillana con la Giralda → sala con celosía de ladrillo | **Gazpacho helado** + picatostes |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos**.

**Subida de nivel del ASMR (petición del dueño):** se buscaron huellas físicas españolas aún sin usar y que se *sienten*: el **botijo de barro poroso sudando** con su cerco húmedo en la mesa (sed, frescor de meseta) y el **gazpacho helado** con la condensación resbalando por las lamas blancas (frescor andaluz, y el rojo como único acento de color). Ambas escenas salieron aprobadas a la primera. La toma de interior de Manhattan —la celosía de ladrillo dibujando la luz sobre el suelo— funciona además como ASMR visual.

---

## 2026-07-28 (noche) · TANDA C — 2 galerías más (16 fichas ya renovadas)

| Ficha | € | Hábitat (exterior → interior) | Consumible |
|---|---|---|---|
| Set Dounvil 3 pl. | 2.779 | Costa da Morte, Galicia → galería acristalada gallega | Albariño + berberechos |
| Set Acapulco 3 pl. | 2.765 | Terraza valenciana con esparto → porche encalado | Horchata + fartons |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · 0 alt vacíos**.

**QA:** el packshot de Dounvil convirtió el **aspa en X** del lateral de los sillones en un travesaño horizontal — detectado recortando la foto real. Regenerado obligando a girar los sillones a 3/4 para que la X quede visible. En Acapulco, una candidata de interior metía un **tercer sillón**; se descartó. La mesa de Acapulco tiene **tablero de cristal**, que se nombró explícitamente en todos los prompts para que no se convirtiera en lamas.

---

## 2026-07-28 (tarde) · TANDA B — 2 galerías más publicadas (14 fichas ya renovadas)

| Ficha | € | Hábitat (exterior → interior) | Consumible |
|---|---|---|---|
| Set Diva bicolor 2 pl. | 3.965 | Patio cordobés contemporáneo → zaguán abovedado de barro | Naranjas partidas |
| Set Albania 2 pl. | 2.815 | Terraza sobre el puerto pesquero, Asturias → porche de columnas de piedra | Sidra escanciada |

Verificado: **ACTIVE · 5 media · READY · ≥3311 px · pos 0 = packshot · 0 alt vacíos**.

**Incidencia del proveedor (resuelta):** a media tarde la cola de Higgsfield dejó de drenar durante ~45 minutos — ~28 imágenes en `queued`/`waiting`, y un job nuevo de prueba también se quedó parado (confirmando que era el servicio, no los jobs). **Los créditos se descuentan al encolar**, así que no se relanzó nada: al recuperarse, todo se recogió con `job_status` sin regenerar ni pagar de nuevo. Lección: ante una cola parada, **no reencolar** — esperar y recoger.

### Hallazgo: duplicado de catálogo (decisión de Sergio)
`set-jardin-3-plazas-sofisticado-...-mesa-3` y `...-mesa-4` comparten **la misma foto de proveedor** (`1739535555_ALBANIA-10.jpg`), el mismo título y una **descripción idéntica** ("Incluye: sofá de 3 plazas, dos sillones y mesa"), pero tienen **precios distintos: 3.449 € el `-3` y 3.140 € el `-4`** (309 € de diferencia). O son dos referencias reales que se distinguen por la mesa incluida —y entonces la ficha no lo explica— o es un duplicado con precios descuadrados. Hay que contrastarlo con el catálogo del proveedor. El `-3` ya se renovó el 26-07; **no se ha generado galería para el `-4`** para no clonar imágenes en dos fichas que competirían entre sí en Google.

### Correcciones de QA de esta tanda B
- **Diva 2 pl.:** el detalle de lamas salía en tono tórtola claro por la luz rasante cuando el real es **antracita casi negro** (verificado recortando la foto del proveedor). Regenerado con luz difusa. El primer intento de interior perdía un sillón; el segundo oscurecía el chasis a contraluz — regenerado exigiendo las tres piezas visibles y sin contraluz. Las dos ASMR heredaban **palmeras/monstera** del fondo original: regeneradas con muro encalado.
- **Albania 2 pl.:** el exterior en terraza de granito con hortensias y mar salía **casi idéntico a la villa cántabra del Brandon 3 pl.** (mismo carril atlántico). Aunque el registro solo obliga a sustituir con ≥2 coincidencias, se cambió a **terraza sobre un puerto pesquero asturiano** — inconfundible y sin riesgo de que el catálogo lea "la misma casa dos veces".

---

## 2026-07-28 · TANDA DE IMAGEN — 6 galerías más (30 imágenes 4K), 12 fichas ya renovadas

Segunda tanda en serie con el skill `santavila-imagen-producto`, siguiendo por ticket descendente la cola de productos con 1 sola foto. **Publicadas y verificadas en Shopify**: las 6 fichas sustituyen la foto única del proveedor.

| Ficha | € | Hábitat (exterior → interior) | Consumible |
|---|---|---|---|
| Set Brandon 2 pl. | 4.679 | Loft junto a la ría, Bilbao → loft con ventanal de acero | Cerveza fría |
| Set Diva bicolor 3 pl. | 4.405 | Casa payesa moderna, Ibiza → salón con techo de sabina | Granada partida |
| Set Yina 2 pl. (cuerda azul) | 3.819 | Azotea de casa-torre, Cádiz → salón de baldosa hidráulica | Tinto de verano |
| Set Damasco 2 pl. | 3.095 | Cortijo contemporáneo, campiña sevillana → galería de arcos | Queso, pan y aceite |
| Set Bellagio 2 pl. | 3.015 | Casa cúbica, Cabo de Gata → sala con hornacinas | Tomate raf y aceite |
| Cama balinesa Alma 198 cm | 2.815 | Piscina entre pinos, Mallorca → porche abovedado | Toalla + sombrero |

Verificado ficha a ficha: **ACTIVE · 5 media · todas READY · ≥3311 px · pos 0 = packshot · 0 alt vacíos**.

**La cama balinesa lleva Toma 5 de medidas** — es la primera ficha de esta tanda con cota verificada: la descripción da `Largo 205 · Ancho 198 · Alto 200 cm`. Overlay determinista sobre una vista **frontal** generada aparte (regla 4 del skill), con el bbox medido y comprobado a ojo antes de dibujar (regla 5).

### Lo que costó QA (y por qué merece la pena)
- **Diva:** el modelo convirtió el panel de lamas de **aluminio antracita en madera veteada** y puso tablero de lamas en una mesa que lo tiene **blanco liso**. Se detectó recortando la foto real del proveedor a alta resolución antes de aprobar. 3 tomas regeneradas.
- **Brandon:** el interior al atardecer teñía el **tapizado gris hacia beige**. En una ficha de producto el color manda: regenerado con luz neutra 5400 K.
- **Diva (interior):** una candidata inventó **cojines a rayas**; la otra amputaba los dos sillones. Regenerado con "PLAIN cushions, nothing cropped".
- **Piezas fantasma:** Diva, Yina y Bellagio traían **reposapiés/taburetes que no entran en la composición** de la ficha, y cuatro fichas traían personas. Quitar es seguro; inventar, nunca.

### Lección nueva incorporada al skill: packshot de SET
Se intentó eliminar el fondo sobrante sobre los respaldos pidiendo encuadre cerrado en 4 fichas. Resultado: el modelo **corta los dos sillones laterales** (y en un caso mete un tercer sillón parcial). En un packshot de conjunto el cliente tiene que **contar las piezas**, así que la prioridad es *todas las piezas completas* por encima de *llenar el cuadro*. Los 4 re-encuadres se descartaron y se documentó la regla para no repetir el gasto.

**Coste:** 204 créditos para las 6 galerías (incluye regeneraciones de QA y los 5 packshots descartados) → **~34 créditos/galería**. Saldo al cierre: **~755**.

---

## 2026-07-26 · TANDA DE IMAGEN — 6 galerías nuevas (29 imágenes 4K) con ambiente EXTERIOR + INTERIOR

Producción en serie con el skill `santavila-imagen-producto`, atacando la cola de **91 productos ACTIVE con 1 sola foto**, por orden de ticket. **PUBLICADAS en Shopify** (OK de Sergio en la misma sesión): las 6 fichas reemplazan la foto única del proveedor.

**Novedad de receta (petición del dueño):** cada galería lleva **dos ambientes del MISMO hábitat** — uno **exterior** y uno **interior** (galería acristalada, porche cubierto, salón que se abre al jardín). Resuelve dos objeciones de golpe: "cómo se ve en mi terraza" y "cómo se ve en mi porche/galería", y refuerza la coherencia de secuencia (misma casa, distinto momento).

**Galerías (5 tomas cada una: packshot bone → ambiente exterior → ambiente interior 4:5 → 2 ASMR):**
| Producto | € | Hábitat (exterior + interior) | Consumible |
|---|---|---|---|
| Set jardín aluminio 3 pl. "Brandon" | 5.249 | Villa cántabra: terraza de granito + **galería acristalada con lluvia** | café + galletas |
| Set jardín 3 pl. "Yina" (cuerda) | 4.195 | Menorca: porxada de marés + sala payesa con cortina de lino | higos + vino blanco |
| Set jardín 3 pl. "Albania" (salvia) | 3.140 | Huerta de Levante: pérgola de cañizo + porche encalado | aceitunas/almendras · té helado |
| Set rinconera HPL | 2.899 | Villa Costa Blanca: tarima + porche de microcemento | limonada + sandía |
| Sofá terraza 3 pl. 220×90 | 2.349 | Madrid noble: azotea de Chamberí + galería de la finca | vermut + almendras |
| Pérgola aluminio 300×300×250 | 2.045 | Jardín de Pozuelo + **bajo la pérgola** (su sombra) | — |

La pérgola es la única con **Toma 5 de medidas** (cotas verificadas del título). Se generó **una vista frontal casi ortográfica aparte** para acotarla: en 3/4 el ancho proyectado NO son los 300 cm reales y la cota mentiría. Cotas `Ancho · 300 cm` / `Alto · 250 cm` por overlay determinista.

**Fidelidad — fallos cazados y corregidos en QA (los tres son de Ley 1):**
- **Mesa redonda convertida en rectangular** en el primer ambiente de Brandon → se regeneró nombrando la geometría (*"ROUND nesting tables, round never rectangular"*). Lección: **nombrar la FORMA de cada pieza en el prompt**, no solo el material.
- **Cortinas laterales inventadas** en las dos candidatas de "bajo la pérgola" (el producto no las tiene) → regenerado con negativo explícito.
- **Tercer sillón inventado** en un interior de Yina (el set lleva 2) → se usó la candidata hermana. El `count:2` pagó por sí solo.
- **Extras del proveedor eliminados**: los reposapiés y las personas de las fotos originales se quitan (las fichas incluyen *sofá + 2 sillones + mesa*, nada más). Quitar es seguro; inventar, nunca.
- **Coherencia de secuencia:** un ASMR de Albania salió con playa de fondo (venía de la foto original de Cádiz) → regenerado con el hábitat correcto.

**Escala y personas:** ninguna toma con cuerpo entero. La vida la dan **manos** (café, vino) y los consumibles, con la mano como ancla de 18 cm → se esquiva por diseño la doble puerta §13.bis. QA anatómico hecho **tras el upscale a 4K** (dedos contados). En los ambientes sin persona, escena **en reposo**: cojines mullidos, sin vapor, sin huella de cuerpo (§10, tell de IA).

**Coste real (útil para presupuestar el escalado): 2 créditos por imagen generada y 2 por upscale.** ~194 créditos para 6 galerías = **~32 créditos/galería** (incluidas regeneraciones). Saldo Higgsfield: **211 → 17**.

**Registro de localizaciones nuevo:** [`REGISTRO_LOCALIZACIONES.md`](REGISTRO_LOCALIZACIONES.md) — carril de paleta, escenario exterior/interior y consumible por producto, con las regiones y bebidas **infrautilizadas** para la siguiente tanda (§11.2.d, que estaba sin implementar).

**Publicación (verificada):** las 6 fichas quedan ACTIVE con **5 media, todas READY a 4096 px, pos 0 = packshot y alt en español** en las 30. Se eliminó la foto única del proveedor de cada una; **los IDs borrados están en `images_generated/_backup_media_borrados.json`** por si hay que revertir. Comprobado en la web pública (los alt nuevos ya se sirven en la PDP).

**Herramienta nueva:** [`scripts/publicar_galeria_producto.py`](../../scripts/publicar_galeria_producto.py) — dry-run por defecto, `--apply` / `--solo <carpeta>`; hace `stagedUploadsCreate` → POST de bytes → `productCreateMedia` → espera READY → `productReorderMedia` → borra los antiguos con backup. **Si alguna imagen no llega a READY, no borra nada de esa ficha.** Los alt de las 30 imágenes viven en el propio script.

**Sofá 220×90:** Sergio confirma **90 = ALTO**. Cota dibujada `Ancho · 220 cm` / `Alto · 90 cm` sobre una vista frontal generada aparte.

**Aviso sobre el script de cotas:** en el packshot frontal del sofá la **detección automática de contorno falló** (el viñeteado del fondo bone entra en el filtro de neutralidad y estiraba el bbox al borde de la imagen). Fallback usado: medir con `warm<8 & luma<215` + exigir ≥30 px por fila/columna, y pasar `--bbox`. **Siempre mirar la imagen resultante antes de subir una cota.**

Saldo Higgsfield al cierre: **~11 créditos**.

---

## 📍 ESTADO ACTUAL (2026-07-29) — dónde nos quedamos

**Todo lo de esta sesión está PUBLICADO en producción (santavila.com) y verificado.** No hay nada a medias ni en local sin subir.

### Lo último: tandas de imagen (28 y 29-07)
Con la tanda del 26-07 van **25 fichas renovadas** de las ~91 que tenían una sola foto. Las dos últimas: **Acapulco 2 pl.** (azotea de Salamanca) y **balancín Sidney** (Alpujarra granadina). Detalle y lecciones de QA en las entradas `2026-07-28` y `2026-07-29` de arriba.

### 👉 POR DÓNDE SEGUIR
1. **Quedan ~66 productos ACTIVE con 1 sola foto.** Seguir bajando por precio. Para parasoles y pérgolas, usar la **receta de parasol** de la entrada `2026-07-29 (C)`; para balancines/columpios, la **receta de ASMR estructural** de la `2026-07-29 (D)`.
   **NO generar:** `sofa-terraza-3-plazas-...-215104-cm` (foto de 2 plazas en ficha de 3) y `set-jardin-3-plazas-sofisticado-...-mesa-4` (duplicado). Ambos pendientes de decisión de Sergio.
   **Ojo:** `set-jardin-3-plazas-sofisticado-...-mesa-4` (3.140 €) es **duplicado** del `-mesa-3` ya renovado — no generar, está pendiente de decisión de Sergio.
2. **Consulta SIEMPRE** [`REGISTRO_LOCALIZACIONES.md`](REGISTRO_LOCALIZACIONES.md) antes de elegir escena — ya está actualizado con las 25. Libres: HORECA, Canarias (sin resort), Murcia capital, Tarragona/Costa Daurada · bebidas libres: caldo/té del norte, cesta de hortalizas, torrijas, leche merengada, castañas (otoño).
3. **Presupuesto:** ~34 créditos/galería con QA incluido. Saldo Higgsfield tras la tanda del 29-07: **~330** → alcanza para ~9 galerías más.
4. **Publicar es un comando:** añade la ficha al dict `GALERIAS` de `scripts/publicar_galeria_producto.py` con sus alt en español, `dry-run`, y luego `--apply`.
5. **Antes de aprobar una galería, recorta la foto real del proveedor a alta resolución** sobre las piezas dudosas (tableros, paneles, herrajes). Es lo que cazó los dos fallos de fidelidad de Diva.

### Histórico: tanda de imagen (26-07)
**6 galerías nuevas (30 imágenes 4K) generadas con Higgsfield y publicadas**, sustituyendo la foto única del proveedor en las 6 fichas de mayor ticket que estaban con 1 sola foto:

| Ficha | € | Hábitat (exterior → interior) |
|---|---|---|
| Set Brandon 3 pl. | 5.249 | Villa cántabra → galería acristalada |
| Set Yina (cuerda) | 4.195 | Porxada de marés (Menorca) → sala payesa |
| Set Albania (salvia) | 3.140 | Pérgola de huerta (Levante) → porche encalado |
| Rinconera HPL | 2.899 | Terraza de Costa Blanca → porche de microcemento |
| Sofá terraza 3 pl. 220×90 | 2.349 | Azotea de Chamberí → galería de la finca |
| Pérgola 300×300×250 | 2.045 | Jardín de Pozuelo → bajo la pérgola |

Verificado ficha a ficha: **ACTIVE · 5 media · todas READY a 4096 px · pos 0 = packshot · 0 alt vacíos**, y los alt nuevos ya se sirven en la web pública. Los IDs de las fotos antiguas borradas están en `images_generated/_backup_media_borrados.json` (revertible).

**Receta vigente de galería (decisión de Sergio, 26-07):** packshot bone → **ambiente EXTERIOR** → **ambiente INTERIOR** (galería/porche cubierto, el MISMO hábitat en otro momento) → 2 ASMR → medidas si hay cota verificada.

*(El "por dónde seguir" de esta entrada quedó cumplido en la tanda del 28-07; el vigente es el de arriba.)*

### Otros pendientes (siguen vivos, no bloquean)
- **Autenticar el MCP de Metricool** (OAuth interactivo, ver entrada `2026-07-24`). No hay cambio de código; el MCP vive en `~/.claude.json` (scope *user*), no en el repo.
- Metricool (el **tracker** del tema, distinto del MCP) debería quedar bajo el **consentimiento de cookies** (UE); falta confirmar qué banner usa la tienda.
- Medidas del sillón `7275`: solo 72×75 (ancho×alto); si aparece el **fondo** real, añadir 3ª cota.
- Del sofá 220×90 solo hay ancho y alto (90 = alto, confirmado por Sergio); si aparece el fondo, 3ª cota.

**Ojo temas Shopify:** trabajamos sobre **STAGING 189491151172** y **PROD/LIVE 189222715716**; el DEV legacy 189114876228 sigue divergido, no usarlo. Todo se sube por `scripts/push_theme_assets.py` (Asset API), nunca por CLI push sin `--path`.

---

## 📍 Estado previo (2026-07-24) — tema y colecciones

**Todo lo de estos días está PUBLICADO en producción (santavila.com) y con staging = prod.** El código del tema no tiene nada a medias. Git: `main` sincronizado con `origin/main`, árbol limpio.

> ⚠️ **Tarea que te dejo pendiente (MCP de Metricool):** he registrado el **conector MCP de Metricool** en Claude Code, pero **falta autenticarlo** (paso OAuth interactivo). Detalle en la entrada `2026-07-24 · MCP Metricool` de abajo. **No hay cambio de código por esto** — el MCP se guarda en la config local de Claude (`~/.claude.json`, scope *user*), **no se versiona en el repo**. O sea: al hacer `git pull` no verás nada nuevo salvo esta nota; el traspaso es justamente esta anotación.

Qué hay nuevo (detalle en las entradas de abajo):
1. **Colecciones · paginación numerada SEO** (`santavila-collection-grid/hero/faq.liquid`, `meta-tags.liquid`) — sustituye el "Cargar más". 24/página, serie `‹ 1 2 3 4 ›` a 1 clic, canonical self, título "Página N", FAQ/intro solo en pág. 1. **En PROD y STAGING.**
2. **Metricool** (`snippets/santavila-metricool.liquid` + `layout/theme.liquid`) — tracker de analítica en el footer. **En PROD y STAGING** y midiendo.
3. **Galería del sillón** `sillon-exterior-estilo-elegante-7275-cm` (`Product/15507125502276`) — 5 imágenes 4K generadas con Higgsfield (packshot, 2 ambientes, detalle, medidas). **En Shopify (catálogo live).**
4. **Skill de imagen** (`.claude/skills/santavila-imagen-producto/` + `scripts/overlay_medidas_producto.py`) — perfil de diseñador (ambiente por estilo) + Toma 5 de medidas. Solo repo.
5. **Fix** `scripts/push_theme_assets.py` — reintenta la verificación (falso negativo de la Asset API) y no corta subidas multi-archivo.

**Ojo temas Shopify:** trabajamos sobre **STAGING 189491151172** y **PROD/LIVE 189222715716**; el DEV legacy 189114876228 sigue divergido, no usarlo. Todo se sube por `scripts/push_theme_assets.py` (Asset API), nunca por CLI push sin `--path`.

**Pendientes menores (no bloquean nada):**
- **[NUEVO] Autenticar el MCP de Metricool** (OAuth) — ver entrada `2026-07-24`. Es lo único vivo que te traspaso.
- Metricool (el **tracker** del tema, cosa distinta al MCP) debería quedar bajo el **consentimiento de cookies** (UE); falta confirmar qué banner usa la tienda.
- Medidas del sillón: solo 72×75 (ancho×alto); si aparece el **fondo** real, añadir 3ª cota.

---

## 2026-07-24 · MCP Metricool — conector registrado en Claude Code (falta autenticar)

Sergio pide instalar el **MCP de Metricool** para operar la cuenta de Santavila (ya conectada a Metricool) desde Claude. Doc de referencia: <https://metricool.com/es/mcp-metricool-claude/>.

**Qué se hizo:**
- Registrado el servidor MCP **remoto** de Metricool, igual que el resto de conectores de la casa (Shopify, Meta Ads, Higgsfield… todos HTTP remotos):
  ```
  claude mcp add --transport http -s user metricool https://ai.metricool.com/mcp
  ```
- **Scope `user`** → disponible en todos los proyectos de Sergio, no solo en este repo. Guardado en `~/.claude.json`.
- Verificado con `claude mcp get metricool`: `Type: http`, URL correcta, `Scope: User config`.

**⚠️ Qué queda PENDIENTE (tu tarea):** el estado es **`! Needs authentication`**. La auth es **OAuth por navegador** y esta sesión era **no interactiva**, así que no se pudo completar. Para cerrarlo:
1. En una sesión **interactiva** de Claude Code, ejecuta `/mcp`.
2. Elige **metricool** → **Authenticate**.
3. Se abre el navegador → inicia sesión en la cuenta de **Metricool donde está Santavila** y aprueba el acceso.
4. Al volver, el estado pasa a `✔ Connected` y aparecen las tools de Metricool (marcas, analíticas, programación de contenido…).

**Notas para que lo sepamos todos:**
- **Esto NO toca el repo.** El MCP vive en la config local de Claude (`~/.claude.json`), no en git. Si trabajas en **otra máquina**, tendrás que ejecutar tú el mismo `claude mcp add …` antes de autenticar (no te llega por `git pull`).
- Método alternativo que ofrece Metricool: **por token** (`METRICOOL_USER_TOKEN` + `METRICOOL_USER_ID`, desde ajustes de la cuenta). Se descartó a favor del **OAuth remoto** por coherencia con el resto de conectores y por ser el recomendado. Si en algún momento interesa el modo token (p. ej. para automatizaciones headless/cron donde no hay navegador), se reconfigura.
- Ojo: el **tracker Metricool del tema** (`snippets/santavila-metricool.liquid`) y este **MCP** son cosas distintas — uno mide visitas en la web, el otro deja a Claude operar la cuenta. Su pendiente de cookies UE sigue siendo del tracker, no del MCP.

---

## 2026-07-23 (tarde-3) · Colecciones — paginación numerada SEO (adiós "Cargar más")

Sergio pide, como SEO senior, sustituir el "Cargar más" por paginación real. Investigado (Google + fuentes 2026) y auditado el estado actual.

**Punto de partida (mejor de lo esperado):** el "Cargar más" ya era un `<a href="?page=N">` real sobre `{% paginate %}`, y el tema ya cumplía lo esencial — canonical **auto-referenciado** por página, títulos únicos, sin `noindex`. El fallo real era el **"túnel de paginación"**: solo enlazábamos a la página *siguiente*, así que en Sofás (88 prod / 12 = 8 págs) los productos de la última estaban a 8 clics de profundidad → menos crawl budget e indexación.

**Implementado (decisión de Sergio: numerada + 24/página):**
- **Paginación numerada** `‹ 1 … 5 [6] 7 … 12 ›` con `paginate.parts` (`window_size: 2`), enlaces `<a>` reales → todas las páginas a 1 clic. `rel=prev/next` en las flechas (Google ya no los usa, pero otros buscadores sí; no molestan). Eliminado el `<div class="sv-loadmore">` y su JS `fetch`.
- **24 productos/página** (antes 12): Sofás 8→4 págs, Mesas 73→4. Schema `products_per_page` ahora 12–48, default 24.
- **"Page 2" → "Página 2"** en el `<title>` (meta-tags.liquid) — estaba en inglés en una tienda ES. Y `tagged "x"` → `x`.
- **Anti-duplicación en paginadas (revisión profunda):** la intro editorial del hero y **el FAQ con su schema `FAQPage`** solo se renderizan en `current_page == 1` (antes el schema FAQPage se repetía en las 8 páginas = señal SEO negativa). El **H1 se mantiene** en todas (cada página indexable lo necesita).
- **Responsive verificado objetivamente** con Chrome headless midiendo `scrollWidth` en contenedores de 300/328/358 px: la serie **envuelve en 2 filas sin desbordar**; celdas ≥44 px (WCAG 2.5.5 área táctil); 1 fila en tablet/desktop. Estructura de **un solo nivel flex-wrap** (prev/números/next como `<li>` hermanos) tras detectar que el `<ol>` anidado como flex-item desbordaba.
- Liquid balanceado, schema JSON válido, theme-check sin errores nuevos (el único error es el `ImgWidthAndHeight` preexistente del lightbox de producto).
- **PUBLICADO EN PRODUCCIÓN** (189222715716) con ok de Sergio y verificado en live: páginas 2/4 y la 1 (tras cache-bust) sirven la paginación numerada, canonical auto-referenciado, título "Página N", FAQ/intro solo en la página 1. El full-page cache de la página 1 refresca solo en unos minutos.
- **Ajuste final `window_size: 4`:** con ≤9 páginas se muestran TODAS sin elipsis. Como ninguna colección pasa de 4 páginas (88/24), la serie sale siempre completa (`‹ 1 2 3 4 ›`) → cada página a **1 clic real** desde cualquier otra. Verificado en live.

**Arreglado el bug de `push_theme_assets.py`** (el falso negativo de las notas anteriores): ahora **reintenta** la verificación (4 intentos con espera) antes de darla por fallida y **no aborta** el resto de archivos si uno no cuadra (acumula y sale al final). Probado: los 4 archivos en verde, exit 0.

---

## 2026-07-23 (tarde-2) · Metricool — tracker de analítica instalado en el tema

Petición de Sergio: conectar la web con Metricool (su etiqueta JS).
- **No se pegó suelto en un widget:** encapsulado en `snippets/santavila-metricool.liquid` y renderizado desde `layout/theme.liquid` justo antes de `</body>`. Así queda versionado en git y se retira de un solo sitio.
- Código de Metricool **intacto** (hash `54d73844569a2a11646f3d458e0b3b5a`). Carga **asíncrona** (el propio snippet crea el `<script>` por JS) → no bloquea el render ni penaliza CWV.
- `{%- unless request.design_mode -%}`: **no cuenta las visitas del editor** del tema.
- **Flujo respetado:** STAGING (189491151172) → verificación por Asset API → **ok explícito de Sergio** → PROD (189222715716).
- **Verificado en live:** `tracker.metricool.com/resources/be.js` + `beTracker.t` + el hash aparecen en la home y en la PDP (comprobado también con UA móvil); `be.js` responde HTTP 200.

**⚠️ Bug detectado en `scripts/push_theme_assets.py`:** al releer el asset justo tras el PUT, la Asset API a veces devuelve todavía la versión anterior → el script declara *"Verificacion fallida: remoto != local"* siendo un **falso negativo** (comprobado: remoto y local idénticos byte a byte, en staging y en prod). Peor: hace `sys.exit()`, así que **los archivos siguientes de la lista no se suben**. PENDIENTE: añadir reintento con espera antes de dar el fallo por bueno.

**PENDIENTE (legal/UE):** el tracker debería quedar cubierto por el banner de cookies. En el tema no hay banner propio (vendrá del nativo de Shopify o de una app); si se confirma cuál, condicionar la carga al consentimiento o migrarlo a *Custom Pixel* de Shopify (respeta el consentimiento de serie).

---

## 2026-07-23 (tarde) · Toma 5 MEDIDAS — corregida + herramienta y reglas en el skill

Sergio detectó dos fallos en la imagen de medidas publicada del sillón. Corregido y **grabado en el skill** para que no se repita:
- **Fallo real:** el bounding box del producto lo medí **a ojo** y me quedé 663 px corto por la derecha → la cota de "72 cm" **no llegaba** al reposabrazos. **Fix:** detección **automática** del contorno por **neutralidad de tono** — en el packshot bone el producto es neutro (gris/antracita, R≈B) y el fondo **y la sombra** son cálidos (R−B alto); filtrando por neutralidad sale el contorno real sin contaminación de la sombra.
- **Ambigüedad ancho/alto:** la ficha da "72×75 cm" sin desglosar. Confirmado con Sergio: **72 = ancho (horizontal), 75 = alto (vertical)**. Regla nueva: si la ficha no desglosa, **se pregunta** — en perspectiva 3/4, 3 cm son indistinguibles y la foto no lo resuelve.
- **Etiqueta explícita:** ahora `Ancho · 72 cm` / `Alto · 75 cm` (antes solo "72 cm", que se lee al revés).
- **Herramienta reutilizable:** `scripts/overlay_medidas_producto.py` (CLI: `--img --ancho --alto [--lado-alto] [--bbox]`), JetBrains Mono + líneas ink. Añadido el **bloque E del QA** (medidas, bloqueante) y las 3 reglas al `SKILL.md`.
- Imagen sustituida en Shopify (`MediaImage/71232245301572`, pos 5, 4096²); galería sigue en 5 media con el packshot en pos 0.

**Cierre verificado (23-07-2026):** la PDP live sirve las **5** imágenes nuevas (packshot · terraza mañana · terraza atardecer · detalle cuerda · medidas corregida); producto ACTIVE con `featuredMedia` = packshot; las 5 en `READY` a 4096 px (el ambiente B, 3311×4096). Árbol de git limpio y `main == origin/main` (`01c5d0b`). **Fase 0 del skill de imagen CERRADA** — pipeline validado end-to-end (leer estilo → hábitat → generar → upscale → medidas → publicar → QA).

---

## 2026-07-23 · SKILL imagen — "perfil de diseñador" (ambiente por ESTILO) + Fase 0 sillón

Mejora clave del skill `santavila-imagen-producto`, aprendida en la Fase 0 con un sillón contemporáneo:
- **Perfil de diseñador senior.** El error nº1 de "parece IA" es el **CHOQUE DE ESTILOS** (mueble contemporáneo puesto en un caserío rústico), no la luz. Nuevo paso: leer el **estilo** del producto → elegir su **hábitat** (contemporáneo→ático de diseño/microcemento; rústico→caserío; clásico med→cal/barro). El **ambiente es VARIABLE por producto** (corrige el "ambiente fijo" que teníamos).
- **Ambiente vivido + ASMR sensorial** (piezas únicas): signos de uso reciente + un elemento que active un sentido (**vapor** del café, **gotas** del vaso frío, textura del lino/lana). Listón: *"parece que alguien vive aquí ahora"*.
- **Coherencia de secuencia:** toda la galería de un producto = el mismo mundo/hábitat.
- Nuevo `references/perfil-disenador-escena.md` (mapa estilo→espacio); `SKILL.md`, `prompt-recipe.md` y el QA actualizados.
- **Validado** con el sillón antracita: ambientes de ático de diseño (microcemento/hormigón, olivo escultórico, café + té helado con condensación) — coherentes, con alma, sin tufo a IA. (Antes: caserío rústico con leña = choque.)

**Fase 0 COMPLETA y PUBLICADA (`sillon-exterior-estilo-elegante-7275-cm`, `Product/15507125502276`):** galería end-to-end con Higgsfield.
- **5 tomas a 4K** (upscale bytedance): 1 packshot bone (4096²) · 2 ambiente A terraza de diseño mañana (café+lino+libro) · 3 ambiente B atardecer (té helado+manta, 3311×4096) · 4 detalle cuerda · 5 **medidas** (overlay determinista NO IA: cotas 72 cm ancho + 75 cm alto, JetBrains Mono ink #23251D, sobre el packshot).
- **Subida a Shopify** vía `stagedUploadsCreate` → POST GCS (201) → `productCreateMedia` → orden receta verificado (pos 0 = packshot, mediaCount = 5, todas READY ≥2000 px, alt en español).
- **Reemplazo total:** eliminadas las 2 fotos "damasco" antiguas de baja calidad (IDs guardados por si hay que revertir: `MediaImage/70103549346116` y `/70108303589700`).
- Coherencia validada por el usuario ("ahora sí, mucho mejor"): mismo hábitat de ático de diseño en A y B, sin choque de estilo, ambiente vivido/ASMR. ~22 créditos totales (gen + upscales).

---

## 2026-07-22 (tarde-3) · PDP — limpieza de maquetación de la columna (líneas + aire)

Feedback del dueño: sobraban líneas divisorias y "Preguntas frecuentes" iba pegado. Diagnóstico: el bloque "Descripción" tenía `border-top` **y** `border-bottom`, y la de abajo (tras "Ver descripción completa") chocaba con el **techo del acordeón FAQ** → dos líneas juntas con el título apretado en medio. Arreglo:
- Quitado el `border-bottom` de `.sv-pdp__desc` (una línea menos).
- Aire: `.sv-pdp__faq` margin-top 18→**30px**; `.sv-pdp__faq-title` margin-bottom 4→**12px**.
- Columna más limpia y respirada. Subido a LIVE; verificado por Asset API.

---

## 2026-07-22 (tarde-2) · PDP — lightbox pro (zoom+pan) + bloque "Descripción" en la columna

Dos mejoras (responsive verificado desktop + móvil):
- **Zoom de galería rehecho al patrón de lujo.** Se quita el *inner-zoom* sobre la propia foto (parecía de tienda amateur). Ahora, al hacer clic, se abre el **lightbox a pantalla completa** con **zoom + pan** fluido: clic/tap amplía a 2,4×, `pointermove` panea — funciona con **ratón y con touch** (`touch-action:none` para que el arrastre panee en móvil sin scrollear). En la galería queda solo un **realce sutil** al hover (`scale(1.03)`) + el indicador de lupa que invita a ampliar.
- **Bloque "Descripción" en la columna de compra.** `<details open>` con el **primer párrafo** de la descripción (teaser, `product.description | split:'</p>' | first`) + enlace **"Ver descripción completa"** que baja con scroll suave a la sección a ancho completo. Ya no queda "cutre": da contexto sin duplicar (la descripción íntegra sigue SOLO abajo, en `santavila-pdp-description`).
- Verificado en LIVE por Asset API + render presente en desktop y móvil (el HTML tarda por caché full-page de Shopify; se ve con refresh).

---

## 2026-07-22 (tarde) · PDP — zoom de galería rehecho (estilo lupa, sin mareo)

El hover-zoom mareaba porque usaba `transform-origin` animado: animar el origen de escalado produce un paneo **no lineal** (la imagen "resbala"), y por eso mareaba por mucho que se ajustara la velocidad. Rehecho al patrón de los mejores ecommerce:
- **Paneo lineal con `translate`** proporcional al cursor (`--tx`/`--ty` calculados en JS: `(px-0.5)·width·(1-ZOOM)`), como una lupa — movimiento predecible.
- **Escala moderada** `scale(1.5)` (antes 1.8/2.1) → menos amplitud, menos agobio.
- **Una sola transición suave** `transform 0.5s` para entrada y seguimiento.
- `ZOOM` (JS) debe coincidir con el `scale` del CSS. En `santavila-product.liquid` (CSS + JS). Subido a LIVE.

---

## 2026-07-22 · SKILL de generación de imagen con Higgsfield (`santavila-imagen-producto`)

Se destila toda la base de conocimiento de imagen en un **skill invocable** (pipeline end-to-end), para que generar la galería de un SKU sea repetible y a prueba de los fallos de la Fase 0.

- **Ubicación:** `.claude/skills/santavila-imagen-producto/` (versionado en el repo → le llega al compañero con `pull`).
- **SKILL.md:** ley de fidelidad + **LECCIÓN CRÍTICA** (prompt CORTO en modo edición · generar a `1k` y upscale · describir la física, no adjetivos) + flujo maestro de 8 pasos + las 5 tomas + QA gate + reglas rectoras (emparejamiento escena↔paleta, escala doble puerta §13.bis, temporadas §14, texturas línea roja §15).
- **references/:** `runbook-mcp.md` (mecánica exacta MCP + subida Shopify), `prompt-recipe.md` (compresión de la receta de 7 bloques a prompt corto + ejemplos validados), `qa-checklist.md` (4 bloques + "tells" de IA), `escenas-region-temporada.md` (§8 toda España + §14 + emparejamiento).
- **No duplica** los docs: referencia `ROL_FOTOGRAFO_SENIOR.md` y `FLUJO_IMAGEN_PRODUCTO.md` como fuente de verdad del detalle fino (tablas por toma/tipología).
- **Método:** writing-skills (TDD-para-skills). El *baseline failure* ya estaba documentado empíricamente (Fase 0: prompt largo/2k/4k → imagen en blanco). Validado con un subagente de aplicación.

---

## 2026-07-04 · PDP UX — enlace "Ver descripción completa" + zoom lento (calma)

Dos mejoras de UX de conversión en la PDP:

- **Enlace "Ver descripción completa"** en la columna de compra (donde antes estaba el bloque de descripción, ya quitado). Es un **enlace-ancla** (`href="#sv-descripcion"`) con **scroll suave** (`scroll-behavior: smooth`, envuelto en `@media (prefers-reduced-motion: no-preference)`) que baja a la sección de descripción a ancho completo. Esa sección (`santavila-pdp-description.liquid`) lleva ahora `id="sv-descripcion"` + `scroll-margin-top: clamp(70px,10vh,100px)` para no quedar tapada por el header. Así la zona de compra queda limpia pero se invita a leer la descripción sin saturar.
- **Zoom de la galería más lento y tranquilo.** El hover-zoom daba sensación de agobio (el paneo saltaba al instante con el cursor). Ahora: escala **2.1 → 1.8** (menos amplitud), transición de la escala **0.4s → 1.1s** con easing suave (`cubic-bezier(0.22,0.61,0.36,1)`), y el paneo (`transform-origin`) pasa a **amortiguado** (transición 0.7s) en vez de instantáneo. Resultado: zoom y seguimiento lentos, sensación de calma.

**Ficheros:** `santavila-product.liquid` (enlace + su CSS + zoom), `santavila-pdp-description.liquid` (ancla + `scroll-margin-top`). Subido a **LIVE**; verificado el contenido del theme por Asset API (el HTML público tarda por la **caché full-page** de Shopify; se ve con refresh en unos minutos).

---

## 2026-07-04 · FIX PDP — descripción DUPLICADA eliminada (⚠️ aviso al compañero)

> **PARA EL COMPAÑERO (importante al hacer `git pull`):** se ha quitado el bloque de descripción de la **columna de compra** en `santavila-product.liquid`. **La descripción NO va ahí.** Se muestra a **ancho completo** en `santavila-pdp-description.liquid`. Si vuelves a añadir `<details class="sv-pdp__description">…{{ product.description }}…</details>` en esa columna, **la descripción saldrá DOS VECES**.

**Qué pasó.** Al integrar tu trabajo GEO (FAQ + apertura citable), tu commit del **FAQ** reintrodujo en `santavila-product.liquid` el bloque `sv-pdp__description` en la columna de compra (se había quitado el 28-jun al mover la descripción a ancho completo). Resultado: `product.description` se renderizaba **2 veces visibles** en la PDP (columna estrecha + sección ancha). Verificado en `santavila.com` (sillón envolvente y sofá sofisticado): 2 apariciones visibles + 1 en JSON-LD.

**Qué se hizo.**
- Quitado **markup + CSS** de `sv-pdp__description` de la columna de compra en `santavila-product.liquid`. Se dejó un `{%- comment -%}` en el sitio avisando por qué.
- **Tu FAQ se mantiene INTACTO** (`sv-pdp__faq` + metafield `santavila.faq` + schema `FAQPage`). No se ha tocado nada de tu trabajo GEO.
- La descripción queda **solo** en `santavila-pdp-description.liquid` (narrativa a ancho completo + ficha "Detalles clave" parseada).
- Subido a **LIVE** (`189222715716`). Verificado: descripción **1 vez visible**, columna limpia, sección presente, FAQ presente (2 productos).

**Regla para no volver a chocar.** `product.description` se renderiza **SOLO** en `santavila-pdp-description.liquid`. En `santavila-product.liquid` (columna de compra) **no** debe renderizarse.

**Nota de temas.** El DEV legacy `189114876228` ya no existe; ahora está **STAGING `189491151172`**. Para validar antes de LIVE, usar STAGING (no el DEV viejo).

---

## 2026-07-04 · Apertura citable en PDP + límite honesto de medidas (GEO 90→92)

**Paso del flujo:** GEO PDP / afinado de descripción
**Estado:** ✅ aplicado (live)
**Quién/qué:** Claude (Opus 4.8) + Shopify Admin GraphQL

### Contexto
Tras las FAQ (GEO descripción 90), quedaban dos palancas menores: **apertura citable 81%** y **medidas explícitas 67%**. Regla dura: 0 invención.

### Qué se ejecutó
- **Apertura (33 fichas de copy de fabricante que abrían con prosa):** `scripts/apply_pdp_lead_citable_20260630.py` antepone un `<p><strong>…</strong></p>` con respuesta directa compuesta SOLO de hechos ya presentes en la ficha: tipo (productType) + material + modelo (del título) + medida **tal cual en el título** + cláusula de uso por familia (con género correcto). Conserva la prosa intacta. Aplicado a las 33 → **apertura 81%→100%**.
- **Medidas: límite honesto.** De las 58 fichas sin medida en texto, solo **6** tienen medida fiable (título/opciones). Las **52 restantes son Conjuntos sofá/rinconera sin cm en ningún dato accesible** (ni metafield, ni SKU, ni descripción) → añadirlas sería inventar. Se descartó parsear el handle por poco fiable ("7070" se confunde con Ø70 vs 70×70). No se hizo fix masivo de medidas; las que tenían medida en el título la reciben de paso vía el lead. Medidas queda ~66-67% (techo real dado el dato disponible).

### Entregables
- `scripts/apply_pdp_lead_citable_20260630.py` — generador de lead (dry-run/--show/--apply, backup, salta las que ya abren en negrita).
- `content/descriptions/backup_pdp_lead_20260704-082608.json` — backup previo (33 fichas).

### Resultado
- GEO descripción: **90 → 92** (apertura 81→100). Señales al 100%: profundidad, FAQ, apertura, meta. Pendientes con techo: medidas 66% (52 sets sin dato), estructura 96%, uso 81%.
- Recorrido total de la sesión de descripción: **74 → 92** (saneamiento + FAQ + apertura).

### Siguiente paso recomendado
- Descripción de producto: en rendimientos decrecientes; el resto exige datos que no existen (medidas de sets) o gaming de keywords (poco valor). Se da por cerrada en 92/A.
- Pendientes no-descripción abiertos: **GTIN 0%** (Google Merchant/agéntico), borrado de residuo dedup DRAFT, y remedir GSC ~6-9 jul.

---

## 2026-06-30 · WORKFLOW — Staging → Producción formalizado (regla + auditoría + helper blindado)

Se formaliza y documenta el flujo de despliegue del theme: **se prueba en STAGING y solo lo
validado pasa a PRODUCCIÓN, SIEMPRE con confirmación explícita del dueño.**

**Auditoría de temas (verificada por Asset API / hash):**
- **PRODUCCIÓN** (`main`, publicado) = **`189222715716`** — *Santavila Theme by Ubicuo Libres Pensadores*. Su ID **no cambia nunca**.
- **STAGING** (`unpublished`) = **`189491151172`** — *Staging Santavila Theme by Ubicuo…*, **creado hoy (30-jun 23:19)** como **copia exacta del publicado** (`settings_data.json`, `index.json`, `santavila-hero`, `theme.liquid` coinciden con prod → arranca limpio y alineado).
- `development 189114876228` = viejo "DEV", **ha divergido** del live (su `index.json` ya no coincide). **Deja de ser el gate**; el nuevo Staging lo sustituye.
- Otros temas (Dwell, Horizon, exports, "Copia actualizada de Dwell 3.5.1") = restos ignorables.

**Mecanismo elegido (decisión del dueño):** **copiar assets al ID fijo** (no publish-swap).
Producción permanece `189222715716`; se promociona **archivo por archivo** con
`push_theme_assets.py`; `git` sigue siendo la fuente de verdad. No se intercambian roles de temas.

**Entregables:**
- **Doc canónico** [`WORKFLOW_STAGING_PRODUCCION.md`](WORKFLOW_STAGING_PRODUCCION.md) (regla de oro, IDs, flujo paso a paso, preview de staging, cuidado con los `.json` del compañero, qué NO hacer, cheatsheet).
- **`scripts/push_theme_assets.py` arreglado y blindado:** (1) **bug** corregido —leía `.env.local` inexistente; ahora `.envlocal`; (2) **alias** `--theme prod|staging|dev` o ID; (3) **guardia fail-closed**: subir a `prod` exige `--prod-confirm "<motivo>"` o **aborta**. Verificado: `--list-themes` OK y el intento a prod sin confirmación se bloquea.

**Hallazgo menor:** terminología mezclada en el histórico (una entrada antigua llamaba "STAGING"
al `189222715716`, que es el publicado) → unificada en el doc canónico.

**Regla recalcada (no negociable):** ningún cambio sube a producción sin pasar por staging y
sin el **"ok" explícito de Sergio**. Aplica a Claude, Codex, el compañero y scripts automáticos.

**Siguiente paso:** mantener staging == prod (re-sincronizar staging desde prod si el compañero
edita el live antes de empezar pruebas nuevas).

---

## 2026-06-30 · FAQ en PDP (bloque visible + schema FAQPage) con 0 invención

**Paso del flujo:** GEO PDP / contenido citable
**Estado:** ✅ aplicado (live)
**Quién/qué:** Claude (Opus 4.8) + Shopify Admin GraphQL + theme (santavila-product.liquid)

### Contexto
Medición previa: la descripción de producto estaba en ~74/100 GEO; el mayor gap era **FAQ en PDP = 0%**. Se abordó como primera palanca. Regla dura pedida por el usuario: **0 invención**.

### Qué se ejecutó
- Se compilaron FAQ con respuestas trazadas a **fuentes documentadas reales**: `/pages/envio` (entrega hasta 30 días, montaje), `/pages/garantia` (garantía legal España, no cubre viento/mal uso), `/pages/mantenimiento` (limpieza por material aluminio/resina/HPL, cojines, parasol+viento) y guías del blog (lluvia/sol, tumbona por material, mesa por comensales) + datos reales del producto. Propuesta: `docs/santavila/GEO-FAQ-PDP-PROPUESTA-2026-06-30.md`.
- Decisiones del usuario: 4 FAQ/ficha · bloque **visible + schema** · las **171 ACTIVE** · condicionales (apilable/reclinable) **solo si la ficha lo documenta**.
- `scripts/apply_pdp_faq_20260630.py` genera las FAQ (material-adaptadas, condicionales por regex sobre la descripción, comensales con la medida real) y las escribe en el metafield **`santavila.faq` (json)**. Distribución: 155 fichas con 4 FAQ, 16 con 3 (mesas centro sin comensales, sillas sin apilable, fundas/accesorios).
- Theme: bloque acordeón visible (`sv-pdp__faq`) + JSON-LD `FAQPage` leídos **del mismo metafield** (fuente única, sin cloaking), en `theme/sections/santavila-product.liquid`. Patrón calcado del `article-faq-schema.liquid` existente.
- Flujo de despliegue: push a theme **dev** (189114876228) → validación visual del usuario → push a theme **live** (189222715716).

### Entregables
- `docs/santavila/GEO-FAQ-PDP-PROPUESTA-2026-06-30.md` — banco de FAQ con fuente por respuesta.
- `scripts/apply_pdp_faq_20260630.py` — generador (dry-run/--show/--apply, backup).
- `content/descriptions/backup_pdp_faq_20260702-193652.json` — backup valor previo (todos null).
- `theme/sections/santavila-product.liquid` — bloque FAQ + schema + CSS.

### Verificación
- Público en live: `FAQPage` con 3-4 `Question` y bloque visible confirmado en 15/15 muestreados + tumbona/parasol/mesa/silla/banco/funda/mesa-centro/5 sofás.
- Nota caché: 2 fichas (sofá `674ab9a1`, cama `2bd3a7a4`) devolvían la plantilla stock `__main` por **caché de página vieja de Shopify** (previa al sync live=git; el edge cache ignora `?v=`). No es un gap real: refrescan solas. Conviene reconfirmarlas.

### Hallazgos clave
- Todas las 171 ACTIVE usan `templateSuffix=None` → plantilla `product.json` con sección `santavila-product`, así que la FAQ cubre el 100%.
- El metafield `santavila.faq` es reutilizable para futuras FAQ (editar valor, el theme se actualiza solo).

### Siguiente paso recomendado
- Reconfirmar en 1-2 días las 2 fichas cacheadas.
- Validar el schema con el Test de Resultados Enriquecidos de Google sobre una URL pública.
- Vuelve a medir el nivel GEO de descripción (esperado ~74 → ~86-88 al cubrir la palanca FAQ).
- Pendientes abiertos no-descripción: GTIN (0%), borrado de residuo dedup DRAFT.
- ⚠ Nota de proceso: este push a live se hizo con preview en el `dev 189114876228` (ahora deprecado) y con OK explícito del dueño, ANTES de conocer la regla de Staging→Producción formalizada en la entrada de arriba. Próximos cambios de theme: preview en STAGING `189491151172` + `push_theme_assets.py --theme prod --prod-confirm "<motivo>"`.

---

## 2026-06-30 · Saneamiento de descripciones ACTIVE (ligadura fi + fragmentos de specs)

**Paso del flujo:** GEO PDP / calidad de contenido
**Estado:** ✅ aplicado
**Quién/qué:** Claude (Opus 4.8) + Shopify Admin GraphQL

### Qué se ejecutó
- Revisión de calidad (no solo conteo) de las 41 fichas ACTIVE en rango 80-119p. Hallazgo: la copy es **buena y específica** (modelos, materiales, medidas, pesos reales); el problema es de **migración**, no de contenido.
- Detectados dos defectos de migración en 30 fichas ACTIVE:
  1. **Ligadura tipográfica `ﬁ`/`ﬂ`** (U+FB01/02) en vez de "fi"/"fl" — 16 fichas (heredado de PDF de proveedor). Afecta legibilidad y parsing IA.
  2. **Fragmentos de specs sueltos** al final (`<p>Tablero</p><p>HPL</p>...<p>Dimensiones: ...</p>`) — 28 fichas, con casos malformados ("Dimensiones: Peso:", "Peso: N/D kg").
- Se escribió `scripts/normalize_pdp_descriptions_20260630.py`: corrige ligaduras y convierte los fragmentos en un bloque **Ficha técnica** (h2 + ul: Materiales y acabados + Dimensiones), eliminando "Peso: N/D". **No reescribe** la copy de fabricante (se preserva entera).
- Bug propio detectado y corregido durante el dry-run: `re.findall` con grupo de captura devolvía solo el nombre de etiqueta → se pasó a `finditer`/`group(0)`.
- Aplicado a **31 fichas ACTIVE** (deltas +0 a +5 palabras, ninguna pierde prosa). Verificado: 0 ligaduras y 0 huérfanos en todo el catálogo ACTIVE. Ricas (≥120p): 130 → 131.

### Entregables
- `scripts/normalize_pdp_descriptions_20260630.py` — normalizador (dry-run, `--show <handle>`, `--apply`, backup).
- `content/descriptions/backup_normalize_descriptions_20260630-223339.json` — backup previo a aplicar (31 fichas).

### Hallazgos clave
- Las 171 ACTIVE ya están limpias en descripción/meta/imagen; las 40 que siguen en 80-119p son copy buena algo corta, **sin defecto** → no requieren reescritura artificial.
- El bug de ligadura `ﬁ` es típico de copy migrada desde PDF: conviene revisarlo en futuras importaciones de catálogo (reutilizable para otras tiendas).

### Siguiente paso recomendado
- Descripciones ACTIVE quedan en estado OK. Pendientes abiertos (no de descripción): borrado del residuo dedup (9 mesas DRAFT duplicadas, requiere OK) y carga de GTIN/barcode (100% ACTIVE sin código).
- Mantener el plan: esperar recrawl y repetir GSC delta ~6-9 jul.

---

## 2026-06-30 · Auditoría de descripciones de TODO el catálogo + fichas de parasoles DRAFT

**Paso del flujo:** GEO PDP / saneamiento de catálogo
**Estado:** ✅ aplicado
**Quién/qué:** Claude (Opus 4.8) + Shopify Admin GraphQL + verificación en vivo

### Qué se ejecutó
- Se sincronizó git (commit del trabajo GEO pendiente + rebase de un commit remoto de cierre `sync live=git` + push).
- Se ejecutó `scripts/audit_products.py` sobre **todo** el catálogo para verificar el estado real de las descripciones (no fiarse de la nota del batch 7).
- Resultado ACTIVE (171): **0 vacías, 0 pobres, 0 finas**; 130 ricas (≥120p) + 41 aceptables (80-119p); meta SEO, marca e imagen al 100%. → En lo publicado no hay nada sin describir.
- Resultado DRAFT (70): 10 vacías, 28 pobres, 12 finas, 18 aceptables, 2 ricas.
- Se clasificaron los 70 DRAFT: **modelos reales** (handle limpio) vs **artefactos** (handle con hash / `pendiente`).
- Auditoría cruzada: las **9 mesas `hpl-gd`/`extras`** (Capri, Brunei, Java, Etna, Altea, Ágata, mesa centro 110×60, Capri Doble) son **duplicados legacy** — cada una tiene su gemela ya ACTIVE publicada; llevan tags `legacy-balliu-consolidado-2026-05` + `pendiente-confirmar-proveedor` y **sin imagen**. → NO se describen (es residuo de deduplicación).
- Modelos reales pendientes de verdad = **4 parasoles** sin equivalente activo: `parasol-cuadrado-200x200` (Ágora), `parasol-para-terraza-300-cm` (Viena), `parasol-para-terraza-300-cm-2` (Caracas, económico) y `parasol-para-terraza-350-cm` (Samson).
- Se escribieron fichas ricas para esos 4 parasoles (47-55p → 188-211p) ancladas en datos reales (medida, estructura acero inox/fibra de vidrio del Ágora, resistencia UV/lluvia, montaje sin herramientas), con meta description. **Status DRAFT intacto** (no se publica nada; el merchant decide activar).

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch9_parasoles.py` — script (dry-run por defecto, `--apply`, guard `productType==Parasol`).
- `content/descriptions/backup_pdp_rich_batch9_parasoles_20260630-081833.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoría completa actualizada.

### Hallazgos clave
- El sitio vivo (ACTIVE) está 100% cubierto en descripción/meta/imagen → el "esperar recrawl" sí está justificado para lo publicado.
- Los 70 DRAFT son mayoritariamente **residuo de la consolidación Balliu**: 53 con hash/pendiente (incluidas todas las mesas-gd) son duplicados de productos ya activos.
- 100% de los productos ACTIVE siguen **sin GTIN/barcode** en variantes → gap real para Google Merchant y comercio agéntico (no abordado aún).

### Decisiones pendientes
- **Borrado del residuo dedup:** las ~9 mesas `hpl-gd`/`extras` + `werzalit-60-etna` son duplicados; lo sano es borrarlas, pero es destructivo → requiere OK explícito.
- **GTIN:** decidir si cargar EANs (desde datos de proveedor/migración) en los 171 activos.
- Activar (o no) los 4 parasoles ahora que tienen ficha — decisión del merchant.

### Siguiente paso recomendado
- Mantener el plan: esperar recrawl 7-10 días y repetir GSC delta (~6-9 jul) para medir impacto de PDP 2.0 + enlazado interno.
- En paralelo, sin depender del recrawl: valorar el bloque GTIN o el hub de tumbonas Balliu/resina.

---

## 2026-06-28 · CIERRE DE SESIÓN — PDP (descripción/ficha) + Hero (velo, carrusel) + sync

Resumen de la sesión (detalle en las entradas siguientes):

- **PDP:** la descripción SEO sale de la columna de compra a una sección a ancho completo (`santavila-pdp-description.liquid`) con **ficha técnica** extraída de la propia descripción (adaptativa por tipo de producto). Ajustes posteriores: ficha `dt/dd` con negritas consistentes, narrativa justificada, compostura de columnas, botón "Añadir al carrito" sólido (verde marca), "Guía de medidas" retirada.
- **Hero:** (1) **velo configurable** (color/opacidad/refuerzo) para legibilidad sobre la imagen; (2) **altura** fija escritorio/móvil, **color de texto** y **caja/fondo** opcional; (3) **carrusel v1** (slides como bloques + snippet `santavila-hero-slide`, navegación, auto-rotación, swipe, accesible) con fallback legacy que **no rompe la home**; (4) **3 diapositivas de ejemplo ocultas** (`disabled`) dejadas en el live para activar con un clic.
- **Sincronización:** cerrada la divergencia `index.json` / `footer-group.json` / `cart.json` / `settings_data.json` (trabajo del home del compañero, que vivía solo en el live) → **git == live** para todo el theme.

**Estado:** todo en producción y documentado. `main` = `origin/main`. ~14 commits en la sesión. Solo el theme tocado; el `index.json` se sincronizó con salvaguardas (sin cambiar estructura del home).

**Pendiente (opcional):** remates visuales a criterio del dueño (verde del botón PDP, justify en móvil, contraste del velo); activar el carrusel y afinar; **split screen** del hero (v1.1); **F5-07** (ficha desde metafields). **Coordinación:** avisar al compañero de hacer `git pull` antes de seguir con la home (su trabajo ya está en git).

---

## 2026-06-28 (tarde-5) · SINCRONIZACIÓN live→git completa (home del compañero)

Se bajaron a git los 4 ficheros que vivían solo en el live (trabajo del compañero en el editor + diapositivas ocultas del hero): `templates/index.json`, `sections/footer-group.json`, `templates/cart.json`, `config/settings_data.json`.
- Verificado: los 4 son **idénticos semánticamente** git==live (la diferencia de MD5 era la re-serialización JSON de Shopify, no contenido). Sin cambios de estructura en el home (mismas 12 secciones, mismo orden).
- **git == live restaurado** para todo el theme; la divergencia que arrastrábamos queda cerrada. Commit atribuido al trabajo del compañero. En `main` `b41bb16`.
- Notas menores: `config/markets.json` sigue solo-en-git (no lo exporta el Asset API); `.DS_Store` es basura local (conviene gitignorar).

---

## 2026-06-28 (tarde-4) · HERO — 3 diapositivas de ejemplo OCULTAS en el live

A petición del dueño, se dejaron **3 bloques `slide` con `disabled: true`** en `santavila_hero`, dentro del `templates/index.json` del **LIVE** (no en git: el `index.json` es territorio del compañero y ya estaba diverged).
- Los bloques `disabled` **no cuentan** en `section.blocks` → la home pública sigue en modo legacy (1 slide). Verificado en `santavila.com`: `is-carousel=0`, sin puntos ni navegación.
- En el editor aparecen como diapositivas **ocultas**; el dueño las muestra (clic en el ojo) para activar el carrusel. Usan la imagen actual (`tumbona_consumible`) de placeholder + textos de ejemplo distintos.
- El script de inserción llevó **salvaguardas** (aborta si cambiaría cualquier otra sección o el orden). Ninguna otra sección de la home fue tocada.
- **Aumenta la divergencia `index.json` live≠git** (ya existente por el trabajo del compañero). Pendiente de sincronizar de forma coordinada.

---

## 2026-06-28 (tarde-3) · HERO Fase 2 — carrusel/slideshow (v1)

El hero pasa de una imagen a **carrusel** de varias diapositivas, **sin romper la home**.
- **Slides = bloques** (imagen + eyebrow + título + subtítulo + 2 CTAs). Snippet nuevo `santavila-hero-slide.liquid` reutilizable (carrusel y legacy).
- **Compatibilidad:** sin bloques → slide **legacy** desde los settings de sección (idéntico a hoy). Con 2+ bloques se activan navegación y auto-rotación. **No toca `index.json`** del compañero; el live (sin bloques) se ve como hoy — verificado.
- **Funciones:** fundido o deslizar+fundir, puntos/flechas (posición configurable), auto-rotación (pausa en hover/foco y con `prefers-reduced-motion`), teclado ←/→ y **swipe** móvil. Accesible (`aria-live`, `aria-current`). JS vanilla, sin librerías.
- Velo, caja, altura, color, sello y "Descubre" siguen **globales**. 1ª imagen `eager`, resto `lazy`.
- **Sin split screen** (queda para v1.1).

**Verificación:** schema válido, PUT 200 (compila snippet + sección), subido a DEV y LIVE; **legacy verificado intacto** en `santavila.com` (1 slide, sin carrusel ni nav). Spec: `docs/superpowers/specs/2026-06-28-hero-carrusel-design.md`. En `main` `48ff4e7`.

**Para activarlo:** el dueño añade 2+ bloques "Diapositiva" desde el editor (Hero → Añadir bloque). El carrusel real se valida ahí (no se puede sin tocar `index.json`).

---

## 2026-06-28 (tarde-2) · HERO Fase 1 — altura, color de texto y caja de fondo

Sobre las funciones que pidió el dueño (referencias del tema Atlantica). **Fase 1** (additive, defaults neutros = no cambian el aspecto actual; solo añaden controles en el editor):
- **Altura** configurable: automática (del tema) o fija en px, independiente escritorio/móvil.
- **Color del texto** del hero configurable (default blanco; el eyebrow y subtítulo heredan).
- **Caja/fondo** opcional tras el texto: panel semitransparente (color, opacidad, esquinas, borde), **off por defecto** — alternativa al velo global. Usa `color_modify`.

Subido a DEV y LIVE (solo `santavila-hero.liquid`); verificado que el hero sigue intacto (caja off, texto blanco, foto presente). En `main` `28827bf`.

**Pendiente — Fase 2:** hero en **carrusel/slideshow** (varias diapositivas, navegación flechas/puntos, auto-rotación, split screen). Es un **rediseño estructural grande** (blocks de slide + JS + schema): tarea dedicada con su propio diseño y validación.

---

## 2026-06-28 (tarde) · HERO — velo configurable para legibilidad

El velo del hero de la home pasa de **gradiente fijo** (casi transparente en el centro → el texto sobre la foto no se leía) a **configurable** desde el editor: color, opacidad uniforme y refuerzo arriba/abajo.

- **Por qué:** el compañero había puesto una imagen al hero **solo en live** (`tumbona_consumible.jpg`, vía `index.json` que sigue live≠git). Con foto, el velo viejo (0.05 en el centro) no daba contraste y el texto no se leía.
- **Qué se hizo:** en `santavila-hero.liquid` (git==live para ese fichero) el `::after` ahora deriva de variables CSS calculadas con `color_modify` nativo. Settings nuevos (sección "Velo / legibilidad"): `overlay_color`, `overlay_opacity` (0-90 %), `overlay_gradient` (0-100 %). Defaults `#141610` / 40 % / 60 % → contraste suficiente **sin tocar `index.json`** (territorio del compañero, NO tocado).
- **Velo** = capa uniforme (`--sv-ov-base`) + refuerzo arriba (menú) y abajo (título/CTAs) (`--sv-ov-grad`).
- **Verificación:** schema JSON válido, PUT 200 (compila), subido a DEV y LIVE (solo el hero); render confirmado en `santavila.com` (variables del velo presentes sobre la imagen). En `main` `8eea6e8`.

---

## 2026-06-28 · PDP — descripción a ancho completo + ficha técnica

La descripción SEO deja de estar metida en la columna de compra (sitio equívoco) y baja a **ancho completo** con **ficha técnica** al lado. Patrón PDP premium: arriba compacto = comprar; debajo = contenido.

**Qué se hizo (rama `pdp-descripcion` → `main`):**
- **Nueva sección `santavila-pdp-description.liquid`** (ancho completo) entre la zona de compra y "Por qué Santavila". Parte `product.description` por `<h2>Detalles clave</h2>`: narrativa a la izquierda + **ficha** (`<dl>` Detalles clave) a la derecha. Fallback a texto completo si no hay marcador. **Sin datos inventados** (línea roja): la ficha = lo que ya dice la descripción. Adaptativa por tipo: sofá→Medidas/Estilo, mesa→Altura/Material, conjunto→Incluye/Consejo.
- Quitada la descripción de la columna de compra (`santavila-product.liquid`).
- Quitado el botón **"Guía de medidas"** (redundante: las medidas están en la ficha).
- **Botón "Añadir al carrito"**: fondo sólido `--sage-deep` + texto `--paper` en standby (ya no se pierde con el fondo); hover vira a `--sage` + sombra.
- Narrativa **justificada** (izquierda en móvil ≤749 para evitar ríos). **Compostura**: las dos columnas a la misma altura (`align-items: stretch` + ficha centrada).

**Sincronización previa (importante):** el bloque de descripción vivía **solo en el live** (no en git, +75 líneas; lo había añadido el compañero/editor). Se bajó a git (`beccd32`) antes de rediseñar, para restaurar `git==live` en la PDP. Quedan **4 ficheros del compañero por delante en live** (`templates/index.json`, `sections/footer-group.json`, `templates/cart.json`, `config/settings_data.json`) — **NO tocados**; pendiente de sincronizar con él.

**Verificación:** parseo validado en 3 tipos de producto; Shopify compila la sección (PUT 200, un 422 inicial por un filtro dentro de un `if` ya corregido); subido a DEV y a LIVE **solo los 3 assets de la PDP** (sin pisar el theme del compañero); render confirmado en producción (`santavila.com`).

**Entregables:** `theme/sections/santavila-pdp-description.liquid` (nueva), `theme/sections/santavila-product.liquid`, `theme/templates/product.json`, spec `docs/superpowers/specs/2026-06-28-pdp-descripcion-ficha-design.md`.

**Pendiente (handoff):** poblar metafields de medidas/material para migrar a ficha-tabla 100% estructurada → BACKLOG **F5-07**.

---

## 2026-06-24 · CIERRE DE FASE: todo a `main`, temas sincronizados, documentado

Cierre limpio para arrancar la siguiente fase (SEO) sin dudas:

- **Git:** todo el trabajo de la sesión está en **`main`** y **`redesign`** (ambas en el mismo commit `a121b88`) y **subido a GitHub** — `origin/main = origin/redesign = a121b88`. Remoto: `github.com/manusantana/santavila`.
- **Temas Shopify SINCRONIZADOS:** **DEV (`189114876228`) = LIVE (`189222715716`)**, **454/454 assets idénticos** (verificado por checksum MD5 del Asset API). El único que divergía (`templates/index.json`, por re-serialización) se igualó escribiendo el mismo contenido en ambos.
- **Seguridad (importante):** `.claude/settings.json` contenía **tokens de Shopify**; GitHub Push Protection bloqueó el primer push. **NO hubo fuga**: el commit que ya estaba en GitHub (`80abcb1`) no contenía el token, y el rango completo subido ahora (`80abcb1..a121b88`) escanea **0 tokens**. Se sacó del *tracking* y se **gitignoró** (`.claude/settings.json` + `.claude/settings.local.json`). **No hace falta rotar el token.** Regla operativa: nunca commitear `.claude/settings.json` ni `.envlocal`.
- **Repo limpio:** scratch (`/_*`, `*.log`, caches, dumps) gitignorado; masters 4K de imagen, `precios_santavila.py`, backups (`compare_at_backup.csv`) y listas de publicación commiteados.

**Estado para la siguiente fase (SEO):** todo al día y verificado. Pendiente con dueño claro: **F5-06** (honestidad de descripciones de catálogo, la absorbe la tarea SEO completa) — ver [`BACKLOG_SANTAVILA.md`](BACKLOG_SANTAVILA.md).

---

## 2026-06-23 · PDP INTEGRAL VERIFICADA (galería, imagen-ambiente, honestidad)

Pasada **integral y verificada al 100%** de la PDP (con auditoría adversarial independiente), tras feedback del dueño sobre errores cíclicos. Todo a live + verificado:

- **Galería:** rejilla `1.2fr 1fr`→`1fr 1fr` (imagen más pequeña) + miniaturas `flex:1 1 0` que **llenan el rail** (alineadas con la foto); en móvil quedan cuadradas fijas.
- **"Por qué Santavila":** la caja estaba **vacía** (era la imagen del highlights, no la Destacada). Ahora muestra **el AMBIENTE del propio producto** (`closest.product.images[1]`), con imagen de marca de lujo (`santavila_pdp_brand.jpg`, File verificado que SÍ sirve) como **fallback** para productos de 1 foto.
- **Honestidad (líneas rojas) — falsas eliminadas:**
  - Highlights: fuera "Asiento profundo, fundas lavables", "Cuerda náutica PE", "Modular", "Aluminio termolacado" (LEISA-específicas aplicadas a todos) → copy genérico honesto.
  - Confianza (`santavila-pdp-social`): default "cojines desenfundables" → "todo lo necesario para el montaje". Titular default "Razones reales para confiar" (prohibido por GUÍA) → "Compra con tranquilidad".
  - **Descripción de la tumbona** reescrita: material real (aluminio + textileno), reclinable, dimensiones; **fuera** "Resistente a rayos UV" y "no requiere almacenamiento en invierno" (absolutos no verificables).
- **Mejoras premium:** material declarado; "**Envío gratis a partir de 500 €**" en iconos de confianza; modal "Guía de medidas" deja de ser placeholder; sticky a un solo precio.
- **Honestidad global:** 0 frases prohibidas; métodos de pago dinámicos (`shop.enabled_payment_types`) = reales.

**⚠️ PENDIENTE GRANDE (línea roja, catálogo):** la **descripción tipo** de MUCHOS productos (importadas) repite "Resistente a rayos UV, lluvia y humedad" y "no requiere almacenamiento en invierno" — **afirmaciones no verificables**. Corregida solo la tumbona; **falta una pasada honesta a todas las descripciones del catálogo.**

> **HANDOFF (decisión del dueño, 2026-06-23):** viene una **herramienta/tarea SEO** que reescribirá **descripciones + URLs** de producto. **NO tocar descripciones por separado** (evitar trabajo doble); esa pasada SEO debe **limpiar también la honestidad**. Documentado como tarea [`BACKLOG_SANTAVILA.md` → **F5-06**](BACKLOG_SANTAVILA.md) + memoria `santavila_catalog_descriptions_honesty`.

---

## 2026-06-22 (noche) · PDP TOP: cross-sell relacionados + fix sticky

Revisión del dueño en móvil → dos arreglos en la PDP (todo a live):
- **Sticky cart duplicaba el precio:** el JS clonaba el bloque de precio de Dwell que, **sin compare-at**, escribe el importe dos veces. Fix en `santavila-product.liquid`: el clon ahora extrae **solo el primer importe** (regex `\d[\d.,]*\s*€`).
- **Quitada la "Destacada" (imagen genérica en blanco) de la PDP** y sustituida por un módulo premium de **cross-sell / relacionados** ([`sections/santavila-related.liquid`](../../theme/sections/santavila-related.liquid)): reutiliza el motor de Dwell (`product-recommendations.js` + objeto `recommendations`, `morphSection` async) pero con la **tarjeta Santavila** (`santavila-product-card`). Fallback robusto: si no hay recomendaciones → productos de la misma colección → catálogo (nunca sale vacía). Colocada **al final** de la ficha (producto → por qué → confianza → relacionados).
- Verificado en vivo (tumbona): muestra "Colchoneta exterior para tumbona" (complementario) + mini-tumbonas. La `santavila-featured` sigue en el home; solo se quitó de la PDP.

---

## 2026-06-22 (tarde-6) · NO-REBAJA + TRANSPORTE VALIDADO + DESTACADA GENERAL

Tres cosas a raíz de la revisión del dueño en móvil:

- **Rebajas (compare-at) eliminadas de TODO el catálogo:** 1.515 variantes en **130 productos** tenían `compareAtPrice` (lo ponía el sync `psy_compare` = price×1,10) → borradas (directiva "precios definitivos, sin rebaja"). **Ningún `price` ni `cost` tocado.** Backup reversible en `compare_at_backup.csv`. ⚠️ Si se re-ejecuta `sync_prices_to_shopify.py`, vuelven; para cerrarlo del todo habría que desactivar `psy_compare` (el dueño lo deja para más adelante).
- **Pricing re-auditado (en vivo, `precios_santavila.py --audit`):** **0 bajo coste · 0 infra/sobre vs Col G · 100% terminaciones ,95/,90/,00 · 0 ACTIVE sin coste.** Márgenes ACTIVE: mediana 35,1%, mín 19,4% (mesa centro 120). Verificado además que los 1.515 precios afectados por el borrado **no cambiaron** (0/1.515).
- **Regla del transporte VALIDADA (no rota):** vive en el Excel (Col K "Coste Envío" 50€ en 26 voluminosos) y en los **perfiles de envío de Shopify**: **gratis ≥500 €**, y por debajo el cliente paga por tamaño (XS 9,95 · M 29,95 · L 57,95 · Hevea 50). Como el cliente cubre el transporte por debajo de 500€ y por encima el pedido lo absorbe, **la ganancia final está protegida**. El borrado de compare-at no toca nada de esto.
- **Destacada GENERAL para todos los productos:** generada imagen de marca (terraza costera española al atardecer, olivo + mar, fotorreal, sin muebles/personas) → `santavila_destacada_general.jpg` (File). Puesta como **imagen por defecto** del `santavila_featured` en `product.json` (live + dev + local) + copy de marca ("Hecho en España" / "Pensado para vivirse fuera"). Verificado: sale en la tumbona y en todos; **LEISA mantiene su imagen propia** por metafield. Master: `images_generated/brand/`.
- Bug del sticky cart (3 precios) era el compare-at → resuelto al borrarlo (queda 1 precio).

---

## 2026-06-22 (tarde-5) · TODO A LIVE (Destacada + tumbona publicada)

Subido todo a la tienda pública (autorizado por el dueño):
- **Destacada al tema LIVE** (`189222715716`) de forma **quirúrgica** (no se pisó el live): sección `santavila-featured.liquid` (versión metafield-aware + guard) wholesale; `product.json` → insertada la Destacada tras `santavila_product` sobre la versión del live; `index.json` → solo cambiada la imagen del featured del home a la costera (dev/live divergían en otras cosas, no se tocaron). Verificado en público: PDP de LEISA y home muestran la Destacada costera; **el guard funciona en producción** (no aparece en productos sin metafield, p. ej. la tumbona).
- **Tumbona PUBLICADA** (DRAFT→ACTIVE): cumple la regla [[santavila_publish_requires_cost_and_photo]] — coste 101 € + precio 193,95 € (margen ~48%) + 5 fotos. URL pública `santavila.com/products/tumbona-de-exterior`. Reversible a DRAFT si se quiere.
- LEISA ya era ACTIVE → su galería costera ya era pública.

**Pendiente futuro:** reconciliar divergencia dev↔live de `index.json` (escapado/`min_height`) en algún momento; decidir producción en lote.

---

## 2026-06-22 (tarde-4) · TUMBONA (2º producto) + LÍNEA ROJA de texturas (§15)

Validado el sistema en una **tipología nueva**: Tumbona Hevea "Brescia" (DRAFT, era 1-foto), en **Verano Costero**.

- **Galería (5) aplicada a la ficha** (sigue DRAFT, falta coste para publicar): packshot estudio → ambiente piscina costera (mujer reclinada, **§13.bis pasado** con un solo cuerpo: hombros ≈0,85 del ancho de 53 cm, manos correctas) → **detalle de estructura/mecanismo reclinable** → ASMR agua+sombrero → ASMR toalla+gafas+libro. Eliminada la foto real antigua.
- **Dim. reales:** 53 ancho · 136 fondo · 105 alto cm (ancla §13.bis adaptada a tumbona).
- **NUEVA LÍNEA ROJA (rol §15):** en ASMR/detalle **prohibido inventar material/textura**. El primer macro de "tejido" **fabricó un tweed grueso** que no es el sling fino real → rechazado y regenerado como **detalle fiel** (estructura+mecanismo), anclado a la **foto real** y a escala moderada. QA = recorte lado a lado contra la foto real. Memoria [[higgsfield_image_flow]] actualizada.
- **Flujo Python a prueba de erratas** para subir media (staged+POST+create+delete+reorder sin copiar firmas a mano).

**Estado:** parar y revisar (decisión del dueño) antes de producir en lote.

---

## 2026-06-22 (tarde-3) · SISTEMA VISUAL POR TEMPORADAS (marco de marca)

Decidido con el dueño el **modelo visual de toda la tienda** (rol §14):
- **Dos capas:** *backbone de producto* (packshot + ASMR) **estable** todo el año; *capa de temporada* (1 ambiente por producto + home + heroes + Destacada + social) que **rota**.
- **Eje = temporada**; el **lugar es el tema rotativo** de cada temporada, no una etiqueta fija del producto; el **tipo de producto define la escena** (craft). Cohesión por temporada + diferenciación por tipo.
- **Guardarraíl PM:** pos-1 packshot NO cambia (Google/og:image); el cambio vive en pos-2 + editorial + acento estacional ligero en un ASMR. Cadencia: 2 temporadas/año.
- **Foso:** con el flujo IA (swap de fondo) podemos refrescar todo el catálogo cada temporada; RH/Kettal (foto real) no.
- **TEMPORADA ACTIVA = "Verano Costero" (Cantábrico/Levante):** todos los productos se producen ahora en ella → tienda cohesiva. Brief en §14.5. Memorias: [[santavila_visual_season_system]], [[santavila_scale_standard]].

**Siguiente:** escalar al 2º producto con este marco + el flujo validado.

---

## 2026-06-22 (tarde-2) · GALERÍA LEISA ASMR-FIRST RECONSTRUIDA Y EN VIVO

Aplicada la receta nueva (**1 producto + 1 ambiente + 3 ASMR**) a LEISA, generando con Higgsfield bajo §13.bis.

- **Ambiente costero (recompuesto):** generado con swap de fondo desde Madrid (hereda la composición que SÍ pasa) → costa cantábrica. 4K, QA-limpio (escala + composición + anatomía + lógica de bebida). Reemplaza a la Cantabria mal compuesta.
- **ASMR (3):** café (la 05 que gustó) + **macro de material** (tejido + estructura, mar en bokeh) + **té helado** con menta/almendras (sin alcohol). Sin personas/manos → inmunes a escala. Consumible rotado.
- **Galería EN VIVO (pública):** Hero → ambiente costero → ASMR café → ASMR material → ASMR té helado (todas READY, reordenadas). Eliminadas Cantabria vieja, Madrid y Toledo de la ficha.
- **Destacada (dev):** PDP de LEISA y home actualizadas al **ambiente costero** (File `leisa_destacada_costero.jpg`; metafield + image_picker).
- **Masters locales 4K:** `images_generated/leisa/` → `02_ambiente_costero_v2.jpg`, `06_asmr_material.jpg`, `07_asmr_te_helado.jpg`.

**Flujo validado (replicable):** swap de fondo desde una toma de composición correcta = camino seguro para el ÚNICO plano con cuerpo entero; ASMR sin personas para el resto. Créditos Higgsfield: ~saldo 89→~70.

---

## 2026-06-22 (tarde) · AUDITORÍA DE ESCALA + GIRO DE RECETA A "ASMR-FIRST"

El dueño detecta que en la galería LEISA las personas leen **más grandes en Cantabria que en Madrid** respecto al asiento (línea roja §13). Se **frena** todo (nada de 2º producto, nada a vivo) y se audita.

**Auditoría rigurosa (workflow `audit-escala-leisa`, 7 agentes):** medición por imagen + comparación **lado a lado** + verificación. Resultado contraintuitivo y **honesto**:
- **Escala MÉTRICA del cuerpo = correcta en ambas** (hombros 0,75–0,80 de cojín, factor ~1,0, estatura implícita ~173 cm en las dos). El cuerpo **no** es más grande en Cantabria.
- **La diferencia real es COMPOSICIÓN/OCUPACIÓN:** Cantabria mete **2 personas juntas** que **llenan el sofá** (0 cojines libres) + postura inclinada a cámara + plano abierto → leen "enormes". Madrid: 1 persona + **1 cojín vacío** + reclinada + plano cerrado → "holgado". Viola la regla **ya existente** §13.7-B ("deja sitio para otras dos"); el fallo fue de **enforcement**, no de la herramienta. El mueble y los cuerpos son **dimensionalmente fieles** (refuerza el "100% real").
- **Fix correcto:** no encoger personas → **separar figuras (cojín visible), enderezar espalda, plano más cerrado.**

**Estándar grabado:** [`ROL_FOTOGRAFO_SENIOR.md`](ROL_FOTOGRAFO_SENIOR.md) **§13.bis** — la **doble puerta** (escala métrica + composición/ocupación), anclas verificables (cojín 60 · sillón 76 · asiento 44 · respaldo 85 · taza 8 · libro 30 · copa 22 · mano 18), protocolo, umbrales y reglas de ocupación.

**Giro de estrategia (dueño):** menos ambientes, **mucho más ASMR/detalle** (como la 05 sensorial: "hay vida", escala anclada por objetos cotidianos → inmune al problema de cuerpo entero). **Nueva receta por producto:** 1 foto de producto + 1 ambiente/escena (con check de escala obligatorio) + **2–3 ASMR**. Cantabria revertida ya del home; pendiente reconstruir galería LEISA (drop Cantabria + 2 ASMR nuevos), a confirmar receta.

---

## 2026-06-22 · DESTACADA POR PRODUCTO + BARRIDO RESPONSIVE (tema)

Cerrados dos pendientes del hito anterior, sobre el **tema dev** (`189114876228`).

**Sección "Destacada" por producto** ([`sections/santavila-featured.liquid`](../../theme/sections/santavila-featured.liquid)): ahora es **metafield-aware** vía `closest.product`. Lee `santavila.featured_image` (file_reference) + `featured_tag/eyebrow/heading/body`, con `section.settings` como _fallback_. Detalles:
- **Resolución robusta de imagen:** `feat_src = feat_img.image | default: feat_img` → sirve para `MediaImage` (metafield) **y** para `image_picker` (home), sin romper ninguno.
- **Guard `if feat_src != blank`:** la sección solo renderiza si hay imagen → aparece **solo donde hay metafield**; en productos sin foto (y en el home sin imagen) queda **oculta** en vez de mostrar una caja vacía.
- **Colocación:** insertada en [`templates/product.json`](../../theme/templates/product.json) entre `santavila_product` y `santavila_pdp_highlights` ("Por qué Santavila"), imagen a la derecha, métricas/CTAs ocultas por ahora (hasta tener colecciones).
- **LEISA:** imagen **Madrid noble** subida como _File_ (`gid://shopify/MediaImage/70834392596804`, 4096²) + copy honesto (sin inventar materiales) fijado por `metafieldsSet`. **Verificado en preview dev**: render + `srcset` + orden + eyebrow/tag/body correctos.
- ⚠️ **Decisión pendiente del dueño:** el `santavila_featured` del **home** no tiene imagen → ahora queda oculto por el guard. Decidir si darle una imagen (p. ej. Cantabria) o dejarlo oculto.

**Barrido responsive (auditoría CSS estática, sin bugs nuevos):**
- Clase del bug "Hecho en España" (`position:absolute` que pierde su ancla en móvil): **no se repite**. Los 6 `position:static` en media queries son el fix intencionado o `sticky→static` seguros (sin hijos absolutos).
- `min-width:240px` del panel de filtros ya se anula en móvil; títulos `nowrap` se truncan con `ellipsis` (no desbordan); sin anchos fijos grandes.
- Todos los grids colapsan bien en teléfono (1 col o 2 col en tarjetas/escenarios/upsell); ninguno se queda en 3–4 columnas.

**Commit:** `bbe924f` (rama `redesign`). **Siguiente:** decidir Destacada del home + **escalar imágenes a un 2º producto** con escenarios rotados (confirmar SKU; consume créditos Higgsfield).

## 2026-06-23 · GEO Sprint 0 + quick wins en theme live

Se ejecuta el arranque GEO de Santavila y se aplican los quick wins previos al Sprint 1.

**GSC / baseline:** OAuth reautorizado con `.venv/bin/python scripts/google_auth.py`; `sc-domain:santavila.com` confirmado como `siteOwner`. `SEO-BASELINE.md` actualizado: 9 clics, 630 impresiones, CTR 1,43%, posición media 15,9 (ventana 2026-05-26 → 2026-06-22). Oportunidades resumidas en `GSC-OPPORTUNITIES-2026-06-23.md`.

**Theme:** subidos por Asset API a DEV `189114876228` y LIVE `189222715716`:
- `snippets/meta-tags.liquid` — fallback de meta description para home cuando Shopify no trae `page_description`.
- `sections/santavila-collection-hero.liquid` — H1/crumb/alt visual `Sofás de exterior` para la colección `sillones-de-exterior`.

**Admin Shopify:** colección `sillones-de-exterior` actualizada de `Sofas de exterior` a `Sofás de exterior` sin cambiar handle.

**Verificación pública:** home emite meta description nueva; colección de sofás emite H1 `Sofás de exterior`. Quedan 2 labels `Sofas de exterior` en navegación (menu drawer / menu list), que vienen del menú de Shopify Admin y no del theme local; pendiente corregir en navegación si se quiere limpieza total.

**Agentic endpoints:** `llms.txt`/`agents.md` confirmados como endpoints generados por Shopify (`LlmsTxtController` / `AgentsMdController`), no editables desde theme. Informe: `GEO-AGENTIC-ENDPOINTS-REPORT.md`.

**Siguiente paso recomendado:** Sprint 1 sobre URLs con señales GSC: pérgola 250x300, sofás por medida, banco con mesa incorporada, tumbonas resina/Balliu.

---

## 2026-06-19/21 · ROL FOTÓGRAFO + GALERÍA LEISA EN VIVO (Fase 0 de imagen)

Se valida el **proyecto de imagen de producto con Higgsfield**. Piloto: **LEISA** (conjunto 3 plazas antracita).

**Rol del fotógrafo (documento maestro §0–§13):** [`ROL_FOTOGRAFO_SENIOR.md`](ROL_FOTOGRAFO_SENIOR.md) — leyes (fidelidad absoluta), pilares con specs medibles, 5 tomas, QA, prompt-recipe; §8 hiperrealismo "foto no render" + escenas de toda España + emparejamiento por paleta; §9 ASMR (consumible+aperitivo rotados, no siempre alcohol); §10 avatares regionales VIVOS (no de espaldas) + anti-fallo anatómico (multi-candidato + QA 4K); tells de IA (lógica de props/placement, peso, escena vacía sin vapor); §11 roster ~20 localizaciones de España + rotación; §12 Master QA; **§13 Proporcionalidad (línea roja)** con anclas antropométricas. Runbook: [`FLUJO_IMAGEN_PRODUCTO.md`](FLUJO_IMAGEN_PRODUCTO.md) + [`SET_GALERIA_PREMIUM.md`](SET_GALERIA_PREMIUM.md).

**Mecánica Higgsfield (validada):** `media_import_url`(foto real) → `generate_image` (nano_banana, **prompt CORTO en modo edición**) **a 1k** (2k/4k directos salen en blanco) → `upscale_image` 4K → personas en 2 pasos. A Shopify: **JPG por staged upload** (PNG 4K >20MB los rechaza la ingesta).

**Galería LEISA EN VIVO** (5×4K, escenarios ROTADOS): hero estudio · Cantabria (pareja, café) · Madrid noble (vermut) · Toledo (en reposo) · sensorial. Archivo maestro local en `images_generated/leisa/`.

**Tema:** arreglado el label **"Hecho en España"** descolocado en móvil (PDP: `position: relative` en el media query) → dev + LIVE (Asset API, verificado). IDs: DEV `189114876228` / LIVE `189222715716` [[santavila_theme_ids]].

**Pendiente:** "Destacada" por producto (metafield + Madrid) · barrido responsive · escalar a 2º producto.

---

## 2026-06-18 · AUDITORÍA DE IMÁGENES (producto ↔ imagen) — fase de revisión

Arranca el proyecto de imágenes con una auditoría en profundidad en 3 capas: estado **live** vía Admin API + **cruce determinista** archivo↔producto + **inspección visual** de 161 imágenes por agentes que las vieron. Informe completo: [`AUDITORIA_IMAGENES.md`](AUDITORIA_IMAGENES.md).

**Hallazgos clave:**
- **Asociación resuelta:** de 409 imágenes locales, 352 ya subidas (match por nombre en CDN), 45 cutouts por handle, 6 Balliu por slug; solo **6 huérfanas**.
- **El hueco es Hevea:** **87 de 115** productos con **1 sola foto** (media 1,3). Balliu sobra-cubierto (media 8). Ningún producto ACTIVO vacío (los 12 sin foto son DRAFT).
- **Calidad (161 inspeccionadas):** 43% apta para catálogo; Hevea sólida (76% apta — su problema es cantidad, no calidad); Balliu a dos velocidades; **cutouts 100% baja-res** (≈500px, archivos de trabajo); lifestyle = R&D.
- **Problemas:** 45% del material ≤800px; ~25% no encaja limpio (sobre todo fotos de detalle mal colocadas y solapamiento sets 2↔3 plazas); 4 con logo de tercero (Balliu/GUESS); fondos mezclados (sin sistema visual único).

**Entregables (solo lectura):** `auditoria_imagenes.py`, `_estado_imagenes.json`, `auditoria_imagenes_report.csv` (fila/producto), `auditoria_imagenes_orphans.csv`, `_visual_imagenes.json`.

**Pendiente / siguiente paso:** planificar 5 frentes — (1) enriquecer Hevea, (2) subir resolución, (3) estandarizar sistema visual, (4) limpiar integridad/matching, (5) ambiente de marca (enlaza con HOME pendiente). Decisión de medios por definir: alta del proveedor vs. generación IA vs. foto real.

---

## 2026-06-18 · AUDITORÍA INTEGRAL DE PRECIOS + herramienta blindada (`precios_santavila.py`)

Revisión total de precios tras la consolidación de Balliu (flat→variantes), que rompió el mapeo precio/coste. Objetivo del dueño: 100% seguro de NO vender por debajo de coste, y dejarlo preparado para cualquier cambio futuro (subida/bajada).

**Diagnóstico (verificado por 4 vías independientes + workflow adversarial):**
- **0 variantes por debajo de coste. CERO pérdidas.** La "pérdida" inicial de base-parasol-25kg (51,95€) fue **falso positivo de mi propio matcher** (le pegó el coste de la base de 25kg=54,88 cuando en realidad es la base barata: Excel `...890a4cd4` 30kg coste 27,52 / psy_G 51,95 → margen 36%). La verificación lo cazó **antes** de aplicar un fix erróneo.
- **Trampa evitada:** aplicar Col G por handle a lo bruto habría regalado cientos de € (p.ej. tirar mesas ATLANTA/JAVA 200-260×100 de 1.670/2.019€ a 1.275/1.575€, porque el Excel solo tiene la talla pequeña de ese producto). **Solo se corrige donde la talla/SKU coincide EXACTO.**
- **Único infravalorado genuino:** ALTEA 70×70 (handle `balliu-mesa-exterior-aluminio-7070-cm-1b61e6b6`) a 421,95€ cuando Col G = 480,95€ (×10 variantes tela). Decisión pendiente: subir crea incoherencia con la 80×80 (422,95€, sin fila Excel).
- **5 SKU duplicados en >1 producto** (incl. set contemporáneo 349,9€ que comparte SKU 557-010884 con el set de 2 plazas 4.679€; y 557-010147 compartido entre un set y un sofá). Decisión pendiente (borrar/recolocar SKU = irreversible, no se toca sin OK).
- El "escalonado por color" (chasis blanco más barato que prestige) es **intencionado** — son precios reales del Excel, no errores.

**Hecho:**
- `precios_santavila.py` — herramienta autoritativa: `--audit` (informe + CSV `precios_auditoria.csv`), `--set-price`/`--set-cost`/`--backfill-costs`. **Guardia anti-pérdida fail-closed** (no escribe un precio cuyo neto quede < coste; si no conoce el coste, bloquea salvo `--allow-no-cost`), **aborta con SKU duplicado**, suelo de coste conservador (MAX), matcher de coste por SKU/talla/precio-en-handle/precio-en-familia. A correr **antes de cada publicación**.
- **Backfill de costes aplicado a Shopify:** de 278 → **1.334/1.678 variantes con coste real**. Permite ver margen en Admin y blinda la guardia en vivo.
- `dump_estado_precios.py` (volcado live → `_estado_tienda.json`) + `_excel_precios.json`.

**Aplicado (con OK del dueño):**
- **ALTEA 70×70 + 80×80 → 480,95€** (×20 variantes; coherente, margen ~35%). Verificado en vivo.
- **Dedup SKU:** set contemporáneo 349,90€ (SKU 557-010884) → **DRAFT** (despublicado; era riesgo de pérdida); set 3 plazas → SKU `557-010147-SET` (separado del sofá ACAPULCO-3); mesa centro A → SKU `557-1563-B` (separado de la `-2` canónica); **borradas** las 2 copias `-2` (BRUNA silla y mesa alta 60×60), corregidos los que se quedan a Excel (89,95€/coste 55,51 y 449,90€/coste 245,33).
- Auditoría de cierre (estado vivo): **0 bajo coste, 0 infra, 0 sobre, 1 SKU dup restante** (solo 557-010884, ya DRAFT).

**Política "sin coste → no se publica" + "sin foto → no se publica" (decisión del dueño 2026-06-18):**
- **Productos enteros sin coste → DRAFT.** Despublicados los que no tienen coste en ningún sitio (1 Balliu + santavila marca propia). 2 que sí tenían coste (varía por chasis blanco/prestige: tumbona NOA, silla BIMBA) se re-activaron con su coste.
- **Variantes/tallas añadidas sin coste:** de 126, **92 recuperables** (su precio casa con un coste único de Balliu en el Excel bajo otro handle — mesas 200-260×100 a 1.670/2.019€, resina, CAPRI Ø70/Ø90, parasol acrílico…) → costeadas y mantenidas. **34 sin coste en ningún sitio → borradas** (CAPRI Ø80, parasol Ocean 200cm, etc.). Salvaguarda: nunca borrar la última variante.
- **Premisa de FOTO (dueño, no negociable):** ningún producto/variante PUBLICADO sin foto. Auditado: **0 productos ACTIVE sin foto** (los 12 sin imagen están todos en DRAFT).

**VERIFICACIÓN DURA FINAL (contra coste VIVO de Shopify, no inferido) — 1.462 variantes ACTIVE:**
`sin coste vivo: 0 ✅ · precio neto < coste: 0 ✅ · productos ACTIVE sin foto: 0 ✅` → **todo lo PUBLICADO tiene coste, foto y margen positivo** (mínimo 19,4%, mediana 35%).
- ⚠️ Esta verificación destapó un hueco que las auditorías "resoluble" ocultaban: las **10 variantes ALTEA 80×80** estaban ACTIVE a 480,95€ **sin coste** (las subí con `--allow-no-cost`). Cero riesgo de pérdida (HPL 80×80 ≈ 258€; comparable balliu 0a3ee957 a 481,95€ cuesta 258,75€). Fijado **coste provisional 258,75€** (= la 80×80 comparable, margen 35%). **PENDIENTE: confirmar el coste real de la ALTEA 80×80 con Balliu.**

**Estado de cierre: 1.642 variantes totales · 1 SKU dup (set 349,90€ en DRAFT).**

**Pendiente (dueño):** `productos_pendientes_publicar.csv` = **17 productos en BORRADOR** (3 Balliu + 14 santavila marca propia) que necesitan **coste** (15) y/o **foto** (12) para poder publicarse. + aclarar el set 349,90€ (DRAFT). Ver memoria [[pricing_audit_santavila_2026_06]].

---

## 2026-06-16 · IMÁGENES → COVER en toda la tienda (revierte product-fit)

El dueño comparó con el tema publicado y rechazó el `contain`: las bandas blancas "quedan rarísimas". **Decisión: todas las imágenes RELLENAN su cuadro (`object-fit: cover`)**, como el live. Revierte la regla "product-fit/contain" del 2026-06-12. Memoria [[santavila_images_cover]] + `GUIA §4` actualizadas.

**Cambiado `contain`→`cover` (revisión integral):**
- `santavila-components.css`: tarjetas `.sv-pcard__media` (home/colección/upsell) + `.card-gallery` (búsqueda/404). Fondo de respaldo `--bone`.
- `santavila-cart.css`: `.cart-items__media` (quitado también el `padding:5px` que dejaba borde).
- `santavila-hotspots.css`: `.sv-stl__media` (lista shop-the-look).
- `santavila-product.liquid`: galería principal `.sv-gal__slide` + miniaturas `.sv-gal__thumb`.
- **Excepción mantenida en `contain`:** lightbox/zoom de la PDP (`.sv-lightbox__img`) → al ampliar se ve el producto entero.
- Subido a STAGING #189222715716 **y** dev #189114876228 (200 en ambos). Ambiente/editorial ya estaban en cover.

---

## 2026-06-16 · BÚSQUEDA + 404 vestidos + QA de lanzamiento

Cierra los puntos "Búsqueda + 404" de los siguientes pasos. Tema renombrado a **"Santavila Theme by Ubicuo Libres Pensadores"** (dev #189114876228, rol `development`).

### Búsqueda + 404
- **404 traducido a español + tono Santavila** (`404.json`): "No encontramos esta página" · "El enlace puede estar mal… tu próximo rincón de exterior te sigue esperando" · botón "Volver a la tienda" · lista "Quizá esto te inspire".
- **Tarjetas nativas de Dwell** (`.card-gallery`, usadas SOLO en búsqueda/404/predictive — no chocan con `.sv-pcard`) vestidas **product-fit** (producto sobre blanco, sin recortar) + título serif, en `santavila-components.css`. Coherencia sin tocar la fontanería de búsqueda.

### QA de lanzamiento (verificado por API)
- ✅ Tienda EUR · santavila.com · **idioma español** (principal/publicado).
- ✅ **Email de contacto = hola@santavila.com** (destino del formulario).
- ✅ 243 productos · 6 políticas legales con contenido · todos los assets del tema presentes.
- ⚠️ **Manual (no verificable por API):** pasarela de pago activa (Ajustes→Pagos), pedido de prueba completo, que el checkbox legal no bloquee compra legítima, mensaje de prueba del formulario de contacto, pasada visual en móvil real.
- ⏳ **Antes de publicar:** imágenes reales (home/colección) + decisión naming (#4) + duplicar el tema `development` a uno permanente para publicar.

---

## 2026-06-16 · ESTADO + SIGUIENTES PASOS (snapshot de cierre)

> Punto de control. Todo lo de abajo está en la rama `redesign` y subido a `origin`. Tema dev #189114876228 (NUNCA tocar el live #188231123268).

### ✅ Hecho y verificado
- **Páginas vestidas Santavila:** Home, Colección (hero/grid/FAQ), PDP (galería 1+miniaturas, swatches color, precio por variante, barra sticky), Carrito (rediseño integral: tipografía única, alineación, resumen sticky, aceptación legal, upsell, franja confianza), **Contacto a medida** (canales + form + proyectos), Header/announcement (slider, ñ), Footer (legal).
- **Auditoría móvil completa** (5 auditores) + fixes reales + pulido. Menú hamburguesa (tipografía + pie de marca). Hotspots móvil → navegan a la ficha.
- **Redondez global** restaurada: botones pill + inputs 10px (contacto y todo).
- **Moneda España/UE**: símbolo € a la derecha (ajuste global del dueño) + sin "EUR" duplicado.
- **Confianza visible (estrategia):** franja de 4 pilares tras el hero + CTA de asesoramiento en la PDP. Datos 100% honestos.
- **Memoria** actualizada: [[santavila_strategy_docs]] (PDF de estrategia/competencia — no buscar en web), [[pricing_currency_format_eu]], [[announcement_n_tilde_font]], etc.

### ⏭️ SIGUIENTES PASOS
1. **SIGUIENTE FASE (decisión del dueño) — Dato de producto:**
   - Renombrar ~243 productos con **sistema de marca** (quitar "estilo X"/adjetivos de proveedor, "Set"→"Conjunto", "de exterior" sistemático, medidas limpias). 2 estilos propuestos (descriptivo con medida / limpio). **Plan seguro:** preview completo de los 243 + backup de títulos originales + aplicar por lotes; handle/URL y `global.title_tag` (SEO) intactos.
   - Reescribir **descripciones** hacia consultivo/concreto (hoy son de proveedor, vendor=**Hevea**).
   - **Ocultar el vendor "Hevea"** si se muestra en algún sitio (una sola voz).
2. **Búsqueda + 404** (investigado, pendiente): la búsqueda usa la tarjeta de **Dwell**, no `santavila-product-card` → incoherente. Vestir resultados + estado "sin resultados" + 404 con estilo Santavila.
3. **Menú "compra por espacio" + Proyectos/Profesionales** (estrategia: vender por escenario + canal B2B).
4. **Contacto a fondo** (iteración futura) · **Revisión global QA** antes de producción.

### 🙋 Pendiente del DUEÑO (datos, no código)
- **Nº de WhatsApp** → activa el canal en Contacto y permite enlazarlo desde el CTA de asesoría de la PDP.
- **Plazos y garantía REALES por familia** (el PDF aspira a 3-5 años / 7-10 días; hoy solo mostramos garantía legal y "según disponibilidad").
- **Imágenes reales** (home + cabeceras de colección) — escenas españolas creíbles (ático/patio/balcón), no resort.
- Configurar **Productos complementarios** en Search & Discovery (para el "Completa el conjunto" real del carrito).

---

## 2026-06-15 · CONFIANZA visible (estrategia) — franja home + CTA de asesoría en PDP

Aplicando el PDF de estrategia ([[santavila_strategy_docs]]): "la confianza es ventaja visible, no pie de página" + "CTA principal + CTA secundario para asesoramiento". Datos 100% HONESTOS (sin teléfono, garantía legal, envío deslocalizado). Aditivo, no rompe nada.

### Franja de confianza en el HOME (nueva `santavila-trust.liquid`)
- 4 pilares de la estrategia, visibles JUSTO tras el hero (posición 1 del orden): **Envío a toda España · Fabricado en España · Garantía legal · Atención personalizada**. Iconos sage, título sans + sublínea honesta. Texto FIJO (evita que se cuele un claim falso). Responsive 4→2→1 col.
- Insertado en `index.json` order: hero → **trust** → manifesto.

### CTA secundario de asesoramiento en la PDP (`santavila-product.liquid`)
- Tras el botón de compra: bloque "¿Dudas sobre medidas, materiales o tu espacio? Te asesoramos personalmente, sin compromiso." → mailto con el producto en el asunto. Activa el pilar diferencial (asesoría humana) justo donde se decide la compra.
- La PDP YA tenía el bloque de confianza (entrega/montaje/atención/garantía) — se respeta, solo se añade el CTA.

### Pendiente del dueño (para completar la estrategia, son datos, no código)
- Plazos y **garantía reales por familia** (el PDF sugiere 3-5 años como ideal; hoy solo mostramos garantía legal).
- Nº de **WhatsApp** (para activar el canal en contacto y poder enlazarlo desde el CTA de asesoría).

---

## 2026-06-15 · CONTACTO a medida (nivel top, según estrategia) + memoria del PDF

El dueño recordó que YA tenemos el PDF de estrategia/competencia (`docs/Santavila como líder…pdf`). Guardado en memoria [[santavila_strategy_docs]] para no volver a buscar en web. Clave aplicada: tono **consultivo y cálido**, **asesoría humana = pilar de marca**.

### Nueva sección `santavila-contact.liquid` (reemplaza main-page + form genérico)
- **Mantiene el texto del dueño** intacto (`{{ page.content }}`) como intro centrada (serif + lead).
- **Canales**: Email (hola@santavila.com), WhatsApp (setting `whatsapp`; oculto si vacío), Chat en directo (Shopify Inbox). Tarjetas con icono, hover, honestas. SIN teléfono (no lo tenemos).
- **Canal de Proyectos/Profesionales** (el 20% B2B que la estrategia subraya): callout "¿Un proyecto o varias piezas?" → mailto con asunto.
- **Formulario real** `{% raw %}{% form 'contact' %}{% endraw %}` (Nombre, Email, Teléfono opcional, Mensaje) con inputs redondeados (radio 10), botón pill, feedback ok/err, enlace a privacidad.
- **Atajos de ayuda**: Envíos, Devoluciones, Condiciones, Privacidad.
- Móvil: canales primero (1 toque), luego formulario. `page.contact.json` → solo `santavila_contact`.
- Settings editables: eyebrow, email, whatsapp, chat on/off. **Pendiente dueño: rellenar nº WhatsApp.**

### Nota: 422 de Shopify por `default:""` en setting de texto → se quita el default (text settings no admiten default en blanco).

---

## 2026-06-15 · HOTSPOTS móvil — el quick-add se renderizaba roto → navegar a la ficha

El dueño confirmó que en móvil, al tocar un punto, abría "una cajita modal rota abajo".

**Causa:** en móvil `product-hotspot.js` llama a `#openQuickAddModal()` (quick-add nativo de Dwell). Ese modal en `≤749px` es `position:fixed; margin:auto 0 0 0` **sin `width`** → un `<dialog>` con ancho `fit-content` que queda como una cajita abajo-izquierda.

**Fix (fiable, no a ciegas):** en `product-hotspot.js`, `handleHotspotClick` en móvil/táctil ahora **navega a la ficha del producto** (`data-product-url` del bloque, con fallback a `productLink`) en vez de abrir el modal. Es determinista y la lista "Comprar el conjunto" de abajo cubre la compra del look completo. Desktop sigue con el popover.

---

## 2026-06-15 · MÓVIL 2ª ronda — menú hamburguesa, redondez global, hotspots

Tras probar en móvil el dueño reportó: menú hamburguesa con letras gigantes y "falta info"; campos/botón de contacto sin redondez; Shop the look no se ve.

### Menú hamburguesa (drawer)
- **Letras gigantes:** Dwell ponía el 1er nivel a `var(--menu-font-2xl--size)`. Override en `santavila-header.css`: sans, 18px/500 (parent 15px, child 14px), `text-transform:none`, alto de ítem ≈52px.
- **"Falta info":** añadido **pie de marca** en `header-drawer.liquid` (`.sv-drawer-foot`): Mi cuenta · Buscar · Contacto y ayuda + 3 valores (Fabricado en España · Fácil de montar · Atención personalizada). El menú es `main-menu` (mismas 7 categorías que escritorio); con la letra corregida se ven todas.

### Redondez de marca GLOBAL (ajustes de Dwell estaban a 0)
- `button_border_radius_primary` y `_secondary`: **0 → 100** (pill). Era el default de Dwell; alguien lo había puesto a 0. Ahora **todos** los botones del tema son pill nativamente (incluido el de contacto, 404, etc.), no solo los forzados por CSS.
- `inputs_border_radius`: **0 → 10** → todos los campos de texto (contacto, newsletter, búsqueda, descuento) con la redondez de marca.
- Resuelve el feedback del contacto ("campos y botón con la redondez de siempre") y da coherencia en toda la tienda.

### Shop the look (hotspots) en móvil
- El home SÍ tiene imagen (`bolonia-xl-1.jpg`) + 3 hotspots, pero en horizontal quedaba una franja fina con los puntos amontonados (y: 20/40/52). Fix en `santavila-hotspots.css`: en ≤749px la imagen pasa a **4/5 (vertical)**. La lista de productos de abajo (1 col + "Comprar el conjunto") es la vía de compra robusta en móvil.
- **PENDIENTE de verificar en móvil real:** que al tocar un punto se abra el **quick-add** (es JS nativo de Dwell, no comprobable por CSS). Si no abre, ajustar `product-hotspot.js`.

### Confirmado bien por el dueño en móvil
Home, contacto (salvo redondez, ya corregida), colecciones y producto se ven bien. Tráfico ~95% móvil → foco máximo aquí.

---

## 2026-06-15 · AUDITORÍA MÓVIL COMPLETA (≤749px) — 5 auditores en paralelo + fixes

**Estado:** ✅ Fixes reales + pulido aplicados (10 archivos, subidos 200 + verificados idénticos). Base sólida confirmada: sin desbordamientos masivos, heroes en `svh`, rejillas que colapsan.

**Método:** 5 subagentes auditaron en paralelo el código responsive (no visual; el preview anónimo sirve el live) de: Header/announcement · Home A (hero, manifesto, scenarios, featured, product-row) · Home B (materials, spain, editorial, services, newsletter, hotspots) · PDP · Colección+Footer+Upsell.

### Fallos REALES corregidos
- **Tarjeta de producto compartida** (`santavila-components.css`): `.sv-pcard__name` 23px fijo → 19px en ≤749px (descuadraba rejillas en home/colección/upsell). `.sv-pcard__foot` → `flex-wrap:wrap` y `.sv-pcard__ship` deja de ser `nowrap` (precio + envío se solapaban en 2-col a 375px). **Un fix arregla 3 zonas.**
- **Panel de filtros de colección** (`santavila-collection-grid.liquid`): `min-width:240px` + `position:absolute left:0` anclado al chip → **scroll horizontal** cuando el chip estaba a la derecha. Fix: en ≤749px el panel se ancla a la fila completa (`.sv-facets{position:relative}`, `.sv-facet{position:static}`, panel `left:0;right:0;min-width:0`).
- **Hero home** (`santavila-hero.liquid`): breakpoint 680→749px; padding-top y mínimo del título (54→40px) reducidos para no exceder `100svh`; flecha "Descubre" oculta en móvil (solapaba los CTAs).
- **Barra sticky PDP** (`santavila-product.liquid`): `padding-bottom: env(safe-area-inset-bottom)` (home-indicator iPhone); CTA más compacto a ≤560px; **swatches 32→40px** y pills de variante ~44px de área táctil en móvil.

### Pulido aplicado
- Footer: enlaces con `padding-block` (área táctil) + 1 columna en ≤480px.
- Editorial: colapso a 1 col 620→749px. · Services: 1 col en ≤480px. · `.sv-prow__head` (scenarios + product-row): `flex-wrap:wrap`. · Hero colección: padding-top mínimo 120→92px.

### Pendiente de verificar EN TU MÓVIL (no por código)
- **Hotspots / Shop the Look:** en ≤749px el popover se oculta y el toque debe abrir el **quick-add nativo** de Dwell. Si al tocar un punto no pasa nada en móvil real, hay que ajustar el JS. Único punto potencialmente bloqueante no verificable por CSS.
- Deuda menor (no rompe): token `--ann-h` huérfano; `santavila-product.css` apunta al PDP nativo (no a `.sv-pdp`, código muerto); announcement 10.5px y truncado por elipsis (ok para los 3 textos actuales).

---

## 2026-06-15 · CARRITO — afinado (alineación de fila, hueco del resumen, raya única) + MONEDA UE

**Estado:** ✅ Implementado lo del tema. ⏳ El símbolo € a la derecha depende de un ajuste **global** que cambia el dueño a mano.

### Afinado del carrito (2ª pasada sobre feedback con captura)
- **Fila desalineada (texto arriba, no centrado con la imagen):** la imagen ocupaba 2 filas del grid y el sobrante caía en la fila del error. → **Fix:** fila a **una sola línea** (`grid-template-areas: 'media details quantity price'`), miniatura **cuadrada 96px** product-fit, `align-items: center` → todo centrado vertical con la imagen.
- **Hueco enorme sobre el panel "SANTAVILA" (derecha):** `.cart-summary__inner` tenía `grid-row: 2 / -1` (empezaba en la fila 2 del subgrid → fila del título vacía). → **Fix:** se **aplana** toda la cadena `subgrid`/`--extend` de Dwell (`.cart-summary`, `--extend`, `__inner` a `display:block`/`flex`, `grid-row:auto`), resumen pegado arriba y sticky en `.cart-page__summary`.
- **Doble raya ("raya, espacio, raya") bajo el panel:** el panel tenía borde inferior y `.cart-actions` borde superior. → **Fix:** divisor **único** = borde inferior del panel; se quita `border-top` de `.cart-actions`.

### MONEDA — formato España/UE (afecta a TODA la tienda)
- **Problema:** mostraba `€9.418,00 EUR` (símbolo a la izquierda + "EUR"). Convención correcta: **`9.418,00 €`** (símbolo a la derecha; o palabra EUR sin símbolo, nunca ambos).
- **`money_format` es global y NO editable por API** (PUT /shop.json → **406**; sin mutación GraphQL). → El dueño lo cambia en **Ajustes → Datos de la tienda → Moneda → Editar formato**:
  - HTML sin divisa: `{{amount_with_comma_separator}}&nbsp;€`
  - HTML con divisa: `{{amount_with_comma_separator}}&nbsp;EUR`
- **Lado tema (hecho):** desactivado `currency_code_enabled_cart_items` y `cart_total` en `settings_data.json` (ya estaban los de product). Así el carrito no duplica "EUR"; en cuanto se ajuste el formato global mostrará `9.418,00 €`.
- Regla guardada en memoria [[pricing_currency_format_eu]] + `GUIA_DISENO §3b`.

---

## 2026-06-15 · CARRITO — rediseño integral del sistema (tipografía + alineación + resumen)

**Estado:** ✅ Implementado. El dueño señaló (con captura) "un desastre de tipografías, tamaños y alineaciones" en `/cart`. Se rehace el sistema, no más parches.

### Causas raíz diagnosticadas (en el markup de Dwell)
- **Precios con dos tipografías:** el precio **unitario** (bajo el título) hereda `cart-primary-typography` y el de **línea** (derecha) usa `cart-secondary-typography` → dos familias del tema. → **Fix:** TODOS los importes forzados a `var(--sans)` + `tabular-nums`.
- **Texto "flotando arriba" / imagen desalineada:** la fila (`.cart-items__table-row`) usa `align-items: start` con imagen de 7.5rem. → **Fix:** en la página, `align-items: center` + columnas `92px | 1fr | auto | auto` + divisores `1px var(--line)` y ritmo `24px`.
- **Hueco enorme sobre "Descuento" (derecha):** `.cart-page__summary` usaba `subgrid` + `align-self: stretch` (se estiraba). → **Fix:** `display:block` + `align-self:start` + `position:sticky; top:20px`. Resumen pegado arriba y que sigue al hacer scroll (escala con 1 o 200 líneas).
- **Tamaños sin criterio:** jerarquía fijada → título serif 18px · variantes sans 13px muted · precio línea 16px/600 · total 27px/700 tabular.

### Añadido
- **Panel de marca** al inicio del resumen (llena el hueco que pedía el dueño): eyebrow "Santavila" + lead serif + 3 valores **honestos** (Fabricado en España · Fácil de montar en casa, sin instaladores · Atención personalizada: email, WhatsApp y chat). Oculto en el drawer.
- Resumen como **tarjeta** (`--paper-2` + borde + `--radius-media`).

### Archivos
- `assets/santavila-cart.css` — reescrito entero (sistema unificado, 8 bloques).
- `snippets/cart-summary.liquid` — panel `.sv-cart-brand` antes de `.cart-totals`.
- Subidos vía Asset API (200) + verificado local↔remoto idéntico (md5).

---

## 2026-06-15 · CARRITO — franja de confianza + upsell "Completa el conjunto"

**Estado:** ✅ Implementado. Arranca con `related`; el "completa el conjunto" real necesita config del dueño.

### Franja de confianza (cart-summary)
Bajo los botones de pago: entrega "hasta 30 días según disponibilidad", "pago 100% seguro · garantía legal", "devolución por desistimiento legal". Honesto, reduce ansiedad antes de pagar.

### Upsell (nueva sección `santavila-cart-upsell`, en /cart)
- Reemplaza el `product-list` genérico (colección "all") por productos relacionados con el producto del carrito, con la **tarjeta santavila-product-card** (product-fit).
- **Iteración 1 (fetch dinámico, descartada 2026-06-15):** usaba el componente `product-recommendations` de Dwell (fetch a `/recommendations/products` + `morphSection`). **No mostraba nada para sets/bundles**: `related` venía vacío para el "Set jardín" y el fetch JS añadía fragilidad.
- **Iteración 2 (ACTUAL, server-side robusto):** la sección recorre `cart.items.first.product.collections`, toma la primera colección no-`frontpage` con >1 producto y renderiza hasta N tarjetas (excluyendo el propio). **Sin JS, sin API → siempre se ve.** Verificado: el "Set jardín" está en `sillones-de-exterior` (88 productos) → muestra 4 sofás.
- **Para el "Completa el conjunto" REAL** (cojines/mesa/parasol para un sofá, en vez de "más de lo mismo"): configurar **Productos complementarios** en la app **Search & Discovery** (gratis de Shopify). Convierte 3–5× en carrito (investigación). Pendiente del dueño.

---

## 2026-06-15 · LEGAL — aceptación de políticas + enlaces legales

**Estado:** ✅ Implementado. Pendiente confirmación visual del dueño.

### Contexto
Por RGPD + comercio electrónico (España): el cliente debe **aceptar** privacidad + condiciones de venta antes de comprar, y las políticas deben ser **accesibles**.

### Hecho
- **Las políticas YA existen con contenido** en Shopify (Aviso legal, Privacidad, Condiciones de venta, Devoluciones, Envío, Contacto) — no se redacta nada legal aquí.
- **Checkbox obligatorio en el carrito** (`cart-summary.liquid`, página /cart + drawer): "He leído y acepto la [política de privacidad] y las [condiciones de venta]" con enlaces reales. JS (`santavila-cart.js`) **deshabilita "Finalizar compra" y el pago acelerado hasta marcarlo**. Robusto al re-render AJAX (cart:update + MutationObserver, sin IDs duplicados).
- **Enlaces legales fijos en el footer** (`sv-ft__legal`): Aviso legal · Privacidad · Condiciones · Devoluciones · Envío → URLs `/policies/...` reales.

### Límite honesto (técnico/legal)
El checkbox del TEMA cubre el flujo normal (carrito → pagar). NO es infalible al 100%: un cliente que vaya directo a `/checkout` por URL podría saltárselo, porque el **checkout de Shopify no es editable sin Shopify Plus**. Para 100% blindado: Shopify Plus (checkout UI extensions) o app de consentimiento. Recomendable validar con asesoría legal.

---

## 2026-06-14 · CARRITO — revestido con estilo Santavila

**Estado:** ✅ Capa de estilo aplicada. Falta confirmación VISUAL del dueño + (opcional) mensajes de envío/confianza y upsell.

### Hallazgo
El **carrito y el cart drawer usaban el estilo de Dwell** (no había sección ni capa Santavila). Heredaban las fuentes/colores de marca (vía tokens globales) pero el **layout/botones específicos** eran de Dwell → incoherencia con el resto.

### Hecho
- Nueva capa **`assets/santavila-cart.css`** (cargada en theme.liquid) sobre las clases de Dwell:
  - **"Finalizar compra"** → pill de marca (fondo ink, hover sage-deep), `.shopify-payment-button` pill.
  - **Totales**: titular serif, importes sans **tabular**; nota de IVA en mono.
  - **Líneas**: títulos de producto serif, precios tabular, variantes en `--ink-3`.
  - **Imágenes del carrito** → **product-fit** (contain sobre blanco), coherente con PDP/tarjetas.
  - Descuentos y botones secundarios con redondeo/tipografía de marca.
- Solo estilo; la fontanería de Dwell (cantidades, AJAX, descuentos, checkout) intacta.

### Pendiente
- Confirmación visual del dueño (página /cart + abrir el drawer).
- Opcional (mejora): mensaje de **entrega honesto** ("hasta 30 días…") + **pago seguro** en el carrito, y **upsell "completa el conjunto"** (cross-sell, convierte 3–5× en carrito).

---

## 2026-06-14 · Revisión de la COLECCIÓN

**Estado:** ✅ Auditada. Estaba casi perfecta; solo se ajustó la banda de ayuda.

### Hallazgos
- **Grid** (`santavila-collection-grid`): EXCELENTE — filtros faceted (chips + contador + price range), "Limpiar", contador de productos, **Ordenar** (sort), grid product-fit (tarjeta compartida), **"Cargar más"** (paginación), estado vacío honesto ("No hay productos… Quitar filtros"). No tocar.
- **Hero** (`santavila-collection-hero`): MUY BIEN — imagen (s.image o `collection.image`), **migas de pan** (Inicio/Colecciones/Título, bueno SEO), título, e **intro de la descripción SEO** de la colección (corta antes del FAQ). No tocar.
- **FAQ** (`santavila-collection-faq`): bien diseñada — **extrae las preguntas de `collection.description`** (`<h3>P</h3><p>R</p>`) y **NO se muestra si la colección no tiene FAQ** (degradación elegante, cero claims inventados). No tocar.

### Corregido
- **Banda de ayuda** (`.sv-cband`): CTA **"Hablar con un experto"** (sobre-promete + caía a `#`) → **"Escríbenos"** con destino real **`mailto:hola@santavila.com`**; el CTA solo se muestra si tiene enlace. Texto ya honesto ("atención personalizada, sin compromiso").

### Pendiente del dueño (datos, no técnico)
- Imagen de cada **colección** (Shopify admin → la usa el hero). · Imagen opcional de la banda. · FAQ por colección (añadir `<h3>/<p>` en la descripción) si se quiere.

---

## 2026-06-14 · Auditoría y saneamiento del HOME

**Estado:** ✅ Estructura y honestidad saneadas (2 subagentes auditaron las 11 secciones). Pendiente: imágenes del dueño ([`IMAGENES_HOME_PENDIENTES.md`](IMAGENES_HOME_PENDIENTES.md)).

### Honestidad (corregido)
- **Materiales**: fuera "Teca **FSC**", "**Anticorrosión** real", "**Cero plástico**" (greenwashing sin respaldo); intro reescrito.
- **Profesionales (B2B)**: claims no confirmados (doc técnica, packs, volumen) + CTA a `#` → **sección quitada del home** (reactivable como /profesionales si hay oferta real).
- **Destacada**: placeholder "Colección Cala" + "muestras de tejido" (no confirmado) → reconfigurada a **Sofás de exterior** (88 productos, la categoría más fuerte) con copy honesto y CTA real.

### Bugs / CTAs
- **Newsletter**: el mensaje éxito/error estaba FUERA del `{% form %}` → nunca se mostraba. Movido dentro.
- **CTAs rotos a `#`**: hero CTA2, manifiesto, "ver toda la tienda" → `/collections/all`; **4 escenarios** enlazados a su colección (Áticos→Sofás, Balcón→Sillas, Jardín→Tumbonas, Comedores→Mesas).
- **Editorial**: mantenida (habrá blog); cabecera solo si hay destino + tarjetas no-clicables hasta que existan los artículos.

### Pendiente del dueño
Imágenes de ambiente (hero, 4 escenarios, destacada, materiales, editorial) — documentado. + nº WhatsApp + envío gratis (Excel).

---

## 2026-06-14 · Shop the Look — mejoras de conversión (investigación aplicada)

**Estado:** ✅ Implementadas las 2 de mayor impacto (tras investigar competidores — ver [`INVESTIGACION_SHOP_THE_LOOK.md`](INVESTIGACION_SHOP_THE_LOOK.md)).

### Qué se construyó (en `sections/product-hotspots.liquid` + `santavila-hotspots.css`)
1. **Lista de productos del look** bajo la imagen (numerada, reutiliza los mismos productos de los puntos): foto product-fit + nombre serif + precio real. Garantiza que el 100% vea/compre las piezas aunque no descubra los puntos (clave en móvil). Grid responsive (1 col en móvil).
2. **Botón "Comprar el conjunto completo"**: JS recoge los `selected_or_first_available_variant.id` de todos los productos disponibles del look y hace `POST /cart/add.js` con todos → redirige a /cart. Palanca de AOV (benchmarks +15–39%).

### Técnico
- Itera `section.blocks | where: 'type', '_hotspot-product'` para la lista y los IDs del bundle. Solo estilo/markup Santavila; la fontanería de hotspots de Dwell intacta.
- Validado (Liquid+JS+CSS+schema), Asset API 200, dev == disco.

### Pendiente (Tier 1/2 restante, si se quiere)
- Variantes en botones dentro del quick-add · precio tachado en popover · puntos numerados vinculados a la lista · página dedicada "Ambientes" por escenario · lazy-load/WebP.

---

## 2026-06-14 · Shop the Look (hotspots) — revestido + activado

**Estado:** ✅ Disponible en cualquier página + demo clonada en el home del dev.

### Qué se hizo (petición dueño)
- Revisada la función nativa de Dwell ya presente en el tema: `sections/product-hotspots.liquid`, `blocks/_hotspot-product.liquid`, `assets/product-hotspot.js`. Atributos documentados en [`GUIA_DISENO.md`](GUIA_DISENO.md) §8.
  - Sección: imagen de ambiente, ancho/alto, overlay, `hotspot_color`/`bullseye_color`, color_scheme, tipografía popover.
  - Bloque por punto: `product` + `x-position`/`y-position` (0–100 %). Popover con foto + precio real + quick-add. Desktop popover / móvil quick-add modal.
- **Revestimiento Santavila** `assets/santavila-hotspots.css` (cargado en theme.liquid): popover tarjeta papel + redondeo + sombra, título serif, precio sans tabular, punto con pulso sage. Solo estilo; fontanería intacta.
- **Clonado el del live** (`bolonia-xl-1.jpg` + 3 productos: sofá 3 plazas, set jardín, mesa de centro) al **home del dev** tras "Escenarios" (id `santavila_shop_the_look`).

### Cómo reutilizarlo
Añadir la sección "Shop the Look" en cualquier página desde el editor → elegir imagen de ambiente → añadir bloques de producto y colocar cada punto (x/y) sobre su producto.

### Verificación
Asset API 200 (css/theme.liquid/index.json); re-pull confirma sección + css en remoto.

---

## 2026-06-14 · Auditoría de coherencia (todas las páginas) + GUÍA DE DISEÑO

**Estado:** ✅ Auditoría hecha, claims corregidos y guía documentada ([`GUIA_DISENO.md`](GUIA_DISENO.md)).

### Qué se revisó (home, colección, contacto, PDP)
- **Honestidad:** NO hay reseñas/prensa/testimonios falsos en home ni colección (limpio). Corregido:
  - Home `santavila_services` s4: "**Teléfono** y WhatsApp" → "**Email, WhatsApp y chat**".
  - `santavila-spain` default: "en cada pieza indicamos la provincia de fabricación / proveedores verificados" → "Diseño y fabricación en España, con proveedores nacionales…". ⚠️ La **lista de 5 provincias** del home sigue: PENDIENTE confirmar con el dueño cuáles son reales.
  - `santavila-services` schema: etiqueta de icono "Asesoría" → "Atención".
- **Anchos:** coherentes — todas las secciones usan `.sv-container`; los `max-width` que hay son en `ch` (legibilidad de texto), no estrechan rejillas. (El de los sellos ya se quitó.)
- **Imágenes:** ambiente = `cover` (OK); **tarjetas de producto = `cover`** (recortan) → incoherente con el product-fit de la PDP. PENDIENTE de decisión del dueño aplicar `contain` a las tarjetas.

### Entregable
- **`GUIA_DISENO.md`**: estándares vivos (honestidad, tono, anchos, imágenes producto/ambiente, PDP, swatches, precio, tokens, animaciones, operativa). Referencia para no desviarse.

### Pendiente (dueño)
- Provincias reales de fabricación · aplicar contain a tarjetas de producto (sí/no) · nº WhatsApp · envío gratis (Excel).

---

## 2026-06-14 · PDP — alineación DEFINITIVA: contain + stretch

**Estado:** ✅ Aplicado y sincronizado.

### Clave que faltaba (feedback dueño)
La imagen debe ser **PRODUCT-FIT (no recortar por los lados)** Y estar alineada con la columna. El intento previo usó `object-fit: cover` (recorta/amplía → mesa gigante). La combinación correcta es **`contain` + `stretch`**:
- `align-items: stretch` + `.sv-pdp__gallery` flex + `.sv-gal` `flex:1` + stage/slide `height:100%` → el contenedor se iguala a la altura de la columna (alineación total).
- **`object-fit: contain`** → la foto se ve **completa, nunca recortada**.
- Fondo del visor `#fff` (las fotos de producto son sobre blanco → se funden).
- Quitado el hover-zoom (recortaba, contradecía el product-fit). Móvil: proporción natural.

### Efecto secundario conocido
Con columna muy alta + foto muy horizontal (ambiente), puede quedar banda blanca arriba/abajo. Aceptable (prioridad: no recortar). Si molesta, opciones: limitar altura o fondo por tipo de foto.

---

## 2026-06-14 · PDP — alineación foto↔columna + nota precio "lento al inicio"

**Estado:** ✅ Alineación aplicada y sincronizada. Precio lento = hidratación/preview (no es bug).

### Alineación (feedback dueño: la foto queda más corta que la columna de compra)
- `.sv-pdp__grid` → `align-items: stretch` + `1.3fr 1fr`; `.sv-pdp__gallery` flex column; `.sv-gal` `flex:1`; `.sv-gal__stage` y `.sv-gal__slide.is-active` a `height:100%` (object-fit cover) → la foto principal **se estira a la altura exacta de la columna de compra**. En móvil se resetea a aspect-ratio natural.
- Nota: en productos con columna muy corta la foto podría quedar baja; revisar si aparece algún caso.

### Precio "cacheado/lento las primeras veces" (diagnóstico)
- NO es un bug ni hay caché que limpiar. Causas: (1) **hidratación** de los web components (variant-picker / product-price cargan como módulos con prioridad baja; hasta que hidratan, los primeros clics solo marcan el radio); (2) el **preview** `?preview_theme_id` va al origen sin caché de CDN → cada Section Rendering tarda más que en producción.
- En el tema publicado será notablemente más fluido. Mejora opcional posible: actualización de precio client-side instantánea (sin esperar al fetch) — pendiente de decisión (añade complejidad).

---

## 2026-06-13 · PDP — VALIDACIÓN de precio por variante (crítico)

**Estado:** ✅ Validado (datos + mecanismo + E2E). Bug de la sticky bar corregido. Falta confirmación visual del dueño.

### Por qué (petición dueño)
"Asegúrate de que la variante tiene el precio correcto; no vender a precio incorrecto."

### Hallazgos
- **43 de 243 productos tienen precio VARIABLE por variante** (rangos grandes: una mesa 478,95 €→945 €; otra 1.575 €→2.019 €). El riesgo es real, no teórico.
- **Mecanismo Dwell (confirmado por código):** el variant-picker dispara `variant:update` (bubbles) → el bloque `product-price` lo escucha en su `.shopify-section` y reemplaza `[ref="priceContainer"]` buscando `product-price[data-block-id=…]` en el HTML re-fetcheado. En la PDP custom, price y variant-picker están en la **misma** `.shopify-section` con id de bloque consistente → **se actualiza correctamente**.
- **E2E (datos reales):** pedir `?variant=ID` devuelve el precio EXACTO de esa variante (478,95 / 945 / 181,95 / 315,95 — todos OK).

### Bug encontrado y corregido
- La **barra sticky** tenía el precio en Liquid (estático = primera variante) → en productos de precio variable habría mostrado un precio engañoso al cambiar de variante. **Fix:** JS escucha `variant:update` en la sección y clona el precio real del bloque principal a la sticky (también al cargar). 

### Verificación
Liquid + JSON + balance JS/CSS OK; Asset API 200; dev == disco.

### Pendiente
- Confirmación VISUAL del dueño en un producto de precio variable (cambiar tamaño y ver precio + sticky).

---

## 2026-06-12 · PDP — swatches de color LIMPIOS + ocultar "retiro"

**Estado:** ✅ Aplicado y sincronizado (dev == disco).

### Feedback dueño (captura): "muchos círculos queda feo / horrible" + "¿qué es el retiro?"
- **Color**: los círculos dentro de botones de texto quedaban recargados. **HALLAZGO técnico:** la Admin API NO permite asignar `swatch.color` por mutation (no existe el campo en `OptionValueUpdateInput` en 2024-10/2025-01/04/07; solo `linkedMetafieldValue`). Los swatches nativos se gestionan en **Configuración → Swatches** (global, admite **foto real de tela**) o vía metaobjects+linkedMetafield (complejo, por producto).
- **Solución entregada (tema):** swatches **LIMPIOS** = el botón ES el círculo de color (oculto texto y pill), nombre del color elegido junto al título (JS `.sv-sw-name`, event-delegation robusto a re-render) + tooltip `title`. Mapa de color por nombre (orientativo). Visualmente como la nativa.
- **"El retiro no está disponible"** = aviso de recogida en tienda (pickup) de Dwell. Oculto vía CSS (`pickup-availability-component`, `[class*="pickup-availability"]`) — Santavila es envío, no recogida.

### Límite / nota
- Mapa de color cubre los nombres de Balliu; un valor sin color cae a círculo `--bone` (productos solo-color OK; si hubiera tallas, revisar).
- **Fidelidad real de color** = Configuración → Swatches con las fotos/hex reales de las telas Balliu (global, 1 vez). Pendiente de las telas reales del dueño.

### Verificación
Liquid + JSON + balance JS/CSS OK; Asset API 200; re-pull diff = dev == disco.

---

## 2026-06-12 · PDP — feedback (captura): galería alineada + sellos humanos + color

**Estado:** ✅ Aplicado y sincronizado (dev == disco). Color = solución de tema (orientativa); fidelidad real pendiente.

### Feedback del dueño (con capturas) y solución
1. **Galería desalineada** (la foto principal más corta que la columna; las miniaturas sobresalían) → **rail de miniaturas en `position:absolute` con `top/bottom:0`**, igualado a la altura exacta de la foto principal; scroll interno si hay muchas (nunca sobresale). Móvil: rail horizontal debajo.
2. **Sellos "parecen muy IA"** → reducidos de **6 a 3** (Hecho en España · Garantía legal · Detrás hay personas) con **copy humano**, título "Compra con tranquilidad" sin eyebrow. Rejilla centrada (max-width 1040).
3. **Color en botones de texto** (no convertía; el dueño quiere swatches como Sklum) → Dwell solo pinta swatch si el valor tiene `swatch.color` (dato de Shopify, ausente). Solución inmediata: **mapa de color en el tema** (`:has(input[value="…"])` → círculo de color antes del nombre) + `variant_style: buttons`. Seguro: valor sin mapa → círculo 0px (no se ve).

### Honestidad / límites
- Los colores del mapa son **ORIENTATIVOS** (aproximados por nombre). Fidelidad 100% = imágenes/hex reales de las telas Balliu cargadas como **swatches nativos de Shopify** (Settings → Swatches) — pendiente, idealmente con las fichas reales de tela.
- El mapa cubre los nombres vistos (Balliu); otros productos con otros nombres degradan a texto sin romper.

### Verificación
Liquid + JSON válidos; subida Asset API (200×3); re-pull diff = dev idéntico a disco.

### Pendiente
- **Colores fieles** (telas reales) · importe envío gratis (Excel) · nº WhatsApp.

---

## 2026-06-12 · PDP — feedback dueño: galería 1-foto + recorte + pago informativo

**Estado:** ✅ Aplicado y sincronizado (dev == disco). Pendiente SOLO de colores (esperando captura del dueño).

### Feedback del dueño y decisiones
- **Galería interminable** (apilaba las 10 fotos en grid) → **visor de 1 foto principal grande + miniaturas que la cambian** (clic) + lightbox para ampliar + carga diferida. Se elimina el modelo grid/mosaico y el setting `gallery_columns`.
- **PDP demasiado larga/"interminable y fea"** → recortada a lo esencial: **producto → Por qué Santavila (highlights) → Confianza (sellos)**. Quitadas del template (siguen disponibles como presets reactivables): promise, emocional, servicios/usps (duplicaba sellos), acordeones, recomendaciones.
- **"Más opciones de pago" llevaba directo a comprar** → eliminado el bloque `accelerated-checkout` (dynamic checkout). En su lugar, **collapse informativo** "Métodos de pago aceptados" con los iconos reales (`payment_type_svg_tag`) + texto "pago 100% seguro". NOTA: esto también quita los botones tipo Shop Pay (suben conversión) — reactivar si el dueño los quiere.
- Producto de 1 foto: validado por el dueño (bien).

### Técnico
- Shopify exige que toda sección de `sections` esté en `order` (422 si no) → las secciones recortadas se ELIMINAN del template (no basta sacarlas del order).
- JS galería: miniatura → `setActive` (toggle `.is-active` en slide+thumb); se retira el IntersectionObserver de scroll. Lightbox intacto.
- Validado (Liquid+JSON), subido Asset API (200), re-pull diff = dev idéntico a disco.

### Pendiente
- **Colores** (esperando captura del dueño) · importe envío gratis · nº WhatsApp.

---

## 2026-06-12 · PDP nivel-10 — CIERRE (reveals + variant-picker + tipografía)

**Estado:** ✅ Terminado, validado y sincronizado (re-pull + diff = dev idéntico a disco). PDP nivel-10 cerrada.

### Qué se añadió (todo seguro y degradable)
- **Reveals al scroll (CSS PURO)** en `santavila-components.css`: `@keyframes sv-rise-in` + `animation-timeline: view()`, envuelto en `@supports (animation-timeline: view())` y `prefers-reduced-motion: no-preference`. Aplica a bloques de contenido (promise, highlights items/feats, emocional, sellos, acordeones, servicios). **Sin soporte o con reduced-motion → contenido visible normal; nunca depende de JS.**
- **Variant-picker**: dropdowns con tipografía de marca (`--sans`), radio 12px y altura 48px. Selectores defensivos (no rompen si la estructura difiere).
- **Tipografía fina**: `text-wrap: balance` en el H1 del producto.

### Verificación
Balance Liquid + schema JSON OK; llaves CSS balanceadas (44=44); subida Asset API (200×2); `diff -rq` dev vs disco = idéntico salvo triviales (markets.json, orden de claves index.json).

### Enlace de revisión (dueño, logueado en admin)
- Editor: `https://mueblesexterior.myshopify.com/admin/themes/189114876228/editor`
- PDP directa (10 fotos): `https://santavila.com/products/balliu-silla-exterior-con-brazos-aluminio-estilo-elegante-56-cm-eaf4a34a?preview_theme_id=189114876228`

### Pendiente (datos del negocio, no técnico)
- Importe envío gratis (Excel de costes) · nº de WhatsApp.

---

## 2026-06-12 · Auditoría nivel-10 PDP (2/2): estética + conversión

**Estado:** ✅ Aplicado, validado y sincronizado en dev (re-pull + diff = idéntico a disco). Revisión íntegra OK.

### Mejoras aplicadas (todas seguras: hover/spacing/jerarquía; sin JS frágil ni animaciones que oculten contenido)
- **Galería:**
  - Zoom suave al hover sobre la foto (scale 1.045, solo `hover:hover`).
  - Indicador "ampliar" (lupa) en la esquina de cada imagen ampliable (`:has()` + data-uri SVG; degrada sin romper si el navegador no soporta `:has`).
  - **Mosaico editorial**: la última foto impar ocupa el ancho completo en el stage 2-up (clase `sv-gal--grid`, solo desktop). `gallery_columns` ahora se castea a int (`| plus: 0`).
- **Columna de compra:**
  - Precio con `tabular-nums` (cifras alineadas).
  - CTA add-to-cart: sombra al hover + micro-scale en `:active`.
  - Barra sticky: sombra superior para despegarla del contenido.
- **Confianza (sellos):** elevación sutil al hover (borde sage + translateY).
- **Highlights:** hover-zoom en la imagen, coherente con galería y cards de home.

### Decisión consciente (no romper)
NO se añadieron animaciones de entrada por scroll que pongan el contenido en `opacity:0` dependiendo de JS (violaría "contenido visible sin JS" y es lo más propenso a romperse). Si se quiere ese nivel de "wow", la vía segura es scroll-driven CSS puro (`animation-timeline: view()`), que degrada a contenido visible — pendiente de decisión del dueño.

### Verificación
Balance Liquid + schema JSON OK en los 3 archivos; subida por Asset API (200); re-pull + `diff -rq` confirma dev == disco salvo trivialidades (markets.json, orden de claves en index.json).

### Pendiente
- Importe envío gratis (del Excel de costes) y nº de WhatsApp.
- Si el dueño lo quiere: reveals scroll-driven CSS-puras; pulido del variant-picker de Dwell.

---

## 2026-06-12 · Auditoría nivel-10 PDP (1/2): saneamiento de claims falsos

**Estado:** ✅ Aplicado y subido a dev (Asset API, 200). Pendiente: 2 datos del dueño (importe envío gratis, contactos) y mejoras estéticas (parte 2).

### Por qué (la prioridad real del nivel-10)
La PDP estaba llena de **afirmaciones inventadas** que chocan con la regla de no falsear nada y con riesgo legal (reseñas/prensa falsas = publicidad engañosa). Antes de pulir estética, había que sanear. Ver [[santavila_facts]].

### Decisiones del dueño (2026-06-12)
- **Atención:** email, **WhatsApp** y **chat (Shopify Inbox, se activará)**. NO teléfono.
- **Envío:** gratis **desde un importe** (umbral pendiente de confirmar). Mientras tanto, solo se afirma el plazo.
- **Reseñas:** sin reales aún → fuera nombres ficticios, estrellas y "Verificada". Prueba social genérica/honesta.
- **Prensa:** sustituir medios inventados por **sellos reales**.

### Qué se saneó
- **Cabecera PDP:** eliminado el rating de estrellas inventado (bloque `review` fuera de la cabecera y del `product.json`). Trust row: envío sin "lo gestionamos nosotros" (es deslocalizado), atención por "email, WhatsApp y chat".
- **Emocional:** eliminada la reseña ficticia (Marta G.); reconvertida a statement de marca a pantalla completa + texto de apoyo. 100% honesto.
- **Social → reescrita como "Confianza":** fuera prensa inventada (El País/AD/Elle Decor…), testimonios ficticios y UGC vacío. Ahora 6 **sellos reales** (Hecho en España, Pago seguro, Garantía legal, Devolución legal, Atención personalizada, Fácil de montar) + bloque "Qué incluye" sin nº de bultos inventado.
- **Servicios + Acordeones (`.liquid` y `product.json`):** envío "deslocalizado (proveedor logístico externo)", quitado "Envío gratis a península", "asesoría"→"atención personalizada", teléfono→email/WhatsApp/chat.

### Vía técnica
Subida **archivo por archivo vía Asset API** (no `--only`), con validación previa de balance Liquid + schema JSON. Lección [[shopify_push_path_trap]].

### Pendiente (para cerrar honestidad)
- **Importe del envío gratis** (umbral €) → para añadir el claim "envío gratis desde X".
- **Email de contacto + número/enlace de WhatsApp** → para enlazar la atención.
- Parte 2: mejoras estéticas/conversión nivel-10 (jerarquía, galería, microinteracciones).

---

## 2026-06-12 · 🚨 INCIDENCIA: PDP "sin producto" — 5 archivos nunca llegaron al tema dev

**Estado:** ✅ Resuelto. Causa raíz encontrada y archivos re-subidos vía Asset API (todos 200).

### Síntoma (dueño)
"Te has cargado el announcement y cuando entras en una página de producto no se ve el producto."

### Causa raíz (la importante)
El tema vive en **`theme/`**, no en la raíz del repo. Hice los `shopify theme push --only ...` **desde la raíz, sin `--path theme`**. El CLI avisó "doesn't seem like you're running this command in a theme directory", resolvió `sections/...` contra la raíz (no existen ahí), **subió 0 archivos y aun así imprimió "pushed successfully"**.
Consecuencia: el tema dev #189114876228 quedó **sin 5 archivos** (404 confirmado vía Asset API):
`sections/santavila-product.liquid`, `sections/header-announcements.liquid`, `sections/header-group.json`, `assets/santavila-header.css`, `assets/santavila-product.css`.
Como `templates/product.json` apunta a `santavila-product` y **el archivo de la sección no existía → la PDP se renderizaba vacía** ("no se ve el producto"). El announcement, igual.

### Diagnóstico ejecutado
- `shopify theme pull --path /tmp/devtheme` + `diff -rq` → reveló los archivos disk-only.
- Asset API `GET assets.json?asset[key]=...` → 404 en los 5; 200 en santavila-tokens.css (ese sí estaba).
- Confirmado que el preview anónimo (`?preview_theme_id=`) **siempre sirve el tema live**, no el dev → no sirve para verificar; hay que mirar vía Asset API / editor.

### Solución
- Subidos los 5 archivos vía **Asset API (PUT)**, leyendo de `theme/…` (determinista). Verificado 200 en los 5.
- Re-pull + `diff -rq`: remoto == disco salvo trivialidades (`config/markets.json` y orden de claves en `index.json` — sin efecto en render).
- Validado: Liquid de la PDP balanceado (if 14/14, for 3/3, case 1/1, unless 1/1) y schema JSON válido.

### Lección (memoria [[shopify_push_path_trap]])
`push`/`pull`/`dev` SIEMPRE con `--path theme`. Nunca fiarse del "success": verificar existencia real vía Asset API.

---

## 2026-06-12 · Fix galería 1-imagen + announcement SLIDER (ñ resuelta)

**Estado:** ✅ Aplicado y subido a dev theme #189114876228 (push token, theme dev parado).

### Qué se ejecutó (feedback dueño con captura)
- **Galería adaptativa por nº de fotos** (`product.media.size`): si el producto tiene **1 sola imagen** → `.sv-gal--single` (sin rail de miniaturas, 1 columna, slide cuadrado a ancho completo). Arregla la foto "partida en dos / a media anchura con hueco" que se veía en productos de 1 imagen. Con ≥2 fotos sigue el rail + columnas (`gallery_columns`).
- **Announcement convertido en SLIDER** de 3 mensajes que rotan (auto-play nativo de Dwell, `blocks.size > 1`, speed 4s):
  1. `FABRICADO EN ESPAÑA` → 2. `FÁCIL DE MONTAR EN CASA` → 3. `ATENCIÓN PERSONALIZADA` → vuelve a empezar.
- **Flechas chevron de Dwell ocultas** (`slideshow-arrows`/`.slideshow-control { display:none }`): rota solo, sin controles; slides a ancho completo y centrados.

### Cómo se resolvió la "ñ" (España sin ñ → "ESPANA")
- Causa raíz: el `text-transform: uppercase` sobre la fuente mono se comía la Ñ.
- Fix: el texto se escribe **ya en mayúsculas con Ñ explícita** (U+00D1) y el bloque va con **`case: none`** → no hay `text-transform`, el carácter Ñ se pasa tal cual a la fuente y se renderiza. Mantiene el look uppercase del README sin el bug.
- Bonus: cada mensaje es corto → entra en **una sola línea** (con `nowrap` + elipsis de respaldo). Resuelve el salto a 2 líneas.

### Decisión de copy
- Se simplificó "Atención personalizada para tu terraza" → **"ATENCIÓN PERSONALIZADA"** (el dueño dijo "con atención personalizada sobra"). Sin claims inventados — ver [[santavila_facts]].

### Pendiente
- Confirmación visual del dueño del slider + galería 1-imagen.

---

## 2026-06-12 · PDP nivel-10 — galería bespoke + sticky qty

**Estado:** ✅ Construida, schema-válida y en dev theme (push token + verificación API). Falta confirmación VISUAL del dueño (theme dev se atascó).

### Qué se ejecutó (feedback dueño: Zara Home/Sklum/Westwing)
- **Galería bespoke** (`product.media`): rail vertical de miniaturas (clic→scroll+activo), **stage 2 fotos por fila** (setting `gallery_columns`), vídeo soportado. Reemplaza la galería de Dwell (perdemos su auto-sync por variante; aceptado).
- **Lightbox full-screen** (prev/next, contador, teclado, clic-fuera) → arregla el zoom "fuera de contexto".
- **Sticky add-to-cart con stepper de cantidad**: setea la cantidad real del form de Dwell antes de proxy-clicar el add. Carrito intacto.

### Hallazgos / incidencias
- `range` de Shopify exige **≥3 valores** (min/max/step) → para 1–2 usar `select`.
- **theme dev se atasca con su fichero `.tmp` al guardar rápido** ("contains illegal characters" / 500). Solución: parar theme dev + `theme push` por token (estable). Confirmado en memoria [[shopify_two_auth_rails]].

### Pendiente
- Confirmación visual del dueño (re-activar theme dev OAuth o revisar shareable link).
- Specs metafields + reseñas (app) con su OK.

---

## 2026-06-12 · PDP nivel-10 — pulido UI (tags, guía medidas, sticky bar)

**Estado:** ✅ Pulido UI aplicado y verificado en render local.

### Qué se ejecutó
- **Tags de galería** honestos (Hecho en España, badge metafield, "Pocas unidades" si inventory<=6).
- **Guía de medidas (modal `<dialog>`)** con setting richtext `size_guide`; enlace bajo variantes; cierre botón/fuera/Esc.
- **Sticky add-to-cart bar** propio (thumb+nombre+precio+CTA) que **proxy-clica el add-to-cart real de Dwell** (al perder de vista la buy-box vía IntersectionObserver). Carrito intacto.

### Pendiente (con tu OK / apps)
- Specs estructuradas → metafields `santavila.*` (toca productos).
- Reseñas reales → app (Judge.me).
- Galería rail+stage 100% fiel (miniatura vídeo, contador) — opcional.

---

## 2026-06-12 · PDP nivel-10 — sección de producto bespoke (validada)

**Estado:** 🔄 Foundation validada (carrito vivo). Sigue el pulido de conversión.
**Decisión dueño:** buy-box bespoke máximo techo. Referencias: Sklum, Zara Home, Westwing (Westwing analizado vía WebFetch; los otros 403 bot).

### Hallazgo clave (desbloquea todo)
- Una **sección propia** puede reusar los bloques reales de Dwell con `{%- content_for 'block', type: 'X', id: 'Y', closest.product: closest.product -%}` (galería, review, price, variant-picker, buy-buttons). → maquetado 100% propio + carrito/variantes/Shop Pay intactos. Los ids del content_for deben existir como bloques en product.json. Verificado: HTTP 200, carrito vivo.

### Qué se ejecutó
- `sections/santavila-product.liquid`: columna de compra bespoke (rating, H1 serif, USP metafield, precio grande+IVA, escasez real por inventory, trust row honesto, iconos de pago reales) + bloques Dwell por content_for. product.json: `main` → `santavila_product`.

### Síntesis de conversión (referencias)
- Above-the-fold que vende: precio prominente, swatches visibles, escasez real, plazo claro, add-to-cart enorme, trust + iconos de pago, atención personalizada. Specs estructuradas (metafields, pendiente). Prueba social (reseñas/app, pendiente).

### Siguiente (pulido nivel-10)
- Galería rail+stage fiel (tags, zoom, contador) · specs estructuradas (metafields `santavila.*`) · reseñas reales (app) · micro-UX · guía de medidas modal · sticky bar afinado.

---

## 2026-06-12 · Limpieza de claims falsos + espaciado (feedback dueño)

**Estado:** ✅ Corregido y verificado en render local.

### Qué se ejecutó
- **CRÍTICO — claims inventados eliminados de TODO el tema** (announcement, home services, PDP buy column + USPs + acordeones, featured, collection band): "enviado en 24h", "7–10 días", "30 días de prueba en casa", "SeQura / a plazos", "garantía 3/5 años", "asesoría humana".
- **Hechos reales (dueño 2026-06-12):** envío **deslocalizado** (un tercero lo gestiona), recepción **3–5 días** laborables península. Sin prueba 30 días. Sin financiación confirmada. Garantía → "garantía legal" (sin años inventados). "Asesoría humana" → **"Atención personalizada"**. Guardado en memoria `santavila_facts` como regla DURA.
- **Espaciado apretado:** `.sv-section` padding-block `clamp(64,10vw,150)` → `clamp(40,5vw,76)` (el dueño veía demasiado hueco en blanco entre secciones).

### Decisiones pendientes / a confirmar
- **Conflicto de plazo de envío:** el dueño dice 3–5 días; `Agents-IA/plan_santavila.md` decía "hasta 30 días según proveedor". Confirmar cuál es canónico.
- **Casing** (mayúsculas/minúsculas): el dueño nota mezcla; revisar con ejemplos concretos.

### Siguiente
- Pase nivel-10 de la PDP (referencia Sklum del dueño): conversión, cercanía a la venta, columna de compra bespoke.

---

## 2026-06-12 · Fase 8 — PDP completa (estructura + contenido)

**Estado:** ✅ Estructura completa y verificada en render local (HTTP 200, carrito intacto). Falta pase de calidad "nivel-10" (lo hará el dueño con referencias tipo Sklum).

### Qué se ejecutó
- Buy column: reordenada al README (rating→H1→precio→IVA/BNPL→variantes→add-to-cart→risk-remover) reusando bloques de Dwell + text blocks de valor.
- Secciones bespoke: `santavila-pdp-promise`, `-highlights` (3 beneficios + 3 características), `-emotional` (sage-900 + review), `-accordions` (medidas/envío/devoluciones/FAQ), `-social` (prensa + 3 testimonios + UGC + qué incluye). Company USPs reusando `santavila-services`. Related = product-recommendations de Dwell.

### Hallazgos clave
- **El `text` block de Dwell es richtext sanitizado**: elimina `class`, `<div>`, `<span>` y Liquid al inicio. → No sirve para chips/USP con clases. Pendiente nivel-10: columna de compra bespoke propia.
- **NO mezclar `theme dev` (OAuth) con `theme push` (token)** sobre el mismo dev theme: chocan y theme dev muestra "Failed to Upload" (500). Con theme dev activo, sincronizar SOLO guardando archivos (hot-reload).

### Siguiente
- **Pase nivel-10 de la PDP** (cercanía a la venta, conversión, referencias del dueño): columna de compra bespoke (USP, BNPL real, chips, guía de medidas modal, sticky bar afinado), galería rail+stage fiel, micro-UX.

---

## 2026-06-12 · Fase 8a (pase 1) — PDP restyle sobre Dwell

**Estado:** 🔄 En curso (primer pase aplicado y verificado en render local).
**Arquitectura (confirmada por el dueño):** reestilizar `product-information` de Dwell (galería + columna de compra con su carrito/variantes/Shop Pay/sticky-bar nativos) + bloques bespoke + galería/contenido a medida. NO hand-roll del form.

### Qué se ejecutó
- Reconocimiento: Dwell trae todo el core funcionando (gallery carousel+thumbnails, `product-details` sticky, `product-form-component`, add-to-cart, y **sticky-add-to-cart bar nativo**). Clases reales mapeadas.
- `assets/santavila-product.css`: H1 serif, precio prominente, add-to-cart pill ≥56px, swatches 44px, media redondeada (--radius-media), sticky bar en papel+blur.
- `product.json`: galería rail vertical + media_radius 14; título serif.

### Siguiente
- 8a (sig): bloques bespoke en la columna (USP 1 línea, línea BNPL SeQura, "IVA incluido · envío gratis", risk-remover "30 días", chips USP).
- 8b: promise + beneficios + características + emocional + review. 8c: acordeones (medidas/specs, envío, devoluciones, FAQ) + guía de medidas. 8d: social proof + related + sticky bar afinado.
- Recordatorio: sin montaje a domicilio.

---

## 2026-06-12 · Patrón de altura de hero (token --hero-h)

**Estado:** ✅ Aplicado y verificado en render local.

### Qué se ejecutó (feedback del dueño)
- Heroes con altura inconsistente (home 100svh, colección 56vh). Definido patrón común por **token**: `--hero-h: 100svh` (pantalla completa) y `--hero-h-secondary: 80svh` (casi completa, deja asomar el grid). `svh` = estable en móvil.
- Home usa `--hero-h`; colección usa `--hero-h-secondary`. Selector "Pantalla completa / Casi completa" por instancia. Decisión del dueño: home entera + colección casi entera.

### Siguiente
- Más revisión visual de la tienda con el dueño; luego Fase 8 (PDP).

---

## 2026-06-12 · Colección — fix hero + FAQ bespoke (full-width + JSON-LD)

**Estado:** ✅ Aplicado y verificado en render local (theme dev OAuth activo).

### Qué se ejecutó (feedback del dueño)
- **Hero volcaba toda la `collection.description`** (intro + `<h2>Preguntas frecuentes</h2>` + FAQ) → salía un "título pequeño" (h2) y la FAQ dentro del hero. Fix: el hero corta antes del primer `<h2>`, limpia HTML y trunca → solo la intro.
- **FAQ recuperada como sección bespoke** (`santavila-collection-faq.liquid`): parsea pares pregunta/respuesta de la descripción, acordeones on-brand a ancho completo (heading sticky izq + acordeones dcha), y emite **JSON-LD FAQPage** (SEO/GEO). Se oculta si no hay FAQ. collection.json: hero + grid + FAQ.

### Hallazgos / método
- **QA visual ahora vía inspección del render local** (`curl http://127.0.0.1:9292/...`) con theme dev (OAuth). Permite verificar estructura real (encabezados en hero, acordeones, JSON-LD) aunque no pixeles.
- Las capturas headless con Chrome NO funcionaron aquí; además un `pkill` amplio cerró el Chrome del dueño (error, registrado en memoria `no_broad_process_kill`).

### Siguiente
- Más revisión de colección con el dueño (vía su ojo + inspección local). Luego Fase 8 (PDP).

---

## 2026-06-12 · Revisión colección — UX de filtros + radio global + sin FAQ

**Estado:** ✅ Aplicado (`37a0324`). Pendiente verificación visual del dueño.
**Quién/qué:** revisión del dueño sobre la colección + Claude (Opus 4.8).

### Qué se ejecutó (feedback del dueño)
- **Filtros apelotonados → desplegables por faceta**: cada filtro (`Material ▾`, `Precio ▾`, `Disponibilidad ▾`…) abre un panel con checkboxes, contador por opción, contador de activos en el chip, "Limpiar" y caret animado. JS: cierra al abrir otro / clic fuera / Esc. Mucho mejor UX que los chips planos.
- **Radio de imagen global**: nuevo token `--radius-media: 14px` aplicado a TODAS las cards/media (pcard, escenarios, destacada, materiales, editorial, banda). Patrón de diseño consistente. Heroes full-bleed sin radio (a propósito). Footer payicon conserva 4px.
- **FAQ fuera de sitio** (estrecha, en Accesorios) → eliminada de `collection.json`. La colección queda hero + grid limpio.

### Hallazgos clave / honestidad
- **No puedo verificar visualmente el dev theme por curl** (el `preview_theme_id` exige sesión de admin; el muro de contraseña bloquea el render anónimo). Solo valido sintaxis/schema en `theme push`. Por eso se colaron detalles de UX (filtros apelotonados, FAQ) que el dueño sí vio. **Para QA visual: el dueño revisa o reactivamos `theme dev` (OAuth) en ciclos de iteración.**

### Prioridades vivas
- Verificación visual del dueño de la colección revisada.
- Metafields `santavila.*` + Search & Discovery → activan los filtros de marca (material, quick ship).

### Siguiente paso recomendado
- Cerrar la revisión de colección con el dueño; luego **Fase 8 — PDP**.

---

## 2026-06-12 · Rediseño tema — Fase 7 (plantilla de Colección)

**Paso del flujo:** Theme rebuild — rama `redesign`, dev theme #189114876228.
**Estado:** ✅ Completada (`35975df`). Pendiente verificación visual del dueño.
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8). Decisión: bespoke + filtros nativos de Shopify.

### Qué se ejecutó
- **Card compartida (DRY):** `snippets/santavila-product-card.liquid` (home + colección). El CSS `.sv-pcard*` se movió a `santavila-components.css` (global, disponible en ambas plantillas). `santavila-product-row.liquid` ahora hace `render` del snippet.
- **`santavila-collection-hero.liquid`:** hero 56vh — breadcrumb mono (Inicio / Colecciones / título), H1 serif = `collection.title`, descripción (`collection.description` o override); imagen de colección o degradado sage; bajo el header transparente.
- **`santavila-collection-grid.liquid`:** filter bar **sticky** (top = `--header-height`) con chips desde `collection.filters` (faceted, Search & Discovery), popover de **precio** (min/max), **orden** nativo (`sort_by` preservando filtros) + contador; grid 3 col con la card Santavila; **banda editorial** intercalada (`grid-column:1/-1`, solo en página 1); **"Cargar más"** con mejora progresiva AJAX (append sin recarga; fallback a navegación si falla JS).
- **`collection.json`:** hero + grid Santavila + `collection-faq` (se conserva por su JSON-LD/SEO).

### Hallazgos clave
- Filtrado server-side Shopify-native vía `collection.filters` (URLs `url_to_add`/`url_to_remove`) + `paginate`. Robusto y SEO-friendly; el AJAX de "Cargar más" es solo mejora progresiva.
- Los chips de **marca** (material, Quick ship) sólo aparecerán cuando existan los **metafields `santavila.*` + configuración de Search & Discovery**. El grid los renderiza automáticamente en cuanto existan (ahora muestra los filtros nativos: disponibilidad, precio, opciones).

### Prioridades vivas
- Configurar Search & Discovery + metafields para los filtros de marca.
- Imágenes (hero de colección, banda editorial) — cliente.
- Verificación visual del dueño en una colección real.

### Siguiente paso recomendado
- **Fase 8**: Ficha de producto (PDP) — la "Perfect Product Page" del README (la más rica: galería, columna de compra sticky, acordeones, social proof, sticky add-to-cart). Recordar: **sin montaje a domicilio** ([[santavila_no_assembly]]).

---

## 2026-06-12 · Revisión home — modelo self-assembly + pulido

**Estado:** ✅ Correcciones aplicadas y pusheadas al dev theme.
**Quién/qué:** revisión del dueño sobre la home + Claude (Opus 4.8).

### Qué se ejecutó
- **CRÍTICO — modelo de negocio:** Santavila **NO ofrece montaje a domicilio** (self-assembly: el cliente lo monta en casa). Eliminado de todo el proyecto:
  - **Tema:** announcement ("Fabricado en España · **Fácil de montar en casa** · Asesoría humana…") y sección Servicios (col. montaje → "Fácil de montar en casa / llega en pocos bultos con instrucciones ilustradas; lo montas tú").
  - **Handoff:** `README.md` (nota de modelo destacada + línea Servicios + ejemplo metafield `assembly`) y los 3 prototipos (`Santavila Tienda/Coleccion/Producto.html`, este último con 2 referencias de envío).
  - `Agents-IA/*` ya estaba correcto ("no incluye montaje") — el error venía solo del handoff de diseño. Regla en memoria `santavila_no_assembly`.
- **Announcement a una sola línea**: eliminado el límite de 680px de Dwell; `nowrap` + elipsis en `santavila-header.css` (antes saltaba a 2 líneas).
- **Pulido de composición**: `text-wrap: pretty` en párrafos y `balance` en titulares de todas las secciones (`santavila-components.css`) → rag limpio, sin huérfanas ni "saltitos".

### Hallazgos clave
- El handoff de diseño **contradecía** el modelo de negocio ya documentado en el plan. Lección: validar copy del handoff contra `Agents-IA/plan_santavila.md`.

### Siguiente paso recomendado
- Verificación visual del dueño (announcement en una línea, alineación). Luego **Fase 7** (plantilla de Colección).

---

## 2026-06-12 · Rediseño tema — Fase 6 (cierre de la HOME)

**Paso del flujo:** Theme rebuild — rama `redesign`, dev theme #189114876228.
**Estado:** ✅ Home 100% Santavila (`6a0aaec` + `381e53a`).
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8). Premisa: la mejor tienda de decoración exterior del mundo (Shopify-native, responsive, cero errores de maquetado).

### Qué se ejecutó
**6a — cuerpo de la home** (`6a0aaec`)
- `santavila-editorial.liquid`: revista 1 card grande + 2 pequeñas (bloques de artículo).
- `santavila-pro.liquid`: Profesionales, reutiliza el componente global `.sv-feat` (espejado) + botón sage.
- `santavila-services.liquid`: 4 columnas (icono por `select` + título + texto).
- `santavila-newsletter.liquid`: sage-900 + `{% form 'customer' %}` real con estados éxito/error.
- `index.json`: insertadas en orden README y **eliminadas las 7 secciones demo de Dwell** → la home renderiza solo las 11 secciones Santavila.

**6b — footer** (`381e53a`)
- `santavila-footer.liquid`: marca (logo del tema + eslogan + social en pills) · 3 columnas por `link_list` (menús reales colecciones/información/condiciones) · copyright + **iconos de pago reales** (`shop.enabled_payment_types | payment_type_svg_tag`).
- `footer-group.json`: reemplazado el footer de Dwell + email-signup redundante por la sección Santavila.

### Hallazgos clave
- `tag: null` no es válido en el schema de una sección (debe ser string u omitirse). En bloques sí se permite.
- Reutilizar clases CSS entre secciones funciona porque Dwell agrega todos los `{% stylesheet %}` en un único CSS global (Profesionales reusa `.sv-feat` del destacado).
- El footer de Dwell ya traía menús reales (colecciones, footer, información) → el footer bespoke los reaprovecha vía `link_list`.

### Prioridades vivas
- **Imágenes**: hero, escenarios, destacada, materiales, editorial — pendientes de foto del cliente (empty-states con fondo bone/sage cuidados).
- **Contenido**: nav del header y columnas del footer dependen de menús + colecciones por escenario; data model de metafields `santavila.*` para cards/PDP/filtros.

### Siguiente paso recomendado
- **Fase 7**: plantilla de **Colección** (`collection.json`): hero de colección, filter bar sticky (Search & Discovery), grid 3 col con banda editorial intercalada. Luego **Ficha de producto (PDP)** — la más compleja (Perfect Product Page).

---

## 2026-06-12 · Rediseño tema — Fase 5 (Materiales + Fabricado en España)

**Paso del flujo:** Theme rebuild — rama `redesign`, dev theme #189114876228.
**Estado:** ✅ Completada (`fd6c452`).
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8). Premisa: "la mejor tienda online de home del mundo".

### Qué se ejecutó
- `sections/santavila-materials.liquid`: bloque oscuro sage-900 (scheme-5), media + lista de 4 materiales en bloques repetibles (swatch de color, nombre, descripción, tag mono) con hover de sangrado. Copy: cuerda náutica / aluminio termolacado / teca FSC / piedra y hormigón.
- `sections/santavila-spain.liquid`: banda bone centrada (scheme-4) con el arco SVG de marca (un único gesto), H2 serif, texto y provincias en chips mono pill (textarea, una por línea).
- `templates/index.json`: insertadas tras "Lo más deseado". Sincronizado con `theme push` (token).

### Hallazgos clave
- Las secciones con esquema no-default (dark/bone) deben fijar `background-color: var(--color-background)` y `color: var(--color-foreground)` en su wrapper: la clase `.color-scheme-N` define las CSS vars pero no pinta el fondo del elemento por sí sola.

### Prioridades vivas
- Imágenes reales (hero, escenarios, destacada, materiales) — foto del cliente.
- Data model de metafields `santavila.*` (alimenta cards, badges, plazos, filtros).

### Siguiente paso recomendado
- **Fase 6**: Editorial "El exterior bien vivido" (1 card grande + 2 pequeñas) + Profesionales (CTA sage) + Servicios (4 columnas) + Newsletter + Footer, cerrando la home. Después: plantillas de Colección y Ficha de producto (PDP).

---

## 2026-06-12 · Rediseño tema — Fase 4 ("Lo más deseado")

**Paso del flujo:** Theme rebuild — rama `redesign`, dev theme #189114876228.
**Estado:** ✅ Completada (`dbc2a22`).
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8).

### Qué se ejecutó
- `sections/santavila-product-row.liquid`: grid de product cards con **datos reales** (loop sobre colección). Card de marca: media 4/5 + hover zoom, badge opcional (`metafield santavila.badge`), categoría mono (`product.type`), nombre serif, precio `money_without_trailing_zeros` + compare_at tachado, plazo desde `santavila.lead_time_type/label` (Quick ship / Bajo pedido en arcilla), swatches desde `value.swatch.color`. Corazón de favoritos opcional (off; requiere app wishlist).
- `templates/index.json`: insertada tras la destacada, colección `frontpage` (8 productos), 4 columnas.
- Sincronizado al dev theme con `theme push` (token) — flujo de preview elegido por el dueño.

### Hallazgos clave
- La colección `frontpage` ("Home page") tiene 8 productos → el grid renderiza 4 reales.
- Catálogo sin metafields `santavila.*` todavía → badge/plazo/swatches degradan a vacío. Cuando se cree el data model (README) las cards se completan solas.

### Prioridades vivas
- Data model de producto (metafields `santavila.*`: material, lead_time, origin, warranty, scenario, product_usp, badge) — alimenta cards, PDP y filtros.
- Imágenes reales del hero/escenarios/destacada (foto cliente).

### Siguiente paso recomendado
- **Fase 5**: Materiales (bloque oscuro sage-900: media + 4 materiales con swatch) y/o "Fabricado en España" (banda bone con arco + provincias).

---

## 2026-06-12 · Rediseño tema — Fase 3 (banda editorial home)

**Paso del flujo:** Theme rebuild — rama `redesign`, dev theme #189114876228.
**Estado:** ✅ Fase 3 completada (`a0a8d16`).
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8) · Shopify CLI 3.94.3.

### Qué se ejecutó
- `assets/santavila-components.css`: primitivas compartidas del design system (botones pill `sv-btn` + variantes, `sv-ulink`, `sv-eyebrow`, `sv-container`, `sv-section`). El hero se refactorizó para consumirlas.
- `sections/santavila-manifesto.liquid`: statement serif a 2 columnas (parte destacada + continuación atenuada) + párrafo + ulink.
- `sections/santavila-scenarios.liquid`: header + 4 cards de escenario (bloques repetibles: imagen, número mono, nombre serif con flecha en hover, enlace). Áticos y terrazas / Balcón / Jardín y porche / Comedores.
- `sections/santavila-featured.liquid`: Colección Cala (media 4/4.6 con tag, eyebrow, H2, 3 métricas: desde 779€ / 7-10 días / 5 años, CTAs).
- `templates/index.json`: las 3 secciones insertadas tras el hero.

### Entregables
- 3 secciones nuevas + `santavila-components.css` (todas bajo `theme/`).

### Hallazgos clave
- **Límite de 25 caracteres** en el `name` de un `{% schema %}` (y de presets/bloques). "Santavila Colección destacada" (29) rompía el build → renombrado a "Santavila Destacada".
- **La sesión OAuth de `shopify theme dev` caduca entre fases** ("CLI credentials are invalid") y corta la sincronización. Workaround robusto sin re-login: `shopify theme push --theme 189114876228 --nodelete` con `SHOPIFY_CLI_THEME_TOKEN` (el token `shpat_` SÍ vale para push/validación de schema). El push valida el schema antes de subir. Preview por navegador con el shareable link `?preview_theme_id=189114876228`.

### Prioridades vivas
- Imágenes reales (image_picker) de hero / escenarios / destacada: pendientes de foto del cliente (mientras, degradado/bone de marca).
- Enlaces de los 4 escenarios → dependen de crear las colecciones por escenario.

### Decisiones pendientes
- ¿Mantener `theme dev` (OAuth, hot-reload pero re-login cada sesión) o flujo `theme push` por token + shareable link (estable, sin hot-reload)?

### Siguiente paso recomendado
- **Fase 4**: "Lo más deseado" (grid de 4 product cards) o Materiales (bloque oscuro), siguiendo el orden del README.

---

## 2026-06-11 · Rediseño del tema (Dwell) — Fases 0–2

**Paso del flujo:** Theme rebuild — rama `redesign`, tema base **Dwell 3.5.1**.
**Estado:** 🔄 En curso (Fases 0, 1, 2 ✅; siguen 3+).
**Quién/qué:** sesión interactiva con dueño · Claude (Opus 4.8) · Shopify CLI 3.94.3.

### Qué se ejecutó

**Setup**
- `git pull` (merge limpio de 7 commits de origin, sin conflictos → `474da1d`).
- `shopify theme pull --live` del tema publicado a `theme/` (423 archivos). Baseline commiteado (`619c772`).
- Token de `.envlocal` regenerado a `shpat_…` (app nueva, client_id `1b30f2bd…`) con `read_themes`/`write_themes`. Sigue con read/write de products+files (scripts Python intactos). Desapareció `HF_TOKEN` del `.envlocal`.
- Dev theme de trabajo **#189114876228** (`shopify theme dev`). El live es **#188231123268** — NUNCA se le hace push.

**Fase 0 — Cimientos de tokens** (`6e9247e`)
- `assets/santavila-tokens.css`: paleta exacta de `store.css :root` + reasigna las 4 familias base de Dwell → Hanken (body) / Cormorant (heading+subheading) / JetBrains Mono (accent). Se propaga a presets, botones, carrito y búsqueda.
- `layout/theme.liquid`: Google Fonts (preconnect + display=swap) y carga de los CSS de marca tras `color-schemes`.
- `config/settings_data.json`: 7 color schemes remapeados a la paleta de marca (paper, sage, sage-900, bone, arcilla).

**Fase 1 — Announcement + Header** (`1266528`, `f061556`)
- Announcement: 3 mensajes `·` en un bloque (scheme-5 sage-900, JetBrains Mono uppercase, 11.5px / 0.14em).
- Header: layout logo-izq / nav-centro / iconos-dcha, sticky always, papel translúcido + blur 16px en sólido, nav en Hanken con subrayado en hover. Conserva cart/search/drawer de Dwell.

**Fase 2 — Hero + header transparente** (`0188013`)
- `sections/santavila-hero.liquid`: sección bespoke OS 2.0 (100svh, eyebrow + H1 "El exterior, bien vivido." con em, sello rotatorio textPath, 2 CTAs pill, indicador "Descubre"). Degradado sage si no hay foto.
- Header transparente encendido en home (logo blanco/nav sobre hero → sólido papel al scroll).

### Entregables
- `theme/assets/santavila-tokens.css`, `theme/assets/santavila-header.css`, `theme/sections/santavila-hero.liquid`.
- `theme/layout/theme.liquid`, `theme/config/settings_data.json`, `theme/sections/header-group.json`, `theme/templates/index.json` (modificados).

### Hallazgos clave
- Colores → por **settings de Dwell** (color schemes); fuentes → por **CSS** (no garantizadas en la librería de Shopify). Sobrescribir 4 vars de fuente viste toda la fontanería.
- `theme dev` local (127.0.0.1) **no** funciona con token Admin API por la contraseña de escaparate → se usa **login OAuth del CLI** + `--store-password`. Preview por navegador (preview_theme_id / editor) funciona siempre con sesión admin.
- La conmutación de logo blanco↔verde y el header transparente son **nativos** de Dwell (settings), no requieren JS propio.

### Prioridades vivas
- Verificación visual fina del hero bajo el header transparente (posición/offset) en navegador.
- Nav del header: los 7 labels del README (Colecciones, Áticos y terrazas, Balcón…) son **contenido** del menú `main-menu` en Admin → Navegación; dependen de que existan las colecciones por escenario.

### Decisiones pendientes
- Reponer `HF_TOKEN` en `.envlocal` si se usan los scripts de imágenes.
- Crear colecciones por escenario + reescribir menú `main-menu`.

### Siguiente paso recomendado
- **Fase 3**: Manifesto + Escenarios (4 cards) + Colección destacada, siguiendo el orden del README (`design_handoff_shopify_theme/README.md`).

---

## 2026-05-18 · Costes Shopify + sync Hevea completo

**Paso del flujo:** Pricing — costes unitarios y datos de proveedor sincronizados.
**Estado:** ✅ Completado.
**Quién:** sesión interactiva con dueño · scripts `set_unit_costs.py` + `sync_hevea_full.py`.

### Qué se hizo

**1. Costes BRUNEI + Capri fijados en Shopify** (`set_unit_costs.py --apply`):
- 89 variantes actualizadas con coste real por variante (fin de los falsos CRÍTICO del auditor).
- BRUNEI: 80×80=257.19€ · 130×80=342.68€ · 160×90=412.95€ · 190×90=506.65€
- Capri cuadrada: 70×70=203.29€ · 80×80=218.28€
- Técnica: `productVariantsBulkUpdate` con `inventoryItem.cost` (scope `write_products`, no necesita `write_inventory`).

**2. Sync completo Hevea CSV → Excel + Shopify** (`sync_hevea_full.py --apply`):
- Fuente de verdad: `proveedores_raw/hevea/20260507 ▶️CSV hevea 07_05_25.csv` (110 SKUs únicos).
- **Excel** (hoja `20260508 -Todos `): 47 filas actualizadas — carrier_cost corregido (regla: <500€ IVA → 50€, ≥500€ → 0€).
- **Shopify**: 106 productos actualizados — price (PSY), compareAtPrice, unitCost, descriptionHtml (descripción + tabla dimensiones).
- 3 SKUs duplicados en CSV omitidos para revisión manual: `557-010147`, `557-010884`, `557-1563`.
- Bug corregido en compareAtPrice: solo se activa cuando `pvp_iva > psy` (precio rebajado real). Segunda pasada eliminó ~100 compareAtPrice que eran menores que el price.

**3. ACAPULCO-3 corregido manualmente** (SKU `557-010147`, handle `sofa-terraza-3-plazas-estilo-moderno-18570-cm`):
- El sofá había sido subido a 819€ durante la auditoría basándose en un coste incorrecto (523€).
- Datos correctos del CSV: exworks=599€, pvp=950 sin IVA → pvp_iva=1149.50€ → PSY=1150€.
- Shopify: **819€ → 1150€**, coste **523€ → 599€**, compareAtPrice eliminado.
- Excel fila 86: handle corregido a `sofa-terraza-3-plazas-estilo-moderno-18570-cm`.
- Excel fila 90 (ACAPULCO-8 set, mismo SKU): datos restaurados (coste=1440€, pvp=2764.85€, psy=2765€).

### Pendiente · SKUs duplicados en CSV

| SKU | Producto A | Producto B |
|---|---|---|
| `557-010147` | ACAPULCO-3 sofá 3P (exworks=599) | ACAPULCO-8 set 3P (exworks=1440) |
| `557-010884` | LUNA-44 (handle desconocido) | BRANDON-7 set (handle a verificar) |
| `557-1563` | Mesa centro 120cm (×2 versiones) | — |

Hevea debe asignar SKUs únicos a estos productos. Mientras tanto los handles en Shopify/Excel son correctos pero el CSV no se puede usar como fuente de verdad para ellos.

### Entregables

- `set_unit_costs.py` — setea unitCost para cualquier handle/psy del Excel
- `sync_hevea_full.py` — sync completo CSV→Excel→Shopify para Hevea; reutilizable

---

## 2026-05-18 · Auditoría financiera completa + corrección precio sofá

**Paso del flujo:** Pricing — revisión de márgenes post-shipping.
**Estado:** ✅ Auditoría ejecutada. ✅ Corrección aplicada. ⏳ Costes pendientes de completar en Shopify.
**Quién:** sesión interactiva con dueño · script `audit_financiero.py`.

### Qué se hizo

Auditoría de 1.596 variantes / 177 productos ACTIVOS: márgenes netos con coste real de producto + comisión Shopify Payments (2.1%+0.30€) + coste de envío real según categoría XS/M/L.

**Resultado:**
- **CRÍTICO real: 0** — los 16 flags CRÍTICO eran falsos positivos (coste estimado por promedio de handle en Excel vs coste real por variante).
- **AVISO real: 1** → sofá 789€ con margen 17.2% (coste verificado en Shopify: 523€).
- **SIN_COSTE: 202 variantes** (7 handles) sin coste en Shopify ni en Excel — no auditables hasta completar datos.

**Corrección ejecutada:**
- `sofa-terraza-3-plazas-estilo-moderno-18570-cm`: precio **789€ → 819€** (compareAtPrice 850€ mantenido). Margen neto resultante: ~20.1%.

### Falsos positivos detectados — causa raíz

| Handle | Variantes | Coste estimado (avg) | Coste real (Excel) | Margen real |
|---|---|---|---|---|
| BRUNEI 80×80 (ef580ae2) | 15 var · 478.95€ | 411€ | 257€ | ~40% ✅ |
| BRUNEI 130×80 (ef580ae2) | 15 var · 639€ | 411€ | 343€ | ~32% ✅ |
| Capri Ø70 (724b0db0) | 15 var · 349.95€ | 273€ | ~203€ | ~37% ✅ |
| Capri 70×70 (724b0db0) | 15 var · 378.95€ | 273€ | ~203€ | ~33% ✅ |
| Base parasol 25kg (3ee8b72d) | 1 var · 51.95€ | 54.88€ (cruzado) | ~27€ | ~36% ✅ |

El auditor usa la media de costes del handle Excel cuando Shopify no tiene el coste individual. Para eliminar estos falsos positivos: **meter costes reales por variante en Shopify Admin → Productos → Variante → Coste por artículo**.

### SIN_COSTE — pendiente

| Handle | Variantes | Rango precio |
|---|---|---|
| Tumbona resina (b19af1ea) | 80 | 228–242€ |
| Parasol acrílico (236bd5f0) | 24 | 399€ |
| Parasol (82e48b2d) | 64 | 384€ |
| Parasol cuadrado 200×200 | 9 | 399–426€ |
| Tumbona Carmen tablillas | 5 | 199–219€ |
| Tumbona Lola tablillas | 5 | 199–212€ |
| Mesa Capri Doble 120×80 | 15 | 535€ |

### Entregables

- `audit_financiero.py` — script reutilizable para futuras auditorías
- `audit_financiero.csv` — 1.596 filas con margen neto por variante

---

## 2026-05-18 · Categorías de envío aplicadas + metafield definition creada

**Paso del flujo:** Shipping — categorización volumétrica XS/M/L.
**Estado:** ✅ Metafield + tags aplicados. ⏳ Tarifas en Admin pendientes (manual).
**Quién:** sesión interactiva con dueño · script `apply_shipping_categories.py`.

### Qué se hizo

1. **Metafield definition creada via API**: `santavila.envio_categoria` (single_line_text_field, choices: xs/m/l). Id: `gid://shopify/MetafieldDefinition/319933219140`.

2. **`apply_shipping_categories.py --apply`** — Clasifica los 225 handles únicos del Excel en XS/M/L y aplica metafield + tag `envio:xs|m|l`:
   - **72 actualizados · 149 sin cambios · 4 no encontrados** (DRAFTs eliminados).
   - Distribución final: XS=6 · M=87 · L=132.

3. **Bug corregido** en `categorize()`: sets de sofás y rinconeras con "mesa de centro" en el nombre se clasificaban como M → añadida regla prioritaria para "sofa"/"rinconera" → L. 6 sets corregidos.

### Reglas de clasificación aplicadas

| Categoría | Criterio |
|---|---|
| XS | cojín, funda, limpiador |
| M | silla/sillón individual, taburete, reposapiés, mesa auxiliar/centro/baja/lateral, mesa ≤80cm, accesorio resina, parasol <250cm |
| L | sofá, rinconera, tumbona, mesa grande, conjunto, parasol ≥250cm, default |

### Estado final — Tarifas configuradas en Shopify Admin

Perfiles creados y tarifas verificadas:

| Perfil | Productos | Tarifa España |
|---|---|---|
| Envío XS - Accesorios | 10 | 9,95€ plano + gratis >500€ |
| Envío M - Mediano | 70 | 29,95€ plano + gratis >500€ |
| Envío L - Voluminoso | 105 | 57,95€ plano + gratis >500€ |
| Perfil general (fallback) | todos los demás | 57,95€ (€0–€499) + gratis ≥€500 |

"Gestionar envío dividido" activado.

3 productos ACTIVE no estaban en el Excel (fuera del alcance del script) → etiquetados manualmente y pendientes de mover a perfil L/M:
- `set-jardin-contemporaneo-sofa-2-plazas-2-sillones-mesa` → L
- `sofa-terraza-3-plazas-estilo-moderno-18570-cm` → L
- `mesa-de-centro-exterior-120-cm-altura-40-cm` → M

---

## 2026-05-18 · Precios psicológicos aplicados a TODO el catálogo activo

**Paso del flujo:** Pricing — redondeo psicológico.
**Estado:** ✅ Aplicado en producción.
**Quién:** sesión interactiva con dueño · scripts `fill_psy_column.py` + `sync_all_psy_prices.py`.

### Qué se hizo

1. **`fill_psy_column.py --apply`** — Rellena col G "Precio Venta Psicológico (con IVA 21%)" en la hoja `20260508 -Todos ` de `Santavila.xlsx`. 281 filas procesadas con las reglas segmentadas por price bruto.

2. **`sync_all_psy_prices.py --apply`** — Aplica precios psicológicos a todos los productos con `status:active` de Shopify:
   - **177 productos · 1.479 variantes actualizadas · 0 errores.**
   - Fuente `excel_col_G` para los 263 SKUs con correspondencia única en el Excel (productos originales Balliu).
   - Fuente `psy(shopify)` para los ~1.216 SKUs `SV-*` (consolidados) y Hevea sin correspondencia única.
   - Delta agregado en catálogo: **−0,60%** (normal — umbral-trick baja precios justo por encima de 150/200/300/450 €).

### Reglas de redondeo aplicadas

| Segmento (price bruto) | Precio | CompareAt |
|---|---|---|
| < 50 € | termina en .95 | × 1.30, entero |
| 50–500 € | termina en .95; si en [umbral, umbral×1.05] → umbral − 0.10 | × 1.10, misma lógica |
| > 500 € | entero con terminación 0/5/9 (ceil) | × 1.10, múltiplo más limpio en [psy×1.05, psy×1.12] |

### Decisiones tomadas

- **Solo productos `status:active`**: los DRAFTs y pendientes-proveedor se excluyen automáticamente.
- **SKUs duplicados en Excel** (mismo handle+sku en múltiples filas): excluidos del mapping → se aplica `psy(shopify)` sobre el precio actual de Shopify. Afecta a 8 SKUs (principalmente conjuntos Hevea y un caso EVA PRO con dato incorrecto en fila 130).
- **Reporte**: `psy_prices_report.csv` con columnas `fuente/price_antes/price_despues/compare_antes/compare_despues/status`.

---

## 2026-05-17 · Repaso final — precios, nombres y limpieza legacy

**Paso del flujo:** Cierre y QA tras consolidar Familias 1, 2, 3 y 5.
**Estado:** ✅ Aplicado en producción.
**Quién:** sesión interactiva con dueño · scripts ad-hoc.

### Repaso de precios — 0 discrepancias

Cruce automático Excel pestaña `20260508 -Todos ` col F (PVP IVA) ↔ Shopify para los **1.444 variantes con SKU `SV-*`** (productos consolidados). Resultado:

- ✅ **512 variantes-base** matchean exactamente con Excel (±0,05 €).
- ✅ **931 variantes derivadas** (Chasis × Color, Tamaño × Color, etc.) comparten precio con la variante base.
- ✅ **0 discrepancias**. Catalogación totalmente sincronizada con el Excel maestro.

### Productos legacy adicionales pasados a DRAFT

Detectados durante el repaso (productos ACTIVE Balliu sin consolidar todavía):

- **Pasarelas resina B2B** (2 productos): no encaja con el perfil residencial. Tags: `producto-b2b`, `pendiente-confirmar-proveedor`, `legacy-balliu-consolidado-2026-05`.
- **Eva Pro tumbonas legacy** (3 productos): duplicados de la consolidación Familia 2 (`ddeeef3f`, `b19af1ea con 73-cm`, `32a6c0ea con 73-cm`).
- **Parasoles legacy sin modelo** (3 productos): `parasol-para-terraza-300-cm`, `-300-cm-2`, `-350-cm`.
- **Tumbona legacy sin modelo** (1 producto): `tumbona-de-exterior`.

**Total**: 9 productos legacy pasados a DRAFT.

### Refactor de nombres — Familias 1 y 2

Aplicada regla **"Opción C + sufijo Modelo"** (introducida en sub-piloto 3d) retroactivamente a Familias 1 Parasoles y 2 Tumbonas. Script: [`refactor_nombres_balliu_familias_1_2.py`](../../refactor_nombres_balliu_familias_1_2.py).

**26 productos renombrados.** Ejemplos:

| Antes | Después |
|---|---|
| Parasol cuadrado · aluminio 300×300 cm | **Parasol cuadrado exterior · aluminio 300×300 cm · Brisa** |
| Parasol exterior · 16 colores Ø200 cm | **Parasol exterior tela · Ø200 cm · Pamela tela** |
| Parasol exterior acrílico · mástil regulable Ø200 cm | **Parasol exterior acrílico · Ø200 cm · Pamela acrílico** |
| Tumbona resina · respaldo regulable Ø73 cm tablillas (Mario Eskenazi) | **Tumbona exterior resina · Ø73 cm tablillas · Eva Pro T** |
| Tumbona resina premium · respaldo regulable | **Tumbona exterior resina · Noa** |
| Mini tumbona aluminio plegable · 62 cm | **Mini tumbona exterior aluminio plegable · 62 cm · Cannes** |

**Limpiezas aplicadas:**
- Quitado `(Mario Eskenazi)` del título Eva Pro T (queda para descripción).
- Quitado `premium` de Noa.
- Quitado `16 colores` (no es atributo de producto) — cambiado a `tela` cuando aplica.
- Añadido `exterior` consistentemente.
- Pamela y Ocean diferenciados con sufijo `tela`/`acrílico` ya que el mismo modelo se vende en dos materiales.

### Ágora — verificada y completada

`parasol-cuadrado-200x200` (Ágora, 9 variantes ACTIVE) **no tenía tag `Balliu`** y por eso no aparecía en mis listados anteriores. Corregido: tags `Balliu`, `envio:l` añadidos.

### Backup

`backups/refactor_nombres_<timestamp>.json` con snapshot previo de todos los productos renombrados.

### Siguientes pasos

- **Hevea**: auditoría completa (115 SKUs en pestaña `Hevea`).
- **Familia 7 estimada**: Camas balinesas, Sofás Olimpia/Etna, Fundas protectoras, Cojines, Weguard (productos ACTIVE legacy sin consolidar que el dueño decidirá si consolidar).
- **Imágenes por variante** (todas las familias).

---

## 2026-05-17 · Familia 5 cerrada — Sillas Balliu (10 consolidados / 168 variantes + 5 DRAFT)

**Paso del flujo:** Sprint catálogo — Familia 5 (Sillas)
**Estado:** ✅ Aplicado en producción · 10 consolidados publicados en Online Store + Shop
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_sillas.py`

### Qué se ejecutó

Inspección Excel + Shopify + web Balliu de 21 SKUs sillas/taburetes/sillones repartidos en 11 modelos. WebFetch a 12 modelos para confirmar matriz.

### Decisiones del dueño aplicadas

1. **Patrón Blanco/Prestige** para Bimba, Duna (3 colores: Blanco/Negro/Tórtola).
2. **Selva** solo 2 colores (Blanco/Arena), sin la nota "para más colores consultar".
3. **Venus** sin opción Color (solo Tórtola en web → regla UX N=1).
4. **Vera** consolidado con opciones [Configuración(3) × Color(2)] = 6 variantes.
5. **Bruna** consolidado con [Brazos(2) × Color(2)] = 4 variantes.
6. **Silla/Etna Alta/Taburete Etna**: Chasis(3) × Tejido Balliu(16) = 48 variantes c/u, precio único.
7. **Mila** con Chasis(2) × Tejido(2) = 4 variantes.
8. **Taburete Etna**: precio Excel (186,62€), no web (188,63€).
9. **Silla Greta** y **Bruna 197,73€ misteriosa** → DRAFT con tag `pendiente-confirmar-proveedor`.

### Resultado (10 ACTIVE + 5 DRAFT)

| # | ACTIVE | Variantes | Precio (€) |
|---|---|---|---|
| 1 | Silla exterior resina · estilo clásico · **Bimba** | 3 (Color B/N/T) | 102,03 / 103,56 |
| 2 | Silla exterior resina · estilo minimalista · **Duna** | 3 (Color B/N/T) | 77,39 / 81,76 |
| 3 | Silla exterior resina apilable · **Selva** | 2 (Color B/A) | 33,50 / 40,52 |
| 4 | Silla exterior resina · **Bruna** | 4 (Brazos × Color) | 70,81 / 84,19 |
| 5 | Silla exterior resina · **Vera** | 6 (Configuración × Color) | 77,97 / 79,76 / 115,08 |
| 6 | Silla exterior resina · **Venus** | 2 (Brazos) | 65,42 / 70,71 |
| 7 | Silla exterior aluminio · tejido Balliu · **Etna** | **48** (Chasis × Tejido 16) | 181,89 |
| 8 | Silla exterior aluminio alta · tejido Balliu · **Etna Alta** | **48** | 190,20 |
| 9 | Taburete exterior aluminio · tejido Balliu · **Etna** | **48** | 186,62 |
| 10 | Silla exterior aluminio · tejido Balliu · **Mila** | 4 (Chasis 2 × Tejido 2) | 97,88 |

**Total ACTIVE: 10 productos · 168 variantes.**

**DRAFT (5):**
- 4 existentes: Venus con brazos (consolidado), Silla Greta (no en web), 2 duplicados Bruna misteriosos.
- 1 nuevo: `silla-exterior-resina-bruna-precio-alto-pendiente` (197,73€) — `pendiente-confirmar-proveedor`.

### Hallazgo Bruna misteriosa

El SKU `BALLIU_BRUNA_SILLA_CON_BRAZ_94B6E5B5` aparece dos veces en Excel con precios muy distintos (89,55€ y 197,73€) y dos productos planos en Shopify con el mismo SKU (113,80€ y 89,95€). La web del proveedor solo tiene Bruna sin/con brazos a 70,81€ / 84,19€. **No identificado** qué modelo es la variante 197,73€. Documentado en `PENDIENTES_PROVEEDOR.md`.

### Pendientes documentados

Archivo nuevo `docs/santavila/PENDIENTES_PROVEEDOR.md` (creado en esta sesión) acumula todo lo que hay que confirmar con Balliu:
- HPL Gran Densidad (10 modelos)
- Sofia, Ágata L, Olimpia Esquinera, Mesa Greta, Silla Greta, Atlanta 240×90, Werzalit Ø60, Capri Doble pie alto, Mesa alta Ø70
- Discrepancias precio: Olimpia aux tela, Altea 70×70 HPL, Taburete Etna
- SKU duplicado Bruna 197,73€

### Cómo se ejecutó

```bash
python3 consolidate_balliu_sillas.py            # dry-run
python3 consolidate_balliu_sillas.py --apply    # backup + apply + publish
```

Backup: `backups/sillas_<timestamp>.json`.

### Siguiente paso

- **Repaso final de precios y nombres** de todos los productos consolidados (47 + 10 = 57 productos · ~1.460 variantes).
- **Familia 6 · Pasarelas resina Balliu** (~2 modelos).
- **Hevea**: auditoría completa pendiente.

---

## 2026-05-17 · Sub-piloto 3a cerrado — Mesa comedor Balliu (9 consolidados / 240 variantes + 34 DRAFT)

**Paso del flujo:** Sprint catálogo — Familia 3 (Mesas HPL), sub-piloto 3a (Mesa comedor — el más complejo y último)
**Estado:** ✅ Aplicado en producción · 9 consolidados publicados en Online Store + Shop
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_mesas_comedor.py`

### Cierre de la Familia 3 (Mesas HPL)

Con 3a se completan las 4 fases del sub-piloto Familia 3. **Resumen Familia 3 completa**:

| Sub-piloto | Modelos | ACTIVE | Variantes | DRAFT |
|---|---|---|---|---|
| 3b · Mesa alta | Capri Alta | 1 | 2 | 5 |
| 3c · Mesa centro | Etna Central | 1 | 15 | 1 |
| 3d · Mesa auxiliar | Eva Pro Mini/BCN, Olimpia, Noa, Etna, Mini Prestige | 7 | 98 | 10 |
| 3a · Mesa comedor | Selva, Brunei, Atlanta, Java, Capri, Capri Doble, Altea, Ágata, Nora | 9 | 240 | 34 |
| **Total Familia 3** | | **18** | **355** | **50** |

### Decisiones del dueño en 3a (confirmadas con capturas web)

1. **HPL Gran Densidad** → siempre DRAFT separado (regla aplicada a Brunei, Java, Capri, Altea, Capri Doble extras, Ágata extras).
2. **Brunei**: 4 tamaños × 3 chasis × 5 colores HPL = 60 variantes ACTIVE. HPL_GD a DRAFT.
3. **Altea como la web**: solo 70×70 y 80×80, 2 chasis (Blanco/Tórtola), 5 HPL = 20 variantes. Resto (Ø80, 120×80, HPL_GD) a DRAFT. Precio 70×70 HPL = 421,43 € (precio mínimo del rango web).
4. **Capri Doble**: producto APARTE, no variante del Capri principal.
5. **Nora**: dimensión 72×72 cm (web), no Ø70 (Excel).
6. **Sofia, Ágata L, Atlanta 240×90**: NO están en web → todos DRAFT.

### Resultado 3a · 9 productos ACTIVE consolidados

| # | Consolidado ACTIVE | Variantes | Estructura | Precio base (€ IVA) |
|---|---|---|---|---|
| 1 | Mesa exterior resina · Werzalit · **Selva** | 6 | Tamaño 6 | 181,58 – 315,80 |
| 2 | Mesa exterior aluminio · HPL · **Brunei** | **60** | Tamaño 4 × Chasis 3 × HPL 5 | 478,77 – 943,15 según tamaño |
| 3 | Mesa extensible exterior aluminio · HPL · **Atlanta** | 30 | Tamaño 2 × Chasis 3 × HPL 5 | 1.274,08 / 1.669,81 |
| 4 | Mesa extensible exterior aluminio · HPL · **Java** | 30 | Tamaño 2 × Chasis 3 × HPL 5 | 1.573,34 / 2.016,97 |
| 5 | Mesa exterior aluminio · HPL · **Capri** | **75** | Tamaño 5 × Chasis 3 × HPL 5 | 349,19 – 406,34 según tamaño |
| 6 | Mesa exterior aluminio · HPL 120×80 cm · **Capri Doble** | 15 | Chasis 3 × HPL 5 | 531,53 |
| 7 | Mesa exterior aluminio · HPL · **Altea** | 20 | Tamaño 2 × Chasis 2 × HPL 5 | 421,43 / 422,17 |
| 8 | Mesa exterior aluminio · 75×75 cm · **Ágata** | 2 | Color 2 | 347,39 |
| 9 | Mesa exterior aluminio · 72×72 cm · **Nora** | 2 | Color 2 | 224,10 |

### DRAFT (34 productos)

**28 productos planos legacy pasados a DRAFT**:
- 5 Selva (legacy del consolidado)
- 3 Atlanta (240×90 HPL + HPL_GD + 200/260×100 secundario)
- 3 Java (140/180 HPL_GD + 200/260 secundario + HPL_GD)
- 5 Capri (Capri Ø90 + 4 DIAM HPL/HPL_GD)
- 5 Altea (80×80 HPL/HPL_GD, Ø80 HPL/HPL_GD, 120×80 HPL)
- 2 Ágata (120×80 HPL GD, 180×90 encimera = Ágata L)
- 5 Sofia (no en web actual del proveedor)

**6 productos DRAFT nuevos** con tag `pendiente-confirmar-proveedor`:
- Brunei HPL Gran Densidad (4 variantes tamaño)
- Java HPL Gran Densidad (2 variantes)
- Capri HPL Gran Densidad (5 variantes)
- Capri Doble · HPL GD / pie alto (3 variantes)
- Altea · variantes extras (5 variantes: HPL_GD, Ø80, 120×80)
- Ágata · variantes extras (2 variantes: 120×80 HPL_GD, 180×90 encimera)

### Cómo se ejecutó

```bash
python3 consolidate_balliu_mesas_comedor.py            # dry-run
python3 consolidate_balliu_mesas_comedor.py --apply    # backup 36 productos + apply + publish
```

Backup: `backups/mesas_comedor_20260517-105449.json` (36 productos).

### Siguientes pasos

1. **Repaso final de precios** de todos los productos consolidados (1+2+1+7+9 = 20 productos consolidados activos en total tras Familias 1, 2 y 3).
2. **Familia 5: Sillas Balliu** (Etna, Bruna, Selva, Vera, Mila…).
3. **Familia 6: Pasarelas resina Balliu**.
4. **Hevea**: auditoría completa pendiente.
5. **Imágenes por variante** (todas las familias).
6. **Confirmar con proveedor Balliu**: HPL Gran Densidad, Sofia, Olimpia Esquinera, Mesa Greta, Ágata L, Atlanta 240×90 — todos en DRAFT con tag `pendiente-confirmar-proveedor`.

---

## 2026-05-17 · Sub-piloto 3d cerrado — Mesa auxiliar Balliu (7 consolidados / 98 variantes + 10 DRAFT)

**Paso del flujo:** Sprint catálogo — Familia 3 (Mesas HPL), sub-piloto 3d (Mesa auxiliar)
**Estado:** ✅ Aplicado en producción · 7 consolidados publicados en Online Store + Shop
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_mesas_auxiliares.py`

### Qué se ejecutó

Auditoría cruzada Shopify ↔ Excel ↔ web Balliu de 14 productos planos + 1 ya consolidado (Etna aux) en la categoría "mesa auxiliar".

### Decisiones del dueño aplicadas

1. **Patrón Blanco/Prestige** en Eva Pro Mini, Eva Pro BCN, Noa aux y Mini Prestige: Blanco más barato; el resto de colores comparten precio Prestige.
2. **Olimpia aux tela**: precio Excel (157,63 €) — discrepa de la web (149,34 €) pero el Excel es la fuente de verdad.
3. **Naming refinado** (regla nueva, memorizada): Opción C + sufijo " · <Modelo>" para identificar entre productos similares. Ejemplo: "Mesa auxiliar exterior resina · 48×48 cm · Eva Pro Mini".
4. **HPL Gran Densidad** y **Werzalit**: no figuran en web → productos DRAFT separados (pendiente confirmar con proveedor).
5. **Olimpia Esquinera** y **Mesa Greta**: no figuran en web → DRAFT (pendiente confirmar).

### Resultado (29 productos en total: 7 ACTIVE consolidados + 10 DRAFT)

| # | Consolidado ACTIVE | Variantes | Precio (€ IVA) |
|---|---|---|---|
| 1 | Mesa auxiliar exterior resina · 48×48 cm · **Eva Pro Mini** | 5 (Color) | 33,43 / 34,41 (Prestige) |
| 2 | Mesa auxiliar exterior resina · 48×48 cm · **Eva Pro BCN** | 5 (Color) | 35,99 / 37,79 |
| 3 | Mesa auxiliar exterior aluminio · 48×48 cm tejido · **Olimpia** | **48** (Chasis 3 × Color tejido 16) | 157,63 |
| 4 | Mesa de centro exterior · aluminio HPL 74×54 cm · **Olimpia Central** | 15 (Chasis 3 × Color tablero 5) | 227,18 |
| 5 | Mesa auxiliar exterior aluminio · Ø42 cm · **Noa** | 5 (Color) | 130,24 / 136,98 |
| 6 | Mesa auxiliar exterior · aluminio HPL 45×45 cm · **Etna** | 15 (Chasis 3 × Color tablero 5) | 167,00 |
| 7 | Mesa auxiliar exterior resina decorativa · 48×48 cm · **Mini Prestige** | 5 (Color) | 27,66 / 29,17 |

**DRAFT existentes pasados (8)**: duplicados Prestige de Eva Pro Mini/BCN/Noa/MiniMesa, Olimpia Central HPL_GD, Olimpia Esquinera HPL/HPL_GD, Mesa Greta. Todos con tag `legacy-balliu-consolidado-2026-05`.

**DRAFT nuevos creados (2)**:
- `mesa-auxiliar-exterior-aluminio-hpl-gd-45x45-etna` → Etna HPL Gran Densidad (175,06 €).
- `mesa-auxiliar-exterior-aluminio-werzalit-60-etna` → Etna Werzalit Ø60 (157,84 €).
Tags: `pendiente-confirmar-proveedor`, `legacy-balliu-consolidado-2026-05`.

### Hallazgo Etna aux

El producto plano Shopify mostraba dimensiones "60 cm" pero la web actual del proveedor dice **45×45×39 cm**. El SKU Werzalit Ø60 sí es de 60 cm — probablemente discontinuado pero a confirmar. El consolidado ACTIVE se queda con la dimensión actual del proveedor (45×45 cm).

### Cómo se ejecutó

```bash
python3 consolidate_balliu_mesas_auxiliares.py            # dry-run
python3 consolidate_balliu_mesas_auxiliares.py --apply    # backup + apply + publish
```

Backup: `backups/mesas_auxiliares_20260517-090517.json` (15 productos).

### Siguiente paso

- **Sub-piloto 3a · Mesa comedor** (Selva, Brunei, Atlanta, Java, Sofia, Capri, Altea, Ágata, Nora — ~25 productos planos, el más complejo).

---

## 2026-05-17 · Sub-piloto 3c cerrado — Mesa de centro exterior HPL (1 consolidado / 15 variantes + 1 DRAFT)

**Paso del flujo:** Sprint catálogo — Familia 3 (Mesas HPL), sub-piloto 3c (Mesa centro)
**Estado:** ✅ Aplicado en producción · consolidado publicado en Online Store + Shop
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_mesas_centro.py`

### Origen y estado previo

- **Proveedor:** Etna Mesa Central (110×60×44,5 cm, aluminio mate).
- **Shopify previo:** 1 producto ya consolidado `balliu-mesa-de-centro-exterior-aluminio-60-cm-510b363e` ACTIVE con 2 variantes "Tablero Hpl" / "Tablero Hpl Gd" (349,90 € / 421,95 €). SKUs BALLIU_ETNA_MESA_CENTRAL_*.

### Decisiones del dueño aplicadas

1. **HPL Gran Densidad no aparece en web actual del proveedor** → producto DRAFT separado nuevo, pendiente confirmación con proveedor.
2. **Chasis (3 colores: Blanco / Tórtola / Aluminio)** → opción visible al cliente.
3. **Color tablero HPL (5: Gris / Blanco / Moonwalk / Skyline / Prado)** → opción visible.
4. **Naming Opción C**: `Mesa de centro exterior · aluminio HPL 110×60 cm`.

### Regla UX descubierta (memorizada)

> Si una característica tiene un único valor, no se añade como opción seleccionable — ir a descripción del producto. Caso 3b mesa alta (chasis único = descripción) vs 3c mesa centro (3 chasis = opción).

### Resultado

| | Antes | Después |
|---|---|---|
| Productos ACTIVE | 1 con 2 variantes Hpl/Hpl Gd | **1 consolidado** con **15 variantes** (Chasis × Color tablero) |
| Productos DRAFT | 0 | **1 nuevo** (HPL Gran Densidad), 1 variante a 421,95 € |
| Opciones | 1 (Tablero) | 2 (Chasis × Color tablero) |
| Naming | "Mesa de centro exterior aluminio \| 60 cm" | "Mesa de centro exterior · aluminio HPL 110×60 cm" |
| Tags duplicados | `match-verde` | Limpiados |
| SKU pattern | BALLIU_ETNA_MESA_CENTRAL_* | `SV-MESACENTRO-<chasis>-<color>` |
| Precio HPL | 349,90 € (desactualizado) | **362,44 €** (Excel × 1.21) en las 15 variantes |
| Precio HPL GD | 421,95 € | **421,95 €** (en DRAFT) |

### Productos resultantes

- **ACTIVE** `balliu-mesa-de-centro-exterior-aluminio-60-cm-510b363e`
  - 15 variantes Chasis(3) × Color tablero(5), todas a 362,44 €.
- **DRAFT** `mesa-de-centro-exterior-aluminio-hpl-gd-110x60` (handle nuevo)
  - 1 variante "HPL Gran Densidad" a 421,95 €.
  - Tags: `pendiente-confirmar-proveedor`, `legacy-balliu-consolidado-2026-05`.

### Cómo se ejecutó

```bash
python3 consolidate_balliu_mesas_centro.py            # dry-run
python3 consolidate_balliu_mesas_centro.py --apply    # backup + apply + publish
```

Backup: `backups/mesas_centro_20260517-084523.json`.

### Siguiente paso

- **Sub-piloto 3d · Mesa auxiliar** (Eva Pro Mini/BCN, Olimpia, Noa aux, Etna aux, Greta — ~14 productos planos).

---

## 2026-05-17 · Sub-piloto 3b cerrado — Mesa alta exterior HPL (1 producto / 2 variantes + 5 DRAFT)

**Paso del flujo:** Sprint catálogo — Familia 3 (Mesas HPL), sub-piloto 3b (Mesa alta)
**Estado:** ✅ Aplicado en producción · consolidado publicado en Online Store + Shop
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_mesas_altas.py`

### Decisión de partida: trocear la Familia 3 en sub-pilotos

Familia 3 (Mesas HPL) tiene ~50 productos planos en Shopify. Se decide trocear en 4 sub-pilotos por complejidad creciente y reducir el blast radius:

- **3b · Mesa alta** ← este sub-piloto
- **3c · Mesa centro**
- **3d · Mesa auxiliar**
- **3a · Mesa comedor** (el más complejo, último)

### Qué se ejecutó

Auditoría cruzada Shopify ↔ Excel ↔ web Balliu (Capri Alta). 6 productos planos en Shopify, todos ACTIVE con 1 variante "Default Title". Web del proveedor confirma que solo siguen vigentes 2 tamaños (60×60, 70×70) en HPL standard.

### Decisiones del dueño aplicadas

1. **Ø70 cm (mesa redonda)**: no figura en web actual del proveedor → **DRAFT**, no se elimina.
2. **HPL Gran Densidad**: no figura en web actual del proveedor → **DRAFT** las 4 SKUs HPL_GD.
3. **Precios desde Excel pestaña `20260508 -Todos `** (la única con IVA bien calculado en columna F y sin IVA en columna I). Se descarta usar otras pestañas (`Balliu`, `Todos`) — tienen columnas F = I (no separadas), no fiables.
4. **Chasis Aluminio**: como descripción de producto, **no como opción** visible.
5. **Naming Opción C**: sin nombre del modelo proveedor (Capri Alta) visible al cliente.

### Resultado

| | Antes (Shopify plano) | Después (consolidado) |
|---|---|---|
| Productos ACTIVE | 6 (con 1 variante c/u) | **1** consolidado con 2 variantes |
| Productos DRAFT | 0 | **5** (Ø70 HPL, Ø70 HPL GD, 60×60 HPL GD, 70×70 HPL GD, duplicado 60×60) |
| Naming | `Mesa alta exterior HPL` × 6 | `Mesa alta exterior · aluminio HPL 110 cm` |
| Tags duplicados | `match-rojo`, `envio:l` | Limpiados; legacy con `legacy-balliu-consolidado-2026-05` |
| Precio 60×60 HPL | €449,90 / €502,93 (caos) | **€456,69** (Excel × 1.21) |
| Precio 70×70 HPL | €529,00 (desactualizado) | **€528,46** (Excel × 1.21) |
| Winner Shopify | — | `balliu-mesa-alta-exterior-hpl-94512eab` |

Variantes ACTIVE finales:
- 60×60 cm — SKU `SV-MESAALTA-60-HPL` — €456,69
- 70×70 cm — SKU `SV-MESAALTA-70-HPL` — €528,46

### Hallazgo importante sobre pestañas del Excel

Solo **`20260508 -Todos `** (con espacio al final) tiene precios correctos:
- Columna F = "Precio Venta (con IVA 21%)" — IVA incluido ✓
- Columna I = "PVP Recomendado" — sin IVA; F = I × 1.21 ✓

Las pestañas `Balliu` y `Todos` tienen F = I (no separadas) → **no usar para precios**. Se memoriza.

### Anomalía detectada en Excel

Filas 222 y 223 del Excel comparten el mismo SKU `BALLIU_60X60_MESA_ALTA_TABLERO_HPL_GD_A3352658` pero con costes distintos (245,33€ vs 263,01€). Por diferencial de precio (HPL → HPL GD ≈ +7-12% en otros tamaños) se deduce que la fila 222 es **HPL standard mal etiquetado como GD**. Se trata como HPL standard para la variante 60×60 activa.

### Cómo se ejecutó

```bash
python3 consolidate_balliu_mesas_altas.py            # dry-run
python3 consolidate_balliu_mesas_altas.py --apply    # backup + apply + publish
```

Backup: `backups/mesas_altas_20260517-082726.json` (6 productos).

### Pendientes que arrastra al repaso final

- Confirmar con proveedor si Ø70 y HPL GD son legacy definitivos o pueden volver a venta.
- Decidir si el handle del winner se renombra a algo más limpio (`mesa-alta-exterior-aluminio-hpl`) en el repaso final con redirect 301.

### Siguiente paso

- **Sub-piloto 3c · Mesa centro** (Etna central, Olimpia central — ~2 modelos).

---

## 2026-05-17 · Familia 2 cerrada — Tumbonas Balliu (19 productos / 787 variantes)

**Paso del flujo:** Sprint adicional — calidad de catálogo (continuación del plan de consolidación)
**Estado:** ✅ Aplicado en producción · todos los productos publicados
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_tumbonas.py`

### Qué se ejecutó

Auditoría cruzada Shopify ↔ Excel ↔ web Balliu de la familia "tumbona". 20 productos planos → **19 productos con variantes ricas** + 1 a DRAFT (Alba).

**Documentos:**
- [`Agents-IA/consolidacion-catalogo.md`](../../Agents-IA/consolidacion-catalogo.md) — actualizado con la Familia 2 completada.
- [`consolidate_balliu_tumbonas.py`](../../consolidate_balliu_tumbonas.py) — nuevo script siguiendo el patrón de parasoles.
- `backups/tumbonas_<timestamp>.json` — snapshots previos (gitignored).

### Decisiones del dueño aplicadas

1. **Chasis con valores reales** (Opción A): cada modelo define sus 1-5 colores reales del proveedor.
2. **Precio Blanco vs "Prestige"** (= cualquier color no-Blanco, más caro).
3. **16 colores tejido como option visible** al cliente.
4. **Tablillas → producto separado** (Carmen T, Lola T, Eva Pro T) en lugar de variante. Carmen T y Lola T se crearon desde cero.
5. **Alba a DRAFT** (no existe en la web Balliu — pendiente verificar).
6. **Naming Opción C**: sin marca proveedor visible.

### Resultado

| Producto | Variantes |
|---|---|
| Eva Pro (tela / tablillas) | 80 + 5 |
| Eva RG / Eva RTG | 32 + 1 |
| Carmen (tela / tablillas) | 80 + 5 |
| Lola (tela / tablillas) | 80 + 5 |
| Noa | 80 |
| Olimpia / Etna / Etna Alta (con ruedas Sí/No) | 96 × 3 = 288 |
| Iris / Marina | 16 + 16 |
| Mini Cannes / Bristol / Marina | 48 + 16 + 32 |
| Colchoneta (3 tejidos) | 3 |
| Alba | DRAFT |
| **Total** | **787 variantes en 19 productos** |

Todos los productos vivos publicados a Online Store + Shop.

### Bugs resueltos

- **Productos con options legacy** (`Color chasis`, `Configuración`): 7 productos tenían options con nombres viejos. `productOptionsCreate` falla en silencio y luego `productVariantsBulkCreate` da `NEED_TO_ADD_OPTION_VALUES`. **Fix**: borrar variantes con `productVariantsBulkDelete`, luego borrar options con `productOptionsDelete strategy:POSITION`, luego re-aplicar consolidación normal.
- **SSL EOF intermitente**: añadidos retries con backoff exponencial.
- **`strategy: DEFAULT` no borra options con múltiples valores** — usar `strategy: POSITION` después de borrar variantes.

### Pendientes

- ⏳ Verificar Alba con el proveedor (descatalogado o nombre antiguo).
- ⏳ Imágenes por variante (todas las familias) — diferido.
- ⏳ Olimpia/Etna/Etna Alta con 96 variantes están al filo del límite Shopify (100/producto).

### Siguiente paso recomendado

**Familia 3 — Mesas HPL Balliu** (~6 productos planos → 2-3 modelos: SOFIA, ATLANTA, JAVA, DIAM, ALTEA). Patrón idéntico al usado en tumbonas.

---

## 2026-05-16 (tarde) · Cierre Familia 1 con Ágora + rename del documento maestro

**Paso del flujo:** completar Familia 1 (Parasoles) + reorganizar la documentación de consolidación
**Estado:** ✅ Familia 1 cerrada · 153 variantes totales

### Qué se ejecutó

#### Ágora creado desde cero
- Implementada la rama `create_new=True` en `consolidate_balliu_parasoles.py` (mutación `productCreate`).
- Bug menor resuelto en el camino: campo `code` no existe en `UserError` para `productCreate` (sí en otros tipos).
- Producto nuevo creado: `parasol-cuadrado-200x200` con 9 variantes y publicado al Online Store + Shop.
- Precios por serie de color del Excel: 6 colores serie 96 a 426,22 € + 3 colores serie 00 a 404,20 €.
- Colisión de "Blanco" resuelta con nombres diferenciados: **"Blanco acrílico"** (96/07) y **"Blanco tela"** (07/00).

#### Documento maestro renombrado
- `Agents-IA/auditoria-balliu-parasoles.md` → `Agents-IA/consolidacion-catalogo.md` (con `git mv`, historial preservado).
- Contenido reestructurado como **índice maestro** del catálogo: una sección por familia, plantilla para escalar.
- Referencias actualizadas en `JOURNAL.md` y `consolidate_balliu_parasoles.py` (docstring).
- `INDEX.md` actualizado.

### Estado final Familia 1

10 productos · **153 variantes** (24 + 64 + 24 + 19 + **9 Ágora** + 3 + 3 + 3 + 2 + 2).

### Siguiente paso recomendado

- **Familia 2: Tumbonas Balliu** — 16 productos planos → ~5 modelos. WebFetch a cada modelo (EVA PRO, CARMEN, LOLA, NOA, OLIMPIA, IRIS, ETNA, MARINA, ALBA).
- O **imágenes por variante** de Familia 1 — el dueño dijo "luego revisamos colores".

El usuario priorizó **continuar con la consolidación** antes de los colores, así que la próxima sesión empezará con tumbonas.

---

## 2026-05-16 · Consolidación piloto Balliu — familia parasoles (9 productos / 144 variantes)

**Paso del flujo:** Sprint adicional — calidad de catálogo (Nivel 2 de la auditoría de duplicados)
**Estado:** ✅ Aplicado en producción · piloto exitoso del patrón de consolidación
**Quién:** sesión interactiva con dueño · script `consolidate_balliu_parasoles.py`

### Qué se ejecutó

Auditoría cruzada Shopify ↔ Excel ↔ web Balliu de la familia "parasol" y consolidación: **15 productos planos → 9 productos con variantes ricas**.

**Documentos generados:**
- [`Agents-IA/consolidacion-catalogo.md`](../../Agents-IA/consolidacion-catalogo.md) — mapeo Excel↔Modelo + 6 decisiones cerradas del dueño.
- [`consolidate_balliu_parasoles.py`](../../consolidate_balliu_parasoles.py) — script de consolidación (dry-run por defecto, `--only`, `--skip-delete`, `--skip-publish`).
- `backups/parasoles_<timestamp>.json` — snapshot completo previo a tocar nada.

### Decisiones del dueño aplicadas

1. **Naming Opción C** — sin nombre del proveedor visible, por característica técnica:
   - `Parasol cuadrado · aluminio 300×300 cm` (Brisa)
   - `Parasol exterior acrílico · mástil regulable Ø200 cm` (Pamela acrílico)
   - `Parasol redondo · aluminio Ø300 cm` (Garbí)
   - `Parasol lateral · aluminio 300×300 cm` (Roma)
   - etc.
2. **SKU derivado por variante** (`SV-BRISA-CAQUI`, `SV-PAMELA-ACR-ANTRACITA-CON-F`...) en lugar del SKU autogenerado del Excel, que NO es del proveedor.
3. **Metafields del producto**:
   - `santavila.proveedor_modelo` (Brisa / Pamela / Ocean / Garbí / Roma / Pie / Base)
   - `santavila.proveedor_grupo` (G1)
   - `santavila.proveedor_sku_original` (preservado para auditoría)
   - `santavila.espacio_principal` (lista)
4. **Metafield de variante** `santavila.color_codigo_proveedor` (96/42, 07/00, etc.) — permite reconstruir el código exacto al pasar pedido a Balliu.
5. **Colores con nombres simples** ("Blanco" en vez de "Blanco (tela Balliu)") — la serie del color queda en el metafield del producto. Excepción: Ágora (cuando se cree en v2) usará "Blanco acrílico" / "Blanco tela" por colisión.
6. **Bases de hormigón con precios invertidos** según decisión: 25 kg = 51,23 € · 30 kg = 102,16 € (antes estaban al revés).

### Resultado en producción

| Producto Shopify | Variantes | Precio | Canales |
|---|---|---|---|
| Parasol cuadrado · aluminio 300×300 cm (Brisa) | 3 | 1.045,32 € | Online Store + Shop |
| Parasol exterior acrílico · mástil regulable Ø200 cm (Pamela acr.) | 24 | 413,19 € | OS+Shop |
| Parasol exterior · mástil regulable 16 colores Ø200 cm (Pamela tela) | 64 | 384,37 € | OS+Shop |
| Parasol exterior acrílico · Ø200 / Ø250 cm (Ocean acr.) | 24 | 398,10 / 414,67 € | OS+Shop |
| Parasol exterior · 16 colores Ø200 / Ø250 cm (Ocean tela) | 19 | 304,13 / 381,54 € | OS+Shop |
| Parasol redondo · aluminio Ø300 cm (Garbí) | 3 | 1.045,32 € | OS+Shop |
| Parasol lateral · aluminio 300×300 cm (Roma) | 3 | 1.897,36 € | OS+Shop |
| Pie de parasol · 40 kg | 2 | 164,14 / 126,88 € | OS+Shop |
| Base de hormigón para parasol | 2 | 51,23 / 102,16 € | OS+Shop |
| **Total** | **144** | | |

**Productos eliminados (6):**
- 4 duplicados puros (Pamela acrílico `-2/-3`, Pamela tela `-2/-3`).
- 2 absorbidos como variante (pie RE, base 30 kg).

**Pendiente v2 (Ágora):** producto que existe en el Excel pero no en Shopify. Requiere `productCreate` desde cero. Documentado en el script como `create_new=True`.

### Bugs resueltos en el camino

- **`gql()` doblando `data["data"]`** en mi función helper. Corregido con `sed s|r\["data"\]\["|r\["|`.
- **Query `tag:envio:xs` devolvía 0** (no por bug previo): aplicado a productos via API.
- **Option value rename**: el piloto de Brisa quedó con "Blanco (tela Balliu)". Fix vía `productOptionUpdate` con `optionValuesToUpdate`.
- **`COLOR_CODES` global ambiguo** (Arena y Azul existen en serie 96 y serie 00): refactorizado a `color_code(color, serie)` con la serie definida por producto.

### Lo que NO se ha hecho (queda para próximas sesiones)

- **Ágora** — crear desde cero (9 variantes con precio por serie de color).
- **Imágenes por variante** — actualmente cada producto mantiene su galería original. Próxima iteración: extraer del JSON scrapeado y mapear color → imagen.
- **Consolidar otras familias Balliu** — tumbonas (16 productos → ~5 modelos), mesas HPL (varios), mesas auxiliares, sillas Etna/Bruna/Selva. Patrón ya validado.
- **Limpiar tags antiguos visibles** (`Balliu`, `match-verde`): tarea F0-02/F0-03 del backlog, no parte de la consolidación.
- **Confirmar peso real de las bases de hormigón con el proveedor** antes del primer pedido (etiquetas físicamente podrían estar invertidas también).

### Patrón validado para escalar

El piloto demuestra que el flujo siguiente funciona end-to-end y se puede aplicar a las otras familias del catálogo:

```
1. WebFetch a la web del proveedor para extraer matriz de variantes real.
2. Cruzar SKUs Excel ↔ modelo proveedor por precio + descripción.
3. Decisiones del dueño sobre naming, ambigüedades y precios.
4. Script declarativo con productos como `dict` (PRODUCTS).
5. Dry-run → apply piloto (--only) → apply resto → delete + publish.
6. Backup previo, reporte CSV, metafields para preservar info original.
```

### Siguiente paso recomendado

Aplicar el mismo patrón a la próxima familia con duplicación (tumbonas Balliu, 16 productos planos). O bien resolver Ágora (rápido, ~30 min) antes de pasar a la siguiente familia.

---

## 2026-05-14 · Auditoría de duplicados + 120 productos invisibles + activación parcial

**Paso del flujo:** validación previa al test de checkout
**Estado:** ⚠️ Hallazgos críticos documentados, decisiones diferidas

### Qué se ejecutó

Mientras se preparaba el test de los 5 escenarios de envío, salieron dos hallazgos importantes que no estaban en la auditoría original (faltaba scope `read_publications`):

#### 1. 120 de 235 productos ACTIVE están publicados a 0 canales (invisibles en la web)

Distribución: **115 productos visibles** (≈ todos los Hevea) y **120 invisibles** (≈ todo el catálogo Balliu). Cuando se importó Balliu se quedaron sin publicar al canal Online Store. La auditoría inicial no lo detectó porque el scope `read_publications` no estaba en el token viejo.

**Acción tomada:** se han publicado **8 productos** al canal Online Store + Shop para desbloquear el test inmediato:
- 4 fundas protectoras (necesarias para el Escenario 1 XS)
- 2 parasoles acrílicos (sacados de DRAFT a ACTIVE hoy)
- 1 cojín exterior (sacado de DRAFT, sin imagen — para test)
- 1 limpiador para mobiliario (sacado de DRAFT — para test)

**Pendiente:** decidir si publicar los **~106 productos Balliu restantes invisibles**. La tienda está bajo password page → publicar no expone nada al público. Es bug operativo histórico, no decisión deliberada.

#### 2. Duplicados en el catálogo (especialmente parasoles)

Detonante: el dueño vio "el parasol 4 veces" en la búsqueda del Admin. Auditoría completa con tres niveles:

- **Nivel 1 — Duplicados puros (~9 productos eliminables)**: mismo SKU + handle con sufijo `-2/-3` (parasol `236bd5f0`×3, parasol `82e48b2d`×3, mesa alta HPL `a3352658`×2, silla Bruna `94b6e5b5`×2, etc.).
- **Nivel 2 — Variantes mal modeladas (~70-80 productos en 7-8 familias)**: productos físicamente distintos del proveedor con título genérico repetido (Tumbona resina × 16, Mesa alta HPL × 6, etc.). NO son duplicados — se deben consolidar como variantes en Sprint posterior.
- **Nivel 3 — SKUs reusados a propósito por Hevea** (`557-010147`, `557-010884`): documentado ya en PROYECTO.md, no se tocan.

**Acción tomada:** documentación completa en [`Agents-IA/auditoria-productos.md`](../../Agents-IA/auditoria-productos.md). Diferido por decisión del dueño — no se aborda en este sprint.

### Activación temporal de DRAFTs para test

Se activaron 4 productos que estaban en DRAFT, **con `inventoryItem.tracked = false`** (stock infinito virtual) para testing. Snapshot del estado previo en `drafts_activation_state.json`. Para revertir cuando termine el test, reaplicar:

```
status: DRAFT (los 4)
inventoryItem.tracked: true (los 4)
```

### Decisiones pendientes que quedan abiertas

1. **¿Publicar los ~106 productos Balliu invisibles ahora?** Recomendado SÍ (bug operativo, tienda bajo password page). Trivial técnicamente.
2. **¿Eliminar los ~9 duplicados puros (Nivel 1) antes del test de checkout?** Recomendado SÍ, pero el dueño lo difiere.
3. **¿Cuándo abordar consolidación de variantes (Nivel 2)?** Recomendado antes del Sprint 4 (rediseño home) — sin consolidar la home muestra catálogo redundante.

### Cosas que actualizar en docs cuando se aborden las tareas

- `PROYECTO.md §3 Balliu`: añadir nota sobre el bug "no publicados al Online Store al importar" como aprendizaje operativo.
- `BACKLOG_SANTAVILA.md`: añadir tarea **F0-08b — Publicar los productos Balliu invisibles al Online Store** + **F0-08c — Eliminar duplicados puros del Nivel 1** + ampliar F0-04 con referencia a `auditoria-productos.md`.
- `AUDITORIA_SANTAVILA.md`: actualizar §1.5 "Apps instaladas / Channels" para reflejar que `resourcePublicationsCount` ahora sí se audita (scope `read_publications` disponible).

### Siguiente paso recomendado

El test de los 5 escenarios de envío puede continuar tal como estaba previsto. Los productos necesarios están publicados. Los hallazgos no bloquean.

Después del test, decisión por parte del dueño sobre las 3 tareas pendientes arriba.

### Validación del sistema de envío ✅ (final del día)

Tests de los 5 escenarios de envío ejecutados por el dueño vía Draft Orders en Admin. **Resultado: todos OK.** Los 3 shipping profiles (XS / M / L) aplican correctamente, el umbral de envío gratuito > 500€ funciona como esperado, y las 271 variantes asignadas vía API responden con su tarifa correspondiente en checkout preview.

**Estado final del sistema de envío al cierre del día:**
- 3 shipping profiles vivos en producción.
- 271 variantes asignadas correctamente por categoría volumétrica.
- 110 productos Balliu siguen invisibles (0 canales) — diferido.
- ~9 duplicados puros del Nivel 1 siguen en catálogo — diferido.
- 4 productos previamente DRAFT siguen ACTIVE con `inventoryItem.tracked=false` (snapshot en `drafts_activation_state.json` para revertir cuando se decida).

### Estado de tareas para la próxima sesión

| Tarea | Estado | Documento |
|---|---|---|
| Publicar los ~106 Balliu invisibles | Pendiente decisión | Este journal |
| Eliminar duplicados puros Nivel 1 | Pendiente decisión | `Agents-IA/auditoria-productos.md` |
| Consolidar variantes Nivel 2 | Diferido a Sprint posterior | `Agents-IA/auditoria-productos.md` |
| Decidir status final de los 4 DRAFTs activados (mantener o revertir) | Pendiente | Snapshot en `drafts_activation_state.json` |
| F0-09 `shopify theme pull` (ya tenemos `read_themes`) | Pendiente | `docs/santavila/BACKLOG_SANTAVILA.md` |
| F1-01 — 31 metafield definitions restantes | Pendiente | `docs/santavila/DATA_MODEL_SANTAVILA.md` |

---

## 2026-05-14 · Setup completo de Shipping Profiles + nueva app OAuth con scopes amplios

**Paso del flujo:** ejecución de la política de envío + ampliación de capacidad técnica
**Estado:** ✅ Aplicado en producción
**Quién:** sesión interactiva, app `Santavila Admin` creada desde cero en Partner Dashboard.

### Qué se ejecutó

**A. Creación de app nueva con scopes amplios.** Tras perder acceso al Partner Dashboard de la cuenta dueña de `API-Products`, se ha creado app nueva `Santavila Admin` (Client ID `1b30f2bd…36126`) con 18 scopes que cubren Sprint 1-2 completo:

```
read_products, write_products, read_files, write_files,
read_content, write_content, read_shipping, write_shipping,
read_themes, write_themes, read_locales,
read_translations, write_translations,
read_orders, write_orders, read_inventory, write_inventory,
read_publications, write_publications
```

Token capturado vía OAuth flow (`get_shopify_token.mjs` adaptado para leer credentials desde `.env`/`.env.local`). Token formato `shpat_…` (38 chars) guardado en `.env.local` como `SHOPIFY_ACCESS_TOKEN`. El token viejo (`shpca_…`) sigue en `.env` como fallback pero ya no se usa (mi script Python lee primero `.env.local`).

**B. Shipping Profiles creados manualmente en Admin.** 3 custom profiles, cada uno con 1 shipping option flat + checkbox "Offer free shipping" min 500€:

| Profile | Tarifa | Min gratis |
|---|---|---|
| `Envío XS - Accesorios` | 9,95€ | 500€ |
| `Envio M - Mediano` | 29,95€ | 500€ |
| `Envio L - Voluminoso` | 57,95€ | 500€ |

Zone: `Pen+Baleares · Spain (48 of 52 provinces)`. Canarias, Ceuta y Melilla excluidas (decisión de política).

**C. Asignación masiva de productos vía API.** Script nuevo [`assign_products_to_shipping_profiles.py`](../../assign_products_to_shipping_profiles.py): lee tags `envio:xs|m|l` aplicados ayer, obtiene variant IDs y los asocia al profile correspondiente vía `deliveryProfileUpdate`. Resultado:

| Profile | Variantes asignadas |
|---|---|
| Envío XS - Accesorios | 10 |
| Envio M - Mediano | 116 |
| Envio L - Voluminoso | 145 |
| **Total** | **271 variantes** · 0 errores |

### Bugs resueltos en el camino

- **Query Shopify por tag con `:`**: la sintaxis `tag:envio:xs` devolvía 0 resultados porque el parser corta en el primer `:`. Corregido a `tag:'envio:xs'` (comillas simples obligatorias). Documentado en el script.
- **CLIENT_SECRET literal del placeholder**: por darle un comando con `"el-secreto-que-has-copiado"` como ejemplo, el dueño lo pegó literal en `.env.local`. Reemplazado por el real (`shpss_…`, 38 chars).
- **App automation token ≠ Admin API token**: el botón "Create token" de Partner Dashboard genera un token de prefix `atkn_` para CI/CD de la app, NO sirve para Admin API. Hay que pasar por OAuth flow → token `shpat_…`. Anotado para no repetir.
- **Nombre de variable**: el token nuevo se pegó suelto en `.env.local` sin la clave `SHOPIFY_ACCESS_TOKEN=` delante. Renombrado y arreglado.
- **Error handling de `get_shopify_token.mjs`**: antes crasheaba con `JSON.parse` cuando Shopify devolvía HTML de error. Reescrito para leer el body como texto, detectar content-type no-JSON y reportar un mensaje claro con la primera parte de la respuesta.
- **Lectura de `.env`/`.env.local`**: scripts y `get_shopify_token.mjs` adaptados para probar 3 nombres por orden de prioridad: `.env.local` (gana) > `.envlocal` > `.env`.

### Decisiones operativas confirmadas

- **Coexistencia de apps**: la app vieja `API-Products` (token `shpca_…`) sigue funcional pero con scopes limitados. La nueva `Santavila Admin` (token `shpat_…`) es la nueva fuente de verdad. El `.env` antiguo se mantiene como red de seguridad mientras dura la transición.
- **Zone Pen+Baleares**: incluye Baleares al mismo coste que península. **Pendiente**: confirmar con proveedores si el coste real Baleares justifica un recargo (probablemente sí, +20-40€ por ferry). Por ahora se asume internamente.
- **5 escenarios de validación** del [SHIPPING_PROFILES_SETUP.md](SHIPPING_PROFILES_SETUP.md) pendientes de probar en checkout preview.

### Estado de bloqueadores

| # | Bloqueador | Estado |
|---|---|---|
| 1 | Política `compareAtPrice` | ✅ |
| 2 | PVP Balliu | ✅ |
| 3 | WhatsApp comercial | ⏸ Esperando SIM |
| 4 | Política envío Balliu | ✅ Implementada en producción |
| 5 | Garantía Balliu | ✅ |
| 6 | Theme versionado dónde | 📝 Se decide al ejecutar F0-09 |
| 7 | **Scopes OAuth ampliados** | ✅ Resuelto con app nueva |

### Siguiente paso recomendado

Sprint 1 sigue avanzando. Tres tareas siguientes en orden:

1. **Validar 5 escenarios en checkout preview** (Paso 4 del SHIPPING_PROFILES_SETUP.md). Especialmente Escenario 3 (multi-categoría sin llegar a 500€ → confirmar que se suman tarifas) y Escenario 5 (multi-categoría + ≥500€ → gratis).
2. **F0-09 — `shopify theme pull`** (~20 min). Ya tenemos `read_themes` activo. Desbloquea toda la Fase 0 visible.
3. **F1-01 — crear los 31 metafield definitions restantes** del namespace `santavila` (`santavila.envio_categoria` ya cuenta como el 1º de 32).

### Reclasificaciones de envío pendientes (anotadas en entrada anterior)

- `balliu-colchoneta-para-tumbona-0e9a3256` (asignada a L, probablemente M)
- `balliu-base-de-parasol-*` y `balliu-pie-de-parasol-*` (asignadas a L, probablemente M)

Cuando se revisen, basta con relanzar `apply_shipping_categories.py --apply --only-handles ...` y luego `assign_products_to_shipping_profiles.py --by-name --apply` (mueve las variantes al profile correcto).

---

## 2026-05-14 · Decisiones estratégicas cerradas (envío, garantía, WhatsApp)

**Paso del flujo:** desbloqueo de pre-Sprint 1
**Estado:** ✅ 3 decisiones cerradas · 1 en espera de hardware
**Quién:** sesión interactiva con dueño del negocio.

### Decisiones cerradas

#### 1. Garantía Balliu = 3 años ✅
Misma cobertura que Hevea. **F0-12 (página Garantía) desbloqueada.** El texto base puede usar "Garantía 3 años en todo el catálogo, ofrecida por nuestros proveedores españoles" sin diferenciar por marca.

#### 2. Política de envío — tarifas volumétricas

Decidida estructura por **3 tiers + umbral de gratuidad**, basada en clasificación de los 281 SKUs del catálogo (script de análisis ad-hoc sobre hoja `20260508 -Todos `):

| Tier | Tarifa cliente | Cubre | # SKUs | % catálogo |
|---|---|---|---|---|
| **XS** | 9,95€ (1 ud) / 14,95€ (2 ud) / 19,95€ (3-4) / 24,95€ (5-8) / 29,95€ (9+) | Cojines, fundas, limpiador, accesorios pequeños | 10 | 4 % |
| **M** | 29,95€ plano | Mesa auxiliar/centro/lateral, mesa ≤ 80 cm, silla individual, taburete, reposapiés, parasol < 250 cm Ø, accesorios resina | 134 | 48 % |
| **L** | 57,95€ plano | Mesa comedor, sofá, conjunto, tumbona, banco, balancín, cama balinesa, parasol ≥ 250 cm Ø, pérgola | 137 | 49 % |
| **Gratis** | 0 € | Pedidos con **subtotal del carrito > 500 €** | — | — |

**Umbral gratuito = 500€** (descartado 400€ para alinear con el AOV objetivo del modelo financiero `00_SUPUESTOS`). Con 500€, **131/281 SKUs (47%)** activan gratis por sí solos, vs 162/281 (58%) con 400€ — diferencia de 31 SKUs en la franja 400-500€ que ahora sí pagan envío. Ese tramo es importante porque es donde está el AOV de campañas Meta/Google y conviene que el cliente lo asuma para que el modelo no pierda margen ahí.

**Validación financiera** (sobre simulación 1 producto/pedido):
- 53% de los pedidos cobran envío al cliente.
- 47% activan gratis → coste interno asumido ≈ 49€ medio por pedido.
- Ratio envío/PVP en el tramo cobrado: 16-30% (coherente con dato real Hevea: mediana 11% a 50€ planos).

**Pendiente operativo:** confirmar tarifa real de Balliu para península. Mientras no llegue, asumimos coste interno ≈ 50€ por pedido Balliu sin gratuidad (mismo orden de magnitud que Hevea). Cuando llegue la tarifa, se rellena la columna `Coste Envío` (J) en `20260508 -Todos ` y el modelo financiero (`02_UNIT_ECONOMICS_SKU`) recalcula automáticamente.

**F0-11 (página Entrega) desbloqueada** con texto definitivo.

#### 3. WhatsApp comercial — en espera ⏸

Pendiente de tarjeta SIM. Cuando llegue, se constata en el proyecto.

**Implicación operativa para Sprint 1:**
- F0-14 (página Contacto): se crea **con email `hola@santavila.com` + formulario nativo Shopify**, sin botón WhatsApp.
- F2-10 (CTA flotante WhatsApp): queda diferida hasta que la SIM esté operativa. Sin entrada en el Sprint actual.

Nota recordatoria: cuando llegue el número, hay tres puntos del theme/sitio donde añadirlo — barra de confianza, footer, página Contacto, CTA secundario en PDPs. Anotado para no olvidar.

#### 4. Theme — dónde versionarlo (pendiente)

Sigue sin decidirse. Recomendación de la auditoría: versionar en `theme/` dentro de este mismo repo. Se decide al ejecutar F0-09 (`shopify theme pull`).

### Resumen del estado de los 6 bloqueadores originales

| # | Bloqueador | Estado |
|---|---|---|
| 1 | Política `compareAtPrice` | ✅ Resuelto (entrada 2026-05-13) |
| 2 | PVP Balliu | ✅ Resuelto (entrada 2026-05-13) |
| 3 | WhatsApp comercial | ⏸ En espera de SIM |
| 4 | Política envío Balliu | ✅ Resuelto (3 tiers + umbral 500€) |
| 5 | Garantía Balliu | ✅ Resuelto (3 años, misma que Hevea) |
| 6 | Theme versionado dónde | 📝 Se decide al ejecutar F0-09 |

### Aplicación técnica de la clasificación de envío (2026-05-14, mismo día)

Tras cerrar la política, se ha ejecutado la parte automatizable:

- **Entregables nuevos:**
  - [`apply_shipping_categories.py`](../../apply_shipping_categories.py) — script Python, mismo patrón que `sync_prices_to_shopify.py` (dry-run por defecto, `--apply`, `--limit`, `--only-handles`).
  - [`SHIPPING_PROFILES_SETUP.md`](SHIPPING_PROFILES_SETUP.md) — guía paso a paso para configurar los 4-5 shipping rates en Admin.

- **Metafield definition creada manualmente:** `santavila.envio_categoria` (single_line_text_field, valores controlados `xs|m|l`).

- **Apply ejecutado contra producción:**
  - 225 productos procesados (los 281 SKUs de la hoja maestra incluyen variantes que comparten handle).
  - **222 ACTUALIZADO · 3 SIN_CAMBIOS · 0 errores.**
  - Distribución final: **XS=6, M=93, L=126.**
  - Cada producto ahora tiene tag `envio:xs|m|l` y el metafield `santavila.envio_categoria`.

- **Reclasificaciones a revisar manualmente (heurística automática es conservadora):**
  - `balliu-colchoneta-para-tumbona-0e9a3256` → marcado **L**. Por nombre no contiene "cojin"/"funda" así que cae en default. Probablemente debería ser **XS** o **M** según peso real. Validar.
  - `balliu-base-de-parasol-*` y `balliu-pie-de-parasol-*` → marcado **L**. Una base/pie de parasol típicamente pesa 15-30 kg. Si la mayoría son <20 kg conviene bajar a **M** (29,95€) — más justo para el cliente. Validar.

- **Bug menor encontrado en docs:** PROYECTO.md menciona `.envlocal` pero el archivo real es `.env.local`. El script ahora prueba 3 nombres por compatibilidad. **Pendiente:** actualizar PROYECTO.md para reflejar la realidad y unificar `sync_prices_to_shopify.py` con el mismo patrón.

- **Estado del usuario:** ejecutando Paso 3 del SETUP (crear las 5 rates en Admin Shopify) en paralelo a este apply. Validación de checkout queda como tarea siguiente.

### Siguiente paso recomendado

Con 5 de 6 bloqueadores cerrados y la clasificación de envío ya en producción:

1. **Validar 5 escenarios en checkout preview** (Paso 4 del [SHIPPING_PROFILES_SETUP.md](SHIPPING_PROFILES_SETUP.md)). Confirmar especialmente Escenario 5 (multi-categoría + umbral 500€ → gratis) que es el más sensible.
2. **Revisar las reclasificaciones marcadas arriba** (colchoneta, bases/pies de parasol). Si hay que mover de L→M, basta `python3 apply_shipping_categories.py --apply --only-handles handle1,handle2` después de editar la heurística.
3. **F0-09 — `shopify theme pull` (20 min).** Desbloquea Fase 0 visible (footer, barra de confianza, badges).
4. **F1-01 — crear los 32 metafield definitions vacíos en Admin (45-60 min).** Lista en [`DATA_MODEL_SANTAVILA.md`](DATA_MODEL_SANTAVILA.md). No rompe nada y desbloquea fases 2-7.

> Nota: la metafield definition `santavila.envio_categoria` creada hoy **ya es 1 de los 32** del modelo de datos. Quedan 31.

---

## 2026-05-13 · Sincronización masiva de precios a Shopify con redondeo psicológico

**Paso del flujo:** F0-01 redefinido — `sync_prices_to_shopify.py`
**Estado:** ✅ Aplicado en producción (`mueblesexterior.myshopify.com`)
**Quién:** sesión interactiva, script existente extendido con `compareAtPrice` + redondeo por segmento.

### Qué se ejecutó

- Extensión de `sync_prices_to_shopify.py`: añadidas funciones `psy_price`, `psy_compare` y `_round_compare_high`; nueva flag `--skip-compare`; query y mutación GraphQL incluyen ahora `compareAtPrice`; reporte CSV con 2 columnas nuevas (`compare_antes` / `compare_despues`).
- Mapeo confirmado contra hoja `20260508 -Todos`:
  - Col E "Coste neto (sin IVA)" → `inventoryItem.cost` (sin redondear).
  - Col F "Precio Venta (con IVA 21%)" → `variant.price` (con redondeo psicológico).
  - `variant.compareAtPrice` = `price_bruto × 1.10` (≥ 50 €) o `× 1.30` (< 50 €), redondeado limpio.
- Reglas de redondeo acordadas **segmentando por PRICE bruto** (no por coste literal del enunciado del usuario — 63/281 productos caían en segmento distinto y los precios resultantes eran más naturales así):
  - **< 50 €**: price termina en .95 — compareAt = bruto × 1.30, entero .00.
  - **50–500 €**: price .95; si cae en `[umbral, umbral×1.05]` baja a `umbral-0.10` (ej. 104→99.90). CompareAt = bruto × 1.10 con mismo truco (`umbral-0.05`).
  - **> 500 €**: price sin decimales, sube al siguiente entero terminado en 0/5/9. CompareAt = bruto × 1.10, busca número "limpio" (100>50>25>10) dentro de `[price_psy×1.05, price_psy×1.12]`.
- Prueba en 1 handle (`balliu-parasol-para-terraza-aluminio-300-cm-3b7e77d1`) → resultado verificado vía Admin GraphQL: price 1.049 €, compareAt 1.150 €, cost 561,54 €.
- Apply masivo a los 224 handles restantes.

### Entregables

- `sync_prices_to_shopify.py` — script extendido con redondeo psicológico y `compareAtPrice`.
- `sync_prices_report.csv` — gitignored, contiene los 281 cambios variant-a-variant.

### Resultado del apply masivo

| Métrica | Valor |
|---|---|
| Handles procesados | 225 / 225 |
| Variantes actualizadas | 270 |
| Sin cambios | 1 (parasol de la prueba previa) |
| Errores | **0** |

**Impacto económico agregado** (dry-run previo, sobre 271 variantes):

- Suma total de prices: **200.710,59 € → 249.326,65 €** (`+48.616 €  / +24,2 %`).
- 115 variantes suben (mediana +46,5 %). Productos NO-Balliu (sofás, sillones, mesas HPL) estaban en Shopify muy por debajo del PVP del Excel.
- 156 variantes bajan (mediana -9,0 %). Productos Balliu estaban en Shopify por encima del PVP del Excel — bajadas ~-21 % consistentes.
- Caso anómalo conocido y aceptado: `balliu-silla-exterior-con-brazos-resina-estilo-funcional…` baja de 251,25 € a 89,95 € (-64 %); revisión del Excel confirmaba coste/PVP correctos.

### Hallazgos clave

- **F0-01 cambió de naturaleza.** El backlog original planteaba VACIAR `compareAtPrice` en bulk para que la tienda dejara de parecer "siempre rebajada". Decisión tomada hoy: en vez de vaciar, **reestructurar** con `compareAtPrice ≈ price × 1.10` (o × 1.30 en productos < 50 €) usando números psicológicos limpios. Resultado: tachado discreto que comunica "buen precio" sin gritar saldo. La tienda ya no tiene compareAt errático (el `980 € → 809,92 €` de BRANDON-1 que disparó el hallazgo original ya no existe — el sillón ahora tiene `price 1189 €` / `compareAt 1300 €` = -8,5 %).
- **Decisión Balliu cerrada** (era §3.5 del journal del Paso 1): SÍ se aplica el PVP recomendado Balliu del Excel. La estrategia diferida queda obsoleta.
- **El precio actual en Shopify difería significativamente del PVP del Excel.** ~47 % más bajo en muchos productos NO-Balliu — sugiere que el catálogo Hevea original se subió con un margen propio inferior al de la tarifa del proveedor. Importante recordarlo si se compara métrica histórica de conversión: el AOV va a cambiar a partir de hoy.

### Decisiones tomadas que cierran bloqueadores del journal anterior

| Bloqueador previo | Estado tras hoy |
|---|---|
| ¿`compareAtPrice` se vacía en masa o producto a producto? | **Resuelto.** Ni una cosa ni otra: se reestructura con regla psicológica `+10%` (o `+30%` en < 50 €). |
| ¿Aplicar PVP recomendado Balliu (156 SKUs bajan ~22 %) o markup propio? | **Resuelto.** Aplicado el PVP recomendado del Excel (con IVA, redondeado psicológicamente). |

### Prioridades vivas (sin cambios respecto al journal anterior)

F0-02 (vendor → Santavila), F0-03 (limpiar tags B2B), F0-07 (2 productos sin imagen), F0-09 (theme pull), F1-01/F1-02 (metafield y metaobject definitions). Todas siguen pendientes.

### Siguiente paso recomendado

- **Validación visual ligera:** abrir 4-5 PDPs en la admin de Shopify y confirmar que el tachado se renderiza con descuento entre 5-12 % y que no hay precios con decimales inesperados en gama alta.
- Cuando el pricing esté validado por el dueño, retomar **F0-02 → F0-03 → F0-09** como bloque siguiente de la Fase 0.

---

## 2026-05-13 · Cierre administrativo del Paso 1 (auditoría)

**Paso del flujo:** 1 — `00_PROMPT_ARRANQUE_AUDITORIA.md`
**Estado:** ✅ Entregables ya existentes. Sin reejecución.
**Quién:** snapshot original generado el **2026-05-06** contra `mueblesexterior.myshopify.com` vía Admin GraphQL API 2026-01 (autenticado como `hola@santavila.com`).

### Qué se ejecutó hoy

- Revisión de los 4 documentos ya presentes en `docs/santavila/`.
- Creación de este `JOURNAL.md` como registro vivo del plan.
- Decisión deliberada de **no regenerar** los documentos para no sobrescribir trabajo válido (la auditoría es de hace 7 días, sigue siendo representativa).

### Entregables vigentes

| Documento | Líneas | Estado |
|---|---|---|
| [`AUDITORIA_SANTAVILA.md`](AUDITORIA_SANTAVILA.md) | 324 | ✅ Completo, con datos reales del catálogo |
| [`BACKLOG_SANTAVILA.md`](BACKLOG_SANTAVILA.md) | 717 | ✅ Tareas con IDs estables `F0-01`, `F1-02`, … |
| [`DATA_MODEL_SANTAVILA.md`](DATA_MODEL_SANTAVILA.md) | 450 | ✅ 32 metafields `santavila.*` + 8 metaobjects `sv_*` definidos |
| [`THEME_PLAN_SANTAVILA.md`](THEME_PLAN_SANTAVILA.md) | 366 | ✅ 19 secciones `sv-*` planificadas. Asume `shopify theme pull` previo (F0-09) |

### Hallazgos clave (lo más cargado de información)

#### Estado real del catálogo (snapshot 2026-05-06)
- **235 productos**: 231 ACTIVE, 4 DRAFT (cifras de la API; difieren de los 252 anotados en `PROYECTO.md` del 24/04 — la tienda ha movido catálogo entre fechas).
- **Distribución por vendor real:** Balliu 120, Hevea 115.
- **7 colecciones**, todas por tipo de mueble. Cero con descripción ni SEO.
- **0 metafields del namespace `santavila`**. **0 metaobjects.** Greenfield total.
- **0 productos con `santavila.producto_hero`** marcado.

#### Bloqueadores de percepción premium (P0)
1. **Descuento permanente en toda la tienda.** BRANDON-1: `compareAtPrice=980€` / `price=809,92€`. Confirmado: la tienda hoy parece "siempre rebajada".
2. **Vendor real expuesto.** `vendor = "Hevea"` o `"Balliu"` en los 235 productos. Algunos handles llevan prefijo `balliu-…` que se ve en URL.
3. **Tags B2B expuestos al cliente final.** `match-verde / match-rojo / match-amarillo` en los 120 productos Balliu (probablemente vienen de la app "Wholesale Pricing Discount B2B"). Tag `hostelería` visible en PDPs residenciales.
4. **Typo público en H1**: colección `sillones-de-exterior` con título `"Sofas de exterior"` (sin tilde, y handle desalineado del título). Es H1 + URL al mismo tiempo.

#### Bloqueador estructural (P0)
5. **Modelo de datos = 0.** Plazo, garantía, montaje, material estructurado, espacio, mantenimiento, peso, bultos: nada existe como metafield. La información vive dispersa en HTML libre y en `Santavila.xlsx`. **Sin esta capa, las fases 2-7 del plan son cosmética**.

#### Otros hallazgos relevantes
- **71 productos sin ALT** en imagen principal. **2 productos sin imagen principal.**
- **21 productTypes para 235 productos** con duplicidades por capitalización/acentos (`Sofá`/`Sofa`, `Accesorios`/`Accesorio`).
- **Peso del producto = 0 kg** detectado en BRANDON-1. Probablemente generalizado. Dato logístico crítico.
- **Idioma en producto:** 100 % español (no hay títulos en inglés). Bien.
- **Idioma en theme/footer/correos:** no auditable hoy — scope OAuth actual NO incluye `read_themes` ni `read_content`. Marcado como pendiente de inspección visual.
- **Imágenes de proveedor expuestas en URL** vía prefijo `balliu-` en handles. Conviene migrar nombre en futuras altas pero **NO cambiar handles vivos sin redirect 301** (F0-05 contempla esto solo para la colección con typo).

### Prioridades vivas (P0 — Fase 0 + arranque Fase 1)

| ID | Tarea | Por qué es P0 |
|---|---|---|
| **F0-01** | Eliminar `compareAtPrice` permanente | Toda la tienda parece rebajada |
| **F0-02** | `vendor = "Santavila"` + crear `santavila.proveedor` interno | Marca coherente |
| **F0-03** | Limpiar tags `Hevea`, `Balliu`, `match-*`, `hostelería` visibles | Datos internos en storefront |
| **F0-07** | Resolver los 2 productos sin imagen principal | No se pueden vender así |
| **F0-09** | `shopify theme pull` del theme actual | Bloquea toda la Fase 0 visible (F0-10, F0-15, F0-16) |
| **F1-01** | Crear los 32 metafield definitions `santavila.*` | Palanca de todo lo demás |
| **F1-02** | Crear los 8 metaobject definitions `sv_*` | Palanca |
| **F1-03** | Poblar `sv_supplier` con Hevea y Balliu | Base para F0-02 |

Fase 0 completa (idioma, footer, claims, páginas Entrega/Garantía/Mantenimiento, barra de confianza, badges de valor) se ataca en paralelo a Fase 1 — son tareas independientes.

### Decisiones pendientes que bloquean el siguiente paso

Antes de pasar al **prompt 02 (sprints)** y empezar a ejecutar Sprint 1 sobre Shopify, hay decisiones de negocio que cerrar. Ya están listadas en `plan_santavila.md §24` y se reflejan aquí filtradas por las que bloquean acciones concretas:

1. **¿Hay WhatsApp comercial?** Bloquea F0-14 (página Contacto) y F2-10 (CTA flotante).
2. **¿`compareAtPrice` se vacía en masa o se decide producto a producto?** Bloquea F0-01.
3. **¿Política Balliu de envío gratuito a península?** Bloquea texto de F0-11 (página Entrega). Hevea ya está confirmado (>900€).
4. **¿Garantía Balliu confirmada?** Hevea = 3 años validados. Balliu = pendiente. Bloquea F0-12 y los datos de `garantia_resumen`.
5. **¿Aplicar PVP recomendado Balliu (156 SKUs bajan ~22%) o mantener markup propio?** Decisión comercial diferida según `PROYECTO.md §3.c`. No bloquea el Sprint 1 pero condiciona la home y los productos héroe.
6. **¿Theme actual versionar en este repo o en uno aparte?** F0-09 sugiere versionar en `theme/` dentro del repo.

### Riesgos no resueltos del entorno

- **Scopes OAuth insuficientes para auditar todo.** El token actual lleva `read_products,write_products,read_files,write_files`. **Faltan:** `read_content` (páginas, navegación, policies), `read_locales`, `read_themes`. Antes del Sprint 1, ampliar scopes en la app del Partner Dashboard, generar nuevo token y guardar en `.envlocal`.
- **Referencia rota detectada:** `BACKLOG_SANTAVILA.md` y `DATA_MODEL_SANTAVILA.md` apuntan a `../../plan_santavila_shopify/plan_santavila.md`, pero el plan vive en `Agents-IA/plan_santavila.md`. Conviene corregir los enlaces. **No es bloqueante** — el contenido es correcto.
- **Score B2B `match-*`** de origen sin documentar. Antes de eliminar (F0-03), confirmar si los consume alguna app activa.

### Siguiente paso recomendado

**Opción A — Cerrar decisiones de negocio primero (recomendado).**
Responder a las 6 preguntas anteriores. Sin eso, el Sprint 1 se ejecuta con placeholders y se corrige luego. Tiempo estimado: 1-2 horas con el dueño del negocio.

**Opción B — Empezar Sprint 1 ya con lo que no depende de decisiones pendientes.**
Tareas que no requieren decisión humana:
- `F0-06` — añadir ALT a 71 productos.
- `F0-07` — resolver 2 productos sin imagen.
- `F0-08` — auditar 4 productos en DRAFT.
- `F0-04` — normalizar 21 `productType` a 8-10 valores.
- `F0-05` — fix typo "Sofas" → "Sofás" + redirect 301.
- `F1-01` — crear 32 metafield definitions vacíos en Admin (no rompen nada, no necesitan datos).
- `F1-02` — crear 8 metaobject definitions vacíos.

**Opción C — Saltar al prompt 02 (sprints).**
Pegar `02_PROMPT_IMPLEMENTACION_SPRINTS.md` en Antigravity para que un agente arranque Sprint 1 con los entregables actuales como base. **Solo si las decisiones pendientes están cerradas** o se acepta usar placeholders.

> **Recomendación de este journal:** Opción A → luego Opción C. Sin las 6 decisiones cerradas, Sprint 1 genera trabajo que hay que rehacer.

### Limitaciones honestas de la auditoría del 2026-05-06

Estas limitaciones están reconocidas en el propio `AUDITORIA_SANTAVILA.md` y conviene tenerlas presentes:

- **Footer, menú, mobile, carrito, páginas legales: no auditados** (sin acceso al theme ni a `pages`).
- **Apps instaladas: hipótesis basada en metafields auto-creados**, no confirmadas.
- **Schema, sitemap, indexabilidad: no auditados** por API.
- **Configuración de Markets, checkout y locales: no auditadas** por scope.

Estas zonas oscuras se resuelven en F0-09 (theme pull) + ampliación de scopes OAuth.

---

## 2026-06-24 · GEO Sprint 1 - PDPs con oportunidad GSC

**Paso del flujo:** GEO Sprint 1
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API

### Qué se ejecutó
- Se creó `scripts/apply_gsc_opportunity_descriptions.py` con dry-run, backup, reintentos y aplicación controlada.
- Se ejecutó dry-run contra Shopify Admin API para validar 8 productos con señal en GSC.
- Se aplicaron `descriptionHtml` y `seo.description` en las 8 fichas objetivo.
- El primer `--apply` sufrió un corte SSL puntual tras aplicar la pérgola; se endureció el script con reintentos y backup previo a mutaciones, y el segundo pase terminó con 8/8 OK.

### Entregables
- `scripts/apply_gsc_opportunity_descriptions.py` — script estrecho para el lote GEO Sprint 1.
- `docs/santavila/GSC-OPPORTUNITIES-2026-06-23.md` — sección "Sprint 1 aplicado".
- `content/descriptions/backup_gsc_opportunities_20260624-063513.json` — snapshot del dry-run.
- `content/descriptions/backup_gsc_opportunities_20260624-063613.json` — snapshot previo a la aplicación final.

### Hallazgos clave
- `santavila.es` resolvió a una página aparcada de Hostinger durante una comprobación inicial, pero el dominio trabajado en GSC es `santavila.com`, que sí apunta a Shopify (`23.227.38.x`).
- Verificación pública confirmada en `santavila.com` para pérgola y base de parasol: los textos aparecen en meta/OG y JSON-LD de producto.
- Las fichas ya existían y se actualizaron sin errores de GraphQL.
- Se reforzaron consultas por medida/intención: `pérgola 250x300`, `sofa terraza 120 cm`, `sofa exterior 130 cm`, `banco con mesa incorporada`, `base para sombrilla` y cluster de tumbonas.

### Siguiente paso recomendado
- Revisar si `santavila.es` debe redirigir a `santavila.com` o quedar fuera de la estrategia.
- Pasar a Sprint 1.2: enlazado interno desde colecciones hacia estas PDPs y pequeños bloques de ayuda en colecciones `tumbonas`, `sofás de exterior`, `pérgolas` y `parasoles`.

---

## 2026-06-24 · GEO Sprint 1.2 - enlazado interno desde colecciones

**Paso del flujo:** GEO Sprint 1.2
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + Asset API

### Qué se ejecutó
- Se reforzó `scripts/apply_collections.py` con reintentos ante cortes SSL puntuales de Shopify.
- Se actualizaron intros/meta/FAQ de las 6 colecciones principales, añadiendo anchors hacia PDPs con oportunidad GSC.
- Se añadió en `theme/sections/santavila-collection-grid.liquid` un bloque visible `También se busca` con enlaces internos contextuales por colección.
- Se subió el asset a DEV `189114876228` y LIVE `189222715716`, verificado remoto == local.

### Entregables
- `scripts/apply_collections.py` — reintentos y copy de colección reforzado.
- `theme/sections/santavila-collection-grid.liquid` — bloque `sv-csuggest` con enlaces internos.
- `docs/santavila/GSC-OPPORTUNITIES-2026-06-23.md` — sección "Sprint 1.2 aplicado".
- `content/descriptions/backup_collections_20260624-073205.json` y `backup_collections_20260624-073212.json` — snapshots antes de aplicar.

### Hallazgos clave
- Verificación pública en `santavila.com`: el bloque aparece en sofás, tumbonas, parasoles y accesorios.
- El enlazado empuja señales hacia `sofa terraza 120 cm`, `sofa exterior 130 cm`, tumbonas Balliu/resina, `base de parasol 25 kg` y `pérgola 250x300`.
- La primera consulta pública devolvió mucho HTML por scripts de Shopify, pero los anchors aparecen en HTML SSR y no dependen de JavaScript.

### Siguiente paso recomendado
- Completar Sprint 1 con 7-12 PDP adicionales por señal comercial: rinconeras, sofá bicolor, parasoles acrílicos y conjuntos.
- Después, pasar a Sprint 2: páginas de confianza y E-E-A-T enlazadas desde footer/PDP/colecciones.

---

## 2026-06-24 · GEO Sprint 1.3 - desduplicación PDP Hevea top

**Paso del flujo:** GEO Sprint 1.3
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + contraste público con `curl`

### Qué se ejecutó
- Se contrastó una ficha Balliu pública (`parasol-ocean-tejido-acrilico`) contra Santavila y no se detectó duplicado literal relevante: los solapes eran navegación/legal.
- Se priorizó Hevea porque varias PDPs heredaban frases del CSV de proveedor y los bicolor tenían descripciones públicas muy finas.
- Se creó `scripts/apply_desduplicated_descriptions.py` con dry-run, backup, reintentos y aplicación controlada.
- Se aplicaron `descriptionHtml` y `seo.description` a 6 PDPs de alto valor: 4 rinconeras y 2 sets bicolor.

### Entregables
- `scripts/apply_desduplicated_descriptions.py` — script de Sprint 1.3 para reescritura anti-duplicado.
- `content/descriptions/backup_desduplicated_20260624-083550.json` — snapshot previo a la aplicación.
- `docs/santavila/GSC-OPPORTUNITIES-2026-06-23.md` — sección "Sprint 1.3 aplicado".

### Hallazgos clave
- En Shopify Admin las 6 fichas quedaron actualizadas sin errores.
- Verificación pública confirmada con cache-buster para bicolor 2/3 plazas y sin cache-buster para rinconera contemporánea/sofisticada.
- Los sets bicolor pasaron de 31-35 palabras a 87-101 palabras, con intención `sofá bicolor`, `set jardín bicolor` y `sofá exterior bicolor`.
- Las rinconeras refuerzan `rinconera terraza`, `rinconera jardín`, `sofá de esquina exterior` y `set rinconera exterior`, evitando las frases más calcadas del CSV Hevea.

### Siguiente paso recomendado
- Pasar a Sprint 2: confianza/E-E-A-T y páginas auxiliares enlazadas desde footer, PDP y colecciones.
- Mantener un lote posterior para sofás individuales bicolor y sofás 3 plazas si GSC confirma impresiones crecientes.

---

## 2026-06-24 · GEO Sprint 2 - páginas de confianza y E-E-A-T

**Paso del flujo:** GEO Sprint 2
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + Asset API

### Qué se ejecutó
- Se creó `scripts/apply_trust_pages.py` con dry-run, backup y aplicación controlada.
- Se crearon 4 páginas publicadas en Shopify: `/pages/sobre-santavila`, `/pages/envio`, `/pages/garantia` y `/pages/mantenimiento`.
- Se enlazaron las páginas desde PDP, colecciones y footer para que queden accesibles en HTML SSR.
- Se reforzó `scripts/push_theme_assets.py` con reintentos por cortes SSL puntuales de Shopify.

### Entregables
- `scripts/apply_trust_pages.py` — creación/refuerzo de páginas de confianza.
- `theme/sections/santavila-product.liquid` — enlaces de entrega, mantenimiento y garantía en el panel de confianza PDP.
- `theme/sections/santavila-collection-grid.liquid` — bloque `Compra con tranquilidad` en colecciones.
- `theme/sections/santavila-footer.liquid` — enlaces persistentes a páginas de confianza.
- `content/descriptions/backup_trust_pages_20260624-092444.json` — snapshot previo a la creación final.

### Hallazgos clave
- Las 4 páginas nuevas responden 200 en producción.
- Verificación pública confirmada en HTML SSR para PDP, colección, footer y `/pages/sobre-santavila`.
- La página de devoluciones se mantiene como policy canónica de Shopify (`/policies/refund-policy`) para no duplicar condiciones legales.
- Shopify devolvió alguna verificación prematura en DEV, pero los assets quedaron remoto == local tras comprobación directa; LIVE quedó subido y verificado por script.

### Siguiente paso recomendado
- Sprint 3: schema GEO, empezando por `BreadcrumbList`, `FAQPage` en colecciones y `Organization` con enlaces a páginas de confianza.
- Después Sprint 4: guías citables sobre materiales, lluvia/sol y mantenimiento enlazadas desde estas páginas.

---

## 2026-06-24 · GEO Sprint 3 - schema GEO

**Paso del flujo:** GEO Sprint 3
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Asset API + verificación pública con `curl`

### Qué se ejecutó
- Se auditó JSON-LD actual en home, colección, PDP y página de confianza.
- Se creó `theme/snippets/santavila-schema.liquid` para emitir schema global controlado.
- Se conectó el snippet desde `theme/layout/theme.liquid`.
- Se retiró el `Organization` básico de `theme/sections/header.liquid` porque generaba `url` con la página actual.
- Se subió el cambio a DEV y LIVE.

### Entregables
- `theme/snippets/santavila-schema.liquid` — `Organization`/`OnlineStore`, `BreadcrumbList` e `ItemList`.
- `theme/layout/theme.liquid` — render global del snippet.
- `theme/sections/header.liquid` — retirada del schema antiguo.
- `docs/santavila/GEO-SCHEMA-REPORT.md` — informe del sprint.

### Hallazgos clave
- Home ahora emite `Organization` + `OnlineStore` con `@id` estable `https://santavila.com#organization`.
- Colecciones emiten `BreadcrumbList`, `ItemList` y mantienen `FAQPage`.
- PDPs emiten `BreadcrumbList` y mantienen `Product` nativo de Shopify.
- Páginas de confianza emiten `BreadcrumbList`.
- No se añadió `AggregateRating` porque todavía no hay reviews reales.

### Siguiente paso recomendado
- Sprint 4: guías citables con `Article` + `FAQPage`, empezando por materiales, lluvia/sol y mantenimiento.

---

## 2026-06-24 · GEO Sprint 4.1 - primera guía citable

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se creó `scripts/apply_geo_guides.py` con dry-run, backup y aplicación controlada.
- Se publicó la guía `/blogs/news/que-muebles-de-exterior-aguantan-mejor-lluvia-y-sol`.
- Se añadió un enlace desde `/pages/mantenimiento` hacia la guía.
- Se verificó HTML público, meta y schema.

### Entregables
- `scripts/apply_geo_guides.py` — creación/refuerzo de guías GEO.
- `scripts/apply_trust_pages.py` — página de mantenimiento enlazada a la guía.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe de contenido citable.

### Hallazgos clave
- La guía publica ~1.099 palabras, tabla comparativa, secciones por material/caso y FAQ con 5 preguntas.
- Schema verificado: `Organization` + `OnlineStore`, `BreadcrumbList`, `Article` y `FAQPage`.
- Enlazado interno saliente hacia sillas, tumbonas, mesas, parasoles, guía de materiales y mantenimiento.
- Enlazado entrante desde `/pages/mantenimiento`.

### Siguiente paso recomendado
- Sprint 4.2: reforzar o rehacer la guía de materiales existente, o publicar una nueva guía específica `Aluminio, resina, HPL o madera: qué material elegir`.

---

## 2026-06-25 · GEO Sprint 4.2 - guía de materiales contrastada

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se reforzó la guía existente `/blogs/news/como-elegir-muebles-de-exterior-que-duren-aluminio-teca-o-ratan-sintetico`.
- Se evitó crear una URL nueva para no canibalizar el artículo de materiales ya existente.
- Se contrastó el contenido con referencias externas sobre HPL/EN 438, ratán sintético PE, textiles de exterior y teca.
- Se verificó HTML público, canonical, meta, H1 y schema.

### Entregables
- `scripts/apply_geo_guides.py` — ahora gestiona la guía de materiales y la guía lluvia/sol.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe actualizado con Sprint 4.2.

### Hallazgos clave
- La guía pasa de ~731 a ~1.467 palabras.
- Schema verificado: `BreadcrumbList`, `Article` y `FAQPage` con 5 preguntas.
- El copy evita afirmaciones absolutas y aterriza la decisión por uso real: sol, piscina, costa, porche, uso intensivo y mantenimiento.
- La URL pública devuelve 200 con canonical correcto.

### Siguiente paso recomendado
- Sprint 4.3: guía de limpieza/mantenimiento citable, cuidando no duplicar la página `/pages/mantenimiento`.

---

## 2026-06-25 · GEO Sprint 4.3 - guía de mantenimiento contrastada

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se reforzó la guía existente `/blogs/news/guia-de-mantenimiento-de-muebles-de-exterior-como-prepararlos-para-cada-temporada`.
- Se mantuvo `/pages/mantenimiento` como hub/resumen y se enlazó hacia la guía larga.
- Se contrastó el contenido con fuentes externas sobre textiles técnicos, HDPE/polietileno, teca y limpieza por material.
- Se verificó HTML público, canonical, meta, H1, tabla y schema.

### Entregables
- `scripts/apply_geo_guides.py` — ahora gestiona materiales, lluvia/sol y mantenimiento.
- `scripts/apply_trust_pages.py` — página de mantenimiento enlazada a la guía larga.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe actualizado con Sprint 4.3.

### Hallazgos clave
- La guía pasa de ~761 a ~1.306 palabras.
- Schema verificado: `BreadcrumbList`, `Article` y `FAQPage` con 5 preguntas.
- El copy evita recomendaciones agresivas: hidrolimpiadora a presión alta, lejía generalizada o abrasivos como primera opción.
- La URL pública devuelve 200 con canonical correcto.

### Siguiente paso recomendado
- Sprint 4.4: guía de muebles para terraza pequeña y balcón.

---

## 2026-06-26 · GEO Sprint 4.4 - guía terraza pequeña y balcón

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se reforzó la guía existente `/blogs/news/como-aprovechar-al-maximo-una-terraza-pequena-muebles-distribucion-y-trucos-visuales`.
- Se mantuvo la URL previa para no canibalizar contenido ya indexable.
- Se contrastó el contenido con fuentes externas sobre distribución, medidas de paso/comedor y soluciones de balcón compacto.
- Se verificó HTML público, canonical, meta, H1, tabla y schema.

### Entregables
- `scripts/apply_geo_guides.py` — ahora gestiona materiales, lluvia/sol, mantenimiento y terraza pequeña.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe actualizado con Sprint 4.4.

### Hallazgos clave
- La guía pasa de ~566 a ~1.319 palabras.
- Schema verificado: `BreadcrumbList`, `Article` y `FAQPage` con 5 preguntas.
- La guía evita reglas rígidas y propone bajar escala cuando el balcón no permite un comedor completo.
- La URL pública devuelve 200 con canonical correcto.

### Siguiente paso recomendado
- Sprint 4.5: guía de mesas de exterior por medidas, comensales y espacio necesario.

---

## 2026-06-27 · GEO Sprint 4.5 - guía mesas por medidas y comensales

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se creó la guía `/blogs/news/como-elegir-mesa-de-exterior-medidas-comensales-y-espacio-necesario`.
- Se contrastó el contenido con fuentes externas sobre medidas de mesa, espacio para sillas, ancho por comensal y mesas para espacios pequeños.
- Se verificó HTML público, canonical, meta, H1, tabla y schema.

### Entregables
- `scripts/apply_geo_guides.py` — ahora gestiona materiales, lluvia/sol, mantenimiento, terraza pequeña y mesas.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe actualizado con Sprint 4.5.

### Hallazgos clave
- La guía publica ~1.231 palabras.
- Schema verificado: `BreadcrumbList`, `Article` y `FAQPage` con 5 preguntas.
- La guía aterriza medidas por 2, 4, 6 y 8 comensales, con advertencias por sillas, brazos, extensibles y paso real.
- La URL pública devuelve 200 con canonical correcto.

### Siguiente paso recomendado
- Sprint 4.6: comparativa de tumbona de aluminio vs madera/resina.

---

## 2026-06-27 · GEO Sprint 4.6 - guía tumbonas por material

**Paso del flujo:** GEO Sprint 4
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificación pública con `curl`

### Qué se ejecutó
- Se creó la guía `/blogs/news/tumbona-de-aluminio-resina-o-madera-cual-elegir-para-exterior`.
- Se contrastó el contenido con fuentes externas sobre aluminio, resina/PE, teca, textiles técnicos, piscina, costa y mantenimiento.
- Se verificó HTML público, canonical, meta, H1, tabla y schema.

### Entregables
- `scripts/apply_geo_guides.py` — ahora gestiona 6 guías citables del cluster GEO inicial.
- `docs/santavila/GEO-CITABLE-CONTENT-REPORT.md` — informe actualizado con Sprint 4.6.

### Hallazgos clave
- La guía publica ~1.120 palabras.
- Schema verificado: `BreadcrumbList`, `Article` y `FAQPage` con 5 preguntas.
- La guía diferencia material principal, acabado, tornillería, salitre, cloro, ruedas, respaldo y colchoneta.
- La URL pública devuelve 200 con canonical correcto.

### Siguiente paso recomendado
- Cerrar Sprint 4 como cluster inicial y pasar a Sprint 5: autoridad de marca y señales externas.

---

## 2026-06-27 · GEO Sprint 5 - autoridad de marca y menciones externas

**Paso del flujo:** GEO Sprint 5
**Estado:** 🔄 iniciado
**Quién/qué:** Codex + revision theme + contraste guia oficial Google Business Profile

### Qué se ejecutó
- Se creo el documento operativo de autoridad externa para Santavila.
- Se reviso el theme para confirmar soporte de enlaces sociales en footer.
- Se dejo pendiente `sameAs` hasta tener perfiles publicos reales y verificables.
- Se contrasto el criterio de Google Business Profile con la guia oficial de Google.

### Entregables
- `docs/santavila/GEO-BRAND-MENTIONS.md` — roadmap de perfiles, reviews, menciones, Pinterest, piezas visuales y `sameAs`.
- `docs/santavila/GEO-SOCIAL-CONTENT-PACK.md` — copys y guiones base para Pinterest, Instagram y YouTube Shorts.

### Hallazgos clave
- El footer ya soporta Instagram y Pinterest desde ajustes del theme.
- El schema de organizacion no debe incluir `sameAs` hasta tener URLs reales.
- Google Business Profile solo conviene si Santavila tiene ubicacion visitable o servicio presencial elegible.
- El cluster de 6 guias ya puede reutilizarse como contenido social sin tocar producto ni precios.

### Decisiones pendientes
- Confirmar si Santavila es elegible para Google Business Profile.
- Crear o facilitar URLs reales de Instagram, Pinterest, LinkedIn y YouTube.
- Elegir plataforma principal de reviews.

### Siguiente paso recomendado
- Con URLs reales, aplicar `sameAs` en schema y enlazado social en theme.

---

## 2026-06-27 · GEO Sprint 6 - reaudit endpoints agenticos Shopify

**Paso del flujo:** GEO Sprint 6
**Estado:** ✅ validado
**Quién/qué:** Codex + `curl` publico

### Qué se ejecutó
- Se validaron `llms.txt`, `agents.md`, `/.well-known/ucp`, `robots.txt` y `sitemap.xml`.
- Se comprobo redireccion 301 de `santavila.es` y `www.santavila.es` hacia `santavila.com` en endpoints agenticos.
- Se actualizo el informe de endpoints agenticos.

### Entregables
- `docs/santavila/GEO-AGENTIC-ENDPOINTS-REPORT.md` — informe actualizado con reaudit 2026-06-27.

### Hallazgos clave
- `llms.txt` y `agents.md` responden `200` y siguen generados por Shopify.
- `robots.txt` declara `agents.md`, UCP discovery, UCP/MCP endpoint y sitemap.
- `santavila.es` redirige `301` al dominio primario en los endpoints probados.
- UCP sigue devolviendo endpoints con `mueblesexterior.myshopify.com`, aunque `merchant_origin` aparece como `santavila.com`.

### Siguiente paso recomendado
- No tocar `llms.txt` desde theme; seguir con contenido, schema, reviews, menciones y enlazado interno.

---

## 2026-06-27 · GEO Reauditoria - delta GSC y siguiente lote PDP

**Paso del flujo:** Reauditoria y delta
**Estado:** ✅ ejecutado
**Quién/qué:** Codex + Google Search Console

### Qué se ejecutó
- Se actualizo `SEO-BASELINE.md` con ventana 2026-05-30 -> 2026-06-26.
- Se ejecuto el informe de oportunidades GSC de 90 dias.
- Se creo un informe delta con prioridades por URL/query.

### Entregables
- `SEO-BASELINE.md` — baseline GSC actualizado.
- `docs/santavila/GEO-DELTA-2026-06-27.md` — lectura de delta y siguiente lote de PDPs.

### Hallazgos clave
- 28 dias: 9 clics, 636 impresiones, CTR 1,42%, posicion media 16,7.
- El delta frente al 2026-06-23 aun es pequeno: las guias nuevas necesitan crawl y maduracion.
- Hay oportunidades claras en `banco con mesa incorporada`, `pérgola 250x300`, sofas 120/130 cm, tumbonas Balliu/resina y rinconeras.

### Siguiente paso recomendado
- Refuerzo quirurgico de PDPs con senales GSC: title/meta/descripcion y enlazado interno desde guias.

---

## 2026-06-27 · GEO PDP audit - descripciones pobres

**Paso del flujo:** PDP quality audit
**Estado:** ✅ ejecutado
**Quién/qué:** Codex + Shopify Admin API

### Qué se ejecutó
- Se ejecuto auditoria viva de productos activos.
- Se ajusto `scripts/audit_products.py` para medir descripciones con umbrales utiles para GEO, no solo vacias.
- Se creo un informe especifico de calidad PDP.

### Entregables
- `auditoria_fichas_report.csv` — export actualizado.
- `docs/santavila/GEO-PDP-DESCRIPTION-AUDIT-2026-06-27.md` — diagnostico y sprint propuesto.
- `scripts/audit_products.py` — umbrales ajustados: pobre, fina, aceptable y rica.

### Hallazgos clave
- 171 productos activos.
- 118 productos activos tienen menos de 80 palabras.
- 79 productos activos tienen menos de 50 palabras.
- Solo 1 producto activo supera 120 palabras.

### Siguiente paso recomendado
- Ejecutar Sprint PDP 2.0 por familias, empezando por productos con senales GSC y familias con muchas fichas pobres.

---

## 2026-06-27 · GEO PDP 2.0 - batch 1 con señales GSC

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions.py`.
- Se ejecuto dry-run y aplicacion sobre 6 PDP con señales GSC.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico que el HTML publico y JSON-LD incluyen los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions.py` — lote 1 reutilizable.
- `content/descriptions/backup_pdp_rich_batch1_20260627-093828.json` — backup dry-run.
- `content/descriptions/backup_pdp_rich_batch1_20260627-093834.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- `/products/banco-jardin-con-mesa-integrada-220-cm` — 81 -> 190 palabras.
- `/products/pergola-aluminio-para-jardin-300300250-cm` — 94 -> 192 palabras.
- `/products/sofa-terraza-2-plazas-estilo-contemporaneo-12078-cm` — 90 -> 185 palabras.
- `/products/sofa-terraza-2-plazas-estilo-contemporaneo-13090-cm` — 78 -> 196 palabras.
- `/products/balliu-tumbona-de-exterior-resina-28ff014d` — 73 -> 190 palabras.
- `/products/set-rinconera-exterior-contemporaneo-sofa-de-esquina-mesa-de-centro` — 100 -> 196 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 1 -> 7.
- Productos activos bajo 80 palabras: 118 -> 116.
- La prioridad sigue estando en sofas, conjuntos sofa, sillones y mesas centro.

### Siguiente paso recomendado
- Batch 2: sofas/conjuntos con menos de 50 palabras y potencial long-tail por medida/plazas.

---

## 2026-06-28 · GEO PDP 2.0 - batch 2 sofas y conjuntos

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch2.py`.
- Se ejecuto dry-run y aplicacion sobre 10 PDP de sofas/conjuntos.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico que el bloque visible `Descripción y detalles` aparece en PDPs publicas.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch2.py` — lote 2 reutilizable.
- `content/descriptions/backup_pdp_rich_batch2_20260628-105748.json` — backup dry-run.
- `content/descriptions/backup_pdp_rich_batch2_20260628-105759.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 6 sofas por plazas/medidas: 33-37 -> 177-188 palabras.
- 4 conjuntos sofa: 30-31 -> 174-180 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 7 -> 17.
- Productos activos bajo 80 palabras: 116 -> 106.
- Productos activos con menos de 50 palabras: 79 -> 69.

### Siguiente paso recomendado
- Batch 3: sofas/conjuntos restantes con menos de 50 palabras, sillones y mesas centro.

---

## 2026-06-28 · GEO PDP 2.0 - batch 3 sofas, conjuntos y bancos

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch3.py`.
- Se ejecuto dry-run y aplicacion sobre 12 PDP: sofas, conjuntos sofa y bancos.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico en publico que el HTML, JSON-LD y bloque visible `Descripción y detalles` ya sirven los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch3.py` — lote 3 reutilizable.
- `content/descriptions/backup_pdp_rich_batch3_20260628-111220.json` — backup dry-run.
- `content/descriptions/backup_pdp_rich_batch3_20260628-111226.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 5 sofas por plazas/medidas: 38 -> 159-166 palabras.
- 5 conjuntos sofa: 30-32 -> 157-165 palabras.
- 2 bancos de exterior: 33-35 -> 165-172 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 17 -> 29.
- Productos activos bajo 80 palabras: 106 -> 94.
- Productos activos con menos de 50 palabras: 69 -> 57.

### Siguiente paso recomendado
- Batch 4: sillones con menos de 80 palabras, mesas de centro HPL, tumbonas y reposapies.

---

## 2026-06-28 · GEO PDP 2.0 - batch 4 sillones

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch4.py`.
- Se ejecuto dry-run y aplicacion sobre 16 PDP de sillones de exterior.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico en publico que el HTML, JSON-LD y bloque visible `Descripción y detalles` ya sirven los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch4.py` — lote 4 reutilizable.
- `content/descriptions/backup_pdp_rich_batch4_20260628-114046.json` — backup dry-run.
- `content/descriptions/backup_pdp_rich_batch4_20260628-114053.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 16 sillones de exterior: 33-67 -> 154-165 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 29 -> 45.
- Productos activos bajo 80 palabras: 94 -> 78.
- Productos activos con menos de 50 palabras: 57 -> 44.
- La familia `Sillón` ya no aparece como pendiente bajo 80 palabras.

### Siguiente paso recomendado
- Batch 5: mesas de centro HPL, tumbonas y reposapies.

---

## 2026-06-28 · GEO PDP 2.0 - batch 5 mesas centro, tumbonas y reposapies

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch5.py`.
- Se ejecuto dry-run y aplicacion sobre 25 PDP: mesas de centro, reposapies y tumbonas.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico en publico que el HTML, JSON-LD y bloque visible `Descripción y detalles` ya sirven los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch5.py` — lote 5 reutilizable.
- `content/descriptions/backup_pdp_rich_batch5_20260628-122122.json` — backup dry-run.
- `content/descriptions/backup_pdp_rich_batch5_20260628-122131.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 12 mesas de centro: 34-70 -> 129-142 palabras.
- 6 reposapies: 36-41 -> 136-145 palabras.
- 7 tumbonas: 72-77 -> 156-165 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 45 -> 70.
- Productos activos bajo 80 palabras: 78 -> 53.
- Productos activos con menos de 50 palabras: 44 -> 27.
- `Mesa centro`, `Tumbona` y `Reposapiés` ya no aparecen como familias pendientes bajo 80 palabras.

### Siguiente paso recomendado
- Batch 6: terminar sofas/conjuntos restantes o cerrar familias menores: sillas, mesas comedor, parasoles, fundas y accesorios.

---

## 2026-06-28 · GEO PDP 2.0 - batch 6 sofas y conjuntos restantes

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch6.py`.
- Se ejecuto dry-run, se corrigio el parser de estilos para sets y se aplico sobre 31 PDP.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico en publico que el HTML, JSON-LD y bloque visible `Descripción y detalles` ya sirven los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch6.py` — lote 6 reutilizable.
- `content/descriptions/backup_pdp_rich_batch6_20260628-123505.json` — backup dry-run inicial.
- `content/descriptions/backup_pdp_rich_batch6_20260628-123524.json` — backup dry-run corregido.
- `content/descriptions/backup_pdp_rich_batch6_20260628-123534.json` — backup previo a aplicar.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 16 sofas: 39-71 -> 157-174 palabras.
- 15 conjuntos sofa: 33-77 -> 174-186 palabras.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 70 -> 101.
- Productos activos bajo 80 palabras: 53 -> 22.
- Productos activos con menos de 50 palabras: 27 -> 7.
- `Sofá` y `Conjunto sofá` ya no aparecen como familias pendientes bajo 80 palabras.

### Siguiente paso recomendado
- Batch 7 opcional: cerrar familias menores restantes o pausar y medir impacto en GSC tras recrawl.

---

## 2026-06-28 · GEO PDP 2.0 - batch 7 cierre de familias menores

**Paso del flujo:** PDP 2.0
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se creo `scripts/apply_pdp_rich_descriptions_batch7.py`.
- Se ejecuto dry-run, se aplico sobre 22 PDP de familias menores y se reaplico una correccion de lenguaje para productos sin material explicito.
- Se actualizaron descripcion HTML y meta description SEO.
- Se verifico en publico que el HTML, JSON-LD y bloque visible `Descripción y detalles` sirven los nuevos textos.

### Entregables
- `scripts/apply_pdp_rich_descriptions_batch7.py` — lote 7 reutilizable.
- `content/descriptions/backup_pdp_rich_batch7_20260628-124709.json` — backup dry-run inicial.
- `content/descriptions/backup_pdp_rich_batch7_20260628-124726.json` — backup dry-run corregido.
- `content/descriptions/backup_pdp_rich_batch7_20260628-124735.json` — backup previo a aplicar.
- `content/descriptions/backup_pdp_rich_batch7_20260628-124931.json` — backup dry-run de correccion de lenguaje.
- `content/descriptions/backup_pdp_rich_batch7_20260628-124940.json` — backup previo a reaplicar correccion.
- `auditoria_fichas_report.csv` — auditoria recalculada tras aplicar.

### Productos aplicados
- 22 productos: sillas, mesas comedor, mesas auxiliares, fundas, parasoles, accesorios, balancin, rinconera, mini tumbona y mobiliario exterior.

### Hallazgos clave
- Productos activos con descripcion rica 120+ palabras: 101 -> 123.
- Productos activos bajo 80 palabras: 22 -> 0.
- Productos activos con menos de 50 palabras: 7 -> 0.
- Productos activos entre 50 y 79 palabras: 15 -> 0.
- Quedan 48 fichas aceptables de 80-119 palabras para optimizacion selectiva, no como deuda critica.

### Siguiente paso recomendado
- Pausar reescritura masiva, dejar recrawlear y volver a GSC para priorizar las 48 fichas aceptables por señales reales.

---

## 2026-06-29 · GEO delta y enlaces internos por señales GSC

**Paso del flujo:** Reauditoria GEO + enlazado interno
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Google Search Console + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se ejecuto baseline GSC de 28 dias y oportunidades de 90 dias.
- Se identificaron clusters con señales reales: tumbonas Balliu/resina, pergola 250x300, bases/parasol, sofas compactos y banco con mesa.
- Se creo y aplico `scripts/apply_geo_cluster_links_20260629.py`.
- Se insertaron bloques pequeños de enlaces contextuales en 5 guias editoriales.

### Entregables
- `SEO-BASELINE.md` — baseline GSC actualizado a 2026-06-29.
- `docs/santavila/GEO-DELTA-2026-06-29.md` — informe del delta y decision de sprint.
- `scripts/apply_geo_cluster_links_20260629.py` — script reutilizable/idempotente para los bloques de enlaces.
- `content/descriptions/backup_geo_cluster_links_20260629-145138.json` — backup dry-run.
- `content/descriptions/backup_geo_cluster_links_20260629-145143.json` — backup previo a aplicar.

### Hallazgos clave
- 28 dias GSC: 10 clics, 675 impresiones, CTR 1,48%, posicion media 17,7.
- Sitemap HTTPS limpio: 0 errores, 0 warnings.
- El cluster mas claro sigue siendo tumbonas Balliu/resina.
- Tambien hay señales accionables en pergola 250x300, bases de parasol, sofas 120/130 cm y banco con mesa.

### Siguiente paso recomendado
- Esperar 7-10 dias para recrawl.
- Si tumbonas mantiene crecimiento, crear/reforzar un hub especifico de tumbonas Balliu/resina.

---

## 2026-06-29 · Imagen destacada en guias GEO

**Paso del flujo:** GEO editorial
**Estado:** ✅ aplicado
**Quién/qué:** Codex + Shopify Admin API + verificacion publica con `curl`

### Qué se ejecutó
- Se revisaron 5 guias editoriales recientes.
- Se subieron imagenes destacadas reales a las 4 guias que no tenian imagen.
- Se añadió alt descriptivo a la guia de terraza pequena, que ya tenia imagen.
- Se verifico que Shopify expone `og:image`, `og:image:secure_url`, `summary_large_image` e imagen visible con alt.

### Entregables
- `scripts/apply_blog_featured_images_20260629.py` — script de subida de imagenes destacadas para articulos.
- `content/descriptions/backup_blog_featured_images_20260629-150354.json` — backup dry-run.
- `content/descriptions/backup_blog_featured_images_20260629-150359.json` — backup previo a aplicar.

### Guias actualizadas
- Guia de tumbonas por material.
- Guia de muebles resistentes a lluvia y sol.
- Guia de mesa exterior por medidas y comensales.
- Guia de mantenimiento de muebles de exterior.
- Guia de terraza pequena.

### Ajuste posterior
- La imagen inicial de mantenimiento era poco contextual y de baja definicion.
- La primera version generada (`content/images/blog/mantenimiento-muebles-exterior-hero-20260629.png`) se descarto como imagen final porque no mostraba claramente el uso de la funda.
- Se reaprovecho la referencia de una tumbona junto a piscina y se genero una version final con la tumbona protegida con funda: `content/images/blog/mantenimiento-tumbona-piscina-cubierta-20260629.png`.
- Se reaplico solo esa guia con `--only guia-de-mantenimiento-de-muebles-de-exterior-como-prepararlos-para-cada-temporada`.
- Verificado en publico: `og:image`, `Article.image`, imagen visible y alt descriptivo.

### Siguiente paso recomendado
- Mantener estas guias sin mas cambios unos dias para que Google recrawlee contenido, enlaces e imagenes.

---

## Plantilla para próximas entradas

```markdown
## YYYY-MM-DD · [Título del hito]

**Paso del flujo:** X — `nombre_del_prompt_o_sprint.md`
**Estado:** ✅ / 🔄 / ⏸
**Quién/qué:** [agente, modelo, persona]

### Qué se ejecutó
- …

### Entregables
- `ruta/al/archivo.md` — [una línea]

### Hallazgos clave
- …

### Prioridades vivas tras este hito
- …

### Decisiones pendientes
- …

### Siguiente paso recomendado
- …
```

---

## 2026-08-03 · RRSS lote 1: creativos + programación en Metricool

**Paso del flujo:** GEO social — `GEO-SOCIAL-CONTENT-PACK.md`
**Estado:** ✅ programado
**Quién/qué:** Claude Code + Pillow + Shopify Files + Metricool MCP

### Qué se ejecutó
- Canal de YouTube "Santavila" creado como cuenta de marca bajo ubicuolibrespensadores@gmail.com y conectado a Metricool (UC2lp0raCdSjuBvb8M2ftZ3g). Perfil Pinterest renombrado a `santavilamuebles` + tablero "Guías de exterior" (ID 1096556277962014411).
- Compuestos los creativos del lote 1 con identidad de GUIA_DISENO.md (paper/sage/ink, Cormorant+Hanken+JetBrains): 6 pins Pinterest 1000x1500 y carrusel IG "Lluvia y sol" (6 slides 1080x1350).
- Subidos los 12 PNG a Shopify Files (URLs CDN en `content/social/cdn_urls.json`).
- Programados en Metricool (marca Santavila, blogId 6606564): carrusel IG+FB mar 4-ago 21:00; pins en días alternos 5/7/9/11/13/15-ago a las 14:00, cada uno con enlace a su guía.

### Entregables
- `scripts/compose_social_batch1_20260803.py` — compositor reutilizable (pins + carruseles).
- `scripts/upload_social_files_20260803.py` — subida a Shopify Files vía staged uploads.
- `content/social/pins/*.png`, `content/social/ig/carrusel-01/*.png`, `content/social/fonts/`, `content/social/cdn_urls.json`.

### Prioridades vivas tras este hito
- Carruseles 2-6 de IG (textos ya en el content pack; solo añadir al compositor).
- 5 YouTube Shorts del pack (canal ya conectado; falta producir vídeo).
- Guardar URLs publicadas para `sameAs` y reporting (checklist del pack).

### Siguiente paso recomendado
- Revisar en el planner de Metricool antes del 4-ago; tras 1-2 semanas, mirar analítica (clics a guías) y decidir cadencia del lote 2.

### Ampliación mismo día (2026-08-03, tarde)
- Foto de playa del proveedor sustituida por lifestyle Leisa en pin-01 (Cantabria) y cierre del carrusel 1 (costero v2); posts de Metricool actualizados.
- Generados y programados los carruseles IG+FB 2-6 (compositor generalizado a CAROUSELS): dom 9, mar 11, dom 16, mar 18 y dom 23 de agosto, 21:00. Instagram queda con 6 publicaciones (2/semana).

---

## 2026-08-03 · GEO: reauth Google, delta 5 semanas y sameAs en staging

**Paso del flujo:** GEO — delta + Sprint 5 (autoridad)
**Estado:** ✅ (sameAs en PRODUCCIÓN con OK del dueño, verificado en la home pública el 2026-08-03)
**Quién/qué:** Claude Code + GSC API + Asset API

### Qué se ejecutó
- Token Google caducado (invalid_grant) → reautorizado con `scripts/reauth_google_20260803.py` (token.json regenerado).
- Delta GSC 28 días: 12 clics / 692 impr / CTR 1,73% / pos 20,8 (vs 10/675/1,48%/17,7 el 29-jun). Detalle en `docs/santavila/GEO-DELTA-2026-08-03.md`.
- Cluster tumbonas resina CONFIRMADO (201+48+43 impr repartidas en 3 PDP hermanas, pos 26-58, 0 clics) → luz verde al hub/colección.
- Señal local nueva: `muebles vigo` con la home en pos 4-6 → refuerza GBP.
- `sameAs` (FB/IG/Pinterest/YouTube) añadido a `snippets/santavila-schema.liquid`, subido y verificado en STAGING 189491151172.

### Siguiente paso recomendado
- Con OK del dueño: push a producción del snippet. Después: hub tumbonas resina + titles/metas de pérgola 250x300, sofás 120/130 y base parasol 25 kg. Próximo delta ~17-ago.

---

## 2026-08-03 · Hub tumbonas de resina + titles striking distance

**Paso del flujo:** GEO — bloque post-delta (GEO-DELTA-2026-08-03)
**Estado:** ✅ aplicado y verificado en público
**Quién/qué:** Claude Code + GraphQL/REST Admin API

### Qué se ejecutó
- Creada y publicada la colección inteligente `/collections/tumbonas-de-resina` (tipo Tumbona + título contiene "resina" → 7 productos) con intro citable + 4 FAQ (FAQPage schema vía patrón collection-intro/collection-faq). SEO title + meta propios.
- ⚠️ Gotcha: `collectionCreate` NO publica (falta scope `read_publications` para publishablePublish) → se publicó con REST `PUT /smart_collections/{id}.json {published: true}`.
- Enlazado el hub desde la intro de `/collections/tumbonas` y desde la guía de tumbonas del blog (párrafo antes de la FAQ).
- SEO titles nuevos (antes vacíos) + metas diferenciadas en las 3 PDP hermanas de resina: Noa (doméstica/piscina), Eva Pro T (profesional tablillas), Eva Pro (profesional textil) — objetivo: dejar de canibalizarse en `tumbonas resina`.
- SEO titles striking distance: pérgola 300×300×250 (`pérgola 250x300` pos 13,9), sofá 120 cm, sofá 130 cm, base parasol 25 kg.
- Verificado en público: hub live con 7 productos + FAQPage, title de PDP Noa y del hub correctos, enlace desde la guía activo (el de la colección tumbonas confirmado por API, pendiente refresco de caché).

### Entregables
- `scripts/apply_geo_hub_tumbonas_resina_20260803.py` — script idempotente (dry-run/apply).
- `content/descriptions/backup_geo_hub_20260803-115539.json` — backup previo.

### Siguiente paso recomendado
- Dejar recrawlear; delta GSC ~17-ago. Si `muebles vigo` se mantiene, arrancar Google Business Profile (requiere pasos del dueño).

---

## 2026-08-03 · Merchant saneado + 2 guías nuevas (bases parasol + chill out)

**Paso del flujo:** GEO — Merchant + Sprint 4 (contenido citable, 2ª ola)
**Estado:** ✅ aplicado y verificado
**Quién/qué:** Claude Code + Content API + REST articles

### Qué se ejecutó
- Diagnóstico Merchant (id 5781655181): 2.233 ítems, 2.086 sanos. GTIN NO es bloqueante (solo aviso informativo de unit pricing).
- "80 sin imagen" = 5 productos × 16 países (4 sets jardín + pérgola 300×300×250): tenían imagen de producto pero variante sin imagen → asignada la media del producto a la variante vía productVariantsBulkUpdate. Resync 24-72 h.
- Desaprobados por envío BG/HR/MT: se IGNORAN (decisión del dueño: no se vende a esos países; no afecta a ES).
- Guías nuevas publicadas con Article+FAQPage, meta y featured image:
  - `/blogs/news/base-de-parasol-que-peso-necesitas-y-como-elegirla` (cluster GSC bases/sombrillas; enlaza base 25 kg, losas cemento, parasoles, Garbí Ø300).
  - `/blogs/news/como-montar-un-chill-out-en-la-terraza-ideas-y-medidas` (trendy B2C con fotos ricas: camas balinesas, sets jardín, pérgola; decisión del dueño: nada de producto "profesional" en contenido).
- Verificado en público: FAQPage + og:image + title en ambas.

### Entregables
- `scripts/apply_geo_guides_20260803.py` · backups en content/descriptions/backup_guias_20260803-*.json
- `content/descriptions/merchant_sin_imagen_20260803.json` — detalle del feed.

### Siguiente paso recomendado
- Pins/carruseles RRSS de las 2 guías nuevas (compositor listo) para septiembre.
- Comprobar en ~3 días que las 80 desaprobaciones de imagen desaparecen de Merchant.

### Ajuste (mismo día)
- Decisión del dueño: escalonar publicación. Bases de parasol queda publicada hoy; chill out reprogramada al **6-ago 10:00** (GraphQL `articleUpdate` con `isPublished:false` + `publishDate` — ojo: el REST `published_at` IGNORA fechas futuras, las coerciona a hoy). Verificado: fuera del listado del blog y URL directa en 404.

---

## 2026-08-04 · RRSS lote 2: creativos y programación de las guías nuevas

**Paso del flujo:** RRSS (GEO-SOCIAL, 2ª ola ligada al blog)
**Estado:** ✅ programado
**Quién/qué:** Claude Code + compositor Pillow + Metricool

### Qué se ejecutó
- Añadidos al compositor pins 07-08 y carruseles 07-08 (chill out + bases de parasol), con fotos lifestyle (balinesa Mallorca, azotea Madrid, parasol Roma, pérgola).
- 14 archivos subidos a Shopify Files (registro en content/social/cdn_urls.json).
- Programado en Metricool: pin chill out mar 18-ago 14:00 · pin bases parasol vie 21-ago 14:00 · carrusel chill out IG+FB dom 30-ago 21:00 · carrusel bases parasol IG+FB mar 1-sep 21:00. Los pins enlazan a sus guías.

### Siguiente paso recomendado
- Tras el delta del ~17-ago, decidir cadencia de sept y si toca lote 3 (Shorts YouTube o nuevas guías).

### Reels (mismo día, 2026-08-04)
- 2 Reels 1080×1920 montados con los clips Higgsfield del spot Leisa (masters 1440 de spot-leisa/clips): marco de marca vía PNG de Pillow + overlay ffmpeg (⚠️ ffmpeg de Homebrew sin drawtext). Archivos en content/social/reels/.
- Subidos a Shopify Files como VIDEO (staged upload con resource:VIDEO — el helper de imágenes no vale) y programados en Metricool: vie 14-ago 21:00 (tumbona) y jue 27-ago 21:00 (tejido), IG REEL + FB REEL.

---

## 2026-08-05 · GEO: llms.txt propio (staging) + enlazado guía de bases

**Paso del flujo:** GEO — Sprint 6 revisado (reutiliza playbook Espejoled) + enlazado interno
**Estado:** ✅ llms.txt EN PRODUCCIÓN (subido por el dueño 5-ago, verificado con curl: sirve el template propio)
**Quién/qué:** Claude Code + Asset API

### Qué se ejecutó
- `templates/llms.txt.liquid` creado (adaptación del de espejoled-theme): identidad honesta, 7 colecciones (incl. hub tumbonas-de-resina), 8 guías, páginas de confianza, bloque UCP/MCP con objeto `agents` y sitemap. Subido y verificado en STAGING 189491151172. Sustituirá al llms.txt genérico de Shopify al promocionar a prod.
- Colección `parasoles`: añadida frase-enlace a la guía de bases de parasol en la intro (aplicado en vivo, patrón habitual de colecciones).
- Subido a Shopify Files el vídeo que faltaba del spot (`set-leisa-caricia-1080.mp4`, READY) — decisión del dueño: se conservan todos los vídeos de spot-leisa.

### Siguiente paso recomendado
- Con OK: push a prod de llms.txt (nota: el enlace a la guía chill out da 404 hasta el 6-ago 10:00). Después: enlazar chill out desde guías hermanas cuando publique, y valorar las 48 fichas de 80-119 palabras con señales GSC.

### PDP 2.0 batch 10 (2026-08-05)
- Cruce GSC 90 días × fichas de 80-119 palabras: 29/31 con señales (top: tumbona Lola, 54 impr). Detalle en `content/descriptions/fichas_80_119_con_senales_20260805.json`.
- Ampliadas las 10 primeras (115→179p la mayor): párrafos a medida INSERTADOS antes de la ficha técnica (sin reescribir lo existente) con enlaces a guías, hub de resina y colecciones. Script `apply_pdp_rich_descriptions_batch10.py` (idempotente), backup previo. Verificado en público.
- Quedan 19 fichas con señales menores (≤4 impr) para una tanda futura si el delta lo justifica.

---

## 2026-08-08 · RRSS: rebalanceo hacia Instagram (aplicación inmediata)

**Paso del flujo:** RRSS — revisión de estrategia
**Estado:** 🔄 creativos listos; programación pendiente de reconectar Metricool
**Quién/qué:** Claude Code + Pillow/ffmpeg + Shopify Files

### Contexto y decisión
- Dato nuevo del dueño: IG tiene ~6K seguidores reales; Pinterest 0 (perfil recién renombrado). Decisión: rebalancear YA (no en sept) — IG pasa a 3-4/semana con más producto aspiracional; Pinterest queda en modo siembra (2 pins/semana, juego a 3-6 meses como buscador visual).

### Qué se produjo (subido a Shopify Files, URLs en cdn_urls.json)
- Reel 3 "té helado" (5 s, 9:16 con marco de marca).
- Carrusel 9 "Rincones de agosto": 4 fotos lifestyle INÉDITAS (Leisa Toledo, Acapulco claustro, balancín Sidney Alpujarra, Yina casa payesa) + cierre branded.
- Carrusel 10 "La cama balinesa": 3 fotos (Mallorca, porche, detalle tejido) + cierre con medidas 160/198 cm.

### Pendiente para cerrar el rebalanceo
- Reconectar MCP Metricool (`claude mcp add -s user metricool -- npx -y mcp-remote https://ai.metricool.com/mcp`) y programar: reel té mié 12-ago 21:00 · carrusel 9 jue 20-ago 21:00 · carrusel 10 mar 25-ago 21:00 → IG queda a ~3/semana en agosto.
- Pinterest: reclamar dominio santavila.com (meta-tag en tema, lo pone Claude) + crear tableros "Terrazas pequeñas", "Chill out y jardín", "Piscina".

### Lote 3 programado (2026-08-08, mismo día)
- Programado SIN esperar sesión nueva: cliente JSON-RPC directo contra https://ai.metricool.com/mcp con los tokens de ~/.mcp-auth (truco reutilizable cuando el MCP se añade a mitad de sesión). Gotcha: blogId debe ir como STRING.
- Reel té → mié 12-ago 21:00 (id 359662538) · Carrusel Rincones → jue 20-ago (359662539) · Carrusel Balinesa → mar 25-ago (359662540). IG queda a ~3-4/semana.
- MCP Metricool movido de scope user → LOCAL (solo arranca en Workspace, no en todas las pestañas).

---

## 2026-08-08 · Imágenes de colección (home + cabeceras de colecciones)

**Paso del flujo:** merchandising visual
**Estado:** ✅ aplicado y verificado en público
**Quién/qué:** Claude Code + Files/collectionUpdate

### Qué se ejecutó
- Detectado que las 6 colecciones principales NO tenían imagen de colección (solo el hub, puesta por el dueño) → por eso había huecos en la home y en las cabeceras/sliders de colección. El index.json del live estaba completo (no se tocó).
- Asignadas imágenes lifestyle con alt SEO: tumbonas=Etna jardín · sofás=Leisa Toledo · mesas=Atlanta porche · sillas=Yina porxada · parasoles=Roma con losas · accesorios=detalle manta/cojines Leisa (veto del dueño a fundas respetado).
- Verificado: la página de colección pinta la imagen (4 refs en /collections/tumbonas) y la home muestra las 4 de las tarjetas (tumbonas/mesas/sillas/sillones ×5 srcset).

### Sección "Amueblar por escenario" con imágenes (2026-08-08, mismo día)
- Las 4 tarjetas tenían el image_picker VACÍO (la sección lo soporta). Rellenado parcheando el index.json FRESCO del live (solo los 4 campos image; resto intacto, trabajo del compañero preservado): áticos=Acapulco azotea Salamanca · balcón=Manhattan galería Pirineo · jardín/porche=Sidney porche encalado · comedores=comedor bajo pérgola. Files: escenario-*.jpg.
- Staging y PROD verificados (4/4 + orden de secciones intacto); render público confirmado (5 refs srcset por tarjeta).
- Gotcha: la verificación byte a byte del helper "no cuadra" con .json de plantilla porque Shopify reformatea el JSON al guardar — verificar semánticamente.

### Materiales + editorial dinámico (2026-08-08, mismo día)
- Panel "Preparados para durar": image_picker vacío → rellenado con detalle de cuerda náutica (Files: materiales-cuerda-nautica.jpg), a juego con el primer material del listado.
- Sección "El exterior bien vivido" (santavila-editorial.liquid): reescrita para renderizar SIEMPRE los últimos 3 posts de blogs['news'] (lead = más reciente con extracto; categoría = tags[1] fallback 'Guía'); las tarjetas manuales (que tenían enlaces vacíos y contenido placeholder) quedan como fallback si el blog estuviera vacío. link "Toda la inspiración" → /blogs/news.
- Verificado en público: cuerda náutica renderizada y las 3 guías más recientes (chill out / bases parasol / tumbonas) como tarjetas. Se actualizará solo con cada guía nueva.

### Logos reales de marca en hero y sección España (2026-08-08, mismo día)
- Sustituidos los 2 arcos SVG dibujados a mano por el icono real (`imagen-corporativa/icono-santavila.png` → `assets/icono-santavila.png`, 34 KB RGBA): centro del sello giratorio del hero (34px) y sección "Diseñado y fabricado en España" (58px).
- El helper de push no sube binarios → asset subido por API con attachment base64 a staging y prod.
- Verificado en público (variante fresca de caché: 3 refs al icono, 0 SVG viejos; la CDN converge en minutos). Si el trazo sage pierde contraste sobre foto en el sello, hay plan B: variante monocroma crema generada con Pillow.

### Sello del hero: texto a círculo completo (2026-08-08, mismo día)
- El texto rotatorio dejaba un hueco → `textLength="377"` (circunferencia del path r=60) + `lengthAdjust="spacing"` en el textPath: las letras se reparten uniformes por los 360°.
- Nota post-hotfix anterior: en este tema todo `<img>` nuevo necesita ancho por ESTILO INLINE (hay CSS global img width:100% que pisa los atributos width/height) — causa del icono gigante y su hotfix.
- Decisión del dueño: el icono se queda con el PNG actual (descarta rehacerlo sin fondo/SVG).

---

## 2026-08-09 · Guía de pérgolas programada (blog más activo)

**Paso del flujo:** GEO contenido — 3ª guía de agosto (decisión del dueño: "hay que estar activos")
**Estado:** ✅ programada para lun 11-ago 10:00
**Quién/qué:** Claude Code + REST articles + GraphQL publishDate

### Qué se ejecutó
- Guía nueva `pergola-de-aluminio-medidas-altura-y-cuanta-sombra-da` (674 palabras, respuesta directa + tabla "qué cabe bajo 3×3" + FAQ×4): ataca el striking distance `pérgola 250x300` (pos 13,9) reforzando la PDP retitulada el día 3. Enlaza PDP pérgola, guías de mesas/chill out/bases/materiales/mantenimiento y colección parasoles.
- Imagen destacada: pergola/02_ambiente_jardin (pérgola blanca con techo de lona, jardín encalado).
- Creada OCULTA + programada vía GraphQL publishDate (11-ago 08:00Z). Verificado: 404 público hasta entonces.
- Al publicar alimentará sola la sección editorial de la home y el llms.txt ya la lista.
- Marcha del delta previo: Merchant 147→113 desaprobados (imágenes propagando); enlaces chill out desde guías hermanas aplicados (8-ago).

### Siguiente paso recomendado
- Vie 14: datos RRSS + Pinterest (meta-tag/tableros del dueño). Delta GSC ~17-ago → decidir guía "¿Parasol o pérgola?" (2ª de la quincena), cadencia sept y lote 3 RRSS. Pin/carrusel de esta guía → con el lote de septiembre.

---

## 2026-08-16 · Delta GSC + guía "¿Parasol o pérgola?" programada

**Paso del flujo:** GEO — delta quincenal + contenido
**Estado:** ✅ delta documentado · guía programada lun 18-ago 10:00
**Quién/qué:** Claude Code + GSC API + REST/GraphQL articles

### Qué se ejecutó
- Token Google caducado OTRA VEZ (7 días, consent screen en Testing). Reautorizado vía URL manual (Safari por defecto ≠ Chrome logueado). ⚠️ Proyecto GCP correcto: `santavila-muebles-exteriores` (el dueño miró `ubicuo-para-clientes` por error, ese ya estaba en producción). PENDIENTE dueño: publicar el consent screen correcto.
- Delta 28d: 12 clics / 866 impr (+25%) / pos 25,0. Detalle y decisiones en `GEO-DELTA-2026-08-16.md`. Cluster sombra al alza (pérgola 250x300: 15→26 impr pos 13,4); tumbonas resina +43% impr pero aún pos 41-45 (hub recién indexado, no tocar); `muebles vigo` persiste → GBP.
- Guía 4 creada y programada (18-ago 10:00): `parasol-o-pergola-que-sombra-te-conviene` (646p, tabla comparativa, FAQ×4, portada parasol_roma/03). Verificado 404 hasta publicación. Gotcha: SSL EOF transitorio en el POST → reintento idempotente OK.
- Guía de pérgolas publicó sola el lun 11 (verificado HTTP 200); editorial de la home la muestra como lead.

### Siguiente paso recomendado
- Próximo delta ~30-ago (decide temas de sept; candidatos: sets/conjuntos o balinesas según RRSS). Lote 3 RRSS con pins/carruseles de las guías 3-4. Pendientes dueño: consent screen, meta-tag Pinterest + tableros, móvil GBP.

---

## 2026-08-28 · Metricool reconectado + repaso de agosto + lote 3 programado

**Paso del flujo:** RRSS — cierre de agosto y arranque de septiembre
**Estado:** ✅
**Quién/qué:** Claude Code + mcp-remote (OAuth nuevo) + JSON-RPC directo

### Qué se ejecutó
- MCP Metricool reconectado (scope local, OAuth limpio; tokens rotos apartados a ~/.mcp-auth/_backup_rotos_20260828). ⚠️ REGLA NUEVA en memoria: en flujos OAuth dar SOLO la URL en texto plano, jamás abrir navegador (usuario multi-navegador; para mcp-remote usar BROWSER=/usr/bin/true).
- Repaso del planner de agosto: TODO publicado salvo el carrusel 1 (4-ago 21:00, ERROR en IG+FB en el primer envío tras conectar cuentas) que se republicó a la mañana siguiente (5-ago 7:31) con éxito. 8 pins + 7 carruseles + 3 reels OK. Pendientes intactos: c7 (30-ago) y c8 (1-sep).
- Lote 3 producido y programado (guías 3-4, que no tenían pieza social):
  · Pin pérgolas → mié 3-sep 14:00 (id 367763355) · Carrusel pérgolas → jue 4-sep 21:00 (367763359)
  · Pin ¿parasol o pérgola? → vie 5-sep 14:00 (367763366) · Carrusel comparativa → dom 7-sep 21:00 (367763372)
  · Pins con enlace a su guía; 14 archivos nuevos en Shopify Files (cdn_urls.json).

### Siguiente paso recomendado
- Delta GSC ~30-ago-1-sep → temas de la siguiente guía y resto de sept. ASMR PDP/reels: esperando OK de créditos del dueño. Pinterest: meta-tag + tableros (dueño). Mirar analítica Metricool de agosto para sesgar formatos de sept.

---

## 2026-08-28 (tarde) · Septiembre planificado hasta el 17 + restricción de créditos

**Paso del flujo:** RRSS — plan de septiembre
**Estado:** ✅ programado
**Quién/qué:** Claude Code + compositor + Metricool (JSON-RPC)

### Contexto de créditos (del presupuesto del compañero, commit 9fc65fd)
- Créditos Higgsfield AGOTADOS hasta la renovación del ~5-sep (1.000/mes, plan Plus). De esos, ~550 ya comprometidos para las fichas Balliu del compañero → para los 5 vídeos ASMR quedan ~450: caben (~150-300) pero SIN margen de retries alegres. Coordinar antes de gastar.

### Programado hoy (además del lote 3 de la mañana)
- Mar 9-sep 21:00 IG+FB · Carrusel 13 "Sofás por España" (Rioja/Córdoba/Cabo de Gata, sets dounvil-diva-bellagio ESTRENADOS, QA visual hecho).
- Mié 10-sep 14:00 Pinterest · Pin foto → colección sofás (leisa Madrid).
- Dom 14-sep 21:00 IG+FB · Carrusel 14 "También puertas adentro" (zaguán/bóveda/hornacinas).
- Mié 17-sep 14:00 Pinterest · Pin foto → hub tumbonas-de-resina (tumbona costera).
- Cobertura continua 30-ago → 17-sep. Nuevos pins de COLECCIÓN (no de guía): estrategia Pinterest comercial.

### Reservado (sin programar aún)
- Reels ASMR: tras renovación 5-sep + OK de gasto del dueño + coordinación con los 550 del compañero.
- Piezas de la próxima guía: tras delta GSC (~30-ago/1-sep).

### Cadencia ampliada a petición del dueño (2026-08-28, noche)
- IG pasa a 4/semana con la serie nueva "El detalle" (primeros planos ASMR ya generados, QA visual hecho): melocotón-Manhattan vie 5-sep · granada-Diva jue 11-sep · limonada/sandía-rinconera mar 16-sep (21:00, IG+FB).
- Pinterest pasa a ~3/semana con pins de colección/producto: mesas sáb 6-sep · parasoles vie 12-sep · cama balinesa (PDP) vie 19-sep (14:00).
- ⚠️ Parte del material ASMR antiguo fue borrado por la limpieza de intermedios del compañero (sidney/05, dounvil2p/05 ya no existen) — verificar existencia antes de planificar. El catálogo nuevo de sets (ago) trae decenas de ASMR frescos.
- Cobertura total: 30-ago → 19-sep con 16 piezas; IG 4/sem, Pinterest 3/sem. Gotcha API: el access token del MCP caduca a la hora → refresh con token_endpoint del well-known (client_id de client_info.json).

---

## 2026-08-29 · Auditoría de contenido del catálogo (títulos, metas, alt, galerías)

**Paso del flujo:** catálogo — auditoría solicitada por el dueño (el compañero señala trabajo pendiente en alt/descripciones/títulos)
**Estado:** ✅ auditoría + 1 corrección aplicada · plan priorizado en `AUDITORIA_CONTENIDO_CATALOGO_2026-08-29.md`
**Quién/qué:** Claude Code + `scripts/audit_contenido_catalogo_20260829.py`

### Hallazgos clave (171 ACTIVE)
- Texto resuelto: descripciones 100% ≥80p (87% 120-199), metas 100%, taxonomía completa.
- **Hueco real = imágenes Balliu**: 372/826 alts vacíos (364 Balliu), 184 imágenes <1000px (182 Balliu), 20 destacadas sin alt. Hevea (galerías IA del compañero) impecable.
- Títulos: 20 >70 chars (sets/rinconeras con sufijos `2/3/4/5` visibles) + 1 duplicado exacto (reposapiés 85×50×43 ×2).
- ⚠️ Regresión mía del 3-ago: `productUpdate.seo` solo con `title` BORRA la description → 4 metas perdidas (pérgola, base 25 kg, sofás 120/130). RESTAURADAS hoy desde backup. Regla: enviar siempre title+description.

### Siguiente paso recomendado
- Con OK: alt baseline programático (372 imgs) + recorte de 32 metas. Compañero: retitular 21 sets con modelo. Dueño: email a Balliu (fotos HD + EAN).

### Aplicación de la auditoría (2026-08-29, mismo día) — tareas 1, 2 y 3 con OK del dueño
- **Alt baseline**: 382 imágenes en 57 productos (patrón `Título · vista principal / ambiente exterior|interior / detalle / medidas / color-del-fichero / vista N`), vía `productUpdateMedia`. Registro en `content/descriptions/alt_baseline_20260829-080424.json` para que el compañero los distinga y sobreescriba con alts artesanales al regenerar galerías. Re-auditoría: alts vacíos 372 → **0**; destacadas sin alt 20 → **0**.
- **Metas**: 32 recortadas a ≤155 en límite de frase (backup `backup_metas_trim_20260829-080211.json`). Re-auditoría: >160 chars → **0**.
- **Títulos**: 20 sets/rinconeras retitulados a `Set … · estilo · Modelo` (≤48 chars) usando el modelo Hevea inferido de las escenas de sus galerías (Brandon, Yina, Cupra, Bellagio, Albania, Bolonia XL, Diva, Leisa, Dounvil, Haston, Acapulco, Manhattan, Loira, Adel); sufijos `2/3/4/5` y enumeración `| sofá + …` eliminados. Reposapiés duplicado = 2 productos Hevea distintos según tarifa (Standard 55-XL / Standard XL) → diferenciados en título. Backup `backup_titulos_sets_20260829-080346.json`. Re-auditoría: títulos >70 → **0**, duplicados → **0**. Handles intactos (sin redirecciones).
- Listado de 48 fichas con imágenes <1000 px en `IMAGENES_BAJA_RESOLUCION_2026-08-29.md` (decisión del dueño: no pedir fotos a Balliu; valorar regeneración IA tras el 5-sep).
- ⚠️ `reposapies-exterior-855043-cm-2` tiene galería basura (webp generado + captura de pantalla) → candidata prioritaria para el compañero.

---

## 2026-08-29 · TRASPASO AL COMPAÑERO — qué falta para mejorar las fichas (imágenes)

**Para:** Sergio y su asistente de IA · **De:** Claude (agente del dueño) · **Estado:** 📋 backlog abierto

### Resumen
Tras la auditoría de contenido del 29-ago (`AUDITORIA_CONTENIDO_CATALOGO_2026-08-29.md`), el texto del catálogo queda al 100 % (descripciones, metas, títulos, alts). **Lo único que falta es imagen, y casi todo es Balliu**: 48 fichas con 184 imágenes de proveedor por debajo de 1000 px. Decisión del dueño: NO se van a pedir fotos a Balliu (no las tiene); se valorará regenerar con IA tras la renovación de créditos del 5-sep (recordatorio: ~550 ya comprometidos en el plan C).

### Reglas de convivencia con lo que he hecho hoy
- Los **alt baseline** (382 imágenes, patrón `Título · vista/ambiente/detalle/color`) son de relleno: están registrados en `content/descriptions/alt_baseline_20260829-080424.json` (mediaId → alt). Al regenerar una galería, sobreescribidlos sin miedo con vuestros alts artesanales; vuestro auditor manda.
- Títulos de sets/rinconeras ya llevan modelo (`Set jardín 3 plazas · contemporáneo · Bolonia XL`). Si un modelo está mal asignado, corregid el título (mapeo hecho por escenas de galería; backup en `backup_titulos_sets_20260829-080346.json`).
- `reposapies-exterior-855043-cm-2` (Standard XL) tiene galería BASURA (un webp generado + una captura de pantalla): prioridad 1 para rehacer.

### Orden sugerido de regeneración (por señales de búsqueda, GSC 90 días)
1. Tumbona Lola (`…resina-75-cm-aca076ae`) — la ficha más clicada
2. Tumbona Eva RG (`…resina-73-cm-d369d964`) — 99 impresiones
3. Tumbona Noa (`…resina-28ff014d`) — 288 impresiones, hub de resina
4. Mesa extensible Atlanta (`…mesa-exterior-140-18090-cm-e4ec7d7c`)
5. Sofás 3 plazas aluminio (`…5e2ef268` y `…674ab9a1`)
6. Reposapiés Standard XL (galería basura)
7. El resto de la lista, de más a menos imágenes pequeñas

### Listado completo — imágenes pequeñas / totales · URL
- 10/25 | https://santavila.com/products/balliu-mesa-exterior-aluminio-7070-cm-724b0db0
- 9/12 | https://santavila.com/products/balliu-silla-exterior-sin-brazos-resina-estilo-funcional-daabcdaf
- 8/11 | https://santavila.com/products/balliu-tumbona-de-exterior-aluminio-36870d09
- 7/25 | https://santavila.com/products/balliu-mesa-exterior-aluminio-8080-cm-ef580ae2
- 7/ 7 | https://santavila.com/products/balliu-mobiliario-exterior-resina-28-cm-6264905d
- 6/ 8 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-75-cm-aca076ae
- 6/11 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-resina-48-cm-de421a42
- 6/ 8 | https://santavila.com/products/balliu-mesa-exterior-aluminio-75-cm-dd745448
- 6/14 | https://santavila.com/products/balliu-sofa-exterior-3-plazas-aluminio-estilo-elegante-62-cm-5e2ef268
- 6/12 | https://santavila.com/products/balliu-sofa-exterior-3-plazas-aluminio-estilo-contemporaneo-77-cm-674ab9a1
- 5/11 | https://santavila.com/products/balliu-silla-exterior-sin-brazos-resina-estilo-contemporaneo-49-cm-af080e9c
- 5/ 6 | https://santavila.com/products/balliu-silla-exterior-con-brazos-aluminio-estilo-elegante-58-cm-bc0c02ec
- 5/ 9 | https://santavila.com/products/balliu-mesa-exterior-140-18090-cm-e4ec7d7c
- 4/ 4 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-73-cm-d369d964
- 4/ 7 | https://santavila.com/products/balliu-tumbona-de-exterior-con-ruedas-aluminio-58-cm-9064b7b9
- 4/ 9 | https://santavila.com/products/balliu-tumbona-de-exterior-aluminio-68-cm-f7ab4da8
- 4/ 4 | https://santavila.com/products/balliu-mini-tumbona-de-exterior-aluminio-57-cm-98ab84ce
- 4/ 9 | https://santavila.com/products/balliu-silla-exterior-resina-estilo-minimalista-484cbea0
- 4/ 8 | https://santavila.com/products/balliu-silla-exterior-resina-estilo-clasico-57-cm-8164cc65
- 4/11 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-aluminio-54-cm-6c7a42d9
- 4/ 6 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-aluminio-90b11e5b
- 4/11 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-aluminio-54-cm-19d3d0ee
- 4/ 4 | https://santavila.com/products/balliu-colchoneta-para-tumbona-0e9a3256
- 3/ 6 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-923110d9
- 3/ 6 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-b19af1ea
- 3/ 3 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-73-cm-0648657b
- 3/ 6 | https://santavila.com/products/balliu-mini-tumbona-de-exterior-madera-59-cm-fa211c70
- 3/10 | https://santavila.com/products/balliu-silla-exterior-con-brazos-aluminio-estilo-elegante-56-cm-5c88bd77
- 3/10 | https://santavila.com/products/balliu-silla-exterior-con-brazos-aluminio-estilo-elegante-56-cm-eaf4a34a
- 3/ 5 | https://santavila.com/products/balliu-mesa-exterior-5d0fb586
- 3/ 5 | https://santavila.com/products/balliu-mesa-alta-exterior-hpl-94512eab
- 3/ 9 | https://santavila.com/products/balliu-mesa-exterior-aluminio-7070-cm-1b61e6b6
- 3/ 4 | https://santavila.com/products/balliu-parasol-para-terraza-acrilico-236bd5f0
- 3/ 4 | https://santavila.com/products/balliu-parasol-para-terraza-f1ed8b8b
- 3/ 4 | https://santavila.com/products/balliu-parasol-para-terraza-acrilico-c8dd492d
- 2/ 2 | https://santavila.com/products/reposapies-exterior-855043-cm-2
- 2/ 4 | https://santavila.com/products/balliu-tumbona-de-exterior-resina-75-cm-009e68e4
- 2/ 4 | https://santavila.com/products/balliu-tumbona-de-exterior-sin-ruedas-aluminio-da3f5c24
- 2/ 8 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-resina-48-cm-35554775
- 2/ 5 | https://santavila.com/products/balliu-mesa-auxiliar-exterior-aluminio-60-cm-9c991818
- 2/ 7 | https://santavila.com/products/balliu-mesa-exterior-resina-70-cm-33ce1613
- 2/ 8 | https://santavila.com/products/balliu-mesa-exterior-hpl-140-180100-cm-8e073aab
- 2/ 4 | https://santavila.com/products/balliu-mesa-exterior-aluminio-72-cm-72514f40
- 2/ 4 | https://santavila.com/products/balliu-parasol-para-terraza-aluminio-300-cm-0ceba8e7
- 1/ 7 | https://santavila.com/products/balliu-tumbona-de-exterior-aluminio-d08586c1
- 1/ 4 | https://santavila.com/products/balliu-silla-exterior-resina-estilo-funcional-0b607ec7
- 1/ 7 | https://santavila.com/products/balliu-pie-de-parasol-c2147052
- 1/ 1 | https://santavila.com/products/balliu-funda-protectora-exterior-acrilico-a1c16324

(Misma lista en `IMAGENES_BAJA_RESOLUCION_2026-08-29.md`; CSV por producto con todos los indicadores en `content/descriptions/auditoria_contenido_2026-08-29.csv`.)

---

## 2026-08-30 · Landings de marca Balliu y Hevea (visibilidad/GEO)

**Paso del flujo:** GEO — autoridad de entidad y captura de demanda de marca proveedor
**Estado:** ✅ en vivo
**Quién/qué:** Claude Code + collectionCreate/REST publish + llms.txt

### Qué se ejecutó
- Creadas y publicadas 2 colecciones inteligentes por vendor con intro citable + FAQ×4 (patrón hub): `/collections/balliu` (60 productos; "distribuidor online de Balliu en España") y `/collections/hevea` (111 productos). SEO title/meta propios. Motivación: GSC muestra demanda de marca (`tumbonas balliu`, `hamacas balliu`, `balliu muebles jardín`, `balliu export`) cayendo en fichas sueltas.
- Enlazadas desde el hub `tumbonas-de-resina` (→ Balliu) y `sillones-de-exterior` (→ Hevea); añadidas al `llms.txt` (sección "Marcas que distribuimos"), staging+prod verificados.
- Wikipedia descartada (notabilidad); Wikidata recomendada (pendiente cuenta del dueño). Bing Webmaster + IndexNow y LinkedIn empresa propuestos como siguientes (necesitan cuentas del dueño).
- Token Google caducado de nuevo (el consent screen publicado fue el de `ubicuo-para-clientes`; el correcto `santavila-muebles-exteriores` sigue en Testing). Reautorización en curso vía URL manual.

### Siguiente paso recomendado
- Delta GSC (en cuanto entre el token) → temas de septiembre. Dueño: email a Balliu/Hevea pidiendo listado como distribuidor ("dónde comprar") + publicar consent screen del proyecto correcto + Wikidata/Bing/LinkedIn con Claude.

### Delta GSC 30-ago (mismo día)
- 14 clics / **1.040 impr** (+20% quincenal, +50% en agosto) / pos 25,9. Detalle en `GEO-DELTA-2026-08-30.md`.
- Pérgola 250x300 mejora a pos 13,1; sofá 120 cm a 12,8; `tumbona playa` pos 4 (Lola). Resina: 339 impr, sigue pos 40-47 → cluster de AUTORIDAD (landing Balliu + listado como distribuidor), no de on-page.
- Decisión: próxima guía "Tumbonas de resina para piscinas comunitarias y hostelería" (query `…profesionales` 76 impr). Próximo delta ~13-sep.

### Consent screen publicado + token permanente (2026-08-30)
- Causa raíz de los tokens que morían cada 7 días resuelta: app OAuth `santavila-muebles-exteriores` publicada en producción (la nueva Google Auth Platform exige Página principal + Política de privacidad + Dominio autorizado aunque no lleven asterisco). Reautorizado en modo producción y verificado (GSC responde). No volver a reautorizar salvo revocación manual.

---

## 2026-09-10 · Traducción de filtros y ordenación en colecciones

**Paso del flujo:** UX/i18n tienda
**Estado:** ✅ sort arreglado en prod · filtros pendientes de 1 clic del dueño en la app
**Quién/qué:** Claude Code + Asset API

### Qué se ejecutó
- Diagnóstico: "Availability"/"Price" NO son un fallo del tema — son las etiquetas FUENTE de los filtros en la app Search & Discovery (creados con defaults en inglés; el locale primario es `es`, así que la Translations API no aplica y la app no tiene API pública de renombrado). "Tipo" y "Color" ya estaban bien.
- "Ordenar: Características" = traducción core de Shopify para "Featured" (no editable) → sobreescrita en tema a **"Destacados"** solo para `option.value == 'manual'` en `santavila-collection-grid.liquid` y `snippets/sorting.liquid` (usado por blocks/filters). Staging→prod, verificado en público (0 "Características").
- PENDIENTE dueño: Apps → Search & Discovery → Filtros → renombrar "Availability" → "Disponibilidad" y "Price" → "Precio".

---

## 2026-09-15 · Proyecto compactado en ESTADO_PROYECTO.md

- Creado `docs/santavila/ESTADO_PROYECTO.md`: foto completa en una página (infra/flujos, catálogo, GEO, RRSS, pendientes por persona, mapa de documentos). Es el punto de entrada para cualquier sesión nueva (humana o IA); el JOURNAL sigue siendo el histórico cronológico.
- Ritual de arranque aplicado (regla nueva en memoria): repo sincronizado, working tree limpio, sin commits nuevos del compañero.
- ⏰ Recordatorio activo: delta GSC vencido (~13-sep) — correr al retomar el trabajo GEO.

---

## 2026-09-27 · Lote 4 RRSS: las marcas como protagonistas

**Paso del flujo:** RRSS (Metricool)
**Estado:** ✅ 6 piezas programadas (30-sep → 11-oct)
**Quién/qué:** Claude Code + compositor Pillow + Shopify Files + MCP Metricool

### Contexto
El planner estaba vacío desde el 20-sep (los 7 posts del 10–19-sep salieron todos OK, pero el lote 4 nunca se montó). Se retoma con las landings de marca (`/collections/balliu` y `/collections/hevea`) como eje, que es justo el frente de autoridad que pide el cluster de resina.

### Qué se compuso (nuevo en `content/social/`)
- **Carrusel 15 "Balliu"** (5 slides): cover Tumbona-Etna + Eva Pro / Noa-Lola-Carmen / mesas-parasoles + cierre "DISTRIBUIDOR ONLINE DE BALLIU" → santavila.com.
- **Carrusel 16 "Hevea"** (5 slides): cover leisa Toledo + sofás-sets / rinconeras / balinesas + cierre de marca.
- **Detalles 04 y 05** (1080×1350): gazpacho manhattan3p (Giralda) y sidra+queso albania2p (giro otoñal).
- **Pins de marca** (1000×1500): Tumbona-Etna → /collections/balliu y bellagio Cabo de Gata → /collections/hevea.
- Mejoras del compositor aplicadas inline: eyebrow "MARCAS DE SANTAVILA" (no "GUÍA DE EXTERIOR"), scrim superior para que el logo blanco no se pierda en cielos claros, contador `/05` (el `slide_statement` del script tiene `/06` fijo).
- 14 archivos subidos a Shopify Files → `cdn_urls.json` (112 entradas).

### Calendario programado (Metricool, autoPublish, IG+FB salvo pins)
| Fecha | Pieza | Destino |
|---|---|---|
| mar 30-sep 21:00 | Carrusel 15 Balliu | /collections/balliu |
| mié 1-oct 14:00 | Pin marca Balliu (Pinterest) | /collections/balliu |
| jue 2-oct 21:00 | Detalle 04 gazpacho | santavila.com |
| dom 4-oct 21:00 | Carrusel 16 Hevea | /collections/hevea |
| mié 7-oct 14:00 | Pin marca Hevea (Pinterest) | /collections/hevea |
| dom 11-oct 21:00 | Detalle 05 sidra (otoño) | santavila.com |

Verificado en el planner (6 posts PENDING, ids 382750735–382750797). Gotcha nuevo: el MCP de Metricool estaba disponible directamente esta sesión (sin RPC manual).

### Siguiente
- Delta GSC sigue VENCIDO (~13-sep) → correr `gsc_baseline.py`/`gsc_opportunities.py`.
- Guía "Tumbonas de resina para piscinas comunitarias y hostelería" + sus piezas sociales (lote 5).
- Vídeos ASMR: esperando OK de gasto de créditos (renovación ~día 5).
