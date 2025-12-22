---
title: Core ROS 2 Communication Primitives
sidebar_label: Chapter 2 - Communication Primitives
description: Understanding Nodes, Topics, Services, and Actions in ROS 2 with real-time considerations
---

# Core ROS 2 Communication Primitives

## Nodes

In ROS 2, a node is an executable that uses ROS 2 client library to communicate with other nodes. Nodes are the fundamental building blocks of a ROS 2 system, similar to how neurons are the basic units of a nervous system.

### Creating and Managing Nodes

Nodes can be created in various programming languages (C++, Python, etc.) and are managed by the ROS 2 runtime. Each node has a unique name within the ROS graph and can contain publishers, subscribers, services, and actions.

## Topics and Messages

Topics are named buses over which nodes exchange messages. They implement a publish-subscribe communication pattern where publishers send data to a topic and subscribers receive data from a topic.

### Message Passing

- Publishers send messages to topics without knowing who will receive them
- Subscribers receive messages from topics without knowing who sent them
- This decouples the communication between nodes

### Quality of Service (QoS)

ROS 2 provides QoS settings to configure communication behavior:
- **Reliability**: Best effort or reliable delivery
- **Durability**: Volatile or transient local
- **History**: Keep last N messages or keep all

## Services

Services implement a request-response communication pattern. A client sends a request to a service server and waits for a response. This is similar to a reflex action in biological systems.

### Service Characteristics

- Synchronous communication
- Request-response pattern
- Blocking calls until response is received
- Suitable for operations that have a clear beginning and end

## Actions

Actions are for long-running tasks that require feedback and the ability to cancel. They combine features of services and topics, providing goal, result, and feedback mechanisms.

### Action Components

- **Goal**: Request sent to start an action
- **Feedback**: Periodic updates during execution
- **Result**: Final outcome when action completes

## Real-time Considerations

When working with humanoid robots, real-time constraints are critical. ROS 2 provides features to help meet these requirements:

### Real-time Scheduling

- Use real-time capable operating systems
- Configure appropriate QoS settings
- Consider latency and jitter requirements

### Performance Optimization

- Choose appropriate middleware implementations
- Optimize message sizes and frequency
- Use efficient serialization methods

## How ROS 2 Enables Modular and Distributed Intelligence

The communication primitives in ROS 2 enable a modular architecture where:

- Different components can be developed independently
- Components can be distributed across multiple machines
- New components can be added without modifying existing ones
- Components can be replaced or updated independently