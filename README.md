# This is django project where we buit full-stack application, which will classify radation with svm

Particle Classifier: Gamma vs. Hadron
A Django-based web application designed to analyze and visualize particle physics data. This project focuses on distinguishing between high-energy Gamma rays and cosmic Hadron particles using atmospheric Cherenkov telescope data.

🚀 Overview
In ground-based gamma-ray astronomy, telescopes detect flashes of Cherenkov light. The challenge lies in separating the rare gamma-ray signals from the overwhelming background of hadronic cosmic rays. This application provides a platform to:

Upload and Process raw particle event data.

Visualize event parameters (width, length, size, etc.).

Predict particle types using integrated machine learning models.

🔬 Physics Context
To understand the data, we look at the shape of the Cherenkov light pools:

Gamma Particles: Typically produce narrow, elongated, and symmetric "ellipses" in the telescope's camera.

Hadron Particles: Produce wider, more irregular, and fragmented light patterns due to the complex nature of hadronic interactions.

🛠️ Features
Data Dashboard: Interactive charts showing the distribution of Hillas parameters.

ML Integration: API endpoints to run inference on incoming event streams.

User Authentication: Secure access for researchers and collaborators.

Exportable Reports: Download analysis results in CSV or PDF format.
![WhatsApp Image 2026-02-05 at 3 51 09 PM](https://github.com/user-attachments/assets/89bd37a7-9b7f-40dd-bd07-4ca9d64b278f)

