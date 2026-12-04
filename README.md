# STM32 FSM · Timer Kesmesi · Flash (NVM) Yönetimi

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-F103C8T6-03234B?logo=stmicroelectronics&logoColor=white)
![HAL](https://img.shields.io/badge/STM32-HAL-blue)

**BSM313 Gömülü Sistemler — Ödev 3.** STM32F103C8T6 üzerinde bloklamayan (non-blocking) bir LED kontrol sistemi: yanıp sönme sayısı butonla ayarlanır, **Flash belleğe kalıcı olarak yazılır** ve güç kesilse bile korunur.

*Non-blocking LED controller on STM32F103: a finite state machine driven by a TIM2 interrupt, button-adjustable blink count persisted to on-chip Flash, plus a factory-reset on cold boot.*

## Özellikler
- **Sonlu Durum Makinesi (FSM):** `BLINK_ON → BLINK_OFF → WAIT` durumları TIM2 kesme servis rutininde işletilir; ana döngü hiç bloklanmaz.
- **Donanım zamanlayıcısı:** TIM2, Prescaler = 7199, ARR = 9999 → 72 MHz / 7200 / 10000 = **1 Hz** kesme.
- **Kalıcı bellek (NVM):** Yanıp sönme sayısı (4–7) Flash'ın son sayfasına (`0x0800FC00`, sayfa 63) yazılır; açılışta okunur ve sınır kontrolünden geçirilir.
- **Debounce:** Yükselen kenar algılama + 50 ms gecikme ile mekanik buton titreşimi filtrelenir.
- **Fabrika ayarı:** Açılışta PA0 butonu **3 sn** basılı tutulursa değer 4'e sıfırlanır.

## Durum Diyagramı
```
            ┌────────────┐  1 s   ┌─────────────┐
   ┌──────▶ │ BLINK_ON   │ ─────▶ │ BLINK_OFF   │
   │        └────────────┘        └─────┬───────┘
   │              ▲   current < count   │
   │              └─────────────────────┤
   │                                    │ current == count
   │        ┌────────────┐              ▼
   └─────── │   WAIT     │ ◀────────────┘
     5 s    └────────────┘
```

## Pin Haritası
| Pin | Görev |
|---|---|
| PC13 | Durum LED'i (active-low) |
| PA0 | Buton (sayaç artırma / fabrika ayarı) |
| PA1 | Lojik 0'da sabit çıkış |

## Dosyalar
- `main.c` — FSM, TIM2 ISR, Flash yazma/okuma ve buton mantığı (STM32CubeMX projesine eklenir)

## Çalıştırma
1. STM32CubeIDE'de STM32F103C8Tx için yeni proje oluşturun (PC13 çıkış, PA0/PA1 GPIO, TIM2 kesmesi aktif).
2. `main.c` dosyasını `Core/Src/main.c` ile değiştirin.
3. Derleyip ST-Link ile yükleyin.

---
Ahmet Furkan SAV · 23010310064 · Bartın Üniversitesi Bilgisayar Mühendisliği
