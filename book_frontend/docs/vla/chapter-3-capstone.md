---
title: "Chapter 3: Capstone Project - Autonomous Humanoid Performing Multi-Step Tasks"
description: "Complete VLA system integration for autonomous humanoid multi-step task execution"
---

# Chapter 3: Capstone Project - Autonomous Humanoid Performing Multi-Step Tasks

## Learning Outcomes

By the end of this chapter, you will be able to:
- Integrate voice processing, cognitive planning, and action execution systems
- Execute complex multi-step tasks based on natural language commands
- Handle task failures and recovery scenarios
- Demonstrate complete VLA pipeline from voice to action
- Evaluate system performance and limitations

## Introduction to the VLA Capstone System

The Vision-Language-Action (VLA) capstone project represents the integration of all components developed in the previous chapters. This complete system combines voice command processing, cognitive planning, and robot action execution to create an autonomous humanoid capable of understanding and executing complex multi-step tasks based on natural language commands.

### System Architecture Overview

The complete VLA system architecture integrates multiple components:

```
Voice Input → Voice Processing → Cognitive Planning → Action Execution → Robot Control
     ↑                                    ↓
User Interaction ←------------------ System Feedback
```

### Multi-Step Task Execution Pipeline

The pipeline for executing multi-step tasks involves:

1. **Voice Command Processing**: Capturing and transcribing user commands
2. **Cognitive Planning**: Interpreting commands and generating action sequences
3. **Validation**: Ensuring safety and feasibility of action sequences
4. **Execution**: Running the action sequence on the robot
5. **Monitoring**: Tracking execution progress and handling failures
6. **Feedback**: Providing status updates to the user

## Complete VLA System Integration

### Main System Orchestrator

The main orchestrator coordinates all VLA components:

```python
import asyncio
import threading
import queue
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass
import time
import logging

@dataclass
class SystemState:
    """Current state of the VLA system"""
    is_listening: bool = False
    is_processing: bool = False
    is_executing: bool = False
    current_task: str = ""
    execution_progress: float = 0.0
    last_command: str = ""
    system_status: str = "idle"

class VLAMainOrchestrator:
    def __init__(self,
                 voice_processor,
                 cognitive_planner,
                 action_validator,
                 action_execution_manager,
                 ros2_mapper):
        self.voice_processor = voice_processor
        self.cognitive_planner = cognitive_planner
        self.action_validator = action_validator
        self.action_execution_manager = action_execution_manager
        self.ros2_mapper = ros2_mapper

        self.state = SystemState()
        self.command_queue = queue.Queue()
        self.result_queue = queue.Queue()

        # Event to control system operation
        self.system_running = threading.Event()
        self.system_running.set()

        # Setup logging
        self.logger = logging.getLogger(__name__)

        # Callbacks for system events
        self.on_task_start = None
        self.on_task_complete = None
        self.on_error = None

    def start_system(self):
        """Start the VLA system"""
        self.logger.info("Starting VLA system")
        self.state.is_listening = True

        # Start the main processing loop in a separate thread
        processing_thread = threading.Thread(target=self._main_processing_loop)
        processing_thread.daemon = True
        processing_thread.start()

        return processing_thread

    def stop_system(self):
        """Stop the VLA system"""
        self.logger.info("Stopping VLA system")
        self.system_running.clear()
        self.state.is_listening = False

    def process_command(self, command: str):
        """Process a command through the VLA pipeline"""
        if self.state.is_processing or self.state.is_executing:
            self.logger.warning("System busy, command queued")
            self.command_queue.put(command)
            return False

        self.state.is_processing = True
        self.state.last_command = command
        self.state.current_task = command

        try:
            # Step 1: Process through cognitive planner
            action_sequence = self.cognitive_planner.generate_action_sequence(
                command, self.voice_processor
            )

            if not action_sequence:
                self.logger.error(f"No action sequence generated for command: {command}")
                self._handle_error(f"Could not understand command: {command}")
                return False

            # Step 2: Validate the action sequence
            validation_result = self.action_validator.validate_action_sequence(
                action_sequence
            )

            if not validation_result["is_valid"]:
                self.logger.error(f"Action sequence failed validation: {validation_result['issues']}")
                self._handle_error(f"Action sequence validation failed: {validation_result['issues']}")
                return False

            # Step 3: Execute the validated action sequence
            self.state.is_processing = False
            self.state.is_executing = True

            # Execute in a separate thread to not block the main loop
            execution_thread = threading.Thread(
                target=self._execute_action_sequence,
                args=(validation_result["safe_actions"],)
            )
            execution_thread.start()

            return True

        except Exception as e:
            self.logger.error(f"Error processing command: {str(e)}")
            self._handle_error(f"Processing error: {str(e)}")
            self.state.is_processing = False
            return False

    def _execute_action_sequence(self, actions: List):
        """Execute action sequence with monitoring"""
        try:
            # Set up callbacks for execution monitoring
            def on_action_start(action, index, total):
                progress = (index / total) * 100
                self.state.execution_progress = progress
                self.logger.info(f"Executing action {index+1}/{total}: {action.name}")

                # Update system state
                self.state.current_task = f"Executing: {action.name}"

            def on_action_complete(action, index, total):
                progress = ((index + 1) / total) * 100
                self.state.execution_progress = progress
                self.logger.info(f"Completed action {index+1}/{total}")

            def on_error(action, error_msg):
                self.logger.error(f"Action execution error: {error_msg}")
                self._handle_error(f"Action execution failed: {error_msg}")

            # Execute the sequence
            success = asyncio.run(
                self.action_execution_manager.execute_action_sequence(
                    actions,
                    on_action_start=on_action_start,
                    on_action_complete=on_action_complete,
                    on_error=on_error
                )
            )

            # Execution complete
            self.state.is_executing = False
            self.state.execution_progress = 100.0

            if success and self.on_task_complete:
                self.on_task_complete(actions)

        except Exception as e:
            self.logger.error(f"Execution error: {str(e)}")
            self._handle_error(f"Execution error: {str(e)}")
            self.state.is_executing = False

    def _main_processing_loop(self):
        """Main processing loop for the VLA system"""
        while self.system_running.is_set():
            try:
                # Check for new commands in the queue
                if not self.command_queue.empty():
                    command = self.command_queue.get()
                    self.process_command(command)

                # Small delay to prevent busy waiting
                time.sleep(0.1)

            except Exception as e:
                self.logger.error(f"Error in main processing loop: {str(e)}")
                time.sleep(1)  # Brief pause before continuing

    def _handle_error(self, error_msg: str):
        """Handle system errors"""
        self.state.is_processing = False
        self.state.is_executing = False

        if self.on_error:
            self.on_error(error_msg)

        self.logger.error(error_msg)

    def get_system_status(self) -> Dict:
        """Get current system status"""
        return {
            "is_listening": self.state.is_listening,
            "is_processing": self.state.is_processing,
            "is_executing": self.state.is_executing,
            "current_task": self.state.current_task,
            "execution_progress": self.state.execution_progress,
            "last_command": self.state.last_command,
            "system_status": self.state.system_status
        }
```

### Voice Command Handler Integration

Integrating voice processing with the main system:

```python
class VoiceCommandIntegrator:
    def __init__(self, vla_orchestrator: VLAMainOrchestrator):
        self.vla_orchestrator = vla_orchestrator
        self.audio_capture = AudioCapture()  # From chapter 1
        self.voice_command_handler = VoiceCommandHandler()  # From chapter 1

        # Voice activity detection
        self.voice_activity_threshold = 0.5
        self.silence_duration_threshold = 1.0  # seconds

    def start_voice_control(self):
        """Start voice-controlled operation"""
        self.audio_capture.start_capture()
        self.vla_orchestrator.start_system()

        # Start voice processing loop
        voice_thread = threading.Thread(target=self._voice_processing_loop)
        voice_thread.daemon = True
        voice_thread.start()

        return voice_thread

    def _voice_processing_loop(self):
        """Continuous voice processing loop"""
        while self.vla_orchestrator.system_running.is_set():
            try:
                # Get audio chunk from capture
                if not self.audio_capture.audio_queue.empty():
                    audio_chunk = self.audio_capture.audio_queue.get()

                    # Process for voice activity
                    if self._detect_voice_activity(audio_chunk):
                        # Accumulate audio for command
                        command_audio = self._accumulate_command_audio()

                        # Process the command
                        result = self.voice_command_handler.process_voice_command(command_audio)

                        if result["status"] == "success":
                            command_text = result["text"]
                            self.vla_orchestrator.process_command(command_text)

            except queue.Empty:
                # No audio available, continue loop
                time.sleep(0.01)
            except Exception as e:
                self.logger.error(f"Voice processing error: {str(e)}")
                time.sleep(0.1)

    def _detect_voice_activity(self, audio_chunk):
        """Detect if voice activity is present in audio chunk"""
        # Convert to numpy array
        audio_array = np.frombuffer(audio_chunk, dtype=np.int16)

        # Calculate RMS energy
        rms_energy = np.sqrt(np.mean(audio_array.astype(np.float32) ** 2))

        # Normalize energy (assuming max possible RMS for 16-bit audio)
        max_rms = 32767.0  # Max value for 16-bit signed integer
        normalized_energy = rms_energy / max_rms

        return normalized_energy > self.voice_activity_threshold

    def _accumulate_command_audio(self, max_duration=5.0):
        """Accumulate audio for a complete command"""
        accumulated_audio = []
        start_time = time.time()

        # Collect audio until silence is detected or max duration reached
        while (time.time() - start_time) < max_duration:
            try:
                chunk = self.audio_capture.audio_queue.get(timeout=0.1)
                accumulated_audio.append(chunk)

                # Check for end of command (silence detection)
                if self._is_silence(chunk):
                    # Wait a bit more to ensure command is complete
                    time.sleep(0.5)
                    break

            except queue.Empty:
                continue

        # Combine all audio chunks
        combined_audio = b''.join(accumulated_audio)
        return combined_audio

    def _is_silence(self, audio_chunk):
        """Check if audio chunk represents silence"""
        audio_array = np.frombuffer(audio_chunk, dtype=np.int16)
        rms_energy = np.sqrt(np.mean(audio_array.astype(np.float32) ** 2))

        max_rms = 32767.0
        normalized_energy = rms_energy / max_rms

        return normalized_energy < (self.voice_activity_threshold * 0.3)  # Lower threshold for silence
```

### Context Management System

Managing context across multi-step tasks:

```python
class ContextManager:
    def __init__(self):
        self.global_context = {
            "current_location": "unknown",
            "last_known_objects": [],
            "robot_state": "idle",
            "user_preferences": {},
            "task_history": [],
            "environment_map": {},
            "robot_capabilities": {},
            "time_of_day": None
        }

        self.task_context = {}  # Context specific to current task
        self.context_history = []  # History of contexts for debugging

    def update_global_context(self, **kwargs):
        """Update global context with new information"""
        for key, value in kwargs.items():
            self.global_context[key] = value

    def set_task_context(self, task_id: str, **kwargs):
        """Set context specific to a task"""
        if task_id not in self.task_context:
            self.task_context[task_id] = {}

        for key, value in kwargs.items():
            self.task_context[task_id][key] = value

    def get_context_for_planning(self, task_id: str = None) -> Dict:
        """Get combined context for cognitive planning"""
        context = self.global_context.copy()

        if task_id and task_id in self.task_context:
            context.update(self.task_context[task_id])

        return context

    def update_context_from_observation(self, observation: Dict):
        """Update context based on robot observations"""
        # Update location if provided
        if "location" in observation:
            self.global_context["current_location"] = observation["location"]

        # Update known objects
        if "detected_objects" in observation:
            self.global_context["last_known_objects"] = observation["detected_objects"]

        # Update robot state
        if "robot_state" in observation:
            self.global_context["robot_state"] = observation["robot_state"]

        # Update environment map
        if "environment_data" in observation:
            self.global_context["environment_map"].update(observation["environment_data"])

    def start_new_task_context(self, task_id: str, initial_context: Dict = None):
        """Start a new task-specific context"""
        self.task_context[task_id] = initial_context or {}

        # Add to task history
        self.global_context["task_history"].append({
            "task_id": task_id,
            "start_time": time.time(),
            "status": "in_progress"
        })

    def complete_task_context(self, task_id: str, success: bool = True):
        """Complete a task context"""
        if task_id in self.task_context:
            # Update task history
            for task in self.global_context["task_history"]:
                if task["task_id"] == task_id:
                    task["status"] = "completed" if success else "failed"
                    task["end_time"] = time.time()
                    break

    def get_relevant_context(self, command: str) -> Dict:
        """Get context relevant to a specific command"""
        # This would involve more sophisticated context selection
        # based on command content and current situation
        relevant_context = {
            "current_location": self.global_context["current_location"],
            "last_known_objects": self.global_context["last_known_objects"],
            "robot_state": self.global_context["robot_state"],
            "time_of_day": self.global_context["time_of_day"]
        }

        # Add task-specific context if available
        if self.task_context:
            # Use the most recent task context
            latest_task_id = list(self.task_context.keys())[-1]
            relevant_context.update(self.task_context[latest_task_id])

        return relevant_context
```

## Multi-Step Task Planning and Execution

### Task Planner with Dependencies

Planning multi-step tasks with dependencies:

```python
from enum import Enum
from typing import Set, Dict, List, Tuple

class TaskStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"

@dataclass
class Task:
    id: str
    description: str
    action_sequence: List[Action]
    dependencies: List[str]  # Task IDs this task depends on
    priority: int = 1
    timeout: float = 300.0  # 5 minutes default timeout
    max_retries: int = 3

class MultiStepTaskPlanner:
    def __init__(self):
        self.tasks: Dict[str, Task] = {}
        self.task_status: Dict[str, TaskStatus] = {}
        self.task_results: Dict[str, Any] = {}
        self.execution_order: List[str] = []

    def add_task(self, task: Task):
        """Add a task to the planner"""
        self.tasks[task.id] = task
        self.task_status[task.id] = TaskStatus.PENDING

    def plan_execution_order(self) -> List[str]:
        """Determine the order of task execution based on dependencies"""
        # Build dependency graph
        graph = {}
        for task_id, task in self.tasks.items():
            graph[task_id] = set(task.dependencies)

        # Topological sort to determine execution order
        execution_order = []
        visited = set()
        temp_visited = set()

        def visit(node):
            if node in temp_visited:
                raise ValueError(f"Circular dependency detected involving task {node}")
            if node not in visited:
                temp_visited.add(node)
                for dependency in graph.get(node, []):
                    visit(dependency)
                temp_visited.remove(node)
                visited.add(node)
                execution_order.append(node)

        for task_id in graph:
            if task_id not in visited:
                visit(task_id)

        self.execution_order = execution_order
        return execution_order

    def can_execute_task(self, task_id: str) -> bool:
        """Check if a task can be executed (dependencies met)"""
        task = self.tasks[task_id]

        for dep_id in task.dependencies:
            if dep_id not in self.task_status:
                return False  # Dependency doesn't exist
            if self.task_status[dep_id] != TaskStatus.COMPLETED:
                return False  # Dependency not completed

        return True

    def execute_task(self, task_id: str, action_execution_manager) -> bool:
        """Execute a single task"""
        if task_id not in self.tasks:
            return False

        task = self.tasks[task_id]

        # Update status
        self.task_status[task_id] = TaskStatus.IN_PROGRESS

        # Execute action sequence
        success = asyncio.run(
            action_execution_manager.execute_action_sequence(task.action_sequence)
        )

        if success:
            self.task_status[task_id] = TaskStatus.COMPLETED
            self.task_results[task_id] = {"success": True}
        else:
            self.task_status[task_id] = TaskStatus.FAILED
            self.task_results[task_id] = {"success": False}

        return success

    def execute_all_tasks(self, action_execution_manager) -> Dict[str, Any]:
        """Execute all tasks in the planned order"""
        if not self.execution_order:
            self.plan_execution_order()

        results = {
            "overall_success": True,
            "task_results": {},
            "execution_order": self.execution_order
        }

        for task_id in self.execution_order:
            if not self.can_execute_task(task_id):
                # Task cannot be executed due to unmet dependencies
                self.task_status[task_id] = TaskStatus.SKIPPED
                results["task_results"][task_id] = {
                    "success": False,
                    "reason": "Dependencies not met"
                }
                results["overall_success"] = False
                continue

            # Execute the task
            success = self.execute_task(task_id, action_execution_manager)

            results["task_results"][task_id] = {
                "success": success,
                "status": self.task_status[task_id]
            }

            if not success:
                results["overall_success"] = False

        return results
```

### Task Execution Monitor

Monitoring and managing task execution:

```python
class TaskExecutionMonitor:
    def __init__(self, task_planner: MultiStepTaskPlanner):
        self.task_planner = task_planner
        self.start_times = {}
        self.retries = {}
        self.active_tasks = set()

        # Setup monitoring thread
        self.monitoring_active = threading.Event()
        self.monitoring_active.set()

    def start_monitoring(self):
        """Start task monitoring in a background thread"""
        monitoring_thread = threading.Thread(target=self._monitoring_loop)
        monitoring_thread.daemon = True
        monitoring_thread.start()
        return monitoring_thread

    def stop_monitoring(self):
        """Stop task monitoring"""
        self.monitoring_active.clear()

    def _monitoring_loop(self):
        """Continuous monitoring loop"""
        while self.monitoring_active.is_set():
            try:
                self._check_task_timeouts()
                self._handle_failed_tasks()
                time.sleep(1.0)  # Check every second
            except Exception as e:
                print(f"Monitoring error: {str(e)}")
                time.sleep(1.0)

    def _check_task_timeouts(self):
        """Check for tasks that have exceeded their timeout"""
        current_time = time.time()

        for task_id, status in self.task_planner.task_status.items():
            if status == TaskStatus.IN_PROGRESS:
                if task_id in self.start_times:
                    elapsed = current_time - self.start_times[task_id]
                    task = self.task_planner.tasks[task_id]

                    if elapsed > task.timeout:
                        print(f"Task {task_id} timed out after {elapsed:.2f}s")
                        self._handle_task_timeout(task_id)

    def _handle_task_timeout(self, task_id: str):
        """Handle a task that has timed out"""
        # Update status
        self.task_planner.task_status[task_id] = TaskStatus.FAILED
        self.task_planner.task_results[task_id] = {
            "success": False,
            "reason": "Timeout"
        }

        # Cancel any dependent tasks
        self._cancel_dependent_tasks(task_id)

    def _handle_failed_tasks(self):
        """Handle failed tasks and retry if possible"""
        for task_id, status in self.task_planner.task_status.items():
            if status == TaskStatus.FAILED:
                if self._should_retry_task(task_id):
                    self._retry_task(task_id)

    def _should_retry_task(self, task_id: str) -> bool:
        """Determine if a task should be retried"""
        task = self.task_planner.tasks[task_id]

        if task_id not in self.retries:
            self.retries[task_id] = 0

        return self.retries[task_id] < task.max_retries

    def _retry_task(self, task_id: str):
        """Retry a failed task"""
        self.retries[task_id] += 1
        print(f"Retrying task {task_id} (attempt {self.retries[task_id]})")

        # Reset status to pending
        self.task_planner.task_status[task_id] = TaskStatus.PENDING

    def _cancel_dependent_tasks(self, failed_task_id: str):
        """Cancel tasks that depend on a failed task"""
        for task_id, task in self.task_planner.tasks.items():
            if failed_task_id in task.dependencies:
                if self.task_planner.task_status[task_id] in [TaskStatus.PENDING, TaskStatus.IN_PROGRESS]:
                    self.task_planner.task_status[task_id] = TaskStatus.SKIPPED
                    self.task_planner.task_results[task_id] = {
                        "success": False,
                        "reason": f"Depends on failed task {failed_task_id}"
                    }

    def start_task_tracking(self, task_id: str):
        """Start tracking a task"""
        self.start_times[task_id] = time.time()
        self.active_tasks.add(task_id)

    def complete_task_tracking(self, task_id: str):
        """Complete tracking for a task"""
        if task_id in self.active_tasks:
            self.active_tasks.remove(task_id)
        if task_id in self.start_times:
            del self.start_times[task_id]
```

## Error Handling and Recovery

### Comprehensive Error Handler

Handling errors and providing recovery mechanisms:

```python
class ComprehensiveErrorHandler:
    def __init__(self):
        self.error_types = {
            "communication_error": {
                "retryable": True,
                "timeout": 5.0,
                "max_retries": 3
            },
            "navigation_error": {
                "retryable": True,
                "timeout": 10.0,
                "max_retries": 2
            },
            "manipulation_error": {
                "retryable": True,
                "timeout": 8.0,
                "max_retries": 2
            },
            "perception_error": {
                "retryable": True,
                "timeout": 3.0,
                "max_retries": 3
            },
            "system_error": {
                "retryable": False,
                "timeout": 0.0,
                "max_retries": 0
            }
        }

        self.error_history = []
        self.recovery_strategies = self._define_recovery_strategies()

    def _define_recovery_strategies(self) -> Dict[str, Callable]:
        """Define recovery strategies for different error types"""
        return {
            "communication_error": self._recover_communication_error,
            "navigation_error": self._recover_navigation_error,
            "manipulation_error": self._recover_manipulation_error,
            "perception_error": self._recover_perception_error,
            "system_error": self._recover_system_error
        }

    def handle_error(self, error_type: str, error_details: Dict) -> Dict:
        """Handle an error and return recovery action"""
        error_entry = {
            "timestamp": time.time(),
            "error_type": error_type,
            "details": error_details,
            "attempted_recovery": None,
            "recovery_success": False
        }

        self.error_history.append(error_entry)

        # Determine if error is retryable
        error_config = self.error_types.get(error_type, self.error_types["system_error"])

        if error_config["retryable"]:
            recovery_result = self._attempt_recovery(error_type, error_details)
            error_entry["attempted_recovery"] = recovery_result
            error_entry["recovery_success"] = recovery_result["success"]

            return recovery_result
        else:
            # For non-retryable errors, return failure
            return {
                "success": False,
                "action": "abort",
                "message": f"Non-recoverable error: {error_type}",
                "details": error_details
            }

    def _attempt_recovery(self, error_type: str, error_details: Dict) -> Dict:
        """Attempt to recover from an error"""
        strategy = self.recovery_strategies.get(error_type)

        if strategy:
            try:
                result = strategy(error_details)
                return result
            except Exception as e:
                return {
                    "success": False,
                    "action": "abort",
                    "message": f"Recovery failed: {str(e)}",
                    "details": error_details
                }
        else:
            return {
                "success": False,
                "action": "abort",
                "message": f"No recovery strategy for error type: {error_type}",
                "details": error_details
            }

    def _recover_communication_error(self, error_details: Dict) -> Dict:
        """Recover from communication errors"""
        # Wait briefly before retrying
        time.sleep(1.0)

        return {
            "success": True,
            "action": "retry",
            "message": "Retrying communication",
            "delay": 1.0
        }

    def _recover_navigation_error(self, error_details: Dict) -> Dict:
        """Recover from navigation errors"""
        # Try alternative navigation approach
        alternative_approach = error_details.get("alternative", "replan_path")

        return {
            "success": True,
            "action": "alternative",
            "message": f"Using alternative navigation approach: {alternative_approach}",
            "alternative": alternative_approach
        }

    def _recover_manipulation_error(self, error_details: Dict) -> Dict:
        """Recover from manipulation errors"""
        # Try different grasp approach or report failure
        object_type = error_details.get("object_type", "unknown")

        return {
            "success": True,
            "action": "adjust_approach",
            "message": f"Adjusting manipulation approach for {object_type}",
            "adjustment": "modify_grasp_parameters"
        }

    def _recover_perception_error(self, error_details: Dict) -> Dict:
        """Recover from perception errors"""
        # Retrying perception with different parameters
        time.sleep(0.5)  # Brief pause

        return {
            "success": True,
            "action": "retry_perception",
            "message": "Retrying perception with adjusted parameters",
            "delay": 0.5
        }

    def _recover_system_error(self, error_details: Dict) -> Dict:
        """Recover from system errors"""
        # System errors typically require human intervention
        return {
            "success": False,
            "action": "human_intervention",
            "message": "System error requires human intervention",
            "details": error_details
        }

    def get_error_statistics(self) -> Dict:
        """Get statistics about errors and recovery attempts"""
        total_errors = len(self.error_history)
        successful_recoveries = sum(1 for e in self.error_history if e["recovery_success"])

        error_counts = {}
        for error in self.error_history:
            err_type = error["error_type"]
            error_counts[err_type] = error_counts.get(err_type, 0) + 1

        return {
            "total_errors": total_errors,
            "successful_recoveries": successful_recoveries,
            "recovery_rate": successful_recoveries / total_errors if total_errors > 0 else 0,
            "error_counts": error_counts
        }
```

### Adaptive Task Execution

Implementing adaptive execution that can adjust to failures:

```python
class AdaptiveTaskExecutor:
    def __init__(self, error_handler: ComprehensiveErrorHandler):
        self.error_handler = error_handler
        self.execution_context = {}
        self.adaptation_history = []

    async def execute_with_adaptation(self, action_sequence: List[Action],
                                    action_execution_manager) -> Dict:
        """Execute actions with adaptive error handling"""
        results = {
            "success": True,
            "completed_actions": [],
            "failed_actions": [],
            "adaptations_made": []
        }

        for i, action in enumerate(action_sequence):
            try:
                # Execute the action
                success = await self._execute_single_action_with_monitoring(
                    action, action_execution_manager
                )

                if success:
                    results["completed_actions"].append(action)
                else:
                    # Handle failure with adaptation
                    adaptation_result = await self._handle_action_failure(
                        action, i, action_sequence, action_execution_manager
                    )

                    if adaptation_result["success"]:
                        results["completed_actions"].extend(adaptation_result["completed_actions"])
                        results["adaptations_made"].append(adaptation_result["adaptation"])
                    else:
                        results["success"] = False
                        results["failed_actions"].append({
                            "action": action,
                            "failure_reason": adaptation_result["reason"]
                        })
                        break  # Stop execution on critical failure

            except Exception as e:
                results["success"] = False
                results["failed_actions"].append({
                    "action": action,
                    "failure_reason": str(e)
                })
                break

        return results

    async def _execute_single_action_with_monitoring(self, action: Action,
                                                   action_execution_manager) -> bool:
        """Execute a single action with monitoring"""
        try:
            # This would be the actual action execution
            # For simulation, we'll return True
            return True
        except Exception as e:
            # Log the error and return False
            print(f"Action execution failed: {str(e)}")
            return False

    async def _handle_action_failure(self, failed_action: Action, index: int,
                                   action_sequence: List[Action],
                                   action_execution_manager) -> Dict:
        """Handle a failed action with adaptation strategies"""

        # Determine error type based on action type
        error_type = f"{failed_action.action_type.value}_error"

        error_details = {
            "failed_action": failed_action,
            "action_index": index,
            "total_actions": len(action_sequence)
        }

        # Handle the error using the error handler
        recovery_result = self.error_handler.handle_error(error_type, error_details)

        if recovery_result["success"]:
            if recovery_result["action"] == "retry":
                # Wait before retrying
                if "delay" in recovery_result:
                    await asyncio.sleep(recovery_result["delay"])

                # Retry the failed action
                retry_success = await self._execute_single_action_with_monitoring(
                    failed_action, action_execution_manager
                )

                if retry_success:
                    return {
                        "success": True,
                        "completed_actions": [failed_action],
                        "adaptation": f"Retried {failed_action.name} successfully"
                    }
                else:
                    return {
                        "success": False,
                        "reason": "Retry failed"
                    }

            elif recovery_result["action"] == "alternative":
                # Try alternative approach
                alternative_action = self._generate_alternative_action(failed_action, recovery_result)

                if alternative_action:
                    alt_success = await self._execute_single_action_with_monitoring(
                        alternative_action, action_execution_manager
                    )

                    if alt_success:
                        return {
                            "success": True,
                            "completed_actions": [alternative_action],
                            "adaptation": f"Used alternative approach: {recovery_result.get('alternative', 'unknown')}"
                        }

            elif recovery_result["action"] == "skip":
                # Skip the failed action and continue
                return {
                    "success": True,
                    "completed_actions": [],
                    "adaptation": f"Skipped {failed_action.name} due to error"
                }

        return {
            "success": False,
            "reason": recovery_result.get("message", "Unknown error")
        }

    def _generate_alternative_action(self, failed_action: Action, recovery_result: Dict) -> Optional[Action]:
        """Generate an alternative action based on the recovery result"""
        if recovery_result.get("alternative") == "replan_path":
            if failed_action.name == "navigate_to":
                # Create a new navigation action with different parameters
                return Action(
                    action_type=ActionType.NAVIGATION,
                    name="navigate_to",
                    parameters={**failed_action.parameters, "replan": True}
                )

        return None
```

## Performance Evaluation and Optimization

### System Performance Monitor

Monitoring and evaluating system performance:

```python
class SystemPerformanceMonitor:
    def __init__(self):
        self.metrics = {
            "command_accuracy": [],
            "execution_time": [],
            "success_rate": [],
            "response_time": [],
            "resource_usage": [],
            "user_satisfaction": []
        }
        self.start_times = {}
        self.performance_log = []

    def start_task_timing(self, task_id: str):
        """Start timing for a task"""
        self.start_times[task_id] = time.time()

    def record_task_completion(self, task_id: str, success: bool, command: str = ""):
        """Record task completion and calculate metrics"""
        if task_id in self.start_times:
            execution_time = time.time() - self.start_times[task_id]
            del self.start_times[task_id]

            self.metrics["execution_time"].append(execution_time)
            self.metrics["success_rate"].append(1 if success else 0)

            # Log performance data
            log_entry = {
                "timestamp": time.time(),
                "task_id": task_id,
                "command": command,
                "execution_time": execution_time,
                "success": success,
                "resource_usage": self._get_current_resource_usage()
            }
            self.performance_log.append(log_entry)

    def record_response_time(self, start_time: float):
        """Record system response time"""
        response_time = time.time() - start_time
        self.metrics["response_time"].append(response_time)

    def record_command_accuracy(self, command: str, understood: bool, executed: bool):
        """Record command accuracy metrics"""
        accuracy_score = 0
        if understood and executed:
            accuracy_score = 1.0
        elif understood:
            accuracy_score = 0.5  # Partial success
        else:
            accuracy_score = 0.0

        self.metrics["command_accuracy"].append(accuracy_score)

    def record_user_satisfaction(self, rating: float):
        """Record user satisfaction rating (0-1 scale)"""
        if 0 <= rating <= 1:
            self.metrics["user_satisfaction"].append(rating)

    def _get_current_resource_usage(self) -> Dict:
        """Get current system resource usage"""
        import psutil
        import os

        process = psutil.Process(os.getpid())

        return {
            "cpu_percent": psutil.cpu_percent(),
            "memory_percent": process.memory_percent(),
            "memory_mb": process.memory_info().rss / 1024 / 1024,
            "disk_io": psutil.disk_io_counters()._asdict() if psutil.disk_io_counters() else {}
        }

    def get_performance_summary(self) -> Dict:
        """Get a summary of performance metrics"""
        def safe_mean(lst):
            return sum(lst) / len(lst) if lst else 0

        def safe_median(lst):
            if not lst:
                return 0
            sorted_lst = sorted(lst)
            n = len(sorted_lst)
            if n % 2 == 0:
                return (sorted_lst[n//2 - 1] + sorted_lst[n//2]) / 2
            else:
                return sorted_lst[n//2]

        return {
            "total_tasks": len(self.performance_log),
            "average_execution_time": safe_mean(self.metrics["execution_time"]),
            "median_execution_time": safe_median(self.metrics["execution_time"]),
            "average_response_time": safe_mean(self.metrics["response_time"]),
            "overall_success_rate": safe_mean(self.metrics["success_rate"]),
            "command_accuracy_rate": safe_mean(self.metrics["command_accuracy"]),
            "average_user_satisfaction": safe_mean(self.metrics["user_satisfaction"]),
            "total_errors": len(self.metrics["success_rate"]) - sum(self.metrics["success_rate"])
        }

    def generate_performance_report(self) -> str:
        """Generate a human-readable performance report"""
        summary = self.get_performance_summary()

        report = f"""
VLA System Performance Report
=============================

Overall Metrics:
- Total tasks executed: {summary['total_tasks']}
- Overall success rate: {summary['overall_success_rate']:.2%}
- Command accuracy rate: {summary['command_accuracy_rate']:.2%}
- Average user satisfaction: {summary['average_user_satisfaction']:.2f}/1.0

Timing Performance:
- Average execution time: {summary['average_execution_time']:.2f}s
- Median execution time: {summary['median_execution_time']:.2f}s
- Average response time: {summary['average_response_time']:.2f}s

System Reliability:
- Total errors encountered: {summary['total_errors']}
- Success rate: {summary['overall_success_rate']:.2%}
        """

        return report.strip()
```

### System Optimization Strategies

Optimizing system performance:

```python
class SystemOptimizer:
    def __init__(self, performance_monitor: SystemPerformanceMonitor):
        self.performance_monitor = performance_monitor
        self.optimization_strategies = self._define_optimization_strategies()
        self.optimization_history = []

    def _define_optimization_strategies(self) -> Dict[str, Callable]:
        """Define different optimization strategies"""
        return {
            "caching": self._optimize_with_caching,
            "parallelization": self._optimize_with_parallelization,
            "preprocessing": self._optimize_with_preprocessing,
            "resource_management": self._optimize_with_resource_management,
            "algorithm_selection": self._optimize_with_algorithm_selection
        }

    def analyze_performance_and_optimize(self) -> List[Dict]:
        """Analyze performance data and suggest optimizations"""
        summary = self.performance_monitor.get_performance_summary()
        optimizations = []

        # Check for slow execution times
        if summary["average_execution_time"] > 5.0:  # 5 seconds threshold
            optimizations.append({
                "strategy": "caching",
                "reason": "High execution time detected",
                "expected_improvement": "20-40% reduction in execution time",
                "priority": "high"
            })

        # Check for low success rate
        if summary["overall_success_rate"] < 0.8:  # 80% threshold
            optimizations.append({
                "strategy": "error_handling",
                "reason": "Low success rate detected",
                "expected_improvement": "Increased reliability",
                "priority": "high"
            })

        # Check for high resource usage
        if summary["average_response_time"] > 2.0:  # 2 seconds threshold
            optimizations.append({
                "strategy": "parallelization",
                "reason": "High response time detected",
                "expected_improvement": "Faster response times",
                "priority": "medium"
            })

        # Apply optimizations
        for opt in optimizations:
            self._apply_optimization_strategy(opt["strategy"], summary)

        return optimizations

    def _apply_optimization_strategy(self, strategy_name: str, performance_data: Dict):
        """Apply a specific optimization strategy"""
        strategy = self.optimization_strategies.get(strategy_name)

        if strategy:
            try:
                result = strategy(performance_data)
                self.optimization_history.append({
                    "strategy": strategy_name,
                    "timestamp": time.time(),
                    "result": result,
                    "applied": True
                })
            except Exception as e:
                self.optimization_history.append({
                    "strategy": strategy_name,
                    "timestamp": time.time(),
                    "error": str(e),
                    "applied": False
                })

    def _optimize_with_caching(self, performance_data: Dict):
        """Apply caching optimization"""
        # Implementation would involve adding caching to expensive operations
        # This is a placeholder for the actual caching implementation
        return {"caching_enabled": True, "estimated_improvement": "20-40%"}

    def _optimize_with_parallelization(self, performance_data: Dict):
        """Apply parallelization optimization"""
        # Implementation would involve parallelizing independent operations
        return {"parallelization_applied": True, "estimated_improvement": "Faster execution"}

    def _optimize_with_preprocessing(self, performance_data: Dict):
        """Apply preprocessing optimization"""
        # Implementation would involve precomputing common operations
        return {"preprocessing_enabled": True, "estimated_improvement": "Reduced latency"}

    def _optimize_with_resource_management(self, performance_data: Dict):
        """Apply resource management optimization"""
        # Implementation would involve better resource allocation
        return {"resource_management_improved": True, "estimated_improvement": "Better resource usage"}

    def _optimize_with_algorithm_selection(self, performance_data: Dict):
        """Apply algorithm selection optimization"""
        # Implementation would involve selecting better algorithms based on context
        return {"algorithm_selection_improved": True, "estimated_improvement": "Better performance"}

    def get_optimization_recommendations(self) -> List[Dict]:
        """Get recommendations for system optimization"""
        performance_summary = self.performance_monitor.get_performance_summary()

        recommendations = []

        if performance_summary["average_execution_time"] > 3.0:
            recommendations.append({
                "type": "performance",
                "recommendation": "Consider implementing action sequence caching for frequently executed tasks",
                "priority": "high",
                "expected_benefit": "20-30% reduction in execution time"
            })

        if performance_summary["overall_success_rate"] < 0.85:
            recommendations.append({
                "type": "reliability",
                "recommendation": "Implement more robust error recovery mechanisms",
                "priority": "high",
                "expected_benefit": "Improved success rate"
            })

        if performance_summary["average_response_time"] > 1.5:
            recommendations.append({
                "type": "responsiveness",
                "recommendation": "Optimize voice processing pipeline for faster response",
                "priority": "medium",
                "expected_benefit": "Reduced response time"
            })

        if performance_summary["command_accuracy_rate"] < 0.9:
            recommendations.append({
                "type": "accuracy",
                "recommendation": "Fine-tune cognitive planning model for better command interpretation",
                "priority": "medium",
                "expected_benefit": "Improved command understanding"
            })

        return recommendations
```

## Practical Implementation Examples

### Complete System Integration Example

A complete example showing how all components work together:

```python
def main():
    """Main function demonstrating complete VLA system integration"""

    # Initialize all components (these would be properly configured in a real system)
    print("Initializing VLA System Components...")

    # 1. Initialize voice processing (from Chapter 1)
    voice_processor = WhisperProcessor("base")  # From chapter 1
    audio_capture = AudioCapture()
    voice_command_handler = VoiceCommandHandler()

    # 2. Initialize cognitive planning (from Chapter 2)
    cognitive_planner = GPTCognitivePlanner(api_key="your-api-key")  # Replace with real API key
    command_parser = CommandParser()
    context_aware_planner = ContextAwarePlanner()
    action_sequence_planner = ActionSequencePlanner()
    task_decomposer = TaskDecomposer()

    # 3. Initialize safety and validation
    action_validator = ActionValidator()

    # 4. Initialize ROS 2 components (in a real system)
    # ros2_mapper = ROS2ActionMapper()  # Would require ROS 2 environment
    # For this example, we'll create a mock
    class MockROS2Mapper:
        def execute_action(self, action):
            print(f"Mock executing action: {action.name} with params {action.parameters}")
            return True

    ros2_mapper = MockROS2Mapper()

    # 5. Initialize action execution
    action_execution_manager = ActionExecutionManager(ros2_mapper)

    # 6. Initialize the main orchestrator
    vla_orchestrator = VLAMainOrchestrator(
        voice_processor=voice_command_handler,
        cognitive_planner=cognitive_planner,
        action_validator=action_validator,
        action_execution_manager=action_execution_manager,
        ros2_mapper=ros2_mapper
    )

    # 7. Initialize context management
    context_manager = ContextManager()

    # 8. Initialize multi-step task planning
    task_planner = MultiStepTaskPlanner()

    # 9. Initialize error handling
    error_handler = ComprehensiveErrorHandler()

    # 10. Initialize performance monitoring
    performance_monitor = SystemPerformanceMonitor()
    optimizer = SystemOptimizer(performance_monitor)

    # 11. Initialize task execution monitor
    task_monitor = TaskExecutionMonitor(task_planner)

    print("All VLA system components initialized successfully!")

    # Example task: "Go to kitchen, pick up the red cup, and bring it to the living room"
    print("\nDemonstrating VLA system with multi-step task...")

    # Simulate the complete pipeline
    user_command = "Go to kitchen, pick up the red cup, and bring it to the living room"
    print(f"User command: '{user_command}'")

    # Step 1: Process through cognitive planner
    print("\n1. Processing command through cognitive planner...")
    action_sequence = cognitive_planner.generate_action_sequence(user_command, voice_processor)

    if action_sequence:
        print(f"Generated action sequence with {len(action_sequence)} actions")

        # Step 2: Validate action sequence
        print("\n2. Validating action sequence...")
        validation_result = action_validator.validate_action_sequence(action_sequence)

        if validation_result["is_valid"]:
            print("Action sequence validation passed")

            # Step 3: Execute the sequence
            print("\n3. Executing action sequence...")
            execution_start = time.time()

            # In a real system, this would execute on the robot
            # For this example, we'll simulate execution
            for i, action in enumerate(action_sequence):
                print(f"  Executing action {i+1}/{len(action_sequence)}: {action.name}")
                print(f"    Parameters: {action.parameters}")

                # Simulate execution time
                time.sleep(0.5)  # Simulate processing time

                # Record performance metrics
                performance_monitor.record_response_time(execution_start)
                performance_monitor.record_command_accuracy(user_command, True, True)

            execution_time = time.time() - execution_start
            print(f"\nTask completed in {execution_time:.2f} seconds")

            # Record completion
            performance_monitor.record_task_completion("demo_task", True, user_command)

            # Generate performance report
            print("\n4. Performance Report:")
            print(performance_monitor.generate_performance_report())

            # Get optimization recommendations
            print("\n5. Optimization Recommendations:")
            recommendations = optimizer.get_optimization_recommendations()
            for rec in recommendations:
                print(f"  - {rec['recommendation']} (Priority: {rec['priority']})")

        else:
            print(f"Action sequence validation failed: {validation_result['issues']}")
    else:
        print("Failed to generate action sequence for the command")

    print("\nVLA System demonstration completed!")

# Additional example: Complex multi-step task with error handling
def complex_task_example():
    """Example of handling a complex multi-step task with error recovery"""
    print("\n" + "="*60)
    print("COMPLEX TASK EXAMPLE: Multi-step task with error handling")
    print("="*60)

    # Create task components
    error_handler = ComprehensiveErrorHandler()
    adaptive_executor = AdaptiveTaskExecutor(error_handler)

    # Create a complex task: "Go to office, find the document on the desk,
    # pick it up, go to the printer, and print the document"
    print("Executing complex multi-step task with potential error scenarios...")

    # Simulate action sequence for the complex task
    actions = [
        Action(ActionType.NAVIGATION, "navigate_to", {"location_name": "office"}),
        Action(ActionType.SENSING, "detect_object", {"object_type": "document"}),
        Action(ActionType.MANIPULATION, "grasp", {"object_name": "document"}),
        Action(ActionType.NAVIGATION, "navigate_to", {"location_name": "printer"}),
        Action(ActionType.MANIPULATION, "place", {"object_name": "document", "location": "printer_input"}),
    ]

    print(f"Task consists of {len(actions)} sequential actions")

    # Simulate execution with potential errors
    success_count = 0
    for i, action in enumerate(actions):
        print(f"\nExecuting action {i+1}: {action.name}")

        # Simulate occasional failures for demonstration
        if i == 2 and action.name == "grasp":  # Simulate grasp failure
            print(f"  ERROR: Failed to grasp document (object moved)")

            # Handle the error using our error handling system
            error_result = error_handler.handle_error("manipulation_error", {
                "failed_action": action,
                "reason": "Object not graspable"
            })

            print(f"  Recovery action: {error_result.get('message', 'Unknown')}")

            # In a real system, we would retry or adapt
            if error_result["success"]:
                print("  Recovery successful, continuing task...")
                success_count += 1
            else:
                print("  Recovery failed, task cannot continue")
                break
        else:
            print(f"  Action completed successfully")
            success_count += 1

    success_rate = success_count / len(actions)
    print(f"\nTask completion: {success_count}/{len(actions)} actions successful")
    print(f"Success rate: {success_rate:.2%}")

    # Show error statistics
    error_stats = error_handler.get_error_statistics()
    print(f"\nError handling statistics:")
    print(f"  Total errors handled: {error_stats['total_errors']}")
    print(f"  Successful recoveries: {error_stats['successful_recoveries']}")
    print(f"  Recovery rate: {error_stats['recovery_rate']:.2%}")

if __name__ == "__main__":
    main()
    complex_task_example()
```

## Hands-on Exercises

### Exercise 1: Complete VLA System Integration

**Objective**: Integrate all VLA components into a working system.

**Steps**:
1. Set up the main orchestrator with all required components
2. Connect voice processing, cognitive planning, and action execution
3. Test with simple multi-step commands
4. Verify system coordination and communication

**Expected Outcome**: Fully integrated VLA system that can process voice commands and execute multi-step tasks.

### Exercise 2: Multi-Step Task Planning

**Objective**: Implement multi-step task planning with dependencies.

**Steps**:
1. Create a task planner with dependency management
2. Implement topological sorting for execution order
3. Test with complex multi-step scenarios
4. Validate task completion and dependency handling

**Expected Outcome**: System that can plan and execute complex multi-step tasks with proper dependencies.

### Exercise 3: Error Handling and Recovery

**Objective**: Implement comprehensive error handling and recovery mechanisms.

**Steps**:
1. Create error detection and classification system
2. Implement recovery strategies for different error types
3. Test with simulated failures
4. Evaluate recovery success rates

**Expected Outcome**: Robust system that can handle failures and recover gracefully.

### Exercise 4: Performance Monitoring

**Objective**: Implement system performance monitoring and evaluation.

**Steps**:
1. Set up performance metrics collection
2. Implement response time and success rate tracking
3. Create performance reporting system
4. Analyze system performance data

**Expected Outcome**: System that can monitor and report its own performance metrics.

### Exercise 5: Adaptive Task Execution

**Objective**: Implement adaptive execution that can adjust to failures.

**Steps**:
1. Create adaptive execution manager
2. Implement alternative action generation
3. Test with various failure scenarios
4. Evaluate adaptation effectiveness

**Expected Outcome**: System that can adapt its behavior based on execution results.

### Challenge Exercise: Real-World Scenario Implementation

**Objective**: Implement a complete real-world scenario using the VLA system.

**Steps**:
1. Choose a real-world task (e.g., serving drinks, cleaning, assistance)
2. Design the complete VLA pipeline for the scenario
3. Implement error handling for real-world conditions
4. Test with realistic user commands
5. Evaluate system performance in the scenario
6. Document lessons learned and improvements

**Expected Outcome**: Complete working implementation of a real-world VLA scenario with full functionality.