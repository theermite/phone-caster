# Phone Caster

**Show your Android phone on your Windows PC, and control it with the mouse.** Over Wi-Fi or a cable. Free.

🇫🇷 [Lire cette page en français](README.md)

## ⬇️ [Download Phone Caster for Windows](https://github.com/theermite/phone-caster/releases/download/v0.10.0/PhoneCaster-Setup-0.10.0.exe)

Version 0.10.0 · about 135 MB · Windows 10 or 11 (64-bit)

![Phone Caster ready to show the phone](images/3-pret-en.png)

## 1. Install on the PC

1. **Click the download link** above.
2. Your browser may say this file is not commonly downloaded: choose **Keep**.
3. **Open** `PhoneCaster-Setup-0.10.0.exe` from your Downloads.
4. If a blue "Windows protected your PC" window appears: click **More info**, then **Run anyway**.
5. Pick the setup language, click **Next**, then **Install**. No administrator password is needed.

> These two warnings appear because the app has no paid publisher certificate. Only download it from this page.

## 2. First launch: one click

The app follows the Windows language (French or English). The flag button at the top changes it.

Phone Caster needs two free tools. Click **Install both**: it does the rest.

![One-click install of the two tools](images/1-outils-en.png)

## 3. Prepare the phone (once)

Menu names vary a little between phone brands.

1. On the phone, open **Settings → About phone**.
2. Tap **Build number** 7 times, until "You are now a developer" shows.
3. A new menu appears: **Developer options**.

Then choose how to connect the phone.

### 📶 Wireless (Android 11 or newer)

On your first connection, Phone Caster shows these steps on screen. The **Connection guide** button opens them again.

![The first connection guide](images/5-guide-en.png)

1. Put the phone and the PC on **the same Wi-Fi**.
2. In Developer options, turn on **Wireless debugging**.
3. Tap the words "Wireless debugging", then **Pair device with pairing code**. Keep that screen open.
4. In Phone Caster, click **Pair this phone**, then type the 6-digit code shown on the phone.

![Button to pair the phone](images/2-relier-en.png)

If Windows asks to allow network access, accept it for private networks.

### 🔌 With a cable

1. In Developer options, turn on **USB debugging**.
2. Plug the phone into the PC.
3. On the phone, accept **Allow USB debugging**.

## 4. Go

Click **Show my phone**. A window opens with your phone's screen.

The **Simple** view shows the essentials. The **Full** view opens every setting: quality, sound, recording, screen off.

![All settings](images/4-reglages-en.png)

## Trouble?

| What you see | What to do |
|---|---|
| No phone found | Check debugging is on and the Wi-Fi is the same. Then click **Search**. |
| The phone waits for your approval | Look at its screen and accept. |
| Wireless does not work | Try a cable. |
| Anything else | [Report it here](https://github.com/theermite/phone-caster/issues) (a GitHub account is needed). |

## Good to know

- Debugging gives control of your phone. Turn it on only on a network you trust, and off when you no longer need it.
- On opening, the app checks GitHub for a newer version. Nothing is installed without your click.
- To uninstall: Windows Settings → Apps → Phone Caster → Uninstall.
- Phone Caster builds on [scrcpy](https://github.com/Genymobile/scrcpy), by Genymobile.

---

*Made by The Ermite, assisted by Takumi (AI). AI-generated text. Images: screen captures of the app, with a fictitious phone.*
<!-- Iptc4xmpExt:DigitalSourceType text=trainedAlgorithmicMedia images=screenCapture -->
