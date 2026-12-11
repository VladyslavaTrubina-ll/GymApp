# GymApp

# GymApp — GymWeb (Web Platform)

**GymWeb** is a browser-based workout catalog and exercise viewer built with Angular. It allows users to browse training routines, filter them by difficulty, and inspect detailed exercise breakdowns.

---

## Key Features

* **Workout Catalog:** Browse available training routines displayed with cover images and difficulty level indicators (*Nivel*).
* **Search & Filtering:** Quickly find routines using the real-time search bar or filter workouts by difficulty level (e.g., *Principiante*, *Intermedio*, *Avanzado*).
* **Exercise Breakdown:** View detailed workout routines featuring exercise names, visual demonstrations (*Foto*), step-by-step descriptions, and set durations (*Duración*).
* **Responsive Design:** Accessible across desktop and mobile web browsers.

---

## Screenshots

| Workout Catalog | Exercise Breakdown |
| :---: | :---: |
| ![Workout Catalog](Foto-Readme/web-pagina1.png) | ![Exercise Breakdown](Foto-Readme/web-pagina2.png) |

---

## Tech Stack

* **Framework:** Angular
* **Languages:** TypeScript, HTML5, CSS3/SCSS
* **Package Manager:** npm

---

## Getting Started

Follow these steps to run the project locally on your machine.

### Prerequisites

* [Node.js](https://nodejs.org) (v18 or higher recommended)
* [Angular CLI](https://angular.dev) (`npm install -g @angular/cli`)

### Installation & Local Server

1. **Navigate to the web project directory:**
   ```bash
   cd GymWeb
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the local development server:**
   ```bash
   npx ng serve -o
   ```
   The application will automatically open in your default browser at `http://localhost:4200/`.

---

## Project Structure

```text
GymWeb/
├── src/
│   ├── app/             # Components, services, and routing
│   ├── assets/          # Static images and icons
│   └── index.html       # Main HTML entry point
├── Foto-Readme/         # Screenshots for documentation
├── angular.json         # Angular CLI configuration
└── package.json         # Project dependencies and scripts
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).