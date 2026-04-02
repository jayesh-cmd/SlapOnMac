# SlapOnMac 👋💻

Turn your MacBook's menu bar into a hardware impact detector! SlapOnMac runs invisibly in the background, reading data directly from your M-series MacBook's internal accelerometer.

When you physically tap, bump, or slap the bottom/side of your MacBook, it instantly triggers a custom sound effect.

### 📥 How to Install

1. Download the latest `SlapOnMac.dmg` from the Releases page.
2. Open the DMG and drag **SlapOnMac** directly into your **Applications** folder.
3. **Important:** Because this app interacts intimately with the native M-series hardware sensor and isn't published on the Mac App Store, macOS may show an "Unidentified Developer" warning.
   - Simply **Right-Click** the `SlapOnMac` app in your Applications folder and click **Open**.
4. The app uses a native, highly power-efficient background daemon to read the hardware sensor. Upon first launch, you will be prompted for your Mac password once to install this background service.

### 🚀 How to Use

- Find the **👋** icon sitting right inside your Mac's top menu bar.
- Click it to see your lifetime slap-count.
- Click the **Gear Icon** to open Settings:
  - **Selected Voice:** Choose which character sound you want.
  - **Sensitivity:** Slide it higher if you want light taps to trigger the sound. Slide it lower if you only want real physical hits to trigger it.
  - **Volume Ceiling:** The app natively scales volume depending on how hard you hit your keyboard. Use this slider to cap the absolute maximum volume limit.

---

### ⚠️ CAUTION & DISCLAIMER

**USE ENTIRELY AT YOUR OWN RISK.**
This application encourages physical interaction with your expensive computer hardware. Slapping or hitting your MacBook too hard can cause internal damage to components, screen breakage, or logic board failure. 

**Do not strike the chassis excessively.** A light, firm tap with your fingertips next to the trackpad is more than enough to trigger the sensor. The creator is completely absolved of any and all liability for direct, indirect, incidental, or physical damage to your hardware. 

---

### ☕ Support the Developer

I spent a tremendous amount of caffeine and time reverse-engineering undocumented macOS HID sensors so we could all enjoy doing this. 

If this app made your day or made your friends laugh, you can directly drop me a token of appreciation:
- Check out the **🎙️ More Voices** page inside the Menu Bar popup to scan the support QR code directly on your phone! 
- *If you're reading this on GitHub, feel free to use the Sponsor button at the top of the repository.*
