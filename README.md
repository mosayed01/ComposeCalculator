# Compose Calculator

Two-operand calculator built with Kotlin and Jetpack Compose.

Trace a calculation such as `12 × 3 = 36` through the ViewModel. It handles digit entry, operator selection and evaluation for addition, subtraction, multiplication and division. Calculations use `Double`, so decimal results can reflect floating-point rounding.

**Key press → Calculator action → ViewModel → Display state**

[Read the CalculatorViewModel source](app/src/main/java/com/example/composecalculator/CalculatorViewModel.kt)

## Local development

Open the project in Android Studio with Android SDK 33 installed. Use the included Gradle wrapper from the repository root.

```sh
bash gradlew :app:assembleDebug
bash gradlew :app:testDebugUnitTest
bash gradlew :app:installDebug
```

The last command requires a connected device or emulator running Android API 24 or later.
