---
title: "Chapter 2: Cognitive Planning - Translating Natural Language to ROS 2 Actions"
description: "Using LLMs for cognitive planning and natural language to ROS 2 action translation"
---

# Chapter 2: Cognitive Planning - Translating Natural Language to ROS 2 Actions

## Learning Outcomes

By the end of this chapter, you will be able to:
- Understand LLM integration with robotics systems
- Implement natural language understanding for robot commands
- Translate high-level instructions to specific ROS 2 action sequences
- Handle ambiguous or complex instructions with clarification
- Validate action sequences before execution

## Introduction to Cognitive Planning

Cognitive planning in robotics involves the process of understanding high-level human instructions and translating them into executable robot actions. This capability is crucial for human-robot interaction, enabling users to communicate with robots using natural language rather than specific programming commands.

### The Cognitive Planning Pipeline

The cognitive planning process typically involves several stages:

1. **Natural Language Understanding**: Interpreting the human command
2. **Action Decomposition**: Breaking down complex commands into simpler actions
3. **Action Sequencing**: Determining the order of actions
4. **Validation**: Ensuring the action sequence is safe and feasible
5. **Execution**: Sending commands to the robot

### LLMs in Cognitive Planning

Large Language Models (LLMs) have revolutionized cognitive planning by providing:
- Natural language understanding capabilities
- Context awareness and reasoning
- Ability to handle ambiguous or incomplete instructions
- Knowledge of common sense and world models

## LLM Integration with Robotics

### Architecture Overview

The integration of LLMs with robotics systems typically follows this architecture:

```
Human Command → LLM Processing → Action Planning → ROS 2 Interface → Robot Execution
```

### LLM Selection for Robotics

When selecting an LLM for robotics applications, consider:

1. **Response Quality**: Accuracy in understanding and translating commands
2. **Response Time**: Latency for real-time interaction
3. **Cost**: API usage costs for commercial models
4. **Privacy**: Data handling and security requirements
5. **Customization**: Ability to fine-tune for specific robot capabilities

### OpenAI GPT Integration

Example integration with OpenAI GPT:

```python
import openai
import json
from typing import Dict, List, Any

class GPTCognitivePlanner:
    def __init__(self, api_key: str, model: str = "gpt-3.5-turbo"):
        openai.api_key = api_key
        self.model = model
        self.system_prompt = self._create_system_prompt()

    def _create_system_prompt(self) -> str:
        """Create system prompt for the LLM"""
        return """
        You are a cognitive planning assistant for a humanoid robot. Your role is to:
        1. Interpret natural language commands from humans
        2. Break down complex commands into sequences of basic robot actions
        3. Ensure the action sequence is feasible and safe
        4. Return the action sequence in a structured JSON format

        Available robot actions:
        - move_to(x, y, z): Move robot to position (x, y, z)
        - rotate(heading): Rotate robot to face direction (heading in radians)
        - grasp(object_name): Grasp an object
        - release(): Release currently held object
        - speak(text): Make robot speak text
        - detect_object(object_type): Detect objects of specified type
        - navigate_to(location_name): Navigate to predefined location
        - wait(seconds): Wait for specified time

        Always return your response as valid JSON with the following structure:
        {
            "action_sequence": [
                {
                    "action": "action_name",
                    "parameters": {"param1": "value1", ...},
                    "description": "Human-readable description of action"
                }
            ],
            "confidence": 0.0-1.0,
            "explanation": "Brief explanation of the plan"
        }

        If the command is ambiguous or unsafe, return:
        {
            "action_sequence": [],
            "confidence": 0.0,
            "explanation": "Why the command cannot be processed",
            "clarification_needed": "Specific question for clarification"
        }
        """

    def plan_action_sequence(self, command: str) -> Dict[str, Any]:
        """Generate action sequence for a given command"""
        try:
            response = openai.ChatCompletion.create(
                model=self.model,
                messages=[
                    {"role": "system", "content": self.system_prompt},
                    {"role": "user", "content": command}
                ],
                temperature=0.1  # Low temperature for more consistent outputs
            )

            # Extract the JSON response
            response_text = response.choices[0].message.content.strip()

            # Clean up the response if it contains markdown formatting
            if response_text.startswith("```json"):
                response_text = response_text[7:]  # Remove ```json
            if response_text.endswith("```"):
                response_text = response_text[:-3]  # Remove ```

            return json.loads(response_text)

        except json.JSONDecodeError:
            return {
                "action_sequence": [],
                "confidence": 0.0,
                "explanation": "Failed to parse LLM response",
                "error": "Invalid JSON response from LLM"
            }
        except Exception as e:
            return {
                "action_sequence": [],
                "confidence": 0.0,
                "explanation": f"Error processing command: {str(e)}",
                "error": str(e)
            }
```

### Alternative LLM Integration (Open Source)

For privacy-conscious applications, consider open-source models:

```python
from transformers import pipeline, AutoTokenizer, AutoModelForCausalLM
import torch

class OpenSourceCognitivePlanner:
    def __init__(self, model_name: str = "microsoft/DialoGPT-medium"):
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)
        self.model = AutoModelForCausalLM.from_pretrained(model_name)

        # Add padding token if it doesn't exist
        if self.tokenizer.pad_token is None:
            self.tokenizer.pad_token = self.tokenizer.eos_token

    def plan_action_sequence(self, command: str) -> Dict[str, Any]:
        """Generate action sequence using open-source LLM"""
        # Create a prompt for the model
        prompt = f"Human: {command}\nRobot: Please translate this to a sequence of robot actions. Available actions: move_to, rotate, grasp, release, speak, detect_object, navigate_to, wait. Respond in JSON format.\n"

        # Tokenize the input
        inputs = self.tokenizer.encode(prompt, return_tensors="pt")

        # Generate response
        with torch.no_grad():
            outputs = self.model.generate(
                inputs,
                max_length=inputs.shape[1] + 150,
                num_return_sequences=1,
                temperature=0.1,
                pad_token_id=self.tokenizer.eos_token_id
            )

        # Decode the response
        response_text = self.tokenizer.decode(outputs[0], skip_special_tokens=True)

        # Extract the JSON part (this is a simplified approach)
        try:
            # Find JSON in response
            json_start = response_text.find('{')
            json_end = response_text.rfind('}') + 1

            if json_start != -1 and json_end != 0:
                json_str = response_text[json_start:json_end]
                return json.loads(json_str)
            else:
                return {
                    "action_sequence": [],
                    "confidence": 0.0,
                    "explanation": "Could not extract JSON from response",
                    "raw_response": response_text
                }
        except json.JSONDecodeError:
            return {
                "action_sequence": [],
                "confidence": 0.0,
                "explanation": "Failed to parse response as JSON",
                "raw_response": response_text
            }
```

## Natural Language Understanding for Robots

### Command Parsing

Effective natural language understanding requires robust command parsing:

```python
import re
from typing import NamedTuple, Optional

class ParsedCommand(NamedTuple):
    action: str
    parameters: Dict[str, Any]
    confidence: float
    raw_command: str

class CommandParser:
    def __init__(self):
        # Define action patterns
        self.patterns = [
            # Move commands
            (r"move to (.+)", self._parse_move_to),
            (r"go to (.+)", self._parse_move_to),
            (r"move (.+)", self._parse_move_to),
            (r"navigate to (.+)", self._parse_navigate_to),

            # Manipulation commands
            (r"pick up (.+)", self._parse_grasp),
            (r"grab (.+)", self._parse_grasp),
            (r"take (.+)", self._parse_grasp),
            (r"put down", self._parse_release),
            (r"release", self._parse_release),

            # Navigation commands
            (r"go (.+)", self._parse_direction),
            (r"move (.+)", self._parse_direction),
            (r"turn (.+)", self._parse_turn),

            # Communication commands
            (r"say (.+)", self._parse_speak),
            (r"speak (.+)", self._parse_speak),
            (r"tell me (.+)", self._parse_ask),
        ]

    def parse_command(self, command: str) -> Optional[ParsedCommand]:
        """Parse natural language command into structured format"""
        command_lower = command.lower().strip()

        for pattern, parser_func in self.patterns:
            match = re.search(pattern, command_lower)
            if match:
                result = parser_func(match)
                if result:
                    return ParsedCommand(
                        action=result["action"],
                        parameters=result["parameters"],
                        confidence=0.8,  # High confidence for pattern matches
                        raw_command=command
                    )

        # If no pattern matches, return None
        return None

    def _parse_move_to(self, match) -> Dict[str, Any]:
        """Parse move to location commands"""
        location = match.group(1).strip()
        # This would typically involve looking up coordinates for named locations
        return {
            "action": "navigate_to",
            "parameters": {"location": location}
        }

    def _parse_grasp(self, match) -> Dict[str, Any]:
        """Parse grasp object commands"""
        object_name = match.group(1).strip()
        return {
            "action": "grasp",
            "parameters": {"object_name": object_name}
        }

    def _parse_release(self, match) -> Dict[str, Any]:
        """Parse release commands"""
        return {
            "action": "release",
            "parameters": {}
        }

    def _parse_direction(self, match) -> Dict[str, Any]:
        """Parse directional movement commands"""
        direction = match.group(1).strip()
        direction_map = {
            "forward": "move_forward",
            "back": "move_backward",
            "backward": "move_backward",
            "up": "move_up",
            "down": "move_down"
        }

        action = direction_map.get(direction, "move_forward")  # Default to forward
        return {
            "action": action,
            "parameters": {"direction": direction}
        }

    def _parse_turn(self, match) -> Dict[str, Any]:
        """Parse turn commands"""
        direction = match.group(1).strip()
        return {
            "action": "rotate",
            "parameters": {"direction": direction}
        }

    def _parse_speak(self, match) -> Dict[str, Any]:
        """Parse speak commands"""
        text = match.group(1).strip()
        return {
            "action": "speak",
            "parameters": {"text": text}
        }

    def _parse_ask(self, match) -> Dict[str, Any]:
        """Parse ask/communication commands"""
        query = match.group(1).strip()
        return {
            "action": "speak",
            "parameters": {"text": f"I don't know the answer to: {query}"}
        }

    def _parse_navigate_to(self, match) -> Dict[str, Any]:
        """Parse navigate to commands"""
        location = match.group(1).strip()
        return {
            "action": "navigate_to",
            "parameters": {"location": location}
        }
```

### Context-Aware Understanding

For more sophisticated understanding, incorporate context:

```python
class ContextAwarePlanner:
    def __init__(self):
        self.context = {
            "current_location": "unknown",
            "current_object": None,
            "robot_state": "idle",
            "last_action": None,
            "user_preferences": {}
        }
        self.command_parser = CommandParser()

    def update_context(self, **kwargs):
        """Update the current context"""
        self.context.update(kwargs)

    def interpret_command(self, command: str) -> Optional[ParsedCommand]:
        """Interpret command with context awareness"""
        # First, try to parse the command directly
        parsed = self.command_parser.parse_command(command)

        if parsed:
            # Apply context to refine the command
            refined_params = self._apply_context_to_parameters(
                parsed.action, parsed.parameters
            )
            return ParsedCommand(
                action=parsed.action,
                parameters=refined_params,
                confidence=parsed.confidence,
                raw_command=parsed.raw_command
            )

        # If direct parsing fails, try context-aware interpretation
        return self._contextual_interpretation(command)

    def _apply_context_to_parameters(self, action: str, parameters: Dict) -> Dict:
        """Apply current context to refine action parameters"""
        refined = parameters.copy()

        if action == "navigate_to" and "location" in refined:
            # Convert relative locations based on current position
            location = refined["location"]
            if location == "there":
                # This would require object detection to determine "there"
                pass
            elif location == "here":
                # Move to current robot position (might be a no-op)
                refined["location"] = self.context["current_location"]

        elif action == "grasp" and "object_name" in refined:
            # Handle pronouns or relative references
            object_name = refined["object_name"]
            if object_name == "it":
                # Use the last detected object
                if self.context["current_object"]:
                    refined["object_name"] = self.context["current_object"]

        return refined

    def _contextual_interpretation(self, command: str) -> Optional[ParsedCommand]:
        """Interpret command using context when direct parsing fails"""
        # For complex contextual interpretation, we might need LLM assistance
        # This is a simplified example

        command_lower = command.lower()

        if "again" in command_lower:
            # Repeat last action
            if self.context["last_action"]:
                return ParsedCommand(
                    action=self.context["last_action"]["action"],
                    parameters=self.context["last_action"]["parameters"],
                    confidence=0.7,
                    raw_command=command
                )

        elif "same" in command_lower or "like before" in command_lower:
            # Repeat last similar action
            if self.context["last_action"]:
                return ParsedCommand(
                    action=self.context["last_action"]["action"],
                    parameters=self.context["last_action"]["parameters"],
                    confidence=0.6,
                    raw_command=command
                )

        return None
```

## Action Sequence Generation

### Planning Algorithms

Different approaches to generating action sequences:

```python
from dataclasses import dataclass
from enum import Enum
from typing import List

class ActionType(Enum):
    NAVIGATION = "navigation"
    MANIPULATION = "manipulation"
    COMMUNICATION = "communication"
    SENSING = "sensing"
    WAIT = "wait"

@dataclass
class Action:
    action_type: ActionType
    name: str
    parameters: Dict[str, Any]
    priority: int = 1
    estimated_duration: float = 1.0  # in seconds

class ActionSequencePlanner:
    def __init__(self):
        self.action_library = self._initialize_action_library()

    def _initialize_action_library(self) -> Dict[str, Action]:
        """Initialize the library of available actions"""
        return {
            "move_to": Action(
                action_type=ActionType.NAVIGATION,
                name="move_to",
                parameters={"x": float, "y": float, "z": float},
                estimated_duration=5.0
            ),
            "navigate_to": Action(
                action_type=ActionType.NAVIGATION,
                name="navigate_to",
                parameters={"location_name": str},
                estimated_duration=10.0
            ),
            "grasp": Action(
                action_type=ActionType.MANIPULATION,
                name="grasp",
                parameters={"object_name": str},
                estimated_duration=3.0
            ),
            "release": Action(
                action_type=ActionType.MANIPULATION,
                name="release",
                parameters={},
                estimated_duration=2.0
            ),
            "speak": Action(
                action_type=ActionType.COMMUNICATION,
                name="speak",
                parameters={"text": str},
                estimated_duration=1.0
            ),
            "detect_object": Action(
                action_type=ActionType.SENSING,
                name="detect_object",
                parameters={"object_type": str},
                estimated_duration=2.0
            ),
            "wait": Action(
                action_type=ActionType.WAIT,
                name="wait",
                parameters={"duration": float},
                estimated_duration=0.0
            )
        }

    def generate_action_sequence(self, high_level_command: str, llm_planner) -> List[Action]:
        """Generate action sequence from high-level command using LLM"""
        # Get action sequence from LLM
        llm_response = llm_planner.plan_action_sequence(high_level_command)

        if not llm_response.get("action_sequence"):
            return []

        # Convert LLM response to Action objects
        actions = []
        for action_dict in llm_response["action_sequence"]:
            action_name = action_dict["action"]
            parameters = action_dict.get("parameters", {})

            if action_name in self.action_library:
                action_def = self.action_library[action_name]
                action = Action(
                    action_type=action_def.action_type,
                    name=action_name,
                    parameters=parameters,
                    estimated_duration=action_def.estimated_duration
                )
                actions.append(action)
            else:
                print(f"Warning: Unknown action '{action_name}' in sequence")

        return actions

    def optimize_action_sequence(self, actions: List[Action]) -> List[Action]:
        """Optimize the action sequence for efficiency"""
        if not actions:
            return actions

        optimized = []
        i = 0

        while i < len(actions):
            current = actions[i]

            # Merge consecutive wait actions
            if (current.name == "wait" and
                i + 1 < len(actions) and
                actions[i + 1].name == "wait"):

                merged_duration = current.parameters.get("duration", 0) + \
                                actions[i + 1].parameters.get("duration", 0)

                optimized.append(Action(
                    action_type=ActionType.WAIT,
                    name="wait",
                    parameters={"duration": merged_duration},
                    estimated_duration=merged_duration
                ))
                i += 2  # Skip next action since it's merged
            else:
                optimized.append(current)
                i += 1

        return optimized
```

### Task Decomposition

Breaking down complex tasks into manageable subtasks:

```python
class TaskDecomposer:
    def __init__(self):
        self.subtask_templates = {
            "fetch_object": [
                {"action": "navigate_to", "parameters": {"location_name": "{source_location}"}},
                {"action": "detect_object", "parameters": {"object_type": "{object_name}"}},
                {"action": "grasp", "parameters": {"object_name": "{object_name}"}},
                {"action": "navigate_to", "parameters": {"location_name": "{destination_location}"}},
                {"action": "release", "parameters": {}}
            ],
            "answer_question": [
                {"action": "speak", "parameters": {"text": "I'm processing your question"}},
                {"action": "detect_object", "parameters": {"object_type": "{object_query}"}},
                {"action": "speak", "parameters": {"text": "{answer_text}"}}
            ],
            "greet_user": [
                {"action": "speak", "parameters": {"text": "Hello! How can I help you today?"}},
                {"action": "detect_object", "parameters": {"object_type": "person"}}
            ]
        }

    def decompose_task(self, task_type: str, **kwargs) -> List[Dict]:
        """Decompose a high-level task into subtasks"""
        if task_type not in self.subtask_templates:
            return []

        template = self.subtask_templates[task_type]
        subtasks = []

        for template_action in template:
            # Replace placeholders with actual values
            action = template_action.copy()

            for param_name, param_value in action["parameters"].items():
                if isinstance(param_value, str) and param_value.startswith("{") and param_value.endswith("}"):
                    placeholder = param_value[1:-1]  # Remove { and }
                    if placeholder in kwargs:
                        action["parameters"][param_name] = kwargs[placeholder]
                    else:
                        # If placeholder is not provided, use a default or skip
                        action["parameters"][param_name] = f"unknown_{placeholder}"

            subtasks.append(action)

        return subtasks

    def infer_task_type(self, natural_command: str) -> str:
        """Infer the appropriate task type from natural language"""
        command_lower = natural_command.lower()

        # Simple keyword-based inference
        if any(word in command_lower for word in ["bring", "fetch", "get", "pick up", "grab"]):
            return "fetch_object"
        elif any(word in command_lower for word in ["hello", "hi", "greet", "hey"]):
            return "greet_user"
        elif "?" in natural_command or any(word in command_lower for word in ["what", "how", "why", "where", "when"]):
            return "answer_question"

        # Default to a generic task type
        return "fetch_object"  # Default assumption
```

## ROS 2 Action Mapping

### ROS 2 Integration

Connecting cognitive planning to ROS 2 systems:

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from rclpy.qos import QoSProfile
from geometry_msgs.msg import PoseStamped
from std_msgs.msg import String
from builtin_interfaces.msg import Duration

# Example action interfaces (these would be defined in your ROS 2 packages)
from robot_actions.action import NavigateToPose, GraspObject, ReleaseObject

class ROS2ActionMapper(Node):
    def __init__(self):
        super().__init__('cognitive_planner_node')

        # Initialize action clients for different robot capabilities
        self.nav_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.grasp_client = ActionClient(self, GraspObject, 'grasp_object')
        self.release_client = ActionClient(self, ReleaseObject, 'release_object')

        # Publishers for other commands
        self.speech_pub = self.create_publisher(String, 'speak_text', 10)
        self.object_detect_pub = self.create_publisher(String, 'detect_object', 10)

        # Wait for action servers to be available
        self.nav_client.wait_for_server()
        self.grasp_client.wait_for_server()
        self.release_client.wait_for_server()

    def execute_action(self, action: Action) -> bool:
        """Execute a single action through ROS 2"""
        try:
            if action.name == "navigate_to":
                return self._execute_navigate_to(action.parameters)
            elif action.name == "grasp":
                return self._execute_grasp(action.parameters)
            elif action.name == "release":
                return self._execute_release(action.parameters)
            elif action.name == "speak":
                return self._execute_speak(action.parameters)
            elif action.name == "detect_object":
                return self._execute_detect_object(action.parameters)
            elif action.name == "wait":
                return self._execute_wait(action.parameters)
            else:
                self.get_logger().warn(f"Unknown action: {action.name}")
                return False

        except Exception as e:
            self.get_logger().error(f"Error executing action {action.name}: {str(e)}")
            return False

    def _execute_navigate_to(self, parameters: Dict) -> bool:
        """Execute navigation action"""
        goal_msg = NavigateToPose.Goal()

        # Convert parameters to appropriate format
        if "location_name" in parameters:
            # This would involve a location lookup service
            # For now, assume we have coordinates
            goal_msg.pose = self._get_pose_for_location(parameters["location_name"])
        elif "x" in parameters and "y" in parameters:
            # Direct coordinates
            goal_msg.pose.pose.position.x = parameters["x"]
            goal_msg.pose.pose.position.y = parameters["y"]
            goal_msg.pose.pose.position.z = parameters.get("z", 0.0)

        future = self.nav_client.send_goal_async(goal_msg)
        # In a real implementation, you'd wait for result
        return True

    def _execute_grasp(self, parameters: Dict) -> bool:
        """Execute grasp action"""
        goal_msg = GraspObject.Goal()
        goal_msg.object_name = parameters.get("object_name", "")

        future = self.grasp_client.send_goal_async(goal_msg)
        return True

    def _execute_release(self, parameters: Dict) -> bool:
        """Execute release action"""
        goal_msg = ReleaseObject.Goal()

        future = self.release_client.send_goal_async(goal_msg)
        return True

    def _execute_speak(self, parameters: Dict) -> bool:
        """Execute speech action"""
        msg = String()
        msg.data = parameters.get("text", "")
        self.speech_pub.publish(msg)
        return True

    def _execute_detect_object(self, parameters: Dict) -> bool:
        """Execute object detection action"""
        msg = String()
        msg.data = parameters.get("object_type", "")
        self.object_detect_pub.publish(msg)
        return True

    def _execute_wait(self, parameters: Dict) -> bool:
        """Execute wait action"""
        duration = parameters.get("duration", 1.0)
        # In ROS 2, you'd typically use a timer or sleep in a non-blocking way
        # This is a simplified example
        import time
        time.sleep(duration)
        return True

    def _get_pose_for_location(self, location_name: str) -> PoseStamped:
        """Get pose for a named location"""
        # This would typically involve a lookup in a map or service call
        # For now, return a default pose
        pose = PoseStamped()
        pose.header.frame_id = "map"
        pose.pose.position.x = 0.0
        pose.pose.position.y = 0.0
        pose.pose.position.z = 0.0
        return pose
```

### Action Execution Manager

Managing the execution of action sequences:

```python
import asyncio
import time
from typing import Callable, Optional

class ActionExecutionManager:
    def __init__(self, ros2_mapper: ROS2ActionMapper):
        self.ros2_mapper = ros2_mapper
        self.current_action_index = 0
        self.execution_log = []
        self.is_executing = False

    async def execute_action_sequence(self, actions: List[Action],
                                    on_action_start: Optional[Callable] = None,
                                    on_action_complete: Optional[Callable] = None,
                                    on_error: Optional[Callable] = None) -> bool:
        """Execute a sequence of actions"""
        if not actions:
            return True

        self.is_executing = True
        self.current_action_index = 0
        self.execution_log = []

        for i, action in enumerate(actions):
            if not self.is_executing:
                break  # Execution was cancelled

            self.current_action_index = i

            # Notify callback
            if on_action_start:
                on_action_start(action, i, len(actions))

            try:
                # Execute the action
                success = self.ros2_mapper.execute_action(action)

                if not success:
                    self.execution_log.append({
                        "action": action.name,
                        "status": "failed",
                        "timestamp": time.time()
                    })

                    if on_error:
                        on_error(action, f"Action {action.name} failed")
                    return False

                # Log successful execution
                self.execution_log.append({
                    "action": action.name,
                    "status": "completed",
                    "timestamp": time.time(),
                    "parameters": action.parameters
                })

                # Notify completion
                if on_action_complete:
                    on_action_complete(action, i, len(actions))

            except Exception as e:
                self.execution_log.append({
                    "action": action.name,
                    "status": "error",
                    "error": str(e),
                    "timestamp": time.time()
                })

                if on_error:
                    on_error(action, str(e))
                return False

        return True

    def cancel_execution(self):
        """Cancel current execution"""
        self.is_executing = False

    def get_execution_status(self):
        """Get current execution status"""
        return {
            "is_executing": self.is_executing,
            "current_action_index": self.current_action_index,
            "total_actions": len(self.execution_log),
            "execution_log": self.execution_log
        }
```

## Safety and Validation

### Action Validation

Ensuring action sequences are safe before execution:

```python
class ActionValidator:
    def __init__(self):
        self.known_dangerous_actions = set()
        self.safety_constraints = self._define_safety_constraints()

    def _define_safety_constraints(self) -> Dict:
        """Define safety constraints for different action types"""
        return {
            "navigation": {
                "min_distance_from_obstacles": 0.5,  # meters
                "max_speed": 1.0,  # m/s
                "no_go_zones": []  # List of restricted areas
            },
            "manipulation": {
                "max_force": 50.0,  # Newtons
                "weight_limit": 5.0,  # kg
                "reachable_area": "defined_workspace"
            },
            "communication": {
                "max_duration": 30.0,  # seconds
                "content_filtering": True
            }
        }

    def validate_action_sequence(self, actions: List[Action], context: Dict = None) -> Dict:
        """Validate an action sequence for safety and feasibility"""
        validation_result = {
            "is_valid": True,
            "issues": [],
            "warnings": [],
            "safe_actions": [],
            "blocked_actions": []
        }

        for i, action in enumerate(actions):
            action_validation = self._validate_single_action(action, context)

            if not action_validation["is_valid"]:
                validation_result["is_valid"] = False
                validation_result["blocked_actions"].append({
                    "index": i,
                    "action": action,
                    "reason": action_validation["reason"]
                })
                validation_result["issues"].extend(action_validation["issues"])
            else:
                validation_result["safe_actions"].append(action)

            if action_validation["warnings"]:
                validation_result["warnings"].extend(action_validation["warnings"])

        return validation_result

    def _validate_single_action(self, action: Action, context: Dict = None) -> Dict:
        """Validate a single action"""
        result = {
            "is_valid": True,
            "issues": [],
            "warnings": [],
            "reason": None
        }

        # Check for dangerous action patterns
        if action.name in self.known_dangerous_actions:
            result["is_valid"] = False
            result["issues"].append(f"Dangerous action '{action.name}' detected")
            result["reason"] = "Action is known to be dangerous"
            return result

        # Validate based on action type
        if action.action_type == ActionType.NAVIGATION:
            issues = self._validate_navigation_action(action, context)
        elif action.action_type == ActionType.MANIPULATION:
            issues = self._validate_manipulation_action(action, context)
        elif action.action_type == ActionType.COMMUNICATION:
            issues = self._validate_communication_action(action, context)
        else:
            issues = []

        if issues:
            result["is_valid"] = False
            result["issues"] = issues
            result["reason"] = "; ".join(issues)

        return result

    def _validate_navigation_action(self, action: Action, context: Dict) -> List[str]:
        """Validate navigation-specific constraints"""
        issues = []

        # Check if destination is in no-go zone
        safety_config = self.safety_constraints["navigation"]

        if "location_name" in action.parameters:
            location = action.parameters["location_name"]
            if location in safety_config["no_go_zones"]:
                issues.append(f"Destination '{location}' is in restricted area")

        # Check for excessive distance (for very long movements)
        if "x" in action.parameters and "y" in action.parameters:
            # Calculate distance from current position if available
            if context and "current_position" in context:
                current_pos = context["current_position"]
                target_x, target_y = action.parameters["x"], action.parameters["y"]
                distance = ((current_pos["x"] - target_x)**2 +
                           (current_pos["y"] - target_y)**2)**0.5

                # Assume max reasonable distance is 100m
                if distance > 100.0:
                    issues.append(f"Navigation distance ({distance:.2f}m) exceeds reasonable limit")

        return issues

    def _validate_manipulation_action(self, action: Action, context: Dict) -> List[str]:
        """Validate manipulation-specific constraints"""
        issues = []

        if action.name == "grasp" and "object_name" in action.parameters:
            # In a real system, you'd check object properties
            # This is a simplified example
            object_name = action.parameters["object_name"]

            # Check for potentially dangerous objects
            dangerous_objects = ["knife", "blade", "sharp", "hot", "fire"]
            if any(dangerous in object_name.lower() for dangerous in dangerous_objects):
                issues.append(f"Object '{object_name}' may be dangerous to grasp")

        return issues

    def _validate_communication_action(self, action: Action, context: Dict) -> List[str]:
        """Validate communication-specific constraints"""
        issues = []

        if action.name == "speak" and "text" in action.parameters:
            text = action.parameters["text"]

            # Check for inappropriate content (simplified)
            inappropriate_keywords = ["inappropriate", "offensive", "harmful"]
            if any(keyword in text.lower() for keyword in inappropriate_keywords):
                issues.append("Communication contains potentially inappropriate content")

        return issues
```

## Hands-on Exercises

### Exercise 1: LLM Integration Setup

**Objective**: Set up LLM integration for cognitive planning.

**Steps**:
1. Choose and install an LLM library (OpenAI, Hugging Face, etc.)
2. Create a basic cognitive planner class
3. Test with simple commands
4. Verify JSON response parsing

**Expected Outcome**: Working LLM integration that can interpret simple commands.

### Exercise 2: Natural Language Parser

**Objective**: Implement a natural language parser for robot commands.

**Steps**:
1. Create command patterns for common robot actions
2. Implement pattern matching and parameter extraction
3. Test with various natural language inputs
4. Evaluate parsing accuracy

**Expected Outcome**: Parser that correctly interprets natural language commands.

### Exercise 3: Action Sequence Generation

**Objective**: Create a system that generates action sequences from high-level commands.

**Steps**:
1. Implement task decomposition logic
2. Create action library with parameters
3. Generate sequences for complex commands
4. Test with multi-step tasks

**Expected Outcome**: System that converts high-level commands to executable action sequences.

### Exercise 4: ROS 2 Integration

**Objective**: Connect cognitive planning to ROS 2 systems.

**Steps**:
1. Set up ROS 2 action clients
2. Map cognitive actions to ROS 2 actions
3. Test action execution
4. Validate communication between systems

**Expected Outcome**: Cognitive planner that can execute actions on a ROS 2 robot.

### Exercise 5: Safety Validation

**Objective**: Implement safety validation for action sequences.

**Steps**:
1. Define safety constraints and rules
2. Implement validation logic
3. Test with safe and unsafe action sequences
4. Verify that unsafe actions are blocked

**Expected Outcome**: Validation system that prevents unsafe robot actions.

### Challenge Exercise: Context-Aware Planning

**Objective**: Implement context-aware cognitive planning.

**Steps**:
1. Track robot and environment state
2. Implement contextual command interpretation
3. Handle ambiguous commands using context
4. Test with context-dependent commands

**Expected Outcome**: Cognitive planner that understands commands in context of current situation.