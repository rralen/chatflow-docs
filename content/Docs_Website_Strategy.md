# 🌐 Documentación Dinámica: Obsidian como CMS

El objetivo es que no tengas que tocar código cada vez que quieras actualizar la documentación o publicar una novedad. Usaremos Obsidian para escribir y un generador de sitios estáticos para publicar.

---

## 🛠️ Herramientas Recomendadas

Existen varias opciones, pero para un proyecto como **ChatFlow**, la mejor combinación es:

1.  **Quartz (v4)**: Es una herramienta de código abierto diseñada específicamente para convertir bóvedas de Obsidian en sitios web rápidos, con buscador, gráficos de enlaces y soporte para "Callouts".
2.  **GitHub**: Para alojar el código y los archivos Markdown.
3.  **Vercel o Netlify**: Para publicar la web de forma gratuita y con HTTPS automático.

---

## 🔄 El Flujo de Trabajo (Workflow)

```mermaid
graph LR
    Obsidian[Escribes en Obsidian] -- "Git Push" --> GitHub[Repositorio GitHub]
    GitHub -- "Auto Build" --> Vercel[Página Web Pública]
```

1.  **Escribes**: Creas una nota en tu carpeta de Obsidian (ej: `Novedades/Abril-2026.md`).
2.  **Sincronizas**: Guardas los cambios (usando el plugin "Obsidian Git" o por terminal).
3.  **Publicación Automática**: Vercel detecta el cambio en GitHub, reconstruye el sitio en 30 segundos y la web se actualiza sola.

---

## 📂 Estructura de la Web de Documentación

Para que la web sea profesional, organiza tu carpeta de Obsidian de esta forma:

*   `/Documentacion`: Manuales de uso, guías del Phone Bridge, IVR, etc.
*   `/API`: Referencia técnica para programadores.
*   `/Blog_o_Novedades`: Aquí es donde publicas las actualizaciones. Cada nota es un post.
*   `/Tutoriales`: Guías paso a paso con capturas de pantalla.

---

## 🚀 Implementación Técnica Paso a Paso

### 1. Configurar Quartz
*   Clona el repositorio de **Quartz** en tu computadora.
*   En la configuración, apunta la carpeta de contenido a tu carpeta `obsidian_docs`.

### 2. Gestión de "Novedades" (Changelog)
Para que la web muestre las últimas noticias de forma atractiva:
*   Usa el sistema de **Tags** de Obsidian. Etiqueta tus notas como `#novedad` o `#update`.
*   Quartz puede generar automáticamente una lista de las últimas notas creadas basándose en la fecha del archivo o en los metadatos (frontmatter).

### 3. Notas Públicas vs. Privadas
Es probable que tengas notas en Obsidian que NO quieras que vea el público.
*   **Filtro por Propiedad**: Configura Quartz para que solo publique las notas que tengan en la parte superior:
    ```markdown
    ---
    publish: true
    ---
    ```
*   Si una nota no tiene `publish: true`, Quartz la ignorará por completo.

---

## 🌐 Guía de Hospedaje Paso a Paso (Vercel + GitHub)

Para que tu documentación sea pública y se actualice sola, sigue estos pasos:

### 1. Crear el Repositorio en GitHub
1.  Ve a [GitHub](https://github.com) y crea un nuevo repositorio (ej: `chatflow-docs`).
2.  En tu computadora, dentro de la carpeta de Quartz, sube los archivos:
    ```bash
    git init
    git add .
    git commit -m "Primer despliegue de documentación"
    git branch -M v4
    git remote add origin https://github.com/tu-usuario/chatflow-docs.git
    git push -u origin v4
    ```

### 2. Desplegar en Vercel (Gratis)
1.  Entra en [Vercel](https://vercel.com) e inicia sesión con tu cuenta de GitHub.
2.  Haz clic en **"Add New"** > **"Project"**.
3.  Importa tu repositorio `chatflow-docs`.
4.  En **Build & Development Settings**, asegúrate de que el comando de construcción sea `npx quartz build` y el directorio de salida sea `public`.
5.  Haz clic en **"Deploy"**. En menos de 1 minuto tendrás tu URL activa.

### 3. Automatización de Actualizaciones
Cada vez que edites una nota en Obsidian, usa el plugin **"Obsidian Git"** para hacer un *Push*. Vercel detectará el cambio automáticamente y reconstruirá la web en segundos.

---

## 🎨 Ventajas de este Sistema

1.  **Velocidad de Escritura**: Usas el editor que ya conoces y amas (Obsidian).
2.  **Buscador Potente**: Quartz incluye un buscador que indexa todo el texto de tus notas de forma instantánea.
3.  **Gráfico de Enlaces**: Los usuarios pueden ver visualmente cómo se conectan las funciones de ChatFlow.
4.  **SEO Amigable**: Al ser archivos Markdown convertidos a HTML estático, Google los indexará perfectamente.

---

## 🏁 Conclusión: Tu "Digital Garden" Empresarial

Este enfoque convierte tu documentación en un **"Jardín Digital"** que crece con el producto. No es un PDF estático, sino una web viva que cualquier cliente puede consultar para resolver sus dudas, reduciendo así tus tickets de soporte.

> [!TIP]
> **Siguiente Paso**: Instala **Quartz** localmente y haz una prueba con 3 o 4 archivos de esta carpeta `obsidian_docs`. Te sorprenderá lo profesional que queda el resultado final con cero esfuerzo de diseño.
