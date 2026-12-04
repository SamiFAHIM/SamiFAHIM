# Sami Fahim

**`AI agents | Computer vision | Machine learning`**

I'm an AI & Computer Vision Engineer at [Ecobloom](https://www.ecobloom.se/about-us) in Sweden. I build AI agents for greenhouse growers, and I lead the work on Eva, the company's AI agronomist. Before that I built robots for the [Eurobot](https://www.eurobot.org/) contest and studied engineering at INSA Lyon.

[CV](https://drive.google.com/file/d/172DzYXdLTB2Igoz-plZpV3Y5EyudRwoe/view?usp=drive_link) · [LinkedIn](https://www.linkedin.com/in/samifahim) · [Email](mailto:samifahim352@gmail.com) · +33 7 51 93 99 13

## Eva, an AI agronomist for greenhouse growers

A grower asks why plant health is dropping in one bay. Eva reads the data of that farm, finds heat stress every afternoon, and says what to change.

<p align="center"><a href="https://www.linkedin.com/posts/hamzaqadoumi_everyones-talking-about-ai-agents-agents-ugcPost-7469317812302348288-sjJT/"><img width="270" src="pictures/eva_answers_a_grower.gif" alt="A grower asks Eva why plant health is dropping in Bay 6. Eva finds heat stress and gives two actions."></a></p>

Eva works with climate sensors, multispectral cameras, yield data and the weather forecast, and it can also optimize the farm's energy use. It is part of EcoSense, Ecobloom's product, which is live in 14 countries and covers more than 60 crop varieties. I lead the project and I still work on it.

- **The first version spoke MCP.** Growers chat with Eva inside the EcoSense dashboard. At first, Eva read the dashboard's database through <mark>MCP Toolbox for Databases</mark>, Google's open-source MCP server. Each client's data stays isolated from the others.
- **Now Eva writes code instead of picking from fixed tools.** It follows <mark>CodeAct</mark>, from the paper [*Executable Code Actions Elicit Better LLM Agents*](https://arxiv.org/abs/2402.01030) (ICML 2024): the agent acts by writing Python, not by filling in one JSON tool call at a time. Across 17 LLMs, the paper measured <mark>up to 20% higher success</mark> than the usual JSON or text actions.
- **The code runs in an isolated sandbox.** It reads farm data only through a <mark>controlled query layer</mark>, never straight from the database.
- **It is built on open-source frameworks.** <mark>Google ADK</mark> (Agent Development Kit) runs the agent: the reasoning loop, chat sessions stored in Postgres, plugins that hook into every model and tool call, skills that Eva loads only when a question needs them, and the API server that the dashboard calls. <mark>LiteLLM</mark> gives ADK one interface to more than 100 model providers.
- **Every change is measured.** I evaluate Eva with <mark>ADK eval</mark>. Rubric-based evaluation grades the answers, and trajectory evaluation checks the steps that led to them.

[Watch the clip on LinkedIn](https://www.linkedin.com/posts/hamzaqadoumi_everyones-talking-about-ai-agents-agents-ugcPost-7469317812302348288-sjJT/)

<sub>Clip by Ecobloom.</sub>

## Computer vision at Ecobloom

One model has to find a lettuce seedling, a tray of herbs, and everything in between. I built the whole pipeline behind it, from the first annotated photo to the model running in production on CPU.

<p align="center"><img width="60%" src="pictures/plant_segmentation_on_farm_photos.webp" alt="A line sweeps over four photos of different crops and the plants turn green behind it."></p>

<p align="center"><sub>Output of the model, on cropped and recolored photos.</sub></p>

<img width="100%" src="pictures/segmentation_pipeline.svg" alt="Six steps: prepare the data, annotate with SAM and a person, train on GPU, optimize for CPU, deploy, monitor.">

- Annotation has a human in the loop: the tool suggests points, SAM draws a mask, and a person corrects it.
- The trained model is exported to ONNX and runs on CPU.
- I also built other computer vision models, among them a detector for very small insects using SAHI (slicing aided hyper inference), and an object detector based on Faster R-CNN.

## Now building: GymSpotter, a personal project

Your gym's machines remember every set you do. What if you could ask them?

I'm building it to solve a problem I have myself. At the gym, I rarely know what I did last time, or what to aim for in my next set to keep progressing. Other things are even harder to put a number on, like how well I performed an exercise.

GymSpotter is for people who train, and for trainers who follow the progress of their trainees.

*In the making. To be continued...*

## Code you can read

| Project | What it does | Built with |
|---|---|---|
| **[Single-pixel image reconstruction](https://github.com/SamiFAHIM/image_recontruction_ML/tree/tdsi/2024_tdsi)** | An encoder-based model for the open source library **SPyRiT**, trained end to end | PyTorch |
| **[Robot control software](https://github.com/SamiFAHIM/Robot-controlling-project)** | Controls a contest robot with image recognition | C++, Python, ROS |
| **[Behavior tree and navigation](https://github.com/SamiFAHIM/robot-behavioral-tree-and-Nav-Stack/tree/main)** | Decides what the robot does next and where it drives | C++, Python, ROS |
| **[Small contest robots](https://github.com/SamiFAHIM/Multi-tasking-and-RTOS-for-Robotics)** | Run several tasks at once on an ESP32 | C++, FreeRTOS |

<details><summary>Student projects in electronics and Java</summary>

- [Control of a single-phase DC/AC inverter](https://github.com/SamiFAHIM/Uninterrupted-power-supply), MATLAB and Simulink
- [RF power amplifier](https://github.com/SamiFAHIM/ADS_project_amplifier_design), ADS
- [Boost converter](https://github.com/SamiFAHIM/Boost-converter-design), LTspice
- [A particle game](https://github.com/Iman974/Algo_Proj2A), Java

</details>

## Skills

**AI agents** Google ADK, MCP, sandboxed code execution, agent evaluation, Langfuse<br>
**Vision and machine learning** PyTorch, TensorFlow, scikit-learn, OpenCV, ONNX<br>
**Software** Python, C, C++, SQL, Django, Git, Linux<br>
**AI-assisted development** Claude Code (skills, hooks, subagents, MCP servers), OpenAI Codex, GitHub Copilot<br>
**Embedded** STM32, PIC32, Raspberry Pi, ESP32, FreeRTOS, ROS

## Background

**INSA Lyon**, Master of Science in Engineering (Diplôme d'ingénieur), image processing and machine learning (2020 to 2025)<br>
**RTE**, apprentice engineer: a 2-year study to redesign technician training, handling a budget of about €1 million<br>
**Clubelek**, president of an association of 80 members (2022 to 2023)

French and Arabic (native), English (professional), Swedish (basics)
