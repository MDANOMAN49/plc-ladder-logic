# Traffic Light Controller — Allen-Bradley CompactLogix L16ER (EET 2410 Lab 5)

6-phase intersection traffic light controller built with **Studio 5000** ladder logic on an **Allen-Bradley CompactLogix L16ER** PLC and powered by a **Siemens SITOP 24VDC** power supply.

## Files
- [Lab Report & Ladder Logic (PDF)](docs/traffic-light-lab-report.pdf)
- [Hardware Demo Video (MP4)](https://github.com/user-attachments/assets/b7533120-7598-44ed-bc98-1146ba600fca

https://github.com/user-attachments/assets/7971686d-11b1-4100-b7d7-808dc4cf7889
## Highlights
- **6 Cascading Timers (`Phase_Timer1`–`Phase_Timer6`):** Uses `.TT` (Timer Timing) bits in parallel branches to drive outputs directly without complex latching routines.
- **Continuous Loop Fix:** Placed an `XIO Phase_Timer6.DN` contact in front of `Phase_Timer1` so the sequence resets cleanly after Phase 6 instead of freezing.
- **Intersection Safety:** Keeps opposing directions (`EW_Red`, `NS_Red`, `NS_Turn_Red`) interlocked across all North/South and East/West phases.

## I/O Map
| Address | Tag | Description |
| :--- | :--- | :--- |
| `Local:1:0.Data.0`–`2` | `NS_Green`, `NS_Yellow`, `NS_Red` | North/South straight lights |
| `Local:1:0.Data.3`–`5` | `NS_Turn_Green`, `NS_Turn_Yellow`, `NS_Turn_Red` | North/South left-turn lights |
| `Local:1:0.Data.6`–`8` | `EW_Green`, `EW_Yellow`, `EW_Red` | East/West straight lights |
```[cite: 5, 6, 7, 11, 12]

<ElicitationsGroup message="If you run into any issues uploading:">
  <Elicitation label="Video over 10 MB" query="My video_1.mp4 is over GitHub's 10 MB limit. How can I shrink it quickly?"/>
  <Elicitation label="Use Git CLI instead" query="Give me the exact Git CLI commands to push traffic-light-controller to plc-ladder-logic-projects."/>
</ElicitationsGroup>
