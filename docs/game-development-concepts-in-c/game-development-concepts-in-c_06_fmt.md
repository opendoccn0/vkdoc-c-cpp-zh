# 交互机制

在游戏开发中，交互机制是连接玩家与游戏世界的桥梁。它们定义了玩家如何与环境、角色和对象互动，从而创造动态且沉浸式的体验。从开门这样的简单动作，到 NPC 交互和物品管理等复杂系统，交互机制对于构建引人入胜的游戏至关重要。

交互机制的核心是允许玩家执行影响游戏世界的动作。这可以包括拾取物品、激活陷阱、发起对话以及解决谜题。这些交互的简单或复杂程度会显著影响玩家的沉浸感和乐趣。

高级交互机制涉及更复杂的系统和响应。例如，管理玩家物品的物品栏系统、具有分支故事情节的对话系统，或追踪玩家进度和目标的任務系统。这些高级机制为游戏玩法增添了深度和丰富性，为玩家提供了更具吸引力的体验。

在本章中，我们将深入探讨各种交互机制，提供详细的解释和实用的代码示例。在本章结束时，您将对如何在游戏中实现交互元素有全面的理解，从而增强玩家的参与度和沉浸感。

## 开门

开门是许多游戏中的基本机制，它允许玩家进入新区域，并有助于营造探索和推进感。门可以服务于多种目的，从简单的屏障到复杂的谜题，并且可以由不同的触发器控制，例如玩家接近、开关或关键物品。

想象一个游戏，其中解锁一扇门需要解决一个谜题或找到一把隐藏的钥匙。在克服挑战后打开那扇门的满足感，增强了玩家的成就感和沉浸感。

### 基本用法

在最简单的形式中，开门涉及检测玩家何时靠近门，然后触发动画将其打开。这可以通过使用碰撞检测和触发器来实现。

### 高级技术

高级的门机制可以包含各种开启条件，例如需要特定物品、解决谜题或满足特定标准。此外，门可以具有锁定、解锁或卡住等状态，从而增加复杂性和交互层次。

考虑一个场景，其中一扇门只能通过按特定顺序激活一系列开关来打开。这为游戏增加了谜题解决和策略的元素，使玩家更深入地参与其中。

### 实际应用

在游戏设计中集成门机制有多种用途，可以增强游戏玩法、谜题和叙事推进：
- **进度控制**：使用门来控制玩家的进度，并引导他们穿越游戏世界。
- **谜题元素**：将门作为谜题的一部分，要求玩家思考和解决挑战。
- **叙事工具**：使用锁住或隐藏的门来激发好奇心，并推动故事发展。

### 算法概述

实现门机制的算法涉及几个关键步骤，以确保交互顺畅和功能正常：
1.  **初始化**：设置门和玩家检测组件。
2.  **检测**：检查玩家是否在门的激活区域内。
3.  **条件检查**：验证开门条件是否满足（例如，玩家拥有钥匙）。
4.  **激活**：触发门的开启动画。
5.  **状态管理**：可选地，管理门的状态（例如，锁定、解锁）。

### 审查代码

在本节中，我们将建立虚幻引擎中实现门和玩家检测机制所需的组件。这一设置对于创建能有效响应玩家操作的交互式环境至关重要。

清单 3-1 建立了这些组件及其交互关系，创建了一个用于管理虚幻引擎中门机制的稳健系统，允许玩家与游戏世界进行动态互动。

- **门类**：定义游戏中代表门的 `Actor`
- **触发器盒**：用于检测玩家存在的盒体组件
- `bIsLocked`：用于检查门是否锁定的布尔变量
- `OnOverlapBegin` 函数：当 `Actor` 开始与触发器盒重叠时调用的回调函数

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
class UBoxComponet;
class UPrimitiveComponent;
#include "Door.generated.h"
UCLASS()
class MYGAME_API ADoor : public AActor
{
GENERATED_BODY()
public:
ADoor();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UBoxComponent* TriggerBox;
UPROPERTY(EditAnywhere)
bool bIsLocked;
UFUNCTION()
void OnBeginOverlap (UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);
};
清单 3-1
Door.h
```

清单 3-2 实现了 `ADoor` 类，建立了各种组件和功能来管理游戏中门的行为。该类旨在检测玩家交互，并判断门应该打开还是保持锁定。

- `CreateDefaultSubobject`：为触发器盒创建一个 `UBoxComponent` 实例
- `SetCollisionEnabled`：启用触发器盒的碰撞检测
- `SetCollisionResponseToAllChannels`：将碰撞响应设置为与所有通道重叠，确保触发器盒能检测到重叠
- `OnComponentBeginOverlap`：当 `Actor` 与触发器盒重叠时触发的事件，用于调用 `OnOverlapBegin` 函数
- `OnOverlapBegin` 函数：检查门是否锁定，如果未锁定则执行开门逻辑

```
#include "Door.h"
#include "Components/BoxComponent.h"
ADoor::ADoor()
{
PrimaryActorTick.bCanEverTick = true;
TriggerBox = CreateDefaultSubobject(TEXT("TriggerBox"));
RootComponent = TriggerBox;
TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Overlap);
TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &ADoor::OnOverlapBegin);
bIsLocked = false; // 默认为未锁定
}
void ADoor::BeginPlay()
{
Super::BeginPlay();
}
void ADoor::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ADoor:: OnBeginOverlap (UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
if (!bIsLocked)
{
// 在此处实现开门逻辑
}
}
清单 3-2
Door.cpp
```

### 高级技巧

为了增加门的交互性，我们可以添加条件和状态管理。

清单 3-3 实现了 `AAdvancedDoor` 类，它通过集成与钥匙需求相关的高级机制，在标准门功能的基础上进行了扩展。这增强了玩家的交互可能性，为游戏体验增添了深度。

- **AdvancedDoor 类**：扩展了基本门的功能
- `RequiredKey`：指定打开门所需的钥匙物品

### 高级门机制

清单 3-3 `AdvancedDoor.h`

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
class UBoxComponent;
#include "AdvancedDoor.generated.h"
UCLASS()
class MYGAME_API AAdvancedDoor : public AActor
{
    GENERATED_BODY()
public:
    AAdvancedDoor();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
private:
    UPROPERTY(VisibleAnywhere)
    UBoxComponent* TriggerBox;
    UPROPERTY(EditAnywhere)
    bool bIsLocked;
    UPROPERTY(EditAnywhere)
    FString RequiredKey;
    UFUNCTION()
    void OnBeginOverlap (UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
};
```

清单 3-4 在`AdvancedDoor.cpp`文件中实现了`AAdvancedDoor`类，通过集成钥匙需求和碰撞检测来增强门的机制。

*   `RequiredKey`：指定打开门所需的钥匙物品。
*   `OnComponentBeginOverlap`：检查门是否锁定以及玩家是否拥有所需钥匙，然后执行开门逻辑。
*   `HasKey`函数：用于检查玩家是否拥有所需钥匙的占位函数。此函数应根据游戏的库存系统来实现。

```
#include "AdvancedDoor.h"
#include "Components/BoxComponent.h"
AAdvancedDoor::AAdvancedDoor()
{
    PrimaryActorTick.bCanEverTick = true;
    TriggerBox = CreateDefaultSubobject(TEXT("TriggerBox"));
    RootComponent = TriggerBox;
    TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
    TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Overlap);
    TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &AAdvancedDoor::OnOverlapBegin);
    bIsLocked = true; // 默认为锁定
}
void AAdvancedDoor::BeginPlay()
{
    Super::BeginPlay();
}
void AAdvancedDoor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}
void AAdvancedDoor::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
    if (!bIsLocked || HasKey(OtherActor))
    {
        // 在此处实现开门逻辑
    }
}
bool AAdvancedDoor::HasKey(AActor* OtherActor)
{
    // 检查玩家是否拥有所需钥匙
    // 这是一个占位函数，应根据游戏的库存系统来实现
    return true;
}
```

在本节中，我们探讨了游戏开发中开门机制的基础知识和高级技巧。从检测玩家存在到实现复杂的开门条件，这些机制为你的游戏增添了深度和交互性。

在下一个子主题中，我们将深入探讨激活陷阱的复杂性，学习如何为你的游戏环境增添危险和策略元素。

## 激活陷阱

激活陷阱是许多游戏中的关键机制，为游戏玩法增添了危险和策略元素。陷阱可以作为挑战玩家的障碍物，需要玩家小心导航并快速反应来避开它们。陷阱可以由各种条件触发，例如玩家接近、基于时间的事件或与其他对象的交互。

想象一个游戏，玩家必须穿越一个充满陷阱的地牢，当玩家踩到压力板时陷阱就会激活。这些陷阱增加了难度和刺激感，要求玩家快速思考和反应。

### 基本用法

在最简单的形式中，激活陷阱涉及检测玩家或其他游戏对象何时触发陷阱。这可以通过使用碰撞检测和触发器来实现。一旦被触发，陷阱就会执行其指定的动作，例如造成伤害、限制移动或产生其他效果。

### 高级技巧

高级陷阱机制可以包含多种触发条件和复杂行为。陷阱可以作为复杂谜题的一部分，需要满足多个条件才能激活，或者在一段时间后重置。此外，陷阱还可以与其他游戏机制（如敌人、物品或环境元素）进行交互。

设想一个场景：陷阱是谜题的一部分，玩家需要按特定顺序将其关闭才能继续前进。这增加了游戏的深度和复杂性，促使玩家进行深思熟虑的游戏体验。

### 实际应用

陷阱是玩家必须绕行或解除的强大障碍。通过在不同位置策略性地布置陷阱，开发者可以在游戏中营造紧张感和刺激感。例如：

*   **制造障碍**：利用陷阱制造具有挑战性的障碍，玩家必须设法绕过或解除。
*   **谜题整合**：将陷阱融入谜题中，要求玩家解决挑战以避开或解除陷阱。
*   **环境交互**：利用陷阱与其他游戏元素互动，创造动态且引人入胜的环境。

### 算法概述

要实现陷阱机制，可以采用以下算法：

1.  **初始化**：设置陷阱及其触发组件。
2.  **检测**：持续检查触发条件（例如，玩家接近）。
3.  **激活**：当条件满足时，触发陷阱的动作。
4.  **重置/解除**：可选地，在一段时间或满足特定条件后重置或解除陷阱。

### 代码审查

我们首先定义陷阱及其触发机制的组件。

清单 3-5 实现了`Trap`类，定义了一个代表游戏中陷阱的 Actor。它包含几个关键组件和函数。

*   `BeginPlay`函数：在游戏开始或生成时调用，用于初始化。
*   `Tick`函数：每帧调用，更新 Actor 的状态。
*   `TriggerBox`：用于检测玩家或物体存在的盒体组件。
*   `OnOverlapBegin`函数：当有 Actor 开始与触发盒体重叠时调用的回调函数。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
class UBoxComponent;
#include "Trap.generated.h"
UCLASS()
class MYGAME_API ATrap : public AActor
{
    GENERATED_BODY()
public:
    ATrap();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
private:
    UPROPERTY(VisibleAnywhere)
    UBoxComponent* TriggerBox;
    UFUNCTION()
    void OnOverlapBegin(class UPrimitiveComponent* OverlappedComponent, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
};
```

清单 3-6 实现了`Trap`类，通过提供检测玩家交互的基本功能，作为游戏中陷阱机制的基础构建块。

*   `CreateDefaultSubobject`：为触发盒体创建一个`UBoxComponent`实例。
*   `SetCollisionEnabled`：为触发盒体启用碰撞检测。
*   `SetCollisionResponseToAllChannels`：将碰撞响应设置为与所有通道重叠，确保触发盒体能检测到重叠。

**OnComponentBeginOverlap**：当有 Actor 与触发盒体重叠时触发的事件，用于调用`OnOverlapBegin`函数

*   **OnOverlapBegin 函数**：检查有效的重叠 Actor，并实现激活陷阱的逻辑

```
#include "Trap.h"
#include "Components/BoxComponent.h"
ATrap::ATrap()
{
PrimaryActorTick.bCanEverTick = true;
TriggerBox = CreateDefaultSubobject(TEXT("TriggerBox"));
RootComponent = TriggerBox;
TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Overlap);
TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &ATrap::OnOverlapBegin);
}
void ATrap::BeginPlay()
{
Super::BeginPlay();
}
void ATrap::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ATrap::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
if (OtherActor && (OtherActor != this) && OtherComp)
{
// 在此处实现陷阱激活逻辑
}
}
清单 3-6
Trap.cpp
```

### 高级技巧

对于更复杂的交互式陷阱，我们可以添加复杂的触发条件和行为。

清单 3-7 实现了`AdvancedTrap`类，通过提供额外的陷阱激活和重置功能，增强了基础陷阱功能。

*   **`AdvancedTrap` 类**：扩展了基础陷阱功能，支持更复杂的行为和交互。

*   **`bIsArmed`**：一个布尔变量，指示陷阱当前是否已进入待发状态并准备激活。

*   **`ActivateTrap` 函数**：此函数包含陷阱激活时执行的逻辑，例如触发伤害、特效或动画。

*   **`ResetTrap` 函数**：此函数处理陷阱被触发后重置所需的逻辑，使其能够重新进入待发状态并再次使用。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
class UBoxComponent;
#include "AdvancedTrap.generated.h"
UCLASS()
class MYGAME_API AAdvancedTrap : public AActor
{
GENERATED_BODY()
public:
AAdvancedTrap();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UBoxComponent* TriggerBox;
UPROPERTY(EditAnywhere)
bool bIsArmed;
UFUNCTION()
void OnOverlapBegin(class UPrimitiveComponent* OverlappedComponent, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
void ActivateTrap();
void ResetTrap();
};
Listing 3-7
AdvancedTrap.h
```

清单 3-8 实现了`AdvancedTrap`类，在基础陷阱功能之上引入了更复杂的激活和重置机制。

*   **`bIsArmed`**：用于检查陷阱是否处于待发状态的布尔变量

*   **`OnComponentBeginOverlap`**：检查陷阱是否处于待发状态以及是否存在有效的重叠 Actor，然后调用`ActivateTrap`

*   **`ActivateTrap` 函数**：处理陷阱激活的逻辑，并在激活后解除陷阱的待发状态

*   **`ResetTrap` 函数**：处理重置陷阱并使其重新进入待发状态的逻辑

```
#include "AdvancedTrap.h"
#include "Components/BoxComponent.h"
AAdvancedTrap::AAdvancedTrap()
{
PrimaryActorTick.bCanEverTick = true;
TriggerBox = CreateDefaultSubobject(TEXT("TriggerBox"));
RootComponent = TriggerBox;
TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Overlap);
TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &AAdvancedTrap::OnOverlapBegin);
bIsArmed = true; // 默认处于待发状态
}
void AAdvancedTrap::BeginPlay()
{
Super::BeginPlay();
}
void AAdvancedTrap::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AAdvancedTrap::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
if (bIsArmed && OtherActor && (OtherActor != this) && OtherComp)
{
ActivateTrap();
}
}
void AAdvancedTrap::ActivateTrap()
{
// 在此处实现陷阱激活逻辑
// 例如，对玩家造成伤害或生成视觉效果
bIsArmed = false; // 激活后解除陷阱的待发状态
}
void AAdvancedTrap::ResetTrap()
{
// 在此处实现陷阱重置逻辑
// 例如，在一段时间后重置陷阱
bIsArmed = true; // 重新使陷阱进入待发状态
}
Listing 3-8
AdvancedTrap.cpp
```

在本节中，我们探讨了游戏开发中激活陷阱的基础知识和高级技巧。从检测触发器到实现复杂的激活条件，这些机制为你的游戏增添了挑战性和趣味性。

在下一个子主题中，我们将深入探讨启动过场动画的复杂性，学习如何添加叙事和电影元素来增强你的游戏。

## 启动过场动画

过场动画是游戏中预先编排的事件，利用非交互式序列来推进故事情节、提供背景信息或增强戏剧效果。这些序列通常运用电影化技巧，如摄像机运动、动画和对话，为玩家创造类似电影的体验。

想象一下，在一个游戏中，玩家完成一个具有挑战性的关卡后，会获得一段过场动画作为奖励，其中揭示了关键的情节点和角色发展。这些时刻可以显著增强游戏的叙事性，让玩家对故事有更深入的理解。

### 基本用法

启动过场动画通常涉及触发一系列预定义事件。这可以通过多种方式实现，例如到达游戏中的某个特定点、与特定对象交互或完成特定目标。过场动画的关键组成部分包括摄像机控制、动画、对话和转场。

### 高级技巧

高级过场动画可以包含分支叙事、玩家选择以及根据玩家行为变化的动态内容。这为故事讲述增加了一层互动性和个性化，使每次游戏体验都独一无二。

设想一个游戏，其中的过场动画会根据玩家在整个游戏中的决策而改变。这不仅提供了重玩价值，也让玩家感觉与故事的联系更加紧密。

### 实际应用

# 游戏开发中的过场动画技术文档

过场动画在游戏设计中可以服务于多种目的，增强整体体验和叙事深度。以下是一些关键应用：

*   **叙事推进**：使用过场动画来推进故事情节，并为玩家的行动提供背景信息。

*   **角色发展**：通过电影化序列揭示角色的背景故事、动机和关系。

*   **情感投入**：创造令人难忘且具有情感冲击力的时刻，引起玩家的共鸣。

## 算法概述

过场动画的实现可以分解为几个关键步骤：

1.  **初始化**：设置过场动画组件并定义事件序列。

2.  **触发检测**：检测过场动画应开始的条件。

3.  **过场动画执行**：播放过场动画，控制摄像机、动画和对话。

4.  **结束**：过场动画结束后，过渡回游戏玩法。

## 审查代码

设置过场动画及其触发机制涉及几个关键步骤。此过程确保过场动画无缝融入游戏玩法，从而增强叙事体验。

清单 3-9 实现了这种结构化方法，提供了对过场动画功能的清晰理解，并为后续开发和增强奠定了基础。通过维护组织良好的代码，你可以根据需要轻松修改或扩展过场动画元素。

*   **`ACutscene` 类**：此类定义了一个代表游戏中过场动画的 `Actor`。它处理过场动画期间展开的事件序列，包括摄像机移动和角色对话。

*   **`StartCutscene()` 函数**：此函数负责启动过场动画序列。它协调使过场动画生动所需的各种组件。

*   **`CameraActor`**：此属性引用将在过场动画期间用于摄像机控制的 `Actor`。它支持动态摄像机移动，以增强故事讲述体验。

*   **`ActorsInCutscene`**：此数组包含对过场动画中涉及的所有 `Actor` 的引用。这些可以是过场动画期间将进行交互的角色或对象。

*   **`Dialogues`**：此数组保存表示过场动画期间将显示的对话的字符串。它提供了一种结构化的方式来呈现多行对话。

*   **`PlayDialogue()` 函数**：此私有函数负责根据提供的索引播放特定对话。它确保在适当的时间显示正确的对话行。

*   **`EndCutscene()` 函数**：此函数结束过场动画，并将游戏转换回正常游戏玩法。它重置过场动画期间所做的任何更改（例如摄像机设置），并恢复玩家控制。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "Cutscene.generated.h"
UCLASS()
class MYGAME_API ACutscene : public AActor
{
    GENERATED_BODY()
public:
    ACutscene();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
    void StartCutscene();
private:
    UPROPERTY(EditAnywhere)
    AActor* CameraActor;
    UPROPERTY(EditAnywhere)
    TArray<AActor*> ActorsInCutscene;
    UPROPERTY(EditAnywhere)
    TArray<FString> Dialogues;
    void PlayDialogue(int32 Index);
    void EndCutscene();
};
```
`Cutscene.h`

清单 3-10 实现了这种结构化流程，确保了无缝的故事讲述体验，将玩家更深地吸引到游戏叙事中。

*   **`StartCutscene()` 函数**：将摄像机视图设置为 `CameraActor`，并通过播放对话来启动过场动画序列。

*   **`PlayDialogue()` 函数**：根据给定的索引播放对话。

*   **`EndCutscene()` 函数**：结束过场动画并转换回游戏玩法。

```cpp
#include "Cutscene.h"
#include "GameFramework/Actor.h"
ACutscene::ACutscene()
{
    PrimaryActorTick.bCanEverTick = true;
}
void ACutscene::BeginPlay()
{
    Super::BeginPlay();
}
void ACutscene::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}
void ACutscene::StartCutscene()
{
    if (CameraActor)
    {
        // 将摄像机视图设置为 CameraActor
        // 在此处实现摄像机控制逻辑
    }
    for (int32 i = 0; i < Dialogues.Num(); i++)
    {
        PlayDialogue(i);
    }
    EndCutscene();
}
void ACutscene::PlayDialogue(int32 Index)
{
    if (Index < Dialogues.Num())
    {
        // 在此处实现对话播放逻辑
        // 例如，在屏幕上显示对话
    }
}
void ACutscene::EndCutscene()
{
    // 在此处实现过场动画结束逻辑
    // 例如，将摄像机切换回玩家
}
```
`Cutscene.cpp`

## 高级技巧

对于更具交互性的过场动画，我们可以添加分支叙事和玩家选择。

`AInteractiveCutscene` 类在传统过场动画的基础上，通过整合允许玩家做出影响叙事的交互元素来构建：

*   **`AInteractiveCutscene` 类**：扩展了基本的过场动画功能。

*   **`DialogueChoices`**：对话选择及其对应结果的映射。

*   **`HandlePlayerChoice()` 函数**：处理过场动画期间玩家的选择。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "InteractiveCutscene.generated.h"
UCLASS()
class MYGAME_API AInteractiveCutscene : public AActor
{
    GENERATED_BODY()
public:
    AInteractiveCutscene();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
    void StartCutscene();
private:
    UPROPERTY(EditAnywhere)
    AActor* CameraActor;
    UPROPERTY(EditAnywhere)
    TArray<AActor*> ActorsInCutscene;
    UPROPERTY(EditAnywhere)
    TArray<FString> Dialogues;
    UPROPERTY(EditAnywhere)
    TMap<FString, FString> DialogueChoices;
    void PlayDialogue(int32 Index);
    void EndCutscene();
    void HandlePlayerChoice(FString Choice);
};
```
`InteractiveCutscene.h`

清单 3-12 实现了一个交互式故事讲述框架，鼓励玩家做出决定，塑造他们的游戏体验。

*   **`DialogueChoices`**：存储对话选择及其结果的映射。

*   **`HandlePlayerChoice()` 函数**：处理玩家的选择并相应地改变过场动画的结果。

# 交互式过场动画与对话系统

## 代码清单 3-12

```cpp
#include "InteractiveCutscene.h"
#include "GameFramework/Actor.h"

AInteractiveCutscene::AInteractiveCutscene()
{
    PrimaryActorTick.bCanEverTick = true;
}

void AInteractiveCutscene::BeginPlay()
{
    Super::BeginPlay();
}

void AInteractiveCutscene::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void AInteractiveCutscene::StartCutscene()
{
    if (CameraActor)
    {
        // 将摄像机视图设置为 CameraActor
        // 在此处实现摄像机控制逻辑
    }

    for (int32 i = 0; i < Dialogues.Num(); i++)
    {
        PlayDialogue(i);
    }

    EndCutscene();
}

void AInteractiveCutscene::PlayDialogue(int32 Index)
{
    if (Index < Dialogues.Num())
    {
        // 在此处实现对话播放逻辑
        // 例如，在屏幕上显示对话
        // 检查玩家选择
        if (DialogueChoices.Contains(Dialogues[Index]))
        {
            FString PlayerChoice = DialogueChoices[Dialogues[Index]];
            HandlePlayerChoice(PlayerChoice);
        }
    }
}

void AInteractiveCutscene::HandlePlayerChoice(FString Choice)
{
    // 实现处理玩家选择的逻辑
    // 例如，根据选择改变过场动画的结果
}

void AInteractiveCutscene::EndCutscene()
{
    // 在此处实现过场动画结束逻辑
    // 例如，将摄像机切换回玩家
}
```

`InteractiveCutscene.cpp`

在本节中，我们探讨了游戏开发中启动过场动画的基础知识和高级技巧。从简单的序列到交互式叙事，过场动画增强了游戏的故事讲述和电影化体验。

在下一个子主题中，我们将深入探讨对话系统的复杂性，学习如何创建角色之间引人入胜的对话。

## 对话系统

对话系统是许多游戏的关键组成部分，为角色之间以及角色与玩家之间的互动提供了手段。这些系统可以从简单的线性对话到基于玩家选择而变化的复杂分支对话。

考虑一个角色扮演游戏（`RPG`），其中玩家在对话中的选择会影响故事情节和角色关系。一个健壮的对话系统可以实现沉浸式的故事讲述和玩家参与。

### 基本用法

一个基本的对话系统通常涉及向玩家显示一系列预定义的文本行。这可以使用简单的文本框或更复杂的 `UI` 元素来实现。玩家可以通过按下按钮或做出选择来推进对话。

### 高级技巧

高级对话系统可以包含分支路径，玩家的选择会影响对话的方向和结果。这为游戏增加了深度和可重玩性，因为玩家可以探索不同的对话选项和故事情节。

想象一下，在某个游戏中，玩家的对话选择决定了某个角色的命运，或解锁了不同的任务。这为玩家创造了一种动态且引人入胜的体验。

### 实际应用

对话系统的实际应用意义重大：

*   **叙事**：传达游戏剧情，并为玩家的行动提供背景。
*   **角色塑造**：通过对话丰满角色的个性、背景故事和人际关系。
*   **玩家选择**：允许玩家通过对话选择来影响故事和游戏世界。

通过这些不同的方面，对话系统将叙事、角色塑造和玩家自主性交织在一起，从而增强了游戏体验，最终带来更丰富的游戏感受。

### 算法概述

实现对话系统的算法涉及几个关键阶段，这些阶段确保了游戏内对话的流畅和互动。以下是主要组成部分的分解：

1.  **初始化**：设置对话系统组件并加载对话数据。
2.  **触发检测**：检测玩家何时发起对话。
3.  **对话执行**：显示对话文本并处理玩家输入。
4.  **分支路径**：实现基于玩家选择的分支对话逻辑。
5.  **结束**：结束对话并切换回游戏玩法。

通过遵循这些步骤，对话系统可以有效地促进引人入胜的互动，从而增强游戏中的叙事和玩家自主性。

### 代码审查

在本节中，我们将重点定义对话系统的基本组件，并建立游戏中触发对话的条件。此设置对于实现角色与玩家之间的动态交互至关重要。

代码清单 3-13 建立了一个基础结构，用于实现一个能增强玩家互动和游戏叙事深度的对话系统。

*   **`DialogueSystem` 类**：定义一个代表游戏中对话系统的 `Actor`
*   **`StartDialogue` 函数**：启动对话序列的函数
*   **`Dialogues`**：交互过程中要显示的对话数组
*   **`DialogueChoices`**：对话选项及其对应结果的映射
*   **`CurrentDialogueIndex`**：用于跟踪当前对话行的索引
*   **`DisplayDialogue` 函数**：根据索引显示特定对话
*   **`HandlePlayerChoice` 函数**：处理对话中玩家的选择
*   **`EndDialogue` 函数**：结束对话并切换回游戏玩法

## 代码清单 3-13

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "DialogueSystem.generated.h"

UCLASS()
class MYGAME_API ADialogueSystem : public AActor
{
    GENERATED_BODY()
    
public:    
    ADialogueSystem();

protected:
    virtual void BeginPlay() override;

public:    
    virtual void Tick(float DeltaTime) override;

    void StartDialogue();

private:
    UPROPERTY(EditAnywhere)
    TArray<FString> Dialogues;

    UPROPERTY(EditAnywhere)
    TMap<FString, FString> DialogueChoices;

    int32 CurrentDialogueIndex;

    void DisplayDialogue(int32 Index);
    void HandlePlayerChoice(FString Choice);
    void EndDialogue();
};
```

`DialogueSystem.h`

代码清单 3-14 概述了游戏内对话系统的实现，为叙事交互提供了结构。

*   **`StartDialogue` 函数**：通过显示第一行对话来启动对话序列
*   **`DisplayDialogue` 函数**：根据给定的索引显示对话，并检查玩家选择
*   **`HandlePlayerChoice` 函数**：处理玩家的选择并相应地改变对话流程
*   **`EndDialogue` 函数**：结束对话并切换回游戏玩法

# 对话系统与NPC交互

## 对话系统代码实现

```
#include "DialogueSystem.h"
#include "GameFramework/Actor.h"
ADialogueSystem::ADialogueSystem()
{
PrimaryActorTick.bCanEverTick = true;
CurrentDialogueIndex = 0;
}
void ADialogueSystem::BeginPlay()
{
Super::BeginPlay();
}
void ADialogueSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ADialogueSystem::StartDialogue()
{
if (Dialogues.Num() > 0)
{
DisplayDialogue(CurrentDialogueIndex);
}
}
void ADialogueSystem::DisplayDialogue(int32 Index)
{
if (Index < Dialogues.Num())
{
// Implement dialogue display logic here
// For example, show the dialogue text on screen
// Check for player choices
if (DialogueChoices.Contains(Dialogues[Index]))
{
FString PlayerChoice = DialogueChoices[Dialogues[Index]];
HandlePlayerChoice(PlayerChoice);
}
}
}
void ADialogueSystem::HandlePlayerChoice(FString Choice)
{
// Implement logic for handling player choices
// For example, change the dialogue flow based on the choice
}
void ADialogueSystem::EndDialogue()
{
// Implement dialogue conclusion logic here
// For example, resume gameplay
}
```

**代码清单 3-14: `DialogueSystem.cpp`**

### 高级技巧

为了实现更具互动性的对话，我们可以添加分支路径和根据玩家选择而变化的动态内容。

清单 3-15 定义了一个分支对话系统，允许在游戏过程中实现更动态的交互。

- `BranchingDialogueSystem` 类：扩展了基础对话功能。
- `BranchingChoices`：存储分支选项及其对应对话行的映射。
- `HandleBranchingChoice` 函数：处理玩家的分支选择，并相应地改变对话流程。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "BranchingDialogueSystem.generated.h"
UCLASS()
class MYGAME_API ABranchingDialogueSystem : public AActor
{
GENERATED_BODY()
public:
ABranchingDialogueSystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void StartDialogue();
private:
UPROPERTY(EditAnywhere)
TArray Dialogues;
UPROPERTY(EditAnywhere)
TMap> BranchingChoices;
int32 CurrentDialogueIndex;
void DisplayDialogue(int32 Index);
void HandleBranchingChoice(FString Choice);
void EndDialogue();
};
```

**Listing 3-15: `BranchingDialogueSystem.h`**

清单 3-16 实现了一个分支对话系统，提供了更具互动性的叙事体验，并通过有意义的选择和结果丰富了游戏玩法。

- `BranchingChoices`：存储分支选项及其对应对话行的映射。
- `HandleBranchingChoice` 函数：处理玩家的分支选择，并相应地改变对话流程。

```
#include "BranchingDialogueSystem.h"
#include "GameFramework/Actor.h"
ABranchingDialogueSystem::ABranchingDialogueSystem()
{
PrimaryActorTick.bCanEverTick = true;
CurrentDialogueIndex = 0;
}
void ABranchingDialogueSystem::BeginPlay()
{
Super::BeginPlay();
}
void ABranchingDialogueSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ABranchingDialogueSystem::StartDialogue()
{
if (Dialogues.Num() > 0)
{
DisplayDialogue(CurrentDialogueIndex);
}
}
void ABranchingDialogueSystem::DisplayDialogue(int32 Index)
{
if (Index < Dialogues.Num())
{
// Check for branching choices for the current dialogue
if (BranchingChoices.Contains(Dialogues[Index]))
{
const TArray<FString>& Choices = BranchingChoices[Dialogues[Index]];
for (const FString& Choice : Choices)
{
HandleBranchingChoice(Choice);
}
}
}
}
void ABranchingDialogueSystem::HandleBranchingChoice(FString Choice)
{
// Implement logic for handling branching choices
// For example, change the dialogue flow based on the choice
}
void ABranchingDialogueSystem::EndDialogue()
{
// Implement dialogue conclusion logic here
// For example, resume gameplay
}
```

**Listing 3-16: `BranchingDialogueSystem.cpp`**

在本节中，我们探讨了游戏开发中对话系统的基础知识和高级技巧。从简单的线性对话到复杂的分支对话，这些系统增强了游戏中的叙事能力和玩家参与度。

在下一个子主题中，我们将深入探讨 NPC 交互，学习如何创建玩家与非玩家角色之间有意义且动态的互动。

## NPC 交互

非玩家角色（NPC）对于构建沉浸式游戏世界至关重要。它们填充游戏环境、提供任务、与玩家互动，并为故事和氛围做出贡献。NPC 交互可以涵盖从简单的对话交流到复杂的行为模式和决策过程。

设想一个游戏，其中 NPC 能够对玩家的行为做出反应、提供帮助，或者根据玩家的选择成为敌人。有效的 NPC 交互能增强游戏的深度和玩家参与度。

### 基本用法

一个基本的 NPC 交互系统涉及检测玩家何时靠近 NPC 并启动交互，例如对话或动作。这可以通过碰撞检测或接近触发器来实现。

### 高级技巧

高级 NPC 交互系统可以包含动态行为、状态机和 AI 驱动的响应。这些系统允许 NPC 表现出逼真的行为，对玩家的行为做出反应，并相互交互。

想象一个游戏，其中 NPC 有自己的日程安排，能对一天中的时间做出反应，并记住与玩家过去的互动。这将创造一个栩栩如生、充满活力的游戏世界，感觉真实且反应灵敏。

### 实际应用

这些实际应用说明了 NPC 如何显著促进游戏机制，增强玩家参与度和游戏世界的整体深度：

- **任务**：NPC 可以提供任务、奖励和剧情推进。
- **交易**：NPC 可以作为商人，提供物品出售或交易。
- **战斗**：NPC 可以是盟友或敌人，与玩家进行战斗。
- **叙事**：NPC 交互可以揭示背景故事、传说和角色发展。

### 算法概述

该算法概述了实现 NPC 交互所涉及的关键步骤，从而增强整体游戏体验：

1.  **初始化**：设置 NPC 组件和行为。
2.  **接近检测**：检测玩家何时靠近 NPC。
3.  **交互执行**：触发交互，例如对话或动作。

## 审查代码

我们首先定义 NPC（非玩家角色）的组件及其接近检测机制。这涉及创建一个系统，能够识别玩家何时进入 NPC 的附近区域，从而允许交互发生。

清单 3-17 实现了 NPC 交互系统，通过促进与非玩家角色（NPC）的有意义交互，为玩家创造沉浸式且引人入胜的体验。

*   `NPCSystem` 类：定义游戏中代表 NPC 的角色
*   `ENPCInteractionType` 枚举：将 NPC 分类为对话、任务、交易或战斗类型
*   `Interact` 函数：根据 NPC 的交互类型发起交互
*   `Dialogues`：NPC 可以显示的对话数组
*   `Quests`：NPC 可以提供的任务数组
*   `InteractionRadius`：玩家可以与 NPC 交互的半径范围
*   `bIsPlayerNearby`：用于检查玩家是否在交互半径内的布尔值
*   `CheckProximity` 函数：检查玩家是否在交互半径内
*   `ExecuteInteraction` 函数：根据 NPC 的类型（对话、任务、交易、战斗）执行交互逻辑
*   `EndInteraction` 函数：结束交互并切换回游戏玩法

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "NPCSystem.generated.h"
// 枚举用于分类 NPC 交互
UENUM(BlueprintType)
enum class ENPCInteractionType : uint8
{
Dialogue UMETA(DisplayName = "Dialogue"),  // 提供对话的 NPC
Quest UMETA(DisplayName = "Quest"),        // 给予任务的 NPC
Trade UMETA(DisplayName = "Trade"),        // 允许交易的 NPC
Combat UMETA(DisplayName = "Combat")       // 参与战斗的 NPC
};
UCLASS()
class MYGAME_API ANPCSystem : public ACharacter
{
GENERATED_BODY()
public:
// 构造函数：初始化默认值
ANPCSystem();
protected:
// 游戏开始或 NPC 生成时调用
virtual void BeginPlay() override;
public:
// 每帧调用，用于检查玩家接近程度
virtual void Tick(float DeltaTime) override;
// 处理玩家与 NPC 交互的函数
void Interact();
private:
// 决定此 NPC 提供的交互类型
UPROPERTY(EditAnywhere, Category = "NPC Interaction")
ENPCInteractionType InteractionType;
// 存储 NPC 可能的对话选项
UPROPERTY(EditAnywhere, Category = "NPC Interaction")
TArray Dialogues;
// 存储 NPC 可以分配的可用的任务
UPROPERTY(EditAnywhere, Category = "NPC Interaction")
TArray Quests;
// 定义玩家必须进入才能触发交互的半径
UPROPERTY(EditAnywhere, Category = "NPC Interaction")
float InteractionRadius;
// 用于检查玩家是否在附近的布尔标志
bool bIsPlayerNearby;
// 检查玩家是否在交互范围内
void CheckProximity();
// 根据 NPC 类型执行相应的交互
void ExecuteInteraction();
// 结束交互并在必要时重置状态
void EndInteraction();
};
清单 3-17
NPCSystem.h
```

清单 3-18 概述了`ANPCSystem`类的关键函数和属性，促进了游戏中非玩家角色（NPC）与玩家之间的各种交互类型。

*   `CheckProximity` 函数：检查玩家是否在交互半径内，并相应地设置`bIsPlayerNearby`
*   `Interact` 函数：如果玩家在附近，则发起交互
*   `ExecuteInteraction` 函数：确定交互类型（对话、任务、交易或战斗）并执行相应的逻辑
*   `HandleDialogue` 函数：如果可用，显示 NPC 的对话
*   `HandleQuest` 函数：如果 NPC 有任务，则启动一个任务
*   `HandleTrade` 函数：未来交易机制的占位函数
*   `HandleCombat` 函数：NPC 战斗行为的占位函数
*   `EndInteraction` 函数：结束交互并切换回游戏玩法

```
#include "NPCSystem.h"
#include "GameFramework/Character.h"
ANPCSystem::ANPCSystem()
{
PrimaryActorTick.bCanEverTick = true;
InteractionRadius = 200.0f;
bIsPlayerNearby = false;
NPCInteractionType = ENPCInteractionType::Dialogue; // 默认交互类型
}
void ANPCSystem::BeginPlay()
{
Super::BeginPlay();
}
void ANPCSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
CheckProximity();
}
void ANPCSystem::CheckProximity()
{
// 在此实现接近检测逻辑
// 示例：检查玩家是否在 InteractionRadius 范围内
}
void ANPCSystem::Interact()
{
if (bIsPlayerNearby)
{
ExecuteInteraction();
}
}
void ANPCSystem::ExecuteInteraction()
{
switch (NPCInteractionType)
{
case ENPCInteractionType::Dialogue:
HandleDialogue();
break;
case ENPCInteractionType::Quest:
HandleQuest();
break;
case ENPCInteractionType::Trade:
HandleTrade();
break;
case ENPCInteractionType::Combat:
HandleCombat();
break;
default:
break;
}
EndInteraction();
}
void ANPCSystem::HandleDialogue()
{
if (Dialogues.Num() > 0)
{
FString Dialogue = Dialogues[0];
// 在此实现对话显示逻辑
}
}
void ANPCSystem::HandleQuest()
{
if (Quests.Num() > 0)
{
FString Quest = Quests[0];
// 在此实现任务启动逻辑
}
}
void ANPCSystem::HandleTrade()
{
// 在此实现交易逻辑（例如，打开交易 UI）
}
void ANPCSystem::HandleCombat()
{
// 在此实现战斗参与逻辑（例如，触发攻击行为）
}
void ANPCSystem::EndInteraction()
{
// 在此实现交互结束逻辑
// 示例：恢复游戏玩法
}
清单 3-18
NPCSystem.cpp
```

## 高级技术

为了实现更动态的 NPC 交互，我们可以引入状态机和 AI 行为，让 NPC 展现出逼真的行为，并对玩家的行动做出响应。

清单 3-19 实现了`AAdvancedNPCSystem`类，通过引入状态管理来扩展基础 NPC 功能，使 NPC 能够动态响应玩家的行动和游戏事件。

*   `ENPCState` 枚举：定义了不同的 NPC 状态，例如`Idle`和`Interacting`，确保结构化的状态管理。
*   `Dialogues`：存储 NPC 用于交互的对话数组。
*   `Quests`：包含 NPC 可以提供的任务数组。

## NPC交互系统

*   `InteractionRadius`：定义玩家可以与 NPC 交互的距离范围。
*   `bIsPlayerNearby`：布尔值，用于检查玩家是否在交互半径内。
*   `CurrentState`：追踪 NPC 的当前状态，例如`Idle`或`Interacting`。
*   `CheckProximity`函数：检测玩家是否在交互半径内。
*   `Interact`函数：如果玩家在附近，则启动交互。
*   `ExecuteInteraction`函数：执行交互逻辑，例如显示对话或启动任务。
*   `ChangeState`函数：更改 NPC 的状态并相应地更新其行为。
*   `EndInteraction`函数：结束交互并转换回默认状态。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "AdvancedNPCSystem.generated.h"
UENUM(BlueprintType)
enum class ENPCState : uint8
{
Idle       UMETA(DisplayName = "Idle"),
Interacting UMETA(DisplayName = "Interacting")
};
UCLASS()
class MYGAME_API AAdvancedNPCSystem : public ACharacter
{
GENERATED_BODY()
public:
AAdvancedNPCSystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void Interact();
private:
UPROPERTY(EditAnywhere, Category = "NPC")
TArray Dialogues;
UPROPERTY(EditAnywhere, Category = "NPC")
TArray Quests;
UPROPERTY(EditAnywhere, Category = "NPC")
float InteractionRadius;
UPROPERTY(VisibleAnywhere, Category = "NPC")
ENPCState CurrentState; // NPC state using Enum
bool bIsPlayerNearby;
void CheckProximity();
void ExecuteInteraction();
void ChangeState(ENPCState NewState);
void EndInteraction();
};
Listing 3-19
AdvancedNPCSystem.h
```

清单 3-20 实现了此功能，使 NPC 能够与玩家进行基于状态的动态交互，从而提升真实感和响应性。

*   `AAdvancedNPCSystem`构造函数：初始化 NPC 属性，例如`InteractionRadius`、`bIsPlayerNearby`和`CurrentState`。
*   `BeginPlay`函数：在游戏开始时设置初始逻辑。
*   `Tick`函数：持续检查玩家距离，并根据`CurrentState`更新 NPC 行为。
*   `CheckProximity`函数：判断玩家是否在交互半径内。
*   `Interact`函数：如果玩家在附近，则将 NPC 状态更改为`Interacting`并触发交互逻辑。
*   `ExecuteInteraction`函数：显示对话或启动可用任务，然后调用`EndInteraction()`。
*   `ChangeState`函数：更新 NPC 的当前状态并相应地修改其行为。
*   `EndInteraction`函数：将 NPC 状态重置为`Idle`，允许进行新的交互。

```cpp
#include "AdvancedNPCSystem.h"
#include "GameFramework/Character.h"
AAdvancedNPCSystem::AAdvancedNPCSystem()
{
PrimaryActorTick.bCanEverTick = true;
InteractionRadius = 200.0f;
bIsPlayerNearby = false;
CurrentState = ENPCState::Idle; // Default state
}
void AAdvancedNPCSystem::BeginPlay()
{
Super::BeginPlay();
}
void AAdvancedNPCSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
CheckProximity();
// Implement state-based behavior
switch (CurrentState)
{
case ENPCState::Idle:
// Idle behavior: NPC could roam, animate, or wait
break;
case ENPCState::Interacting:
// Interacting behavior: NPC might perform a gesture or play an animation
break;
}
}
void AAdvancedNPCSystem::CheckProximity()
{
// Implement proximity detection logic
// Example: Check if the player is within InteractionRadius
}
void AAdvancedNPCSystem::Interact()
{
if (bIsPlayerNearby)
{
ChangeState(ENPCState::Interacting);
ExecuteInteraction();
}
}
void AAdvancedNPCSystem::ExecuteInteraction()
{
// Implement interaction logic (e.g., display dialogue or start a quest)
if (Dialogues.Num() > 0)
{
FString Dialogue = Dialogues[0];
// Implement dialogue display logic here
}
if (Quests.Num() > 0)
{
FString Quest = Quests[0];
// Implement quest initiation logic here
}
EndInteraction();
}
void AAdvancedNPCSystem::ChangeState(ENPCState NewState)
{
CurrentState = NewState;
// Implement state change logic (e.g., play animation, update UI)
}
void AAdvancedNPCSystem::EndInteraction()
{
ChangeState(ENPCState::Idle);
// Implement logic to conclude the interaction
}
Listing 3-20
AdvancedNPCSystem.cpp
```

在本节中，我们探讨了游戏开发中 NPC 交互的基础知识和高级技术。从简单的基于距离的交互到复杂的由状态驱动的行为，这些系统增强了游戏的深度和玩家的参与度。

在下一个子主题中，我们将深入探讨背包系统，学习如何创建和管理玩家背包及物品交互。

## 背包系统

背包系统是许多游戏的关键组成部分，它允许玩家管理在游戏过程中收集、使用和装备的物品。该系统可以从简单的物品存储，扩展到涉及制作、交易和装备机制的复杂管理。

设想一个角色扮演游戏（RPG），玩家在其中收集各种物品，如武器、药水和任务物品。一个设计良好的背包系统通过提供直观的物品管理界面来增强游戏体验。

### 基本用法

一个基本的背包系统涉及存储玩家收集的物品，并提供添加、移除和使用这些物品的功能。这可以通过使用简单的数据结构（如数组或列表）来实现。

### 高级技术

高级背包系统可以包含物品堆叠、分类、排序和装备管理等功能。这些系统通常与其他游戏机制（如制作、交易和战斗）集成。

想象一个游戏，玩家可以组合物品来创造新物品，与 NPC 进行交易，以及装备影响其属性和能力的装备。这为游戏增加了深度和策略性。

### 实际应用

一个组织良好的背包可以减少玩家的挫败感，并通过让玩家轻松定位和使用物品来提高满意度。

**物品收集**：玩家可以收集在游戏世界中发现的物品。
**制作**：玩家可以组合物品来创造新物品。
**交易**：玩家可以与 NPC 或其他玩家交易物品。
**装备管理**：玩家可以装备影响其能力和属性的物品。

### 算法概述

以下步骤概述了背包系统的核心功能，指导其在游戏中的实现和集成：
1.  **初始化**：设置背包组件和数据结构。
2.  **物品收集**：收集物品时将其添加到背包中。
3.  **物品管理**：提供查看、使用和移除物品的功能。
4.  **装备管理**：允许玩家装备和卸下物品。
5.  **总结**：确保背包系统与其他游戏机制无缝集成。

### 审查代码

以下基础设置确保玩家能够高效管理其物品，从而增强游戏动态性和策略规划。

清单 3-21 定义了库存系统的核心组件，用于管理游戏中的玩家物品。
*   `FInventoryItem` 结构体：定义库存物品的结构，包括其名称和数量
*   `InventorySystem` 类：管理玩家的库存，包括添加、移除和使用物品
*   库存数组：存储玩家库存中的物品集合
*   `FindItem` 函数：按名称在库存中查找物品

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "InventorySystem.generated.h"
USTRUCT(BlueprintType)
struct FInventoryItem
{
GENERATED_BODY()
UPROPERTY(EditAnywhere, BlueprintReadWrite)
FString ItemName;
UPROPERTY(EditAnywhere, BlueprintReadWrite)
int32 Quantity;
FInventoryItem()
{
ItemName = "";
Quantity = 1;
}
};
UCLASS()
class MYGAME_API AInventorySystem : public AActor
{
GENERATED_BODY()
public:
AInventorySystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void AddItem(FString ItemName, int32 Quantity);
void RemoveItem(FString ItemName, int32 Quantity);
void UseItem(FString ItemName);
private:
UPROPERTY(EditAnywhere, BlueprintReadWrite)
TArray Inventory;
FInventoryItem* FindItem(FString ItemName);
};
```

清单 3-22 实现了头文件中定义的库存管理系统的功能。以下是关键组件的分解说明：
*   `AddItem` 函数：向库存中添加物品，如果物品已存在则增加其数量
*   `RemoveItem` 函数：从库存中移除物品或减少其数量
*   `UseItem` 函数：使用库存中的物品，减少其数量
*   `FindItem` 函数：按名称在库存中查找物品

```
#include "InventorySystem.h"
AInventorySystem::AInventorySystem()
{
PrimaryActorTick.bCanEverTick = true;
}
void AInventorySystem::BeginPlay()
{
Super::BeginPlay();
}
void AInventorySystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AInventorySystem::AddItem(FString ItemName, int32 Quantity)
{
FInventoryItem* Item = FindItem(ItemName);
if (Item)
{
Item->Quantity += Quantity;
}
else
{
FInventoryItem NewItem;
NewItem.ItemName = ItemName;
NewItem.Quantity = Quantity;
Inventory.Add(NewItem);
}
}
void AInventorySystem::RemoveItem(FString ItemName, int32 Quantity)
{
FInventoryItem* Item = FindItem(ItemName);
if (Item && Item->Quantity >= Quantity)
{
Item->Quantity -= Quantity;
if (Item->Quantity == 0)
{
Inventory.RemoveSingle(*Item);
}
}
}
void AInventorySystem::UseItem(FString ItemName)
{
FInventoryItem* Item = FindItem(ItemName);
if (Item && Item->Quantity > 0)
{
// 在此处实现物品使用逻辑
Item->Quantity--;
if (Item->Quantity == 0)
{
Inventory.RemoveSingle(*Item);
}
}
}
FInventoryItem* AInventorySystem::FindItem(FString ItemName)
{
for (FInventoryItem& Item : Inventory)
{
if (Item.ItemName == ItemName)
{
return &Item;
}
}
return nullptr;
}
```

### 高级技术

对于更高级的库存系统，我们可以实现物品堆叠、排序和分类等功能。我们还可以将库存与其他游戏机制（如制作和交易）集成。

清单 3-23 扩展了清单 3-21 文件中定义的基本库存系统的功能。以下是其组件的详细分解说明：
*   `AdvancedInventorySystem` 类：此类继承自 `AInventorySystem`，增强了基本的库存管理能力。它引入了排序和分类物品等新功能，使其适用于游戏中更复杂的库存需求。
*   `SortInventory` 函数：此函数（尚未在头文件中实现）旨在允许玩家根据某些标准（如物品名称、类型或稀有度）组织其库存物品。排序通过使玩家更容易在库存中找到物品来改善用户体验。
*   `CategorizeItems` 函数：此函数（也尚未实现）将物品分类到组中，例如武器、药水或制作材料。这种组织方式有助于更好地管理和检索物品，使玩家更容易浏览其库存。
*   `CategorizedInventory` 映射：此私有成员变量是一个 `TMap`，用于存储按类别组织的物品。映射中的每个键代表一个类别（例如“武器”、“药水”），关联的值是一个 `FInventoryItem` 结构体数组。这种结构允许高效访问和管理分类物品，为玩家提供直观的库存查看方式。

```
#pragma once
#include "CoreMinimal.h"
#include "InventorySystem.h"
#include "AdvancedInventorySystem.generated.h"
UCLASS()
class MYGAME_API AAdvancedInventorySystem : public AInventorySystem
{
GENERATED_BODY()
public:
AAdvancedInventorySystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void SortInventory();
void CategorizeItems();
private:
UPROPERTY(EditAnywhere, BlueprintReadWrite)
TMap> CategorizedInventory;
};
```

清单 3-24 实现了清单 3-23 文件中定义的功能。以下是其组件的详细分解说明：

# 库存系统

*   **`SortInventory` 函数**：此函数按名称的字母顺序对玩家库存中的物品进行排序。`Sort` 方法使用一个 lambda 函数来比较两个 `FInventoryItem` 对象，如果物品 A 的名称小于物品 B 的名称，则返回 true。排序改善了物品的组织性，使玩家更容易快速找到所需物品。

*   **`CategorizeItems` 函数**：此函数按类型组织库存中的物品，并将它们存储在 `CategorizedInventory` 映射中。它首先通过 `CategorizedInventory.Empty()` 清除任何现有类别。

```cpp
#include "AdvancedInventorySystem.h"

AAdvancedInventorySystem::AAdvancedInventorySystem()
{
    PrimaryActorTick.bCanEverTick = true;
}

void AAdvancedInventorySystem::BeginPlay()
{
    Super::BeginPlay();
}

void AAdvancedInventorySystem::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void AAdvancedInventorySystem::SortInventory()
{
    Inventory.Sort([](const FInventoryItem& A, const FInventoryItem& B) {
        return A.ItemName ());
}

CategorizedInventory[Category].Add(Item);
}
}
清单 3-24
AdvancedInventorySystem.cpp
```

在本节中，我们探讨了游戏开发中库存系统的基础知识和高级技术。从简单的物品存储到涉及制作和交易的复杂管理，这些系统对于增强游戏玩法至关重要。

在下一个子主题中，我们将深入探讨任务激活，学习如何创建和管理推动游戏故事并为玩家提供目标的任务。

## 任务激活

任务激活是游戏设计的一个关键方面，通过为玩家提供目标和目的来吸引他们。任务可以是从简单任务到复杂故事驱动任务的任何形式，并且通常包含完成奖励。有效的任务激活可以增强叙事性并提供进展感。

想象一个角色扮演游戏（RPG），玩家从非玩家角色（NPC）处接收任务，通过探索发现任务，或通过特定的游戏内事件触发任务。这些任务引导玩家穿越游戏世界和故事情节。

### 基本用法

一个基础的任务激活系统包括设置任务、基于特定触发器激活任务以及追踪任务进度。这可以通过一个简单的状态机来实现，用于管理任务的状态，例如：未激活、激活中、已完成和已失败。

### 高级技巧

高级任务系统可以包含分支任务、动态目标以及任务间的依赖关系。这些系统通常与对话系统、NPC 交互和物品栏系统等其他游戏机制集成。

想象一个游戏，玩家的选择会影响任务的结果，从而导向多个结局或不同的故事路径。这增加了游戏的深度和可重玩性。

### 实际应用

任务激活系统通过提供结构化的目标和有意义的交互，可以显著提升整体游戏体验。以下是一些关键的实际应用：

*   **故事推进**：引导玩家完成主线故事和支线任务。

*   **奖励**：为完成任务提供经验值、物品和货币等激励。

*   **世界构建**：通过任务叙事来丰富游戏的背景故事和世界。

*   **玩家参与度**：通过多样且具有挑战性的目标来保持玩家的参与度。

### 算法概述

任务激活系统的算法可以分解为几个关键步骤，以确保任务的高效管理和执行：

1.  **初始化**：设置任务组件和数据结构。

2.  **任务激活**：基于触发器（如 NPC 交互或玩家行为）激活任务。

3.  **任务追踪**：追踪已激活任务的进度。

4.  **任务完成**：处理任务的完成和奖励发放。

5.  **总结**：确保任务系统与其他游戏机制无缝集成。

### 代码审查

为了建立一个健壮的任务系统，我们首先定义必要的组件和结构，以便高效地管理任务。这包括创建用于表示任务、任务状态及相关奖励的类和数据结构。

清单 3-25 实现了任务系统，使玩家能够在整个游戏中进行动态交互和进度推进。

*   **`FQuest` 结构体**：定义任务的结构，包括其名称、描述、激活状态和完成状态。

*   **`QuestSystem` 类**：管理玩家的任务，包括激活、追踪和完成。

*   **`Quests` 数组**：存储任务的集合。

*   **`FindQuest` 函数**：按名称在集合中查找任务。

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "QuestSystem.generated.h"

USTRUCT(BlueprintType)
struct FQuest
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString QuestName;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString Description;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bIsActive;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bIsCompleted;

    FQuest()
    {
        QuestName = "";
        Description = "";
        bIsActive = false;
        bIsCompleted = false;
    }
};

UCLASS()
class MYGAME_API AQuestSystem : public AActor
{
    GENERATED_BODY()

public:
    AQuestSystem();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    void ActivateQuest(FString QuestName);
    void CompleteQuest(FString QuestName);
    void TrackQuestProgress(FString QuestName, int32 Progress);

private:
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FQuest> Quests;

    FQuest* FindQuest(FString QuestName);
};
Listing 3-25
QuestSystem.h
```

清单 3-26 实现了任务系统的功能，使玩家能够在游戏中激活、完成和追踪任务。

*   **`ActivateQuest` 函数**：如果任务处于未激活且未完成状态，则激活该任务。

*   **`CompleteQuest` 函数**：如果任务处于激活且未完成状态，则完成该任务。

*   **`TrackQuestProgress` 函数**：追踪一个已激活任务的进度。

*   **`FindQuest` 函数**：按名称在集合中查找任务。

# 游戏开发中的任务与小游戏系统

## 任务激活的基础知识与高级技术

本节探讨了游戏开发中任务激活的基础知识和高级技术。从简单的任务激活到复杂的分支和依赖关系，这些系统对于推动游戏叙事并为玩家提供引人入胜的目标至关重要。

### 任务系统基础

以下是基础任务系统 `QuestSystem` 的实现代码。

```cpp
#include "QuestSystem.h"
AQuestSystem::AQuestSystem()
{
PrimaryActorTick.bCanEverTick = true;
}
void AQuestSystem::BeginPlay()
{
Super::BeginPlay();
}
void AQuestSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AQuestSystem::ActivateQuest(FString QuestName)
{
FQuest* Quest = FindQuest(QuestName);
if (Quest && !Quest->bIsActive && !Quest->bIsCompleted)
{
Quest->bIsActive = true;
// Additional logic for activating the quest (e.g., displaying quest log)
}
}
void AQuestSystem::CompleteQuest(FString QuestName)
{
FQuest* Quest = FindQuest(QuestName);
if (Quest && Quest->bIsActive && !Quest->bIsCompleted)
{
Quest->bIsCompleted = true;
Quest->bIsActive = false;
// Additional logic for completing the quest (e.g., awarding rewards)
}
}
void AQuestSystem::TrackQuestProgress(FString QuestName, int32 Progress)
{
FQuest* Quest = FindQuest(QuestName);
if (Quest && Quest->bIsActive && !Quest->bIsCompleted)
{
// Implement progress tracking logic here (e.g., updating objectives)
}
}
FQuest* AQuestSystem::FindQuest(FString QuestName)
{
for (FQuest& Quest : Quests)
{
if (Quest.QuestName == QuestName)
{
return &Quest;
}
}
return nullptr;
}
Listing 3-26
QuestSystem.cpp
```

### 高级技术

对于更高级的任务系统，我们可以实现诸如分支任务、动态目标以及任务间依赖关系等功能。我们还可以将任务系统与对话系统、物品栏系统等其他游戏机制进行整合。

清单 3-27 实现了 `AAdvancedQuestSystem` 类，它在基础任务系统之上，通过引入分支任务和依赖关系等高级特性进行了扩展。

*   `AdvancedQuestSystem` 类：通过分支和依赖特性扩展了基础任务系统。
*   `QuestDependencies` 映射：存储任务之间的依赖关系。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "QuestSystem.h"
#include "AdvancedQuestSystem.generated.h"
UCLASS()
class MYGAME_API AAdvancedQuestSystem : public AQuestSystem
{
GENERATED_BODY()
public:
AAdvancedQuestSystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void BranchQuest(FString QuestName, FString NewQuestName);
void SetQuestDependency(FString QuestName, FString DependentQuestName);
private:
UPROPERTY(EditAnywhere, BlueprintReadWrite)
TMap QuestDependencies;
};
Listing 3-27
AdvancedQuestSystem.h
```

清单 3-28 在 `AAdvancedQuestSystem.cpp` 文件中实现了用于管理任务的高级功能，通过分支能力和依赖关系增强了任务系统。

*   `BranchQuest` 函数：基于现有任务的完成情况激活一个新任务。
*   `SetQuestDependency` 函数：设置两个任务之间的依赖关系，确保一个任务必须在另一个任务被激活之前完成。

```cpp
#include "AdvancedQuestSystem.h"
AAdvancedQuestSystem::AAdvancedQuestSystem()
{
PrimaryActorTick.bCanEverTick = true;
}
void AAdvancedQuestSystem::BeginPlay()
{
Super::BeginPlay();
}
void AAdvancedQuestSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AAdvancedQuestSystem::BranchQuest(FString QuestName, FString NewQuestName)
{
FQuest* Quest = FindQuest(QuestName);
if (Quest && Quest->bIsCompleted)
{
ActivateQuest(NewQuestName);
}
}
void AAdvancedQuestSystem::SetQuestDependency(FString QuestName, FString DependentQuestName)
{
if (FindQuest(QuestName) && FindQuest(DependentQuestName))
{
QuestDependencies.Add(QuestName, DependentQuestName);
}
}
Listing 3-28
AdvancedQuestSystem.cpp
```

在下一个子主题中，我们将深入探讨小游戏启动，学习如何在主游戏中创建和管理小游戏。

## 小游戏启动

大型游戏中的小游戏为玩家提供了多样性和额外的参与感。它们可以涵盖从简单的谜题到完整的街机游戏，并且通常提供奖励或推动玩家向更大的游戏目标前进。小游戏可用于打破主游戏循环的单调性，并引入新的机制或挑战。

想象一款角色扮演游戏（RPG），玩家可以在其中玩纸牌游戏、参加比赛或解开谜题来获得奖励或推进故事。实现一个健壮的小游戏启动系统可以极大地提升玩家的体验和留存率。

### 基本用法

要启动一个小游戏，我们需要设置触发小游戏开始的触发器或事件，处理主游戏与小游戏之间的过渡，并管理小游戏的状态和结果。

### 高级技术

高级小游戏系统可以包括动态难度调整、与主游戏叙事和机制的整合，以及无缝切换回主游戏。它们还可以追踪玩家的表现，并根据玩家的技能水平提供适应性奖励。

想象一款游戏，其中小游戏的难度会根据玩家在主游戏中的表现进行缩放，从而提供量身定制的挑战，让玩家保持投入。

### 实际应用

小游戏在游戏体验中扮演多种功能，增强参与度并提供有意义的奖励。

*   `玩家参与度`：通过多样化的游戏体验让玩家保持娱乐性。
*   `奖励`：提供可在主游戏中使用的独特奖励。
*   `技能发展`：为玩家提供发展和测试不同技能的机会。
*   `叙事整合`：使用小游戏来增强故事情节并提供角色发展机会。

### 算法概述

小游戏的启动和管理需要一种结构化的方法，以确保它们能增强游戏体验，而不会干扰主游戏流程。该算法概述了创建一个引人入胜的小游戏系统的基本步骤。

1.  **初始化**：设置小游戏的组件和数据结构。
2.  **小游戏启动**：基于特定事件或玩家行为触发小游戏。
3.  **小游戏状态管理**：管理小游戏的状态，包括过渡和结果。
4.  **小游戏完成**：处理小游戏的完成和奖励发放。
5.  **总结**：确保小游戏与主游戏无缝集成。

### 审查代码

为了创建一个引人入胜的小游戏系统，我们首先定义必要的组件，这些组件将允许在更大的游戏环境中实现灵活且动态的小游戏交互。这些组件包括表示小游戏的数据结构、激活触发器以及处理游戏流程转换的方法。

清单 3-29 实现了 `MiniGameSystem`，促进了在更大游戏背景下引人入胜且互动的小游戏，确保玩家获得多样化的体验，从而提升整体游戏乐趣。

该系统主要由以下部分构成：

*   `FMiniGame` 结构体：该结构体定义了小游戏的属性，包括其名称、描述、激活状态和完成状态，从而实现有序的数据管理。

*   `MiniGameSystem` 类：该类负责管理玩家的小游戏，促进其启动、跟踪进度并标记完成。

*   `MiniGames` 数组：该数组存储游戏中可用的小游戏集合，便于访问和管理。

*   `FindMiniGame` 函数：该函数通过名称在集合中搜索小游戏，便于根据需要定位和操作特定的小游戏。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MiniGameSystem.generated.h"
USTRUCT(BlueprintType)
struct FMiniGame
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString MiniGameName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString Description;
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bIsActive;
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bIsCompleted;

    FMiniGame()
    {
        MiniGameName = "";
        Description = "";
        bIsActive = false;
        bIsCompleted = false;
    }
};

UCLASS()
class MYGAME_API AMiniGameSystem : public AActor
{
    GENERATED_BODY()
public:
    AMiniGameSystem();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
    void StartMiniGame(FString MiniGameName);
    void CompleteMiniGame(FString MiniGameName);
    void TrackMiniGameProgress(FString MiniGameName, int32 Progress);
private:
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FMiniGame> MiniGames;
    FMiniGame* FindMiniGame(FString MiniGameName);
};
```

清单 3-30 实现了 `MiniGameSystem`，允许启动、跟踪和完成小游戏，为玩家提供无缝体验。

该实现包含以下关键函数：

*   `StartMiniGame` 函数：该函数在启动小游戏前检查其是否处于非激活且未完成状态，确保玩家只能参与可用的小游戏。

*   `CompleteMiniGame` 函数：该函数将当前处于激活状态的小游戏标记为已完成，允许转换回主游戏并颁发奖励。

*   `TrackMiniGameProgress` 函数：该函数负责跟踪玩家在激活小游戏中的进度，允许在玩家推进时更新目标。

*   `FindMiniGame` 函数：该函数遍历小游戏集合，通过名称定位特定小游戏，便于根据需要修改其状态。

```
#include "MiniGameSystem.h"

AMiniGameSystem::AMiniGameSystem()
{
    PrimaryActorTick.bCanEverTick = true;
}

void AMiniGameSystem::BeginPlay()
{
    Super::BeginPlay();
}

void AMiniGameSystem::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void AMiniGameSystem::StartMiniGame(FString MiniGameName)
{
    FMiniGame* MiniGame = FindMiniGame(MiniGameName);
    if (MiniGame && !MiniGame->bIsActive && !MiniGame->bIsCompleted)
    {
        MiniGame->bIsActive = true;
        // Additional logic for starting the mini-game (e.g., transitioning to mini-game mode)
    }
}

void AMiniGameSystem::CompleteMiniGame(FString MiniGameName)
{
    FMiniGame* MiniGame = FindMiniGame(MiniGameName);
    if (MiniGame && MiniGame->bIsActive && !MiniGame->bIsCompleted)
    {
        MiniGame->bIsCompleted = true;
        MiniGame->bIsActive = false;
        // Additional logic for completing the mini-game (e.g., awarding rewards, transitioning back to main game)
    }
}

void AMiniGameSystem::TrackMiniGameProgress(FString MiniGameName, int32 Progress)
{
    FMiniGame* MiniGame = FindMiniGame(MiniGameName);
    if (MiniGame && MiniGame->bIsActive && !MiniGame->bIsCompleted)
    {
        // Implement progress tracking logic here (e.g., updating objectives)
    }
}

FMiniGame* AMiniGameSystem::FindMiniGame(FString MiniGameName)
{
    for (FMiniGame& MiniGame : MiniGames)
    {
        if (MiniGame.MiniGameName == MiniGameName)
        {
            return &MiniGame;
        }
    }
    return nullptr;
}
```

### 高级技术

对于更高级的小游戏系统，我们可以实现诸如动态难度调整、与主游戏叙事和机制集成，以及无缝转换回主游戏等功能。我们还可以跟踪玩家表现，并根据玩家技能水平提供自适应奖励。

清单 3-31 实现了 `AdvancedMiniGameSystem`，通过引入针对单个小游戏的难度调整和奖励系统，增强了基本小游戏功能。

*   `AdvancedMiniGameSystem` 类：通过难度调整和奖励功能扩展了基本小游戏系统。

*   `MiniGameDifficulties` 映射：存储小游戏的难度级别。

*   `MiniGameRewards` 映射：存储完成小游戏的奖励。

# 游戏开发中的小游戏系统与解谜机制

本节探讨了游戏开发中小游戏启动的基础知识和高级技术。从基本的小游戏激活到动态难度调整和奖励系统，这些技术增强了游戏的多样性和参与度。

## 高级小游戏系统

清单 3-31 定义了 `AdvancedMiniGameSystem` 类的头文件。

```
#pragma once
#include "CoreMinimal.h"
#include "MiniGameSystem.h"
#include "AdvancedMiniGameSystem.generated.h"
UCLASS()
class MYGAME_API AAdvancedMiniGameSystem : public AMiniGameSystem
{
GENERATED_BODY()
public:
AAdvancedMiniGameSystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
void AdjustDifficulty(FString MiniGameName, int32 DifficultyLevel);
void SetMiniGameReward(FString MiniGameName, FString Reward);
private:
UPROPERTY(EditAnywhere, BlueprintReadWrite)
TMap MiniGameDifficulties;
UPROPERTY(EditAnywhere, BlueprintReadWrite)
TMap MiniGameRewards;
};
```

清单 3-32 实现了 `AdvancedMiniGameSystem` 类，通过动态调整难度级别和分配奖励，扩展了基础小游戏系统的功能。

- `AdjustDifficulty` 函数：调整小游戏的难度级别
- `SetMiniGameReward` 函数：设置完成小游戏的奖励

```
#include "AdvancedMiniGameSystem.h"
AAdvancedMiniGameSystem::AAdvancedMiniGameSystem()
{
PrimaryActorTick.bCanEverTick = true;
}
void AAdvancedMiniGameSystem::BeginPlay()
{
Super::BeginPlay();
}
void AAdvancedMiniGameSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AAdvancedMiniGameSystem::AdjustDifficulty(FString MiniGameName, int32 DifficultyLevel)
{
if (FindMiniGame(MiniGameName))
{
MiniGameDifficulties.Add(MiniGameName, DifficultyLevel);
// Additional logic for adjusting the mini-game difficulty
}
}
void AAdvancedMiniGameSystem::SetMiniGameReward(FString MiniGameName, FString Reward)
{
if (FindMiniGame(MiniGameName))
{
MiniGameRewards.Add(MiniGameName, Reward);
// Additional logic for setting the mini-game reward
}
}
```

在下一个子主题中，我们将深入探讨解谜机制，学习如何创建和管理谜题。

## 解谜机制

解谜机制是游戏设计的基础，通过需要逻辑思维和创造性解决问题能力的任务来挑战玩家。

### 基本用法

实现解谜机制涉及在游戏环境中创建交互式挑战。这些挑战的范围可以从解锁门到操作物体以揭示隐藏路径。

### 高级技巧

高级谜题机制包括：

- **动态谜题**：根据玩家行为动态调整的谜题
- **序列谜题**：需要逐步解决的多层次谜题
- **叙事融合**：推动游戏剧情或角色发展的谜题

### 实际应用

这些机制广泛应用于多种游戏类型，包括：

- 冒险游戏
- 角色扮演游戏
- 密室逃脱
- 平台游戏

### 算法概述

谜题解决机制通过结构化的算法运行，以确保游戏体验的吸引力：

1.  **初始化**：设置谜题元素。
2.  **玩家交互**：允许玩家与元素互动。
3.  **条件检查**：持续检查谜题是否完成。
4.  **结果处理**：在谜题完成时触发相应的响应。
5.  **反馈**：提供反馈和奖励。

### 代码审查

为了在游戏中有效实现谜题解决机制，设置构成谜题的各种元素至关重要。这包括定义谜题组件的结构、属性和行为。

清单 3-33 定义并管理 `PuzzleElement` 类，这是一个用于在游戏中创建谜题块的参与者，具备与玩家交互并随时间更新状态的功能。

- `APuzzleElement` 类：此类定义了游戏世界中代表谜题元素的参与者。它提供了响应玩家交互、更新每一帧状态以及初始化游戏对象的功能。
- `BeginPlay` 函数：在游戏开始或参与者首次生成时调用。它设置初始值以及游戏开始前所需的任何预备逻辑。
- `Tick` 函数：此函数每帧调用一次，允许对谜题元素进行实时更新。对于谜题元素在游戏过程中所需的任何持续检查或更新至关重要。
- `OnInteract` 函数：一个占位函数，用于添加玩家与此谜题块交互时发生的逻辑。这可能包括改变谜题状态或触发进一步的游戏事件。
- `PuzzleMesh` 组件：一个 `UStaticMeshComponent`，在游戏中直观地表示谜题元素。此组件对于在游戏环境中赋予谜题元素物理形态至关重要。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
class UStaticMeshComponent;
#include "PuzzleElement.generated.h"
UCLASS()
class MYGAME_API APuzzleElement : public AActor
{
GENERATED_BODY()
public:
APuzzleElement();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UFUNCTION()
void OnInteract();
private:
UPROPERTY(VisibleAnywhere)
UStaticMeshComponent* PuzzleMesh;
};
```

清单 3-34 实现了谜题元素参与者，重点介绍了它如何与游戏世界交互。以下要点总结了此实现的关键组件：

- `CreateDefaultSubobject`：此函数创建代表游戏中谜题元素的静态网格体组件。此组件对于在游戏世界中赋予谜题可见、可交互的形式至关重要。
- `SetCollisionEnabled`：此方法为谜题元素启用碰撞检测和物理效果。它允许游戏引擎检测玩家或其他对象何时与谜题元素交互，使其成为交互系统的重要组成部分。
- `SetCollisionResponseToAllChannels`：此方法通过阻挡所有其他对象，确保谜题元素对游戏环境中的所有交互类型做出响应，从而使谜题块对游戏物理和玩家输入做出响应。
- `OnInteract` 函数：此函数将包含玩家与谜题元素交互时发生的逻辑。这可能涉及解决谜题、更新元素状态或基于交互触发游戏事件。

### PuzzleElement 基础实现

代码清单 3-34 展示了 `PuzzleElement.cpp` 的基础实现：
```cpp
#include "PuzzleElement.h"
#include "Components/StaticMeshComponent.h"

APuzzleElement::APuzzleElement()
{
    PrimaryActorTick.bCanEverTick = true;

    PuzzleMesh = CreateDefaultSubobject(TEXT("PuzzleMesh"));
    RootComponent = PuzzleMesh;

    PuzzleMesh->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);
    PuzzleMesh->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Block);
}

void APuzzleElement::BeginPlay()
{
    Super::BeginPlay();
}

void APuzzleElement::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void APuzzleElement::OnInteract()
{
    // 在此处实现谜题交互逻辑
}
```

### 实现谜题交互

在本节中，我们将探讨允许玩家参与并解决谜题的交互逻辑。谜题交互是许多游戏类型中玩法的关键方面，它确保玩家必须进行批判性思考并做出决策才能推进游戏进程。

代码清单 3-35 实现了 `PuzzleInteraction` 类，管理玩家与多个谜题元素交互所需的逻辑。它持续检查谜题的状态，并确保满足解决谜题的正确条件。

*   **`APuzzleInteraction` 类**：此类处理管理玩家与谜题元素之间交互的逻辑。它追踪谜题是否已解决，并管理所涉及的谜题元素。
*   **`BeginPlay` 函数**：在游戏开始时初始化谜题元素。此函数为交互准备谜题，建立对谜题元素的必要引用。
*   **`Tick` 函数**：每帧调用一次，此函数持续检查谜题状态，以确定是否满足解决谜题的所有条件。
*   **`CheckPuzzleCondition` 函数**：这是一个占位函数，您在其中实现检查谜题是否已解决的逻辑。它评估所有谜题元素的状态，并相应地设置 `bIsPuzzleSolved` 布尔值。
*   **`PuzzleElements` 数组**：此数组保存需要检查的所有谜题元素的引用。它允许在游戏过程中高效地管理和与谜题部件进行交互。
*   **`bIsPuzzleSolved` 布尔值**：此布尔值追踪谜题是否已解决。它确保一旦谜题完成，游戏可以触发适当的响应。

代码清单 3-35 `PuzzleInteraction.h` 的头文件定义：
```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "PuzzleInteraction.generated.h"

UCLASS()
class MYGAME_API APuzzleInteraction : public AActor
{
    GENERATED_BODY()

public:
    APuzzleInteraction();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    UFUNCTION()
    void CheckPuzzleCondition();

private:
    TArray<PuzzleElement*> PuzzleElements;
    bool bIsPuzzleSolved;
};
```

此文件提供了谜题交互逻辑的实际实现，包括如何初始化谜题元素以及如何持续监控谜题状态：

*   **初始化谜题元素**：在 `BeginPlay` 函数中，可以通过填充 `PuzzleElements` 数组来初始化谜题元素。这通常涉及定位场景中的所有谜题元素，并将它们分配给该数组，以便后续引用和条件检查。
*   **`CheckPuzzleCondition` 函数**：此函数实现用于确定谜题是否已解决的逻辑。它评估每个谜题元素的当前状态。如果所有元素都处于正确状态，则通过将 `bIsPuzzleSolved` 设置为 `true` 来将谜题标记为已解决。
*   **`Tick` 函数**：`Tick` 函数每帧持续调用 `CheckPuzzleCondition`，以确保谜题状态的实时更新。这确保一旦满足解决谜题的所有条件，游戏会立即做出反应。

代码清单 3-36 `PuzzleInteraction.cpp` 的实现文件：
```cpp
#include "PuzzleInteraction.h"
#include "PuzzleElement.h"

APuzzleInteraction::APuzzleInteraction()
{
    PrimaryActorTick.bCanEverTick = true;
    bIsPuzzleSolved = false;
}

void APuzzleInteraction::BeginPlay()
{
    Super::BeginPlay();
    // 初始化谜题元素
    // 示例：找到场景中的所有谜题元素并将它们添加到 PuzzleElements 数组
}

void APuzzleInteraction::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    CheckPuzzleCondition();
}

void APuzzleInteraction::CheckPuzzleCondition()
{
    // 在此处实现条件检查逻辑
    // 示例：如果所有谜题元素都处于正确状态，则将 bIsPuzzleSolved 设置为 true
}
```

### 高级机制代码示例

在更复杂的游戏设计中，谜题会根据玩家的交互而演变，使体验变得动态且引人入胜。动态谜题会适应玩家的操作，随着他们的进展提供新的挑战。

代码清单 3-37 概述了此动态谜题实现的关键元素。

*   **`ADynamicPuzzle` 类**：表示一个响应玩家交互的动态谜题。此类管理整个游戏过程中谜题的状态和行为。
*   **`OnPlayerInteraction` 函数**：处理玩家交互，触发谜题组件的变化。
*   **`PuzzleMeshes` 数组**：存储构成动态谜题的静态网格体组件。这些是玩家看到并与之交互的可视化元素。
*   **`bIsPuzzleSolved` 布尔值**：一个布尔变量，用于追踪谜题是否已解决。这确保游戏知道何时在谜题完成时触发特定事件。

代码清单 3-37 `DynamicPuzzle.h` 的头文件定义：
```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"

class UStaticMeshComponent;
#include "DynamicPuzzle.generated.h"

UCLASS()
class MYGAME_API ADynamicPuzzle : public AActor
{
    GENERATED_BODY()

public:
    ADynamicPuzzle();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    UFUNCTION()
    void OnPlayerInteraction();

private:
    UPROPERTY(VisibleAnywhere)
    TArray<UStaticMeshComponent*> PuzzleMeshes;
    bool bIsPuzzleSolved;
};
```

此实现包括以下关键方面：

*   **`BeginPlay` 函数**：通过初始化 `PuzzleMeshes` 数组中的网格体组件来设置谜题。这是收集谜题元素并准备交互的地方。
*   **`Tick` 函数**：`Tick` 函数每帧运行，通过评估谜题条件持续检查谜题是否已解决。
*   **`OnPlayerInteraction` 函数**：此函数包含处理玩家与谜题交互的逻辑。当玩家交互时，谜题状态发生变化，游戏做出相应响应。

```
#include "DynamicPuzzle.h"
#include "Components/StaticMeshComponent.h"
ADynamicPuzzle::ADynamicPuzzle()
{
PrimaryActorTick.bCanEverTick = true;
bIsPuzzleSolved = false;
}
void ADynamicPuzzle::BeginPlay()
{
Super::BeginPlay();
// 初始化谜题网格体
// 示例：找到所有动态谜题元素并将它们添加到 PuzzleMeshes 数组
}
void ADynamicPuzzle::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
// 持续检查谜题完成情况
if (!bIsPuzzleSolved)
{
// 检查谜题完成的条件
}
}
void ADynamicPuzzle::OnPlayerInteraction()
{
// 在此处实现谜题交互逻辑
}
清单 3-38
DynamicPuzzle.cpp
```

本节探讨了游戏开发中谜题解决机制的基础知识，涵盖了基本用法、高级技术，并提供了详细的代码实现示例。通过理解这些概念，您可以创建既能挑战玩家又能娱乐玩家的引人入胜的谜题。

在下一节中，我们将深入探讨交易系统，探索如何实现允许玩家在游戏世界中购买、出售和交易物品的系统。

## 交易系统

交易系统在许多游戏中至关重要，它允许玩家与其他玩家或 `NPC` 购买、出售和交易物品。这些系统增强了玩家互动，并可以增加游戏经济和整体游戏体验的深度。

### 基本用法

实现交易系统涉及创建交易用户界面、设置可交易物品以及管理实体之间的交易。

### 高级技术

高级交易系统包括：

*   **动态定价**：价格根据供需关系波动。

*   **以物易物**：允许玩家在不使用货币的情况下交易物品。

*   **交易限制**：某些物品只能在特定条件下交易。

*   **玩家间交易**：玩家之间安全无缝的交易。

### 实际应用

这些机制是以下类型游戏的核心组成部分：

*   RPG（角色扮演游戏）

*   MMORPG（大型多人在线角色扮演游戏）

*   模拟游戏

*   策略游戏

### 算法概述

以下是游戏中交易系统的基本结构：

1.  **初始化**：设置可交易物品和交易实体。

2.  **用户界面**：创建用于交易交互的 UI。

3.  **交易管理**：处理购买、出售和交换物品的逻辑。

4.  **库存更新**：交易后更新玩家或 `NPC` 的库存。

5.  **反馈**：提供交易成功或失败的反馈。

### 审查代码

为了实现一个可交易物品，我们可以使用一个自定义类来表示游戏中的对象，并附带物品名称和数值等属性。

清单 3-39 实现了 `ATradeableItem` 类，作为游戏中可交易物品的基础构建块。该类封装了定义可交易物品的基本属性和方法。

*   `ATradeableItem` 类：表示游戏中可交易的物品

*   `ItemName`：存储物品的名称

*   `ItemValue`：存储物品的价值，可用于交易系统中的定价

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TradeableItem.generated.h"
UCLASS()
class MYGAME_API ATradeableItem : public AActor
{
GENERATED_BODY()
public:
ATradeableItem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Trading")
FString ItemName;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Trading")
int32 ItemValue;
};
清单 3-39
TradeableItem.h
```

清单 3-40 定义了实现文件中的构造函数和关键函数，有助于实现物品在游戏中的功能。

*   `ATradeableItem` 构造函数：初始化物品并设置其每帧进行 `Tick`

*   `BeginPlay` 函数：在游戏开始或 `Actor` 生成时调用，用于初始化

*   `Tick` 函数：每帧调用，允许在必要时更新物品状态

```cpp
#include "TradeableItem.h"
ATradeableItem::ATradeableItem()
{
PrimaryActorTick.bCanEverTick = true;
}
void ATradeableItem::BeginPlay()
{
Super::BeginPlay();
}
void ATradeableItem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
清单 3-40
TradeableItem.cpp
```

### 实现交易系统

在本节中，我们将实现交易系统机制，该机制将处理玩家或 `NPC` 之间购买、出售或交换物品的交互。交易系统还将管理交易实体之间的库存和货币兑换。

清单 3-41 实现了 `ATradingSystem` 类，作为负责管理游戏中不同实体之间交易机制的核心组件。该类封装了促进物品交易所需的功能。

*   `ATradingSystem` 类：管理实体之间的交易逻辑

*   `TradeItem` 函数：处理买方和卖方之间特定物品的交易逻辑

*   `UpdateInventory` 函数：更新相关 `Actor` 的库存，添加或移除交易物品

*   `UpdateCurrency` 函数：根据交易更新相关 `Actor` 的货币

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TradingSystem.generated.h"
UCLASS()
class MYGAME_API ATradingSystem : public AActor
{
GENERATED_BODY()
public:
ATradingSystem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UFUNCTION(BlueprintCallable, Category="Trading")
void TradeItem(AActor* Buyer, AActor* Seller, ATradeableItem* Item);
private:
void UpdateInventory(AActor* Actor, ATradeableItem* Item, bool bAddItem);
void UpdateCurrency(AActor* Actor, int32 Amount);
};
清单 3-41
TradingSystem.h
```

清单 3-42 实现了驱动交易系统功能并促进买方和卖方之间交互的关键函数。

*   `TradeItem` 函数：处理买方和卖方之间交易物品的主要逻辑。它检查有效的 `Actor` 和物品，然后相应地更新库存和货币值。

*   `UpdateInventory` 函数：此函数将包含根据物品是被购买还是出售，从 `Actor` 的库存中添加或移除物品的逻辑。

*   `UpdateCurrency` 函数：此函数将包含根据物品价值，从 `Actor` 的货币中添加或扣除相应数值的逻辑。

# 交易系统与高级机制

## TradingSystem.cpp

```cpp
#include "TradingSystem.h"
#include "TradeableItem.h"
ATradingSystem::ATradingSystem()
{
PrimaryActorTick.bCanEverTick = true;
}
void ATradingSystem::BeginPlay()
{
Super::BeginPlay();
}
void ATradingSystem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ATradingSystem::TradeItem(AActor* Buyer, AActor* Seller, ATradeableItem* Item)
{
if (Buyer && Seller && Item)
{
// 在此处实现交易逻辑
int32 ItemValue = Item->ItemValue;
// 更新卖方的库存和货币
UpdateInventory(Seller, Item, false);
UpdateCurrency(Seller, ItemValue);
// 更新买方的库存和货币
UpdateInventory(Buyer, Item, true);
UpdateCurrency(Buyer, -ItemValue);
// 提供交易完成的反馈
}
}
void ATradingSystem::UpdateInventory(AActor* Actor, ATradeableItem* Item, bool bAddItem)
{
// 在此处实现库存更新逻辑
}
void ATradingSystem::UpdateCurrency(AActor* Actor, int32 Amount)
{
// 在此处实现货币更新逻辑
}
```

## 高级机制代码示例

在本节中，我们将介绍动态定价的概念，即根据供需等因素调整物品价格。这一机制为交易系统增添了复杂性，使其更具吸引力和真实感。

清单 3-43 在头文件中定义了 `DynamicPricing` 类及其关键函数。

*   `ADynamicPricing` 类：基于供需关系管理可交易物品的动态定价
*   `AdjustPrices` 函数：动态调整物品价格
*   `TradeableItems` 数组：存储受动态定价影响的所有可交易物品的引用
*   `UpdateItemPrice` 函数：根据预设逻辑更新特定物品的价格

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "DynamicPricing.generated.h"
UCLASS()
class MYGAME_API ADynamicPricing : public AActor
{
GENERATED_BODY()
public:
ADynamicPricing();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UFUNCTION(BlueprintCallable, Category="Trading")
void AdjustPrices();
private:
TArray TradeableItems;
void UpdateItemPrice(ATradeableItem* Item);
};
```

清单 3-44 在实现文件中展示了如何将动态定价应用于可交易物品。

*   `BeginPlay` 函数：通过将相关物品添加到 `TradeableItems` 数组来初始化可交易物品
*   `AdjustPrices` 函数：遍历所有可交易物品，并根据动态定价逻辑更新其价格
*   `UpdateItemPrice` 函数：根据供需等因素调整每个物品的价格

```cpp
#include "DynamicPricing.h"
#include "TradeableItem.h"
ADynamicPricing::ADynamicPricing()
{
PrimaryActorTick.bCanEverTick = true;
}
void ADynamicPricing::BeginPlay()
{
Super::BeginPlay();
// 初始化可交易物品
// 示例：查找所有可交易物品并将其添加到 TradeableItems 数组
}
void ADynamicPricing::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
AdjustPrices();
}
void ADynamicPricing::AdjustPrices()
{
for (ATradeableItem* Item : TradeableItems)
{
UpdateItemPrice(Item);
}
}
void ADynamicPricing::UpdateItemPrice(ATradeableItem* Item)
{
// 在此实现动态定价逻辑
// 示例：根据供需因素调整 Item->ItemValue
}
```

本节涵盖了游戏开发中交易系统的基础知识，包括基本用法、高级技巧和详细的代码示例。掌握这些概念后，您可以创建强大且引人入胜的交易系统，从而提升玩家的体验。

## 总结

在我们结束对交互机制的探讨之际，我们审视了促进玩家在游戏世界中动态参与的核心系统。从响应式 NPC 交互到交易系统和谜题解决，这些机制创造了沉浸且有意义的体验。通过实施诸如对话系统、交易机制和可交互对象等结构化框架，我们为流畅直观的玩家交互奠定了基础。这些系统不仅增强了游戏深度，还确保了每个动作都有助于构建一个更丰富、更具互动性的虚拟世界。在下一章中，我们将深入探讨环境机制，探索动态天气系统、昼夜循环以及各种环境交互，这些将使您的游戏世界栩栩如生。