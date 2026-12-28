<a href="https://doosr.github.io/MyPortfolio/?lang=en">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner.png">
    <img src="assets/banner.webp" width="100%" alt="Belgacem Dawser, IoT and Full Stack Developer. A 3D X-ray car from the Inovaria OBD II project turns next to the title.">
  </picture>
</a>

<p align="center">
  <a href="https://doosr.github.io/MyPortfolio/?lang=en"><img src="https://img.shields.io/badge/Portfolio-ff6d5e?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/belgacem-dawser-0a8578195/"><img src="https://img.shields.io/badge/LinkedIn-0b3140?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:dawserbelgacem122@gmail.com"><img src="https://img.shields.io/badge/Email-0b3140?style=for-the-badge" alt="Email"></a>
  <a href="https://doosr.github.io/MyPortfolio/assets/cv/CV_Belgacem_Dawser_EN.pdf"><img src="https://img.shields.io/badge/CV-0b3140?style=for-the-badge" alt="CV in English, PDF"></a>
</p>

<p align="center"><img src="assets/typing.svg" width="700" alt="Vehicle diagnostics, forklift telemetry, edge AI and sign language translation"></p>

I build connected products from end to end: the firmware on the device, the server, the web interface and the AI that reads the data. I work at **Inovaria Tech** in Sousse, Tunisia, and hold a professional Master's degree in IoT services development.

[Lire en français](https://doosr.github.io/MyPortfolio/?lang=fr)

## What I do

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-iot.svg" width="64" alt="">
      <br><br><b>Connected devices</b><br>
      C++ firmware on ESP32, industrial sensors, MQTT and live monitoring
      <br><br><code>ESP32</code> <code>Arduino</code> <code>Raspberry Pi</code> <code>MQTT</code>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-web.svg" width="64" alt="">
      <br><br><b>Web and mobile</b><br>
      Node.js servers, React interfaces, Flutter apps and real-time dashboards
      <br><br><code>React</code> <code>Node.js</code> <code>Flutter</code> <code>MongoDB</code>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-ai.svg" width="64" alt="">
      <br><br><b>AI and vision</b><br>
      Computer vision, anomaly detection and models that run on the device
      <br><br><code>Python</code> <code>Keras</code> <code>OpenCV</code> <code>SVM</code>
    </td>
  </tr>
</table>

## What I'm building now

<table>
  <tr>
    <td width="50%"><a href="https://github.com/doosr/OBD-II"><img src="assets/obd.webp" width="100%" alt="3D digital twin of a car in the Inovaria OBD II app"></a></td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/doosr/OBD-II">Inovaria OBD II</a></h3>
      Vehicle diagnostics for garages. Plug in the device, switch on the ignition, and the app shows the vehicle, its fault codes and its live data.
      <br><br>
      • Detects CAN, KWP2000 and ISO 9141 automatically<br>
      • More than 12,000 fault codes<br>
      • AI diagnosis with likely causes and checks to make
      <br><br>
      <code>C++</code> <code>ESP32</code> <code>Node.js</code> <code>WebSocket</code> <code>React</code> <code>Three.js</code> <code>Supabase</code>
    </td>
  </tr>
</table>

```mermaid
flowchart LR
  A[Vehicle<br>OBD-II port] --> B[ESP32 device<br>C++]
  B --> C[Server<br>Node.js, WebSocket]
  C --> D[Web app<br>React, Three.js]
  C --> E[AI diagnosis]
  C --> F[(Supabase)]
```

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/Predictive_maintenance"><img src="assets/maintenance.webp" width="100%" alt="Predictive maintenance dashboard"></a>
      <h3><a href="https://github.com/doosr/Predictive_maintenance">Predictive maintenance</a></h3>
      Edge AI that detects anomalies on industrial machines, with a 3D dashboard and augmented reality.<br>
      <b>98.5% accuracy, 152 ms latency</b>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/SignLanguageApp_Build"><img src="assets/signlanguage.webp" width="100%" alt="SignLanguage app recognising a hand sign"></a>
      <h3><a href="https://github.com/doosr/SignLanguageApp_Build">SignLanguage</a></h3>
      Mobile app that translates sign language to text and speech, and back, without a connection.<br>
      <b>90.3% accuracy on letters, 75 ms latency</b>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://chariottelemetry-inovaria.onrender.com/"><img src="assets/forklift.webp" width="100%" alt="Forklift telemetry home page"></a>
      <h3><a href="https://chariottelemetry-inovaria.onrender.com/">Forklift telemetry</a></h3>
      Live engine, GPS, fuel and obstacle data for a forklift fleet. My Master's internship at Inovaria Tech.<br>
      <b>Live demo, takes about 40 s to load</b>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/frontend_agro"><img src="assets/smartplant.webp" width="100%" alt="SmartPlant AI dashboard"></a>
      <h3><a href="https://github.com/doosr/frontend_agro">SmartPlant AI</a></h3>
      Smart irrigation with soil monitoring and plant anomaly detection.<br>
      <b>40% less water used</b>
    </td>
  </tr>
</table>

### How each project works

Open a project to see the problem, the solution and the results.

<details>
<summary><b>Predictive maintenance, edge AI and augmented reality</b></summary>
<br>

<img src="https://img.shields.io/badge/Accuracy-98.5%25-2ea043?style=flat-square" alt="Accuracy: 98.5%"> <img src="https://img.shields.io/badge/Latency-152_ms-1f9fb5?style=flat-square" alt="Latency: 152 ms"> <img src="https://img.shields.io/badge/Availability-99.9%25-2ea043?style=flat-square" alt="Availability: 99.9%">

**Challenge:** Industrial machines fail without warning, and downtime is expensive.

**Solution:** Sensors feed a model that runs next to the machine. A 3D dashboard and an augmented reality app show what is wrong.

```text
Device      ESP32, Raspberry Pi, Python, SVM
Back end    Node.js, MQTT, InfluxDB
Interface   Three.js dashboard, Unity AR app
```

- 98.5% accuracy in anomaly detection, for a target of 90%
- 152 ms from measurement to alert, for a target of 200 ms
- 99.9% availability during testing

[Code and documentation](https://github.com/doosr/Predictive_maintenance)

</details>

<details>
<summary><b>SignLanguage, real-time sign language translation</b></summary>
<br>

<img src="https://img.shields.io/badge/Letters-90.3%25-2ea043?style=flat-square" alt="Letters: 90.3%"> <img src="https://img.shields.io/badge/Words-78.5%25-2ea043?style=flat-square" alt="Words: 78.5%"> <img src="https://img.shields.io/badge/Latency-75_ms-1f9fb5?style=flat-square" alt="Latency: 75 ms"> <img src="https://img.shields.io/badge/Speed-24_FPS-1f9fb5?style=flat-square" alt="Speed: 24 FPS">

**Challenge:** Deaf and hearing people often have no shared language at hand.

**Solution:** A Flutter app follows the hand, recognises the sign and speaks it. Inverse mode turns speech or text into signs.

```text
App         Flutter, Dart, text-to-speech
AI          MediaPipe, TensorFlow Lite, LSTM for words
Camera      Phone or external ESP32-CAM
```

- French, English and Arabic
- Recognition models run on the phone, without a connection

[Code](https://github.com/doosr/SignLanguageApp_Build) · [Overview](https://doosr.github.io/SignLanguageApp_Build/)

</details>

<details>
<summary><b>Forklift telemetry, Inovaria Tech</b></summary>
<br>

<img src="https://img.shields.io/badge/Type-Industrial_IoT-ff6d5e?style=flat-square" alt="Type: Industrial IoT"> <img src="https://img.shields.io/badge/Data-Real_time-1f9fb5?style=flat-square" alt="Data: Real time">

**Challenge:** Fleet managers cannot see the state of their forklifts while they work.

**Solution:** An ESP32 on the truck reads the sensors and sends them to a web dashboard for the whole fleet.

```text
Device      ESP32, C/C++, GPS, industrial sensors
Back end    Node.js, Express, MongoDB, MQTT, WebSocket
Interface   Real-time web dashboard
```

- Engine temperature, oil pressure, fuel and speed
- GPS position with work zones and alerts
- Rear obstacle detection

[Live demo](https://chariottelemetry-inovaria.onrender.com/), takes about 40 s to load

</details>

<details>
<summary><b>SmartPlant AI, smart irrigation</b></summary>
<br>

<img src="https://img.shields.io/badge/Water-40%25_less-2ea043?style=flat-square" alt="Water: 40% less">

**Challenge:** Watering on a fixed schedule wastes water.

**Solution:** Soil sensors and plant photos decide when to water, automatically or by hand.

```text
Device      ESP32, DHT22 sensors
Back end    Node.js, WebSocket, MongoDB
AI          Python, plant anomaly detection
Interface   React dashboard
```

- 40% less water used
- Recommendations from soil and plant data

[Front end](https://github.com/doosr/frontend_agro) · [Back end](https://github.com/doosr/backendagro) · [AI module](https://github.com/doosr/module_ia_agro)

</details>

<details>
<summary><b>CyberScam Sentinel, security monitoring</b></summary>
<br>

<img src="https://img.shields.io/badge/Field-Cybersecurity-ff6d5e?style=flat-square" alt="Field: Cybersecurity">

**Challenge:** Security logs are long, and attacks hide inside them.

**Solution:** A Windows application runs honeypots, collects what they catch, and an AI assistant explains it.

```text
Application   Python, desktop interface
Security      Honeypots, log and vulnerability analysis
AI            Log analysis and suggested countermeasures
```

- Collects IP addresses, ports and connection logs
- Writes investigation reports automatically

[Server code](https://github.com/doosr/sentinel-backend)

</details>

<details>
<summary><b>AlphaCare, safety bracelet for babies</b></summary>
<br>

<img src="https://img.shields.io/badge/Cry_recognition-95%25-2ea043?style=flat-square" alt="Cry recognition: 95%">

**Challenge:** Parents want to know their baby is well when they are in another room.

**Solution:** A connected bracelet follows vital signs and recognises crying, then warns the parents on their phone.

```text
Device      ESP32-CAM
AI          TensorFlow Lite
Interface   Flutter app, React, Node.js, MongoDB
```

- 95% accuracy in cry recognition

[Code](https://github.com/doosr/Alpha_Care)

</details>

<details>
<summary><b>Alzheimer's stage classifier</b></summary>
<br>

<img src="https://img.shields.io/badge/Accuracy-92%25-2ea043?style=flat-square" alt="Accuracy: 92%">

**Challenge:** Reading MRI scans takes time and expertise.

**Solution:** A deep learning model sorts MRI images by stage of the disease.

```text
AI          Python, TensorFlow, Keras, CNN
Data        MRI images from Kaggle
```

- 92% classification accuracy. A study project, not a medical device

[Notebook](https://github.com/doosr/Alzheimerdataset)

</details>

**More:** [PCB inspection](https://github.com/doosr/pcb-detection) · [StockMaster Pro](https://github.com/doosr/StockMaster-Pro) · [Restaurant ordering site](https://github.com/doosr/mon-site) · [CRM web app](https://github.com/doosr/cloud) · [ESP32 watch](https://github.com/doosr/Digital-Watch)

## Tools I work with

<img src="assets/stack.svg" width="100%" alt="C and C++, ESP32, Arduino, Raspberry Pi, MQTT, Unity, JavaScript, Python, Java, C#, Dart, HTML5, CSS3, React, Next.js, Node.js, Express, Socket.IO, Three.js, Flutter, .NET, TensorFlow, Keras, scikit-learn, OpenCV, MongoDB, InfluxDB, Supabase, SQL Server, Firebase, Power BI, Docker, Git">

## Education and certificates

| | Where | When |
|---|---|---|
| **Professional Master's degree in IoT services development** | ISET Mahdia | 2024 to 2026 |
| **Bachelor's degree in computer systems engineering and IoT** | ISIMA, Mahdia | 2021 to 2024 |
| [Ethical Hacker](https://www.credly.com/badges/0dc437fe-317e-4e67-b08d-57cf4aabbce9) | Cisco | 2025 |
| [Introduction to Cybersecurity](https://www.credly.com/badges/bc6af51a-68d4-4261-a337-adf4aec5724e) | Cisco | 2025 |
| [English C1 Advanced, 67/100](https://cert.efset.org/fr/Bj6QYK) | EF SET | 2025 |
| [GitHub Career Essentials](https://www.linkedin.com/learning/certificates/8b3ae5799e4c29fbc8cb568490fb5228fb815fcb99b2d6315da4422f7decef2f) | GitHub | 2025 |

## Let's talk

I am open to positions in Europe and to freelance projects. Write to me in English, French or Arabic.

<p align="center">
  <a href="mailto:dawserbelgacem122@gmail.com"><img src="https://img.shields.io/badge/Write_to_me-ff6d5e?style=for-the-badge" alt="Write to me"></a>
  <a href="https://doosr.github.io/MyPortfolio/?lang=en"><img src="https://img.shields.io/badge/See_my_portfolio-0b3140?style=for-the-badge" alt="See my portfolio"></a>
</p>

<p align="center"><img src="https://komarev.com/ghpvc/?username=doosr&label=Profile%20views&color=0b3140&style=flat-square" alt="Profile views"></p>
