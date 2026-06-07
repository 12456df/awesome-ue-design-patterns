---
name: ue-design-patterns
description: Maps Unreal Engine game development modules to suitable design patterns. Use when deciding which design pattern to apply for a game system, asking about game architecture, refactoring game code, or discussing how to implement a gameplay feature with proper patterns. Includes UE-native alternatives, networking caveats, anti-patterns, and Lyra/CitySample references.
---

# UE Production Design Patterns

When recommending a pattern, always apply three filters first:
1. **Does UE ship this natively?** (Delegates, Subsystems, StateTree, GAS)
2. **Does this need to work in multiplayer?** (Authority, Replication)
3. **Blueprint or C++ layer?** (Designer iteration vs engine core)

---

## Decision Tree: Which Pattern for Which System?

```
User asks: "I'm building a [system], what pattern?"

┌─ Global singleton service? → Subsystem (UGameInstanceSubsystem / UWorldSubsystem)
│   ❌ NOT static Singleton unless outside UE reflection entirely
│
├─ Creating objects dynamically? → Factory via SpawnActor + DataAsset
│   ├─ Simple param-based spawn → Switch/map in C++ factory method
│   ├─ Spawn with complex init → Builder (chain SetX().SetY().Build())
│   └─ Massive cloned spawns → Object Pool (pre-allocate, recycle)
│
├─ Modular behavior on a base character?
│   ├─ Runtime-swappable AI → Strategy (StateTree or Behavior Tree for AI)
│   ├─ Player movement modes → State (CharacterMovementComponent modes)
│   ├─ Animation-driven states → AnimStateMachine
│   └─ Data-driven states (designer-owned) → StateTree (UE5+)
│
├─ One-to-many notification? → Observer via Multicast Delegate
│   ✅ DECLARE_MULTICAST_DELEGATE in C++, bind in BP or C++
│   ❌ DO NOT hand-roll observer list with raw pointers
│
├─ Stacking modifiers (buffs/debuffs)? → GAS GameplayEffect
│   ✅ Modifier on AttributeSet handles stacking, duration, networking
│   ❌ Manual Decorator nesting is almost never worth it in UE
│
├─ Queue of actions (combo, replay, undo)? → Command
│   ✅ Serialize input commands, replay them
│   ✅ Use UE's Enhanced Input for the input side
│
├─ Wrapping legacy/3rd-party API? → Adapter
│   ✅ Thin wrapper translating old API to your IInteractable interface
│
├─ Heavy asset that loads slow? → Proxy (TSoftObjectPtr + StreamableManager)
│   ✅ Show placeholder, async-load real asset
│
├─ Editor batch tool? → Command + Facade
│   ✅ Command for undo/redo; Facade simplifies AssetRegistry/FileManager calls
│
└─ Complex subsystem with many internal classes? → Facade
    ✅ Single entry point (SaveManager::Save(slot)), hide internal complexity
```

---

## Per-Pattern Production Notes

### Singleton → Use Subsystems

```cpp
// ✅ PRODUCTION: UGameInstanceSubsystem
UCLASS()
class UMyAudioManager : public UGameInstanceSubsystem
{
    GENERATED_BODY()
public:
    void PlayBGM(USoundBase* BGM);
    // Lifecycle: Initialize() / Deinitialize(), auto-managed by engine
};

// ❌ AVOID raw C++ singleton for UObject-derived classes
// GC won't track it, engine features (reflection, BP exposure) lost
```

**Networking:** Subsystems exist on both server and client. Use `GetWorld()->GetNetMode()` to branch logic.

### Observer → Multicast Delegates

```cpp
// In header:
DECLARE_MULTICAST_DELEGATE_TwoParams(FOnAttributeChanged, float /*OldValue*/, float /*NewValue*/);
FOnAttributeChanged OnHealthChanged; // Broadcast on change

// In AttributeSet (server-authoritative):
void UMyAttributeSet::OnRep_Health(const FGameplayAttributeData& OldHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UMyAttributeSet, Health, OldHealth);
    OnHealthChanged.Broadcast(OldHealth.GetCurrentValue(), Health.GetCurrentValue());
}

// In UI Widget (binds on client):
AttributeSet->OnHealthChanged.AddUObject(this, &UHealthBar::OnHealthUpdated);
```

**Blueprint exposure:** Use `DECLARE_DYNAMIC_MULTICAST_DELEGATE` to let designers bind in BP.
**Networking caution:** Never `Broadcast()` on client-only code for replicated state. Only broadcast from `OnRep` or server RPC completion.

### State → Pick the right tool

| Approach | When | File Type | Designer-Friendly? |
|---|---|---|---|
| `CharacterMovementComponent` modes | Walking/Falling/Swimming/Flying | C++ | ❌ (code-only) |
| Animation Blueprint State Machine | Locomotion/Idle/Jump/Attack blending | Animation BP | ✅ (animators own it) |
| StateTree (UE5) | Data-driven game states, designer iteration | `.uasset` | ✅✅ (visual editor) |
| Behavior Tree | AI decision (patrol→chase→attack) | `.uasset` | ✅ |
| Manual C++ State class | Custom logic not fitting above (e.g. wall-running physics) | C++ | ❌ |

**Decision rule:** If a designer needs to tweak transitions, use StateTree or Behavior Tree. If it's engine-level movement physics, use C++.

### Factory → SpawnActor + DataAsset

```cpp
// DataAsset holds spawn config
UCLASS()
class UMonsterSpawnData : public UPrimaryDataAsset
{
public:
    UPROPERTY(EditDefaultsOnly) TSubclassOf<ACharacter> MonsterClass;
    UPROPERTY(EditDefaultsOnly) int BaseHP;
    UPROPERTY(EditDefaultsOnly) TArray<TSubclassOf<UGameplayAbility>> Abilities;
};

// Factory method in spawner
AMonster* USpawnUtils::SpawnMonster(const UMonsterSpawnData* Data, const FVector& Loc)
{
    AMonster* M = GetWorld()->SpawnActorDeferred<AMonster>(Data->MonsterClass, FTransform(Loc));
    M->SetHP(Data->BaseHP);
    for (auto& Ability : Data->Abilities) M->GiveAbility(Ability);
    M->FinishSpawning(FTransform(Loc));
    return M;
}
```

**Why DataAsset + Factory over raw SpawnActor:** Designers can tweak spawn config without touching C++. Scales to 100+ monster types.

### Command → Input Buffer + Replay

```cpp
// Abstract command
class UInputCommand : public UObject {
public:
    virtual void Execute(ACharacter* Player) = 0;
};

// Attack command
class UAttackCommand : public UInputCommand {
    void Execute(ACharacter* Player) override {
        Cast<ACombatCharacter>(Player)->LightAttack();
    }
};

// Buffer: TQueue<UInputCommand*> → consume N per frame
// Replay: serialize command history, replay by re-executing
```

**Production UE caveat:** For combat, consider GAS's `UGameplayAbility` activation queue instead of raw Command pattern. Use raw Command for systems GAS doesn't cover (UI navigation undo, editor tools).

### Object Pool → Bullet/VFX Reuse

```cpp
// Core idea: pre-spawn, activate/deactivate instead of spawn/destroy
class UBulletPool {
    TArray<ABullet*> Pool;
    int ActiveCount = 0;
public:
    ABullet* Acquire(const FVector& Loc, const FRotator& Rot) {
        if (ActiveCount < Pool.Num()) {
            Pool[ActiveCount]->Activate(Loc, Rot);
            return Pool[ActiveCount++];
        }
        return SpawnNewAndAddToPool(Loc, Rot); // Expand pool
    }
    void Release(ABullet* Bullet) { /* deactivate, move to inactive end */ }
};
```

**UE alternatives:** Niagara uses internal pooling. For Actors, community patterns vary; there's no first-party ActorPool in UE5 yet (experimental only).

---

## Anti-Patterns: What NOT to Do

| Anti-Pattern | Why It's Bad | Instead |
|---|---|---|
| Raw `static` singleton for UObjects | GC can't track; no reflection; can't expose to BP | **Subsystem** |
| `Tick()`-heavy observer list | Runs on game thread every frame; doesn't scale | **Event-driven delegate** (fire only on change) |
| Nested Decorator for buffs in UE | GAS already handles stacking + networking; manual version doubles the work | **GAS GameplayEffect Modifiers** |
| Storing raw `AActor*` without `UPROPERTY()` | GC can garbage-collect the target; dangling pointer | `UPROPERTY() TObjectPtr<AActor>` |
| All logic in `ACharacter::Tick()` | 200-line Tick = unmaintainable; hurts frame budget | Decompose into Components with independent Tick |
| Strategy pattern via `if-else` chain | Hard to extend; designer can't configure | **DataAsset row per strategy**, select by tag |
| State pattern ignoring Authority | Client-predicted state without server validation causes desync | State transitions **only on server**, replicate result |

---

## Blueprint vs C++: Where Does the Pattern Live?

```
Layer                    Patterns that live here
─────────────────────────────────────────────────
C++ Engine Core          Subsystems, Command (editor tools), Proxy (async load)
C++ Gameplay Base Class  Factory (spawn logic), State (physics), Template Method (GameMode)
Blueprint Subclass       Strategy (AI behaviors), Observer bindings, Builder config
DataAsset / DataTable    Factory config, Strategy options, Prototype templates
StateTree / BehaviorTree State transitions, AI flow, designer-owned behavior
```

**Rule of thumb:** Base class and hot paths in C++; configuration and designer-owned logic in the layer above.

---

## Real UE Project References

| Pattern | Where to See It in Production |
|---|---|
| Subsystem | `UGameInstanceSubsystem` in Lyra, CitySample |
| Observer (Delegates) | `ULyraHealthSet::OnHealthChanged`, any AttributeSet OnRep |
| State | `UCharacterMovementComponent` movement modes in Engine source |
| StateTree | CitySample NPC behaviors (`.uasset` StateTrees) |
| Factory + DataAsset | `ULyraExperienceDefinition`, `ULyraPawnData` in Lyra |
| Proxy (async load) | `TSoftObjectPtr` + `FStreamableManager` throughout Lyra |
| GAS (covers Decorator/Command/Strategy) | Lyra's entire combat system; Fortnite's ability system |

**Where to look in UE source:**
- `Engine/Plugins/Runtime/GameplayAbilities/`
- `Samples/Games/Lyra/`
- `Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp`
