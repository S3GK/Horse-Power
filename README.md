# Horse Power

A horse-race betting party game. One big screen hosts, everyone else joins from their phone by scanning the QR code. All bets are play money.

## Play

You need a computer with Ruby (it comes with macOS) and phones on the same Wi-Fi. There is nothing to install and it works without the internet.

1. Download `degen_downs.rb` and `horse_power_voice.dat` (the race announcer) into the same folder.
2. In Terminal, run `ruby ~/Downloads/degen_downs.rb`
3. Open http://localhost:8000/host on the big screen.
4. Players scan the code to join.

Up to 8 players. The first to join can move the game on from their phone.

## Play with someone who isn't in the room

1. On the big screen, click **Scan to join**. A six-figure PIN shows under the code.
2. Your friend opens **https://s3gk.github.io/horse-power/** and types the PIN.
3. On a computer they can show the big screen. Its code then lets their phone join too. On a phone they go straight to picking a horse and betting.

Keep the game open on the host computer. Both ends need the internet for this. The two browsers connect directly to each other, introduced by the free public [PeerJS](https://peerjs.com) server, so some locked-down networks and VPNs may block it.

## Music

No songs are included. Put your own MP3s in the same folder as the game:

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
