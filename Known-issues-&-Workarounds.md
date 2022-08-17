# Lifecycle on Android apps

The lifecycle libraries were reviewed removing (e.g. Context or Activity classes) or reimplementing (e.g. Bundle) Android/Java specific platform references.

For these reasons, lifecycle libraries are not yet optimized for handling specific lifecycle states in Android apps (e.g. crashes occur when an app goes in background due to unhandled saving state mechanism). 

# Lifecycle on non-Android apps

If you'd like to use KaffeeVerde for testing some libraries on non-Android platforms, you should call lifecycle methods manually:
* On iOS, the ComposeWindow ( https://github.com/JetBrains/androidx/blob/jb-main/compose/ui/ui/src/uikitMain/kotlin/androidx/compose/ui/uikit/ComposeWindow.uikit.kt ) is not declared as open (for Swift developers: Kotlin classes are "final" by default and can be inherited only if they are declared as "open"), and its implementation uses internal classes that cannot be used outside the original module.
* On Desktop JVM, Window (https://github.com/JetBrains/androidx/blob/jb-main/compose/ui/ui/src/desktopMain/kotlin/androidx/compose/ui/util/Windows.desktop.kt) does not implement any lifecycle callback system

As an example, take a look to this repo:  https://github.com/smarttuner/rally-multiplatform 