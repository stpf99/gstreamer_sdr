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

Przetestowane: DRM30 z Kiwi (lokalny serwer + nagranie), plik f32 i u8, WAV I/Q, surowy s16be, real IF 48 kHz i 192 kHz;
DRM+ z I/Q 192 i 240 kS/s (sygnał z `decdrm tx`). **Nie testowane na żywo:** rtl_tcp/USB/SpyServer (strumień z prawdziwego SDR),
FM/AM/DAB+ (kod bez zmian względem poprzedniej wersji).
