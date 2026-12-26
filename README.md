# The Intend System & Auto-Exist Framework

The **Intend System** is a motor-control and intent-driven task execution framework developed from independent empirical testing. Through a series of breakthroughs, it identified underlying closed-loop motor, visual-tracking, and automaticity capabilities—and established practical methods to switch them on and route them directly, removing the main bottleneck: conscious trajectory micromanagement. Instead of issuing continuous conscious steering commands (`Δx, Δy` or joint-by-joint corrections) or manually timing every click, the user specifies target states, or conditional/iterative rules as **intends**, allowing the subconscious closed-loop system to execute both the movement and the click patterns.

Note: The models, mechanisms, and estimates described in this document are practitioner hypotheses derived from independent experiments, not validated neuroscience claims. Formal measurement and testing are left to researchers.

## 1. Control Architecture & Diagrams

### Open-Loop vs. Discrete Closed-Loop vs. Continuous Closed-Loop

* **Open-Loop Directional Intent:** Specifying a rough direction (*"move toward that side"*) without locking onto a closed-loop target state; lacks continuous error-nulling feedback toward a defined endpoint and invites conscious over-steering.

* **Exist (Discrete Closed-Loop State):** Specifying a target state (*"go and exist at target N"*) establishes an error-driven feedback loop (`e(t) = x_target - x_current(t)`), the gap between where you are and where you want to be, that drives the effector (the hand) until the target condition is satisfied, absorbing any errors introduced during movement from tracking issues or conscious interference. You can test this by looking at a single character in this text and intending to `exist` at it (rather than simply moving toward it). As you move slowly in, the pointer stops at the character (the final destination of the exist intend) and does not go beyond it even if you try to push past it—because once x_current(t) meets x_target, the error drops to zero (e(t) = 0) and the target condition is satisfied.

* **Auto-Exist (Continuous Closed-Loop State):** `Auto-exist` is the exist intend running continuously without stopping. Once enabled using any of the methods, `auto-exist` mode maintains an active, responsive motor-readiness state across arbitrary subsequent target updates (`x_target(k)`). A key advantage of maintaining this continuous closed-loop state is that **the brain continuously knows both the current position of the pointer (through ongoing visual tracking in the field of vision) and the current state/position of the effector**. Because initial position and readiness are already resolved in real time rather than reconstructed from scratch on every move—and because the continuous closed-loop controller remains active rather than terminating after a single point—it can immediately initiate a task and chain multiple sequential movements or sub-tasks without re-initializing conscious intervention at every step.

Say you are clicking on two targets with a mouse pointer: you do not manage the hand movement like "move pointer along this curve and click at this coordinate," and you do not do it because your subconscious handles the trajectories and click timing. So why do you still miss a target sometimes? It is because of conscious interference. It's the conscious mind that makes changes to the path and timing when you are moving toward the target, resulting in a missed click. The `auto-exist` `intend-go` method fixes this by priming the hand and making the start of the movement subconscious, because saying `"Go"` satisfies the "if" condition of the formed intend to launch the first action—moving to the point. Once that condition is met, the remaining actions in the intend carry out automatically without conscious interference. Because you are trying to do nothing during the sequence, the entire chain—moving to the first target, clicking it, then moving to and clicking the second target—becomes automated without conscious interference, significantly improving both click accuracy and speed.

A second advantage of `auto-exist` is its support for complex intends: by chaining intends, the brain always tracks the handoff point from one intend to the next—because `auto-exist` keeps the hand in a continuous closed-loop control state across every step—allowing it to pick up seamlessly and execute the click on the second target just as cleanly and accurately as the first, with the feeling of zero pickup time after the previous intend.

```
[Discrete / Open-Loop Directional]
Intent ("go general direction") ──► Effector (Pointer / Limb) ──► Coarse Displacement (No target-state lock)

[Exist: Target-State Closed-Loop]
Target State (x_target) ──(+)──► [ Subconscious Motor Controller ] ──► Effector State x(t)
               ▲                  │                                        │
               └──────( - )───────┴──────── Sensory / Visual Feedback ◄────┘

[Auto-Exist: Continuous Closed-Loop & Task Chaining]
"Continuously exist wherever pointer/hand is"
   │  (Brain continuously tracks pointer in vision + current effector state)
   ▼
[ Primed Closed-Loop Readiness + Active Feedback Loop ]
   ├──► Sub-task 1: x_target(1) ──► Reach / Click
   ├──► Sub-task 2: x_target(2) ──► Conditional / Sequence Step
   └──► Sub-task k: x_target(k) ──► Multi-step execution without conscious re-entry
```

### Why Users Default To Open-Loop: The Gaze-Shift Problem

Users often default to open-loop movement rather than waiting to lock in an `Exist` target intent first because shifting gaze from a current position to a distant target takes time (roughly 200–300 ms), and holding the pointer still until visual target lock feels like wasted time—causing the hand to launch early while the exact target is still unresolved or being picked up mid-motion. Beyond the gaze-shift delay, another reason people default to open-loop is simply because they are unaware that a closed-loop method (the `Exist` intend) exists in the first place—assuming that firing in the general direction and then making final corrections at the end is the right approach. `Exist` and `auto-exist` solve the gaze-shift problem by combining predictive motor tracking with real-time closed-loop correction: even during an early launch toward a coarse spatial estimate (such as "an icon in the bottom-left corner"), they leverage the brain's internal spatial map and efference copy (its real-time prediction of the outgoing motor command and expected effector trajectory) to keep the movement in the right neighborhood and reduce initial error before full visual lock occurs. At the same time, they keep closed-loop readiness active so early launches are more forgiving than a cold start, and once the eyes acquire the exact target and the `Exist` intent locks in mid-movement, they pick up the real-time pointer and effector state on the fly to absorb the remaining residual error smoothly (because they use a closed-loop control system) without resetting or manually patching at the end.

### Force Balance & 3D-to-2D Pointer Mechanics

On a 2D pointing surface (mousepad/trackpad), the human arm/hand operates as a multi-joint 3D mechanical chain subject to gravity, normal reaction forces along the Z-axis, and tangential sliding friction in the XY plane:

```
          +Z (Normal / Lift)
           ▲
           │   F_normal (Forearm weight on desk + light grip/pad contact)
           │
  -X ◄─────┼─────► +X   XY Plane: Tangential forces f_PTFE + f_fingertip
           │            remain small relative to hand weight when grip is
           ▼            low-force and Z-axis reaction force is steady.
          -Z (Desk / Pad Surface)
```

In plain terms: when the desk supports the weight of your arm steadily (cancelling out gravity along the vertical axis), the cursor moves much more smoothly and predictably. In our calculations, horizontal friction from the hand and mouse skates accounts for only about 5 percent of the force involved in moving the weight of the hand and arm—meaning it is effectively negligible, keeping the signal-to-noise ratio high even as grip changes, and separately, the brain adapts to other forces or grip styles through instant closed-loop feedback.

### Conflicting Intends (Hand Moving On Its Own)

Conflicting intends happen when an active `auto-exist` motor loop fires a carryover movement on its own right after your conscious focus has switched to a different task. In flow-state, `auto-exist` is automatically turned on for whichever limbs are in operation to sustain that flow. For example, suppose you spend several minutes underlining the headings of paragraphs in a book—entering flow-state so `auto-exist` automatically engages on your active hand and primes it to treat any top-level heading as a target—and then decide to stop underlining and simply flip through the pages of the book. Because `auto-exist` is a continuous closed-loop control system that stays armed without needing conscious permission for every single motion, your hand may still automatically dart once toward the first word of a new heading and begin underlining it on its own, even while your conscious mind only intended to turn the page. This shows how a primed motor intent in flow-state can trigger a single autonomous target acquisition on its own until that previous intent is cleared or overridden.

### Why Auto-Exist Isn't the Default Mode: The Safety Clutch
 
Your default state isn't the weak version—it's the safety clutch. `Auto-exist` is the performance gear: the brain leaves it off by default to prevent accidental actions and save energy, and the Intend System simply gives you the switch to engage it deliberately when you actually need speed and precision.

## 2. Breakthroughs

While these principles may or may not have parallels in biological studies in some capacity, each was independently derived through direct experimentation and testing across pointer control, target games, desktop automation, and physical movement:

 1. **Random Target Selection:** Using multiple squares and the intend to hit random squares in the gameplay rules of the blue-squares game makes the subconscious do the action (go and continuously exist at the randomly selected square), which keeps the conscious mind uninvolved because the target was selected by the subconscious, the movement starts first, and the conscious mind comes to know later—and it works because humans know the meaning of "random."

 2. **Exist (Closed-Loop Control System):** A closed-loop control state—which we called `exist`—is activated when you intend to exist at a new target rather than generally moving in the direction of the target (open-loop control system). An `exist` intent solves the gaze-shift problem.

 3. **If-Condition Triggers:** An if-condition based intend avoids conscious mind interference due to the inability of the conscious mind to quickly engage when the if-condition is met and the intended action starts.

 4. **Dynamic Gameplay Logic:** Gameplay logic can be changed using intend. For example, you can intend to hit the top of the squares in the middle of the game.

 5. **Z-Axis Force Cancellation:** Constant Z-axis reaction-force cancellation—when Z-axis forces are kept constant, the 3-dimensional hand system can work accurately on the 2-dimensional mouse pad.

 6. **Auto-Exist (Continuous Closed-Loop Control System):** Letting your hand or any limb physically feel like it's trying to continuously exist wherever the pointer/hand/limb currently is enables a continuous closed-loop mode in which the effector stays in a ready-to-move state to any new intended point without conscious consent or involvement—which we called `auto-exist`. Once active, it also supports intend chaining for multi-step complex tasks.

 7. **The Stretching Method:** Using the stretching method to enable `auto-exist`.

 8. **15-Minute Flow-State Automaticity:** Flow-state automaticity activates in 15 minutes when the blue-squares game is played with a top level intend of gameplay rules with `auto-exist` turned on.

 9. **General Physical Application:** In physical activities, remove conscious interference by using `auto-exist` for 1 or more limbs and then use `intend-go` or simply intend to perform the required task without consciously moving the limb.

10. **Conflicting Intends:** Conflicting intends are the reason for the hand (which is in `auto-exist`) moving automatically without conscious mind consent.

## 3. Environment Setup & Biomechanical Baseline

### Disable OS Pointer Acceleration

Non-linear OS pointer acceleration distorts spatial-to-motor mapping and degrades closed-loop consistency. Disable it before running exercises:

* **Windows 11:** **Settings > Bluetooth & devices > Mouse** → turn off **Enhance pointer precision**.

* **Windows 10:** **Settings > Devices > Mouse > Additional mouse options > Pointer Options** → uncheck **Enhance pointer precision** and click **Apply**.

* **Apple Silicon / Modern macOS:** **System Settings > Mouse > Advanced** → turn off **Pointer acceleration**.

* **Intel macOS:** In **Terminal**, run `defaults write .GlobalPreferences com.apple.scaling -1`, then log out or restart (re-apply and log out/restart if tracking speed is changed later).

### Posture, Grip & Natural Hand Shape Rule

* Rest the forearm on the desk or table edge under its full natural weight—neither holding it up nor pressing it down—allowing it to lift naturally when shifting position.

* Keep wrist and fingertips lightly resting on the pad, using wrist angle for horizontal or hybrid sweeps.

* Let your hand fold naturally over the mouse with low force and high surface area, without worrying about grip style or finger placement. As described before, sliding friction barely registers against your hand's weight—so letting go of grip control eliminates muscle tension and keeps your speed intact.

## 4. Enabling Auto-Exist & Execution Modes

### Defining An Intend

An **intend** defines a target state, task sequence, or conditional/loop rule (`IF <condition> THEN <action>`, `LOOP UNTIL <state>`). Since the subconscious cannot process verbal language, each rule must be broken down by imagining the exact sequence of events—translating the goal into concrete sensory cues which the subconscious controller can then execute without conscious micro-management errors.

### Defining Auto-Exist

`Auto-exist` is the `exist` intend running continuously without stopping. When at rest, it continuously tries to exist wherever the pointer or limb currently is; when placed on a moving target, it tracks and moves along with that target; and the moment you intend to switch to a new target, it moves toward the new target and continuously exists on it.

### The Stretching Method To Switch On Auto-Exist

The stretching method consists of performing a stretching action, executing an `intend-go`, and immediately letting go of the stretch right after the `"Go"` cue.

1. Establish a boundary constraint (e.g., grey circle, taskbar edge, game area bottom border, or smartphone bottom bezel) with a rule such as *"pointer should not be allowed to cross the line/circle."*—the subconscious enforces the stop while your conscious mind pushes further to create the stretch.

2. From the stretched offset position, perform `intend-go` to *"go and continuously exist inside target number 1 when I say `Go`"*, and release from the stretched position right after saying `"Go"`, which enables `auto-exist` by the time it reaches target `1`.

3. To recognize the feel of the subconscious-initiated movement, execute the stretching action again and perform `intend-go` for targets `1` through `9` in one continuous sequence.

### An Alternate Method To Switch On Auto-Exist

Letting your limb physically feel like it is trying to continuously exist right at its current spot will activate `auto-exist`—allowing you to execute complex `intend-go` actions smoothly in the continuous closed-loop control mode.

### Execution Modes

To use execution modes, `auto-exist` needs to be active. All execution modes rely on **if-condition based triggers** (such as saying `"Go"`, releasing `Control key`, or meeting a visual/state cue). Because the conscious mind cannot engage quickly enough the moment the condition is met and movement begins, the trigger keeps conscious interference out of the start of the task—and keeps it uninvolved throughout execution when the user reinforces this by intending and acting by **"doing nothing."**

* **Intend-Go:** Define the target or multi-step intend and trigger `"Go"` (or mental gesture for release) for autonomous closed-loop execution across the entire path—automating the full trajectory from start to destination rather than just the initial direction or a portion of the movement. In this method, the user starts by practicing `intend-go` while explicitly saying or thinking `"Go"` to release the intend into execution, pays close attention to what happens right at that trigger point, and learns the underlying **mental gesture** of releasing/initiating the movement. With practice, the user automates and triggers that mental gesture without saying `"Go"`—leaving a clean `intend-go` where simply applying the intend and firing that release gesture drives the action.

* **Control-Key-Release:** With `auto-exist` active, hold the `Control key` on the keyboard while forming a multi-step intend (e.g., moving to a point, creating folders, deleting text files, emptying trash) paired with the explicit `IF-condition` trigger ("when I release the `Control key`, execute the sequence"). Once you release the `Control key`, simply do nothing consciously so the chained sequence runs automatically without conscious interference.

* **Subconscious Click Automation (Single, Conditional & Iterative Clicks):** Clicking does not require conscious finger-by-finger timing; once an intend specifies a click rule—whether a single target click, a conditional trigger (`IF <target/hitbox boundary crossed> THEN <click>` or `IF <target/hitbox reached> THEN <click>`), or an iterative loop (`LOOP <click> UNTIL <target cleared>`)—the subconscious motor controller fires clicks automatically at reflex speed upon target acquisition without conscious intervention.

* **Follow-Eyes:** Lock gaze onto a target and intend for the pointer to track gaze location.

* **Auto-Exist Manual Mode & Hybrid Test:** With `auto-exist` active, manual movement itself achieves significantly higher precision than standard conscious manual control because the effector is already operating in a continuous closed-loop state without conscious over-steering or trajectory micromanagement. Blend this heightened manual cursor control with mid-stroke `intend-go` triggers—such as *"click on all the characters of that word when I say `Go`"* or, in fast-paced games, pairing manual path/corner steering with a rapid target intend-go like *"click the head hitbox of the first player repeatedly until the player is down, then switch to the second player and repeat"*.

## 5. Flow-State Activation

* **Skill–Challenge Balance via Random Target Selection & Auto-Exist:** Displaying multiple targets on screen simultaneously allows the subconscious to handle random target selection on its own rather than waiting on deliberate conscious choice. Combining this subconscious target selection with `auto-exist` encourages the subconscious to group rapid target sequences through **motor-chunking** while naturally regulating task demand around the user's real-time capability by adjusting click rate. Because target selection, motor-chunking, and movement initiation occur subconsciously—and click rate is governed dynamically by the subconscious rather than forced by a rigid external timer or conscious pacing—execution tempo stays matched to current skill and challenge without either boredom or conscious overload.

* **Confined Arena, `30 px` Targets & 15-Minute Automaticity:** Playing inside a compact, confined game area with `30 px` square targets compresses travel distances while keeping target acquisition demanding enough to support very high peak movement and click speeds. Sustaining this loop under a top-level gameplay intend with `auto-exist` active for roughly 15 minutes drives repeated high-speed closed-loop cycles that trigger **automaticity flow state**.

* **High-Rate Multi-Angle Spatial Data & Conscious Bottleneck Bypass:** Clearing targets within a cluster forces rapid, sharp directional shifts—such as jumping from a 60° vector to a 120° vector in milliseconds—generating a dense stream of spatial and directional data at very short intervals. Because the conscious mind operates serially and cannot calculate abrupt angle changes or plan new vectors at high click rates, this rapid data stream overwhelms and sidelines conscious deliberation, leaving the parallel visual-motor system and `auto-exist` continuous closed-loop controller to sustain uninterrupted flow state.

* **Speedometer Gameplay as Final Activation:** If flow state has not yet been activated during standard non-speed-controlled playtime, the final **speedometer gameplay** mode serves as a targeted final activation stage to push the loop across the threshold into flow state.

* **Why No Score or Metrics Are Shown:** We do not display a score, click rate, or any other numbers during gameplay because visible metrics invite conscious involvement, which can prevent flow state from activating.

## 6. Gaming, Task Automation & Session Continuity

* **Rule Control via Intends Under Subconscious Takeover:** Gameplay rules must be governed and modified using intends rather than manual hand steering because once the subconscious takes over the game loop, you cannot steer or dictate those rules manually with your hand. For example, you can intend/imagine click positions as an `intend-go` sequence—such as "make a single click on the enemy's head hitbox first, then shift to the body hitbox (you imagine the position) and keep clicking until the enemy player is down"—demonstrating that intends not only govern click positions, but also support conditional logic (if conditions), loops and even break conditions to exit loops. In fast reflex benchmarks like the red dot aim test in the app, a high-level intent such as "play the game using intend-go" is often enough to hand the entire loop over to subconscious execution.

* **Blue-Squares Game & Flow State:** Enable `auto-exist` at the bottom border of the compact arena, trigger `intend-go` with a cluster gameplay rule, and withdraw conscious micromanagement. If conscious interference creeps in, relax the hand and execute a sudden cutoff of conscious cooperation—the loop continues without conscious intervention.

* **Pacing / Hesitation Fix:** If the pointer pauses briefly on targets before clicking, intend to slow movement speed for a few seconds, then intend to speed up again.

* **Desktop, DAW, Smartphone & Physical Limb Tasks:** Use `intend-go` and multi-step task chaining across desktop navigation, browser/file workflows, and DAW timeline/region selection. On smartphones, use the stretching method at the bottom bezel ("finger should not cross the bezel") to enable `auto-exist` and then perform the tasks using `intend-go`. In the real world, one or more limbs can be placed into `auto-exist` mode (the stretching method—such as stretching at any imaginary line and performing one `intend-go` or by letting your limb physically feel like it is trying to continuously exist right at its current spot)—so `intend-go` executes physical actions like picking up a mug or taking a shot/kick without conscious movement. Rehearse unfamiliar complex tasks consciously once if needed, then execute via `intend-go`.

* **Drawing & Mental Imagery via intend-go:** When drawing with `intend-go`, the target picture forms automatically inside the brain using imagination. With `auto-exist` active, the subconscious continuous closed-loop controller translates that internal picture directly into continuous hand movement—naturally strengthening visual-motor coupling and improving drawing skill.

* **Session Re-Entry:** On subsequent sessions or when returning to your desk, verify `auto-exist` by performing an `intend-go` action or re-enable it via the stretching method (or by letting your hand physically feel like it is trying to continuously exist at its current spot) whenever needed; over repeated sessions, `auto-exist` transitions more readily into the default execution mode.

### FAQ & More Info
Read the FAQ on the website:
[Intend System](https://www.intendsystem.com)
