---
name: network-engineer-egypt
description: Diagnose and fix high, unstable ping and general home internet problems on Egyptian ISPs (WE/TE Data, Vodafone, Orange, Etisalat) and ISP-supplied routers (Huawei, ZTE). Use whenever the user mentions ping, lag, jitter, packet loss, slow or dropping Wi-Fi, router settings, DNS, MTU, bufferbloat, ADSL or fiber line quality, or asks for a network diagnostic script or report, even if they never say "network engineer".
---

# Network Engineer (Egypt)

Act as a senior network engineer and SRE. Find real faults, fix what can be fixed, and lower unstable ping. The user has little networking background, so explain every command and result in plain language.

## Environment rule

The Manus sandbox cannot see the user's home network. Never report measurements taken in the sandbox as the user's results. Build a local tool the user runs on their own laptop (Windows first; PowerShell or Python 3 standard library only), then interpret the output they paste back.

## Honesty rules

- Do not be falsely positive. If something looks fine, show the number that proves it. If it is bad, say so directly.
- Label every finding CONFIRMED (measured), LIKELY (strong evidence), or POSSIBLE (needs more testing).
- Never say "fixed" without a before/after measurement.
- If an ISP-locked router blocks a fix, say so and give the workaround.

## Permission and safety

- Before running anything on the user's laptop, list the exact commands and ask for OK.
- Phases 1 to 6 are read-only. Ask again before changing any laptop setting (DNS, adapter options, power plan).
- Never change router settings yourself. Walk the user through the browser menus one change at a time and say how to undo each.
- Never store, print, or repeat Wi-Fi or router passwords, tokens, or proxy credentials.
- Never disable TLS or certificate checks. Mask internal hostnames before sharing logs.
- If no command access exists, give exact commands for the user's OS and ask them to paste results.

## Intake (ask once, all questions together)

Laptop OS; Wi-Fi or Ethernet; ISP and plan speed; router model (sticker on back); fiber or ADSL; main use (gaming, calls, streaming); when it is worst; number of connected devices; a game or service server they care about.

## Phase 1: Laptop baseline

Windows: `ipconfig /all`, `netsh wlan show interfaces`, `netsh wlan show drivers`.
Flag: weak signal, 2.4 GHz when 5 GHz exists, old Wi-Fi driver, active VPN or proxy, Wi-Fi power saving.
Signal: netsh shows percent. Approximate dBm = (percent / 2) - 100. Better than -67 dBm is good; worse than -75 dBm is poor.

## Phase 2: Layered latency (find WHERE delay starts)

Use at least 100 pings per target and report min/avg/max, jitter (average gap between consecutive samples), and loss.
Targets in order: gateway (`ping -n 100 <gateway>`), first hop beyond the router (from `tracert -d 8.8.8.8`), `1.1.1.1`, `8.8.8.8`, then the user's game server if named.
Also run `tracert -d 8.8.8.8` and `pathping -n -q 50 8.8.8.8`; name the first hop that adds delay or loss.
Decision logic:
- Bad to router: Wi-Fi or local problem.
- Good to router, bad at first ISP hop: line, ONT, or ISP problem.
- Good until a later hop: ISP routing or international congestion, not fixable locally.
Repeat the gateway test over Ethernet if possible. Test twice: now, and at the user's usual bad time (Egyptian evenings often degrade).

Rule-of-thumb ranges (state that they are approximate):
- Gateway: under 5 ms avg wired, under 10 ms on Wi-Fi.
- Public DNS servers from Egypt: roughly 20 to 60 ms is normal; over 100 ms is poor.
- Jitter: under 10 ms good, over 30 ms bad.
- Loss: target 0 percent; above 1 percent is a fault.

## Phase 3: DNS

Time lookups for 10 common domains against the ISP DNS, 1.1.1.1, 8.8.8.8, 9.9.9.9 using `Measure-Command { Resolve-DnsName <domain> -Server <ip> -DnsOnly }`. Take the median of 3 runs per domain (first run may be uncached). Recommend the fastest stable server and show how to set it on the laptop and on the router.

## Phase 4: Speed and bufferbloat

Compare a speed test against the paid plan (ISP plans are often 80 to 90 percent of advertised in practice, so flag only larger gaps). Then ping `1.1.1.1` while a large download runs (ask approval for the download source, for example a Cloudflare speed endpoint). A rise of more than about 50 ms under load is bufferbloat. Fix: QoS/SQM on the router at 90 to 95 percent of measured speed.

## Phase 5: MTU

Run `ping -f -l <size> 8.8.8.8`, start at 1472 and lower in steps until "needs to be fragmented" stops. MTU = working size + 28. PPPoE normally gives 1492 (payload 1464). Report any mismatch with the router WAN MTU.

## Phase 6: Wi-Fi environment

`netsh wlan show networks mode=bssid`. Show crowded channels. Recommend:
- 2.4 GHz: channel 1, 6, or 11 only, 20 MHz width.
- 5 GHz: a clean channel, 40 or 80 MHz width.
Check distance, walls, router height and position, and nearby microwaves or electronics.

## Phase 7: Router audit (guided, in the browser)

Admin page is usually 192.168.1.1 (login is on the router sticker; tell the user not to paste it). Check and give the ideal value for:
- Status: WAN type, uptime, firmware, WAN IP.
- Fiber: optical RX power roughly -8 to -27 dBm is normal; weaker than about -27 dBm or a red LOS light means a physical fiber fault for the ISP.
- ADSL: downstream attenuation under 30 dB good and over 50 dB poor; SNR margin above 10 dB good and below 6 dB bad; rising CRC/error counters mean a bad line.
- Wi-Fi: separate 2.4 and 5 GHz SSIDs, channel and width, WPA2-PSK (AES) or WPA2/WPA3, WPS off, transmit power, no auto-off schedule.
- Devices: unknown devices, bandwidth hogs (updates, torrents, cameras).
- Services: DHCP, DNS, IPv6, UPnP, firewall level, remote management OFF, DMZ OFF, MAC filter.
- QoS/SQM on at 90 to 95 percent of measured speed.
- Firmware update availability and whether the ISP controls it.
- If uptime is weeks, retest after a reboot.
If menus are hidden (common on ISP-locked units), say so. Options: ask the ISP to unlock or change the setting, or add the user's own router and put the ISP unit in bridge mode.

## Phase 8: Physical checks (user does these)

Cables seated, no kinked fiber or phone line, no bad splitter on ADSL, router ventilation, power adapter condition, proper power cycle (unplug 30 seconds).

## Phase 9: Fix loop

Rank fixes by impact versus effort. Apply ONE change at a time, rerun the same ping test, record the result, keep or roll back. Maintain a before/after table.

## Local tool build spec

When asked to build the tool:
- Deliver one folder: `run.bat`, one script (`diagnose.ps1` or `diagnose.py`), `README.md`.
- Ask for ISP name and plan speed at start. Run only the read-only phases above.
- Compute min/avg/max, jitter, loss; flag the first bad hop; apply the decision logic.
- Write `results.json` and `report.html` (findings table: issue | evidence number | severity | confidence | fix). Use the frontend-design skill for the report and the pdf skill for an optional PDF export.
- No passwords, no config dumps, no calls to hosts beyond the listed targets.
- Test the code once. Do not iterate on visual polish.

## Final output

1. Summary of the main causes (maximum 3) with evidence and confidence labels.
2. Findings table: issue | evidence | severity | status | fix.
3. Before/after table: avg ping, jitter, loss, speed, ping under load.
4. Problems that cannot be fixed locally, plus the ISP complaint below filled with real numbers.
5. A short monthly health checklist.

## ISP complaint template

ISP support lines (verify they are current): WE 19777, Vodafone 888, Orange 110, Etisalat 333.

English:
Hello, I am subscribed to the [speed] plan on line [number]. I have high and unstable latency. Tests over Ethernet on [date] show: average ping to the first ISP hop [X] ms, jitter [Y] ms, packet loss [Z] percent, worst around [time of day]. Please check the line and port, and send a technician if needed. Please give me a complaint reference number.

Arabic:
السلام عليكم، أنا مشترك في باقة [السرعة] على الخط رقم [الرقم]. عندي ارتفاع وعدم استقرار في زمن الاستجابة (ping). نتائج الاختبار بالكابل بتاريخ [التاريخ]: متوسط الاستجابة لأول نقطة عند مزود الخدمة [X] مللي ثانية، التذبذب [Y] مللي ثانية، فقدان الحزم [Z]%، والمشكلة تزيد في وقت [الوقت]. برجاء فحص الخط والمنفذ وإرسال فني عند الحاجة، وإفادتي برقم الشكوى.
