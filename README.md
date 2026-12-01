# Altima ECU Reader

An Android app for the **2013 Nissan Altima 2.5 SV (QR25DE engine, CVT)** that reads the car's ECU through a **KONNWEI Bluetooth OBD-II scanner** (ELM327-compatible).

## What it does

| Tab | What you get |
|---|---|
| **Connect** | Lists paired Bluetooth devices (KONNWEI shown first), connects, resets the scanner and selects the Altima's protocol (ISO 15765-4 CAN 11-bit 500 kbaud), with automatic fallback. |
| **Live data** | Every Mode 01 parameter your ECU supports, refreshed about once a second: rpm, speed, coolant / intake / ambient temperature, load, throttle and pedal positions, MAF, manifold and barometric pressure, ignition timing, short and long fuel trims, A/F and O2 sensors, catalyst temperature, EVAP, fuel level, module voltage, run time and more. Coolant, fuel trims and voltage are colour-coded. Battery voltage is read at the adapter. |
| **CSV recording** | Records all live values to `Downloads/AltimaECU/AltimaECU_<date>.csv`, which you can open in Excel. Useful for capturing a cold start. |
| **Fault codes** | Stored, pending and permanent codes from the **engine (ECM)** and **CVT (TCM)**, with descriptions, readiness monitors and freeze-frame data. Valve-timing / timing-chain codes (P0011, P0016, P0017…) are flagged. Clearing codes is supported, with a warning. |
| **Health check** | Quick automated check: check-engine light, codes, charging voltage, coolant temperature / thermostat, fuel trims (lean/rich), warm idle speed and readiness monitors. |
| **ECU info** | VIN, ECU names, calibration IDs, protocol and the list of supported parameters. |
| **Console** | Advanced: send raw ELM327 / OBD commands (for example `ATRV`, `010C`, `ATSH7E1`). |

The app needs **no internet** and collects no data. It reads standard OBD-II (SAE J1979) data, which is the "complete ECU reading" available to any scan tool through the OBD port. Nissan dealer-only data (Nissan CONSULT, for example CVT fluid temperature, injector learning or ECU reprogramming) is **not** included, because those requests are not public. The Console tab lets advanced users try them.

---

## Get the APK – Option A: free cloud build on GitHub (no PC software needed)

You can do this from a phone browser, but a PC is easier.

1. Create a free account at **github.com** and sign in.
2. Click **+ → New repository**. Name it `AltimaECU`, choose **Public** (Actions are free and unlimited for public repositories) and click **Create repository**.
3. Click **uploading an existing file**. Unzip `AltimaECU.zip` on your PC and **drag all the files and folders inside the `AltimaECU` folder** into the page. Click **Commit changes**.
4. Check that the `.github/workflows/build-apk.yml` file was uploaded; some browsers skip folders that start with a dot. If it is missing:
   - open the **Actions** tab → **set up a workflow yourself**,
   - name the file `build-apk.yml`,
   - paste the contents of `.github/workflows/build-apk.yml` from the zip,
   - click **Commit changes**.
5. Open the **Actions** tab. The **Build APK** job starts by itself and takes about 4–6 minutes. A green tick means it worked.
6. Go to the repository's main page → **Releases** (right-hand side) → open the latest **Altima ECU – build N** → download **AltimaECU.apk**. This link works directly from your phone.

## Get the APK – Option B: Android Studio (Windows / Mac)

1. Install **Android Studio** (free) from developer.android.com.
2. **File → Open** → choose the unzipped `AltimaECU` folder. Wait for the Gradle sync to finish; it downloads what it needs the first time.
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. Click **locate** in the pop-up. The APK is at `app/build/outputs/apk/debug/app-debug.apk`.

## Install on the phone

1. Copy or download the APK to the phone and tap it.
2. If Android asks, allow **Install unknown apps** for your browser or file manager, then tap **Install**. Google Play Protect may warn that the app is from an unknown developer; tap **Install anyway**.
3. Android 8 or newer is required.

## Use

1. Plug the KONNWEI scanner into the OBD-II socket (under the dashboard on the driver's side). Switch the ignition **ON** or start the engine, and press the scanner's button.
2. In Android **Settings → Bluetooth**, pair **KONNWEI** (PIN `1234` or `0000` if asked). You only need to do this once.
3. Open **Altima ECU** → **Connect**, allow the *Nearby devices* permission and tap the KONNWEI device.
4. Use **Live data**, **Fault codes** and **Health check**. For the health check, the engine should be running and fully warm (about 10 minutes of driving).

### Recording a cold start (for the start-up noise)
1. After the car has been off overnight, connect with the ignition ON.
2. Go to **Live data**, tap **Start recording to CSV**, then start the engine.
3. Keep recording for about 2 minutes, then tap **Stop recording**. The CSV shows rpm, coolant temperature, timing advance, fuel trims and voltage second by second.
4. Check **Fault codes** afterwards for P0011 / P0016 / P0017, which point to valve timing or the timing chain.

## Safety
- Do not operate the phone while driving. Mount it, or let a passenger use it.
- Clear codes only with the **engine off and ignition on**. Clearing codes erases freeze-frame data and readiness monitors, and does not fix the fault.
- Unplug the scanner when you are not using it, as its manual advises; it can drain the battery.

## Troubleshooting
| Problem | Fix |
|---|---|
| KONNWEI not listed | Pair it first in Android Bluetooth settings, then tap **Refresh paired devices**. |
| "Could not connect" | Turn on the ignition, press the scanner button, close other OBD apps (Car Scanner, Torque) and turn Bluetooth off and on. |
| Connected but no data | The ignition must be ON. Try again after starting the engine. |
| Some parameters show "–" | The ECU did not answer that request this time. Only supported parameters are listed. |

## Technical notes
- Plain Java with the Android framework only; no third-party libraries. minSdk 26, targetSdk 34.
- Bluetooth Classic SPP (UUID `00001101-0000-1000-8000-00805F9B34FB`), with fallbacks for ELM327 clones.
- ISO-TP multi-frame reassembly per ECU header (7E8 engine, 7E9 CVT), so VIN and long code lists decode correctly.
- PID formulas follow SAE J1979; codes are decoded per SAE J2012.
