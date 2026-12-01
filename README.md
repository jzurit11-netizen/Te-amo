# Nuestra Eternidad ❤️

Página de aniversario personalizada para María Rosa. Proyecto React + Vite.

## 1. Requisitos
- Node.js 18 o superior
- Git y una cuenta de GitHub

## 2. Ejecutar en tu computadora
Abre una terminal dentro de esta carpeta y ejecuta:

```bash
npm install
npm run dev
```

Abre la dirección local que Vite muestra en la terminal (normalmente http://localhost:5173).

Para comprobar la versión final:
```bash
npm run build
npm run preview
```

## 3. Añadir tus archivos personales
Copia tus archivos dentro de `public/media/` con estos nombres:

- `foto-01.jpg` a `foto-08.jpg` — fotografías de ustedes.
- `instrumental.mp3` — música instrumental que tengas permiso de usar.

Puedes añadir más fotos editando el arreglo `photos` en `src/App.jsx`.
Puedes editar el nombre, fecha y archivos en el objeto `CONFIG` al inicio de `src/App.jsx`.

Si un archivo multimedia no existe, el navegador no podrá reproducirlo. Reemplaza los archivos de ejemplo antes de compartir el enlace.

## 4. Subir a GitHub
1. Crea un repositorio nuevo en GitHub, por ejemplo `nuestra-eternidad`.
2. En la terminal, dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Crear Nuestra Eternidad"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/nuestra-eternidad.git
git push -u origin main
```

Sustituye `TU-USUARIO` por tu usuario real de GitHub.

## 5. Publicar gratis con Vercel (recomendado)
1. Entra a https://vercel.com e inicia sesión con GitHub.
2. Selecciona **Add New → Project**.
3. Importa el repositorio `nuestra-eternidad`.
4. Vercel detectará Vite automáticamente.
5. Pulsa **Deploy**.
6. Comparte el enlace que Vercel genere.

También puedes usar GitHub Pages, pero Vercel suele ser más sencillo para este proyecto.

## 6. Personalización
- Fecha del aniversario: `CONFIG.anniversary` en formato `AAAA-MM-DD`.
- Nombre y apodo: `CONFIG.herName` y `CONFIG.nickname`.
- Firma: `CONFIG.signature`.
- Audio, vídeo y música: rutas en `CONFIG`.
- Carta: variable `letter` en `src/App.jsx`.

## Nota de privacidad
El repositorio de GitHub puede ser público. No subas fotografías o vídeos privados si no quieres que otras personas puedan acceder a ellos. Para recuerdos personales, considera un repositorio privado o almacenamiento con acceso restringido.

## Lista de comprobación antes de compartir
1. Copia tus archivos a `public/media/` (ver `public/media/LEEME.txt`).
2. Revisa `CONFIG` en `src/App.jsx`: nombre, apodo, fecha y pies de foto.
3. Ejecuta `npm run build` para confirmar que todo compila.
4. Sube el proyecto a un repositorio **privado** si incluye fotos o audio personales.
