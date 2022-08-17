# Lifecycle

The lifecycle libraries were reviewed removing (e.g. Context or Activity classes) or reimplementing (e.g. Bundle) Android/Java specific platform references.
For this reasons, lifecycle libraries are not yet optimized for handling specific lifecycle states in Android apps (e.g. crashes occur when an app goes in background due to unhandled saving state mechanism). 
