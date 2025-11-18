# Fuel Catalyst: Prioritized GDD Todo List

**Version:** 1.0
**Created:** 2025-11-18
**Frameworks Applied:** Pareto Principle (80/20 Rule) + Eisenhower Matrix

---

## Executive Summary

This document applies the **Pareto Principle** (focusing on the 20% of work that delivers 80% of value) and the **Eisenhower Matrix** (organizing by urgency and importance) to create a strategic development roadmap for Fuel Catalyst.

### Key Insights

**🎯 Core 20% (High-Impact Tasks):**
1. Player controller with physics-responsive movement
2. Gravity and magnetism manipulation systems
3. Single test level proving core mechanics
4. Visual feedback for force states

**💡 Value Proposition:**
These 4 elements alone will demonstrate the game's unique selling point and validate whether the core concept is fun.

---

## Eisenhower Matrix Classification

### Quadrant 1: URGENT & IMPORTANT (Do First - Week 1-2)
**Critical path items that unlock all other work**

#### P0: Foundation (Cannot proceed without these)
- [ ] **Initialize Godot 4.2+ project with directory structure** (Day 1)
  - *Why Critical:* Nothing can be built without this
  - *Time Estimate:* 30 minutes
  - *Dependencies:* None
  - *Deliverable:* Working Godot project with res:// structure

- [ ] **Implement basic player controller** (Days 2-3)
  - *Why Critical:* Player is the interface to all systems
  - *Time Estimate:* 8-12 hours
  - *Dependencies:* Project initialization
  - *Deliverable:* Responsive WASD movement, jump, physics integration
  - *Success Criteria:* Smooth 60 FPS movement, tight controls

#### P0: Core Differentiator (The "hook")
- [ ] **Create gravity manipulation system** (Days 4-5)
  - *Why Critical:* 50% of the game's unique value proposition
  - *Time Estimate:* 10-14 hours
  - *Components:*
    - Personal gravity multiplier (0.25x to 4x)
    - Input handling for gravity shift
    - Physics integration with CharacterBody2D
  - *Deliverable:* Player can increase/decrease personal gravity with visible effect

- [ ] **Create magnetic push/pull system** (Days 6-7)
  - *Why Critical:* Other 50% of unique value proposition
  - *Time Estimate:* 10-14 hours
  - *Components:*
    - Metallic object detection (Area2D)
    - Attract/repel force calculation (inverse square law)
    - RigidBody2D force application
  - *Deliverable:* Player can attract/repel metallic objects

---

### Quadrant 2: IMPORTANT but NOT URGENT (Schedule - Week 2-4)
**High-value work that builds on foundation**

#### P1: Proof of Concept
- [ ] **Implement basic visual indicators for forces** (Week 2)
  - *Why Important:* Players need to understand what's happening
  - *Time Estimate:* 6-8 hours
  - *Components:*
    - Force field particle effects
    - UI charge indicator
    - Gravity state visualizer
  - *Deliverable:* Clear visual feedback for all force states

- [ ] **Create tutorial test level** (Week 2-3)
  - *Why Important:* Validates that mechanics are teachable and fun
  - *Time Estimate:* 8-12 hours
  - *Design Requirements:*
    - Introduce gravity manipulation in isolation
    - Introduce magnetism in isolation
    - Combine both forces for a simple puzzle
  - *Deliverable:* 5-10 minute playable level

- [ ] **Build core UI/UX** (Week 3)
  - *Why Important:* Necessary for player comprehension and testing
  - *Time Estimate:* 6-8 hours
  - *Components:*
    - Health bar
    - Energy/charge bar
    - Force state indicator
    - Pause menu
    - Basic settings (volume, controls)
  - *Deliverable:* Minimal but functional UI

#### P1: Validation
- [ ] **Create one basic enemy type** (Week 3)
  - *Why Important:* Tests combat-physics integration
  - *Time Estimate:* 6-8 hours
  - *Components:*
    - Simple patrol AI (state machine)
    - Affected by player physics (can be pushed/pulled)
    - Basic projectile attack
    - Magnetic/gravity vulnerability
  - *Deliverable:* One enemy that demonstrates physics-based combat

- [ ] **Implement simple charge system** (Week 3)
  - *Why Important:* Adds depth to magnetism mechanics
  - *Time Estimate:* 4-6 hours
  - *Components:*
    - Positive/negative/neutral charge states
    - Charge switching input
    - Visual differentiation
  - *Deliverable:* Player can switch charges, affecting interactions

---

### Quadrant 3: URGENT but LESS IMPORTANT (Minimize/Later - Week 4-5)
**Nice-to-haves for MVP demo, but not critical to core validation**

#### P2: Polish (Can be added quickly before demo)
- [ ] **Add sound effects for core interactions** (Week 5)
  - *Why Lower Priority:* Game is playable without sound
  - *Time Estimate:* 4-6 hours
  - *Components:*
    - Jump/land sounds
    - Force activation sounds
    - Impact sounds
  - *Deliverable:* Basic audio feedback

- [ ] **Implement basic settings** (Week 5)
  - *Why Lower Priority:* Can use defaults during testing
  - *Time Estimate:* 2-3 hours
  - *Components:*
    - Volume controls
    - Key rebinding (if time permits)
  - *Deliverable:* Settings menu

#### P2: Extended Validation
- [ ] **Build challenge level 1: Navigation focus** (Week 4)
  - *Why Lower Priority:* Tutorial level already proves concept
  - *Time Estimate:* 6-8 hours
  - *Deliverable:* Level combining forces for traversal

- [ ] **Build challenge level 2: Combat + puzzle** (Week 4)
  - *Why Lower Priority:* Nice to have, but one level proves concept
  - *Time Estimate:* 8-10 hours
  - *Deliverable:* Level with enemy + physics puzzle

---

### Quadrant 4: NOT URGENT & NOT IMPORTANT (Defer/Cut from MVP)
**Explicitly excluded from MVP - Post-MVP only**

#### ❌ Deferred to Phase 2+
- ❌ Variable jump based on gravity state (complexity > value for MVP)
- ❌ Wall sliding when magnetized (advanced mechanic)
- ❌ Dash ability with physics interaction (nice-to-have)
- ❌ Multiple character classes
- ❌ Skill tree progression
- ❌ Procedural generation
- ❌ Advanced visual effects (shaders, particles)
- ❌ Asynchronous multiplayer features
- ❌ Achievement system
- ❌ Leaderboards

---

## Pareto Analysis: The Critical 20%

### The 80/20 Breakdown

**20% of Work (Core Systems) = 80% of Value**

| Task | Time Investment | Value Delivered | ROI |
|------|----------------|-----------------|-----|
| Player controller | 12 hours (4%) | Core gameplay interface | 20x |
| Gravity system | 12 hours (4%) | 40% of unique value | 10x |
| Magnetic system | 12 hours (4%) | 40% of unique value | 10x |
| Visual feedback | 8 hours (3%) | Player comprehension | 8x |
| Tutorial level | 10 hours (3%) | Proof of fun | 7x |
| **TOTAL** | **54 hours (18%)** | **~75% of core value** | **10x avg** |

**80% of Work (Polish & Content) = 20% of Value**

| Category | Time Investment | Value Delivered | ROI |
|----------|----------------|-----------------|-----|
| Additional levels | 30 hours | Variety, not validation | 1.5x |
| Enemy AI | 8 hours | Combat depth | 2x |
| UI/UX polish | 10 hours | User experience | 2x |
| Sound effects | 6 hours | Immersion | 1.5x |
| Settings/menus | 4 hours | Convenience | 1x |
| Advanced mechanics | 20 hours | Complexity | 1x |
| **TOTAL** | **78 hours (82%)** | **~25% additional value** | **1.4x avg** |

### Strategic Implication

**Focus ruthlessly on the first 54 hours of work.** If after implementing the critical 20%, the game isn't fun, no amount of polish will save it. Conversely, if the core is fun, everything else is enhancement.

---

## Week-by-Week Roadmap

### Week 1: Foundation + Core Hook
**Goal:** Playable character with both physics systems functional

- **Monday:** Project setup, basic player movement
- **Tuesday:** Player controller refinement, jump physics
- **Wednesday:** Gravity manipulation system implementation
- **Thursday:** Gravity system testing and tuning
- **Friday:** Magnetic system implementation (attract/repel)
- **Weekend:** Magnetic system testing, create metallic test objects

**Milestone:** Player can walk, jump, modify personal gravity, and push/pull objects

---

### Week 2: Feedback + Validation
**Goal:** Clear visual communication and first playable level

- **Monday:** Visual force indicators (particles, UI elements)
- **Tuesday:** Tutorial level design and blockout
- **Wednesday:** Tutorial level implementation (gravity section)
- **Thursday:** Tutorial level implementation (magnetism section)
- **Friday:** Tutorial level implementation (combined puzzle)
- **Weekend:** Playtest with 3-5 people, gather feedback

**Milestone:** 5-10 minute playable experience that teaches and demonstrates core mechanics

---

### Week 3: Systems + Enemies
**Goal:** Combat integration and core UI

- **Monday:** Core UI implementation (health, energy, indicators)
- **Tuesday:** UI refinement and pause menu
- **Wednesday:** Charge system implementation
- **Thursday:** Basic enemy AI (patrol, attack)
- **Friday:** Enemy physics integration (affected by forces)
- **Weekend:** Combat testing and balancing

**Milestone:** Functional combat using physics as primary tool

---

### Week 4: Content + Polish
**Goal:** Additional challenge levels and refinement

- **Monday-Tuesday:** Challenge level 1 (navigation)
- **Wednesday-Thursday:** Challenge level 2 (combat + puzzle)
- **Friday:** Integration testing
- **Weekend:** Performance optimization (60 FPS target)

**Milestone:** 3 complete test levels demonstrating variety

---

### Week 5-6: Polish + Iteration
**Goal:** MVP-ready demo

- **Week 5:** Sound effects, settings, bug fixes
- **Week 6:** Playtesting, iteration, trailer preparation

**Milestone:** Polished 10-15 minute demo ready for showcase

---

## Decision Framework

### When to Proceed vs. Pivot

**After Week 2 (50 hours invested), ask:**

✅ **Proceed if:**
- Playtesters say "I want to play more"
- Physics manipulation feels satisfying
- At least 2 creative solutions emerge organically
- 60 FPS performance is achievable
- Feedback is "this is fun but rough" not "this is boring"

❌ **Pivot if:**
- Playtesters are confused or frustrated
- Physics feels clunky or unresponsive
- Gameplay is repetitive or shallow
- Performance is consistently < 45 FPS
- Feedback is "I don't get it" or "this isn't fun"

---

## Risk Mitigation Priorities

### High-Priority Risks (Address in Weeks 1-2)

1. **Physics performance** → Profile early, use object pooling
2. **Controls not feeling good** → Iterate daily, get constant feedback
3. **Mechanics not intuitive** → Strong visual feedback, clear tutorials

### Medium-Priority Risks (Address in Weeks 3-4)

1. **Balancing issues** → Data-driven design, easy parameter tweaking
2. **Scope creep** → Strict adherence to this priority list
3. **Technical limitations** → Early prototyping of risky features

---

## Success Metrics (End of MVP)

### Must-Have (Non-Negotiable)
- [ ] 60 FPS on GTX 1060 equivalent
- [ ] 10+ minute engaging gameplay
- [ ] 3 distinct physics-based puzzles
- [ ] Positive playtester feedback (≥7/10 average)

### Should-Have (Strong Indicators)
- [ ] Playtesters discover unintended solutions
- [ ] At least one "wow" moment per level
- [ ] Players request more content
- [ ] Performance stable on integrated graphics (30+ FPS)

### Nice-to-Have (Bonus Validation)
- [ ] Speedrun potential identified
- [ ] Players share clips organically
- [ ] Positive feedback on feel/juice
- [ ] Clear viral potential identified

---

## Daily Standup Template

Use this to stay focused:

**What did I complete yesterday?**
- [ ] Task from priority list

**What am I working on today?**
- [ ] Next task from priority list

**Am I blocked?**
- [ ] No blockers
- [ ] Blocker: [describe] → Mitigation: [plan]

**Am I on the critical path?**
- [ ] Yes - working on P0/P1 tasks
- [ ] No - why am I working on this?

---

## Anti-Patterns to Avoid

### ❌ Common Traps

1. **Perfecting the player controller before testing physics**
   - *Why bad:* Physics might change movement requirements
   - *Solution:* Get to "good enough" quickly, iterate based on physics

2. **Building multiple levels before validating one**
   - *Why bad:* If the first level isn't fun, others won't be either
   - *Solution:* Make one level excellent before creating more

3. **Adding advanced features before core is solid**
   - *Why bad:* Complexity compounds bugs and obscures core issues
   - *Solution:* Strictly follow priority order

4. **Polishing visuals before gameplay works**
   - *Why bad:* Pretty but boring > ugly but fun
   - *Solution:* Use placeholder art until mechanics are validated

5. **Skipping playtesting until "it's ready"**
   - *Why bad:* Biases compound, assumptions go unchecked
   - *Solution:* Test early and often, even with rough prototypes

---

## Appendix: Task Dependencies

### Dependency Chain Visualization

```
Project Setup (Day 1)
    ↓
Player Controller (Days 2-3)
    ↓
    ├─→ Gravity System (Days 4-5)
    │       ↓
    │   Visual Feedback (Week 2)
    │       ↓
    │   Tutorial Level (Week 2-3)
    │
    └─→ Magnetic System (Days 6-7)
            ↓
        Charge System (Week 3)
            ↓
        Enemy AI (Week 3)
            ↓
        Combat Level (Week 4)

UI/UX (Week 3) ────→ All Levels
Sound (Week 5) ────→ Polish Pass
Settings (Week 5) ──→ Final Demo
```

### Parallel Work Opportunities

**Can work simultaneously:**
- Visual feedback + Tutorial level design (paper)
- Enemy AI + Challenge level design
- UI implementation + Sound effect sourcing

**Must be sequential:**
- Project → Controller → Physics → Levels
- Gravity system → Visual indicators
- Core mechanics → Enemy vulnerabilities

---

## Conclusion

**The Path to MVP Success:**

1. **Weeks 1-2:** Build the core 20% (player + physics + one level)
2. **Validate:** If it's fun, proceed. If not, iterate or pivot.
3. **Weeks 3-4:** Add supporting systems (enemies, UI, variety)
4. **Weeks 5-6:** Polish and playtest intensively
5. **Ship:** A focused, tight 10-15 minute demo that proves the concept

**Remember:** This is a physics manipulation game. If manipulating physics isn't satisfying by Week 2, no amount of additional content will fix it. Focus ruthlessly on making the core loop feel good, then build outward.

**Next Action:** Initialize the Godot project and get a basic player controller running. Everything else follows from there.

---

*Document maintained alongside fuel-catalyst-gdd-prd.md. Update as priorities shift based on playtesting and discovery.*
