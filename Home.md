# Simulation Explanations

## Overview

This document describes each step in the GAMA traffic simulation comparing chaotic human drivers vs cooperative autonomous vehicles (AVs).

---

## [INIT] Initialization Phase

| Step | What It Does | How It's Implemented | Exact Code |
|------|--------------|---------------------|------------|
| **create traffic_signals** | Creates 5x5 grid of intersections with traffic lights cycling through NS-green → NS-yellow → EW-green → EW-yellow. Row sync for "green waves". | `intersection` species with `change_signal` reflex. `time_to_change`: 8-11s, `yellow_time`: 2s | `loop row from: 0 to: grid_size - 1 { string shared_state <- flip(0.5) ? "ns_green" : "ew_green"; }` |
| **create cars (50)** | Spawns 50 human cars with personalities: Aggressive (30%), Timid (30%), Normal (40%). Each has different following distances and patience. | `car` species. `aggressiveness` 0-1 determines type. | `aggressiveness <- rnd(1.0); is_aggressive_driver <- aggressiveness > 0.7; is_timid_driver <- aggressiveness < 0.3;` |
| **create AVs (50)** | Spawns 50 AVs with consistent behavior, safe following distance, V2V communication, smart routing. | `autonomous_car` species with platooning. | `max_speed <- 5.0; min_safety_distance <- 4.0; do smart_reroute;` |

---

## [TRAFFIC SIGNALS]

| Step | What It Does | How It's Implemented | Exact Code |
|------|--------------|---------------------|------------|
| **counter--** | Each intersection decrements its timer by simulation step (0.1s). | `change_signal` reflex updates counter each step. | `counter <- counter + step;` |
| **counter=0? [Decision]** | Check if timer reached phase duration (8-11s green, 2s yellow). | Compares counter to `time_to_change` or `yellow_time`. | `if (counter >= time_to_change) { ... }` |
| **change_signal()** | Cycles: NS-green → NS-yellow → EW-green → EW-yellow → repeat | State machine with 4 states, resets counter on change. | `if signal_state = "ns_green" { signal_state <- "ns_yellow"; } ... counter <- 0.0;` |
| **broadcast state** | Vehicles query nearest light via `get_current_color()`. | Traffic lights derive color from parent intersection state. | `string get_current_color { if (light_direction = "NS") { if signal_state = "ns_green" { return "green"; } ... } }` |

---

## [HUMAN CARS]
### [Base Behavior]

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **chaotic_speed_variance()** | always | Random acceleration/deceleration. Non-aggressive may tap brakes randomly. | `random_factor = 1.0 + (rnd(variance*2) - variance)` |
| **flip(0.02) distracted?** | **2%** | Each step, 2% chance to become distracted. Lasts 1-3 seconds. | `if (flip(0.02)) { is_distracted <- true; distraction_timer <- 0.0; }` |
| **slow reaction** | when distracted | Miss traffic lights, fail to detect threats, reduced perception. | `if !is_distracted or flip(attention_level): do find_traffic_light;` |

### [Being Tailgated Detection]

| Step | Condition | What It Does | Exact Code |
|------|-----------|--------------|------------|
| **being tailgated?** | vehicle behind < 12m | Scan for vehicles behind that are tailgating/honking. | `if (behind_dot < -1.0 and dist < 12.0) { if (c.is_tailgating or c.honking) { being_tailgated <- true; } }` |

### [TIMID DRIVERS](aggressiveness < 0.3)

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **get nervous** | always | Timid drivers become nervous when tailgated. | `is_nervous <- true;` |
| **flip(0.15) stress distract?** | **15%** | Become distracted from stress. | `if (flip(0.15)) { is_distracted <- true; distraction_timer <- 0.0; }` |
| **flip(0.3) erratic speed?** | **30%** | Nervous speed changes. | `if (flip(0.3)) { ... }` |
| **flip(0.5) accel or brake?** | **50/50** | Randomly accelerate (1.1-1.3x) or brake (0.7-0.9x). | `if (flip(0.5)) { speed <- speed * (1.1 + rnd(0.2)); } else { speed <- speed * (0.7 + rnd(0.2)); }` |
| **flip(0.2) slow way down?** | **20%** | Slow down significantly to let tailgater pass. | `if (flip(0.2)) { speed <- speed * 0.5; }` |
| **flip(0.1) wobbly near miss?** | **10%** | Wobbly steering from nervousness causes near miss. | `if (stress_level > 5.0 and flip(0.1)) { total_near_misses <- total_near_misses + 1; }` |

### [AGGRESSIVE DRIVERS] (aggressiveness > 0.7)

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **ROAD RAGE!** | always | Enter road rage mode, timer starts building. | `road_rage_timer <- road_rage_timer + step;` |
| **flip(0.25) brake check?** | **25%** | Sharp brake to scare tailgater. Speed drops to 40%. | `if (stress_level > 2.0 and flip(0.25)) { is_brake_checking <- true; speed <- speed * 0.4; total_near_misses++; }` |
| **flip(0.3) drive slow on purpose?** | **30%** | Deliberately slow down to annoy tailgater. | `if (stress_level > 4.0 and !is_brake_checking and flip(0.3)) { speed <- min(speed, max_speed * 0.4); }` |
| **flip(0.5) honk back?** | **50%** | If being honked at, honk back. | `if (being_honked_at and flip(0.5)) { honking <- true; }` |
| **flip(0.4) block lane change?** | **40%** | Move to block tailgater's lane change attempts. | `if (is_lane_clear(other_lane) and flip(0.4)) { do do_lane_change(other_lane); speed <- speed * 1.2; }` |
| **flip(0.1) extreme rage?** | **10%** | Dangerous maneuvers when timer > 5s and stress > 7. | `if (road_rage_timer > 5.0 and stress_level > 7.0 and flip(0.1)) { ... }` |
| **flip(0.5) stop or floor it?** | **50/50** | Either full stop (dangerous) or floor it (max * 1.3). | `if (flip(0.5)) { speed <- 0.0; is_stopped <- true; } else { speed <- max_speed * 1.3; }` |

### [NORMAL DRIVERS]  (0.3 <= aggressiveness <= 0.7)

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **check mirrors** | always | Check mirrors when being tailgated. | (awareness action) |
| **flip(0.08) get distracted?** | **8%** | Get slightly distracted. | `if (flip(0.08)) { is_distracted <- true; distraction_timer <- 0.0; }` |
| **flip(0.2) speed up slightly?** | **20%** | Speed up to create space behind. | `if (flip(0.2) and speed < max_speed) { speed <- min(speed * 1.15, max_speed * 1.1); }` |
| **flip(0.1) brake check?** | **10%** | Occasional brake check if very annoyed (stress > 6). | `if (stress_level > 6.0 and aggressiveness > 0.5 and flip(0.1)) { is_brake_checking <- true; speed <- speed * 0.5; }` |

### [Tailgaiting Others]

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **car ahead too slow?** | condition | Check if car ahead going < 90% of your max speed. | `if (dist < min_safety_distance * 3 and car_ahead.speed < max_speed * 0.9) { is_tailgating <- true; }` |
| **flip(0.3) honk?** | **30%** | While tailgating, sometimes honk. | `honking <- flip(0.3);` |
| **patience=0?** | condition | Patience builds up. Aggressive: +4/step, Normal: +2/step. | `if (is_aggressive_driver) { patience <- patience + 4; } else { patience <- patience + 2; }` |
| **flip(0.4) risky overtake?** | **40%** | Very aggressive drivers (>0.85) may do risky overtakes. | `bool risky_overtake <- (aggressiveness > 0.85 and flip(0.4));` |
| **OVERTAKE!** | when patience=0 | Either opposing lane (dangerous) or safe lane change. | `in_opposing_lane <- true; speed <- min(speed * 1.35, max_speed * 1.25);` |

### [Traffic Signals Interaction]

| Step | Probability | What It Does | Exact Code |
|------|-------------|--------------|------------|
| **GREEN** | - | Proceed normally. | (continue driving) |
| **YELLOW - Aggressive** | always | Gun it through yellow. | `speed <- min(speed * 1.3, max_speed * 1.2);` |
| **YELLOW - Timid** | always | Stop early, always stop on yellow. | `do stop_for_light;` |
| **YELLOW - Normal** | 50/50 | 50% gun it, 50% stop. | `if (flip(0.5)) { ... }` |
| **RED - flip(0.4) run red?** | **40%** | Aggressive driver, close to light, going fast - may run red! | `if (is_aggressive_driver and dist < 8.0 and speed > max_speed * 0.7) { if (flip(0.4)) { total_red_light_runs++; } }` |

---

## [AUTONOMOUS VEHICLES]

| Step | What It Does | How It's Implemented | Exact Code |
|------|--------------|---------------------|------------|
| **AV within platoon dist?** | Check for other AVs within 80m for V2V communication and platooning. | Scans `autonomous_car` agents within range. | `list<autonomous_car> nearby <- autonomous_car where (each.distance_to(self) <= 80);` |
| **form_platoon()** | Form cooperative platoon with 3-12m spacing. Match leader's speed. | Platoon followers sync speed with leader. | `in_platoon <- true; platoon_leader <- av_ahead; target_speed <- av_ahead.target_speed;` |
| **signal_aware_speed()** | Calculate optimal speed to catch green lights using signal timing. | Uses `time_to_green` from intersection. | `float time_to_green <- nearest_intersection.time_to_green(dir); float time_to_arrive <- dist / speed;` |
| **can make green?** | Compare arrival time to remaining green time. | Decision point for accelerate vs coast. | `if (time_to_arrive < green_remaining - 1.0) { // accelerate } else { // coast }` |
| **accelerate** | Gentle acceleration to catch green. Max 115% of max_speed. | Smooth acceleration rate of 0.3/step. | `target_speed <- min(max_speed * 1.15, speed * 1.2);` |
| **coast** | Slow down to arrive just as signal turns green. | Optimal speed = distance / time_to_green. | `float ideal_speed <- dist / optimal_arrival; target_speed <- max(max_speed * 0.5, ideal_speed);` |
| **chaotic human nearby?** | Detect human drivers and analyze aggressiveness. | Track aggressive drivers for defensive mode. | `surrounding_aggressiveness <- mean(nearby_humans collect each.aggressiveness);` |
| **defensive_mode()** | Increase safety margins, slow down 20%, yield to aggressive drivers. | Triggered when aggressive humans detected nearby. | `defensive_mode <- true; speed_adjustment <- 0.8; min_safety_distance <- 6.0;` |
| **congestion detected?** | Monitor vehicle counts on route. Check shared congestion data. | Triggers reroute if max count >= 3. | `if (max_count >= 3 or route_congestion > 2.0) { should_reroute <- true; }` |
| **smart_reroute()** | Calculate optimal route: distance + traffic + signals. | Weighted shortest path with congestion/signal penalties. | `weight <- distance + capacity_ratio * 15 + time_to_green * 2; if (currently_green) weight <- weight - 5;` |
| **v2v_communicate()** | Share traffic light status and road congestion with nearby AVs. | Updates shared maps for collective knowledge. | `av.shared_light_status[light] <- shared_light_status[light]; av.shared_road_congestion[r] <- shared_road_congestion[r];` |

---

## [RECOVERY] Stress Recovery

| Process | What It Does | How It's Implemented | Exact Code |
|---------|--------------|---------------------|------------|
| **stress_recovery** | When not being tailgated/honked, stress decreases. Resets rage when stress < 1. | Runs each step when not tailgated. | `stress_level <- max(0.0, stress_level - step * 0.3); if (stress_level < 1.0) { road_rage_timer <- 0.0; is_nervous <- false; }` |

---

## Probability Summary Table

| Decision | Probability | Context |
|----------|-------------|---------|
| Base distraction | 2% | Every step |
| Timid stress distraction | 15% | When tailgated |
| Timid erratic speed | 30% | When nervous |
| Timid slow down | 20% | When stressed > 3 |
| Timid near miss | 10% | When stressed > 5 |
| Aggressive brake check | 25% | When stressed > 2 |
| Aggressive slow block | 30% | When stressed > 4 |
| Aggressive honk back | 50% | When being honked at |
| Aggressive block pass | 40% | When stressed > 5 |
| Aggressive extreme rage | 10% | Timer > 5s, stress > 7 |
| Normal distraction | 8% | When tailgated |
| Normal speed up | 20% | When tailgated |
| Normal brake check | 10% | When stressed > 6 |
| Tailgating honk | 30% | When tailgating |
| Risky overtake | 40% | Aggressive > 0.85 |
| Run red light | 40% | Aggressive + close + fast |

---

## Key Differences: Human vs AV

| Aspect | Human Drivers | Autonomous Vehicles |
|--------|--------------|---------------------|
| **Speed** | Variable (±40%), random braking | Consistent, smooth |
| **Distraction** | 2-8% chance each step | Never distracted |
| **Tailgate Response** | Brake checks, rage, blocking | Yield, defensive mode |
| **Signal Behavior** | May run reds, gun yellows | Signal-aware timing, never run reds |
| **Communication** | Honking (aggressive) | V2V data sharing |
| **Routing** | Fixed route | Smart reroute around congestion |
| **Coordination** | None (competitive) | Platooning, collective knowledge |
