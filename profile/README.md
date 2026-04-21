> [!WARNING]
> This project is deprecated and no longer maintained.

# DevLights

DevLights is a smart home LED strip system built for developers. Powered by the **WS2812B** chip, it gives you precise, programmatic control over your LED strips — from a phone, desktop, or directly via API.

## Overview

The project consists of three main components:

| Component                   | Tech Stack      | Description                                                 |
| --------------------------- | --------------- | ----------------------------------------------------------- |
| **Backend**                 | NestJS, MongoDB | REST API server that manages devices, scenes, and schedules |
| **Mobile App**              | React Native    | Smartphone application for easy mobile control              |
| **Desktop App**             | Electron        | Control your LED strips from your desktop                   |
| **Hardware Implementation** | C++             | Controlling the WS2812B LED strip using an ESP8266          |
