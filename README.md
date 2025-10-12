# Ludwig Black Cortex
Kit de bateria para [drumgizmo](https://drumgizmo.org/wiki/doku.php?id=start) usando amostras de audio do [tchackpoum](https://www.tchackpoum.com/). 

Demonstração no ReaSamploMatic5000: [Youtube](https://www.youtube.com/watch?time_continue=37&v=KRnmregWpho&embeds_referring_euri=https%3A%2F%2Fwww.tchackpoum.com%2F&source_ve_path=Mjg2NjY) *(original)*

Demonstração no Drumgizmo: [YouTube](https://youtu.be/jIvPhUZRNZs?si=xa_qMiezaxl9aixl)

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

Audios originais por; [tchackpoum](https://www.tchackpoum.com/).
precisei normalizar os audio usando `ffmpeg`.

- script.sh
```bash
#!/bin/bash

GAIN=$1
LIST=$2

if [ -z "$GAIN" ] || [ -z "$LIST" ]; then
    echo "Uso: $0 <ganho em dB> <arquivo_lista.txt>"
    exit 1
fi

while IFS= read -r file
do
    if [ -f "$file" ]; then
        tmp="tmp_$$.${file##*.}"
        ffmpeg -y -i "$file" -af "volume=${GAIN}dB" "$tmp"
        mv -f "$tmp" "$file"
        echo "Processado e substituído: $file"
    else
        echo "Arquivo não encontrado: $file"
    fi
done < "$LIST"
```
- arquivo.txt (com a linsta dos arquivos de audio)
```txt
audio 1.wav
audio 2.wav
audio 3.wav
audio 4.wav
audio 5.wav
```
- exemplo de uso:
```bash
./normalize.sh +6 arquivos.txt
```

Abaixo um tabela mostrando quais audios foram modificados.

Áudios modificados               | Ajuste
---------------------------------|-------
Sabian edge                      | -9dB
Sabian 16 edge                   | -12dB
Ride Istanbul agop sigature bell | +6dB
Ride Istanbul agop sigature bow  | +6dB
Ride Istanbul agop sigature edge | +6dB
Black cortex HH full op edg      | -6dB
Black cortex HH clo edg          | -6dB
Black cortex Tom 12v2 ctr        | -3dB
Black cortex Tom 13v2 ctr        | -3dB
Black cortex Tom 14 v2 ctr       | -3dB
Black cortex Floor tom 18 v2 ctr | -3dB
Black cortex Floor tom 1 v2      | -3dB
Black cortex snare side stick    | -9dB
BlackCortex Vers2 Snare rimshot  | +3dB

