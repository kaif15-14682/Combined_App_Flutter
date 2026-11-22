# Combined App (Flutter)

One Flutter app that brings several small apps together behind four tabs.

## Tabs

- **About:** a short profile with links to GitHub, LinkedIn and Instagram
- **Apps:** a launcher for the mini apps below
- **Upload your CV:** a personal profile form with a photo picker
- **Blog:** read posts and write new ones

## Mini apps

- **Weather:** live conditions from the OpenWeatherMap API, through the `weather` package
- **Calculator:** evaluates expressions with `math_expressions`, and includes a graph plotter and length and weight converters
- **Quiz:** a login screen, a timed quiz with a score, and a screen for adding your own questions

## Built with

Flutter and Dart, with provider, http, dio, image_picker, url_launcher, syncfusion_flutter_charts, lottie and math_expressions.

## Run it

```bash
flutter pub get
flutter run --dart-define=OPENWEATHER_API_KEY=your_key
```

The weather screen needs a free OpenWeatherMap API key. Pass it in at run time, as above, so it never gets committed.
