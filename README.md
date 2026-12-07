# turkish-uav-simulator
# LOOK FOR NEW RELEASE / RELEASEDEN İNDİRİN DOSYA ORADA
Turkish UAV Simulator: Kurulum gerektirmeyen web tabanlı 3D İHA/SİHA simülatörü. Bayraktar TB2 ve Kızılelma platformları, görev hedefleri, WASD/fare ve gerçek RC kumanda (Gamepad API) desteği sunar.
<img width="1372" height="657" alt="Ekran Resmi 2026-12-07 18 43 00" src="https://github.com/user-attachments/assets/8f002a59-5a5f-44f4-9dce-3eb3a93d7f8f" />
<img width="1379" height="661" alt="Ekran Resmi 2026-12-07 18 42 27" src="https://github.com/user-attachments/assets/e9fd1c12-28da-409d-9fbc-e3d8299e7d47" />
[README.md](https://github.com/user-attachments/files/35989770/README.md)
<img width="1359" height="651" alt="Ekran Resmi 2026-12-07 18 43 25" src="https://github.com/user-attachments/assets/65579255-48d1-4e44-a398-9a81850d2c83" />

# Turkish UAV Flight Simulator (Educational)

Browser-based 3D simulator for a fictional twin-boom, high-wing, pusher-propeller fixed-wing UAV ("Kirpi-X"), inspired by the general look of Turkish UAV platforms. For education and civilian aviation training only. No weapons, targeting or combat features.

## Data sources (read this first)

| Feature | Source today |
|---|---|
| Aircraft position, attitude, speeds, vertical speed | SIMULATED by the built-in educational flight model (`frontend/src/simulation/engine/flightModel.ts`) |
| Battery, engine, GPS, wind | SIMULATED |
| Flight events (liftoff, stall, touchdown, crash, engine failure) | SIMULATED |
| Hedefler, kara araçları, mermi, füze, patlamalar | SIMULATED (fiktif eğitim nesneleri) |
| Binalar ve bina çarpışması | SIMULATED (fiktif şehir dokusu) |
| Askerler | SIMULATED (fiktif eğitim figürleri) |
| PX4 SITL / Gazebo / MAVLink | NOT IMPLEMENTED. Planned for Milestone 3 through a FastAPI backend. The UI shows "PX4 SITL: NOT CONNECTED". |

Every telemetry sample carries a `source` field. The flight model is a simplified point-mass model with kinematic attitude, not a high-fidelity or real-aircraft model. Aircraft parameters are fictional.

## Run locally

Requires Node 18+.

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173
npm test         # unit tests (Vitest)
npm run build    # typecheck + production build
```

## Controls

Keyboard (smoothed; surfaces return to centre on release):

| Key | Action |
|---|---|
| W / S | Pitch nose down / up |
| A / D (or Left / Right) | Roll left / right |
| Q / E | Yaw |
| Shift / Ctrl (or Up / Down) | Throttle up / down, gradual 0-100% |
| B | Wheel brake |
| C | Cycle camera: chase, nose camera, gimbal EO/IR, free orbit |
| P / R | Pause / restart |

Mouse (Pointer Lock, click the viewport; Esc or right click releases):
- Chase and nose camera: virtual joystick. X = roll, Y = pitch. A reticle shows deflection, which slowly recentres.
- Gimbal camera: movement pans/tilts the EO/IR camera, wheel zooms 1-20x. Flight stays on keyboard or gamepad.
- Free orbit camera: normal orbit mouse, no pointer lock.

Gamepad / RC transmitter (HTML5 Gamepad API, Mode 2, 5% deadzone):
- Axis 0 yaw, axis 1 throttle, axis 2 roll, axis 3 pitch.
- While a pad is connected and enabled it is the only flight source (keyboard and mouse flight input is ignored). A checkbox in the left panel disables it.
- Safety: throttle stays at 0% until the throttle stick has been seen at its lowest position.
- Some browsers only report a pad after a stick or button is moved.

Takeoff: select "Takeoff Practice", hold Shift to full throttle, pull S gently at about 25 m/s, release once climbing. Safe touchdown needs sink under 4 m/s and bank under 20 degrees.

## Araç menüsü ve KızılElma

- Açılışta **Araç Seçimi** menüsü gelir. **M** tuşu, sol paneldeki "Araç seçimi / menü" düğmesi veya ESC ile tekrar açılır; menü açıkken simülasyon duraklar, ESC veya "DEVAM" ile kaldığı yerden sürer.
- **Bayraktar TB2**: 500 top, 4 güdümlü füze, 9 derece kilit konisi, 1,6 s kilit süresi.
- **KızılElma**: kısıtlama yok, baştan seçilebilir. 1000 top, 6 güdümlü, 4 süpersonik, 4 uçaksavar; 30 derece koni ve **otomatik kilit** (anında kilitlenir).
- Mühimmat tuşları: **F** güdümlü, **G** süpersonik, **H** uçaksavar. Uçaksavar yalnızca hava hedeflerini kilitler.
- Sağ altta **Mühimmat** paneli: TOP / GÜDÜMLÜ / SÜPERSONİK / UÇAKSAVAR düğmeleri tıklanabilir; her düğme hangi tuşa bağlı olduğunu ve kalan mühimmatı gösterir.
- En iyi puan `localStorage` içinde `uav-sim-best-score` anahtarında tutulur.

## Kontrol kaybı

- VNE aşılırsa (TB2 95 m/s, KızılElma 210 m/s) veya yüksek hızda 80 dereceden fazla yatış yapılırsa kontrol kaybedilir.
- 3,5 saniye boyunca girdiler yok sayılır, uçak yalpalanıp irtifa kaybeder. Sonra toparlanır ve 6 saniye koruma süresi başlar.
- Olay kaydına `Kontrol kaybı` ve `Kontrol yeniden sağlandı` düşer.

## Binalar, çarpışma ve SIGNAL LOST

- Şehir dokusu: 34 bina, dört bölgede. Pist koridoru (|x| < 170, z -950..750) boş bırakılır, iniş/kalkış ve alçak geçiş mümkün kalır.
- Uçak bir binaya çarparsa patlar, `SIGNAL LOST` ekranı çıkar ve uçuş durur. **R** ile yeniden doğulur (mermi 500, füze 4, skor 0).
- Sert iniş ve yüksek yatışla yere çarpma da aynı ekranı verir.
- Hedef, araç veya hava aracı yok edilince kısa bir "çıt" onay sesi çalar.

## Kilit sistemi

- Füze kilidi artık kademeli: nişanı bir hedefte tutunca kilit 1,6 saniyede dolar.
- Dolarken "dıt dıt dıt" tık sesi hızlanır, dolunca uzun "dııııt" sesi çalar. Kilit koparsa alçalan ton duyulur.
- HUD'da `KİLİT %xx` ve ilerleme çubuğu, kilit tamamlanınca `KİLİT HAVA` / `KİLİT KARA` yazar.
- Kilit tamamlanmadan atılan füze güdümsüz (balistik) gider.

## Hedef eğitimi, mühimmat, ses ve modeller

- **Hedef Eğitimi** senaryosu (varsayılan): havada rastgele uçan 6 hedef, yerde gezinen 5 kara aracı (tank, kamyon, zırhlı araç) ve devriye gezen 8 asker. Hepsi fiktif eğitim nesnesi.
- Hedefler, araçlar ve askerler soluk çevreye karşı sıcak sarı-beyaz tonlarda çizilir (termal izlenimi).
- **Top:** Sol tık (basılı tut) veya Space. Şarjör **500 mermi** (KızılElma 1000), bitince ateş kesilir ve HUD "TÜKENDİ" yazar. Kara aracı 4 isabetle, hava hedefi 1 isabetle yıkılır.
- **Füze:** F tuşu, **4 adet**. Nişan çizgisine en yakın canlı hedefe otomatik kilitlenir (9 derece koni, 4500 m). Kilit varsa güdümlü, yoksa balistik gider. 30 m çapında patlama alanı. HUD'da "KİLİT" ve kalan füze sayısı görünür.
- **Mühimmat yenileme:** R senaryoyu yeniden başlatır; mermi 500 (KızılElma 1000), füze 4 olur.
- **Ses** (**N** ile aç/kapat): motor/pervane, rüzgar, top, isabet, füze fırlatma, patlama, yere çarpma, iniş, çakılma ve stall uyarısı. Tarayıcıda üretilir, dosya gerekmez. İlk tuş/tıklamadan sonra başlar.
- **Modeller:** `frontend/public/models/tb2.glb` yüklü. Sol panelde "Bayraktar TB2 (kullanıcı modeli)" seçilir. Dosya yoksa Kirpi-X gösterilir ve panel bunu söyler. Ölçek/yön `src/aircraft/tb2.ts` (şu an ölçek 12, model 1 birim normalize edilmiş).
- Üst barda FPS ve simülasyon hızı (1.00x = gerçek zaman) gösterilir.

## Scenarios

Ground inspection, takeoff practice, stable cruise, landing practice, emergency landing (engine failure at 5 s).

## Architecture

```
frontend/src
  config/       simulation constants and defaults
  aircraft/     AircraftDefinition contract, registry, Kirpi-X definition, procedural 3D model
  simulation/   engine (flight model), scenarios, keyboard controls
  telemetry/    sample types and simulated-sample builder (PX4 source slots in here)
  rendering/    Three.js scene (react-three-fiber), world, camera rigs
  dashboard/    top bar, aircraft/scenario panel, telemetry panel, event panel
  store/        Zustand state
```

## Yayınlama (publish)

Statik site olarak yayınlanır; sunucu tarafı gerekmez.

```bash
cd frontend
npm run build      # dist/ klasörü üretir
npm run preview    # üretimi yerelde dener
```

- **Netlify**: `dist` klasörünü https://app.netlify.com/drop adresine sürükleyin. Ya da `npm i -g netlify-cli && netlify deploy --prod --dir=dist`.
- **Vercel**: `npm i -g vercel && vercel --prod`, framework "Vite", output `dist`.
- **GitHub Pages**: `dist` içeriğini `gh-pages` dalına atın. `vite.config.ts` içinde `base: './'` olduğu için alt dizinde de çalışır.
- **Aynı ağdaki cihazlar**: `npm run dev -- --host` ve terminalde yazan ağ adresini açın.

`dist` içindeki `models/*.glb` dosyaları da kopyalanır; modellerin yayında görünmesi için `public/models` klasörünün build'e dahil olduğundan emin olun (Vite otomatik kopyalar).

## Roadmap

- M1 (done): architecture, working browser simulator, procedural UAV, simulated flight model, basic dashboard, unit tests.
- M2: model polish (gear animation, GLB loading), environment.
- M3: FastAPI + WebSocket + MAVLink; PX4 SITL only when actually reachable.
- M4: full dashboard, instruments, timeline.
- M5: recording, analysis page, CSV/JSON export, SQLite.
- M6: broader tests, screenshots, deployment.

## Known limitations (M1)

- No recording, analysis page or export yet.
- Flat terrain with no terrain collision beyond the ground plane.
- Takeoff and flight handling were verified by unit tests and one browser load; they have not been hands-on flown in the browser by the author.
