# Arabic account setup screens

A right-to-left login and registration UI with a two-stage sign-up flow.

## How it works

The new-account action opens the first registration activity. Continue opens the second form, whose final action returns to login. These activities demonstrate navigation and form layout.

**Android / Java** · [LoginActivity.java](app/src/main/java/com/emad/memory/ui/login/LoginActivity.java) · [RegisterActivity.java](app/src/main/java/com/emad/memory/ui/signup_1/RegisterActivity.java) · [RegisterActivity2.java](app/src/main/java/com/emad/memory/ui/signup_2/RegisterActivity2.java)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 31 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a device or emulator running API 21 or later.

## Try it

Follow the new-account link through both forms. Check the back stack and Arabic text alignment with the keyboard open. Account persistence would require an authentication service.
