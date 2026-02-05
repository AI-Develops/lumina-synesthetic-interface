# Lumina: The Synesthetic Interface

![License](https://img.shields.io/badge/license-MIT-blue.svg) ![WebGL](https://img.shields.io/badge/WebGL-2.0-red) ![Status](https://img.shields.io/badge/status-experimental-orange)

## 🌌 Overview

**Lumina** is not just a website; it is a digital instrument. It explores the relationship between visual chaos and harmonic order. Built to push the boundaries of browser performance, Lumina utilizes the GPU for heavy-lifting physics simulations while managing a concurrent audio synthesis engine on the main thread.

The goal was to create an interface that feels biological rather than mechanical—where animations are not timeline-based, but algorithmic and emergent.

## 🛠 Tech Stack

-   **Core Framework:** Next.js 14 (App Router)
-   **Language:** TypeScript
-   **3D / WebGL:** React Three Fiber (R3F) & Three.js
-   **Shaders:** Custom GLSL (Vertex & Fragment)
-   **Audio:** Tone.js (Web Audio API wrapper)
-   **State Management:** Zustand (Transient updates for 60fps performance)
-   **Styling:** Tailwind CSS + Framer Motion

## 🚀 Key Features & Technical Deep Dive

### 1. The Fluid Solver (GLSL)
Instead of using pre-rendered videos or simple particle systems, Lumina implements a simplified Navier-Stokes fluid simulation directly in a Fragment Shader.
-   **Technique:** We use a technique called "Ping-Pong Buffering." We swap between two frame buffer objects (FBOs) every render cycle.
-   **Why:** This allows the output of the previous frame (velocity and dye density) to be fed into the input of the current frame, creating a persistent, smoking fluid effect that trails the mouse.

### 2. Audio-Visual Binding
The visual state drives the audio, not the other way around.
-   As the fluid density increases in specific screen quadrants, hooks in the `useFrame` loop trigger Tone.js synthesizers.
-   **The Result:** Moving the mouse quickly creates "bright" high-frequency sounds; slow movements create deep, ambient bass drones.

### 3. Glassmorphism UI
The UI floats above the WebGL canvas using advanced CSS `backdrop-filter: blur()`. To ensure accessibility, the text contrast dynamically adjusts based on the luminance of the WebGL background behind it.

## 📦 Installation & Local Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/lumina-synesthetic-interface.git
    cd lumina-synesthetic-interface
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    # or
    pnpm install
    ```

3.  **Start the development server:**
    ```bash
    npm run dev
    ```

4.  **Open the interface:**
    Visit `http://localhost:3000` to begin the experience.

---

*Designed and developed as a "Limitless" challenge experiment.*
