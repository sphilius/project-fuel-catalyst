# CLAUDE.md - AI Assistant Guide for Fuel Catalyst

**Version:** 1.0
**Last Updated:** 2025-11-17
**Project:** Fuel Catalyst - 2D Physics-Based Action RPG/Platformer

---

## Purpose of This Document

This document serves as a comprehensive guide for AI assistants (like Claude, GitHub Copilot, or other LLM-based coding assistants) working on the Fuel Catalyst project. It provides essential context about the codebase structure, development workflows, coding conventions, and project-specific guidelines to ensure consistent, high-quality contributions.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Current State & Development Phase](#current-state--development-phase)
3. [Technology Stack](#technology-stack)
4. [Codebase Structure](#codebase-structure)
5. [Coding Conventions & Style Guide](#coding-conventions--style-guide)
6. [Development Workflows](#development-workflows)
7. [Key Systems & Architecture](#key-systems--architecture)
8. [Testing Guidelines](#testing-guidelines)
9. [Performance Requirements](#performance-requirements)
10. [Common Tasks & Patterns](#common-tasks--patterns)
11. [What AI Assistants Should Know](#what-ai-assistants-should-know)
12. [What AI Assistants Should NOT Do](#what-ai-assistants-should-not-do)
13. [Resources & References](#resources--references)

---

## Project Overview

### What is Fuel Catalyst?

Fuel Catalyst is a **2D physics-based action RPG/platformer** where players manipulate fundamental forces (electromagnetism and gravity) to navigate environments, solve puzzles, and engage in tactical combat.

### Core Concept

"Players don't just navigate the world—they rewrite its physics, turning fundamental forces into tactical tools."

### Key Features

- **Electromagnetism System:** Attract, repel, stick, pulse, and chain metallic objects
- **Gravity Manipulation:** Weight shift, gravity wells, anti-gravity fields, directional gravity
- **Emergent Gameplay:** Multiple solutions to every obstacle
- **Physics-First Combat:** Use environment and forces as weapons
- **Speedrun-Friendly:** Optimized movement tech and timer support

### Target Platforms

- **Primary:** PC (Windows, macOS, Linux)
- **Future:** Potential console ports (Switch, PlayStation, Xbox)

---

## Current State & Development Phase

### ⚠️ CRITICAL: Project Status

**AS OF 2025-11-17:**

- **Phase:** Pre-Development / Planning Complete
- **Code Implementation:** 0% (No code written yet)
- **Godot Project:** Not initialized
- **Documentation:** Comprehensive GDD/PRD complete

### What Exists

- ✅ Comprehensive Game Design Document (fuel-catalyst-gdd-prd.md)
- ✅ Product Requirements Document
- ✅ Technical architecture specifications
- ✅ Development roadmap
- ✅ Implementation examples in GDScript

### What Does NOT Exist Yet

- ❌ Godot project files (project.godot)
- ❌ Directory structure (res:// folders)
- ❌ Any game code (.gd files)
- ❌ Assets (sprites, audio)
- ❌ Scenes (.tscn files)
- ❌ Tests

### Immediate Next Steps

1. Initialize Godot 4.2+ project
2. Create directory structure
3. Implement player controller
4. Build physics systems prototype
5. Create test levels

**When AI assistants join this project in the future, check git history and file structure to determine current development phase.**

---

## Technology Stack

### Game Engine

- **Engine:** Godot 4.2 or later
- **Why Godot:** Free, open-source, excellent 2D physics, active community, cross-platform

### Programming Language

- **Primary:** GDScript
- **Reasoning:** Native to Godot, Python-like syntax, optimized for game development

### Version Control

- **VCS:** Git
- **Platform:** GitHub (repository: project-fuel-catalyst)
- **Branching:** Feature branches with `claude/` prefix for AI-generated work

### Development Tools

- **IDE Options:**
  - Godot's built-in script editor
  - VS Code with "godot-tools" extension
  - Any text editor with GDScript syntax support

### Build & Deployment

- **Export:** Godot's built-in export templates
- **Target:** Desktop executables (Windows .exe, macOS .app, Linux binary)

---

## Codebase Structure

### Current Structure (As of 2025-11-17)

```
project-fuel-catalyst/
├── .git/                          # Git repository
├── README.md                      # Project overview
├── fuel-catalyst-gdd-prd.md      # Comprehensive design document
├── UPDATES.md                     # Status report and roadmap
└── CLAUDE.md                      # This file - AI assistant guide
```

### Planned Structure (To Be Created)

```
project-fuel-catalyst/
├── .git/
├── .gitignore                     # Godot-specific ignores
├── README.md
├── LICENSE
├── fuel-catalyst-gdd-prd.md
├── UPDATES.md
├── CLAUDE.md
├── project.godot                  # Godot project configuration
│
├── res://                         # Godot resource root (virtual path)
│   │
│   ├── scenes/                    # All .tscn scene files
│   │   ├── player/
│   │   │   ├── Player.tscn        # Player character scene
│   │   │   └── PlayerController.gd
│   │   │
│   │   ├── physics/
│   │   │   ├── MetallicObject.tscn
│   │   │   ├── GravityWell.tscn
│   │   │   └── MagneticField.tscn
│   │   │
│   │   ├── levels/
│   │   │   ├── TestLevel1.tscn
│   │   │   ├── TestLevel2.tscn
│   │   │   └── TestLevel3.tscn
│   │   │
│   │   ├── enemies/
│   │   │   ├── BaseEnemy.tscn
│   │   │   └── TurretEnemy.tscn
│   │   │
│   │   └── ui/
│   │       ├── HUD.tscn
│   │       ├── MainMenu.tscn
│   │       └── PauseMenu.tscn
│   │
│   ├── scripts/                   # All .gd script files
│   │   ├── core/
│   │   │   ├── GameManager.gd     # Singleton for game state
│   │   │   ├── PhysicsManager.gd  # Physics systems coordinator
│   │   │   └── SaveSystem.gd      # Save/load functionality
│   │   │
│   │   ├── systems/
│   │   │   ├── MagneticSystem.gd  # Electromagnetism logic
│   │   │   ├── GravitySystem.gd   # Gravity manipulation
│   │   │   └── UpgradeSystem.gd   # Player progression
│   │   │
│   │   ├── utilities/
│   │   │   ├── PhysicsHelper.gd   # Shared physics calculations
│   │   │   ├── VectorMath.gd      # Vector utilities
│   │   │   └── Constants.gd       # Global constants
│   │   │
│   │   └── ai/
│   │       ├── BaseEnemyAI.gd
│   │       └── StateMachine.gd
│   │
│   ├── assets/
│   │   ├── sprites/
│   │   │   ├── player/
│   │   │   ├── enemies/
│   │   │   ├── objects/
│   │   │   └── environment/
│   │   │
│   │   ├── audio/
│   │   │   ├── sfx/
│   │   │   └── music/
│   │   │
│   │   └── fonts/
│   │
│   └── tests/                     # Test scenes and scripts (future)
│       └── unit/
│
└── docs/                          # Additional documentation
    ├── architecture/
    ├── design/
    └── api/
```

### Directory Conventions

- **scenes/**: Contains all `.tscn` scene files, organized by type
- **scripts/**: Contains all `.gd` script files, organized by purpose
- **assets/**: Contains all non-code resources (sprites, audio, fonts)
- **tests/**: Contains test scenes and unit test scripts (when implemented)

**Important:** Godot uses `res://` as the virtual root path for all project resources.

---

## Coding Conventions & Style Guide

### GDScript Style Guide

Follow the [official Godot GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) with the following project-specific conventions:

### Naming Conventions

```gdscript
# Classes: PascalCase
class_name PlayerController extends CharacterBody2D

# Variables: snake_case
var player_velocity: Vector2
var max_speed: float = 300.0

# Constants: SCREAMING_SNAKE_CASE
const MAX_MAGNETISM_RANGE: float = 500.0
const GRAVITY_CONSTANT: float = 980.0

# Functions: snake_case
func apply_magnetic_force(target: RigidBody2D, strength: float) -> void:
    pass

# Signals: past tense, snake_case
signal player_died
signal ability_upgraded(ability_name: String, new_level: int)

# Private variables/functions: prefix with underscore
var _internal_state: int = 0
func _calculate_trajectory() -> Vector2:
    pass
```

### File Structure

Every GDScript file should follow this structure:

```gdscript
# Brief description of what this script does
# Copyright notice (if applicable)

extends BaseClass  # or class_name if defining a class

# ============================================================================
# SIGNALS
# ============================================================================

signal something_happened

# ============================================================================
# CONSTANTS
# ============================================================================

const MAX_VALUE: int = 100

# ============================================================================
# EXPORTS (Inspector variables)
# ============================================================================

@export var speed: float = 200.0
@export_range(0, 1) var magnetic_strength: float = 0.5

# ============================================================================
# PUBLIC VARIABLES
# ============================================================================

var current_health: int = 100

# ============================================================================
# PRIVATE VARIABLES
# ============================================================================

var _velocity: Vector2 = Vector2.ZERO

# ============================================================================
# ONREADY VARIABLES
# ============================================================================

@onready var sprite: Sprite2D = $Sprite2D
@onready var collision: CollisionShape2D = $CollisionShape2D

# ============================================================================
# LIFECYCLE METHODS (in order)
# ============================================================================

func _ready() -> void:
    pass

func _process(delta: float) -> void:
    pass

func _physics_process(delta: float) -> void:
    pass

# ============================================================================
# PUBLIC METHODS
# ============================================================================

func take_damage(amount: int) -> void:
    pass

# ============================================================================
# PRIVATE METHODS
# ============================================================================

func _update_state() -> void:
    pass

# ============================================================================
# SIGNAL CALLBACKS
# ============================================================================

func _on_area_entered(area: Area2D) -> void:
    pass
```

### Type Hints

**ALWAYS use type hints** for better code clarity and error detection:

```gdscript
# Good - with type hints
func calculate_force(mass: float, acceleration: float) -> float:
    return mass * acceleration

var velocity: Vector2 = Vector2.ZERO
var objects: Array[RigidBody2D] = []

# Bad - no type hints
func calculate_force(mass, acceleration):
    return mass * acceleration

var velocity = Vector2.ZERO
var objects = []
```

### Comments

```gdscript
# Use comments to explain WHY, not WHAT
# The code itself should be self-documenting for WHAT it does

# Good comment - explains reasoning
# We clamp velocity to prevent tunneling through thin walls at high speeds
velocity = velocity.clamp(-MAX_VELOCITY, MAX_VELOCITY)

# Bad comment - just repeats the code
# Set velocity to clamped value
velocity = velocity.clamp(-MAX_VELOCITY, MAX_VELOCITY)

# Use doc comments for public functions
## Applies a magnetic force to the target object.
##
## Parameters:
##   target: The RigidBody2D to apply force to
##   strength: Force multiplier (0.0 to 1.0)
##
## Returns:
##   true if force was applied, false if target is out of range
func apply_magnetic_force(target: RigidBody2D, strength: float) -> bool:
    pass
```

### Code Organization

- **One class per file** (unless helper classes are tiny and tightly coupled)
- **Keep functions short** (ideally < 30 lines, max 50 lines)
- **Single Responsibility Principle** - each function/class does one thing well
- **DRY (Don't Repeat Yourself)** - extract common code into utilities

---

## Development Workflows

### Git Workflow

#### Branch Naming

```bash
# Feature branches
feature/player-controller
feature/magnetism-system
feature/level-1-design

# Bug fixes
bugfix/player-stuck-in-wall
bugfix/fps-drop-on-spawn

# AI assistant branches (automatic)
claude/implement-feature-01TAQk5EhVe6YFNyNCQGFoqK
```

#### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
# Format: <type>(<scope>): <subject>

# Types: feat, fix, docs, style, refactor, perf, test, chore

# Examples:
git commit -m "feat(player): implement basic movement controller"
git commit -m "fix(physics): resolve magnetic force calculation error"
git commit -m "docs(readme): add installation instructions"
git commit -m "refactor(gravity): extract gravity well logic to separate class"
git commit -m "perf(rendering): optimize sprite batching for 60fps"
git commit -m "test(player): add unit tests for movement edge cases"
```

#### Pull Request Process

1. **Create feature branch** from main
2. **Implement feature** with regular commits
3. **Test thoroughly** in Godot editor
4. **Update documentation** if needed
5. **Create PR** with description of changes
6. **Review and iterate**
7. **Merge** when approved

### Development Cycle

```
1. Plan → 2. Implement → 3. Test → 4. Iterate → 5. Commit → 6. Repeat
```

#### Typical Development Session

1. **Pull latest changes:** `git pull origin main`
2. **Create feature branch:** `git checkout -b feature/new-ability`
3. **Implement in small increments:**
   - Write code
   - Test in Godot (F5 to run)
   - Refine
4. **Commit working increment:** `git commit -m "feat(abilities): add pulse ability"`
5. **Continue until feature complete**
6. **Final testing and polish**
7. **Push and create PR:** `git push -u origin feature/new-ability`

### Testing Workflow

Currently manual testing only:

1. **Run scene in Godot** (F5 for project, F6 for current scene)
2. **Test core functionality** - does it work as expected?
3. **Test edge cases** - what if player does something unexpected?
4. **Monitor performance** - check FPS counter (enable in Godot debug)
5. **Check console** for errors/warnings
6. **Iterate based on findings**

**Future:** Unit tests using GdUnit or WAT (Godot testing frameworks)

---

## Key Systems & Architecture

### Core Systems Overview

Fuel Catalyst is built around several interconnected systems:

1. **Player Controller** - Movement, input handling, state management
2. **Magnetism System** - Electromagnetic forces and interactions
3. **Gravity System** - Gravity manipulation and directional gravity
4. **Physics Manager** - Coordinates physics calculations
5. **Upgrade System** - Ability unlocks and progression
6. **Enemy AI** - Enemy behavior and state machines
7. **Save System** - Persistence and game state
8. **UI System** - HUD, menus, feedback

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                       GameManager                           │
│                    (Singleton Autoload)                     │
│  - Game state, level transitions, save/load coordination   │
└────────────┬────────────────────────────────┬───────────────┘
             │                                │
             ▼                                ▼
┌────────────────────────┐      ┌────────────────────────────┐
│   PhysicsManager       │      │     UpgradeSystem          │
│   (Singleton Autoload) │      │   (Singleton Autoload)     │
│ - Magnetism system     │      │ - Ability unlocks          │
│ - Gravity system       │      │ - Skill tree               │
│ - Force calculations   │      │ - Player progression       │
└────────┬───────────────┘      └────────────────────────────┘
         │
         ├─────────────────┬──────────────────┐
         ▼                 ▼                  ▼
┌─────────────────┐ ┌──────────────┐ ┌──────────────────┐
│ MagneticSystem  │ │ GravitySystem│ │ PlayerController │
│ - Attract/repel │ │ - Weight     │ │ - Movement       │
│ - Pulse/chain   │ │ - Wells      │ │ - Abilities      │
│ - Fields        │ │ - Direction  │ │ - Input          │
└─────────────────┘ └──────────────┘ └──────────────────┘
```

### Singleton Pattern (Autoloads)

Godot uses autoloads for globally accessible singletons:

```gdscript
# In Project Settings > Autoload:
# GameManager = res://scripts/core/GameManager.gd
# PhysicsManager = res://scripts/core/PhysicsManager.gd
# UpgradeSystem = res://scripts/systems/UpgradeSystem.gd

# Access from anywhere:
GameManager.change_level("res://scenes/levels/Level2.tscn")
PhysicsManager.apply_magnetic_force(target, 0.8)
UpgradeSystem.unlock_ability("pulse")
```

### Physics System Implementation

The physics systems are the heart of Fuel Catalyst:

#### MagneticSystem.gd Structure

```gdscript
class_name MagneticSystem extends Node

# Handles all electromagnetic interactions

## Applies magnetic force between player and metallic object
func apply_magnetic_force(
    player: CharacterBody2D,
    target: RigidBody2D,
    mode: MagneticMode,
    strength: float
) -> void:
    # Calculate direction and distance
    var direction: Vector2 = (target.global_position - player.global_position).normalized()
    var distance: float = player.global_position.distance_to(target.global_position)

    # Apply inverse square law (realistic physics)
    var force_magnitude: float = (strength * MAGNETIC_CONSTANT) / (distance * distance)

    # Apply force based on mode (attract/repel)
    if mode == MagneticMode.ATTRACT:
        target.apply_central_force(direction * -force_magnitude)
    else:  # REPEL
        target.apply_central_force(direction * force_magnitude)

enum MagneticMode {
    ATTRACT,
    REPEL,
    PULSE,
    STICK,
    CHAIN
}
```

#### GravitySystem.gd Structure

```gdscript
class_name GravitySystem extends Node

# Handles gravity manipulation

## Modifies gravity for a specific node
func set_gravity_modifier(node: Node2D, modifier: float) -> void:
    if node is RigidBody2D:
        node.gravity_scale = modifier
    elif node is CharacterBody2D:
        # Store in metadata for custom gravity handling
        node.set_meta("gravity_modifier", modifier)

## Creates a localized gravity well
func create_gravity_well(position: Vector2, radius: float, strength: float) -> void:
    # Instantiate GravityWell scene
    var well = GRAVITY_WELL_SCENE.instantiate()
    well.global_position = position
    well.radius = radius
    well.strength = strength
    get_tree().current_scene.add_child(well)
```

### Player Controller Architecture

```gdscript
# PlayerController.gd

extends CharacterBody2D

# Movement states
enum MovementState {
    GROUNDED,
    AIRBORNE,
    WALL_SLIDE,
    DASHING
}

var current_state: MovementState = MovementState.AIRBORNE

func _physics_process(delta: float) -> void:
    # Get input
    var input_dir: Vector2 = _get_input_direction()

    # Apply gravity (modified by gravity system if needed)
    _apply_gravity(delta)

    # Handle state-specific movement
    match current_state:
        MovementState.GROUNDED:
            _handle_grounded_movement(input_dir, delta)
        MovementState.AIRBORNE:
            _handle_air_movement(input_dir, delta)
        MovementState.WALL_SLIDE:
            _handle_wall_slide(input_dir, delta)
        MovementState.DASHING:
            _handle_dash_movement(delta)

    # Apply physics abilities
    _handle_ability_input()

    # Move and update state
    move_and_slide()
    _update_state()
```

---

## Testing Guidelines

### Manual Testing Checklist

When testing any feature:

- [ ] **Functionality:** Does it work as intended?
- [ ] **Edge Cases:** What happens at boundaries (0, max, negative)?
- [ ] **Performance:** Is FPS stable at 60?
- [ ] **User Experience:** Does it feel good to use?
- [ ] **Visual Feedback:** Are effects clear and responsive?
- [ ] **Audio Feedback:** Do sounds trigger correctly?
- [ ] **Error Handling:** No console errors or warnings?
- [ ] **Integration:** Does it work with other systems?

### Physics Testing

For physics-based features:

- [ ] Test at different frame rates (30, 60, 120 FPS)
- [ ] Test with multiple objects (1, 5, 20+)
- [ ] Test extreme values (very high/low forces)
- [ ] Test edge cases (zero distance, max distance)
- [ ] Verify forces feel realistic and fun
- [ ] Check for tunneling or jittering

### Performance Testing

- **Target:** Stable 60 FPS on mid-range hardware
- **Monitor:** Use Godot's built-in profiler (Debug > Profiler)
- **Optimize:** If frame time > 16.6ms, investigate bottlenecks

```gdscript
# Performance monitoring in code
func _process(delta: float) -> void:
    if OS.is_debug_build():
        var fps: float = Engine.get_frames_per_second()
        if fps < 55.0:
            push_warning("FPS drop detected: %f" % fps)
```

---

## Performance Requirements

### Target Metrics

- **Frame Rate:** Locked 60 FPS
- **Frame Time:** < 16.6ms per frame
- **Physics Objects:** Support 50+ simultaneous RigidBody2D objects
- **Level Size:** Up to 4000x4000 pixels without performance degradation
- **Memory:** < 500MB RAM usage
- **Load Times:** < 2 seconds for level transitions

### Optimization Guidelines

1. **Use Object Pooling** for frequently spawned/destroyed objects
2. **Limit Physics Calculations** - only calculate forces for nearby objects
3. **Optimize Rendering** - use sprite batching, limit overdraw
4. **Profile Regularly** - identify bottlenecks early
5. **Lazy Loading** - load assets on-demand when possible

```gdscript
# Example: Range limiting for physics calculations
const MAX_PHYSICS_RANGE: float = 1000.0

func _physics_process(delta: float) -> void:
    for obj in metallic_objects:
        # Only calculate if within range
        if player.global_position.distance_to(obj.global_position) < MAX_PHYSICS_RANGE:
            _apply_magnetic_force(obj)
```

---

## Common Tasks & Patterns

### Creating a New Scene

1. **In Godot:** Scene > New Scene
2. **Choose root node type** (Node2D, CharacterBody2D, etc.)
3. **Add child nodes** as needed
4. **Attach script** if needed
5. **Save scene** to appropriate directory (res://scenes/...)

### Creating a New Script

1. **Create scene first** (if scene-specific)
2. **Attach script** to root node
3. **Use script template** (Godot provides automatic template)
4. **Follow file structure** guidelines above
5. **Save to appropriate directory** (res://scripts/...)

### Adding a New Ability

```gdscript
# 1. Define ability in UpgradeSystem.gd
const ABILITY_PULSE: String = "pulse"

# 2. Add to skill tree data
var skill_tree: Dictionary = {
    "pulse": {
        "name": "Magnetic Pulse",
        "description": "Release a pulse that repels all nearby objects",
        "unlock_cost": 5,
        "unlocked": false
    }
}

# 3. Implement ability logic in PlayerController.gd
func _use_pulse_ability() -> void:
    if not UpgradeSystem.is_ability_unlocked(ABILITY_PULSE):
        return

    # Get nearby objects
    var nearby: Array = _get_nearby_metallic_objects(PULSE_RADIUS)

    # Apply repel force to each
    for obj in nearby:
        PhysicsManager.apply_magnetic_force(
            self,
            obj,
            MagneticSystem.MagneticMode.REPEL,
            PULSE_STRENGTH
        )

    # Cooldown
    _start_ability_cooldown(ABILITY_PULSE, PULSE_COOLDOWN)

# 4. Bind to input in _input() or _unhandled_input()
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("ability_pulse"):
        _use_pulse_ability()
```

### Creating a New Enemy

1. **Create enemy scene** (res://scenes/enemies/NewEnemy.tscn)
2. **Extend BaseEnemy** (if base class exists, or CharacterBody2D)
3. **Implement AI logic** (state machine recommended)
4. **Add to enemy spawning system**
5. **Balance health, damage, behavior**

### Saving and Loading

```gdscript
# Save game state
func save_game() -> void:
    var save_data: Dictionary = {
        "player_position": player.global_position,
        "player_health": player.health,
        "unlocked_abilities": UpgradeSystem.get_unlocked_abilities(),
        "current_level": current_level_path,
        "playtime": total_playtime
    }

    var save_file = FileAccess.open("user://savegame.save", FileAccess.WRITE)
    save_file.store_string(JSON.stringify(save_data))
    save_file.close()

# Load game state
func load_game() -> void:
    if not FileAccess.file_exists("user://savegame.save"):
        return

    var save_file = FileAccess.open("user://savegame.save", FileAccess.READ)
    var save_data: Dictionary = JSON.parse_string(save_file.get_as_text())
    save_file.close()

    # Restore state
    player.global_position = save_data.player_position
    player.health = save_data.player_health
    UpgradeSystem.restore_abilities(save_data.unlocked_abilities)
    # ... etc
```

---

## What AI Assistants Should Know

### Context-Specific Guidelines

1. **Always Check Project Phase**
   - Read git log and file structure first
   - Determine if project is initialized or still in planning
   - Don't assume code exists - verify first

2. **Understand the Design Vision**
   - Read fuel-catalyst-gdd-prd.md before implementing features
   - Core mechanic is physics manipulation - everything should support this
   - Emergent gameplay is key - avoid rigid, single-solution design

3. **Performance is Critical**
   - 60 FPS is non-negotiable
   - Physics calculations are expensive - optimize early
   - Profile before and after implementing physics features

4. **Godot-Specific Knowledge**
   - Understand node system and scene tree
   - Know difference between Node2D, CharacterBody2D, RigidBody2D, Area2D
   - Understand signals and how they replace callbacks
   - Know Godot's coordinate system (Y-down)

5. **Physics Simulation**
   - Use Godot's built-in physics engine (don't reinvent)
   - Understand `apply_force()` vs `apply_central_force()` vs `apply_impulse()`
   - Know when to use `_physics_process()` vs `_process()`
   - Understand delta time and frame-rate independence

### When to Ask for Clarification

AI assistants should ask the user when:

- **Design ambiguity:** Multiple valid implementation approaches
- **Balance decisions:** Damage values, cooldowns, force strengths
- **Art style:** Visual effects, UI design preferences
- **Scope questions:** Should this be in MVP or later phase?
- **Breaking changes:** Refactoring would affect existing systems

### When to Make Autonomous Decisions

AI assistants can proceed without asking when:

- **Following established patterns:** Using existing code structure
- **Clear specifications:** Design doc explicitly describes behavior
- **Best practices:** Applying standard Godot patterns
- **Performance optimizations:** Standard optimization techniques
- **Bug fixes:** Obvious errors with clear solutions

---

## What AI Assistants Should NOT Do

### ❌ Avoid These Anti-Patterns

1. **Don't Ignore Performance**
   - Never implement expensive operations in `_process()` without profiling
   - Don't create algorithms with O(n²) complexity for physics calculations
   - Don't instantiate/free objects every frame (use object pooling)

2. **Don't Break Godot Conventions**
   - Don't use global variables instead of singletons
   - Don't bypass Godot's node system with custom managers
   - Don't ignore Godot's lifecycle methods (_ready, _process, etc.)

3. **Don't Overcomplicate**
   - Don't create abstract factories for simple object creation
   - Don't add third-party dependencies unless absolutely necessary
   - Don't implement custom physics when Godot's built-in works

4. **Don't Sacrifice Code Quality**
   - Don't omit type hints to save time
   - Don't skip comments on complex physics calculations
   - Don't leave debug prints or commented-out code
   - Don't ignore Godot warnings in the console

5. **Don't Hardcode Values**
   - Don't use magic numbers (e.g., `velocity * 5.2`)
   - Don't hardcode file paths (use constants or exports)
   - Don't hardcode UI text (prepare for localization)

6. **Don't Ignore the Design Document**
   - Don't add features not in the design doc without discussion
   - Don't change core mechanics without understanding the vision
   - Don't skip MVP features to work on polish

### ⚠️ Common Pitfalls

```gdscript
# BAD - No type hints, magic numbers, inefficient
func move(delta):
    velocity.x = input * 5.2
    for obj in get_tree().get_nodes_in_group("enemies"):
        if position.distance_to(obj.position) < 100:
            obj.health -= 10

# GOOD - Type hints, named constants, efficient
const MOVE_SPEED: float = 200.0
const ATTACK_RANGE: float = 100.0
const ATTACK_DAMAGE: int = 10

func move_player(delta: float) -> void:
    var input_direction: float = Input.get_axis("move_left", "move_right")
    velocity.x = input_direction * MOVE_SPEED

func attack_nearby_enemies() -> void:
    var nearby_enemies: Array[Node] = _get_enemies_in_range(ATTACK_RANGE)
    for enemy in nearby_enemies:
        enemy.take_damage(ATTACK_DAMAGE)
```

---

## Resources & References

### Official Documentation

- **Godot Engine Docs:** https://docs.godotengine.org/en/stable/
- **GDScript Reference:** https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/
- **2D Physics:** https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html
- **Best Practices:** https://docs.godotengine.org/en/stable/tutorials/best_practices/

### Community Resources

- **Godot Q&A:** https://ask.godotengine.org/
- **Godot Discord:** https://discord.gg/godot
- **Reddit:** r/godot
- **YouTube:** GDQuest, HeartBeast, Brackeys

### Project-Specific Documents

- **fuel-catalyst-gdd-prd.md** - Complete game design document
- **UPDATES.md** - Current project status and roadmap
- **README.md** - Project overview and setup instructions

### Similar Games for Reference

- **Celeste** - Tight platforming, movement tech
- **Hollow Knight** - Combat and exploration balance
- **Ori and the Blind Forest** - Physics-based movement
- **Portal** - Physics puzzle solving
- **Braid** - Time manipulation mechanics (similar emergent gameplay)

### Learning Paths for New AI Assistants

If an AI assistant is unfamiliar with Godot:

1. **Read:** Godot's "Step by Step" tutorial
2. **Understand:** Node system and scene tree
3. **Learn:** GDScript basics (similar to Python)
4. **Study:** 2D physics in Godot (RigidBody2D, forces)
5. **Review:** This project's design document

---

## Changelog

### Version 1.0 (2025-11-17)

- Initial creation of CLAUDE.md
- Documented current project state (pre-development)
- Established coding conventions and style guide
- Defined directory structure and architecture
- Created development workflow guidelines
- Added common patterns and anti-patterns

---

## Contributing to This Document

This document should be updated whenever:

- **Project structure changes** (new directories, reorganization)
- **Coding conventions evolve** (new patterns emerge)
- **New systems are added** (major features)
- **Development workflow changes** (new tools, processes)
- **Common issues arise** (add to anti-patterns section)

**When updating:**
1. Increment version number
2. Add entry to changelog
3. Update relevant sections
4. Commit with message: `docs(claude): update CLAUDE.md - [brief description]`

---

## Quick Reference

### Essential Commands

```bash
# Run project
godot --path /path/to/project

# Run specific scene
godot --path /path/to/project res://scenes/TestLevel.tscn

# Export project
godot --path /path/to/project --export "Linux/X11" game.x86_64
```

### Essential GDScript Patterns

```gdscript
# Get input
var input := Input.get_axis("move_left", "move_right")

# Move CharacterBody2D
velocity.x = input * SPEED
move_and_slide()

# Apply force to RigidBody2D
rigid_body.apply_central_force(Vector2(100, 0))

# Raycast
var space_state := get_world_2d().direct_space_state
var query := PhysicsRayQueryParameters2D.create(from, to)
var result := space_state.intersect_ray(query)

# Signal connection
signal_name.connect(_on_signal_callback)
```

### Performance Quick Checks

```gdscript
# FPS
Engine.get_frames_per_second()

# Frame time
var start := Time.get_ticks_usec()
# ... code to measure ...
var elapsed := Time.get_ticks_usec() - start
print("Time: %d microseconds" % elapsed)

# Node count
get_tree().get_node_count()
```

---

**End of CLAUDE.md**

*This document is maintained as a living guide for AI assistants working on Fuel Catalyst. Keep it updated, follow its conventions, and help make this project a success!*
