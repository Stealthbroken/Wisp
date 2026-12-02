<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&height=300&color=gradient&section=header&reversal=false&text=Wisp&textBg=false&fontSize=78&fontAlign=50&fontAlignY=40&rotate=0&strokeWidth=0&desc=Wireless+Intelligent+Scenic+Practicals&descSize=20&descAlign=50&descAlignY=60"  />
<p>
 
> *An open-source wireless lighting platform for theatrical and scenic applications.* 
 

## **Overview**
 
Wisp is a low-cost, modular wireless lighting system designed to integrate illuminated props and scenic elements into existing theatrical lighting infrastructure.
 
Using ESP32-based controllers, Wisp utilizes the Art-Net protocol to control RGB+CCT fixtures wirelessly without relying on Wi-Fi infrastructure or proprietary Wireless DMX hardware.
 

## **Problem**
 
Existing solutions to wirelessly control practical lights using DMX cost hundreds of dollars per fixture, plus a large upfront fee for a receiver. Wisp was devised as an alternative, coming in at under roughly $50.00 USD per WISP Node and WISP Bridge.
 

## **System Architecture**
 
WISP is devised of three main components.
 

| Component | Description |
| --------- | ----------- |
| WISP Bridge | Responsible for transmitting instructions; stays near your console or when added, repeaters near stage. |
| Wisp Node | Receives wireless data and controls five-channel LED outputs |
| Wisp Studio | Configuring and discovering devices, diagnosing, and managing WISP Nodes. |

```mermaid
flowchart TD
    A[Lighting Console] -->|Art-Net / Ethernet| B[WISP Bridge]
    S[WISP Studio] <-->|Configuration and telemetry| B
    B -->|ESP-NOW| C[WISP Node 01]
    B -->|ESP-NOW| D[WISP Node 02]
    B -->|ESP-NOW| E[WISP Node 03]
    C --> F[RGB+CCT Bulb]
    D --> G[Scenic Lighting]
    E --> H[Battery-powered Prop]
