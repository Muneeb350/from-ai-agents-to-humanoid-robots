---
title: "Chapter 3: Nav2 for Humanoid Navigation and Path Planning"
description: "Using Nav2 for humanoid robot navigation and path planning with custom configurations"
---

# Chapter 3: Nav2 for Humanoid Navigation and Path Planning

## Learning Outcomes

By the end of this chapter, you will be able to:
- Understand Nav2 architecture and components for humanoid robots
- Configure Nav2 for bipedal locomotion characteristics
- Implement custom path planners for humanoid navigation
- Integrate navigation with perception and control systems
- Handle dynamic obstacle avoidance for humanoids

## Introduction to Nav2 for Humanoid Robots

Navigation2 (Nav2) is the ROS 2 navigation framework that provides path planning, obstacle avoidance, and localization capabilities for mobile robots. When applied to humanoid robots, Nav2 requires special considerations due to the unique locomotion characteristics of bipedal systems.

Key aspects of Nav2 for humanoid robots:
- Bipedal-specific path planning algorithms
- Dynamic balance-aware obstacle avoidance
- Multi-modal navigation (walking, stepping, climbing)
- Integration with humanoid control systems
- Human-aware navigation for social environments

## Nav2 Architecture Overview

### Core Components

Nav2 consists of several key components that work together for navigation:

1. **Navigation Server**: Main orchestrator that manages navigation tasks
2. **Map Server**: Provides static and costmap representations
3. **Local Planner**: Generates velocity commands for immediate navigation
4. **Global Planner**: Computes global path from start to goal
5. **Controller Server**: Manages local path following
6. **Recovery Server**: Handles navigation recovery behaviors
7. **Lifecycle Manager**: Manages component lifecycle

### Humanoid-Specific Architecture

For humanoid robots, Nav2 architecture includes:

```
Navigation Server → Global Planner → Local Planner → Controller → Humanoid Base
     ↑                   ↑              ↑           ↑         ↑
   Perception ←→    Costmap      ←→  Recovery ←→  Balance ←→ Control
```

## Nav2 Configuration for Humanoid Robots

### Parameter Configuration

Configuring Nav2 for humanoid-specific parameters:

```yaml
# Nav2 configuration for humanoid robot
amcl:
  ros__parameters:
    use_sim_time: False
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 10.0
    laser_min_range: -1.0
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05

bt_navigator:
  ros__parameters:
    use_sim_time: False
    global_frame: "map"
    robot_base_frame: "base_footprint"
    odom_topic: "odom"
    bt_loop_duration: 10
    default_server_timeout: 20
    enable_groot_monitoring: True
    groot_zmq_publisher_port: 1666
    groot_zmq_server_port: 1667
    # Specify the path where the .xml file is located
    default_nav_through_poses_bt_xml: "nav2_bt_xml_v04/ navigate_through_poses_w_replanning_and_recovery.xml"
    default_nav_to_pose_bt_xml: "nav2_bt_xml_v04/navigate_to_pose_w_replanning_and_recovery.xml"
    # For humanoids, we may need custom BT trees
    plugin_lib_names:
      - nav2_compute_path_to_pose_action_bt_node
      - nav2_compute_path_through_poses_action_bt_node
      - nav2_smooth_path_action_bt_node
      - nav2_follow_path_action_bt_node
      - nav2_spin_action_bt_node
      - nav2_wait_action_bt_node
      - nav2_assisted_teleop_action_bt_node
      - nav2_back_up_action_bt_node
      - nav2_drive_on_heading_bt_node
      - nav2_clear_costmap_service_bt_node
      - nav2_is_stuck_condition_bt_node
      - nav2_goal_reached_condition_bt_node
      - nav2_goal_updated_condition_bt_node
      - nav2_initial_pose_received_condition_bt_node
      - nav2_reinitialize_global_localization_service_bt_node
      - nav2_rate_controller_bt_node
      - nav2_distance_controller_bt_node
      - nav2_speed_controller_bt_node
      - nav2_truncate_path_action_bt_node
      - nav2_truncate_path_local_action_bt_node
      - nav2_goal_updater_node_bt_node
      - nav2_recovery_node_bt_node
      - nav2_pipeline_sequence_bt_node
      - nav2_round_robin_node_bt_node
      - nav2_transform_available_condition_bt_node
      - nav2_time_expired_condition_bt_node
      - nav2_path_expiring_timer_condition
      - nav2_distance_traveled_condition_bt_node
      - nav2_single_trigger_bt_node
      - nav2_is_battery_low_condition_bt_node
      - nav2_navigate_through_poses_action_bt_node
      - nav2_navigate_to_pose_action_bt_node
      - nav2_remove_passed_goals_action_bt_node
      - nav2_planner_selector_bt_node
      - nav2_controller_selector_bt_node
      - nav2_goal_checker_selector_bt_node
      - nav2_controller_cancel_bt_node
      - nav2_path_longer_on_approach_bt_node
      - nav2_wait_cancel_bt_node
      - nav2_spin_cancel_bt_node
      - nav2_back_up_cancel_bt_node
      - nav2_assisted_teleop_cancel_bt_node
      - nav2_drive_on_heading_cancel_bt_node

controller_server:
  ros__parameters:
    use_sim_time: False
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    # Humanoid-specific controller parameters
    progress_checker_plugin: "progress_checker"
    goal_checker_plugin: "goal_checker"
    controller_plugins: ["FollowPath"]

    # Humanoid-specific path follower
    FollowPath:
      plugin: "nav2_mppi_controller::MPPIController"
      time_steps: 50
      model_dt: 0.05
      batch_size: 1000
      vx_std: 0.2
      vy_std: 0.05
      wz_std: 0.3
      vx_max: 0.5
      vx_min: -0.1
      vy_max: 0.3
      wz_max: 1.0
      sim_period: 0.05
      goal_dist_tol: 0.25
      goal_angle_tol: 0.25
      xy_goal_tolerance: 0.25
      trans_stopped_velocity: 0.25
      shorted_path_angle_thresh: 0.3
      heading_lookahead_distance: 0.3
      rotation_lookahead_time: 1.0
      forward_sampling_distance: 0.5
      trajectory_visualization_plugin: "nav2_trajectory_visualization::TrajectoryVisualization"
      speed_regulation_factor: 1.0
      max_speed_reference: 1.0
      disable_speed_limit: false
      use_fleet_analysis: false
      transform_tolerance: 0.1
      progress_checker:
        plugin: "nav2_controller::SimpleProgressChecker"
        required_movement_radius: 0.5
        movement_time_allowance: 10.0
      goal_checker:
        plugin: "nav2_controller::SimpleGoalChecker"
        xy_goal_tolerance: 0.25
        yaw_goal_tolerance: 0.25
        stateful: True

# Humanoid-specific local costmap configuration
local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 10.0
      publish_frequency: 5.0
      global_frame: "odom"
      robot_base_frame: "base_footprint"
      use_sim_time: False
      rolling_window: true
      width: 6
      height: 6
      resolution: 0.05
      # Humanoid-specific inflation for bipedal stability
      plugins: ["voxel_layer", "inflation_layer"]
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 1.0
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.2
        z_voxels: 10
        max_obstacle_height: 2.0
        mark_threshold: 0
        observation_sources: scan
        scan:
          topic: "/laser_scan"
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0

# Humanoid-specific global costmap configuration
global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 0.5
      global_frame: "map"
      robot_base_frame: "base_footprint"
      use_sim_time: False
      robot_radius: 0.4  # Humanoid-specific radius
      resolution: 0.05
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: scan
        scan:
          topic: "/laser_scan"
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 1.0
```

### Humanoid-Specific Parameters

When configuring Nav2 for humanoid robots, consider these parameters:

- **Robot Radius**: Adjust for humanoid footprint (typically larger than wheeled robots)
- **Inflation Radius**: Account for bipedal stability requirements
- **Velocity Limits**: Set appropriate limits for walking speeds
- **Footprint**: Define the actual ground contact area for bipedal locomotion
- **Costmap Resolution**: Higher resolution for detailed obstacle avoidance

## Global Path Planning for Humanoids

### Custom Global Planners

Humanoid robots may require custom global planners that consider:

- **Step Planning**: Plan paths that account for individual steps
- **Balance Constraints**: Ensure paths maintain bipedal stability
- **Terrain Traversal**: Consider different surface types and obstacles
- **Multi-Modal Navigation**: Handle transitions between walking modes

```cpp
// Example custom global planner for humanoid navigation
#include "nav2_core/global_planner.hpp"
#include "nav2_costmap_2d/costmap_2d_ros.h"
#include "nav2_util/lifecycle_node.hpp"
#include "geometry_msgs/msg/pose_stamped.hpp"
#include "nav_msgs/msg/path.h"

namespace nav2_humanoid_planner
{

class HumanoidGlobalPlanner : public nav2_core::GlobalPlanner
{
public:
  void configure(
    const rclcpp_lifecycle::LifecycleNode::WeakPtr & parent,
    std::string name,
    std::shared_ptr<tf2_ros::Buffer> tf,
    std::shared_ptr<nav2_costmap_2d::Costmap2DROS> costmap_ros) override
  {
    node_ = parent.lock();
    name_ = name;
    tf_ = tf;
    costmap_ = costmap_ros->getCostmap();
    global_frame_ = costmap_ros->getGlobalFrameID();

    // Initialize humanoid-specific parameters
    declare_parameter_if_not_declared(
      node_, name_ + ".step_size", rclcpp::ParameterValue(0.3));
    declare_parameter_if_not_declared(
      node_, name_ + ".balance_margin", rclcpp::ParameterValue(0.1));

    step_size_ = node_->get_parameter(name_ + ".step_size").as_double();
    balance_margin_ = node_->get_parameter(name_ + ".balance_margin").as_double();
  }

  void cleanup() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Cleaning up planner: %s", name_.c_str());
  }

  void activate() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Activating planner: %s", name_.c_str());
  }

  void deactivate() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Deactivating planner: %s", name_.c_str());
  }

  nav_msgs::msg::Path createPlan(
    const geometry_msgs::msg::PoseStamped & start,
    const geometry_msgs::msg::PoseStamped & goal) override
  {
    nav_msgs::msg::Path path;

    // Check if goal is reachable
    if (!isGoalReachable(goal)) {
      RCLCPP_WARN(node_->get_logger(), "Goal is not reachable");
      return path;
    }

    // Plan path considering humanoid constraints
    path = planHumanoidPath(start, goal);

    return path;
  }

private:
  bool isGoalReachable(const geometry_msgs::msg::PoseStamped & goal)
  {
    unsigned int mx, my;
    if (!costmap_->worldToMap(goal.pose.position.x, goal.pose.position.y, mx, my)) {
      return false;
    }

    // Check if goal is in obstacle space
    unsigned char cost = costmap_->getCost(mx, my);
    return cost < nav2_costmap_2d::INSCRIBED_INFLATED_OBSTACLE;
  }

  nav_msgs::msg::Path planHumanoidPath(
    const geometry_msgs::msg::PoseStamped & start,
    const geometry_msgs::msg::PoseStamped & goal)
  {
    nav_msgs::msg::Path path;
    path.header.frame_id = global_frame_;
    path.header.stamp = node_->now();

    // Use A* or other pathfinding algorithm with humanoid constraints
    std::vector<geometry_msgs::msg::PoseStamped> waypoints;

    // Implement humanoid-specific path planning logic
    // Consider step size, balance, and terrain constraints
    waypoints = calculateHumanoidPath(start, goal);

    path.poses = waypoints;
    return path;
  }

  std::vector<geometry_msgs::msg::PoseStamped> calculateHumanoidPath(
    const geometry_msgs::msg::PoseStamped & start,
    const geometry_msgs::msg::PoseStamped & goal)
  {
    // Implementation of humanoid-specific path planning
    // This would include considerations for:
    // - Step size and placement
    // - Balance maintenance
    // - Obstacle avoidance for bipedal locomotion
    // - Terrain type considerations

    std::vector<geometry_msgs::msg::PoseStamped> path;

    // Placeholder implementation - in practice, this would be more complex
    // considering humanoid-specific constraints
    path.push_back(start);
    path.push_back(goal);

    return path;
  }

  rclcpp_lifecycle::LifecycleNode::SharedPtr node_;
  std::string name_;
  std::shared_ptr<tf2_ros::Buffer> tf_;
  std::shared_ptr<nav2_costmap_2d::Costmap2D> costmap_;
  std::string global_frame_;

  double step_size_;
  double balance_margin_;
};

}  // namespace nav2_humanoid_planner

#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(
  nav2_humanoid_planner::HumanoidGlobalPlanner, nav2_core::GlobalPlanner)
```

### Path Smoothing for Humanoid Locomotion

Humanoid robots require smooth paths that consider:

```cpp
// Example path smoothing for humanoid robots
#include <vector>
#include "geometry_msgs/msg/pose_stamped.hpp"

namespace nav2_humanoid_utils
{

class HumanoidPathSmoother
{
public:
  std::vector<geometry_msgs::msg::PoseStamped> smoothPath(
    const std::vector<geometry_msgs::msg::PoseStamped> & input_path,
    double smoothing_weight = 0.5,
    double path_weight = 0.3,
    double smoothness_weight = 0.2)
  {
    if (input_path.size() < 3) {
      return input_path;  // Can't smooth a path with less than 3 points
    }

    std::vector<geometry_msgs::msg::PoseStamped> smoothed_path = input_path;

    // Apply smoothing algorithm that considers humanoid constraints
    for (int iter = 0; iter < 10; ++iter) {  // 10 iterations of smoothing
      for (size_t i = 1; i < input_path.size() - 1; ++i) {
        // Calculate new position based on neighbors and original position
        double new_x = smoothed_path[i].pose.position.x +
          smoothing_weight * (
            (input_path[i].pose.position.x - smoothed_path[i].pose.position.x) * path_weight +
            (smoothed_path[i-1].pose.position.x + smoothed_path[i+1].pose.position.x -
             2.0 * smoothed_path[i].pose.position.x) * smoothness_weight
          );

        double new_y = smoothed_path[i].pose.position.y +
          smoothing_weight * (
            (input_path[i].pose.position.y - smoothed_path[i].pose.position.y) * path_weight +
            (smoothed_path[i-1].pose.position.y + smoothed_path[i+1].pose.position.y -
             2.0 * smoothed_path[i].pose.position.y) * smoothness_weight
          );

        // Update the pose
        smoothed_path[i].pose.position.x = new_x;
        smoothed_path[i].pose.position.y = new_y;
      }
    }

    return smoothed_path;
  }
};

}  // namespace nav2_humanoid_utils
```

## Local Path Following and Control

### Humanoid-Specific Local Controllers

Local controllers for humanoid robots must consider:

- **Balance Maintenance**: Ensure stability during navigation
- **Step Planning**: Plan individual steps for bipedal locomotion
- **Dynamic Adaptation**: Adjust to changing terrain conditions
- **Human Interaction**: Consider social navigation aspects

```cpp
// Example humanoid local controller
#include "nav2_core/controller.hpp"
#include "nav2_costmap_2d/footprint.hpp"
#include "nav2_util/lifecycle_node.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "nav_msgs/msg/path.h"

namespace nav2_humanoid_controller
{

class HumanoidController : public nav2_core::Controller
{
public:
  void configure(
    const rclcpp_lifecycle::LifecycleNode::WeakPtr & parent,
    std::string name,
    std::shared_ptr<tf2_ros::Buffer> tf,
    std::shared_ptr<nav2_costmap_2d::Costmap2DROS> costmap_ros) override
  {
    node_ = parent.lock();
    name_ = name;
    tf_ = tf;
    costmap_ = costmap_ros->getCostmap();
    global_frame_ = costmap_ros->getGlobalFrameID();
    robot_base_frame_ = costmap_ros->getBaseFrameID();

    // Initialize humanoid-specific parameters
    declare_parameter_if_not_declared(
      node_, name_ + ".max_linear_speed", rclcpp::ParameterValue(0.5));
    declare_parameter_if_not_declared(
      node_, name_ + ".max_angular_speed", rclcpp::ParameterValue(0.5));
    declare_parameter_if_not_declared(
      node_, name_ + ".balance_margin", rclcpp::ParameterValue(0.1));

    max_linear_speed_ = node_->get_parameter(name_ + ".max_linear_speed").as_double();
    max_angular_speed_ = node_->get_parameter(name_ + ".max_angular_speed").as_double();
    balance_margin_ = node_->get_parameter(name_ + ".balance_margin").as_double();
  }

  void cleanup() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Cleaning up controller: %s", name_.c_str());
  }

  void activate() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Activating controller: %s", name_.c_str());
  }

  void deactivate() override
  {
    RCLCPP_INFO(
      node_->get_logger(), "Deactivating controller: %s", name_.c_str());
  }

  geometry_msgs::msg::Twist computeVelocityCommands(
    const geometry_msgs::msg::PoseStamped & pose,
    const geometry_msgs::msg::Twist & velocity,
    nav2_core::GoalChecker * goal_checker) override
  {
    geometry_msgs::msg::Twist cmd_vel;

    // Compute velocity commands considering humanoid constraints
    cmd_vel = calculateHumanoidVelocityCommands(pose, velocity, goal_checker);

    return cmd_vel;
  }

  bool setPlan(const nav_msgs::msg::Path & path) override
  {
    global_plan_ = path;
    return true;
  }

private:
  geometry_msgs::msg::Twist calculateHumanoidVelocityCommands(
    const geometry_msgs::msg::PoseStamped & pose,
    const geometry_msgs::msg::Twist & velocity,
    nav2_core::GoalChecker * goal_checker)
  {
    geometry_msgs::msg::Twist cmd_vel;

    // Get the next target pose from the global plan
    geometry_msgs::msg::PoseStamped target_pose = getLookAheadPoint(pose);

    // Calculate distance to target
    double dist_to_target = nav2_util::geometry_utils::euclidean_distance(
      pose.pose.position, target_pose.pose.position);

    // Calculate angle to target
    double angle_to_target = atan2(
      target_pose.pose.position.y - pose.pose.position.y,
      target_pose.pose.position.x - pose.pose.position.x
    );

    // Calculate heading error
    double heading_error = angle_to_target - tf2::getYaw(pose.pose.orientation);

    // Normalize heading error to [-π, π]
    heading_error = angles::normalize_angle(heading_error);

    // Calculate linear and angular velocities with humanoid constraints
    double linear_vel = std::min(max_linear_speed_ * 0.5,
                                dist_to_target * 1.0);  // Proportional to distance
    double angular_vel = std::min(max_angular_speed_ * 0.5,
                                 heading_error * 1.0);   // Proportional to error

    // Apply humanoid-specific constraints
    linear_vel = std::max(-max_linear_speed_ * 0.2,
                         std::min(max_linear_speed_, linear_vel));  // Conservative backward speed
    angular_vel = std::max(-max_angular_speed_,
                          std::min(max_angular_speed_, angular_vel));

    // Check for safety and balance constraints
    if (isSafeToMove(linear_vel, angular_vel, pose)) {
      cmd_vel.linear.x = linear_vel;
      cmd_vel.angular.z = angular_vel;
    } else {
      // Emergency stop if not safe
      cmd_vel.linear.x = 0.0;
      cmd_vel.angular.z = 0.0;
    }

    return cmd_vel;
  }

  geometry_msgs::msg::PoseStamped getLookAheadPoint(
    const geometry_msgs::msg::PoseStamped & current_pose)
  {
    // Find the closest point on the path to current pose
    size_t closest_idx = 0;
    double min_dist = std::numeric_limits<double>::max();

    for (size_t i = 0; i < global_plan_.poses.size(); ++i) {
      double dist = nav2_util::geometry_utils::euclidean_distance(
        current_pose.pose.position, global_plan_.poses[i].pose.position);
      if (dist < min_dist) {
        min_dist = dist;
        closest_idx = i;
      }
    }

    // Return a point ahead on the path
    size_t lookahead_idx = std::min(closest_idx + 5, global_plan_.poses.size() - 1);
    return global_plan_.poses[lookahead_idx];
  }

  bool isSafeToMove(double linear_vel, double angular_vel,
                   const geometry_msgs::msg::PoseStamped & pose)
  {
    // Check if movement is safe considering humanoid balance
    // This is a simplified check - in practice, this would involve
    // more complex balance and stability calculations

    // Check for obstacles in the immediate path
    unsigned int mx, my;
    if (costmap_->worldToMap(pose.pose.position.x, pose.pose.position.y, mx, my)) {
      unsigned char cost = costmap_->getCost(mx, my);
      if (cost >= nav2_costmap_2d::INSCRIBED_INFLATED_OBSTACLE) {
        return false;  // Obstacle detected
      }
    }

    // Check for balance constraints (simplified)
    if (std::abs(linear_vel) > max_linear_speed_ ||
        std::abs(angular_vel) > max_angular_speed_) {
      return false;  // Exceeds humanoid capabilities
    }

    return true;
  }

  rclcpp_lifecycle::LifecycleNode::SharedPtr node_;
  std::string name_;
  std::shared_ptr<tf2_ros::Buffer> tf_;
  std::shared_ptr<nav2_costmap_2d::Costmap2D> costmap_;
  std::string global_frame_;
  std::string robot_base_frame_;

  double max_linear_speed_;
  double max_angular_speed_;
  double balance_margin_;

  nav_msgs::msg::Path global_plan_;
};

}  // namespace nav2_humanoid_controller

#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(
  nav2_humanoid_controller::HumanoidController, nav2_core::Controller)
```

## Dynamic Obstacle Avoidance

### Human-Aware Navigation

Humanoid robots operating in human environments need to consider:

- **Social Navigation**: Respect personal space and social norms
- **Dynamic Obstacle Prediction**: Predict human movement patterns
- **Collision Avoidance**: Safely navigate around moving obstacles
- **Path Replanning**: Adapt to changing environments

```cpp
// Example dynamic obstacle avoidance for humanoid robots
#include <vector>
#include <memory>
#include "rclcpp/rclcpp.hpp"
#include "geometry_msgs/msg/pose_stamped.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "nav_msgs/msg/odometry.hpp"
#include "sensor_msgs/msg/laser_scan.hpp"

namespace nav2_humanoid_avoidance
{

class HumanoidObstacleAvoidance
{
public:
  HumanoidObstacleAvoidance(rclcpp::Node * node) : node_(node)
  {
    // Initialize parameters
    node_->declare_parameter("obstacle_inflation_radius", 0.8);
    node_->declare_parameter("human_inflation_radius", 1.0);
    node_->declare_parameter("min_obstacle_distance", 0.5);
    node_->declare_parameter("max_angular_adjustment", 0.5);

    obstacle_inflation_radius_ =
      node_->get_parameter("obstacle_inflation_radius").as_double();
    human_inflation_radius_ =
      node_->get_parameter("human_inflation_radius").as_double();
    min_obstacle_distance_ =
      node_->get_parameter("min_obstacle_distance").as_double();
    max_angular_adjustment_ =
      node_->get_parameter("max_angular_adjustment").as_double();
  }

  geometry_msgs::msg::Twist avoidObstacles(
    const geometry_msgs::msg::Twist & original_cmd,
    const std::vector<geometry_msgs::msg::Point> & obstacles,
    const geometry_msgs::msg::PoseStamped & robot_pose)
  {
    geometry_msgs::msg::Twist adjusted_cmd = original_cmd;

    // Check for obstacles in the path
    for (const auto & obstacle : obstacles) {
      double dist = nav2_util::geometry_utils::euclidean_distance(
        robot_pose.pose.position, obstacle);

      // If obstacle is too close, adjust velocity
      if (dist < min_obstacle_distance_) {
        // Calculate direction to obstacle
        double angle_to_obstacle = atan2(
          obstacle.y - robot_pose.pose.position.y,
          obstacle.x - robot_pose.pose.position.x
        );

        // Calculate relative angle
        double robot_yaw = tf2::getYaw(robot_pose.pose.orientation);
        double relative_angle = angles::normalize_angle(angle_to_obstacle - robot_yaw);

        // Adjust velocity based on obstacle position
        if (std::abs(relative_angle) < M_PI / 4) {
          // Obstacle is in front, slow down or stop
          adjusted_cmd.linear.x *= 0.3;
        } else if (relative_angle > 0) {
          // Obstacle on right, turn left slightly
          adjusted_cmd.angular.z += max_angular_adjustment_ * 0.5;
        } else {
          // Obstacle on left, turn right slightly
          adjusted_cmd.angular.z -= max_angular_adjustment_ * 0.5;
        }
      }
    }

    // Apply limits
    adjusted_cmd.linear.x = std::max(-0.2, std::min(adjusted_cmd.linear.x, 0.5));
    adjusted_cmd.angular.z = std::max(-max_angular_adjustment_,
                                     std::min(max_angular_adjustment_,
                                             adjusted_cmd.angular.z));

    return adjusted_cmd;
  }

private:
  rclcpp::Node * node_;
  double obstacle_inflation_radius_;
  double human_inflation_radius_;
  double min_obstacle_distance_;
  double max_angular_adjustment_;
};

}  // namespace nav2_humanoid_avoidance
```

## Integration with Perception Systems

### Sensor Fusion for Navigation

Integrating perception data with navigation:

```cpp
// Example perception-to-navigation integration
#include "rclcpp/rclcpp.hpp"
#include "sensor_msgs/msg/laser_scan.hpp"
#include "sensor_msgs/msg/image.hpp"
#include "vision_msgs/msg/detection2_d_array.hpp"
#include "nav2_msgs/action/navigate_to_pose.hpp"

namespace nav2_humanoid_integration
{

class PerceptionNavigationIntegrator : public rclcpp::Node
{
public:
  PerceptionNavigationIntegrator()
  : Node("perception_navigation_integrator")
  {
    // Create subscribers for perception data
    laser_sub_ = this->create_subscription<sensor_msgs::msg::LaserScan>(
      "laser_scan", 10,
      std::bind(&PerceptionNavigationIntegrator::laserCallback, this,
                std::placeholders::_1)
    );

    detection_sub_ = this->create_subscription<vision_msgs::msg::Detection2DArray>(
      "object_detections", 10,
      std::bind(&PerceptionNavigationIntegrator::detectionCallback, this,
                std::placeholders::_1)
    );

    // Create publisher for fused obstacle data
    fused_obstacles_pub_ = this->create_publisher<geometry_msgs::msg::PoseArray>(
      "fused_obstacles", 10
    );

    // Create service client for navigation
    nav_client_ = rclcpp_action::create_client<nav2_msgs::action::NavigateToPose>(
      this, "navigate_to_pose"
    );
  }

private:
  void laserCallback(const sensor_msgs::msg::LaserScan::SharedPtr msg)
  {
    // Process laser scan to extract obstacles
    std::vector<geometry_msgs::msg::Point> laser_obstacles =
      extractObstaclesFromLaser(*msg);

    // Update obstacle map
    updateObstacleMap(laser_obstacles, "laser");
  }

  void detectionCallback(const vision_msgs::msg::Detection2DArray::SharedPtr msg)
  {
    // Process visual detections to extract obstacles
    std::vector<geometry_msgs::msg::Point> visual_obstacles =
      extractObstaclesFromDetections(*msg);

    // Update obstacle map
    updateObstacleMap(visual_obstacles, "vision");
  }

  std::vector<geometry_msgs::msg::Point> extractObstaclesFromLaser(
    const sensor_msgs::msg::LaserScan & scan)
  {
    std::vector<geometry_msgs::msg::Point> obstacles;

    // Convert laser scan to Cartesian points
    for (size_t i = 0; i < scan.ranges.size(); ++i) {
      if (scan.ranges[i] < scan.range_max && scan.ranges[i] > scan.range_min) {
        double angle = scan.angle_min + i * scan.angle_increment;
        geometry_msgs::msg::Point obstacle;
        obstacle.x = scan.ranges[i] * cos(angle);
        obstacle.y = scan.ranges[i] * sin(angle);
        obstacle.z = 0.0;

        // Only consider obstacles within navigation-relevant range
        if (scan.ranges[i] < 3.0) {
          obstacles.push_back(obstacle);
        }
      }
    }

    return obstacles;
  }

  std::vector<geometry_msgs::msg::Point> extractObstaclesFromDetections(
    const vision_msgs::msg::Detection2DArray & detections)
  {
    std::vector<geometry_msgs::msg::Point> obstacles;

    // Convert visual detections to world coordinates
    for (const auto & detection : detections.detections) {
      if (isObstacleClass(detection.results[0].id)) {
        geometry_msgs::msg::Point obstacle;
        // Convert image coordinates to world coordinates
        // This requires camera calibration and transformation
        obstacle = imageToWorldCoordinate(detection.bbox);
        obstacles.push_back(obstacle);
      }
    }

    return obstacles;
  }

  bool isObstacleClass(const int & class_id)
  {
    // Define which object classes are considered obstacles
    // For humanoid navigation, this might include humans, furniture, etc.
    return (class_id == 0 || class_id == 1 || class_id == 2);  // Example classes
  }

  void updateObstacleMap(const std::vector<geometry_msgs::msg::Point> & obstacles,
                        const std::string & sensor_type)
  {
    // Update the combined obstacle map with new detections
    for (const auto & obstacle : obstacles) {
      // Transform to global frame if needed
      geometry_msgs::msg::Point global_obstacle = transformToGlobalFrame(obstacle);

      // Add to obstacle map with timestamp and sensor type
      obstacle_map_[global_obstacle] = {
        this->now(), sensor_type, getReliabilityScore(sensor_type)
      };
    }

    // Publish fused obstacle map
    publishFusedObstacles();
  }

  void publishFusedObstacles()
  {
    geometry_msgs::msg::PoseArray obstacle_array;
    obstacle_array.header.frame_id = "map";
    obstacle_array.header.stamp = this->now();

    for (const auto & [point, info] : obstacle_map_) {
      geometry_msgs::msg::Pose pose;
      pose.position = point;
      obstacle_array.poses.push_back(pose);
    }

    fused_obstacles_pub_->publish(obstacle_array);
  }

  rclcpp::Subscription<sensor_msgs::msg::LaserScan>::SharedPtr laser_sub_;
  rclcpp::Subscription<vision_msgs::msg::Detection2DArray>::SharedPtr detection_sub_;
  rclcpp::Publisher<geometry_msgs::msg::PoseArray>::SharedPtr fused_obstacles_pub_;
  rclcpp_action::Client<nav2_msgs::action::NavigateToPose>::SharedPtr nav_client_;

  struct ObstacleInfo {
    builtin_interfaces::msg::Time timestamp;
    std::string sensor_type;
    double reliability;
  };

  std::map<geometry_msgs::msg::Point, ObstacleInfo> obstacle_map_;
};

}  // namespace nav2_humanoid_integration
```

## Practical Examples

### Example 1: Humanoid Navigation in Indoor Environment

Implementing navigation for indoor humanoid robot:

```cpp
// Complete humanoid navigation example
#include "rclcpp/rclcpp.hpp"
#include "nav2_msgs/action/navigate_to_pose.hpp"
#include "geometry_msgs/msg/pose_stamped.hpp"
#include "tf2_ros/transform_listener.h"

class HumanoidNavigationExample : public rclcpp::Node
{
public:
  HumanoidNavigationExample()
  : Node("humanoid_navigation_example")
  {
    // Create action client for navigation
    nav_client_ = rclcpp_action::create_client<nav2_msgs::action::NavigateToPose>(
      this, "navigate_to_pose"
    );

    // Initialize TF listener
    tf_buffer_ = std::make_shared<tf2_ros::Buffer>(this->get_clock());
    tf_listener_ = std::make_shared<tf2_ros::TransformListener>(*tf_buffer_);

    // Set up navigation goals
    setupNavigationGoals();

    // Start navigation sequence
    timer_ = this->create_wall_timer(
      std::chrono::seconds(10),
      std::bind(&HumanoidNavigationExample::executeNavigationSequence, this)
    );
  }

private:
  void setupNavigationGoals()
  {
    // Define navigation goals for the humanoid robot
    geometry_msgs::msg::PoseStamped goal1;
    goal1.header.frame_id = "map";
    goal1.pose.position.x = 2.0;
    goal1.pose.position.y = 1.5;
    goal1.pose.orientation.w = 1.0;
    navigation_goals_.push_back(goal1);

    geometry_msgs::msg::PoseStamped goal2;
    goal2.header.frame_id = "map";
    goal2.pose.position.x = -1.0;
    goal2.pose.position.y = 3.0;
    goal2.pose.orientation.w = 1.0;
    navigation_goals_.push_back(goal2);

    geometry_msgs::msg::PoseStamped goal3;
    goal3.header.frame_id = "map";
    goal3.pose.position.x = 0.0;
    goal3.pose.position.y = -2.0;
    goal3.pose.orientation.w = 1.0;
    navigation_goals_.push_back(goal3);
  }

  void executeNavigationSequence()
  {
    if (current_goal_index_ >= navigation_goals_.size()) {
      RCLCPP_INFO(this->get_logger(), "Navigation sequence completed");
      return;
    }

    // Send current goal to Nav2
    sendNavigationGoal(navigation_goals_[current_goal_index_]);
    current_goal_index_++;
  }

  void sendNavigationGoal(const geometry_msgs::msg::PoseStamped & goal)
  {
    using GoalHandle = rclcpp_action::ClientGoalHandle<nav2_msgs::action::NavigateToPose>;

    // Wait for the action server to be ready
    if (!nav_client_->wait_for_action_server(std::chrono::seconds(5))) {
      RCLCPP_ERROR(this->get_logger(), "Navigation action server not available");
      return;
    }

    // Create the goal
    auto goal_msg = nav2_msgs::action::NavigateToPose::Goal();
    goal_msg.pose = goal;

    // Set goal options
    auto goal_options = rclcpp_action::Client<GoalHandle>::SendGoalOptions();
    goal_options.result_callback = [this](const GoalHandle::WrappedResult & result) {
      switch (result.code) {
        case rclcpp_action::ResultCode::SUCCEEDED:
          RCLCPP_INFO(this->get_logger(), "Navigation goal succeeded");
          break;
        case rclcpp_action::ResultCode::ABORTED:
          RCLCPP_ERROR(this->get_logger(), "Navigation goal was aborted");
          break;
        case rclcpp_action::ResultCode::CANCELED:
          RCLCPP_ERROR(this->get_logger(), "Navigation goal was canceled");
          break;
        default:
          RCLCPP_ERROR(this->get_logger(), "Unknown result code");
          break;
      }
    };

    // Send the goal
    auto future_goal = nav_client_->async_send_goal(goal_msg, goal_options);
  }

  rclcpp_action::Client<nav2_msgs::action::NavigateToPose>::SharedPtr nav_client_;
  std::shared_ptr<tf2_ros::Buffer> tf_buffer_;
  std::shared_ptr<tf2_ros::TransformListener> tf_listener_;
  rclcpp::TimerBase::SharedPtr timer_;

  std::vector<geometry_msgs::msg::PoseStamped> navigation_goals_;
  size_t current_goal_index_ = 0;
};
```

### Example 2: Social Navigation for Humanoid Robot

Implementing social navigation behaviors:

```cpp
// Social navigation for humanoid robots
#include <map>
#include <vector>
#include "rclcpp/rclcpp.hpp"
#include "geometry_msgs/msg/pose_stamped.hpp"
#include "geometry_msgs/msg/twist.hpp"

class HumanoidSocialNavigation : public rclcpp::Node
{
public:
  HumanoidSocialNavigation()
  : Node("humanoid_social_navigation")
  {
    // Initialize parameters for social navigation
    this->declare_parameter("personal_space_radius", 1.0);
    this->declare_parameter("social_zone_radius", 2.0);
    this->declare_parameter("approach_speed", 0.3);

    personal_space_radius_ = this->get_parameter("personal_space_radius").as_double();
    social_zone_radius_ = this->get_parameter("social_zone_radius").as_double();
    approach_speed_ = this->get_parameter("approach_speed").as_double();
  }

  geometry_msgs::msg::Twist applySocialNavigation(
    const geometry_msgs::msg::Twist & original_cmd,
    const std::vector<geometry_msgs::msg::Point> & humans,
    const geometry_msgs::msg::PoseStamped & robot_pose)
  {
    geometry_msgs::msg::Twist social_cmd = original_cmd;

    // Check for humans in the environment
    for (const auto & human : humans) {
      double dist = nav2_util::geometry_utils::euclidean_distance(
        robot_pose.pose.position, human);

      if (dist < social_zone_radius_) {
        // Human detected in social zone
        if (dist < personal_space_radius_) {
          // Too close to personal space, stop or move away
          social_cmd.linear.x = std::max(-0.1, social_cmd.linear.x - 0.2);
          social_cmd.angular.z = calculateSocialAvoidance(robot_pose, human);
        } else {
          // In social zone but outside personal space, adjust approach
          social_cmd.linear.x = std::min(approach_speed_, social_cmd.linear.x * 0.5);
          social_cmd.angular.z = calculateSocialApproach(robot_pose, human);
        }
      }
    }

    return social_cmd;
  }

private:
  double calculateSocialAvoidance(const geometry_msgs::msg::PoseStamped & robot_pose,
                                 const geometry_msgs::msg::Point & human)
  {
    // Calculate angular velocity to avoid human while maintaining social norms
    double angle_to_human = atan2(
      human.y - robot_pose.pose.position.y,
      human.x - robot_pose.pose.position.x
    );

    double robot_yaw = tf2::getYaw(robot_pose.pose.orientation);
    double relative_angle = angles::normalize_angle(angle_to_human - robot_yaw);

    // Move around the human following social norms (e.g., pass on the right)
    if (relative_angle > 0) {
      return -0.3;  // Turn left to pass on the right
    } else {
      return 0.3;   // Turn right to pass on the right
    }
  }

  double calculateSocialApproach(const geometry_msgs::msg::PoseStamped & robot_pose,
                                const geometry_msgs::msg::Point & human)
  {
    // Calculate angular velocity for appropriate approach
    double angle_to_human = atan2(
      human.y - robot_pose.pose.position.y,
      human.x - robot_pose.pose.position.x
    );

    double robot_yaw = tf2::getYaw(robot_pose.pose.orientation);
    double relative_angle = angles::normalize_angle(angle_to_human - robot_yaw);

    // Approach at an appropriate angle (not directly)
    if (std::abs(relative_angle) > M_PI / 3) {
      // Not facing toward human, adjust orientation
      return std::copysign(0.1, relative_angle);
    }

    return 0.0;  // Maintain current orientation
  }

  double personal_space_radius_;
  double social_zone_radius_;
  double approach_speed_;
};
```

## Performance Optimization

### Navigation Performance Considerations

Optimizing Nav2 for humanoid robots:

- **Computational Efficiency**: Balance algorithm complexity with real-time requirements
- **Memory Management**: Optimize memory usage for path planning and costmap operations
- **Sensor Integration**: Efficiently fuse multiple sensor modalities
- **Dynamic Reconfiguration**: Adapt parameters based on environment conditions

### Monitoring and Diagnostics

```cpp
// Navigation performance monitoring
#include "rclcpp/rclcpp.hpp"
#include "nav2_msgs/msg/position_path_msg.hpp"

class HumanoidNavigationMonitor : public rclcpp::Node
{
public:
  HumanoidNavigationMonitor()
  : Node("humanoid_navigation_monitor")
  {
    // Create publishers for diagnostic information
    performance_pub_ = this->create_publisher<std_msgs::msg::Float64MultiArray>(
      "navigation_performance", 10
    );

    // Set up performance monitoring timer
    monitor_timer_ = this->create_wall_timer(
      std::chrono::milliseconds(100),
      std::bind(&HumanoidNavigationMonitor::monitorPerformance, this)
    );
  }

private:
  void monitorPerformance()
  {
    // Collect performance metrics
    std::vector<double> performance_metrics = {
      getLocalPlanComputationTime(),
      getGlobalPlanComputationTime(),
      getControllerComputationTime(),
      getCurrentPathLength(),
      getCurrentVelocity()
    };

    // Publish performance data
    std_msgs::msg::Float64MultiArray msg;
    msg.data = performance_metrics;
    performance_pub_->publish(msg);
  }

  double getLocalPlanComputationTime() { /* Implementation */ return 0.0; }
  double getGlobalPlanComputationTime() { /* Implementation */ return 0.0; }
  double getControllerComputationTime() { /* Implementation */ return 0.0; }
  double getCurrentPathLength() { /* Implementation */ return 0.0; }
  double getCurrentVelocity() { /* Implementation */ return 0.0; }

  rclcpp::Publisher<std_msgs::msg::Float64MultiArray>::SharedPtr performance_pub_;
  rclcpp::TimerBase::SharedPtr monitor_timer_;
};
```

## Hands-on Exercises

### Exercise 1: Nav2 Installation and Basic Configuration

**Objective**: Install and configure Nav2 for a humanoid robot simulation.

**Steps**:
1. Install ROS 2 and Nav2 packages
2. Set up a humanoid robot model in Gazebo or Isaac Sim
3. Configure basic Nav2 parameters for the robot
4. Test basic navigation in a simple environment
5. Verify that localization and path planning work correctly

**Expected Outcome**: A working Nav2 setup with basic navigation capabilities for a humanoid robot.

### Exercise 2: Costmap Configuration for Humanoid Navigation

**Objective**: Configure local and global costmaps for humanoid-specific navigation.

**Steps**:
1. Set up appropriate robot footprint for bipedal locomotion
2. Configure inflation parameters for balance maintenance
3. Adjust costmap resolution for detailed obstacle detection
4. Test costmap updates with different obstacle types
5. Validate that costmaps reflect humanoid-specific constraints

**Expected Outcome**: Properly configured costmaps that account for humanoid navigation requirements.

### Exercise 3: Path Planning with Humanoid Constraints

**Objective**: Implement and test path planning with humanoid-specific constraints.

**Steps**:
1. Create a custom path planner that considers step size
2. Configure global planner parameters for humanoid locomotion
3. Test path planning in environments with narrow passages
4. Evaluate path smoothness and feasibility for bipedal locomotion
5. Compare with standard path planning approaches

**Expected Outcome**: A path planning system that generates humanoid-appropriate paths.

### Exercise 4: Local Navigation and Control

**Objective**: Implement local navigation controller for humanoid robot.

**Steps**:
1. Configure local controller parameters for humanoid speeds
2. Implement balance-aware velocity commands
3. Test local navigation in dynamic environments
4. Validate obstacle avoidance behavior
5. Evaluate navigation performance and stability

**Expected Outcome**: A stable local navigation system that maintains humanoid balance.

### Exercise 5: Perception Integration

**Objective**: Integrate perception data with navigation system.

**Steps**:
1. Set up sensor processing for navigation-relevant data
2. Integrate laser and visual perception with costmaps
3. Implement dynamic obstacle detection and avoidance
4. Test navigation with moving obstacles
5. Evaluate system robustness in complex scenarios

**Expected Outcome**: A navigation system that effectively uses perception data for safe navigation.

### Challenge Exercise: Complete Humanoid Navigation System

**Objective**: Build a complete navigation system for humanoid robot with all components.

**Steps**:
1. Integrate all Nav2 components with humanoid-specific configurations
2. Implement custom plugins for humanoid navigation requirements
3. Add social navigation capabilities for human environments
4. Test the complete system in complex scenarios
5. Optimize performance and validate robustness
6. Document the complete system architecture and performance

**Expected Outcome**: A complete, optimized navigation system for humanoid robots with all components working together.