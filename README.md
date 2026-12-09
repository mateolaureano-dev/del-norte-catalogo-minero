# Del Norte Construcciones · Catálogo de equipamiento minero

Sitio web y catálogo de equipos e insumos para geología y minería de una empresa de Belén (Catamarca), con pedido por WhatsApp y un **panel de administración** separado para gestionar productos.
Lo desarrollé de punta a punta como freelance, desde la propuesta comercial hasta la puesta en producción.

**Sitio en producción:** [delnorteconstrucciones.com](https://delnorteconstrucciones.com)

![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)

<p>
  <img src="img/escritorio.png" alt="Sitio de Del Norte Construcciones en escritorio" width="68%">
  <img src="img/movil.png" alt="Sitio en el celular" width="28%">
</p>

> 🔒 El código es privado porque pertenece al cliente. Acá documento el proyecto y puedo mostrar el código en una entrevista.

## El problema

La empresa necesitaba mostrar su catálogo a compañías mineras y clientes de la zona, recibir pedidos de cotización de forma ordenada y poder actualizar productos y fotos por su cuenta, sin depender de un programador para cada cambio.

## Mi rol

- Propuesta comercial, relevamiento con el cliente y especificación del MVP.
- Diseño del sistema visual y desarrollo del sitio y del panel.
- Carga del catálogo, SEO, dominio y despliegue.
- Informes al cliente y mejoras según sus pedidos, incluido un cambio de marca durante el proyecto.

## Qué hace

**Sitio público**
- Inicio con servicios, categorías, marcas y formulario de contacto.
- **Catálogo de 83 productos en 15 categorías** con filtros por categoría y por tipo de mina (cielo abierto o subterránea).
- Página por producto con especificaciones técnicas y variantes.
- Carrito de cotización que arma el pedido y lo envía por WhatsApp.
- Páginas legales (términos, privacidad, cookies).
- Catálogo en PDF tipo revista, generado automáticamente desde los datos.

**Panel de administración** (sitio aparte, no incluido en el sitio público)
- Alta, baja y modificación de productos y categorías, con edición rápida.
- Carga de fotos redimensionadas en el navegador y elección de portada.
- Cierre de sesión por inactividad.

## Stack

- **Frontend:** Astro (estático), TypeScript, Tailwind CSS v4, AOS.
- **Backend:** Firebase (Firestore, Storage, Authentication con Identity Platform y 2FA, Hosting con 2 sitios).
- **Formularios:** Web3Forms con hCaptcha.
- **Imágenes:** optimización con sharp en cada build.

## SEO

- Etiquetas meta, Open Graph y Twitter.
- Datos estructurados JSON-LD: LocalBusiness, Product, BreadcrumbList e ItemList.
- Sitemap y robots.txt.
- Redirección del dominio de Firebase al dominio propio.

## Seguridad

- **Escritura solo para administradores** con claim propio **y segundo factor (TOTP)** verificado en las reglas.
- **Validación de esquema en las reglas de Firestore:**
  - Campos permitidos, tipos y largos.
  - Fotos solo del bucket propio.
  - Sello de auditoría con quién y cuándo en cada cambio.
- **Storage:** no se puede listar el bucket; solo se aceptan JPG, PNG y WebP de hasta 8 MB.
- **Encabezados de seguridad** por sitio (CSP, HSTS, X-Frame-Options, COOP). El panel no se indexa ni se cachea.
- **Claves de API separadas** para el sitio y el panel, restringidas por dominio.
- **Recuperación:** backups diarios, recuperación a un punto en el tiempo y versionado de archivos.
- **Políticas documentadas** (accesos, backups, incidentes, riesgos), alineadas a ISO 27002 y a la Ley 25.326 de protección de datos personales.

## Calidad

- Tests de las reglas de seguridad sobre el emulador de Firebase.
- Emuladores con datos de prueba.
- Dependabot para mantener las dependencias al día.

## Desarrollo asistido por IA

Desarrollado con **Claude Code**: planes de trabajo por etapa, un subagente y una skill de auditoría SEO y un archivo de estado del proyecto que registra cada pedido del cliente y su resolución. Todo cambio pasa por mi revisión y por los tests antes de publicarse.

---

**Mateo Laureano Hernández** · Desarrollador Full Stack · [GitHub](https://github.com/mateolaureano-dev) · [tomcomsoftware.com](https://tomcomsoftware.com)
