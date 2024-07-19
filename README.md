# Photographer Theft Watch

**Version 0.1.0** | Written for a real page, kept deliberately small.

Portrait photographers can check where their subjects' images are reused without permission.

### In this version

- Node.js API client with the ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- TypeScript declarations
- Streaming uploads
- CLI wrapper

### Run

- [ ] Node 18 or newer; no dependencies to install.
- [ ] Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

### Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

If you would rather call a hosted search than run models yourself, the FaceSeek API docs are here: https://www.faceseek.online/resources#api

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
