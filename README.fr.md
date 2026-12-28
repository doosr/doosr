<a href="https://doosr.github.io/MyPortfolio/?lang=fr">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner.png">
    <img src="assets/banner.webp" width="100%" alt="Belgacem Dawser, développeur IoT et Full Stack. La voiture 3D du projet Inovaria OBD II tourne à côté du titre.">
  </picture>
</a>

<p align="center">
  <a href="https://doosr.github.io/MyPortfolio/?lang=fr"><img src="https://img.shields.io/badge/Portfolio-ff6d5e?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/belgacem-dawser-0a8578195/"><img src="https://img.shields.io/badge/LinkedIn-0b3140?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:dawserbelgacem122@gmail.com"><img src="https://img.shields.io/badge/Email-0b3140?style=for-the-badge" alt="Email"></a>
  <a href="https://doosr.github.io/MyPortfolio/assets/cv/CV_Belgacem_Dawser.pdf"><img src="https://img.shields.io/badge/CV-0b3140?style=for-the-badge" alt="CV en français, PDF"></a>
</p>

<p align="center"><img src="assets/typing.fr.svg" width="700" alt="Diagnostic automobile, télémétrie de chariots, IA embarquée et traduction de la langue des signes"></p>

Je construis des produits connectés de bout en bout : le firmware de l'appareil, le serveur, l'interface web et l'IA qui lit les données. Je travaille chez **Inovaria Tech** à Sousse, en Tunisie, et j'ai un mastère professionnel en développement des services IoT.

[Read in English](README.md)

## Ce que je fais

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-iot.svg" width="64" alt="">
      <br><br><b>Objets connectés</b><br>
      Firmware C++ sur ESP32, capteurs industriels, MQTT et suivi en direct
      <br><br><code>ESP32</code> <code>Arduino</code> <code>Raspberry Pi</code> <code>MQTT</code>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-web.svg" width="64" alt="">
      <br><br><b>Web et mobile</b><br>
      Serveurs Node.js, interfaces React, applications Flutter et tableaux de bord en temps réel
      <br><br><code>React</code> <code>Node.js</code> <code>Flutter</code> <code>MongoDB</code>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/icon-ai.svg" width="64" alt="">
      <br><br><b>IA et vision</b><br>
      Vision par ordinateur, détection d'anomalies et modèles qui tournent sur l'appareil
      <br><br><code>Python</code> <code>Keras</code> <code>OpenCV</code> <code>SVM</code>
    </td>
  </tr>
</table>

## Mon projet en cours

<table>
  <tr>
    <td width="50%"><a href="https://github.com/doosr/OBD-II"><img src="assets/obd.webp" width="100%" alt="Jumeau numérique 3D d'une voiture dans l'application Inovaria OBD II"></a></td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/doosr/OBD-II">Inovaria OBD II</a></h3>
      Diagnostic automobile pour les garages. On branche le boîtier, on met le contact, et l'application affiche le véhicule, ses codes défaut et ses données en direct.
      <br><br>
      • Détecte automatiquement CAN, KWP2000 et ISO 9141<br>
      • Plus de 12 000 codes défaut<br>
      • Diagnostic par IA, avec les causes probables et les contrôles à faire
      <br><br>
      <code>C++</code> <code>ESP32</code> <code>Node.js</code> <code>WebSocket</code> <code>React</code> <code>Three.js</code> <code>Supabase</code>
    </td>
  </tr>
</table>

```mermaid
flowchart LR
  A[Véhicule<br>prise OBD-II] --> B[Boîtier ESP32<br>C++]
  B --> C[Serveur<br>Node.js, WebSocket]
  C --> D[Application web<br>React, Three.js]
  C --> E[Diagnostic par IA]
  C --> F[(Supabase)]
```

## Projets choisis

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/Predictive_maintenance"><img src="assets/maintenance.webp" width="100%" alt="Tableau de bord de maintenance prédictive"></a>
      <h3><a href="https://github.com/doosr/Predictive_maintenance">Maintenance prédictive</a></h3>
      IA embarquée qui détecte les anomalies sur des machines industrielles, avec un tableau de bord 3D et la réalité augmentée.<br>
      <b>98,5 % de précision, 152 ms de latence</b>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/SignLanguageApp_Build"><img src="assets/signlanguage.webp" width="100%" alt="L'application SignLanguage reconnaît un signe de la main"></a>
      <h3><a href="https://github.com/doosr/SignLanguageApp_Build">SignLanguage</a></h3>
      Application mobile qui traduit la langue des signes en texte et en voix, et inversement, sans connexion.<br>
      <b>90,3 % de précision sur les lettres, 75 ms de latence</b>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://chariottelemetry-inovaria.onrender.com/"><img src="assets/forklift.webp" width="100%" alt="Page d'accueil de la télémétrie de chariots"></a>
      <h3><a href="https://chariottelemetry-inovaria.onrender.com/">Télémétrie de chariots</a></h3>
      Moteur, GPS, carburant et obstacles en direct pour une flotte de chariots élévateurs. Mon stage de mastère chez Inovaria Tech.<br>
      <b>Démo en ligne, environ 40 s de chargement</b>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/doosr/frontend_agro"><img src="assets/smartplant.webp" width="100%" alt="Tableau de bord SmartPlant AI"></a>
      <h3><a href="https://github.com/doosr/frontend_agro">SmartPlant AI</a></h3>
      Irrigation intelligente avec suivi du sol et détection d'anomalies sur les plantes.<br>
      <b>40 % d'eau en moins</b>
    </td>
  </tr>
</table>

### Comment marche chaque projet

Ouvrez un projet pour voir le problème, la solution et les résultats.

<details>
<summary><b>Maintenance prédictive, IA embarquée et réalité augmentée</b></summary>
<br>

<img src="https://img.shields.io/badge/Pr%C3%A9cision-98%2C5_%25-2ea043?style=flat-square" alt="Précision : 98,5 %"> <img src="https://img.shields.io/badge/Latence-152_ms-1f9fb5?style=flat-square" alt="Latence : 152 ms"> <img src="https://img.shields.io/badge/Disponibilit%C3%A9-99%2C9_%25-2ea043?style=flat-square" alt="Disponibilité : 99,9 %">

**Problème :** Les machines industrielles tombent en panne sans prévenir, et l'arrêt coûte cher.

**Solution :** Des capteurs alimentent un modèle qui tourne près de la machine. Un tableau de bord 3D et une application de réalité augmentée montrent le problème.

```text
Appareil    ESP32, Raspberry Pi, Python, SVM
Serveur     Node.js, MQTT, InfluxDB
Interface   Tableau de bord Three.js, application Unity AR
```

- 98,5 % de précision en détection d'anomalies, pour un objectif de 90 %
- 152 ms entre la mesure et l'alerte, pour un objectif de 200 ms
- 99,9 % de disponibilité pendant les tests

[Code et documentation](https://github.com/doosr/Predictive_maintenance)

</details>

<details>
<summary><b>SignLanguage, traduction de la langue des signes en temps réel</b></summary>
<br>

<img src="https://img.shields.io/badge/Lettres-90%2C3_%25-2ea043?style=flat-square" alt="Lettres : 90,3 %"> <img src="https://img.shields.io/badge/Mots-78%2C5_%25-2ea043?style=flat-square" alt="Mots : 78,5 %"> <img src="https://img.shields.io/badge/Latence-75_ms-1f9fb5?style=flat-square" alt="Latence : 75 ms"> <img src="https://img.shields.io/badge/Vitesse-24_images%2Fs-1f9fb5?style=flat-square" alt="Vitesse : 24 images par seconde">

**Problème :** Les personnes sourdes et entendantes n'ont souvent pas de langue commune.

**Solution :** Une application Flutter suit la main, reconnaît le signe et le prononce. Le mode inverse transforme la voix ou le texte en signes.

```text
Application Flutter, Dart, synthèse vocale
IA          MediaPipe, TensorFlow Lite, LSTM pour les mots
Caméra      Téléphone ou ESP32-CAM externe
```

- Français, anglais et arabe
- Les modèles de reconnaissance tournent sur le téléphone, sans connexion

[Code](https://github.com/doosr/SignLanguageApp_Build) · [Présentation](https://doosr.github.io/SignLanguageApp_Build/)

</details>

<details>
<summary><b>Télémétrie de chariots, Inovaria Tech</b></summary>
<br>

<img src="https://img.shields.io/badge/Type-IoT_industriel-ff6d5e?style=flat-square" alt="Type : IoT industriel"> <img src="https://img.shields.io/badge/Donn%C3%A9es-Temps_r%C3%A9el-1f9fb5?style=flat-square" alt="Données : temps réel">

**Problème :** Les responsables de flotte ne voient pas l'état de leurs chariots pendant le travail.

**Solution :** Un ESP32 sur le chariot lit les capteurs et envoie les mesures à un tableau de bord web pour toute la flotte.

```text
Appareil    ESP32, C/C++, GPS, capteurs industriels
Serveur     Node.js, Express, MongoDB, MQTT, WebSocket
Interface   Tableau de bord web en temps réel
```

- Température moteur, pression d'huile, carburant et vitesse
- Position GPS avec zones de travail et alertes
- Détection d'obstacles à l'arrière

[Démo en ligne](https://chariottelemetry-inovaria.onrender.com/), environ 40 s de chargement

</details>

<details>
<summary><b>SmartPlant AI, irrigation intelligente</b></summary>
<br>

<img src="https://img.shields.io/badge/Eau-40_%25_en_moins-2ea043?style=flat-square" alt="Eau : 40 % en moins">

**Problème :** Arroser à heures fixes gaspille de l'eau.

**Solution :** Les capteurs du sol et les photos des plantes indiquent quand arroser, en automatique ou à la main.

```text
Appareil    ESP32, capteurs DHT22
Serveur     Node.js, WebSocket, MongoDB
IA          Python, détection d'anomalies sur les plantes
Interface   Tableau de bord React
```

- 40 % d'eau en moins
- Conseils à partir des données du sol et des plantes

[Interface](https://github.com/doosr/frontend_agro) · [Serveur](https://github.com/doosr/backendagro) · [Module IA](https://github.com/doosr/module_ia_agro)

</details>

<details>
<summary><b>CyberScam Sentinel, surveillance de sécurité</b></summary>
<br>

<img src="https://img.shields.io/badge/Domaine-Cybers%C3%A9curit%C3%A9-ff6d5e?style=flat-square" alt="Domaine : cybersécurité">

**Problème :** Les journaux de sécurité sont longs, et les attaques s'y cachent.

**Solution :** Une application Windows lance des honeypots et collecte ce qu'ils captent, puis un assistant IA l'explique.

```text
Application   Python, interface de bureau
Sécurité      Honeypots, analyse des journaux et des vulnérabilités
IA            Analyse des journaux et contre-mesures proposées
```

- Collecte les adresses IP, les ports et les journaux de connexion
- Rédige automatiquement des rapports d'enquête

[Code du serveur](https://github.com/doosr/sentinel-backend)

</details>

<details>
<summary><b>AlphaCare, bracelet de sécurité pour bébés</b></summary>
<br>

<img src="https://img.shields.io/badge/Reconnaissance_des_pleurs-95_%25-2ea043?style=flat-square" alt="Reconnaissance des pleurs : 95 %">

**Problème :** Les parents veulent savoir que leur bébé va bien quand ils sont dans une autre pièce.

**Solution :** Un bracelet connecté suit les signes vitaux, reconnaît les pleurs et prévient les parents sur leur téléphone.

```text
Appareil    ESP32-CAM
IA          TensorFlow Lite
Interface   Application Flutter, React, Node.js, MongoDB
```

- 95 % de précision en reconnaissance des pleurs

[Code](https://github.com/doosr/Alpha_Care)

</details>

<details>
<summary><b>Classification des stades d'Alzheimer</b></summary>
<br>

<img src="https://img.shields.io/badge/Pr%C3%A9cision-92_%25-2ea043?style=flat-square" alt="Précision : 92 %">

**Problème :** Lire des images IRM demande du temps et de l'expertise.

**Solution :** Un modèle de deep learning classe les images IRM selon le stade de la maladie.

```text
IA          Python, TensorFlow, Keras, CNN
Données     Images IRM de Kaggle
```

- 92 % de précision en classification. C'est un projet d'étude, pas un dispositif médical

[Notebook](https://github.com/doosr/Alzheimerdataset)

</details>

**Autres projets :** [Inspection de circuits imprimés](https://github.com/doosr/pcb-detection) · [StockMaster Pro](https://github.com/doosr/StockMaster-Pro) · [Site de commande pour restaurant](https://github.com/doosr/mon-site) · [Application web CRM](https://github.com/doosr/cloud) · [Montre ESP32](https://github.com/doosr/Digital-Watch)

## Mes outils

<img src="assets/stack.svg" width="100%" alt="C et C++, ESP32, Arduino, Raspberry Pi, MQTT, Unity, JavaScript, Python, Java, C#, Dart, HTML5, CSS3, React, Next.js, Node.js, Express, Socket.IO, Three.js, Flutter, .NET, TensorFlow, Keras, scikit-learn, OpenCV, MongoDB, InfluxDB, Supabase, SQL Server, Firebase, Power BI, Docker, Git">

## Formation et certificats

| | Où | Quand |
|---|---|---|
| **Mastère professionnel en développement des services IoT** | ISET Mahdia | 2024 à 2026 |
| **Licence en ingénierie des systèmes informatiques et Internet des objets** | ISIMA, Mahdia | 2021 à 2024 |
| [Ethical Hacker](https://www.credly.com/badges/0dc437fe-317e-4e67-b08d-57cf4aabbce9) | Cisco | 2025 |
| [Introduction to Cybersecurity](https://www.credly.com/badges/bc6af51a-68d4-4261-a337-adf4aec5724e) | Cisco | 2025 |
| [Anglais C1 avancé, 67/100](https://cert.efset.org/fr/Bj6QYK) | EF SET | 2025 |
| [GitHub Career Essentials](https://www.linkedin.com/learning/certificates/8b3ae5799e4c29fbc8cb568490fb5228fb815fcb99b2d6315da4422f7decef2f) | GitHub | 2025 |

## Contact

Je suis ouvert aux postes en Europe et aux projets freelance. Écrivez-moi en français, en anglais ou en arabe.

<p align="center">
  <a href="mailto:dawserbelgacem122@gmail.com"><img src="https://img.shields.io/badge/M%27%C3%A9crire-ff6d5e?style=for-the-badge" alt="M'écrire"></a>
  <a href="https://doosr.github.io/MyPortfolio/?lang=fr"><img src="https://img.shields.io/badge/Voir_mon_portfolio-0b3140?style=for-the-badge" alt="Voir mon portfolio"></a>
</p>

<p align="center"><img src="https://komarev.com/ghpvc/?username=doosr&label=Visites%20du%20profil&color=0b3140&style=flat-square" alt="Visites du profil"></p>
