# 🎵 iSangeet – Music Player App

**iSangeet** is a lightweight and user-friendly **Android music player application** built using **Java** and **XML** in Android Studio.  
The app scans the device’s external storage for `.mp3` files, lists them in a simple UI, and allows users to play songs with basic controls like **Play, Pause, Next, Previous, and SeekBar navigation**.

---

## 📌 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Installation & Setup](#installation--setup)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [Learning Outcomes](#learning-outcomes)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features
- 📂 Automatically scans and lists all `.mp3` songs from external storage  
- ▶️ Provides **Play, Pause, Next, and Previous** controls  
- 🎚 Includes a **SeekBar** for real-time tracking and navigation of songs  
- 📱 Simple and minimal **UI design** using XML layouts  
- 🔒 Runtime permissions handled using **Dexter library**  
- 🛠 Built to **learn and practice Android development** concepts  

---

## 🛠 Tech Stack
- **Programming Language:** Java  
- **UI Design:** XML (ConstraintLayout, ListView, LinearLayout)  
- **IDE:** Android Studio  
- **Libraries:** [Dexter](https://github.com/Karumi/Dexter) for runtime permissions  
- **Android APIs:** MediaPlayer, External Storage Access  

---

## 📂 Project Structure

<pre>
iSangeet/
│── app/
│   ├── java/com/codewithgadi/isangeet/
│   │   ├── MainActivity.java       # Displays song list & handles permissions
│   │   ├── PlaySong.java           # Plays songs & manages media controls
│   │
│   ├── res/layout/
│   │   ├── activity_main.xml       # UI for song list
│   │   ├── activity_play_song.xml  # UI for music player controls
│   │
│   ├── res/drawable/               # Icons for play, pause, next, prev, logo
│   ├── AndroidManifest.xml
│
└── README.md                       # Project documentation
</pre>


---

## ⚙️ How It Works
1. On app launch, **runtime permission** is requested to access external storage.  
2. The app recursively scans storage for **.mp3 files**.  
3. All songs are displayed in a **ListView** with cleaned-up names.  
4. On selecting a song:  
   - A new `PlaySong` activity opens.  
   - The song starts playing with **MediaPlayer** API.  
   - Users can **Play/Pause, Skip Next/Previous**, or move via **SeekBar**.  

---

## 🚀 Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Sandyalgo/iSangeet-MusicPlayer.git
2. Open the project in Android Studio.
3. Connect an Android device / use an emulator.
4. Run the app:
      Shift + F10
5. Grant storage/audio permission → Enjoy music 🎶

---

## 📸 Screenshots
- Home Screen – Song List
- Music Player Screen – Play/Pause/SeekBar
<p align="center">
  <img width="250" height="450" alt="Song List" src="https://github.com/user-attachments/assets/fd9adb56-69b4-4410-b98a-2b59fc625e48" />
  &nbsp;&nbsp;&nbsp;
  <img width="250" height="450" alt="Music Player" src="https://github.com/user-attachments/assets/d4a22579-ae8a-46c2-a9f9-495fd220e2ff" />
</p>

---
## 🔮 Future Enhancements

 🎵 Add playlist creation & management <br>
 🌐 Enable online music streaming support <br>
 🔊 Implement equalizer & sound effects <br>
 🎨 Improve UI with RecyclerView & Material Design <br>
 💾 Add favorite songs & history tracking  

---

## 🎯 Learning Outcomes
<p align="left">
✅ Android app development using Java & XML <br>
✅ Handling MediaPlayer API for audio playback <br>
✅ Implementing runtime permissions with Dexter <br>
✅ Designing UI with ConstraintLayout & LinearLayout <br>
✅ File handling and recursive search in external storage  
</p>


---

## 📜 License
This project is licensed under the MIT License – feel free to use and modify.

---
🧑‍💻 Developed
👤 Sandeep Gadi  
[![GitHub](https://img.shields.io/badge/GitHub-Sandyalgo-black?style=for-the-badge&logo=github)](https://github.com/Sandyalgo)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandeep%20Gadi-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/sandeepgadi/)  

---
