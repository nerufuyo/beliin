<img src=".github/banner.jpg" alt="Beliin, a shopping app, in six shades of its own blue" width="100%">

# Beliin

"Beliin" is casual Indonesian for "buy it for me". This is the opening of a Flutter shopping app with that idea: you pick, someone else does the carrying.

1. **Splash.** "Belanja lebih mudah, murah, dan cepat": shopping made easier, cheaper and faster
2. **Intro 1.** Straight to your door. "Lewati" skips to the last intro
3. **Intro 2.** Buy a lot at once, carry none of it
4. **Intro 3.** Easy to use. The button changes from "Lanjut" (next) to "Mulai" (start)

The shelves are stocked for what comes after: 20 products with sizes, colors, stock and prices in rupiah in `lib/assets/jsons`, plus models and a repository class to read them.

To walk through it: `flutter pub get`, then `flutter run`.

**Where it stands:** a prototype. Sign in and home are empty pages for now, and the product data isn't connected to a screen. When you connect it, add the `jsons` folder to the paths in `lib/data/repository/repository.dart`.
