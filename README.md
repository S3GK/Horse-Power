# Horse Power

A horse-race betting party game. One big screen hosts, everyone else joins from their phone by scanning the QR code. All bets are play money.

## Play

You need a computer with Ruby (it comes with macOS) and phones on the same Wi-Fi. There is nothing to install and it works without the internet.

1. Download `degen_downs.rb`, `horse_power_voice.dat` (the race announcer) and `horse_power_intro_landing.mp3` (the music) into the same folder.
2. In Terminal, run `ruby ~/Downloads/degen_downs.rb`
3. Open http://localhost:8000/host on the big screen.
4. Click **Join with QR or PIN**. Players scan the code to join.

Up to 8 players. The first to join can move the game on from their phone.

## Play on the web

Open **https://s3gk.github.io/HorsePower/**. Nothing to install, but everyone needs the internet.

1. One person clicks **Start a game**, then **Join with QR or PIN** to show the code and the six-figure PIN.
2. Everyone else scans the code, or opens the same page and types the PIN. On a computer they can show the big screen too; on a phone they pick a horse and bet.

A game started with `degen_downs.rb` has a PIN too, so friends elsewhere can join it the same way. Keep the screen that started the game open: it runs the game for everyone. Browsers connect directly to each other, introduced by the free public [PeerJS](https://peerjs.com) server, so some locked-down networks and VPNs may block it. It plays Lux et Bellum; **Use your own music** on that page swaps in a song of yours, kept in your browser only.

## Music

The opening screens play *Lux et Bellum* by Sean (`horse_power_intro_landing.mp3`). Keep it in the same folder as the game. To use your own MP3s instead, replace that file, or delete it and add any of these:

| File name | Plays on |
| --- | --- |
| `horse_power_intro_landing.mp3` | Every opening screen, in place of all the songs below |
| `horse_power_intro.mp3`, `horse_power_intro_2.mp3`, … | Kentucky Derby and Desert |
| `horse_power_intro_city.mp3`, `horse_power_intro_city_2.mp3`, … | City |
| `horse_power_intro_desert.mp3`, `horse_power_intro_desert_2.mp3`, … | Dunes |
| `horse_power_intro_forest.mp3`, `horse_power_intro_forest_2.mp3`, … | Forest |

If a track has no songs, a trumpet call plays instead. The Forest just has the sound of its campfire.

## Hidden settings

On the opening screen, click the red diamond on the third flag from the left. Left alone for two minutes, the opening screen moves on to another terrain; that can be turned off there too.

## Announcer

The announcer is an AI-generated voice, made with [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice). Its model is licensed CC BY-NC, so `horse_power_voice.dat` is for non-commercial use only. The game runs without it, silently.

## Credits

Long-distance play uses [PeerJS](https://github.com/peers/peerjs), MIT licence.
