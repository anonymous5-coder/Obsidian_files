You are running in Termux with ADB access (at localhost:5555) and shared storage permissions enabled.
Perform a READ-ONLY, NON-DESTRUCTIVE network and telephony diagnostic audit on the connected Android device (realme 11 5G / RMX3780, MediaTek Dimensity 6100+) to diagnose a recurring cellular data failure on an Airtel postpaid SIM (recently ported from Jio, device stationary).

Context & observed symptom behaviors:
- Current state: Wi-Fi is currently connected on the device.
- Phase 1 (~10-12 min): Status bar shows '5G' with full bars, but mobile data is completely inaccessible. Toggling Airplane Mode ON/OFF during Phase 1 removes the '5G' indicator (leaving only signal bars with no data icon) for the remaining Phase 1 duration.
- Phase 2 (~3-5 min): '5G' disappears, signal bars gradually step down from full to zero (no signal), and seconds later signal + '5G' + working data return.
- Occasional variant (stationary): Indicator switches to 'R' and prompts to enable Data Roaming.

Constraints:
- Strictly READ-ONLY: Do NOT modify system settings, APN configs, Wi-Fi/cellular toggles, modem/RIL states, or reboot the device.
- Ensure target directories exist (`mkdir -p`) and use a consistent timestamp (`YYYYMMDD_HHMMSS`) in filenames so runs never overwrite:
  - Save all raw logs and dumps to: `/storage/emulated/0/Obsidian/LOGS/net_audit/`
  - Save the final markdown report and context summary to: `/storage/emulated/0/Obsidian/Fixing_session/Reports_and_context/`
- Always target `-s localhost:5555` on ADB commands (verify with `adb connect localhost:5555` first).

Tasks:
1. IMMEDIATELY dump the existing logcat ring buffers FIRST (before running heavier dumpsys commands) so recent events are preserved:
   - `adb -s localhost:5555 logcat -b radio -d -v threadtime > /storage/emulated/0/Obsidian/LOGS/net_audit/radio_<TIMESTAMP>.log`
   - `adb -s localhost:5555 logcat -b system -b main -b events -d -v threadtime > /storage/emulated/0/Obsidian/LOGS/net_audit/system_main_<TIMESTAMP>.log`
2. Capture current device, baseband, SIM, APN, and IP/routing state into `/storage/emulated/0/Obsidian/LOGS/net_audit/device_state_<TIMESTAMP>.txt`:
   - `getprop` (filtered for `gsm`, `ril`, `radio`, `mtk`, `carrier`, `sim`, `net`, `clat`, `ro.build`)
   - `settings list global` (filtered for `mobile_data`, `data_roaming`, `preferred_network_mode`, `airplane_mode`, `multi_sim`) to capture exact per-`subId` values
   - `dumpsys telephony.registry`, `dumpsys connectivity`, `dumpsys isub`, `dumpsys carrier_config`, `ip addr`, and `ip route` (specifically noting active default network vs. cellular `ccmni*` interface state while Wi-Fi is connected)
3. Parse the logs chronologically for:
   - **SIM vs. Serving PLMN / Circle Roaming flips:** Compare SIM HPLMN/EHPLMN (`gsm.sim.operator.numeric`) against serving PLMN (`gsm.operator.numeric`), `TAC`, `CellIdentity`, and `roamingType` transitions to identify stationary circle-MNC hopping or ICR (Intra-Circle Roaming) triggers behind the 'R' indicator.
   - **Post-Airplane-Mode & Phase 1 Data Rejects:** Inspect `SETUP_DATA_CALL`, `DATA_CALL_LIST`, `DcTracker`, `MtkDcTracker`, `DataNetwork`, and `EMM` / `ESM` / `5GMM` / `5GSM` reject or disconnect cause codes—specifically during Phase 1 and right after Airplane Mode toggles—to see why the network blocks data bearer setup for ~10-12 minutes.
   - **Data Stall Recovery & Phase 2 Reset:** Track `DataStallRecoveryManager`, `NetworkMonitor` (`VALIDATION_FAILED`), `clatd` / IPv6 stalls, `SignalStrength` step-down, and `RADIO_RESTART` / `RESET_MODEM` triggers.
4. If the ring buffer did not reach back far enough to capture the last episode, optionally start a bounded background watcher (`logcat -b radio -b system` + periodic `dumpsys telephony.registry` snapshot) until the next occurrence (noting that Wi-Fi should be turned off during live reproduction so cellular data-stall detection triggers normally), then parse it.
5. Write a clear root-cause report to `/storage/emulated/0/Obsidian/Fixing_session/Reports_and_context/airtel_5g_dropout_audit_<TIMESTAMP>.md` (referencing the exact raw log filenames) separating:
   (a) Why the carrier network withholds data bearers during Phase 1 (even after an Airplane Mode cycle),
   (b) Why stationary cell reselection triggers 'R' and the Data Roaming prompt, and
   (c) Concrete remediation steps plus exact technical log evidence (reject codes, PLMN IDs, timestamps) to escalate to Airtel network support if it is a post-porting HLR/HSS provisioning fault.
