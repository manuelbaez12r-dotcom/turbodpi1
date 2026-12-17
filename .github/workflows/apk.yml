name: Crear APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - run: unzip TurboDPI-con-anuncios.zip
      - run: gradle assembleDebug
        working-directory: TurboDPI
      - uses: actions/upload-artifact@v4
        with:
          name: TurboDPI-apk
          path: TurboDPI/app/build/outputs/apk/debug/app-debug.apk
