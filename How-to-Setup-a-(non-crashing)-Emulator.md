If you're having trouble like everyone else with making and debugging on an Android Emulator, here's how I got mine working:

1. Find your sdk folder. I installed mine in C:\android\sdk for easy access. Yours is probably different and you might need to do some searching to find it.
2. Run the AVD Manager in the sdk folder
3. Create a new Android Virtual Device
4. Everything here should be set for you except for two things which you need to change. 1) Target API should be 4.0 (API Level 14) and 2) The skin should be set to WQVGA400. You may also need to change the RAM because sometimes it'll take up too much resources for your system.
5. Click 'OK' and it will appear in Android Studio when you run the app.

If you don't have API Level 14 (Android 4.0), you have to use the SDK Manager to get it. The SDK Manager is located in the same sdk directory as the AVD Manager. 


