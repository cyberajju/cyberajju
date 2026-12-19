<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: reduce)" srcset="./assets/dawn.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/midnight.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/dawn.gif">
    <img src="./assets/midnight.gif" width="100%" alt="CyberTechAjju and a black cat above a passing train. The tower on the right has three rows of eight windows.">
  </picture>
</p>

I'm **Ajay Meena**, a security researcher from India. The three advisories below credit me as **@cybertechajju**. I hid a four-stage CTF in this profile. Look at the windows on the right, then tap the ticket.

<p align="center">
  <a href="https://github.com/nextcloud/security-advisories/security/advisories/GHSA-qqgv-fqwp-mjpp"><picture><source media="(max-width: 600px)" srcset="./assets/45156-small.svg"><img src="./assets/45156.svg" width="32%" alt="Nextcloud · CVE-2026-45156 · Reporter"></picture></a>
  <a href="https://github.com/coollabsio/coolify/security/advisories/GHSA-4fhp-xqqp-w7vv"><picture><source media="(max-width: 600px)" srcset="./assets/59734-small.svg"><img src="./assets/59734.svg" width="32%" alt="Coolify · CVE-2026-59734 · Reporter"></picture></a>
  <a href="https://github.com/notepad-plus-plus/notepad-plus-plus/security/advisories/GHSA-h2wq-6x75-h8q2"><picture><source media="(max-width: 600px)" srcset="./assets/85279-small.svg"><img src="./assets/85279.svg" width="32%" alt="Notepad++ · CVE-2026-85279 · Reporter"></picture></a>
</p>

<details>
<summary><picture><source media="(max-width: 600px)" srcset="./assets/ticket-small.png"><img width="92%" align="middle" src="./assets/ticket.png" alt="Play Last Train · Insane difficulty · four stages"></picture></summary>

**LAST TRAIN · INSANE** &nbsp; The cat escaped with the flag. There’s only one route home.

[Open the offline game](./last-train.html) → **Download raw file** → open it in your browser to draw the route and check your flag. The full puzzle is also below.

### 01 · The rooftop

Read the three rows of windows on the right tower from top to bottom. Cyan is 1 and purple is 0. Read left to right, most significant bit first. The three ASCII letters name your train. Keep the decimal values **A, B, C** in that order.

Window transcript &nbsp; <code>01000010</code> · <code>01000001</code> · <code>01010100</code>

### 02 · The broken sensor

Place towers of heights **1–7** exactly once in each row and each column. A taller tower hides every shorter tower behind it. Each outside number counts visible towers looking inward. A dot gives no information.

**Exactly one** outside number is off by one. Every printed interior height is correct. Identify the faulty sensor by its compass side and position. Count north and south from the left, west and east from the top, starting at 1. For example, E2 is the second row from the right-hand side.

```text
          N
    · 5 2 · · · 2
  +---------------+
3 | · · · · · 1 · | 2
5 | · 1 · · · · · | 1
2 | · · · · · 3 · | ·
3 | · · · · · · 2 | 2
· | · · · · · · · | 3
1 | · · · · 6 · · | 4
2 | · · · · · · · | 2
  +---------------+
    2 1 4 3 3 3 3
          S
```

### 03 · The switchyard

Mark **27 distinct cells** including the start. Move one cell at a time, up, down, left or right. No revisits. Number rows and columns from the top left, starting at 1.

* Start at row <code>1 + (A mod 7)</code>, column <code>1 + (B mod 7)</code>. Stop 27 has height <code>1 + (C mod 7)</code>.
* Visits per row, top to bottom &nbsp; <code>2 3 4 6 6 3 3</code>
* Visits per column, left to right &nbsp; <code>4 3 4 4 2 5 5</code>
* Stop 9 has height **7**. Stop 19 has height **3**.
* The train changes direction **15 times**. All 27 heights add up to **113**.

### 04 · The night service

Join the five-digit endings of the three CVE cards from left to right. Keep all 15 digits in a single line. Process each stop in order, **including the first**.

1. Move the first H digits to the back, keeping their order. H is the tower height at this stop.
2. If the move into this stop went north or west, reverse the entire line. Skip this step at the start.
3. Swap the digit at the current column number from the **left** with the digit at the current row number from the **right**. Both counts start at 1.

Your flag is <code>AJJU{TRAIN_SENSOR_15DIGITS}</code>. Replace the three fields with the uppercase train name, faulty sensor ID and final line of digits.

</details>

<p align="center">
  <a href="https://cybertechajju.vercel.app/" title="Portfolio"><img width="60" src="./assets/portfolio.svg" alt="Portfolio"></a>&nbsp;
  <a href="https://www.youtube.com/@cybertechajju" title="YouTube"><img width="60" src="./assets/youtube.svg" alt="YouTube"></a>&nbsp;
  <a href="https://www.linkedin.com/in/ajay-meena-6b432128a/" title="LinkedIn"><img width="60" src="./assets/linkedin.svg" alt="LinkedIn"></a>&nbsp;
  <a href="mailto:cybertech3856@gmail.com" title="Email"><img width="60" src="./assets/mail.svg" alt="Email"></a>
</p>

<p align="center"><sub>© 2026 Ajay Meena · @cybertechajju · Please ask before reusing the artwork or game.</sub></p>
