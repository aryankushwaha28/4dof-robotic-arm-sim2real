# 4dof-robotic-arm-sim2real
4-DOF robotic arm: ROS2/Gazebo sim-to-real vision pipeline, ESP32 hardware, and voice control.

## Overview
A 4-DOF robotic arm built end to end: simulation in ROS2 (Jazzy) + Gazebo, real hardware on ESP32 + SG90 servos, and a computer-vision pipeline trained purely in simulation and validated against real camera data (sim-to-real).

## Stack
- Simulation: ROS2 Jazzy, Gazebo
- Hardware: ESP32, SG90 servos, Iriun phone camera
- Vision: ONNX-exported cap-colour detector, trained on simulated images only
- Voice control: Whisper (speech-to-text) + local LLM via Ollama (qwen2.5:3b)
- Build: colcon --symlink-install, WSL + usbipd for ESP32 bridging

## Features
- Vision-guided pick-and-drop and colour sorting
- Follow mode on real hardware
- Voice-controlled commands end to end
