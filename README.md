# 🎧 Spatial Audio Simulation

> Simulates how sound is heard inside open and closed spaces — direct field, early reflections, reverberation and **binaural 3D audio with HRTFs**.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)

Project for **Multimedia Signal Processing (PSM)** — BSc in Computer Engineering & Multimedia, ISEL. The notebook is a full report (in Portuguese).

<p align="center"><img src="images/cenario.png" width="600"></p>

## 🔊 What it covers

- **Direct field** — propagation delay and distance attenuation from multiple sources
- **Early reflections** — image-source method on the room walls, implemented as **digital delay filters** (`scipy.signal.lfilter`)
- **Reverberant field** for different RT60 values (0 s, 0.5 s, 2 s, 10 s)
- **Absorption coefficients** of wall materials
- **Binaural audio (HRTF)** with dynamic HRTF selection according to source position
- **8-speaker setup and Ambisonics** reproduction

<p align="center"><img src="images/reflexaoX.png" width="380"> <img src="images/colunas_som_8.jpg" width="300"></p>

## ▶️ Running

```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook PSM_TP2.ipynb
```
Audio input files and the HRTF database are not included (the embedded audio players were removed to keep the repo light).

## 👤 Author
**Afonso Ruas** — [LinkedIn](https://www.linkedin.com/in/afonso-ruas-371bab398)
