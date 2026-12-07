# 2. Install the opencode app

Open your web browser and go to <https://opencode.ai/>.

The home page shows four cards: **Desktop**, **Terminal**, **Mobile** and
**SDK**. We use the first one, **Desktop**.

<img src="images/02-install-1-home.png" alt="opencode home page with four cards: Desktop, Terminal, Mobile and SDK, each with a button below" width="700">

> [!WARNING]
> Do **not** use the **Install** button of the **Terminal** card, and do not
> run any command it shows, such as
> `curl -fsSL https://opencode.ai/v2/install | bash`. They install the **terminal** version of opencode. We use the
> **desktop** app.

Under the **Desktop** card, click the small arrow **⌄** right of the
**Download for …** button. A list of computers opens. Click the row for your
computer, and the download starts:

<img src="images/02-install-2-download.png" alt="The Desktop card with its download list open: macOS, Windows and Linux rows" width="450">

| Your computer | Row to choose |
|---|---|
| Most Windows laptops and desktops | **Windows (x64)** |
| Windows on a Snapdragon processor (some laptops from 2024 on) | **Windows (ARM64)** |
| Mac from late 2020 on, with an M1, M2, M3, M4… chip | **macOS (Apple Silicon)** |
| Older Mac with an Intel processor | **macOS (Intel)** |
| Ubuntu, Debian, Linux Mint | **Linux (.deb, x64)** |
| Fedora, Red Hat, openSUSE | **Linux (.rpm, x64)** |
| Any other Linux | **Linux (AppImage, x64)** |

Not sure which one you have? Read the two explanations below. Linux on an ARM
computer (such as a Raspberry Pi) takes the matching **ARM64** row.

The big **Download for …** button guesses your system from your browser. It
is right for most people, but it may pick x64 on an ARM64 laptop, so the list
is the safer choice. The file is large (about 280 MB on Windows): give it a few
minutes.

Open the downloaded file and follow the installer.

- **Windows:** the file is in your *Downloads* folder. Double-click it. If you see
  *Windows protected your PC*, check that you downloaded the file from
  opencode.ai, then click **More info → Run anyway**.
- **macOS:** open the downloaded file and drag opencode into *Applications*.
- **Linux:** open the `.deb` or `.rpm` file with your software installer, or
  install it from the terminal with your package manager. An AppImage needs no
  installation: mark it as executable (file properties, or `chmod +x`) and run
  it.

Start the app: press the **Windows** key, type `opencode`, and press **Enter**.
On macOS, open it from Launchpad; on Linux, from the application menu.

Expected result: a window like this, with the large **opencode** logo and a
text box that says *Ask anything, / for commands, @ for context...*:

<img src="images/02-install-3-first-start.png" alt="opencode window after the first start: logo, text box, free model and Default Project" width="700">

- Under the text box you see a free model run by opencode (here *Nemotron 3.5
  Lightning Free*; yours may differ). It is not llmlab yet: pages 3 and 4 change
  that.
- Below it you see the project, **Default Project**, the folder opencode works in.

<details>
<summary>Explain: Apple Silicon or Intel (Mac)?</summary>

The processor is the chip that runs all programs. A program is built for one
type of processor, so you need the matching download.

From 2006 to 2020, every Mac had an **Intel** processor, the same kind as in
most Windows PCs. In November 2020 Apple started to use its own chips, called
**Apple Silicon**: M1, then M2, M3, M4 and newer. They are related to the chips
in iPhones. By 2023 every new Mac had one. A MacBook Air bought in 2021 has an
M1 chip; a MacBook Pro from 2019 has an Intel processor.

To check: click the **Apple menu** in the top left corner, then **About This
Mac**. If you see *Chip: Apple M…*, choose **Apple Silicon**. If you see
*Processor: … Intel Core i5* (or i7, i9), choose **Intel**.

</details>

<details>
<summary>Explain: x64 or ARM64 (Windows)?</summary>

These are two families of processors.

- **x64** (also called x86-64 or AMD64) is the family of Intel and AMD
  processors, for example *Intel Core i5* or *AMD Ryzen 7*. It goes back to the
  first PC processors of the 1980s (Intel 8086, hence "x86"); AMD extended it to
  64 bits in 2003. Almost all Windows computers use it.
- **ARM64** is the family used in phones and tablets. It uses less power, so the
  battery lasts longer. Windows laptops with ARM processors became common in
  2024 with the **Qualcomm Snapdragon X** chips, in "Copilot+ PC" models such as
  Microsoft Surface Laptop 7 or some Lenovo, Dell, HP and ASUS laptops.

To check: open **Settings → System → About** and look at **System type**. It
says *x64-based processor* or *ARM-based processor*. If you are not sure, choose
**x64**: ARM laptops can run x64 programs too, only a bit slower.

</details>

## Sources

- opencode home page, with the downloads in the Desktop card: <https://opencode.ai/>
- opencode desktop app: <https://opencode.ai/desktop>

---

← Previous: [1. Chatbot or agent](01-chatbot-or-agent.md) · [Overview](README.md) · Next: [3. Configure opencode for llmlab, part 1: the address →](03-configure-llmlab-endpoint.md)
