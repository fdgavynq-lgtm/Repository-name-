# Repository-name-
name: Build RestCraft Hunter

on:
  workflow_dispatch:
  push:
    branches: [main, master]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Extract project
        run: |
          unzip RestCraftHunter_PhoneBuild.zip -d project

      - name: Build mod
        working-directory: project
        run: |
          gradle wrapper --gradle-version 8.10.2
          ./gradlew build

      - name: Upload JAR
        uses: actions/upload-artifact@v4
        with:
          name: RestCraft-Hunter
          path: project/build/libs/*.jar
