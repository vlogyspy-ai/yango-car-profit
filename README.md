# Yango Car Profit Manager

Yango Pro car ke owner aur driver ke liye profit-sharing, expenses, challan, wallet aur settlement ka app (English + اردو, PKR).

## Files
- `www/index.html` : poora app (ek hi file)
- `assets/` : logo aur app icon (`icon-only.png`, `icon-foreground.png`, `logo.svg`)
- `.github/workflows/build-apk.yml` : GitHub khud APK banata hai
- `capacitor.config.json`, `package.json` : Android wrapper ki settings

## APK kaise banayen (sabse aasan tareeqa)
1. GitHub par naya repository banayen (e.g. `yango-car-profit-manager`).
2. Is folder ki saari files us repository me upload karen (ya `git push` karen). `.github` folder bhi shamil hona chahiye.
3. Repository me **Actions** tab kholen. "Build APK" khud chalega (ya **Run workflow** dabayen).
4. 3 se 6 minute baad run ke andar neeche **Artifacts** me `yango-car-profit-apk` milega. Download karen, zip kholen, `app-debug.apk` phone me install karen.
5. Install ke waqt phone "Unknown sources" ki ijazat maangega. Ijazat de den.

## Apne computer par build (optional)
Node 18+ aur Android Studio chahiye.
```
npm install
npx cap add android
npx @capacitor/assets generate --android --iconBackgroundColor "#10302e"
npx cap sync android
npx cap open android
```
Phir Android Studio me Build > Build APK.

## Zaroori baatein
- Data phone ke andar hi save hota hai. App uninstall karne ya "Clear data" se data chala jata hai, isliye Settings me Backup text kabhi kabhi copy karke save karte rahen.
- Ye debug APK hai, seedha install ho jata hai. Play Store ke liye signed release build chahiye hoga.
- Urdu font phone ka apna istemal hota hai, is liye internet ki zarurat nahi.
