<html>
<body>
<!--StartFragment--><h1 dir="auto" data-start="765" data-end="829" class="PDq2pG_selectionAnchorContainer">Desarrollo y diseño de aplicaciones móviles: Proyecto Mi Stock<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 dir="auto" data-start="831" data-end="849">1. Introducción</h2>
<p dir="auto" data-start="851" data-end="1173">El desarrollo de una aplicación móvil combina programación, diseño y experiencia de usuario. Para crear una aplicación funcional no solamente es necesario desarrollar el código, sino también conocer las necesidades de los usuarios, organizar correctamente las funciones y diseñar una interfaz que sea sencilla de utilizar.</p>
<p dir="auto" data-start="1175" data-end="1411">En este módulo he relacionado los conceptos estudiados sobre diseño de aplicaciones con mi proyecto <strong data-start="1275" data-end="1287">Mi Stock</strong>, una aplicación Android que estoy desarrollando para facilitar la gestión de los productos de consumo habitual en el hogar.</p>
<p dir="auto" data-start="1413" data-end="1812">El objetivo de Mi Stock es permitir al usuario conocer qué productos tiene disponibles, qué cantidad queda de cada uno y cuándo es necesario realizar una nueva compra. Además, la aplicación permitirá registrar precios, tiendas habituales, compras y movimientos del inventario, así como generar alertas cuando un producto alcance una cantidad mínima configurada. <span class="contents" data-content-reference-start="1758" data-content-reference-end="1779"></span></p>
<hr data-start="1814" data-end="1817">
<h2 dir="auto" data-start="1819" data-end="1861">2. ¿Qué es el diseño de una aplicación?</h2>
<p dir="auto" data-start="1863" data-end="1999">El diseño de una aplicación consiste en planificar cómo estará organizada, qué funciones tendrá y cómo interactuará el usuario con ella.</p>
<p dir="auto" data-start="2001" data-end="2055">Antes de comenzar el desarrollo es importante definir:</p>
<ul data-start="2057" data-end="2288">
<li data-start="2057" data-end="2089">
El propósito de la aplicación.
</li>
<li data-start="2090" data-end="2112">
El público objetivo.
</li>
<li data-start="2113" data-end="2143">
Las necesidades del usuario.
</li>
<li data-start="2144" data-end="2181">
El problema que se quiere resolver.
</li>
<li data-start="2182" data-end="2210">
Las funciones principales.
</li>
<li data-start="2211" data-end="2241">
La estructura de navegación.
</li>
<li data-start="2242" data-end="2261">
El diseño visual.
</li>
<li data-start="2262" data-end="2288">
La forma de interacción.
</li>
</ul>
<p dir="auto" data-start="2290" data-end="2494">Andromo destaca la importancia de definir el propósito de la aplicación, el público objetivo, el problema que se quiere solucionar y las funcionalidades antes de comenzar su construcción (Andromo, s. f.).</p>
<p dir="auto" data-start="2496" data-end="2889">En el caso de <strong data-start="2510" data-end="2522">Mi Stock</strong>, el problema identificado es que en un hogar muchas veces no se recuerda cuántas unidades quedan de determinados productos o cuándo es necesario volver a comprarlos. Por ejemplo, el usuario puede tener solamente dos botellas de Coca-Cola o algunas unidades de agua y no darse cuenta de que el producto está próximo a terminarse. <span class="contents" data-content-reference-start="2819" data-content-reference-end="2840"></span></p>
<p dir="auto" data-start="2891" data-end="2974">Por esta razón, Mi Stock busca centralizar esta información en una sola aplicación.</p>
<hr data-start="2976" data-end="2979">
<h1 dir="auto" data-start="2981" data-end="3014">3. UX y UI aplicados a Mi Stock</h1>
<h2 dir="auto" data-start="3016" data-end="3046">UX – Experiencia de usuario</h2>
<p dir="auto" data-start="3048" data-end="3193">La experiencia de usuario se refiere a la manera en que una persona utiliza la aplicación y a la facilidad con la que puede completar sus tareas.</p>
<p dir="auto" data-start="3195" data-end="3271">En Mi Stock, la experiencia del usuario debe permitir que una persona pueda:</p>
<ul data-start="3273" data-end="3568">
<li data-start="3273" data-end="3324">
Consultar rápidamente el estado de su inventario.
</li>
<li data-start="3325" data-end="3365">
Saber qué productos tienen poco stock.
</li>
<li data-start="3366" data-end="3392">
Añadir nuevos productos.
</li>
<li data-start="3393" data-end="3420">
Modificar las cantidades.
</li>
<li data-start="3421" data-end="3444">
Registrar una compra.
</li>
<li data-start="3445" data-end="3470">
Consultar el historial.
</li>
<li data-start="3471" data-end="3489">
Recibir alertas.
</li>
<li data-start="3490" data-end="3531">
Consultar precios y tiendas habituales.
</li>
<li data-start="3532" data-end="3568">
Revisar sus estadísticas de gasto.
</li>
</ul>
<p dir="auto" data-start="3570" data-end="3790">Mi borrador propone que la pantalla principal muestre un resumen del inventario, incluyendo el número de productos, los productos con stock bajo y el valor aproximado del inventario. <span class="contents" data-content-reference-start="3704" data-content-reference-end="3725"></span></p>
<p dir="auto" data-start="3792" data-end="3895">Esto permite que el usuario pueda obtener información importante sin tener que entrar en cada producto.</p>
<h2 dir="auto" data-start="3897" data-end="3924">UI – Interfaz de usuario</h2>
<p dir="auto" data-start="3926" data-end="4026">La interfaz de usuario corresponde a los elementos visuales con los que interactúa la persona, como:</p>
<ul data-start="4028" data-end="4127">
<li data-start="4028" data-end="4038">
Botones.
</li>
<li data-start="4039" data-end="4049">
Colores.
</li>
<li data-start="4050" data-end="4064">
Tipografías.
</li>
<li data-start="4065" data-end="4074">
Iconos.
</li>
<li data-start="4075" data-end="4086">
Imágenes.
</li>
<li data-start="4087" data-end="4095">
Menús.
</li>
<li data-start="4096" data-end="4114">
Campos de texto.
</li>
<li data-start="4115" data-end="4127">
Pantallas.
</li>
</ul>
<p dir="auto" data-start="4129" data-end="4424">En el diseño de Mi Stock he planteado una interfaz sencilla y moderna. En el wireframe de la pantalla de inicio se muestra un resumen del stock, una lista de productos y una navegación inferior con opciones como <strong data-start="4341" data-end="4385">Inicio, Historial, Añadir y Estadísticas</strong>. <span class="contents" data-content-reference-start="4322" data-content-reference-end="4343"></span></p>
<p dir="auto" data-start="4426" data-end="4615">Mobivery señala que el diseño UX/UI debe considerar aspectos como la arquitectura de navegación, los wireframes, la validación, el diseño visual, los prototipos y las pruebas (Abajo, 2018).</p>
<hr data-start="4617" data-end="4620">
<h1 dir="auto" data-start="4622" data-end="4656">4. Proceso de diseño de Mi Stock</h1>
<p dir="auto" data-start="4658" data-end="4749">El proceso de diseño de Mi Stock puede relacionarse con las etapas propuestas por Mobivery.</p>
<h3 dir="auto" data-start="4751" data-end="4779">1. Recopilar información</h3>
<p dir="auto" data-start="4781" data-end="4937">Primero se identifica el problema que se quiere solucionar: controlar los productos disponibles en el hogar y saber cuándo es necesario realizar una compra.</p>
<h3 dir="auto" data-start="4939" data-end="4964">2. Buscar referencias</h3>
<p dir="auto" data-start="4966" data-end="5142">Se pueden analizar otras aplicaciones relacionadas con listas de compras, inventarios o gestión de productos para identificar elementos útiles y evitar problemas de usabilidad.</p>
<h3 dir="auto" data-start="5144" data-end="5170">3. Crear la navegación</h3>
<p dir="auto" data-start="5172" data-end="5221">En Mi Stock se han definido diferentes secciones:</p>
<ul data-start="5223" data-end="5307">
<li data-start="5223" data-end="5232">
Inicio.
</li>
<li data-start="5233" data-end="5256">
Detalle del producto.
</li>
<li data-start="5257" data-end="5267">
Alertas.
</li>
<li data-start="5268" data-end="5280">
Historial.
</li>
<li data-start="5281" data-end="5296">
Estadísticas.
</li>
<li data-start="5297" data-end="5307">
Ajustes.
</li>
</ul>
<h3 dir="auto" data-start="5309" data-end="5332">4. Crear wireframes</h3>
<p dir="auto" data-start="5334" data-end="5556">Se han realizado esquemas iniciales de las pantallas. Por ejemplo, el wireframe de la pantalla principal muestra el resumen del inventario y los productos con sus cantidades y estados. <span class="contents" data-content-reference-start="5438" data-content-reference-end="5459"></span></p>
<h3 dir="auto" data-start="5558" data-end="5589">5. Validar la funcionalidad</h3>
<p dir="auto" data-start="5591" data-end="5728">Antes de desarrollar completamente la aplicación es necesario comprobar que la navegación y las funciones tengan sentido para el usuario.</p>
<h3 dir="auto" data-start="5730" data-end="5756">6. Diseñar la interfaz</h3>
<p dir="auto" data-start="5758" data-end="5870">Posteriormente se pueden definir los colores, botones, tipografías, iconos, imágenes y demás elementos visuales.</p>
<h3 dir="auto" data-start="5872" data-end="5897">7. Crear el prototipo</h3>
<p dir="auto" data-start="5899" data-end="5976">El prototipo permitirá comprobar cómo se relacionan las diferentes pantallas.</p>
<h3 dir="auto" data-start="5978" data-end="5996">8. Desarrollar</h3>
<p dir="auto" data-start="5998" data-end="6099">Una vez validado el diseño, se puede implementar utilizando las tecnologías propuestas para Mi Stock:</p>
<ul data-start="6101" data-end="6283">
<li data-start="6101" data-end="6110">
Kotlin.
</li>
<li data-start="6111" data-end="6128">
Android Studio.
</li>
<li data-start="6129" data-end="6147">
Jetpack Compose.
</li>
<li data-start="6148" data-end="6168">
Room sobre SQLite.
</li>
<li data-start="6169" data-end="6189">
Arquitectura MVVM.
</li>
<li data-start="6190" data-end="6205">
Git y GitHub.
</li>
<li data-start="6206" data-end="6283">
Sistema de notificaciones de Android. <span class="contents" data-content-reference-start="6149" data-content-reference-end="6170"></span>
</li>
</ul>
<h3 dir="auto" data-start="6285" data-end="6308">9. Realizar pruebas</h3>
<p dir="auto" data-start="6310" data-end="6412">Se debe probar la aplicación para comprobar que las funciones y la navegación funcionan correctamente.</p>
<h3 dir="auto" data-start="6414" data-end="6447">10. Preparar la versión final</h3>
<p dir="auto" data-start="6449" data-end="6553">Finalmente se podrán realizar los ajustes necesarios para disponer de una versión funcional de Mi Stock.</p>
<p dir="auto" data-start="6555" data-end="6702">Este proceso coincide con el enfoque de Mobivery, que plantea que el diseño debe validarse y probarse antes y después del desarrollo (Abajo, 2018).</p>
<hr data-start="6704" data-end="6707">
<h1 dir="auto" data-start="6709" data-end="6740">5. ¿Quién utilizará Mi Stock?</h1>
<p dir="auto" data-start="6742" data-end="6872">El usuario principal de Mi Stock será una persona que quiera llevar un control de los productos que tiene disponibles en su hogar.</p>
<p dir="auto" data-start="6874" data-end="6916">El usuario podrá registrar productos como:</p>
<ul data-start="6918" data-end="7014">
<li data-start="6918" data-end="6925">
Agua.
</li>
<li data-start="6926" data-end="6938">
Coca-Cola.
</li>
<li data-start="6939" data-end="6947">
Fanta.
</li>
<li data-start="6948" data-end="6956">
Leche.
</li>
<li data-start="6957" data-end="6975">
Papel higiénico.
</li>
<li data-start="6976" data-end="7014">
Otros productos de consumo habitual.
</li>
</ul>
<p dir="auto" data-start="7016" data-end="7296">La aplicación estará pensada inicialmente para utilizarse dentro de un hogar y no requerirá necesariamente cuentas de usuario en su primera versión. En el futuro podría incorporarse un sistema multiusuario y sincronización entre dispositivos. <span class="contents" data-content-reference-start="7146" data-content-reference-end="7167"></span></p>
<p dir="auto" data-start="7298" data-end="7460">Google recomienda utilizar una <strong data-start="7329" data-end="7351">persona de usuario</strong> para representar de forma concreta a quién se dirige el diseño y cuáles son sus objetivos (Google, s. f.-a).</p>
<p dir="auto" data-start="7462" data-end="7499">Para Mi Stock, la persona podría ser:</p>
<p dir="auto" data-start="7501" data-end="7567"><strong data-start="7501" data-end="7513">Persona:</strong> usuario encargado de controlar las compras del hogar.</p>
<p dir="auto" data-start="7569" data-end="7641"><strong data-start="7569" data-end="7583">Necesidad:</strong> saber qué productos quedan y cuáles necesitan reposición.</p>
<p dir="auto" data-start="7643" data-end="7737"><strong data-start="7643" data-end="7656">Objetivo:</strong> evitar que los productos de uso habitual se terminen sin que el usuario lo sepa.</p>
<hr data-start="7739" data-end="7742">
<h1 dir="auto" data-start="7744" data-end="7768">6. ¿Qué hará Mi Stock?</h1>
<p dir="auto" data-start="7770" data-end="7856">Mi Stock tendrá diferentes funcionalidades relacionadas con la gestión del inventario.</p>
<p dir="auto" data-start="7858" data-end="7885">El usuario podrá registrar:</p>
<ul data-start="7887" data-end="8042">
<li data-start="7887" data-end="7909">
Nombre del producto.
</li>
<li data-start="7910" data-end="7922">
Categoría.
</li>
<li data-start="7923" data-end="7941">
Cantidad actual.
</li>
<li data-start="7942" data-end="7960">
Cantidad máxima.
</li>
<li data-start="7961" data-end="7979">
Cantidad mínima.
</li>
<li data-start="7980" data-end="8000">
Precio por unidad.
</li>
<li data-start="8001" data-end="8019">
Tienda habitual.
</li>
<li data-start="8020" data-end="8042">
Imagen del producto.
</li>
</ul>
<p dir="auto" data-start="8044" data-end="8152">También podrá registrar compras, consumos y movimientos de inventario. <span class="contents" data-content-reference-start="7986" data-content-reference-end="8007"></span></p>
<p dir="auto" data-start="8154" data-end="8166">Por ejemplo:</p>
<p dir="auto" data-start="8168" data-end="8185"><strong data-start="8168" data-end="8185">Coca-Cola 2 L</strong></p>
<ul data-start="8187" data-end="8298">
<li data-start="8187" data-end="8208">
Cantidad actual: 2.
</li>
<li data-start="8209" data-end="8231">
Cantidad máxima: 12.
</li>
<li data-start="8232" data-end="8250">
Stock mínimo: 3.
</li>
<li data-start="8251" data-end="8268">
Precio: 1,65 €.
</li>
<li data-start="8269" data-end="8298">
Tienda habitual: Mercadona.
</li>
</ul>
<p dir="auto" data-start="8300" data-end="8339">Cuando el usuario compre seis unidades:</p>
<p dir="auto" data-start="8341" data-end="8363"><strong data-start="8341" data-end="8363">2 + 6 = 8 unidades</strong></p>
<p dir="auto" data-start="8365" data-end="8395">Si posteriormente consume una:</p>
<p dir="auto" data-start="8397" data-end="8420"><strong data-start="8397" data-end="8420">8 − 1 = 7 unidades.</strong></p>
<p dir="auto" data-start="8422" data-end="8530">De esta forma, la aplicación puede mantener actualizado el inventario. <span class="contents" data-content-reference-start="8348" data-content-reference-end="8369"></span></p>
<hr data-start="8532" data-end="8535">
<h1 dir="auto" data-start="8537" data-end="8563">7. ¿Cuándo se utilizará?</h1>
<p dir="auto" data-start="8565" data-end="8687">Mi Stock se utilizará principalmente cuando el usuario necesite consultar, actualizar o controlar los productos del hogar.</p>
<p dir="auto" data-start="8689" data-end="8719">Por ejemplo, puede utilizarse:</p>
<ul data-start="8721" data-end="8905">
<li data-start="8721" data-end="8752">
Antes de realizar una compra.
</li>
<li data-start="8753" data-end="8786">
Después de realizar una compra.
</li>
<li data-start="8787" data-end="8819">
Cuando se consume un producto.
</li>
<li data-start="8820" data-end="8860">
Cuando se desea revisar el inventario.
</li>
<li data-start="8861" data-end="8905">
Cuando se recibe una alerta de stock bajo.
</li>
</ul>
<p dir="auto" data-start="8907" data-end="9147">La aplicación también podrá utilizarse sin conexión a Internet para las funciones principales del inventario, ya que el borrador plantea almacenar la información localmente mediante Room sobre SQLite. <span class="contents" data-content-reference-start="8947" data-content-reference-end="8968"></span></p>
<hr data-start="9149" data-end="9152">
<h1 dir="auto" data-start="9154" data-end="9179">8. ¿Dónde se utilizará?</h1>
<p dir="auto" data-start="9181" data-end="9251">Mi Stock será desarrollada inicialmente para <strong data-start="9226" data-end="9250">dispositivos Android</strong>.</p>
<p dir="auto" data-start="9253" data-end="9416">La aplicación utilizará Android Studio como entorno de desarrollo, Kotlin como lenguaje y Jetpack Compose para la interfaz. <span class="contents" data-content-reference-start="9198" data-content-reference-end="9219"></span></p>
<p dir="auto" data-start="9418" data-end="9572">El diseño también debe considerar las características de los dispositivos móviles y la facilidad para utilizar la aplicación mediante una pantalla táctil.</p>
<p dir="auto" data-start="9574" data-end="9778">Google señala que el diseño debe considerar diferentes dispositivos y formas de interacción, especialmente cuando se utilizan elementos de voz, visuales y otros componentes interactivos (Google, s. f.-a).</p>
<hr data-start="9780" data-end="9783">
<h1 dir="auto" data-start="9785" data-end="9816">9. ¿Cómo funcionará Mi Stock?</h1>
<p dir="auto" data-start="9818" data-end="9872">El usuario podrá comenzar desde la pantalla de inicio.</p>
<p dir="auto" data-start="9874" data-end="9914">En el diseño inicial se plantea mostrar:</p>
<p dir="auto" data-start="9916" data-end="9928"><strong data-start="9916" data-end="9928">Mi Stock</strong></p>
<ul data-start="9930" data-end="10004">
<li data-start="9930" data-end="9945">
12 productos.
</li>
<li data-start="9946" data-end="9975">
3 productos con stock bajo.
</li>
<li data-start="9976" data-end="10004">
Valor aproximado: 48,75 €.
</li>
</ul>
<p dir="auto" data-start="10006" data-end="10060">Debajo aparecerá el listado de productos, por ejemplo:</p>
<div dir="auto" class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Producto | Existencias | Estado
-- | -- | --
Agua 1,5 L | 4/24 | Stock bajo
Coca-Cola 2 L | 2/12 | Muy bajo
Fanta Naranja 2 L | 3/12 | Stock bajo
Leche Entera 1 L | 6/12 | Disponible

</div></div>
<p dir="auto" data-start="10268" data-end="10394">Este diseño permite que el usuario pueda conocer rápidamente el estado del inventario. <span class="contents" data-content-reference-start="10158" data-content-reference-end="10179"></span></p>
<hr data-start="10396" data-end="10399">
<h1 dir="auto" data-start="10401" data-end="10452">10. ¿Por qué es importante el diseño en Mi Stock?</h1>
<p dir="auto" data-start="10454" data-end="10535">El diseño es importante porque Mi Stock manejará diferentes tipos de información.</p>
<p dir="auto" data-start="10537" data-end="10659">Si toda la información apareciera de manera desorganizada, al usuario le resultaría más difícil encontrar lo que necesita.</p>
<p dir="auto" data-start="10661" data-end="10745">Por esta razón, el diseño permitirá organizar la aplicación en diferentes secciones:</p>
<h3 dir="auto" data-start="10747" data-end="10757">Inicio</h3>
<p dir="auto" data-start="10758" data-end="10793">Resumen del inventario y productos.</p>
<h3 dir="auto" data-start="10795" data-end="10819">Detalle del producto</h3>
<p dir="auto" data-start="10820" data-end="10856">Información específica del producto.</p>
<h3 dir="auto" data-start="10858" data-end="10869">Alertas</h3>
<p dir="auto" data-start="10870" data-end="10905">Productos que necesitan reposición.</p>
<h3 dir="auto" data-start="10907" data-end="10920">Historial</h3>
<p dir="auto" data-start="10921" data-end="10953">Compras, consumos y movimientos.</p>
<h3 dir="auto" data-start="10955" data-end="10971">Estadísticas</h3>
<p dir="auto" data-start="10972" data-end="11001">Gastos y productos comprados.</p>
<h3 dir="auto" data-start="11003" data-end="11014">Ajustes</h3>
<p dir="auto" data-start="11015" data-end="11076">Configuración de alertas, categorías, tiendas y preferencias.</p>
<p dir="auto" data-start="11078" data-end="11188">Estas secciones están contempladas en el borrador inicial de Mi Stock. <span class="contents" data-content-reference-start="10934" data-content-reference-end="10955"></span></p>
<hr data-start="11190" data-end="11193">
<h1 dir="auto" data-start="11195" data-end="11245">11. Diseño de conversaciones aplicado a Mi Stock</h1>
<p dir="auto" data-start="11247" data-end="11435">Google define el diseño de conversaciones como un enfoque basado en la conversación humana que busca crear interacciones más naturales entre las personas y la tecnología (Google, s. f.-b).</p>
<p dir="auto" data-start="11437" data-end="11622">Aunque la primera versión de Mi Stock no está planteada específicamente como una aplicación de voz, estos principios pueden aplicarse a la forma en que la aplicación informa al usuario.</p>
<p dir="auto" data-start="11624" data-end="11710">Por ejemplo, cuando un producto alcance el nivel mínimo, la aplicación podría mostrar:</p>
<blockquote data-start="11712" data-end="11732">
<p dir="auto" data-start="11714" data-end="11732"><strong data-start="11714" data-end="11732">Stock muy bajo</strong></p>
</blockquote>
<p dir="auto" data-start="11734" data-end="11765">Y enviar una notificación como:</p>
<blockquote data-start="11767" data-end="11852">
<p dir="auto" data-start="11769" data-end="11852"><strong data-start="11769" data-end="11782">Mi Stock:</strong> Quedan pocas unidades de Coca-Cola 2 L. Solo quedan 2 de 12 unidades.</p>
</blockquote>
<p dir="auto" data-start="11854" data-end="11956">Esta forma de comunicación permite informar al usuario de manera directa sobre lo que está sucediendo.</p>
<p dir="auto" data-start="11958" data-end="12153">También es importante definir qué ocurre cuando se produce un error, por ejemplo, si el usuario introduce una cantidad incorrecta o intenta guardar un producto sin completar los datos necesarios.</p>
<hr data-start="12155" data-end="12158">
<h1 dir="auto" data-start="12160" data-end="12183">12. Usuario y persona</h1>
<p dir="auto" data-start="12185" data-end="12283">Para diseñar Mi Stock es necesario pensar en las características del usuario y en sus necesidades.</p>
<p dir="auto" data-start="12285" data-end="12427">Una persona que utiliza la aplicación probablemente busca ahorrar tiempo y evitar tener que recordar manualmente qué productos quedan en casa.</p>
<p dir="auto" data-start="12429" data-end="12504">Por eso, la aplicación debe mostrar información importante de forma rápida.</p>
<p dir="auto" data-start="12506" data-end="12562">La persona de usuario propuesta para Mi Stock puede ser:</p>
<p dir="auto" data-start="12564" data-end="12594"><strong data-start="12564" data-end="12575">Nombre:</strong> Usuario del hogar.</p>
<p dir="auto" data-start="12596" data-end="12665"><strong data-start="12596" data-end="12609">Objetivo:</strong> mantener controlados los productos de consumo habitual.</p>
<p dir="auto" data-start="12667" data-end="12753"><strong data-start="12667" data-end="12680">Problema:</strong> no recordar las cantidades disponibles y cuándo realizar nuevas compras.</p>
<p dir="auto" data-start="12755" data-end="12831"><strong data-start="12755" data-end="12769">Necesidad:</strong> recibir información clara y alertas cuando el stock sea bajo.</p>
<p dir="auto" data-start="12833" data-end="12896">Este enfoque ayuda a mantener el diseño centrado en el usuario.</p>
<hr data-start="12898" data-end="12901">
<h1 dir="auto" data-start="12903" data-end="12926">13. Manejo de errores</h1>
<p dir="auto" data-start="12928" data-end="13021">Mi Stock debe considerar diferentes situaciones en las que el usuario pueda cometer un error.</p>
<p dir="auto" data-start="13023" data-end="13035">Por ejemplo:</p>
<ul data-start="13037" data-end="13250">
<li data-start="13037" data-end="13072">
Introducir una cantidad negativa.
</li>
<li data-start="13073" data-end="13112">
No introducir el nombre del producto.
</li>
<li data-start="13113" data-end="13147">
Introducir un precio incorrecto.
</li>
<li data-start="13148" data-end="13207">
Establecer un stock mínimo superior a la cantidad máxima.
</li>
<li data-start="13208" data-end="13250">
Intentar guardar información incompleta.
</li>
</ul>
<p dir="auto" data-start="13252" data-end="13351">La aplicación deberá proporcionar mensajes claros para ayudar al usuario a corregir la información.</p>
<p dir="auto" data-start="13353" data-end="13504">El manejo de errores es un elemento importante del diseño de interacción porque permite que el usuario comprenda qué ocurrió y cómo puede solucionarlo.</p>
<hr data-start="13506" data-end="13509">
<h1 dir="auto" data-start="13511" data-end="13535">14. Interactive Canvas</h1>
<p dir="auto" data-start="13537" data-end="13819">El Codelab de Google presenta Interactive Canvas como una forma de combinar una experiencia conversacional con elementos visuales y animaciones. El ejemplo utiliza una aplicación web, una acción conversacional y un webhook para procesar las interacciones (Google Developers, s. f.).</p>
<p dir="auto" data-start="13821" data-end="14005">Aunque esta tecnología no forma parte actualmente de la arquitectura propuesta para Mi Stock, el ejemplo permite comprender la importancia de combinar diferentes formas de interacción.</p>
<p dir="auto" data-start="14007" data-end="14110">En Mi Stock, la interacción principal será mediante la pantalla táctil y elementos visuales de Android.</p>
<p dir="auto" data-start="14112" data-end="14431"><strong data-start="14112" data-end="14121">Nota:</strong> el Codelab indica que las Conversational Actions utilizadas en ese material fueron descontinuadas el 13 de junio de 2023, por lo que lo considero principalmente como material de aprendizaje sobre diseño e interacción y no como una tecnología que vaya a utilizar directamente en la primera versión de Mi Stock.</p>
<hr data-start="14433" data-end="14436">
<h1 dir="auto" data-start="14438" data-end="14471">15. Herramientas para el diseño</h1>
<p dir="auto" data-start="14473" data-end="14587">Durante el desarrollo de Mi Stock se pueden utilizar diferentes herramientas para organizar y diseñar el proyecto.</p>
<p dir="auto" data-start="14589" data-end="14785">Mobivery menciona herramientas como Sketch, Trello, Zeplin, InVision, Proto.io y Marvel, que pueden utilizarse para diseño, organización, prototipos y comunicación entre los equipos (Abajo, 2018).</p>
<p dir="auto" data-start="14787" data-end="14820">En mi proyecto también utilizaré:</p>
<ul data-start="14822" data-end="15087">
<li data-start="14822" data-end="14872">
<strong data-start="14824" data-end="14843">Android Studio:</strong> desarrollo de la aplicación.
</li>
<li data-start="14873" data-end="14912">
<strong data-start="14875" data-end="14886">Kotlin:</strong> lenguaje de programación.
</li>
<li data-start="14913" data-end="14964">
<strong data-start="14915" data-end="14935">Jetpack Compose:</strong> construcción de la interfaz.
</li>
<li data-start="14965" data-end="15005">
<strong data-start="14967" data-end="14983">Room/SQLite:</strong> almacenamiento local.
</li>
<li data-start="15006" data-end="15087">
<strong data-start="15008" data-end="15025">Git y GitHub:</strong> control de versiones. <span class="contents" data-content-reference-start="14815" data-content-reference-end="14836"></span>
</li>
</ul>
<hr data-start="15089" data-end="15092">
<h1 dir="auto" data-start="15094" data-end="15123">16. Infraestructura digital</h1>
<p dir="auto" data-start="15125" data-end="15227">El funcionamiento de las aplicaciones móviles también depende de una infraestructura digital adecuada.</p>
<p dir="auto" data-start="15229" data-end="15459">Hu (2014) señala tres aspectos importantes para mejorar la infraestructura digital: fomentar la inversión, reducir los costos de construcción y operación de las redes y aumentar la colaboración y el intercambio de infraestructura.</p>
<p dir="auto" data-start="15461" data-end="15696">En Mi Stock, la primera versión estará orientada al almacenamiento local mediante Room sobre SQLite, por lo que las funciones principales del inventario podrán utilizarse sin conexión a Internet. <span class="contents" data-content-reference-start="15406" data-content-reference-end="15427"></span></p>
<p dir="auto" data-start="15698" data-end="15849">En versiones futuras podría incorporarse sincronización entre diferentes dispositivos, lo que requeriría considerar otros elementos de infraestructura.</p>
<hr data-start="15851" data-end="15854">
<h1 dir="auto" data-start="15856" data-end="15913">17. Aplicación de estos conceptos a mi proyecto Android</h1>
<p dir="auto" data-start="15915" data-end="16012">Los conceptos estudiados en este módulo se pueden aplicar directamente al desarrollo de Mi Stock.</p>
<p dir="auto" data-start="16014" data-end="16237">Primero debo identificar las necesidades del usuario y el problema que quiero resolver. En este caso, el problema es la dificultad para recordar qué productos quedan disponibles en el hogar y cuándo es necesario comprarlos.</p>
<p dir="auto" data-start="16239" data-end="16308">Después debo organizar las funciones y crear una navegación sencilla.</p>
<p dir="auto" data-start="16310" data-end="16573">El borrador ya contempla diferentes pantallas, como Inicio, Detalle del producto, Alertas, Historial, Estadísticas y Ajustes. También se han creado wireframes iniciales para la pantalla de inicio, añadir producto y alertas. <span class="contents" data-content-reference-start="16265" data-content-reference-end="16286"></span></p>
<p dir="auto" data-start="16575" data-end="16764">El siguiente paso será convertir estos diseños en una interfaz funcional utilizando Jetpack Compose y posteriormente realizar pruebas para comprobar que la aplicación sea fácil de utilizar.</p>
<hr data-start="16766" data-end="16769">
<h1 dir="auto" data-start="16771" data-end="16787">18. Conclusión</h1>
<p dir="auto" data-start="16789" data-end="16975">El diseño de una aplicación móvil es una parte fundamental del proceso de desarrollo porque permite establecer cómo se organizarán las funciones y cómo interactuará el usuario con ellas.</p>
<p dir="auto" data-start="16977" data-end="17195">En el caso de <strong data-start="16991" data-end="17003">Mi Stock</strong>, los conceptos estudiados permiten mejorar el proyecto desde diferentes aspectos: experiencia de usuario, interfaz, navegación, prototipos, manejo de errores y organización de la información.</p>
<p dir="auto" data-start="17197" data-end="17352">El borrador inicial ya establece las principales funcionalidades, pantallas y tecnologías que tendrá la aplicación. <span class="contents" data-content-reference-start="17026" data-content-reference-end="17047"></span></p>
<p dir="auto" data-start="17354" data-end="17593">Por lo tanto, el siguiente paso será continuar desarrollando la aplicación teniendo en cuenta no solamente que las funciones estén correctamente programadas, sino también que el usuario pueda comprenderlas y utilizarlas de manera sencilla.</p><!--EndFragment-->
</body>
</html>