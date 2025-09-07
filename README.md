# 🎶 MP3 to Arduino Buzzer Code Converter

This repository provides a step-by-step guide on how to convert **any MP3 song** into **Arduino buzzer code** so it can be played on a piezo buzzer using `tone()` and `pitches.h`.


## 📦 Tools You’ll Need
- **[Mp3Juice](https://www.mp3juices.cc/)** – Download any MP3 from YouTube or other sources.  
- **MP3 → MIDI Converter** – Convert MP3 into MIDI format (e.g., [Convertio](https://convertio.co/mp3-midi/), [BearAudio](https://www.bearaudiotool.com/mp3-to-midi)).  
- **[BitMidi](https://bitmidi.com/)** – (Optional) Download existing MIDI files directly.  
- **[Midi2ArduinoTone](https://www.hackster.io/philbowles/midi2arduinotone-1f92a7)** – Convert `.midi` files into Arduino arrays (`melody[]` + `durations[]`).  


## ⚙️ Conversion Workflow
1. **Download the Song (MP3)** → Use Mp3Juice to download your chosen song.  
2. **Convert MP3 to MIDI** → Upload the MP3 to an online MP3→MIDI converter and download the `.midi` file.  
3. **(Optional) Get MIDI Directly** → If the song exists on BitMidi, download it directly for better results.  
4. **Convert MIDI to Arduino Code** → Use Midi2ArduinoTone to generate Arduino-compatible arrays.  
5. **Upload to Arduino** → Copy the generated arrays (`melody[]` and `durations[]`) into your Arduino sketch, connect your piezo buzzer to a digital pin (e.g., 3 or 9), and upload the code.  


## 💡 Tips
- MIDI works best when the file is **monophonic** (one note at a time).  
- Complex songs may require manual editing.  
- Piezo buzzers have a limited sound range, so don’t expect full-quality music.  


## 🚀 Quick Summary
🎧 **Download MP3** → Mp3Juice → 🎼 **Convert to MIDI** → MP3toMIDI / BitMidi → 🔄 **Convert to Arduino** → Midi2ArduinoTone → 🔊 **Upload & Play on Arduino**
