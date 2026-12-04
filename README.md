# Sami Fahim

**`AI agents | Computer vision | Machine learning`**

I'm an AI & Computer Vision Engineer at [Ecobloom](https://www.ecobloom.se/about-us) in Sweden. I build AI agents for greenhouse growers, and I lead the work on Eva, the company's AI agronomist. Before that I built robots for the [Eurobot](https://www.eurobot.org/) contest and studied engineering at INSA Lyon.

[CV](https://drive.google.com/file/d/172DzYXdLTB2Igoz-plZpV3Y5EyudRwoe/view?usp=drive_link) · [LinkedIn](https://www.linkedin.com/in/samifahim) · [Email](mailto:samifahim352@gmail.com) · +33 7 51 93 99 13

## Eva, an AI agronomist for greenhouse growers

<a href="https://www.linkedin.com/posts/hamzaqadoumi_everyones-talking-about-ai-agents-agents-ugcPost-7469317812302348288-sjJT/"><img align="right" width="270" src="pictures/eva_answers_a_grower.gif" alt="A grower asks Eva why plant health is dropping in Bay 6. Eva finds heat stress and gives two actions."></a>

A grower asks why plant health is dropping in one bay. Eva reads the data of that farm, finds heat stress every afternoon, and says what to change.

Eva is a data agent built with Google ADK. It works with climate sensors, multispectral cameras, yield data and the weather forecast, and it can also optimize the farm's energy use. It is part of EcoSense, Ecobloom's product, which is live in 12 countries and covers more than 60 crop varieties.

I lead the project and I still work on it.

- The first version queried the database through an MCP server. Eva now writes its own analysis code and runs it in a sandbox, a pattern known as [CodeAct](https://arxiv.org/abs/2402.01030). It can answer questions that no tool was written for.
- I evaluate it with ADK eval. Rubric-based evaluation grades the answers, and trajectory evaluation checks the steps that led to them.

[Watch the clip on LinkedIn](https://www.linkedin.com/posts/hamzaqadoumi_everyones-talking-about-ai-agents-agents-ugcPost-7469317812302348288-sjJT/)

<sub>Clip by Ecobloom.</sub>

<br clear="right">

## Computer vision at Ecobloom

One model has to find a lettuce seedling, a tray of herbs, and everything in between. I built the whole pipeline behind it, from the first annotated photo to the model running in production on CPU.

<img width="100%" src="pictures/plant_segmentation_on_farm_photos.webp" alt="A line sweeps over four photos of different crops and the plants turn green behind it.">

<sub>Output of the model, on cropped and recolored photos.</sub>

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
| **[Single-pixel image reconstruction](https://github.com/SamiFAHIM/image_recontruction_ML/tree/tdsi/2024_tdsi)** | An encoder-based model for the open source library **spirit**, trained end to end | PyTorch |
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
