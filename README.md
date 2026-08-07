# GZ Weather System

A lightweight collection of realistic **Rain** and **Snow** simulation worlds for **Gazebo Sim (Harmonic)** built using Gazebo Sim's built-in **ParticleEmitter** system. This repository demonstrates how particle-based weather effects can be integrated into robotic simulation environments without requiring custom rendering plugins or external weather packages.

The primary objective of this project is to provide reusable, configurable, and easy-to-integrate weather environments for robotics research, autonomous navigation, perception, and simulation. The repository is released as an **open-source project** for the robotics community and is intended to serve as a foundation for future contributions to the official Gazebo Sim ecosystem.

---

# Features

* 🌧️ Realistic rain simulation using Gazebo Sim's built-in ParticleEmitter system.
* ❄️ Realistic snowfall using Gazebo Sim's built-in ParticleEmitter system.
* ⚡ Runtime control of particle emission through Gazebo Transport topics.
* 🛠️ No custom rendering plugins required.
* 🚀 Compatible with Gazebo Sim Harmonic.
* 📦 Lightweight and reusable SDF worlds.
* 🔧 Easily customizable particle properties including emission rate, lifetime, velocity, and particle size.

---

# Repository Structure

```text
gz_weather_system/
├── README.md
└── worlds/
    ├── rain_final.sdf
    └── snow_final.sdf
```

---

# Included Worlds

## 🌧️ Rain

This world demonstrates realistic rainfall using Gazebo Sim's built-in ParticleEmitter system. Rain particles are generated from an overhead emitter with configurable emission rate, velocity, particle lifetime, and visual appearance. The emitter can be enabled or disabled dynamically during simulation using Gazebo Transport messages.

---

## ❄️ Snow

This world demonstrates realistic snowfall using Gazebo Sim's built-in ParticleEmitter system. Snow particles are configured with slower falling speeds and longer lifetimes to create a natural snowfall effect. The snowfall intensity can be modified during runtime by changing the particle emission rate.

---

# Requirements

* Ubuntu 24.04
* Gazebo Sim Harmonic
* Gazebo Transport

---

# Running the Examples

### Launch Rain

```bash
gz sim worlds/rain_final.sdf
```

### Launch Snow

```bash
gz sim worlds/snow_final.sdf
```

---

# Runtime Control

## Disable Rain

```bash
gz topic -t "/model/rain_system/link/rain_link/particle_emitter/emitter/cmd" \
-m gz.msgs.ParticleEmitter \
-p "name:'emitter', emitting:{data:false}"
```

## Enable Rain

```bash
gz topic -t "/model/rain_system/link/rain_link/particle_emitter/emitter/cmd" \
-m gz.msgs.ParticleEmitter \
-p "name:'emitter', emitting:{data:true}"
```

## Increase Snowfall

```bash
gz topic -t "/model/snow_system/link/snow_link/particle_emitter/emitter/cmd" \
-m gz.msgs.ParticleEmitter \
-p "name:'emitter', rate:{data:5000}"
```

## Reduce Snowfall

```bash
gz topic -t "/model/snow_system/link/snow_link/particle_emitter/emitter/cmd" \
-m gz.msgs.ParticleEmitter \
-p "name:'emitter', rate:{data:500}"
```

---

# Open Source Project

This repository is released as an **open-source project** for the Gazebo Sim and robotics communities. Its goal is to provide realistic and reusable weather simulation examples that can be adopted, extended, and integrated into robotics research and educational projects.

The project also serves as a foundation for future **upstream contributions** to the official Gazebo Sim ecosystem by providing practical weather simulation examples based on the built-in ParticleEmitter framework.

Contributions, suggestions, and improvements from the community are welcome.

---

🎥 Demo Video
https://youtu.be/P92mhkFQjMM

---
# Contributors

This project was developed with **equal contribution** from:

* **Aachal Sharma**
* **Rahul Gupta**

---

# References

This project is based on the capabilities provided by Gazebo Sim's built-in **ParticleEmitter** framework.

The implementation was inspired by and developed with reference to the official Gazebo Sim documentation and examples, including the atmospheric **Fog** example.

* **Gazebo Sim ParticleEmitter Documentation**
  https://gazebosim.org/api/sim/7/particle_emitter.html

Special thanks to the Gazebo Sim developers for providing the built-in rendering and particle systems that make these weather simulations possible.

---

# Future Work

Planned extensions include:

* 🌫️ Fog world
* 🌪️ Wind effects
* ⛈️ Dynamic weather switching
* 🌦️ Weather transition system
* 📦 Additional reusable weather environments for Gazebo Sim

---

# License

This project is released under the **MIT License**.
