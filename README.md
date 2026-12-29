# Rafael Rodrigues

I studied Computer Engineering at the Polytechnic Institute of Guarda in Portugal and am now pursuing a master’s in Cybersecurity. I’m interested in how devices exchange data and how to test the reliability of those connections.

## [E-BRIDGE](https://github.com/RafaelRodrigues99/E-BRIDGE)

For my final-year project, I built an ESP32 bridge that lets a Solis inverter read measurements from an E-REDES smart meter. The two devices use different register maps. My firmware reads and validates the meter data, then translates it into the format the inverter expects.

I used non-blocking state machines to handle both RS-485 interfaces. In a **24-hour bench test** with a simulated meter and inverter, the system recorded **21 reception failures across more than 1.23 million inverter requests**.

**C++ · ESP32 · Modbus RTU · RS-485**

## [DDoS detection from network flows](https://github.com/RafaelRodrigues99/ddos-detection)

I compared a neural network and a Random Forest on 33,463 held-out flows from CIC-IDS2017. Both flagged one benign flow by mistake. The neural network missed four DDoS flows and the forest missed three. The [notebook](https://github.com/RafaelRodrigues99/ddos-detection/blob/main/ddos_detection.ipynb) shows how I prepared the data, evaluated both models and inspected individual predictions.

**Python · TensorFlow/Keras · scikit-learn · pandas**

## Other projects

| Project | What I built | Tools |
| --- | --- | --- |
| [Earth Satellite Simulator](https://github.com/RafaelRodrigues99/earth-satellite-simulator) | A 3D visualization of a circular orbit with adjustable radius and angular step. | Python, VPython |
| [DecidePorTi](https://github.com/RafaelRodrigues99/Aplicacao-PA) | An Android app that answers a user’s question with a randomly selected humorous reply in Portuguese. | Kotlin, Jetpack Compose, Material 3 |
