# Ayoub Chafi

Applied Artificial Intelligence student at FH Westküste, specialisation
**KI & Embedded Systems**, based in Itzehoe, Germany.

My focus is **AI on small devices**: sensors, signal processing and tiny
models that could run on a microcontroller — no cloud needed.

## Main project

### [TinyVoice Keyword Spotting](https://github.com/Ayoubchafi7/tinyvoice-keyword-spotting) *(v1.0)*

Recognition of six spoken commands ("on", "off", "up", "down", "stop",
"go") from one-second clips, with a tiny neural network designed for
microcontrollers.

- Google Speech Commands dataset, 22,982 clips
- MFCC features computed by hand in Python and in C99
- First CNN: 152,966 parameters, **90.25 % test accuracy**,
  hand-made int8 quantisation to 149.9 KB at the same accuracy
- Smaller model: 38,470 parameters, 86.16 % test accuracy,
  int8 quantisation down to **37.8 KB** (86.04 %)
- Confusion matrix, noise-robustness analysis, demo script
- 82 Python tests and C tests, running in CI on every push

## More projects

- [C Embedded Sensor Simulator](https://github.com/Ayoubchafi7/c-embedded-sensor-simulator)
  Embedded C temperature sensor with ring buffer, moving-average filter,
  state machine (NORMAL / WARNING / ALARM), Makefile and tests.
- [Python Sensor Data Logger](https://github.com/Ayoubchafi7/python-sensor-data-logger)
  Simulated sensor readings, CSV export, statistics, z-score anomaly
  detection, temperature/humidity chart and JSON configuration file,
  with CLI and unit tests.
- [Java Task Manager — SmartTask](https://github.com/Ayoubchafi7/java-task-manager)
  Object-oriented Java application with Maven and JUnit 5: tasks and
  calendar, dependency graph with cycle detection, critical path,
  sweep-line conflict detection, knapsack day planner, events,
  CSV persistence, 15 tests and 81.21 % line coverage.
- [SQL Sensor Database](https://github.com/Ayoubchafi7/sql-sensor-database)
  Relational database for IoT sensor measurements: schema design with
  ER diagram, joins, analytics views, indexes with a measured
  before/after benchmark.

## Skills

- **Python** — data processing, MFCC/audio features, model training, testing
- **C** — embedded programming, sensors, ring buffers, filters,
  state machines, FFT (C++ basics)
- **Java** — object-oriented design, algorithms, Maven, JUnit 5
- **SQL** — relational databases, joins, views, indexes, analytics queries
- **Tools** — Git, GitHub Actions, Linux, Software Engineering

## Languages

German C1 · English B2 · Arabic (native)
