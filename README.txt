WBBSE Offline Question Bank — Calendar Password App
Day 001 = 01-01-2027; Day 365 = 31-12-2027. Password is based on Asia/Kolkata calendar date, not first-open date.
Day 001 password is 6420. Other daily passwords are represented as SHA-256 hashes in MainActivity.java.
Build APK: GitHub Actions > Build WBBSE Android APK > Run workflow; download artifact.
Security limitation: offline APK cannot guarantee protection against rooted devices, APK reverse engineering, reinstall, or manual system-clock changes. Ten failed attempts erase the private copied HTML and set a persistent local lock; the bundled original asset remains inside the APK and reinstalling can reset local app data. This is a deterrent, not tamper-proof DRM.
