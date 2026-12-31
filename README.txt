Daily Goods Book - Android project

ONLINE APK BUILD (no Android Studio required):
1. Create/sign in to a GitHub account.
2. Create a new repository named DailyGoodsBook.
3. Upload all files and folders from this project ZIP to the repository root.
   Make sure the hidden .github/workflows/build-apk.yml file is included.
4. Open the repository's Actions tab.
5. Select "Build Daily Goods Book APK" and click "Run workflow"
   (or push/commit to the main branch to trigger a build).
6. When the workflow finishes, open its run and download the artifact
   named "DailyGoodsBook-debug-apk". Extract it to get app-debug.apk.

LOCAL BUILD (Android Studio):
Open this folder in Android Studio. Let Gradle sync, then choose:
Build > Build Bundle(s) / APK(s) > Build APK(s)

Features:
- Offline WebView app
- Data and categories persist locally on the device
- CSV and JPEG export saved under Downloads/Daily Goods Book
- JPEG share sheet integration

Package: com.dailygoodsbook.app
Minimum Android: 6.0 (API 23)
