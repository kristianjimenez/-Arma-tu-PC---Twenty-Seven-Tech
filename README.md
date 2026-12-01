# Arma tu PC · Twenty Seven Tech

Sitio web para que los clientes de **Twenty Seven Tech** (tienda de computación en Caracas, Venezuela) armen su computadora pieza por pieza, con la compatibilidad verificada en tiempo real, y envíen el pedido a la tienda por WhatsApp.

Proyecto de grado.

## Qué problema resuelve

Quien va a comprar una PC por partes suele no saber si el procesador encaja con la placa, si la memoria es la correcta o si la fuente alcanza para la tarjeta gráfica. Hoy eso se resuelve cotizando por mensajes, uno por uno. Este sitio lo hace en pantalla: el cliente elige, la página le avisa **antes de agregar** si algo no encaja, y al final le arma el mensaje del pedido listo para enviar.

## Funciones

- **Configurador por pasos** (procesador → placa → memoria → gráfica → disco → fuente → case). Las piezas que no encajan con lo ya elegido se muestran bloqueadas, con el motivo.
- **Gráfica opcional:** si el procesador trae gráficos integrados (Ryzen 5 8600G, Ryzen 7 9800X3D, Core i5-14400), el paso de tarjeta gráfica pasa a ser opcional y el equipo se puede finalizar sin ella. Los procesadores con sufijo F (sin video) siguen exigiéndola.
- **Tasa BCV:** se muestra la tasa oficial en el encabezado (consultada a DolarAPI y guardada por si no hay internet) y el total del equipo se convierte a bolívares.
- **Equipos listos** de la tienda (Económico, 1080p, 1440p y 4K), todos verificados como compatibles, que el cliente carga y personaliza.
- **Finalizar pedido:** el cliente deja nombre y teléfono, elige **pagar por WhatsApp** o **pagar en el local**, y se abre WhatsApp con el pedido redactado y un código único (`T27-AAMMDD-XXXX`).
- **Rendimiento estimado:** nivel del equipo y qué juegos corre.
- **Presupuesto descargable** (imagen y PDF) y botón de compartir.
- **Cuenta opcional** (registro e ingreso) para guardar builds en "Mis builds". No hace falta cuenta para armar ni pedir.
- **Autoguardado:** si se recarga la página, el equipo no se pierde.
- **Demo guiada:** arma un equipo completo paso a paso, pensada para presentaciones.
- Diseño responsive (celular y escritorio) con la identidad de la marca.

## Reglas de compatibilidad

| Regla | Qué se valida |
|---|---|
| Procesador y placa | Mismo socket (AM4, AM5 o LGA1700) |
| Memoria y placa | Mismo tipo (DDR4 o DDR5) |
| Gráfica y fuente | Los vatios de la fuente alcanzan para el mínimo recomendado de la gráfica |
| Placa y case | El case acepta el formato de la placa (mATX o ATX) |

No valida altura del cooler ni largo de la tarjeta gráfica.

## Tecnologías

React 18 · TypeScript · Vite 6 · Tailwind CSS 4 · componentes shadcn/ui (Radix) · Lucide · Sonner · html-to-image y jsPDF · Vercel Serverless Functions · PostgreSQL (Neon).

## Cómo ejecutarlo

Requisitos: [Node.js](https://nodejs.org/) 20 o superior.

```bash
npm install
npm run dev        # servidor local en http://localhost:5173 (proxy /api a Vercel)
npm run typecheck  # verificación de tipos con TypeScript
npm run build      # versión de producción en /dist
npm run preview    # probar la versión de producción
```

## Estructura

```
api/
└── [...route].ts            API serverless de Vercel (catálogo, BCV, auth, builds, pedidos, admin)
db/
├── schema.sql               Esquema PostgreSQL (Neon)
└── seed.sql                 Catálogo y equipos iniciales
src/app/
├── App.tsx                  Página principal y flujo del configurador
├── components/
│   ├── SiteChrome.tsx       Barra superior y menú
│   ├── Landing.tsx          Portada, equipos listos, cómo comprar, la tienda
│   ├── ComponentCard.tsx    Tarjeta de cada pieza
│   ├── BuildSummary.tsx     Resumen del equipo, totales y botones
│   ├── CheckoutDialog.tsx   Finalizar pedido (WhatsApp o local)
│   ├── LoginPage.tsx        Registro e ingreso
│   ├── AdminPanel.tsx       Dashboard, pedidos pendientes e inventario
│   ├── PartFormDialog.tsx   Alta y edición de piezas del inventario
│   └── ui/                  Componentes base (shadcn/ui)
├── data/
│   ├── store-info.ts        WhatsApp, Instagram, dirección, IVA
│   ├── pc-components.ts     Catálogo base y respaldo
│   └── presets.ts           Equipos listos base
├── utils/
│   ├── compatibility.ts     Reglas de compatibilidad
│   └── build-performance.ts Nivel de rendimiento y juegos
└── lib/
    ├── api.ts               Cliente HTTP (/api/*) con token Bearer
    ├── auth.ts              Registro, ingreso y verificación de sesión
    ├── bcv.ts               Consulta y caché de tasa BCV
    ├── builds.ts            Builds guardados en servidor y borrador local
    ├── catalog-admin.ts     Carga del catálogo y operaciones CRUD admin
    ├── images.ts            Carga de imágenes en PostgreSQL
    └── orders.ts            Creación de pedido y mensaje de WhatsApp
public/img/components/       Imágenes de los productos
scripts/                     Generador de ilustraciones
```

## Personalizar para la tienda

| Qué cambiar | Dónde |
|---|---|
| WhatsApp, Instagram, dirección, RIF, tasa de IVA | `src/app/data/store-info.ts` |
| Productos, precios y stock | `src/app/data/pc-components.ts` |
| Equipos listos | `src/app/data/presets.ts` (usa los `id` del catálogo) |
| Colores de la marca | variables `--t27-*` en `src/styles/globals.css` |

### Imágenes de productos

Cada pieza busca su imagen en `public/img/components/` en este orden:

1. `<id>.webp`: **foto real** del producto (tiene prioridad).
2. `<id>.svg`: ilustración incluida en el proyecto.
3. Un icono, si no existe ninguna.

Para usar fotos reales, guarda cada una con el `id` de la pieza (por ejemplo `gpu-3.webp`), de unos 400×300 px y menos de 40 KB. Si cambias el catálogo y quieres regenerar las ilustraciones:

```bash
npx tsc --outDir .tmp --module commonjs --target es2020 --skipLibCheck src/app/data/pc-components.ts
node scripts/export-catalog.cjs > catalog.json
python3 scripts/generate-product-images.py catalog.json
```

## Publicarlo en internet

El repositorio incluye un flujo de GitHub Actions que publica el sitio en GitHub Pages cada vez que se sube a la rama `main`. Los pasos están en [`docs/PUBLICAR_EN_GITHUB.md`](docs/PUBLICAR_EN_GITHUB.md).

## Limitaciones conocidas

- **Pago y envío fuera del sitio.** El pedido queda registrado en la base de datos, pero el pago y la entrega se coordinan por WhatsApp o en el local. No hay pasarela de pago ni notificaciones por correo.
- **Los precios y el stock son referenciales** y deben confirmarse con la tienda.
- El catálogo inicial es pequeño (37 piezas, 3 plataformas) y es gestionable desde el panel de administración.

## Trabajo futuro

- Pasarela de pago en línea y notificaciones automáticas por correo o WhatsApp API.
- Más reglas de compatibilidad (altura de cooler, largo de gráfica, consumo real).
- Fotos reales de todos los productos y más marcas.

## Créditos

Logo y datos de contacto © Twenty Seven Tech. Ver [`ATTRIBUTIONS.md`](ATTRIBUTIONS.md) para las demás atribuciones.

## Base de datos PostgreSQL (Neon) y API

**Todo se guarda en PostgreSQL**: usuarios, sesiones, catálogo (precios, existencias, disponibilidad), imágenes de productos, equipos preconfigurados, pedidos, builds guardados, eventos y la tasa BCV. El navegador solo conserva el *borrador* del equipo que estás armando.

```
Navegador (React)  →  /api/*  (funciones serverless de Vercel, api/[...route].ts)  →  PostgreSQL (Neon)
```

| Tabla | Contenido |
|---|---|
| `usuario`, `sesion` | cuentas (clave con **scrypt** + sal) y sesiones (solo se guarda el **hash** del token) |
| `componente`, `imagen` | catálogo con atributos de compatibilidad; fotos como `bytea` |
| `equipo_preconfigurado`, `equipo_pieza` | los 4 equipos listos |
| `pedido`, `pedido_item` | pedidos con precios congelados, estado y control de stock |
| `build_guardado`, `evento`, `tasa_cambio` | "Mis builds", actividad y tasa BCV |

Lo que valida el **servidor** (no se puede saltar desde el navegador): precios y total (se calculan con la base de datos), existencias, piezas desactivadas, compatibilidad (socket, RAM, fuente, formato) y el rol de administrador. Al marcar un pedido como **vendida**, las existencias se descuentan **una sola vez**, en una única sentencia SQL atómica.

### Puesta en marcha (una sola vez)
1. Crea un proyecto en [neon.tech](https://neon.tech) y ejecuta `db/schema.sql` y luego `db/seed.sql` (SQL Editor).
2. Crea el usuario administrador (usuario `admin`, rol `admin`) con una clave guardada con scrypt: `node -e "const c=require('crypto');const s=c.randomBytes(16).toString('hex');console.log('scrypt$'+s+'$'+c.scryptSync(process.argv[1],s,64).toString('hex'))" TU_CLAVE` y pega el resultado en `usuario.clave_hash`.
3. En Vercel → *Settings → Environment Variables* crea **`DATABASE_URL`** con la cadena de conexión de Neon (*Connection string*) y vuelve a desplegar (*Redeploy*).
4. `npm install` (instala `@neondatabase/serverless`) y súbelo a GitHub: Vercel despliega solo.

> La cadena de conexión es una **contraseña**: va en las variables de entorno de Vercel, nunca en el código ni en GitHub (`.env` está en `.gitignore`).
> Para la defensa el administrador es `admin` / `admin`; **en producción cámbiala** (paso 2).

Para probar en tu computadora con la API incluida: `npx vercel dev` (con un `.env` basado en `.env.example`). `npm run dev` levanta la interfaz y reenvía `/api` a la página ya desplegada (ver `vite.config.ts`), así que el login, los builds y los pedidos también funcionan en local siempre que la página de Vercel ya tenga la API y `DATABASE_URL`.

## Panel de administración

Entra con el usuario `admin`. El servidor comprueba el rol en **cada** petición del panel.
- **Dashboard:** piezas disponibles/desactivadas/agotadas, valor del inventario, clientes, builds guardados, pedidos y las piezas más guardadas (consultas SQL).
- **Pendientes:** todos los pedidos de todos los clientes y dispositivos; estados *pendiente → atendida → vendida / cancelada*. «Vendida» descuenta existencias.
- **Inventario:** editar precio, existencias, disponibilidad y subir la foto de cada pieza (se guarda en PostgreSQL). Los cambios los ve cualquier cliente al instante.


## Inventario (CRUD) en el panel de administración

En **Admin → Inventario** el administrador puede:

- **Agregar** una pieza nueva (botón "Nueva pieza"): categoría, marca, modelo, precio, existencias, especificaciones y los datos de compatibilidad que correspondan a la categoría (socket, tipo de RAM, formato de placa, vatios de la fuente, formatos que acepta el case, etc.).
- **Editar** cualquier dato de una pieza, incluida su compatibilidad (ícono de lápiz).
- **Descontinuar** una pieza con el interruptor "Disponible": deja de mostrarse a los clientes, pero conserva su historial.
- **Eliminar** una pieza (ícono de papelera). El servidor solo lo permite si la pieza nunca se usó en pedidos, equipos preconfigurados ni builds guardados; si ya se usó, hay que descontinuarla.

Rutas de la API (solo administrador): `POST /api/componentes`, `PUT /api/componentes?id=...`, `DELETE /api/componentes?id=...`. El servidor valida todo (categoría, precio, existencias, compatibilidad), por lo que las reglas de compatibilidad del configurador funcionan también con las piezas nuevas.
