# Helgoland — GitHub + Vercel

Web original de Helgoland, conservada sin cambios visuales ni de contenido. HTML y CSS estáticos, con ilustración SVG integrada. Sin dependencias, instalación, compilación ni claves API.

## Publicar

1. Descomprimí el ZIP.
2. Creá un repositorio en GitHub, por ejemplo `helgoland`. Puede ser privado o público, sujeto a las condiciones de tu plan de Vercel.
3. Subí **el contenido** de esta carpeta a la raíz del repositorio: `public/`, `vercel.json`, `README.md` y `.gitignore`. No subas el ZIP. Debe quedar `vercel.json` en la raíz y `public/index.html` dentro de `public`.
4. En https://vercel.com/new conectá GitHub e importá el repositorio.
5. Usá estas opciones (la configuración ya está en `vercel.json`):

| Opción | Valor |
| --- | --- |
| Framework Preset | Other |
| Root Directory | Raíz del repositorio (`./`) |
| Build Command | Vacío; sin compilación |
| Output Directory | public |
| Install Command | Vacío; sin instalación |
| Environment Variables | Ninguna |

6. Seleccioná **Deploy**. Primero probá la dirección `.vercel.app` que te entregue Vercel.
7. Agregá `helgoland.si` en **Settings → Domains**. Agregá también `www.helgoland.si` si querés usarlo y redirigirlo al dominio principal.
8. En el proveedor DNS, copiá exactamente los registros que Vercel muestre para tu proyecto. Reemplazá únicamente registros web que entren en conflicto; conservá MX y TXT de correo o verificación.

Si antes usabas GitHub Pages, la publicación ahora la hace Vercel. Los archivos `CNAME` y `.nojekyll` de Pages ya no son necesarios y se retiraron de este paquete. No actives GitHub Pages para este despliegue.

## Ver y editar

Abrí `public/index.html` directamente en tu navegador. Todo el texto, CSS e ilustración está en ese archivo. Al hacer push a la rama de producción conectada, Vercel vuelve a publicar automáticamente.

En pantallas de escritorio habituales la composición ocupa una pantalla. En móviles o con zoom permite desplazamiento para mantener el contenido legible.

`robots.txt` y `sitemap.xml` usan `https://helgoland.si/`, igual que la URL canónica del HTML. Actualizalos si cambiás el dominio.

Este paquete contiene la web institucional. No contiene un backend de IA ni una aplicación de investigación funcional. El proyecto todavía debe importarse y desplegarse desde tu cuenta.

## Documentación oficial

- https://vercel.com/docs/git
- https://vercel.com/docs/builds/configure-a-build
- https://vercel.com/docs/domains/working-with-domains/add-a-domain
