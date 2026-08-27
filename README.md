# Pet the Cat 🐱

A simple, interactive mobile application developed in **MIT App Inventor**, based on the classic introductory *Hello Purr* project.

---

## 📱 Description

The app features an intuitive interface showing a cat image and an on-screen prompt (*"Pet the cat!!"*). When the user taps the cat image, the application plays a corresponding meow or purr sound.

---

## ✨ Features

* **Direct interaction:** Interactive button with an embedded image.
* **Audio feedback:** Instant sound playback upon tapping the button.
* **Minimalist interface:** Clean design focused on straightforward usability.

---

## 🛠️ Components Used

| Component | Type | Function |
| :--- | :--- | :--- |
| `Button1` | User Interface | Displays the cat image and detects user click/tap events. |
| `Label1` | User Interface | Displays the instructional text *"Pet the cat!!"*. |
| `Sound1` | Media | Manages and plays the audio file. |

---

## 🧩 Block Logic

The control flow runs via a single event listener:

* **`when Button1.Click` $\rightarrow$ `call Sound1.Play`**: Triggers the playback of the configured audio resource whenever the button is pressed.

---

## 🚀 Installation & Testing

1. Import the `.aia` project file into [MIT App Inventor](https://appinventor.mit.edu/).
2. Open the **MIT AI2 Companion** app on your Android device.
3. In the App Inventor top menu, go to **Connect > AI Companion** and scan the generated QR code.
4. Tap the cat on your screen to interact with the app.