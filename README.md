# LifeVault · MyLife OS (Android)
A local-first personal vault: documents, expiries, insurance, vehicle, warranties, subscriptions, expenses, family contacts and on-device "Ask MyLife". No backend. Data is AES-GCM encrypted on the phone. Capacitor wraps the web app (in `www/`) as a native Android app with real reminder notifications.

## Option A: get an APK with no installs (easiest)
1. Create a free GitHub account and a new empty repository.
2. Upload everything from this folder (keep the `.github` folder), commit to `main`.
3. Open the Actions tab, wait for "Build Android APK" (about 5 minutes), download the `LifeVault-APK` artifact, unzip it, and send `app-debug.apk` to any Android phone. Enable "install unknown apps" to install it.

## Option B: build on your computer
Install Node 20+, JDK 21 and Android Studio, then:
```
npm install
npx cap add android
npm run icons
npx cap sync android
npm run open        # opens Android Studio; press Run
```
Edit `www/index.html`, then run `npx cap sync android` to update.

## Publish on Google Play
1. Pay the one-time Play Console fee and create the app.
2. Create a signing key: `keytool -genkey -v -keystore lifevault.keystore -alias lifevault -keyalg RSA -keysize 2048 -validity 10000` (back it up; never commit it).
3. In Android Studio choose Build > Generate Signed Bundle (AAB) and upload it.
4. Host `PRIVACY.md` as a web page and paste its link in the store listing. Data safety form: no data collected or shared.
5. Change `appId` in `capacitor.config.json` before your first release; it can't change later.

## Free instant sharing (no APK)
Host the `www/` folder on any free static host (Netlify, GitHub Pages, Cloudflare Pages). Users open the link in Chrome and tap Add to Home screen.

## Premium and sync ideas
Freemium limits (e.g. 25 items free), Play Billing for a premium plan, optional Google Drive app-data backup for family sync.
