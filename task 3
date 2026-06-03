from midiutil import MIDIFile
import random

music = MIDIFile(1)

track = 0
time = 0

music.addTrackName(track, time, "AI Music")
music.addTempo(track, time, 120)

notes = [60, 62, 64, 65, 67, 69, 71, 72]

for i in range(20):
    pitch = random.choice(notes)
    duration = 1
    volume = 100

    music.addNote(track, 0, pitch, time, duration, volume)
    time += 1

with open("ai_music.mid", "wb") as output_file:
    music.writeFile(output_file)

print("Music file generated successfully!")