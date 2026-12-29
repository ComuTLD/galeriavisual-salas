# Galería Visual — Estudio de Salas WebP

Aplicación web para crear conjuntos de salas, optimizar imágenes automáticamente a **WebP** antes de subirlas a **Firebase Storage** y generar links de visualización (`?sala=<id>`) almacenados en **Cloud Firestore**.

## Despliegue en Vercel (vía GitHub)

1. Importa este repositorio en [Vercel](https://vercel.com/new).
2. Framework Preset: **Other** (sitio estático, sin comando de compilación necesario).
3. Haz clic en **Deploy**.

## Configuración requerida en Firebase (`galeriavisual`)

El frontend se aloja en Vercel, mientras que los datos e imágenes viven en tu proyecto **Firebase (`galeriavisual`)**:

1. En la Consola de Firebase de `galeriavisual`, habilita **Firestore Database** y **Firebase Storage**.
2. Aplica las reglas de [firestore.rules](./firestore.rules) y [storage.rules](./storage.rules) desde la pestaña **Rules** en la Consola de Firebase (o con `firebase deploy --only firestore:rules,storage --project galeriavisual`).
3. *(Opcional)* Si usas el efecto **Onda Líquida (Canvas)** con imágenes de Storage, habilita CORS en el bucket `galeriavisual.firebasestorage.app`.

## Uso de links de visualización

- Cada sala genera un enlace con el formato `https://tu-app.vercel.app/?sala=<id-de-sala>`.
- Al abrir ese enlace, la aplicación inicia directamente en **Modo Visualización**.
