name: Build HTML to APK

on:
  workflow_dispatch:
    inputs:
      app_name:
        description: 'App Name'
        required: true
        default: 'MyWebApp'
      html_base64:
        description: 'HTML Content in Base64'
        required: true
      build_id:
        description: 'Unique Build ID'
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Java & Android Tools
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install Apktool
        run: |
          sudo wget -q https://raw.githubusercontent.com/iBotPeaches/Apktool/master/scripts/linux/apktool -O /usr/local/bin/apktool
          sudo wget -q https://bitbucket.org/iBotPeaches/apktool/downloads/apktool_2.9.3.jar -O /usr/local/bin/apktool.jar
          sudo chmod +x /usr/local/bin/apktool

      - name: Unpack, Rename Package & App Name, Inject HTML
        run: |
          apktool d template.apk -o decoded_app -f

          mkdir -p decoded_app/assets
          echo "${{ github.event.inputs.html_base64 }}" | base64 -d > decoded_app/assets/index.html

          NEW_PKG="com.html2apk.app${{ github.event.inputs.build_id }}"
          APP_TITLE="${{ github.event.inputs.app_name }}"

          # تغيير اسم التطبيق في ملفات النصوص والـ Manifest
          find decoded_app/res -type f -name "*.xml" -exec sed -i "s/APP_NAME_PLACEHOLDER/$APP_TITLE/g" {} +
          sed -i "s/APP_NAME_PLACEHOLDER/$APP_TITLE/g" decoded_app/AndroidManifest.xml

          # إعادة البناء مع تغيير اسم الحزمة بالطريقة الرسمية الآمنة
          apktool b decoded_app --rename-manifest-package "$NEW_PKG" -o unaligned.apk

      - name: Align & Sign APK
        run: |
          ZIPALIGN=$(find $ANDROID_HOME/build-tools -name "zipalign" | sort -V | tail -n 1)
          APKSIGNER=$(find $ANDROID_HOME/build-tools -name "apksigner" | sort -V | tail -n 1)

          $ZIPALIGN -p -f 4 unaligned.apk aligned.apk

          keytool -genkey -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
          $APKSIGNER sign --ks debug.keystore --ks-pass pass:android --key-pass pass:android --v1-signing-enabled true --v2-signing-enabled true --out "${{ github.event.inputs.build_id }}.apk" aligned.apk

      - name: Upload APK as Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: "build-${{ github.event.inputs.build_id }}"
          name: "${{ github.event.inputs.app_name }}"
          files: "${{ github.event.inputs.build_id }}.apk"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
