# Hardware Variations Across QIDI Printers

QIDI continuously improves their printers - which is great! However, they don't update version numbers when hardware changes. This means your QIDI printer likely has unique hardware combinations that differ from other "identical" models.

**This is why creating a backup of your exact system configuration is critical before installing FreeDi.**

## Why This Matters

FreeDi cannot provide a one-size-fits-all configuration because:

- **Silent revisions**: QIDI releases multiple batches with hardware changes but identical model names and version labels
- **Widespread variations**: Differences exist in mechanics, print beds, probes, toolheads, stepper drivers, mainboards, and more
- **Inconsistent labeling**: Even mainboards with the same label (e.g., "X-6 V1.0") can have different components and wiring

Without your backup, you may lack critical information needed to configure your specific hardware correctly.

## Real-World Example

Below are two mainboards, both labeled **"X-6 V1.0"** - yet they have fundamentally different fan configurations:

<table>
  <tr>
    <td>User's Mainboard (hypdal) - labeled "X-6 V1.0"</td>
    <td>User's Mainboard (hypdal) - FAN2 Port</td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/39a2e324-1952-414e-8569-157eab68da2a" alt="X-6 V1.0 hypdal" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/332e6c45-1245-4425-8b89-7e3d3f1d454d" alt="Fan2 controllable" width="300"/></td>
  </tr>
  <tr>
    <td>My Mainboard - labeled "X-6 V1.0"</td>
    <td>My Mainboard - "Always On" Fan at Same Location</td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/968618d5-bccc-44e4-9031-ac14d640b2a1" alt="X-6 V1.0 My Mainboard" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/3d91d49a-56ab-486f-bfc2-bc72a1e40a4c" alt="Always On Fan" width="300"/></td>
  </tr>
</table>

**Key difference**: One board has a controllable FAN2 port, the other has an "always on" fan. Same label, completely different behavior. More details in [GitHub Issue #8](https://github.com/Phil1988/FreeDi/issues/8).

## Known Variations Include

- First batch: Different mechanics, print bed designs, and probe types
- Later batches: Updated toolheads and stepper drivers  
- Mainboards: Multiple revisions labeled "X-4 V1.0" and "X-6 V1.0" with internal differences
- And likely more variations we haven't discovered yet or that QIDI will introduce in future production runs

**Bottom line**: Your backup is your safety net. It ensures you can always reference your exact hardware configuration and revert if needed.

---

## Next Step:
**[Creating a Backup](https://github.com/Phil1988/FreeDi/wiki/Creating-a-backup)** ← Start here to protect your system
