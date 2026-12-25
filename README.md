# 8-Bit LFSR Retro Sound Effect & White Noise Generator

A breadboard-based hardware audio synthesizer built using an 8-bit Linear Feedback Shift Register (LFSR) to generate pseudo-random white noise and retro arcade-style sound effects. 
## Hardware & Bill of Materials (BOM)

| Component | Part Number / Spec | Role |
| :--- | :--- | :--- |
| **Shift Register** | `74F164APC` | 8-bit serial-in, parallel-out shift register forming the core LFSR |
| **XOR Gate** | `74HC86` | Computes the linear feedback bit from selected register taps |
| **Timer / Clock** | `NE555` | Generates the square-wave clock signal driving the shift register |
| **Audio Amplifier** | `LM386` | Amplifies the raw digital/filtered output to drive a speaker |
| **Voltage Regulator** | `L7805CV` | Provides a regulated 5V DC rail for the logic ICs |
| **Triggers** | 4x Push Buttons | Four-button trigger bank for manual control and sound effects |
| **Passives & Misc** | Resistors, Capacitors, Breadboard, Jumper Wires, Speaker | Timing network, decoupling, DC blocking, and prototyping |

## How It Works

1. **Power Regulation (`L7805CV`)**
   Steps down the input supply to a stable 5V DC rail required by the TTL/CMOS logic ICs.

2. **Clock Generation (`NE555`)**
   Configured as an astable multivibrator to supply the clock pulse to the `74F164APC`. Varying the clock frequency shifts the pitch and texture of the generated noise.

3. **Pseudo-Random Sequence Generation (`74F164APC` + `74HC86`)**
   - On each rising clock edge, the register shifts all 8 bits forward.
   - Selected output taps are fed into the `74HC86` XOR gate, and the result loops back into the serial input.
   - The output pin toggles in a repeating, seemingly random pattern that produces audible white noise.
   - *(Note: Seed the register with at least one `1`—an all-zeros state locks a standard XOR LFSR.)*

4. **User Input (4-Button Trigger Bank)**
   Allows interactive triggering and variation of the sound effects during operation.

5. **Audio Output (`LM386`)**
   Buffers and amplifies the weak logic-level waveform to a speaker-level signal.

6. **Authors**
   Abhiram,
   Akshay,
   Mariyam,
   Mayukha,


   
    

