# martinkluck.dev

Sitio personal estático en [Astro](https://astro.build/) para **Martin Gustavo Kluck**.

## Desarrollo local

```bash
npm install
npm run dev
```

## Validación y build

```bash
npm run check
npm run build
```

## Despliegue en Dokploy

- **Build Type:** Dockerfile
- **Domain:** `martinkluck.dev`
- **Container Port:** `80`
- **HTTPS:** Let's Encrypt
- **Healthcheck path:** `/health`
