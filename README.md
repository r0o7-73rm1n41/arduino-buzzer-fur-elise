# 🎵 Arduino Buzzer - Fur Elise (Beethoven)

This Arduino project plays **Ludwig van Beethoven's "Für Elise"** using a passive buzzer. It demonstrates how to generate musical tones with an Arduino by defining note frequencies and durations.


## 🧰 What You Need

- Arduino board (Uno, Nano, etc.)
- Passive buzzer or speaker
- Jumper wires
- Breadboard (optional)


## 🔌 Circuit Setup

| Arduino Pin | Connect To       |
|-------------|------------------|
| D8          | Buzzer (+ pin)   |
| GND         | Buzzer (- pin)   |

> You can change the pin by modifying the `buzzer` variable in the `.ino` file.


## 📁 Files

- `fur_elise.ino` – The full Arduino sketch that plays the song.
- `README.md` – Project documentation (you’re reading it!).


## 🎼 Song Details

- Title: **Für Elise**
- Composer: Ludwig van Beethoven
- Tempo: 80 BPM (adjustable)
- Song format: Array of note-frequency and duration pairs
- Memory optimized using `PROGMEM` to store melody data in flash memory.


## 🛠️ How It Works

1. Each note is defined with its frequency in Hz (using `#define` macros).
2. Notes are stored in an array, alternating with durations (e.g., quarter notes, dotted eighths).
3. The `tone()` function generates the sound.
4. Notes are played at 90% of their full duration for slight separation between tones.


## 🚀 Upload Instructions

1. Open the `fur_elise.ino` file in the Arduino IDE.
2. Connect your Arduino board.
3. Select the correct board and port from the **Tools** menu.
4. Click **Upload**.
5. Listen to Beethoven 🎶


## ⚙️ Customization

- **Change Tempo:**  
  Modify the value of `int tempo = 80;` to speed up or slow down the music.

- **Change Output Pin:**  
  Change the value of `int buzzer = 8;` to use a different digital pin.
  

## 📜 License

This project is released under the [MIT License](LICENSE).


## 🙏 Credits

- Music: Ludwig van Beethoven – *Für Elise*
- Melody transcription reference: [MuseScore Sheet](https://musescore.com/user/28149610/scores/5281944)


### ✨ Star this repo if you liked it!

