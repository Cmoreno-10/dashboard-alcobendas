# Publicación del Observatorio de Alcobendas en Render

El dashboard funciona como sitio estático y contiene las gráficas, filtros y datos en `index.html`. No requiere servidor, dependencias ni procesos de Python.

## Pasos

1. Extraiga `Despliegue_Render_Alcobendas.zip` en su computador.
2. Inicie sesión en [GitHub](https://github.com/) y cree un repositorio público, por ejemplo `dashboard-alcobendas`.
3. Suba a la **raíz** del repositorio `index.html` y `render.yaml` (README opcional). No cargue el ZIP sin extraer.
4. Inicie sesión en [Render](https://dashboard.render.com/) y conecte su cuenta de GitHub.
5. Entre en **New > Blueprint** y seleccione el repositorio. Render leerá `render.yaml`, detectará un sitio estático y mostrará la configuración. Revise los ajustes y despliegue.
6. Si prefiere el método manual, use **New > Static Site** y estos ajustes:
   - Repositorio: el creado en el paso 2
   - Branch: `main` (o la rama donde subió los archivos)
   - Build Command: `mkdir -p dist && cp index.html dist/index.html`
   - Publish Directory: `dist`
   - Root Directory: vacío / raíz del repositorio
7. Espere a que el despliegue muestre `Live` y abra la URL asignada con dominio `onrender.com`. Compruebe las 8 secciones, filtros, matriz de confusión y descarga CSV desde una ventana privada.

## Consideraciones

- El dashboard incluye el dataset. Al publicar el sitio, los datos incorporados también serán públicos. Verifique que su uso y licencia lo permitan.
- Las métricas son resultados de pruebas históricas; las gráficas y los controles no reentrenan los modelos.
- Los sitios estáticos pueden alojarse gratis en Render dentro de los límites de uso del plan. No confundir con un Web Service, que introduce dependencias y condiciones de inactividad.
- En futuras actualizaciones, sustituya `index.html` en GitHub; Render podrá redeplegar el sitio automáticamente.
- Si Render muestra que el nombre está ocupado, cambie el campo `name` en `render.yaml` o el nombre del servicio en el panel.
