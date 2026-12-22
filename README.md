![EventraX · Android screen monitoring](docs/cover.png)

[Русский](README.ru.md)　 ·　 [Roadmap](docs/ROADMAP.md)　 ·　 [First issue](https://github.com/RabidCoder/eventrax/issues/1)　 ·　 [Open issues](https://github.com/RabidCoder/eventrax/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)

# EventraX · Android screen monitoring

See what happened on an Android terminal when an error appeared. EventraX starts with a live view of one authorized test window in a browser. Short incident clips are a later goal.

> **In development** · Kotlin · Jetpack Compose · Android
>
> The repository contains a runnable Kotlin and Jetpack Compose starter. Screen sharing and the FastAPI server are on the roadmap.

## From one screen to a browser

The prototype has three checkpoints. Each isolates a different failure.

| Checkpoint | Expected result |
| --- | --- |
| [Local capture](https://github.com/RabidCoder/eventrax/issues/11) | The operator approves sharing and the phone produces one frame. |
| [Browser view](https://github.com/RabidCoder/eventrax/issues/17) | A synthetic image updates in the browser without a connected phone. |
| [Live session](https://github.com/RabidCoder/eventrax/issues/20) | The browser follows a test window. Stopping the session ends transmission. |

**Session boundary** — Each capture needs explicit consent, a visible running indicator and a stop control. A disconnected device should never appear live.

## Run the Android starter

1. Open the repository root in Android Studio. Use JDK 21, install the SDK requested by [the app module](app/build.gradle.kts) and sync Gradle.
2. Select an API 36 emulator and run the `app` configuration.
3. Look for **Hello Android!** Change the name passed to `Greeting` in [MainActivity.kt](app/src/main/java/com/eventrax/MainActivity.kt) and run again.

---

[Alexander Krechetov](https://github.com/RabidCoder) · [MIT](LICENSE)
