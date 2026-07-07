# Flutter Multi-Feature Portal Application

Developed by: **HYNDI ELMEHDI**

---

## 📱 Project Overview
This project is a multi-feature Flutter application designed as an interactive portal showcasing several fundamental concepts in Flutter development. It integrates UI design (including customizable widgets and complex lists), navigation drawer routing, local device API integration (Camera, Gallery, Image Cropping, OCR Text Recognition), network requests (fetching data via REST APIs), and barcode/QR scanning.

---

## 🛠️ Architecture & File Structure

Below is the directory structure of the application's source code under `lib/` and other key components:

```
flutter_app/
├── lib/
│   ├── main.dart            # Application entrypoint & home widget with Navigation Drawer
│   ├── quiz.dart            # Quiz manager widget handles state for questions and score
│   ├── question.dart        # Stateless widget displaying the question text and progress
│   ├── answer.dart          # Stateless widget representing interactive multiple-choice options
│   ├── score.dart           # Stateless widget showing final results and restart capabilities
│   ├── weather_form.dart    # Input form page to submit city names for forecast lookup
│   ├── weather.dart         # Performs API requests to OpenWeatherMap and displays results
│   ├── gallery.dart         # Pixabay search page featuring dynamic infinite scroll lists
│   ├── camera.dart          # Integrates camera/gallery selection, cropping, and ML Kit OCR text recognition
│   └── qrscan.dart          # Implements QR/Barcode scanning via camera
├── images/                  # Static assets including profiles and weather condition icons
│   ├── clear.png
│   ├── clouds.png
│   ├── profile.jpg
│   ├── rain.png
│   └── snow.png
├── pubspec.yaml             # Project dependencies and configuration
└── README.md                # This documentation file
```

---

## 🔄 App Workflows

The application offers 5 core features accessible through the **Navigation Drawer** built into the homepage dashboard:

### 1. Navigation Drawer Workflow
- The app starts at the homepage (`main.dart`), which contains a `Drawer`.
- The Drawer Header displays a circular profile picture (`images/profile.jpg`) over an orange-to-white gradient background.
- Selecting any list item pops the drawer from the navigator stack and pushes the respective feature page.

### 2. Interactive Quiz Module
- **Workflow**:
  1. Navigates to `Quiz` widget (Stateful).
  2. Renders questions one by one.
  3. Displays current question number (e.g., `1/2`) and question text (using the `Question` widget).
  4. Renders a list of options (using the `Answer` widget).
  5. The user selects an option:
     - Correct answers increase the internal `score` variable.
     - Advances the question index state.
  6. Upon completion (no questions left), the app shows the `Score` widget displaying the success percentage.
  7. A **Restart** button resets the score and question index to start over.

### 3. OpenWeather Forecast Lookup
- **Workflow**:
  1. Navigates to the `WeatherForm` screen.
  2. The user types a city name and clicks **Get Weather** (or submits the keyboard input).
  3. Navigates to the `Weather` screen, triggering an HTTP GET request to the OpenWeatherMap API.
  4. While fetching, a loading indicator is shown.
  5. Once data is retrieved, a dynamic `ListView.builder` renders cards containing:
     - A weather state icon (matching local assets `clear.png`, `clouds.png`, `rain.png`, `snow.png`).
     - Formatted date (`E dd/MM/yyyy`) and time/condition (`HH:mm | Condition`) using the `intl` package.
     - Precise temperature in Celsius (°C).

### 4. Pixabay Gallery with Infinite Scrolling
- **Workflow**:
  1. Navigates to `Gallery` page where the user enters a search query.
  2. Navigates to `GalleryData` displaying the keyword and current/total pages.
  3. Calls the Pixabay API to fetch image collections (paginated, 10 images per page).
  4. Renders a list displaying image tag words and preview thumbnails.
  5. Monitors scroll events: when the user reaches the bottom of the list, a scroll listener triggers the loading of the next page of images and appends them to the current list of hits.

### 5. Camera, Image Cropping, & OCR (Text Recognition)
- **Workflow**:
  1. Navigates to `CameraPage`.
  2. Clicking **Pick Image** displays a dialog offering two options: **Gallery** or **Camera**.
  3. Once selected, the `image_picker` package retrieves the image.
  4. The image is passed to `image_cropper` which prompts the user to adjust the photo bounds.
  5. The cropped image is loaded into Google ML Kit's `TextRecognizer` (latin script engine).
  6. Text is extracted from the photo and shown on the screen in a scrollable display, with the cropped image displayed below.

### 6. Barcode & QR Code Scanner
- **Workflow**:
  1. Navigates to the `QRCodePage`.
  2. The user taps the **QR Scan** floating action button.
  3. Activates the device camera using the `barcode_scan2` package to scan barcodes or QR codes.
  4. Handles runtime permissions and states:
     - Standard scan: updates the UI with the raw decoded content.
     - Camera permission denied: outputs an explicit permission error message.
     - Cancelled/Back press: notes that scanning was cancelled early.

---

## 📦 Key Dependencies & Packages

These third-party libraries configured in `pubspec.yaml` power the application's capabilities:

| Package Name | Purpose | Version |
| :--- | :--- | :--- |
| **`http`** | Performing REST API requests to OpenWeatherMap and Pixabay. | `^1.2.0` |
| **`intl`** | Formatting and internationalizing dates and times in the weather feed. | `^0.20.2` |
| **`image_picker`** | Capturing photos using the camera or picking them from the gallery. | `^1.1.2` |
| **`image_cropper`** | Cropping and editing image bounds post-capture. | `^8.0.2` |
| **`google_mlkit_text_recognition`** | On-device Optical Character Recognition (OCR) to extract text from images. | `^0.15.0` |
| **`barcode_scan2`** | Camera scanning and decoding of QR codes and barcodes. | `^4.3.0` |

---

## 🚀 How to Run the App

1. Ensure you have the **Flutter SDK** and **Dart SDK** installed.
2. Clone the repository and navigate into the project directory:
   ```bash
   cd flutter_app
   ```
3. Fetch the dependencies:
   ```bash
   flutter pub get
   ```
4. Run the project on an emulator or physical device:
   ```bash
   flutter run
   ```
