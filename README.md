name: Build mod jar
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -q gts-forge-1.20.1-source.zip
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.1.1'
      - run: cd gts-forge-1.20.1 && gradle build --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: mod-jar
          path: gts-forge-1.20.1/build/libs/*.jar
          if-no-files-found: error
