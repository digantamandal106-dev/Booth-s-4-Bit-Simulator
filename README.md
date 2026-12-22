# Booth's Multiplication Algorithm Simulator

An interactive, browser-based step-by-step simulator for **signed binary multiplication** using **Booth's Algorithm** and **2's complement** arithmetic. Built with pure HTML, CSS, and Vanilla JavaScript—no external dependencies required.

## Demo Video

**Video Title:** Booth's Multiplication Algorithm Simulator (4-Bit to 8-Bit) | Interactive Step-by-Step Web Demo

> **Upload your video here:**
> - **Option 1 (GitHub Native Video):** Open `README.md` in GitHub's web editor and drag-and-drop your `.mp4` file directly below this line. GitHub will automatically upload and embed an inline video player.
> - **Option 2 (YouTube Link):** Replace the placeholder below with your video link:
>
> [Watch the Demo Video](YOUR_VIDEO_LINK_HERE)

---

## Features

- **Configurable Bit Width (`n`):** Supports `4`, `5` (default), `6`, `7`, and `8` bits for signed integers in the range `−2^(n−1)` to `2^(n−1) − 1`.
- **Step-by-Step Controls:** Start/Reset, step forward (`Next Step →`), step backward (`← Previous`), or jump directly to the final result (`Run All`).
- **Live Register Inspection:** Tracks Accumulator (`A`), Multiplier (`Q`), extra bit (`Q−1`), and Multiplicand (`M`) in binary at every iteration.
- **Iteration Trace Table:** Displays every step's `A`, `Q`, `Q−1`, `Q₀Q−1` bit pair, and the exact operation performed.
- **Automatic Verification:** Outputs the final `2n`-bit 2's complement product (`[A, Q]`), its signed decimal value, and a direct `M × Q` check.
- **Zero Dependencies & Responsive:** Runs entirely client-side in any modern browser on desktop or mobile.

---

## How Booth's Algorithm Works

At each of the `n` iterations, the simulator inspects the bit pair **`Q₀Q−1`**:

| `Q₀Q−1` | Operation |
| :---: | :--- |
| `01` | `A = A + M` (Add Multiplicand to Accumulator) |
| `10` | `A = A − M` (Subtract Multiplicand from Accumulator) |
| `00` or `11` | No arithmetic operation |

After the decision, an **arithmetic right shift** is performed on the combined register `[A, Q, Q−1]`, preserving the sign bit of `A`. After `n` iterations, the final `2n`-bit signed product is `[A, Q]`.

---

## Project Structure

```text
.
├── index.html      # Complete simulator (untouched HTML, CSS, and core JS logic)
├── vercel.json     # Static deployment configuration for Vercel
├── .gitignore      # Ignored local/system files
└── README.md       # Project documentation
```

---

## Getting Started

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/DigantaMandal12/Booth-s-4-Bit-Simulator.git
   cd Booth-s-4-Bit-Simulator
   ```
2. Open `index.html` directly in your browser (or serve it with any static server such as VS Code Live Server).

---

## Deployment

### Deploy on Vercel
1. Push this project folder to your GitHub repository.
2. Go to [Vercel](https://vercel.com), click **Add New → Project**, and import your repository.
3. Keep the Framework Preset as **Other** (static site) and click **Deploy**.

### Deploy on GitHub Pages
1. Push this project folder to your GitHub repository.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.

---

## Reference Repository

- Base / Reference Repository: [DigantaMandal12/Booth-s-4-Bit-Simulator](https://github.com/DigantaMandal12/Booth-s-4-Bit-Simulator)
