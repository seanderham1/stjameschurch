# St James Church Weybridge

New website build for St James’ Church Weybridge.

## Local development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Firebase Hosting

1. Re-authenticate Firebase CLI (if needed):
   ```bash
   firebase login --reauth
   ```
2. Create the Firebase project (once):
   ```bash
   firebase projects:create stjameschurch
   ```
3. Deploy:
   ```bash
   npm run deploy
   ```
