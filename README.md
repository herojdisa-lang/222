# Ultra Camera A07

Android Studio project for Samsung Galaxy A07 4G. CameraX-based, iPhone-inspired camera interface.

## Included in version 1.0
- CameraX still capture using `CAPTURE_MODE_MAXIMIZE_QUALITY`
- Rear/front camera switch
- Tap-to-focus and pinch-to-zoom
- 1x / 2x / 3x zoom presets (limited by the device's reported zoom range)
- Flash Off / Auto / On
- Saves JPEG photos to `Pictures/UltraCameraA07` in the device gallery

The app uses the camera hardware and supported CameraX controls. It cannot exceed the physical sensor/lens capabilities of the phone. This project has not yet been compiled or tested on a physical Galaxy A07.

## Build an APK using only your phone (GitHub Actions)
This project includes `.github/workflows/build-apk.yml` to compile the APK in GitHub's cloud. You need a GitHub account and an internet connection.

1. Download this ZIP to your phone and extract it using My Files or another ZIP app.
2. In your browser, sign in to GitHub and create a **new public or private repository** named `UltraCameraA07`.
3. Upload the **contents** of the extracted `UltraCameraA07` folder to the repository root. Make sure the `.github/workflows/build-apk.yml` file is included. If GitHub's mobile upload page hides dot-folders, use GitHub's web interface in desktop-site mode and upload the workflow file too.
4. Open the repository's **Actions** tab, select **Build Ultra Camera A07 APK**, tap **Run workflow**, and confirm.
5. Wait for the run to finish with a green check. Open that run, scroll to **Artifacts**, and download `UltraCameraA07-debug-apk`.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
7. Tap `app-debug.apk` on your Samsung and allow installation from that source if Android asks. Only install APKs built from this project in your own repository.

If the build fails, open the failed run and share the error log so it can be fixed.

Package: `com.ultracamera.a07`
