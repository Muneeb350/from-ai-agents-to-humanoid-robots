---
title: "Chapter 1: Gazebo Fundamentals"
description: "Introduction to Gazebo physics simulation for humanoid robots"
---

# Chapter 1: Gazebo Fundamentals

## Learning Outcomes

By the end of this chapter, you will be able to:
- Understand the core concepts of the Gazebo physics engine
- Configure gravity and physics properties for humanoid robot simulation
- Implement collision detection in virtual environments
- Create basic physics simulations with realistic behavior

## Introduction to Gazebo Physics Engine

Gazebo is a powerful physics simulation engine that provides realistic simulation capabilities for robotics applications. For humanoid robot development, Gazebo offers:

- Advanced physics simulation with multiple physics engines (ODE, Bullet, SimBody)
- Realistic gravity and collision modeling
- Sensor simulation capabilities
- High-fidelity rendering options

### Physics Engine Options

Gazebo supports multiple physics engines, each with different characteristics:

1. **ODE (Open Dynamics Engine)**: Default engine, good balance of speed and accuracy
2. **Bullet**: Fast multi-core simulation, good for complex scenes
3. **SimBody**: High accuracy for biomechanical simulations

For humanoid robots, ODE is typically recommended as it provides a good balance between computational efficiency and accuracy for complex articulated models.

### World Definition

A Gazebo simulation consists of a world file (typically `.world`) that defines:
- Physical properties (gravity, atmosphere)
- Models (robots, objects, environments)
- Plugins (sensors, controllers)
- Lighting and visual effects

## Physics Configuration

### Gravity Settings

Gravity configuration is crucial for realistic humanoid robot simulation. The default gravity setting in Gazebo is typically Earth's gravity (9.81 m/s²), but this can be customized based on your simulation requirements.

#### Default Gravity

The default gravity vector in Gazebo is set to:
```
gravity: [0, 0, -9.8]
```

This represents Earth's gravity pulling objects downward along the Z-axis at 9.8 m/s².

#### Custom Gravity Configuration

To change gravity settings, you can modify the world file:

```xml
<sdf version='1.6'>
  <world name='default'>
    <!-- Set custom gravity -->
    <gravity>0 0 -5.0</gravity>

    <!-- Rest of world configuration -->
  </world>
</sdf>
```

#### Gravity for Different Environments

For humanoid robots, consider these gravity settings:
- Earth: [0, 0, -9.8] m/s²
- Moon: [0, 0, -1.62] m/s²
- Mars: [0, 0, -3.71] m/s²
- Zero gravity: [0, 0, 0] m/s²

#### Gravity in Model Files

Gravity can also be controlled at the model level:

```xml
<model name="humanoid_robot">
  <gravity>1</gravity>  <!-- Enable/disable gravity for this model -->
  <!-- Model configuration -->
</model>
```

#### Practical Considerations

- Lower gravity settings can make robot locomotion more stable during testing
- Higher gravity requires more robust control algorithms
- Zero gravity is useful for testing upper-body manipulation tasks

### Collision Detection

Collision detection in Gazebo involves:

- Collision geometries for different shapes
- Contact detection between objects
- Material properties affecting collision response

#### Collision Geometries

Gazebo supports several collision geometry types:

1. **Box**: Rectangular collision volumes
2. **Sphere**: Spherical collision volumes
3. **Cylinder**: Cylindrical collision volumes
4. **Mesh**: Complex shapes based on 3D models
5. **Plane**: Infinite flat surfaces

#### Collision Properties

Collision properties are defined in model files:

```xml
<link name="link_name">
  <collision name="collision">
    <geometry>
      <box>
        <size>1.0 1.0 1.0</size>
      </box>
    </geometry>
    <surface>
      <friction>
        <ode>
          <mu>1.0</mu>
          <mu2>1.0</mu2>
        </ode>
      </friction>
      <bounce>
        <restitution_coefficient>0.1</restitution_coefficient>
        <threshold>100000</threshold>
      </bounce>
      <contact>
        <ode>
          <soft_cfm>0.000001</soft_cfm>
          <soft_erp>0.2</soft_erp>
          <kp>10000000</kp>
          <kd>1</kd>
        </ode>
      </contact>
    </surface>
  </collision>
</link>
```

#### Contact Detection

Contacts between objects can be monitored using Gazebo's contact sensor:

```xml
<sensor name="contact_sensor" type="contact">
  <always_on>1</always_on>
  <contact>
    <collision>link_name/collision</collision>
  </contact>
  <update_rate>30</update_rate>
</sensor>
```

#### Collision Performance Considerations

For humanoid robots with many links:
- Use simpler geometries (boxes, spheres) for collision instead of complex meshes
- Adjust contact parameters for stability
- Consider using collision groups to optimize detection
- Balance accuracy with simulation performance

## Hands-on Exercise

In this exercise, you'll configure a simple physics simulation with gravity and collision detection for a basic humanoid model.

### Exercise Objectives

- Configure a basic world with custom gravity
- Create a simple humanoid model with collision properties
- Test collision detection between objects
- Observe the effects of different physics parameters

### Step 1: Create a Basic World File

Create a world file named `simple_humanoid.world` with custom gravity:

```xml
<?xml version="1.0" ?>
<sdf version="1.6">
  <world name="simple_humanoid_world">
    <!-- Set gravity to Earth's gravity -->
    <gravity>0 0 -9.8</gravity>

    <!-- Include a ground plane -->
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <!-- Include lighting -->
    <include>
      <uri>model://sun</uri>
    </include>

    <!-- Add a simple box for testing -->
    <model name="test_box">
      <pose>0 0 1 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry>
            <box>
              <size>0.2 0.2 0.2</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>0.2 0.2 0.2</size>
            </box>
          </geometry>
        </visual>
        <inertial>
          <mass>1.0</mass>
          <inertia>
            <ixx>0.00133</ixx>
            <iyy>0.00133</iyy>
            <izz>0.00133</izz>
          </inertia>
        </inertial>
      </link>
    </model>
  </world>
</sdf>
```

### Step 2: Create a Simple Humanoid Model

Create a basic humanoid model with collision properties for each link:

```xml
<?xml version="1.0" ?>
<sdf version="1.6">
  <model name="simple_humanoid">
    <link name="base_link">
      <pose>0 0 1.0 0 0 0</pose>
      <inertial>
        <mass>5.0</mass>
        <inertia>
          <ixx>0.1</ixx>
          <iyy>0.1</iyy>
          <izz>0.1</izz>
          <ixy>0</ixy>
          <ixz>0</ixz>
          <iyz>0</iyz>
        </inertia>
      </inertial>
      <visual name="visual">
        <geometry>
          <box>
            <size>0.3 0.3 0.3</size>
          </box>
        </geometry>
      </visual>
      <collision name="collision">
        <geometry>
          <box>
            <size>0.3 0.3 0.3</size>
          </box>
        </geometry>
      </collision>
    </link>
  </model>
</sdf>
```

### Step 3: Launch the Simulation

1. Save the world file in `~/.gazebo/models/simple_humanoid_world/`
2. Save the model file in `~/.gazebo/models/simple_humanoid/`
3. Launch Gazebo with: `gazebo simple_humanoid.world`
4. Observe how the box falls due to gravity and collides with the ground

### Step 4: Experiment with Parameters

- Change the gravity value in the world file to see how it affects the falling object
- Modify the collision geometry to see how it affects contact detection
- Adjust the mass and inertia values to see how they affect motion

### Exercise Verification

After completing this exercise, you should be able to:
- Create and configure a basic Gazebo world with custom physics properties
- Define collision geometries for robot models
- Observe the effects of different physics parameters on robot behavior
- Understand the relationship between visual and collision models