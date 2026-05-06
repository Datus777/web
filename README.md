# AntesDeReparar

Landing page en React + Vite para vender consultas, diagnósticos de averías y presupuestos online para electrodomésticos, aire acondicionado y calderas.

## Cómo instalar

```bash
npm install
```

## Cómo ejecutar

```bash
npm run dev
```

## Cómo compilar

```bash
npm run build
```

## Cómo desplegar en Cloudflare Pages

En Cloudflare Pages usa esta configuración:

- Build command: `npm run build`
- Output directory: `dist`

## Dónde cambiar los enlaces de Stripe

Los enlaces de Stripe Payment Links están en el array `stripePlans` dentro de `src/App.jsx`.

Sustituye estos placeholders:

- `https://buy.stripe.com/EXPRESS_LINK`
- `https://buy.stripe.com/DUAL_LINK`
- `https://buy.stripe.com/HOGAR_LINK`

## Dónde cambiar el webhook n8n

El webhook de n8n está en la constante `N8N_WEBHOOK_URL` dentro de `src/App.jsx`.

```js
const N8N_WEBHOOK_URL = 'https://TU-N8N.com/webhook/diagnostico';
```
