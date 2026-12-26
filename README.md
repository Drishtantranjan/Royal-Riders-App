# Royal Riders

A Flutter app for motorcycle riders. Riders sign up with their phone number, save their bike in a digital garage, and use a community space for rides.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.drishtant.royalriders) · [Website](https://royal-riders-application-6f17c.web.app)

## Screenshots

| Ride chat | Group info | Garage | Marketplace item |
|:---:|:---:|:---:|:---:|
| <img src="https://royal-riders-application-6f17c.web.app/assets/screens/chat.jpg" width="200" alt="Ride group chat with meeting point and destination links"> | <img src="https://royal-riders-application-6f17c.web.app/assets/screens/group.jpg" width="200" alt="Group info with ride details and members"> | <img src="https://royal-riders-application-6f17c.web.app/assets/screens/garage.jpg" width="200" alt="Motorcycle screen with vehicle details and SOS button"> | <img src="https://royal-riders-application-6f17c.web.app/assets/screens/product.jpg" width="200" alt="Marketplace product details with a Get Quotation button"> |

> These screenshots show the published app, with demo data. This repository holds an earlier version of the code, which is what the sections below describe.

## Features

- **Phone sign-in:** OTP verification with Firebase Authentication
- **Rider and bike profile:** registration number, model, colour and nickname, saved on the device with Hive and in Cloud Firestore
- **Garage:** shows the saved bike, with a photo matched to its model and colour from Firestore
- **Community:** "My Zone" and "My Rides" tabs, with an image carousel loaded from Firestore and shimmer placeholders while it loads
- **Welcome notification:** a local notification once the account is created
- **Remembered session:** returning riders can go straight to the home screen

### In progress

- Creating and joining rides (UI only)
- Shop tab (placeholder)
- Service centre map (screen is built, needs a Mapbox token)

## Tech stack

| Area | Used |
|---|---|
| Framework | Flutter 3.22.2 (pinned with FVM) |
| State management | flutter_bloc (Bloc and Cubit) |
| Backend | Firebase Authentication, Cloud Firestore |
| Local storage | Hive, SharedPreferences |
| Notifications | awesome_notifications |
| Maps | mapbox_gl |
| UI | carousel_slider, shimmer, flutter_svg |

## Project structure

```text
lib/
├── Common_widgets/   # Shared buttons, text fields and containers
├── Community/        # Community tabs and carousel Bloc
├── Home/             # Bottom navigation shell
├── Login&SignUp/     # OTP flow, sign-up Cubits and Hive models
├── Service/          # Service page and Mapbox screen
├── Splash/           # Splash screen
├── motorcycle/       # Garage screen
└── main.dart
```

## Getting started

**You need:** Flutter 3.22.2 and a Firebase project with Phone Authentication and Cloud Firestore enabled. Android needs API level 23 or higher.

1. Clone the repo and install the packages:

   ```bash
   git clone https://github.com/Drishtantranjan/Royal-Riders-App.git
   cd Royal-Riders-App
   flutter pub get
   ```

2. Connect your own Firebase project:

   ```bash
   flutterfire configure
   ```

3. To use the map, replace `YOUR_MAPBOX_ACCESS_TOKEN` in `lib/Service/presentation/view/MapboxMapPage.dart` with your Mapbox token.

4. Run the app:

   ```bash
   flutter run
   ```

### Firestore collections

| Collection | Used for |
|---|---|
| `users` | Rider and bike details |
| `Bike_images` | One document per model number, with an image URL for each colour |
| `Assets/Carousel_Images` | An `Images` list of URLs for the community carousel |

## Author

**Drishtant Ranjan Srivastava** · [GitHub](https://github.com/Drishtantranjan) · [LinkedIn](https://www.linkedin.com/in/drishtant-ranjan/)
