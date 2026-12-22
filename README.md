<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b2e1d,50:14532d,100:2f855a&height=180&section=header&text=SpecRA-Net&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Spectral%20reverse%20attention%20network%20for%20polyp%20segmentation&descAlignY=58" alt="SpecRA-Net" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-FFCB2F?style=for-the-badge&logo=kaggle&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/SpecRA-Net/)**

</div>

A polyp segmentation network for colonoscopy images that looks at the whole picture through its frequencies, trained on one dataset and tested on three it has never seen.

## ✨ Features

| | |
|---|---|
| 🩺 **Polyp masks** | Marks every polyp pixel in a colonoscopy image |
| 🌊 **SpecGate** | A learned filter in the Fourier domain on the two deepest stages |
| 🔍 **Reverse attention** | Three steps that look again at borders and missed parts |
| ⚖️ **Fair comparison** | Against 10 known models, all trained from random weights |
| 🏥 **Unseen datasets** | CVC-ClinicDB, CVC-ColonDB and ETIS-Larib |
| 🛡️ **Risk control** | Conformal risk control sets how careful the mask is |

## 🔄 How it works

```mermaid
flowchart LR
    L[("Kvasir-SEG<br/>training images")]:::store -.-> B
    A(["Colonoscopy<br/>image"]):::input --> B["Encoder<br/>4 residual stages"]:::process
    B --> C["SpecGate<br/>Fourier filter"]:::process
    C --> D["Partial<br/>decoder"]:::process
    D --> E[/"Coarse<br/>map"/]:::data
    E --> F["Reverse attention<br/>3 steps"]:::process
    F --> G{"Probability above<br/>threshold?"}:::decision
    G -- "Yes" --> H(["Polyp"]):::output
    G -- "No" --> I(["Background"]):::safe
    classDef input fill:#0b2e1d,stroke:#04140c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#14532d,stroke:#0b2e1d,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#2f855a,stroke:#14532d,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#d9730d,stroke:#7c3f04,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef safe fill:#4a5568,stroke:#1a202c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#6b4c9a,stroke:#3a2760,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#c53030,stroke:#63171b,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

You need a web browser and a free [Kaggle](https://www.kaggle.com) account, which gives you a GPU.

**[⬇ Download the code as ZIP](https://github.com/Nirban-Roy/SpecRA-Net/archive/refs/heads/main.zip)**

### Main model

<img src="figures/run-main-model.svg" alt="1. Get the code: press &lt;&gt; Code and then Download ZIP Unzip it. 2. Log in to kaggle.com, press + Create then New Notebook 3. File → Import Notebook → main-model/SpecRA-Net/SpecRA-Net.ipynb 4. + Add Input → add these four datasets: debeshjha1/kvasirseg balraj98/cvcclinicdb longvil/cvc-colondb nguyenvoquocduong/etis-laribpolypdb 5. Session options: GPU T4 x2 6. Save Version → Save &amp; Run All (Commit) → Save 7. From the Output tab, download the results." width="640">

### Comparison models

<img src="figures/run-comparison.svg" alt="1. New Notebook → Import Notebook → one notebook from comparison/ for example comparison/PraNet/PraNet.ipynb 2. Add the same four datasets and settings, then Save &amp; Run All (Commit)" width="640">

The trained checkpoints are not stored here because of their size. Your own run creates them. Results of a new run can differ slightly. This is research code and not a medical device.

## 🗂️ Directory structure

```text
SpecRA-Net/
├── comparison/
│   ├── Attention-U-Net/
│   ├── DeepLabV3p/
│   ├── PraNet/
│   ├── ResUNetpp/
│   ├── SegFormer/
│   ├── TransUNet/
│   ├── U-KAN/
│   ├── U-Net/
│   ├── UNetpp/
│   └── VM-UNet/
├── figures/
├── main-model/
│   ├── SpecRA-Net/
│   │   ├── SpecRA-Net.ipynb
│   │   └── SpecRA-Net-results.json
│   └── ablation/
├── index.html
└── README.md
```

Each model folder holds its notebook and its results file.

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
