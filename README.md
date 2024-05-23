# Werci Android SDK

The Werci Android SDK sends your app's crashes, ANRs, hangs, errors, logs, screens, taps, HTTP requests, metrics and session replays to the Werci dashboard, built on OpenTelemetry. This repo distributes it as binary AARs in a Maven repository, with the Werci Gradle plugin.

- Android 7.0 (API 24) or later, Kotlin or Java
- Each version is a tag of this repo

| Module | Add it | What it captures |
| --- | --- | --- |
| `werci-core` | always | Crashes, ANRs and native crashes, main-thread hangs, handled errors, logs, events, breadcrumbs, metrics, spans, screens, taps, app start, `HttpURLConnection` requests |
| `werci-okhttp` | with OkHttp 3.12 or later | OkHttp calls as HTTP client spans |
| `werci-fragment` | with AndroidX Fragment | A screen for each fragment the app shows |
| `werci-compose` | with Jetpack Compose | Taps inside Compose, named by test tag |
| `werci-replay` | optional | Masked session replay, Android 8.0 or later |
| Gradle plugin `io.werci.gradle` | recommended | Build ID, R8 mapping upload, automatic OkHttp and `HttpURLConnection` instrumentation |

## Contents

1. Install
2. Start the SDK
3. User consent
4. Users
5. Screens and taps
6. HTTP requests
7. Errors, logs, events and metrics
8. Crashes, ANRs and hangs
9. Upload R8 mappings
10. Session replay
11. Privacy
12. Check the integration

## 1. Install

Add this repo's Maven repository in `settings.gradle.kts`:

```kotlin
pluginManagement {
    repositories {
        maven("https://raw.githubusercontent.com/werci-otel/werci-android/main/maven")
        gradlePluginPortal()
        google()
    }
}
dependencyResolutionManagement {
    repositories {
        maven("https://raw.githubusercontent.com/werci-otel/werci-android/main/maven")
        google()
        mavenCentral()
    }
}
```

In the app module's `build.gradle.kts`, with the same version on every line:

```kotlin
plugins {
    id("com.android.application")
    id("io.werci.gradle") version "<version>"
}

dependencies {
    implementation("io.werci:werci-core:<version>")
    implementation("io.werci:werci-okhttp:<version>")   // if the app uses OkHttp
    implementation("io.werci:werci-fragment:<version>") // if the app uses AndroidX fragments
    implementation("io.werci:werci-compose:<version>")  // if the app uses Jetpack Compose
    implementation("io.werci:werci-replay:<version>")   // for session replay
}
```

`werci-okhttp`, `werci-fragment` and `werci-compose` use the OkHttp, Fragment and Compose versions your app already has; they bring none of their own.

Apps with `minSdk` below 26 must enable core library desugaring with `desugar_jdk_libs` 2.1.5 or later; the build fails with a clear message otherwise:

```kotlin
android {
    compileOptions { isCoreLibraryDesugaringEnabled = true }
}
dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")
}
```

If the app also brings jspecify 1.0.0 (for example through Compose UI 1.8 or androidx.core 1.18), exclude one duplicate file:

```kotlin
android {
    packaging { resources.excludes += "META-INF/versions/9/OSGI-INF/MANIFEST.MF" }
}
```

## 2. Start the SDK

Werci gives every project a DSN (`https://<ingest key>@<ingest host>/<project id>`) on the project's settings page of the dashboard. Use one project for internal builds (staging) and one for Google Play (production). The DSN can only send data and ships inside the app, but keep it out of chats and issues.

Call `Werci.init` in `Application.onCreate`:

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Werci.init(
            this,
            WerciConfig.Builder()
                .setDsn(BuildConfig.WERCI_DSN)
                .setEnvironment(if (BuildConfig.DEBUG) "staging" else "production")
                .setSensitiveKeys(listOf("email", "phone")) // see section 11
                .build()
        )
    }
}
```

- `init` returns at once and does its work on background threads.
- A malformed DSN leaves the SDK off; the app is not affected.
- Every `Werci.*` function can be called from any thread and never throws or crashes the app.

## 3. User consent

No data leaves the device until your app reports that the user agreed. Until then the SDK keeps data on the device for up to 7 days.

```kotlin
Werci.setDataCollectionEnabled(true)  // the user agreed: data waiting on the device is sent
Werci.setDataCollectionEnabled(false) // the user refused: unsent data is deleted, nothing more is kept
```

The choice is stored, so call it again only when the user changes their answer. It may be called before `init`. Werci does not show a consent dialog: ask the user in your own UI.

One request goes out before consent: the SDK fetches its settings from the server, carrying only the app version, the build ID and the Android API level. The device model and the installation ID are added once the user agrees.

## 4. Users

```kotlin
Werci.setUserId(account.id) // after sign-in, and at launch when the session is restored
Werci.setUserId(null)       // after sign-out
```

Use a stable internal account ID, never an e-mail address, phone number or national ID number.

## 5. Screens and taps

Each Activity is recorded as a screen on its own, named after its class. With `werci-fragment`, each fragment shown is a screen too. Name a screen yourself with:

```kotlin
Werci.setScreen("ProductDetail")
```

Taps on views are recorded by `werci-core`, named by the view's resource ID; the SDK never records the text on screen. Turn them off with `setTapCaptureEnabled(false)`.

In Jetpack Compose, add `werci-compose` and give clickable composables a test tag. A tap on a composable with no tag on it or around it is not recorded:

```kotlin
Button(onClick = { buy() }, modifier = Modifier.testTag("buy")) { Text("Buy") }
```

Screen and tap names are fixed names: never a product title or a person's name.

## 6. HTTP requests

With the Gradle plugin, every request made through `HttpURLConnection` and, with `werci-okhttp`, every `OkHttpClient` built with `OkHttpClient.Builder().build()` is recorded: method, URL, status code, duration and error. No code change is needed. A client created with `OkHttpClient()` skips `build()`; add the interceptor yourself:

```kotlin
val client = OkHttpClient.Builder().addInterceptor(WerciOkHttpInterceptor()).build()
```

Turn either part off in the app module:

```kotlin
werci {
    okhttpInstrumentation.set(false)
    urlConnectionInstrumentation.set(false)
}
```

Values of query keys such as `token`, `password` and `secret` are sent as redacted. Request and response bodies and headers are never recorded.

## 7. Errors, logs, events and metrics

```kotlin
// Handled errors
try { checkout.pay(order) }
catch (e: IOException) { Werci.recordError(e, mapOf("payment_method" to "card")) }

// Events and logs: the name is a fixed name, details go in attributes
Werci.logEvent("payment.failed", mapOf("retry" to "2"), WerciSeverity.WARN)

// Breadcrumbs, custom keys and feature flags: sent with errors, crashes and hangs
Werci.addBreadcrumb("Checkout started")
Werci.setCustomKey("cart_size", "3")
Werci.addFeatureFlag("new_checkout", true)

// Metrics
Werci.count("orders.placed", 1)
Werci.gauge("cart.items", cart.size.toDouble())
Werci.distribution("checkout.duration", elapsedMs.toDouble())

// Spans
val span = Werci.startSpan("checkout.calculate_total")
try { calculateTotal(cart) } finally { span.end() }
```

Metric attributes take a few fixed values only, never IDs or user content.

## 8. Crashes, ANRs and hangs

- Java and Kotlin crashes are written when they happen and sent on the next launch, with the session, user, screen, version and build of the run that crashed.
- From Android 11, ANRs and native crashes are read from the system's exit records on the next launch.
- A main thread that does not respond for 5 seconds is reported as a hang, with its stack.
- Werci works alongside other crash reporters such as Sentry: each crash reaches every installed handler.

## 9. Upload R8 mappings

Stacks of minified builds are turned back into class and method names with the R8 mapping of the exact build, matched by build ID. The Gradle plugin gives every build an ID and uploads `mapping.txt` after R8 when two environment variables are set, in CI:

```bash
WERCI_API=<your Werci API URL> WERCI_UPLOAD_TOKEN=<upload token> ./gradlew :app:bundleRelease
```

Create the upload token on the dashboard (Project settings → Upload tokens) and keep it as a masked CI secret, never in the app or the repo. Without these variables nothing is uploaded and the build does not fail. A failed upload fails the build; change that with `werci { failBuildOnUploadError.set(false) }`.

## 10. Session replay

Add `werci-replay` and pass it to the configuration. Both rates default to 0, so nothing is recorded until they are set:

```kotlin
WerciConfig.Builder()
    .setSessionReplay(WerciSessionReplay(sessionSampleRate = 0.1, onErrorSampleRate = 1.0))
```

Replay records the Activity shown, about one frame a second, from Android 8.0. Text, images, web views and video are masked on the device before anything is stored. Show a view that is safe to show with `view.werciUnmask()`; password, card and one-time code fields always stay masked. Segments are sent once the user allows collection; offline they wait on the device, up to 20 MB and 7 days.

## 11. Privacy

- No data is sent before `Werci.setDataCollectionEnabled(true)` (section 3).
- The SDK never records on-screen text, input fields, request or response bodies, or headers.
- Values of the keys listed with `setSensitiveKeys` are sent as `<redacted>`. Still, never log personal data on purpose.
- Data waiting to be sent stays in the app's private storage, excluded from backups.
- For the Google Play Data safety form, declare: User IDs, Device or other IDs (an ID of the app installation, not the advertising ID), Crash logs, Diagnostics and App interactions, collected for App functionality and Analytics, not shared, not used for tracking. With session replay, also declare the masked screen recordings.

## 12. Check the integration

1. Run a debug build and filter logcat on `Werci`.
2. Call `Werci.setDataCollectionEnabled(true)`, then `Werci.recordError(RuntimeException("Werci test"), null)`, and call `Werci.flush()`.
3. On the dashboard (environment filter `staging`), the error appears under Issues and the visit under Sessions within a minute. For a crash, throw an uncaught exception and open the app again.

Before the Google Play release: the release build uses the production DSN and environment, CI sets `WERCI_API` and `WERCI_UPLOAD_TOKEN`, `setUserId` is called on sign-in, at launch and on sign-out, consent is asked, and the Data safety form is filled in.
