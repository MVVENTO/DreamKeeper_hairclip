# 🌙 AGENT 003 — LUCID DREAM EDITION

### A Wearable-Inspired Lucid Dream Reality-Check Interface

\<pre>
╔══════════════════════════════════════╗
║           CLASSIFIED FILE            ║
║                                      ║
║              AGENT 003               ║
║          LUCID DREAM DIVISION        ║
║                                      ║
║       STATUS: DREAM PROTOCOL         ║
║       CLEARANCE: RESTRICTED          ║
╚══════════════════════════════════════╝
\</pre>

**AGENT 003** is an interactive lucid-dream-inspired interface built using the **Waveshare ESP32-S3 Touch AMOLED 1.64 V1.1**, LVGL 8.x, and the original Waveshare display drivers.

Designed as a miniature digital dream companion, the project guides users through a sequence of seven interactive screens featuring reality checks, a classified dream scanner, dream incubation affirmations, and a playful pink animated cat.

The objective is to build a habit of questioning reality while awake, potentially making reality-check routines easier to remember during dreams.

**Mission:** Question reality. Recognize the dream. Become the observer.

---

## ✨ Features

- 🐱 Animated pink cat dream companion.
- 👁️ Blinking eye animations.
- ✋ Finger-counting reality check.
- 🕒 Clock-based reality check.
- 📖 Text repetition reality check.
- 🟢 Classified dream scanner with animated scanning indicator.
- 💗 Dream incubation affirmations.
- 🔠 Giant letter A visual prompt.
- ⏰ Automatic two-hour reality-check reminder.
- 👆 Capacitive touchscreen navigation.
- 🎨 Custom LVGL graphics and interface.
- ⚡ ESP32-S3 embedded implementation.

## 🛠️ Hardware

**Main hardware:**

- Waveshare ESP32-S3 Touch AMOLED 1.64 V1.1.
- ESP32-S3 microcontroller.
- AMOLED touchscreen display.
- FT3168 capacitive touch controller.

**Additional requirements:**

- USB connection for programming and power.
- Computer with Arduino IDE.

No external sensors, SD card, or wireless connection are required for the current implementation.

## 💻 Software & Libraries

| Library / Component | Purpose                          |
| ------------------- | -------------------------------- |
| Arduino framework   | Embedded application development |
| LVGL 8.x            | Graphics and user interface      |
| lcd_bsp.h           | Waveshare LCD board support      |
| FT3168              | Capacitive touchscreen interface |
| math.h              | Scanner animation calculations   |

**Important:** Use the original Waveshare driver files compatible with the AMOLED display and LVGL 8.x.

## 📁 Project Structure

Suggested project organization:

```text
AGENT_003_LUCID_DREAM/
│
├── AGENT_003_LUCID_DREAM.ino
│
├── lcd_bsp.cpp
├── lcd_bsp.h
│
├── FT3168.cpp
├── FT3168.h
│
└── README.md
```

The `agent003_ui_begin()` function is the entry point for initializing the interface from the Waveshare display application.

## 🎮 The Seven Dream Screens

The interface contains seven interactive screens. Each screen represents a different reality-check or dream-awareness prompt.

### 00 — Pink Cat: Dream Companion

\<pre>        /\     /\       /  \\\_\_\_/  \      |  ●     ●  |      |     ♡     |       \\\_\_\_\_\_\_\_\_\_/         AGENT 003     DREAM COMPANION    QUESTION REALITY \</pre>

The starting screen introduces the pink cat, the visual identity of Agent 003.

Features:

- Custom-drawn pink cat.
- Animated blinking eyes.
- Pink and pastel color palette.
- Interactive touchscreen entry.

**Purpose:** Establish the dream-companion identity and encourage the user to begin questioning their surroundings.

### 01 — Count Your Fingers

\<pre>
&#x20;      REALITY CHECK

&#x20;           01
&#x20;           02
&#x20;           03

&#x20;      COUNT YOUR
&#x20;        FINGERS
\</pre>

A classic reality-check prompt.

Look at your hands and count your fingers. Consider whether your hands appear normal and consistent.

**Purpose:** Encourage a repeatable observation habit that can also be practiced during dreams.

### 02 — Look At The Clock

\<pre>            LOOK            AT THE            CLOCK \</pre>

A time-based reality-check prompt.

Look at a clock, look away, and look again. Observe whether the displayed time remains consistent.

**Purpose:** Encourage attention to inconsistencies in dream environments.

### 03 — Read This Twice

\<pre>            READ             THIS            TWICE \</pre>

A text-based reality check.

Read a piece of text, look away, and read it again. Notice whether the words remain stable.

**Purpose:** Encourage awareness of unusual or inconsistent dream details.

### 04 — Classified Dream Scanner

\<pre>        CLASSIFIED        DREAM SCANNER             ◎         ◎  ●  ◎          SCANNING...      SUBJECT: AGENT 003 \</pre>

The classified scanner introduces a science-fiction-inspired dream analysis interface.

Features:

- Three concentric scanning rings.
- Animated green scanning indicator.
- Rotating scan position.
- Classified subject identification.

The scanner uses mathematical calculations to animate the scanning dot around a circular path.

**Purpose:** Add an interactive fantasy element to the reality-check experience.

### 05 — Dream Incubation

\<pre>
&#x20;      DREAM INCUBATION

&#x20;        NEXT TIME

&#x20;        I DREAM...

&#x20;        I WILL KNOW

&#x20;       I'M DREAMING
\</pre>

An affirmation screen designed to reinforce dream-awareness intentions.

The user is presented with a simple statement:

**"Next time I dream, I will know I'm dreaming."**

This is inspired by the concept of prospective memory and dream incubation.

### 06 — Giant Letter A

\<pre>
&#x20;            /\\
&#x20;           /  \\
&#x20;          /    \\
&#x20;         /\_\_\_\_\_\_\\
\</pre>

A minimalist visual prompt consisting of a large pink letter A.

The letter is rendered using LVGL line objects.

It serves as the final screen in the interactive sequence.

---

## 👆 Touchscreen Navigation

The interface uses capacitive touchscreen input through the FT3168 driver.

| Action               | Result                            |
| -------------------- | --------------------------------- |
| Tap Pink Cat         | Advance to finger-counting screen |
| Tap Finger Check     | Advance to clock screen           |
| Tap Clock            | Advance to reading screen         |
| Tap Read This Twice  | Open classified scanner           |
| Tap Scanner          | Open dream incubation             |
| Tap Dream Incubation | Open Giant A                      |
| Tap Giant A          | Return to Pink Cat                |

The screens cycle continuously through all seven modes.

## ⏰ Two-Hour Reality-Check Reminder

AGENT 003 includes an automatic two-hour reminder timer.

The reminder is configured using an LVGL timer:

```cpp
lv_timer_create(
    reminder_tick,
    7200000UL,
    NULL
);
```

`7200000` milliseconds equals two hours.

When the timer expires:

1. The reminder flag is activated.
2. The interface switches to the finger-counting reality-check screen.
3. A reminder message is printed to Serial Monitor.

Serial output:

```text
REALITY CHECK REMINDER
```

The reminder repeats every two hours while the device remains powered and the LVGL timer continues running.

**Note:** This is an elapsed-time reminder, not a real-time clock or calendar alarm. It resets when the device restarts.

## 🎨 Visual Design

AGENT 003 uses a soft cyberpunk and dreamcore-inspired visual language.

**Color palette:**

| Color      | Hexadecimal | Application        |
| ---------- | ----------- | ------------------ |
| Black      | `#000000`   | Background         |
| White      | `#FFFFFF`   | Text               |
| Pink       | `#FF69C5`   | Cat and highlights |
| Light Pink | `#FFD1EB`   | Secondary accents  |
| Green      | `#00FF88`   | Scanner            |
| Purple     | `#B987FF`   | Reading prompt     |
| Gray       | `#999999`   | Navigation labels  |

The interface is intentionally minimalist, with large text, high-contrast elements, and simple geometric graphics.

## 🧠 Technical Implementation

The project demonstrates several embedded development concepts:

- ESP32-S3 microcontroller programming.
- LVGL 8.x user interface development.
- Capacitive touchscreen interaction.
- Event-driven screen navigation.
- Animated graphical objects.
- Mathematical animation using sine and cosine.
- LVGL timer-based scheduling.
- Custom graphical components.
- State-based interface architecture.

**Application states:**

| Mode | Screen             |
| ---- | ------------------ |
| 0    | Pink Cat           |
| 1    | Count Your Fingers |
| 2    | Look At The Clock  |
| 3    | Read This Twice    |
| 4    | Classified Scanner |
| 5    | Dream Incubation   |
| 6    | Giant A            |

## ⚙️ Installation & Setup

### 1. Install Arduino IDE

Download and install the Arduino IDE.

### 2. Configure ESP32 Support

Install the Espressif ESP32 board package using Boards Manager.

Select the appropriate Waveshare ESP32-S3 board configuration.

### 3. Install LVGL

Install LVGL 8.x through the Arduino Library Manager or the official LVGL distribution.

Ensure the LVGL configuration matches the original Waveshare driver setup.

### 4. Add Waveshare Drivers

Include the original compatible driver files:

- `lcd_bsp.h`
- `lcd_bsp.cpp`
- `FT3168.h`
- `FT3168.cpp`

### 5. Configure the Display

Verify that the Waveshare board support package initializes the AMOLED display and LVGL correctly.

### 6. Upload

1. Connect the Waveshare ESP32-S3 AMOLED display.
2. Select the correct ESP32-S3 board.
3. Select the USB/serial port.
4. Compile and upload the project.

Open Serial Monitor at **115200 baud**.

Expected initialization messages:

```text
AGENT 003 STARTING
DISPLAY INITIALIZED
AGENT 003 UI READY
```

## 🔧 Troubleshooting

**Display does not initialize**

- Verify the original Waveshare LCD driver files.
- Check the board configuration.
- Confirm LVGL compatibility.
- Verify display initialization.

**Touchscreen does not respond**

- Check FT3168 driver compatibility.
- Verify touchscreen initialization.
- Confirm the Waveshare touch controller configuration.

**Compilation errors involving LVGL fonts**

- Verify LVGL 8.x is installed.
- Check the font configuration in `lv_conf.h`.
- Ensure the required Montserrat fonts are enabled.

**Animation does not work**

- Verify that LVGL timers are running.
- Confirm that the LVGL task handler is being called by the Waveshare application.
- Check that screen objects are valid before updating them.

## 🚀 Future Development

Potential enhancements for future AGENT 003 releases:

- Animated dream companion expressions.
- Additional reality-check mini-games.
- Custom sound effects and audio prompts.
- Haptic feedback.
- Configurable reminder intervals.
- Persistent settings.
- Dream journal interface.
- More elaborate classified scanner animations.
- Customizable dream affirmations.
- Additional interactive dream-awareness tools.

## ⚠️ Disclaimer

AGENT 003 is an experimental interactive art and technology project inspired by lucid dreaming, dream incubation, and reality-check practices.

It is not a medical device or a scientifically validated method for inducing lucid dreams. The reminders are intended as creative prompts for personal awareness and experimentation.

## 💗 Credits

**Project:** AGENT 003 — LUCID DREAM EDITION
**Platform:** Waveshare ESP32-S3 Touch AMOLED 1.64 V1.1
**Framework:** Arduino + LVGL 8.x
**Touch Controller:** FT3168

Created as an exploration of embedded systems, interactive technology, dream-inspired interfaces, and digital art.

---

\<pre>
╔══════════════════════════════════════╗
║                                      ║
║             AGENT 003                ║
║                                      ║
║        REALITY IS UNCONFIRMED        ║
║                                      ║
║          QUESTION EVERYTHING         ║
║                                      ║
║           END OF FILE                ║
╚══════════════════════════════════════╝
\</pre>

**WAKE UP, AGENT.** 🌙
