# AeroMind

A simulation-first autonomous drone navigation system combining
Vision-Language Models (VLMs), robotics, and classical navigation.

## Goal

Build a drone system that can understand natural-language commands,
perceive its environment, reason about goals, and autonomously
navigate toward them.

## Planned Stack

- ROS 2
- PX4
- Gazebo
- Docker
- Python / C++
- PyTorch
- Computer Vision
- Vision-Language Models
- Semantic Mapping
- Autonomous Navigation

## Architecture

User Command
    ↓
VLM / VLA
    ↓
Semantic Goal
    ↓
World Model
    ↓
Navigation Planner
    ↓
ROS 2
    ↓
PX4
    ↓
Gazebo
    ↓
Virtual Drone

## Current Status

🚧 Project initialized.

## Philosophy

Build the system from the ground up while understanding the
underlying robotics, software engineering, and machine-learning
concepts rather than treating the project as a collection of
black-box components.
