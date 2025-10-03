# Ludwig Black Cortex
Kit de bateria para [drumgizmo](https://drumgizmo.org/wiki/doku.php?id=start) usando amostras de audio do [tchackpoum](https://www.tchackpoum.com/). 

Demonstração no [Youtube](https://www.youtube.com/watch?time_continue=37&v=KRnmregWpho&embeds_referring_euri=https%3A%2F%2Fwww.tchackpoum.com%2F&source_ve_path=Mjg2NjY)

## Sobre o Kit
- Grosse Caisse 22" X 14"
- Caisse Claire 13" X 6,5"
- Toms 12" X 8" - 13" X 9" - 14" X 10"
- Floor toms 16" X 16" - 18" X 18"
- Cymbales Istanbul, Zildjian et Sabian
- Peaux toms, floor toms et grosse caisse: Remo Control Sound Clear
- Peau caisse claire: Remo Control Sound Emperor coated

## Canais
 1. Kick In
 2. Kick Out
 3. Snare Top
 4. Snare Bot
 5. Hihat
 6. Tom 1
 7. Tom 2
 8. Tom 3
 9. Floortom 1
10. Floortom 2
11. Overhead L
12. Overhead R

## MIDINoteNames
Arquivo `Midimap.txt`
```txt
# MIDI note/CC name map
59 Ride Edge
57 Crash 2
53 Ride Bell
51 Ride Bow
49 Crash 1
48 Tom 1
47 Tom 2
46 Hihat Open
45 Tom 3
44 Hihat Pedal
43 Floortom 1
42 Hihat Closed
41 Floortom 2
40 Snare Edge
39 Snare Rimshot
38 Snare Center
37 Snare Sidestick
36 Kick
35 Kick
```

## Observações

- Audios originais por; [tchackpoum](https://www.tchackpoum.com/).
- precisei normalizar os audio usando `ffmpeg`.
- Abaixo um tabela mostrando quais audios foram modificados.

Áudios            | Ajuste
------------------|-------
Crash 1           | -9dB
Crash 2           | -12dB
Ride              | +6dB
Hihat Open full   | -6dB
Hihat Closed edge | -6dB
Tom 1             | -3dB
Tom 2             | -3dB
Tom 3             | -3dB
Floortom 1        | -3dB
Floortom 2        | -3dB
Snare sidestick   | -9dB
Snare rimshot     | +3dB

