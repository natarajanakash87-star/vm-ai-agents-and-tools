# 🎵 AI Music Generator using Python

A simple AI-inspired music generation project built with **Python** and the **MIDIUtil** library. The program creates a random melody by selecting notes from a musical scale and saves the output as a MIDI (`.mid`) file that can be played using any MIDI-compatible software or digital audio workstation (DAW).

---

# 📌 Features

* 🎼 Automatically generates random melodies
* 🎹 Uses MIDI format for easy playback
* ⚡ Lightweight and easy to understand
* 🎵 Configurable tempo and note duration
* 🐍 Implemented entirely in Python

---

# 🛠️ Technologies Used

* Python 3.x
* MIDIUtil
* Random Module

---

# 📂 Project Structure

```text
AI-Music-Generator/
│── ai_music_generator.py
│── ai_music.mid
│── README.md
│── requirements.txt
```

---

# 📥 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Music-Generator.git
cd AI-Music-Generator
```

## 2. Install Dependencies

```bash
pip install midiutil
```

or

```bash
pip install -r requirements.txt
```

---

# ▶️ Usage

Run the Python script:

```bash
python ai_music_generator.py
```

After execution, the program generates:

```text
ai_music.mid
```

Console Output:

```text
Music file generated successfully!
```

---

# ⚙️ How It Works

1. Creates a new MIDI file with one track.
2. Sets the track name and tempo (120 BPM).
3. Defines a musical scale using MIDI note values.
4. Randomly selects notes from the scale.
5. Adds each note to the MIDI sequence.
6. Writes the generated melody to `ai_music.mid`.

---

# 🎹 Musical Notes Used

| MIDI Value | Note |
| ---------- | ---- |
| 60         | C4   |
| 62         | D4   |
| 64         | E4   |
| 65         | F4   |
| 67         | G4   |
| 69         | A4   |
| 71         | B4   |
| 72         | C5   |

These notes form the **C Major Scale**, producing pleasant and harmonious melodies.

---

# 📋 Code Highlights

* Uses `random.choice()` to select notes.
* Sets a fixed duration of **1 beat** for each note.
* Maintains a volume level of **100**.
* Generates **20 random notes** in sequence.

---

# 📦 Dependencies

```text
midiutil
```

Install with:

```bash
pip install midiutil
```

---

# 🚀 Future Improvements

* 🎼 AI/ML-based melody generation
* 🥁 Add drum and percussion tracks
* 🎹 Multiple instruments
* 🎵 Chord progression support
* 🎚️ Adjustable tempo and key signature
* 🎧 Export to WAV or MP3
* 🤖 Deep learning integration for music composition

---

# 📸 Example Workflow

```text
Start
   │
   ▼
Create MIDI File
   │
   ▼
Set Tempo (120 BPM)
   │
   ▼
Choose Random Notes
   │
   ▼
Add Notes to Track
   │
   ▼
Save as ai_music.mid
   │
   ▼
End
```

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Akash N**

* 🎓 B.E. Computer Science and Engineering (AI)
* Chennai Institute of Technology
* 💡 Interested in Artificial Intelligence, Music Generation, and Python Development

⭐ If you like this project, consider giving it a **Star** on GitHub!
