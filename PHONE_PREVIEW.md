# Running Twig Trader in a phone simulator

This zip is the full Expo/React Native source for Twig Trader. Two free ways to see it
running on a simulated phone, easiest first.

## Option 1 (recommended): Expo Snack — runs in your browser, no installs

Snack (snack.expo.dev) is Expo's own online phone simulator. It only imports code from a
GitHub repository (it doesn't accept a zip upload directly), so the path is:

1. Unzip this file on your computer.
2. Create a free GitHub account if you don't have one, then create a new **empty** repo
   (e.g. "twig-trader").
3. From inside the unzipped folder, run:
   ```
   git init
   git add .
   git commit -m "Twig Trader"
   git branch -M main
   git remote add origin https://github.com/<your-username>/twig-trader.git
   git push -u origin main
   ```
4. Go to https://snack.expo.dev, click the file menu (top left), choose
   **"Import git repository"**, and paste your repo's URL.
5. Snack loads the whole app and shows a live simulated phone on the right side of the
   screen (pick iOS or Android from the device dropdown). You can also click "My Device"
   to scan a QR code and run it on an actual phone via the free Expo Go app.

## Option 2: A real device emulator on your own computer

If you'd rather use an actual Android/iOS emulator:

1. Unzip this file, then in the folder run `npm install`.
2. Install **Android Studio** (free, includes a phone emulator) or, on a Mac,
   **Xcode** (free, includes the iOS Simulator).
3. Start the project with `npx expo start`, then press `a` (Android) or `i` (iOS) in the
   terminal — Expo will build the app and launch it inside the emulator automatically.

## Notes

- `node_modules`, `.expo`, and `dist` are intentionally left out of this zip — step 1 of
  Option 2 (`npm install`) regenerates them.
- This is the same app that's published as a browser artifact; the simulator options
  above just run the real native app shell instead of the web export, which is closer to
  the real iOS/Android experience for user testing.
