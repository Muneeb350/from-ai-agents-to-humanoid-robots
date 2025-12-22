# Physical AI & Humanoid Robotics Course

This documentation website provides comprehensive learning materials for ROS 2 as the robotic nervous system, designed for intermediate to advanced software developers and AI engineers transitioning into robotics.

## Overview

This course covers Module 1: The Robotic Nervous System (ROS 2), which introduces:

- ROS 2 as the nervous system of humanoid robots
- Core communication primitives (Nodes, Topics, Services, Actions)
- Integration with physical actuators and sensors
- Real-time considerations and best practices

## Installation

```bash
npm install
```

## Local Development

```bash
npm start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
npm run build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

Using SSH:

```bash
USE_SSH=true DEPLOYMENT_BRANCH=gh-pages npm run deploy
```

Not using SSH:

```bash
GH_TOKEN=<GITHUB_TOKEN> DEPLOYMENT_BRANCH=gh-pages npm run deploy
```

For more details, see [Docusaurus deployment documentation](https://docusaurus.io/docs/deployment).

## Course Structure

The course is organized into modules:

- **Module 1**: The Robotic Nervous System (ROS 2) - Current module covering the fundamentals
- Additional modules will cover advanced robotics topics in future releases
