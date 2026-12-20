# Word Cross · Premium Edition

A mobile-first, offline-capable word puzzle PWA for GitHub Pages.

## Included
- 560 generated levels with four selectable difficulty modes (hint prices scale from 10 to 25 coins).
- Offline dictionary pack with 6,500+ entries for bonus-word validation.
- Daily coin rewards and streak tracking.
- Hint economy, shuffle, bonus words, progress save, sound toggle.
- Responsive premium UI, touch letter-wheel input, animations.
- PWA manifest, service worker and app icons.

## Publish with GitHub Pages (iPhone-friendly)
1. Create a GitHub repository (for example `word-cross-premium`).
2. Upload the **contents** of this folder to the repository root. Keep `index.html` at the root.
3. In GitHub, open Settings → Pages.
4. Under Build and deployment, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear.
6. Open that URL in Safari, tap Share → Add to Home Screen → Add.
7. Launch the Home Screen icon once while online. The service worker caches the game for offline play.

## Notes
- A PWA is not an App Store-native IPA. No Mac, Xcode or paid signing service is required.
- Offline use requires the first successful online visit so the service worker can cache all assets.
- Progress is stored locally in the browser on that device. Clearing Safari website data can erase it.
- The dictionary is a broad English pronunciation-dictionary word pack; a few uncommon entries may be accepted as bonus words.
- Difficulty modes change hint costs: Easy 10, Medium 15, Hard 20, Expert 25 coins. Levels are generated from validated letter-multiset word sets.
