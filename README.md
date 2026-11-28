# Holomessage 360° Studio

Holomessage is an open-source, portable holographic-style display using a circular screen and a reflective 360° cone to create the illusion of a floating image. The companion web app, Holomessage Studio, prepares videos, 3D models, and scientific simulations for the physical device.

**I are currently in Phase 1: Hardware Prototyping.** I am leading the software development (Base44/Web) and am looking for makers, engineers, and tinkerers to help prototype the physical build and firmware.

## 🛠️ Hardware Help Wanted
If you have experience with the ESP32 ecosystem, I need help proving the initial hardware assembly. 

**Target Hardware:**
* **Display/Controller:** Waveshare ESP32-S3 2.1-inch 480 × 480 Touch LCD
* **Audio:** MAX98357A I2S amplifier + 4Ω 3W miniature speaker
* **Optics:** 45° truncated cone made from 0.5-1mm PET/PETG and semi-transparent mirror film

**Current Hardware Milestones Needed:**
1. Pinning down the exact GPIO wiring for the MAX98357A amplifier and a physical multifunction push-button without conflicting with the Waveshare board's internal I2C/SD lines.
2. Creating a 3D-printable STL file for the base enclosure to hold the battery, board, and speaker.
3. Testing the optical clarity of different semi-transparent window films on the PETG cone.

## 📖 Documentation
Please read the [HOLOMESSAGE 2.0.pdf](HOLOMESSAGE%202.0.pdf) located in this repository for the complete project roadmap, optical dimensions, and firmware requirements.

## 🤝 How to Contribute
* **Hardware Builders:** If you get a prototype working, please share your wiring diagrams, code snippets, or photos in the **Discussions** tab!
* **3D Modellers:** Feel free to submit pull requests with STL files for the cone jigs or base enclosures.
