<p align="center">
  <img src="public/logo.png" alt="Ngom Studio" width="96" />
</p>

# Ngom Studio — Documentation Officielle

Documentation officielle de **Ngom Studio** (`ngom-tauri`), propulsée par **Nuxt Docus** et déployée sur Vercel :

- **Documentation en ligne** : https://ngom-docs.vercel.app
- **Dépôt applicatif** : https://github.com/STIFLEUR390/ngom-tauri
- **Releases Desktop (v0.2.8)** : https://github.com/STIFLEUR390/ngom-tauri/releases/tag/v0.2.8

## Contenu de la documentation

- **Démarrage** : introduction & architecture (Tauri 2, Rust Axum, Python FastAPI, Nuxt 4), installation desktop/dev, configuration des fournisseurs IA (OpenRouter, FreeLLMAPI, Kokoro ONNX, NeuTTS).
- **Doublage Vidéo IA & Auto-Clip 9:16** : pipeline complet, benchmarks CPU détaillés par tâche, et vidéo complète de démonstration (`1 min 38 s`) traduite en français avec clonage vocal **NeuTTS**.
- **Story Creator 9:16** : assistant de création, studio de production, lexique phonétique `[[mot|phonétique]]`, audit QA sur 14 points, temps d'exécution détaillés et vidéos complètes générées à partir du conte *Bendem* (`54,1 s` avec Kokoro ONNX et `65,6 s` avec voix clonée YouTube NeuTTS).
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