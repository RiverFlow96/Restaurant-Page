# Koniec · El Fin

Sitio de demostración de un restaurante. La portada presenta la propuesta del local y permite explorar su menú desde el navegador.

[Ver el sitio](https://restaurant-page-11v.pages.dev/)

## Código

- [`frontend/`](frontend/): React, TypeScript, Vite y Tailwind CSS.
- [`backend/`](backend/): Django y Django REST Framework. Las dependencias están en [`backend/requirements.txt`](backend/requirements.txt).

## Ejecutar la interfaz en local

```bash
cd frontend
npm install
npm run dev
```

Este comando arranca la interfaz. Las funciones que consultan la API requieren configurar el backend por separado. Usa `npm run build` para compilar la interfaz.
