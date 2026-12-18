# Dekodowanie: źródło → dekoder (skrót)

Elementy: `sdrsrc` (źródła), `drm30demod` (DRM30 + DRM+, wtyczka `libgstdecdrm.so` z DecDRM),
`sdrdemod` (FM/AM/SSB), `sdrdenoise`, `dabplus` (DAB/DAB+).

```bash
export GST_PLUGIN_PATH=/ścieżka/DecDRM_plus/target/release:/ścieżka/gst-sdr-plugins/build
gst-inspect-1.0 sdrsrc drm30demod dabplus      # kontrola
```

Każdy przykład poniżej kończy się tak samo, więc skracam do `$OUT`:
`audioconvert ! audioresample ! autoaudiosink sync=false`

## 1. Co gdzie działa

| Dekoder | Pasmo | Wejście | Źródła |
|---|---|---|---|
| **DRM30** (A–D) | LF/MF/HF (<30 MHz) | I/Q lub IF, ≥ 12 kHz | Kiwi, RTL (direct sampling / upconverter), SpyServer, plik |
| **DRM+** (E) | VHF 30–174 MHz (np. 87,5–108) | I/Q ≥ 96 kS/s | RTL, SpyServer, plik |
| **FM / AM** | dowolne | I/Q ≥ 200 kS/s (FM) | RTL, SpyServer, plik, Kiwi (AM/SSB) |
| **DAB/DAB+** | VHF III (kanały 5A–13F) | I/Q 2,048 MS/s | RTL (tcp/usb), SpyServer (jeśli daje 2,048 MS/s), plik |

## 2. Źródła `sdrsrc` (wszystkie wersje)

| Źródło | String |
|---|---|
| KiwiSDR | `sdrsrc mode=kiwi host=HOST port=8073 frequency=9570000 sample-rate=12000 kiwi-low-cut=-5000 kiwi-high-cut=5000` |
| rtl_tcp (lokalny/zdalny) | `sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=F sample-rate=240000` (aliasy: `rtl`, `rtl-sdr`) |
| RTL-SDR przez USB | `sdrsrc mode=usb frequency=F sample-rate=240000` |
| SpyServer | `sdrsrc mode=spy host=HOST port=5555 frequency=F sample-rate=192000` (aliasy: `spyserver`, `spy-sdr`) |
| plik `rtl_sdr` (u8 I/Q) | `sdrsrc mode=file location=cap.u8 format=u8 sample-rate=SR` |
| plik float32 I/Q | `sdrsrc mode=file location=cap.cf32 format=f32 sample-rate=SR` |
| WAV (I/Q stereo lub IF mono) | `filesrc location=x.wav ! wavparse ! audioconvert` |
| surowy PCM | `filesrc location=x.raw ! rawaudioparse format=pcm pcm-format=s16le sample-rate=SR num-channels=2 ! audioconvert` |

Wspólne: `gain=…`, `auto-gain=true`, `direct-sampling=0|1|2` (RTL, HF), `loop=true` / `realtime=false` (plik).
Opcjonalny drugi Kiwi: `kiwi2-host=… kiwi2-port=…`.

## 3. DRM30 (modes A–D)

```bash
# Kiwi
gst-launch-1.0 -e sdrsrc mode=kiwi host=pb8w.proxy.kiwisdr.com port=8073 frequency=9570000 sample-rate=12000 kiwi-low-cut=-5000 kiwi-high-cut=5000 ! queue ! drm30demod service=0 ! $OUT
# RTL-SDR (tcp), krótkie fale, direct sampling (spróbuj 1 i 2); working-rate=48000 oszczędza CPU
gst-launch-1.0 -e sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=9570000 sample-rate=240000 direct-sampling=2 ! queue ! drm30demod working-rate=48000 ! $OUT
# SpyServer
gst-launch-1.0 -e sdrsrc mode=spy host=HOST port=5555 frequency=14400000 sample-rate=192000 ! queue ! drm30demod working-rate=48000 ! $OUT
# nagranie I/Q (float32, 12 kHz)
gst-launch-1.0 -e sdrsrc mode=file location=drm.cf32 format=f32 sample-rate=12000 ! drm30demod ! $OUT
# nagranie IF (rzeczywisty sygnał, np. WAV mono 12/24/48 kHz)
gst-launch-1.0 -e filesrc location=if.wav ! wavparse ! audioconvert ! drm30demod input-format=real ! $OUT
# plik → WAV bez zegara (konwersja)
gst-launch-1.0 -e sdrsrc mode=file location=drm.cf32 format=f32 sample-rate=12000 realtime=false ! drm30demod paced=false ! audioconvert ! wavenc ! filesink location=out.wav
```

## 4. DRM+ (mode E)

```bash
# RTL-SDR (tcp) w paśmie II, I/Q ≥ 96 kS/s
gst-launch-1.0 -e sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=FREQ_HZ sample-rate=240000 ! queue ! drm30demod drm-plus=true ! $OUT
# RTL-SDR USB lokalnie
gst-launch-1.0 -e sdrsrc mode=usb frequency=FREQ_HZ sample-rate=240000 ! queue ! drm30demod drm-plus=true ! $OUT
# SpyServer
gst-launch-1.0 -e sdrsrc mode=spy host=HOST port=5555 frequency=FREQ_HZ sample-rate=192000 ! queue ! drm30demod drm-plus=true ! $OUT
# plik I/Q 192 kHz (WAV float, 2 kanały)
gst-launch-1.0 -e filesrc location=drmplus.wav ! wavparse ! audioconvert ! drm30demod ! $OUT
```

`drm-plus=true` przypina tryb E (szybszy lock); bez niego odbiornik szuka sam. Kiwi (12 kHz) nie nadaje się do DRM+.

## 5. FM, AM, DAB+

```bash
# FM stereo (RTL tcp)
gst-launch-1.0 -e sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=92000000 sample-rate=250000 auto-gain=true ! queue max-size-time=200000000 leaky=downstream ! sdrdemod mode=fm stereo=true tau=50 audio-rate=48000 ! sdrdenoise enabled=true ! $OUT
# AM
gst-launch-1.0 -e sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=720000 sample-rate=250000 gain=20 ! sdrdemod mode=am audio-rate=16000 audio-cutoff=4500 ! $OUT
# SSB z Kiwi (USB)
gst-launch-1.0 -e sdrsrc mode=kiwi host=HOST port=8073 frequency=14200000 sample-rate=12000 kiwi-low-cut=300 kiwi-high-cut=2700 ! sdrdemod mode=usb ! $OUT
# DAB+ (kanał 11A) przez rtl_tcp
gst-launch-1.0 -e sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=216928000 sample-rate=2048000 gain=0 ! queue max-size-time=500000000 leaky=downstream ! dabplus channel=11A auto-select=true ! $OUT
# skan usług DAB
gst-launch-1.0 sdrsrc mode=tcp host=127.0.0.1 port=1234 frequency=216928000 sample-rate=2048000 ! dabplus scan=true ! fakesink
```

## 6. Konsola DRM: co oznacza

`[DRM n/8]` = etap: 1 SYGNAŁ (jest widmo DRM) · 2 TRYB (A–E) · 3 RAMKA · 4 FAC · 5 LOCK · 6 SDC (lista usług) · 7 MSC · 8 AUDIO.
Utknięcie na 0–1: za słaby/źle wystrojony sygnał lub zły format wejścia (`input-format=iq|qi|real`).
Utknięcie na 2–4: za niski SNR / zła częstotliwość robocza. `[DRM ✗] UTRATA` = restart szukania, `[DRM !]` = bufor audio.
Ciszej: `console=false status-interval=0`. Szczegóły: `GST_DEBUG=drm30demod:5`.
Usługa: `service=0..3` (można zmieniać w trakcie), lista: właściwość `services-json`.

## 7. Co było sprawdzone
 ╰─λ gst-launch-1.0 \
           filesrc location="drm9570_2026-12-08_1905.f32" blocksize=8192 \
           ! 'application/x-raw,format=F32LE,channels=2,rate=12000,layout=interleaved' \
           ! drm30demod service=0 aac-decoder=0 \
           ! audioconvert \
           ! audioresample \
           ! autoaudiosink
Ustawianie potoku na PAUZOWANIE...
Potok jest PRZEWIJANY...
[DRM] DecDRM 0.7.0 · decdrmdemod0 · 12000 Hz × 2
[DRM 0/8] SZUKANIE t=   0.00s  start: wejście I/Q 12000 Hz × 2 → praca 48 kHz · szukam DRM30/DRM+ · resampling
[DRM 1/8] SYGNAŁ   t=   0.47s  sygnał DRM znaleziony: nośna DC 0.3 Hz
Rozprzestrzenianie opóźnień...
Potok jest PRZEWINIĘTY...
Ustawianie potoku na ODTWARZANIE...
Rozprzestrzenianie opóźnień...
New clock: GstPulseSinkClock
[DRM 2/8] TRYB     t=   0.51s  synchronizacja czasu: tryb odporności B (DRM30), symbol 26.67 ms
[DRM 3/8] RAMKA    t=   0.89s  wyrównanie ramki: Locked
[DRM 4/8] FAC      t=   1.34s  FAC poprawny (CRC OK) · B/10 kHz · FAC MER 16.3 dB
[DRM 5/8] LOCK     t=   1.75s  pełna synchronizacja · FAC MER 14.9 dB · SRO +0.00 Hz · Doppler 0.67 Hz · opóźnienie 0.82 ms
[DRM 6/8] SDC      t=   2.19s  SDC poprawny · usługi: [0] audio "SNR Tiganesti E1"
[DRM 7/8] MSC      t=   2.60s  ramki MSC: Qam16Sm · ochrona A 0 / B 1 · część A 0 B · przeplot Long
[DRM 8/8] AUDIO    t=   4.18s  dźwięk: AAC mono, 12 kHz · 12000 Hz · 1 kan. · usługa 0 "SNR Tiganesti E1"
[DRM stat] t=   5.01s etap 8/8 Locked B/10 kHz SNR 16.7 dB MER 16.1 dB · FAC 10/0 · SDC 3/0 · MSC 43% (7) · AU 15/0 · bufor 1.18s
[DRM stat] t=  10.02s etap 8/8 Locked B/10 kHz SNR 16.6 dB MER 18.0 dB · FAC 22/0 · SDC 7/0 · MSC 79% (19) · AU 75/0 · bufor 0.93s
[DRM stat] t=  15.04s etap 8/8 Locked B/10 kHz SNR 17.0 dB MER 17.7 dB · FAC 35/0 · SDC 11/0 · MSC 88% (32) · AU 140/0 · bufor 1.10s
[DRM stat] t=  20.05s etap 8/8 Locked B/10 kHz SNR 16.8 dB MER 17.9 dB · FAC 47/0 · SDC 15/0 · MSC 91% (44) · AU 200/0 · bufor 0.84s
[DRM stat] t=  25.06s etap 8/8 Locked B/10 kHz SNR 17.3 dB MER 12.3 dB · FAC 60/0 · SDC 20/0 · MSC 93% (57) · AU 265/0 · bufor 1.10s
[DRM stat] t=  30.08s etap 8/8 Locked B/10 kHz SNR 17.4 dB MER 19.5 dB · FAC 72/0 · SDC 24/0 · MSC 94% (69) · AU 325/0 · bufor 0.84s
[DRM stat] t=  35.09s etap 8/8 Locked B/10 kHz SNR 17.7 dB MER 14.6 dB · FAC 85/0 · SDC 28/0 · MSC 95% (82) · AU 390/0 · bufor 1.01s
[DRM stat] t=  40.11s etap 8/8 Locked B/10 kHz SNR 17.4 dB MER 14.0 dB · FAC 97/0 · SDC 32/0 · MSC 96% (94) · AU 450/0 · bufor 0.76s
[DRM stat] t=  45.11s etap 8/8 Locked B/10 kHz SNR 17.2 dB MER 19.4 dB · FAC 110/0 · SDC 36/0 · MSC 96% (107) · AU 515/0 · bufor 1.01s
[DRM stat] t=  50.13s etap 8/8 Locked B/10 kHz SNR 16.8 dB MER 13.4 dB · FAC 123/0 · SDC 40/0 · MSC 97% (119) · AU 575/0 · bufor 0.84s
[DRM stat] t=  55.14s etap 8/8 Locked B/10 kHz SNR 16.5 dB MER 13.2 dB · FAC 135/0 · SDC 45/0 · MSC 97% (132) · AU 640/0 · bufor 1.01s
[DRM stat] t=  60.16s etap 8/8 Locked B/10 kHz SNR 16.5 dB MER 16.8 dB · FAC 148/0 · SDC 49/0 · MSC 97% (144) · AU 700/0 · bufor 0.76s
[DRM stat] t=  65.17s etap 8/8 Locked B/10 kHz SNR 16.4 dB MER 15.0 dB · FAC 160/0 · SDC 53/0 · MSC 97% (157) · AU 765/0 · bufor 1.01s
[DRM stat] t=  70.18s etap 8/8 Locked B/10 kHz SNR 16.1 dB MER 15.5 dB · FAC 173/0 · SDC 57/0 · MSC 98% (170) · AU 830/0 · bufor 1.18s
[DRM stat] t=  75.20s etap 8/8 Locked B/10 kHz SNR 15.7 dB MER 12.4 dB · FAC 184/1 · SDC 61/0 · MSC 98% (182) · AU 890/0 · bufor 0.93s
[DRM stat] t=  80.21s etap 8/8 Locked B/10 kHz SNR 14.9 dB MER 12.9 dB · FAC 195/3 · SDC 65/1 · MSC 95% (195) · AU 930/25 · bufor 1.10s
[DRM stat] t=  85.22s etap 8/8 Locked B/10 kHz SNR 15.2 dB MER 19.1 dB · FAC 207/3 · SDC 69/1 · MSC 95% (207) · AU 985/30 · bufor 0.93s
[DRM stat] t=  90.24s etap 8/8 Locked B/10 kHz SNR 15.7 dB MER 18.8 dB · FAC 220/3 · SDC 73/1 · MSC 95% (220) · AU 1050/30 · bufor 1.10s
[DRM stat] t=  95.25s etap 8/8 Locked B/10 kHz SNR 15.5 dB MER 13.7 dB · FAC 232/3 · SDC 77/1 · MSC 94% (232) · AU 1102/38 · bufor 0.84s
[DRM stat] t= 100.27s etap 8/8 Locked B/10 kHz SNR 15.9 dB MER 19.4 dB · FAC 245/3 · SDC 81/1 · MSC 94% (245) · AU 1166/39 · bufor 1.01s
[DRM stat] t= 105.27s etap 8/8 Locked B/10 kHz SNR 15.7 dB MER 16.9 dB · FAC 257/3 · SDC 84/2 · MSC 93% (257) · AU 1214/51 · bufor 0.84s
[DRM stat] t= 110.29s etap 8/8 Locked B/10 kHz SNR 15.6 dB MER 18.1 dB · FAC 270/3 · SDC 89/2 · MSC 93% (270) · AU 1274/56 · bufor 1.01s
[DRM stat] t= 115.30s etap 8/8 Locked B/10 kHz SNR 15.4 dB MER 17.3 dB · FAC 282/4 · SDC 93/2 · MSC 92% (282) · AU 1314/76 · bufor 0.84s
[DRM stat] t= 120.32s etap 8/8 Locked B/10 kHz SNR 15.8 dB MER 20.0 dB · FAC 294/4 · SDC 97/2 · MSC 92% (295) · AU 1379/76 · bufor 1.01s
[DRM stat] t= 125.33s etap 8/8 Locked B/10 kHz SNR 16.3 dB MER 19.9 dB · FAC 307/4 · SDC 101/2 · MSC 93% (307) · AU 1439/76 · bufor 0.84s
[DRM stat] t= 130.34s etap 8/8 Locked B/10 kHz SNR 16.4 dB MER 16.4 dB · FAC 319/4 · SDC 105/2 · MSC 93% (320) · AU 1504/76 · bufor 1.01s
[DRM stat] t= 135.36s etap 8/8 Locked B/10 kHz SNR 16.2 dB MER 16.0 dB · FAC 332/4 · SDC 109/2 · MSC 93% (333) · AU 1569/76 · bufor 1.18s
[DRM stat] t= 140.37s etap 8/8 Locked B/10 kHz SNR 16.4 dB MER 19.7 dB · FAC 344/4 · SDC 114/2 · MSC 93% (345) · AU 1629/76 · bufor 0.93s
[DRM stat] t= 145.38s etap 8/8 Locked B/10 kHz SNR 16.7 dB MER 17.9 dB · FAC 357/4 · SDC 118/2 · MSC 94% (358) · AU 1694/76 · bufor 1.18s
[DRM stat] t= 150.40s etap 8/8 Locked B/10 kHz SNR 16.5 dB MER 15.4 dB · FAC 369/4 · SDC 122/2 · MSC 94% (370) · AU 1754/76 · bufor 0.93s
^Chandling interrupt.
Przerwanie: Zatrzymywanie potoku...
Execution ended after 0:02:29.785848176
Ustawianie potoku na NULL...
Zwalnianie potoku...

