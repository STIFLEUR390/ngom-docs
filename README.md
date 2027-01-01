<p align="center">
  <img src="public/logo.png" alt="Ngom Studio" width="96" />
</p>

# Ngom Studio — Documentation Officielle

Documentation officielle de **Ngom Studio** (`ngom-tauri`), propulsée par **Nuxt Docus** et déployée sur Vercel :

- **Documentation en ligne** : https://ngom-docs.vercel.app
- **Dépôt applicatif** : https://github.com/STIFLEUR390/ngom-tauri
- **Releases Desktop (v0.3.1)** : https://github.com/STIFLEUR390/ngom-tauri/releases/tag/v0.3.1

## Contenu de la documentation

- **Démarrage** : introduction & architecture (Tauri 2, Rust Axum + TinyASR, Python FastAPI, Nuxt 4), installation desktop/dev, configuration des fournisseurs IA (OpenRouter, FreeLLMAPI, Supertonic 3, Kokoro ONNX, NeuTTS).
- **Doublage Vidéo IA & Auto-Clip 9:16** : séparation MDX-Net (`Kim_Vocal_2.onnx`) + mode rapide, benchmarks CPU détaillés, et vidéos complètes de démonstration (**Supertonic 3** `54,1 s` FR → EN et **NeuTTS** `1 min 38 s` EN → FR).
- **Story Creator 9:16** : assistant de création, studio de production, lexique phonétique `[[mot|phonétique]]`, audit QA sur 14 points, temps d'exécution détaillés et vidéos complètes générées à partir du conte *Bendem* (**Kokoro ONNX** `54,1 s`, **NeuTTS** `65,6 s` et **Supertonic 3** `70,9 s`).
- **Modèles hors-ligne** : structure et importation du pack `ngom-models`.

## Développement local

```bash
npm install
npm run dev
```

Build de production :

```bash
npm run build
```