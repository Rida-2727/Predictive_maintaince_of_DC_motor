# AI Powered Predictive Maintenance of DC Motor

**Machine Learning Based Early Fault Detection Using Vibration Sensor Data**

A premium project website showcasing an intelligent machine learning system that monitors DC motor vibration patterns and predicts failures before breakdown occurs.

![Project Preview](healthy-vs-faulty.jpg)

---

## Project Overview

Predictive Maintenance of DC Motor is an AI-powered fault detection system that uses vibration sensor data and Support Vector Machine (SVM) classification to detect motor failures before catastrophic breakdown. The system continuously monitors vibration signals, extracts statistical features, and classifies motor health into **NORMAL** and **ABOUT_TO_FAIL** categories.

This enables proactive maintenance, reducing downtime and improving operational efficiency across industrial applications.

---

## Features

- **Real-Time Monitoring** — Continuous vibration data acquisition via sensor hardware
- **Machine Learning Classification** — SVM, Decision Tree, and Ensemble Learning models
- **Early Fault Detection** — Identifies failures before breakdown occurs
- **Feature Extraction** — Statistical analysis including Mean, RMS, Spike Count, and more
- **Hardware Integration** — Arduino-based sensor data collection with MATLAB analysis
- **Visual Classification** — Clear distinction between healthy and faulty motor conditions

---

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla) |
| **Data Analysis** | MATLAB |
| **Microcontroller** | Arduino IDE |
| **Machine Learning** | MATLAB Machine Learning Toolbox |
| **Sensors** | Vibration/Accelerometer sensors |

---

## Machine Learning Concepts

### Models Implemented

1. **Decision Tree** — Rule-based classification for interpretable fault detection
2. **Support Vector Machine (SVM)** — Primary classifier with optimal decision boundary
3. **Ensemble Learning** — Combined models for improved prediction reliability

### Dataset Features

| Feature | Description |
|---------|-------------|
| Mean | Average vibration amplitude |
| Standard Deviation | Signal variability measure |
| Maximum Value | Peak vibration amplitude |
| Minimum Value | Minimum vibration amplitude |
| RMS | Root Mean Square energy |
| Spike Count | Number of anomalous spikes |
| Peak-to-Mean Ratio | Ratio of peak to average signal |

### Classification Output

- **NORMAL** — Healthy motor operation
- **ABOUT_TO_FAIL** — Early fault condition detected

---

## Team Members

| Name | PRN |
|------|-----|
| Shambhavi Terdal | SCFU425054 |
| Rida Satkhed | SCFU425056 |
| Rafa Dange | SCFU425058 |

**Mentor:** Preethi Baligar  
**Program:** B.Tech AIML

---

## Screenshots

The project includes the following visual assets in the root directory:

| Image | Description |
|-------|-------------|
| `healthy-vs-faulty.jpg` | Healthy vs Faulty motor comparison |
| `hardware-setup.jpg` | Physical hardware and sensor setup |
| `workflow.jpg` | System workflow diagram |
| `motor-condition.jpg` | Motor condition analysis |
| `matlab-result.jpg` | MATLAB classification results |

---

## How to Run

### Local Development

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/Predictive_maintaince_of_DC_motor.git
   cd Predictive_maintaince_of_DC_motor
   ```

2. **Open the website**

   Simply open `index.html` in any modern web browser:

   ```bash
   # macOS
   open index.html

   # Windows
   start index.html

   # Linux
   xdg-open index.html
   ```

3. **Optional: Use a local server**

   For the best experience, serve files via a local HTTP server:

   ```bash
   # Python 3
   python3 -m http.server 8000

   # Node.js (if npx is available)
   npx serve .
   ```

   Then visit `http://localhost:8000` in your browser.

---

## GitHub Pages Deployment

Deploy this website for free using GitHub Pages:

1. **Push your code to GitHub**

   ```bash
   git init
   git add .
   git commit -m "Add project website"
   git branch -M main
   git remote add origin https://github.com/your-username/Predictive_maintaince_of_DC_motor.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**

   - Go to your repository on GitHub
   - Navigate to **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Choose **main** branch and **/ (root)** folder
   - Click **Save**

3. **Access your site**

   Your website will be live at:

   ```
   https://your-username.github.io/Predictive_maintaince_of_DC_motor/
   ```

   It may take a few minutes for the site to become available after enabling Pages.

---

## Folder Structure

```
Predictive_maintaince_of_DC_motor/
├── index.html              # Main HTML structure
├── style.css               # Premium styling and animations
├── script.js               # Interactive behavior and animations
├── README.md               # Project documentation
├── healthy-vs-faulty.jpg   # Hero and gallery image
├── hardware-setup.jpg      # Hardware setup photo
├── workflow.jpg            # Workflow diagram
├── motor-condition.jpg     # Motor condition comparison
└── matlab-result.jpg       # MATLAB results screenshot
```

---

## Website Features

- Glassmorphism UI with animated gradient backgrounds
- Floating particle system with mouse interaction
- Scroll reveal animations and counter effects
- Responsive design for desktop, tablet, and mobile
- Masonry gallery with lightbox modal
- Sticky navigation with active section highlighting
- Premium typography and neon glow effects

---

## License

This project was developed as a college mini-project for B.Tech AIML program evaluation and portfolio demonstration.

---

## Acknowledgments

Special thanks to **Preethi Baligar** for mentoring this project and guiding the team through the machine learning implementation and fault detection methodology.
