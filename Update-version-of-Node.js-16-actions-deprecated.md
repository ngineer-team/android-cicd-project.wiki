![Screenshot 2024-05-21 at 14 59 34](https://github.com/aspsptyd/deck-app-cicd/assets/98740335/f4842e0a-f7cc-40c8-8266-3d187ef17170)

### Solving

```.yml
## Before
...
        uses: actions/setup-java@v3.13.0
        with:
          java-version: '17'
          distribution: 'adopt'

      - name : Build with Gradle
        run : ./gradlew build

      - name : Upload a Build Artifact
        uses: actions/upload-artifact@v3.1.3
...
```

and then

```.yml
## After
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'adopt'

      - name : Build with Gradle
        run : ./gradlew build

      - name : Upload a Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: AndoridRelease.apk
          path: app/build/outputs/apk/debug/app-debug.apk
```

Done

![Screenshot 2024-05-21 at 15 03 01](https://github.com/aspsptyd/deck-app-cicd/assets/98740335/c3d6d59f-3170-4a79-9888-211122632272)