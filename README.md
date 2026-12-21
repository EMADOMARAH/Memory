# Arabic account setup screens

A right-to-left login and registration UI with a two-stage sign-up flow.

## Screen previews

Static previews rendered from the Android XML layouts. Runtime content and custom controls may differ.

| [Login](app/src/main/res/layout/activity_login.xml) | [Create account](app/src/main/res/layout/activity_register.xml) | [Complete registration](app/src/main/res/layout/activity_register2.xml) |
| :---: | :---: | :---: |
| <img src="docs/screens/activity_login.png" width="235" alt="Login"> | <img src="docs/screens/activity_register.png" width="235" alt="Create account"> | <img src="docs/screens/activity_register2.png" width="235" alt="Complete registration"> |

## How it works

The new-account action opens the first registration activity. Continue opens the second form, whose final action returns to login. These activities demonstrate navigation and form layout.

**Android / Java** · [LoginActivity.java](app/src/main/java/com/emad/memory/ui/login/LoginActivity.java) · [RegisterActivity.java](app/src/main/java/com/emad/memory/ui/signup_1/RegisterActivity.java) · [RegisterActivity2.java](app/src/main/java/com/emad/memory/ui/signup_2/RegisterActivity2.java)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 31 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a device or emulator running API 21 or later.

## Try it

Follow the new-account link through both forms. Check the back stack and Arabic text alignment with the keyboard open. Account persistence would require an authentication service.
