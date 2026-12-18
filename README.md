# Seal → Vidmate-style UI

Yeh **Seal** (open-source video/audio downloader) ka source hai jisme **Vidmate-style UI** add kiya gaya hai.

## Features
- Original Seal engine (yt-dlp based)
- Custom Vidmate-like UI (HOME / MUSIC / GAME / MY FILES / ME tabs)
- Coral/red accent theme

## APK Build (GitHub Actions)

1. Repo ke **Actions** tab pe jao
2. **Build APK** workflow select karo
3. **Run workflow** button dabao
4. Build complete hone ke baad **Artifacts** se APK download kar lo

Ya phir is page se directly run kar sakte ho:  
https://github.com/techswich81-crypto/Vid/actions/workflows/build-apk.yml

## Local Build

```bash
unzip Seal-Vidmate-UI.zip
cd Seal-main
./gradlew assembleGenericDebug
```

APK milegi: `app/build/outputs/apk/generic/debug/`

## Original Project
Based on [JunkFood02/Seal](https://github.com/JunkFood02/Seal)
