# Zoombie (Blueprint Multiplayer)

Quick run
- Open `Zoombie.uproject` in UE 5.6
- Toolbar Play dropdown → Number of Players = 2, Net Mode = Play As Listen Server → Play

Project structure
- Third Person template (Blueprint)
- OnlineSubsystem IP driver enabled in `Config/DefaultEngine.ini`

Phase 1 — Core BP setup
1) Create `BP_CoopGameMode` (child of GameModeBase)
   - Default Pawn Class: `BP_ThirdPersonCharacter`
   - Player Controller Class: `BP_CoopPlayerController` (create in step 2)
2) Create `BP_CoopPlayerController` (child of PlayerController)
   - Class Defaults: Replicates = true
   - Optionally add input mapping later (not required for PIE test)
3) Set defaults: Project Settings → Maps & Modes
   - GameMode = `BP_CoopGameMode`
   - Editor/Default Maps: keep `ThirdPerson/Lvl_ThirdPerson`

Phase 2 — Zombie base (AI Perception + Behavior Tree)
Assets to create
- `BB_Zombie` (Blackboard)
  - Keys:
    - `TargetActor` (Object → Actor)
    - `HasLOS` (Bool)
    - `IsEating` (Bool)
    - `IsStunned` (Bool)
    - `MoveState` (Enum/Name; values: Walk, Run, Crawl)
- `BT_Zombie` (Behavior Tree)
  - Root Selector:
    - Branch 1 (IsStunned): Play Montage or Wait; return to Selector
    - Branch 2 (Has Target):
      - Service: Set `HasLOS` via line trace to `TargetActor`
      - If `HasLOS`: MoveTo `TargetActor` (Acceptable Radius 120) → Melee (Task)
      - Else: Simple MoveTo last known (optional)
    - Branch 3 (Idle/Patrol): Random Wait (2–5s) → (optional) Simple Move to Random Reachable
- `BP_ZombieAIController` (child of AIController)
  - Components: `AIPerception`
    - Senses: Sight (Sight Radius 2500, Lose 3000, FOV 90), Hearing (3000)
    - OnTargetPerceptionUpdated: if Sensed Actor is Player → set `TargetActor` on blackboard
  - Run Behavior Tree `BT_Zombie` on Possess
- `BP_ZombieCharacter` (child of Character)
  - Class Defaults: Replicates = true, Replicate Movement = true
  - Components: SkeletalMesh, `PawnSensing` (optional), `AIPerceptionStimuliSource`
    - Register For Senses: Sight, Hearing
  - Variables (RepNotify as needed): `Health` (float), `MaxHealth` (float=100), `IsStunned` (bool), `IsEating` (bool), `MoveState` (Name)
  - Anim: Add slots/Notify for Melee/Eat/Stunned; head look-at (optional)
  - OnAnyDamage: Decrease `Health`; if <= 0 and Destroy enabled → Destroy Actor

Replication tips
- On `BP_ZombieCharacter`: mark variables that affect behavior as Replicated (use RepNotify to update anim state)
- AIController runs on server; set Blackboard there. Clients receive movement/anim via replication

Phase 3 — Screamer special
- Create `BP_ScreamerZombie` (child of `BP_ZombieCharacter`)
  - Add `DoScream` event (Server, Reliable) → Multicast play scream SFX → notify nearby zombies (e.g., `GameplayTagEvent` or `GetAllActorsOfClass` within radius) to set their `TargetActor`

Phase 4 — Spawner
- Create `BP_ZombieSpawner` (Actor)
  - Variables:
    - `MovementState` (Enum/Name: Walk/Run/Crawl/Random)
    - `DestroyOnDeath` (Bool/Random)
    - `Screamer` (Bool/Random)
    - `EatingMode` (Bool/Random)
    - `Patrol` (Bool/Random)
    - `ZombieClasses` (Array<Class BP_ZombieCharacter>)
    - `SpawnCount` (int), `SpawnInterval` (float)
  - Server-only timer: spawn `SpawnCount` at `SpawnInterval`; choose class and randomize options; set variables on spawned zombie; call `AIController` possess

Playtest checklist
- Ensure a `NavMeshBoundsVolume` covers the area (Press P to visualize)
- PIE with 2 players; move near a zombie → it should aggro and chase; Screamer should alert others

Packaging targets
- Windows/Mac/Linux supported; for online services, integrate EOS later; for LAN play, current IP driver is sufficient in Editor
