# AetherEngine

โปรเจกต์ Android container-engine แบบ **Flutter host + native engine** — ออกแบบโครงสร้างตาม
ส่วนอื่นคงโครง **เต็มรูปแบบ** และจัดวางเป็นเฟสเพื่อให้ CI ตรวจทุกขั้นก่อนเติมส่วนถัดไป
- **applicationId / namespace:** `com.aether` · **version 1.0.0**
- **Flutter 3.24.5** (stable) + **AGP 8.5.2** + **Gradle 8.7** + **JDK 17**
- **ABI:** `arm64-v8a` เท่านั้น · minSdk 28 / compileSdk 34 / targetSdk 34
- **Native:** `libaether.so` (CMake, 16KB page-aligned) — ผูก JNI ผ่าน `JNI_OnLoad → RegisterNatives`

## โครงสร้าง

```
AetherEngine/
├── assets/                        # targets/*.png · community/*.svg · data/targets.json
├── lib/                          # Dart (Flutter UI + channel bridge)
│   ├── main.dart                 # RootShell: Home · Settings · About (NavigationBar)
│   ├── core/engine_channel.dart  # MethodChannel "com.aether/engine" — code table "0".."M"
│   ├── i18n/l10n.dart            # 4 ภาษา: EN · Filipino · Melayu · Español
│   ├── net/api_client.dart       # proxy-aware HttpClient (http_proxy/NO_PROXY — ไม่มี endpoint)
│   └── ui/                       # home (console+containers) · settings · about
├── android/
│   ├── settings.gradle / build.gradle / gradle.properties
│   ├── gradlew + gradle/wrapper/  (Gradle 8.7)
│   └── app/
│       ├── build.gradle           # flutter plugin + externalNativeBuild (CMake)
│       └── src/main/
│           ├── AndroidManifest.xml
│           ├── java/com/aether/
│           │   ├── App.java              # Application — attachBaseContext → core init + Native.ic
│           │   ├── Entry.java            # FlutterActivity + MethodChannel → CommandRouter
│           │   ├── CommandRouter.java    # code table "0","A","B","D","E","F","G","H"
│           │   ├── helper/               # Native · SystemCallProvider · DaemonService · DaemonInnerService
│           │   └── container/            # AetherCore · VPackageInstaller · VStubActivity · AppLifecycleLogger
│           ├── cpp/                      # CMakeLists.txt + aether.cpp (JNI_OnLoad, ilil/djp/chl, ic)
│           └── res/                      # styles (LaunchTheme/NormalTheme), launch_background, strings
├── docs/DESIGN.md                # กลไก + data-flow + level of parity
└── .github/workflows/build.yml   # CI: pub get → analyze → build apk → smoke → artifact
``` 
