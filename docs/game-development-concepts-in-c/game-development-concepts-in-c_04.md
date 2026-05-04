# 1. 核心碰撞机制

在游戏开发中，碰撞是不同游戏对象相互交互的第一个接触点。当两个或多个对象在游戏中接触或位置重叠时，就会发生碰撞事件。这个概念看似简单，却构成了大多数游戏机制的基础——这并非没有道理。

碰撞是玩家与游戏世界交互的基础。通过实现一个简单的碰撞系统，我们展示了游戏交互性的实现细节。当你了解这个简单系统后，就能想出大量有趣的机制——躲避环境中的物体、与对象交互，甚至是在关卡中移动。想象一下你的玩家角色在迷宫中奔跑，躲避墙壁并拾取物品。这就是我们旅程的起点，在本章结束时，你将能够自己实现这些机制。

碰撞也可用于更高级的功能。高级碰撞技术对于基于物理的高端交互、环境破坏和复杂的战斗机制至关重要。通过巧妙运用碰撞，我们将极大地改善游戏体验，使其更加有趣和真实。想想那些环境可破坏的游戏，或者由于应用了高级碰撞技术，物体以非常逼真的方式弹跳的游戏。让我们深入研究它们，你将能够构建出更加真实和交互性更强的游戏。

在本章中，我们将深入探讨碰撞机制；首先从基础开始，然后涉及更复杂的应用。到本章结束时，你应该对碰撞如何被检测和解决，以及如何利用它们实现各种游戏机制有清晰的理解。你将准备好创建更好、更逼真的游戏。

## 阻挡移动

阻挡移动是一种对物体移动施加限制和约束的机制。任何涉及空间导航的游戏模拟都必须通过这些机制来施加物理定律。想象一下你在制作一个迷宫；你肯定不希望玩家直接穿墙而过。阻挡移动确保了玩家的导航是真实的，并且符合游戏世界的物理规则。



### 基本用法

阻挡移动是指某个物体或玩家角色因阻挡障碍物而无法自由移动的情况。此类障碍物通过自身区域与移动物体产生交互。当物体或玩家角色进入这些区域时，其移动可能被阻挡或改变方向。

这一通用用例将帮助我们通过指定不可移动障碍物或阻挡物的位置和尺寸，来可视化和构建游戏环境。

### 高级技巧

这些技巧涉及添加玩家可摧毁或移动的交互式障碍物，例如：玩家执行操作后开启或关闭的门，以及触发环境变化的开关。此类带有物理效果的模拟还能产生真实的碰撞响应，例如推动和击退物体。

想象一下，在迷宫中添加一扇仅当拉动拉杆时才会开启或关闭的门。这增加了交互元素，从而提升了玩家的体验。

### 实际应用

阻挡移动在游戏开发中扮演着关键角色，影响着角色和物体在游戏世界中的交互方式。以下是阻挡移动的一些主要应用：

*   在环境中创建逼真的障碍物
*   设计基于碰撞的谜题或挑战
*   模拟角色和物体在游戏中的相互交互
*   强化游戏世界的规则，如重力和摩擦力

### 算法概述

让我们设想一下阻挡移动的算法：

1.  **初始化**：在游戏场景中放置玩家和障碍物。
2.  **碰撞检测**：反复检查玩家与障碍物之间是否发生碰撞。
3.  **碰撞解决**：检测并解决碰撞，提供良好的物理响应，包括移动的阻挡和偏转。
4.  **交互处理**：在障碍物（如门或触发器）中实现交互性，根据玩家行为修改障碍物的行为。

这是在虚幻引擎中实现阻挡移动机制的核心算法。

### 代码回顾

现在我们已经探讨了阻挡移动的一般概念和应用，让我们深入了解如何在虚幻引擎中实现这些机制的具体细节。本节将引导您完成游戏环境的设置过程，从创建迷宫和配置玩家移动所需的基础元素开始。

### 设置迷宫与玩家

在讨论了阻挡移动的一般概念和使用方式后，现在让我们进入虚幻引擎中实际阻挡实现的具体细节，并从创建迷宫的基础组件到玩家移动，逐步设置您的游戏环境。

#### 配置迷宫

清单 1-1 声明了类 `AMazeWall`，旨在作为虚幻引擎迷宫中的一堵墙。以下是执行其功能的主要元素的说明：

*   **MazeWall 类**：此类继承自 `AActor`。这意味着它将成为一个可以存在于游戏世界中的实体。它代表迷宫内的一个静态网格墙体。
*   **BeginPlay 函数**：这是一个在游戏开始或 Actor 被生成时调用的函数。它用于初始化在游戏开始前需要设置的任何参数或状态。
*   **Tick 函数**：它在游戏的每一帧被调用。此函数用于持续更新 Actor 的状态，但在本例中不直接改变行为。
*   **MazeWall 属性**：此 `UStaticMeshComponent` 将负责定义墙体的视觉外观。它是可见的，并且会对游戏的物理和碰撞系统做出反应。

```
#pragma once
class UStaticMeshComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MazeWall.generated.h"
UCLASS()
class MYGAME_API AMazeWall : public AActor
{
GENERATED_BODY()
public:
AMazeWall();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UStaticMeshComponent* MazeWall;
};
清单 1-1
MazeWall.h
```

清单 1-2 设置了类 `AMazeWall` 的行为，通过它定义了该类将如何与游戏世界中的其他元素进行交互。

*   **CreateDefaultSubobject**：一个创建名为 `MazeWall` 的 `UStaticMeshComponent` 类实例的函数。该组件在游戏环境中渲染墙体并处理碰撞交互。
*   **SetCollisionEnabled**：此方法属于 `MazeWall` 组件，被调用来激活碰撞检测和物理响应。这意味着，当激活时，墙体将能够根据游戏中实现的碰撞系统与其他物体和角色进行交互。
*   **SetCollisionResponseToAllChannels**：`ECR_Block` 设置碰撞响应，确保墙体阻挡所有碰撞通道。这简单来说意味着墙体阻止任何玩家角色或其他物体穿透它，使其成为迷宫内的一个物理屏障。
*   **BeginPlay**：这是一个在游戏开始时，或者如果它是一个墙体 Actor，则在 Actor 被生成时调用的函数。它是初始化任何额外设置或属性的地方；在这里，它只是从其父类继承默认行为。
*   **Tick**：在游戏过程中每帧调用一次。在这里，重写此函数可能是为了更新墙体的状态或改变其行为；然而，它继承了其父类的默认行为。

```
#include "MazeWall.h"
#include "Components/StaticMeshComponent.h"
AMazeWall::AMazeWall()
{
PrimaryActorTick.bCanEverTick = true;
MazeWall = CreateDefaultSubobject(TEXT("MazeWall"));
RootComponent = MazeWall;
MazeWall->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);
MazeWall->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Block);
}
void AMazeWall::BeginPlay()
{
Super::BeginPlay();
}
void AMazeWall::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
清单 1-2
MazeWall.cpp
```



#### 配置玩家碰撞

现在需要为玩家角色设置碰撞参数，使其能够与迷宫墙壁发生碰撞。

清单 1-3 定义了虚幻引擎中的玩家角色。以下是其组件和功能的详细说明：

*   **PlayerCharacter 类**：该类定义了一个代表游戏中玩家角色的 Actor。它继承自 ACharacter，后者提供了玩家控制角色的基本功能。

*   **BeginPlay 函数**：该函数在游戏开始或玩家角色生成时被调用，用于执行 Actor 开始游戏时所需的初始化任务。

*   **Tick 函数**：Tick 函数在游戏运行期间每帧都会被调用，用于更新 Actor 的状态。不过在本示例中，它继承了父类的默认行为。

*   **PlayerCapsule**：这是一个私有成员，是指向 UCapsuleComponent 的指针，用于定义玩家角色的碰撞形状。胶囊体形状常用于玩家角色与环境进行碰撞处理。

```
#pragma once
class UCapsuleComponent;
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "PlayerCharacter.generated.h"
UCLASS()
class MYGAME_API APlayerCharacter : public ACharacter
{
GENERATED_BODY()
public:
APlayerCharacter();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UCapsuleComponent* PlayerCapsule;
};
清单 1-3
PlayerCharacter.h
```

清单 1-4 中 APlayerCharacter 类的实现细节如下：

*   **CreateDefaultSubobject**：该函数创建一个名为 PlayerCapsule 的 UCapsuleComponent 实例，用于定义玩家的碰撞形状，并将其设置为玩家角色的根组件。

*   **SetCollisionEnabled**：此方法为 PlayerCapsule 组件启用碰撞检测和物理响应，使玩家角色能够基于物理模拟与游戏世界进行交互。

*   **SetCollisionResponseToAllChannels**：通过将碰撞响应设置为 ECR_Block，玩家角色将阻挡所有碰撞通道。这确保了玩家角色无法穿过障碍物，例如迷宫墙壁。

```
#include "PlayerCharacter.h"
#include "Components/CapsuleComponent.h"
APlayerCharacter::APlayerCharacter()
{
PrimaryActorTick.bCanEverTick = true;
PlayerCapsule = CreateDefaultSubobject(TEXT("PlayerCapsule"));
RootComponent = PlayerCapsule;
PlayerCapsule->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);
PlayerCapsule->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Block);
}
void APlayerCharacter::BeginPlay()
{
Super::BeginPlay();
}
void APlayerCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
清单 1-4
PlayerCharacter.cpp
```

### 实现移动限制

虚幻引擎会自动处理碰撞响应，当玩家角色与迷宫墙壁碰撞时，会限制其移动。这确保了在游戏环境中实现逼真的导航。

#### 高级阻挡移动

为了创造更具交互性的体验，例如门和开关，我们可以添加触发体积（清单 1-5 和 1-6）。ADoorTrigger 类旨在处理与触发体积的交互，该触发体积可以激活或停用门或类似机制。以下是其组件和功能的详细说明：

*   **DoorTrigger 类**：该类代表一个 Actor，它利用触发体积来检测其他 Actor 何时进入或离开其定义的区域。这通常用于创建交互式元素，例如响应玩家动作的门。

*   **BeginPlay 函数**：该函数在游戏开始或 ADoorTrigger Actor 生成时被调用，用于设置 Actor 所需的任何初始状态或配置。

*   **Tick 函数**：该函数在游戏运行期间每帧都会被调用，用于在需要时更新 Actor 的状态。不过在本例中，它可能继承默认行为或保持未实现状态。

*   **DoorTrigger**：这是一个私有成员，是指向 ATriggerVolume 的指针，用于定义发生交互的区域。该触发体积检测其他 Actor 何时进入或离开其边界。

*   **OnOverlapBegin 函数**：该函数是一个回调函数，当另一个 Actor 开始与触发体积重叠时被触发。它可用于实现开门或激活其他交互元素的逻辑。

*   **OnOverlapEnd 函数**：该函数在 Actor 停止与触发体积重叠时被调用。它可用于实现关门或停用交互元素的逻辑。

```
#pragma once
class ATriggerVolume;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "DoorTrigger.generated.h"
UCLASS()
class MYGAME_API ADoorTrigger : public AActor
{
GENERATED_BODY()
public:
ADoorTrigger();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
ATriggerVolume* DoorTrigger;
UFUNCTION()
void OnBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
UFUNCTION()
void OnEndOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex);
};
清单 1-5
DoorTrigger.h
```

以下方法和函数对于在虚幻引擎中设置和管理 ADoorTrigger 类的行为至关重要：

*   **CreateDefaultSubobject**：该函数初始化一个名为 DoorTrigger 的新 ATriggerVolume 组件，该组件作为检测重叠的触发区域。此组件被设置为 Actor 的根，确保它是与游戏世界交互的主要元素。

*   **AddDynamic**：AddDynamic 是虚幻引擎中用于将委托绑定到事件的函数。它允许你将一个事件（如重叠事件）与一个特定的函数关联起来，当该事件被触发时，该函数将被调用。

```
#include "DoorTrigger.h"
#include "Engine/TriggerVolume.h"
#include "Components/BoxComponent.h"
ADoorTrigger::ADoorTrigger()
{
PrimaryActorTick.bCanEverTick = true;
DoorTrigger = CreateDefaultSubobject(TEXT("DoorTrigger"));
RootComponent = DoorTrigger;
DoorTrigger->OnActorBeginOverlap.AddDynamic(this, &ADoorTrigger::OnOverlapBegin);
DoorTrigger->OnActorEndOverlap.AddDynamic(this, &ADoorTrigger::OnOverlapEnd);
}
void ADoorTrigger::OnOverlapBegin(AActor* OverlappedActor, AActor* OtherActor)
{
// 在此处实现开门逻辑
}
void ADoorTrigger::OnOverlapEnd(AActor* OverlappedActor, AActor* OtherActor)
{
// 在此处实现关门逻辑
}
清单 1-6
DoorTrigger.cpp
```

本节探讨了游戏开发中阻挡移动机制的基础知识。从理解基本碰撞概念到实现交互式障碍物等高级技术，你已经深入了解了碰撞如何驱动游戏环境中的逼真交互。

在下一节中，我们将深入探讨触发事件，探索游戏对象之间的交互如何动态影响游戏玩法。

## 触发事件

触发事件涉及对游戏中特定条件或动作做出响应的机制。这些事件可以包括开门、激活陷阱等，为游戏玩法增添动态元素。

### 基本用法

当玩家角色或物体与游戏世界中指定的触发体积或对象交互时，就会发生触发事件。这些交互通常会引发游戏环境的变化或触发预定义的动作。



### 高级技巧

这些技巧专注于添加可交互的障碍物以及能对玩家动作做出反应的动态事件。例如，你可以实现一个墙面奔跑检测系统，当玩家到达特定墙面时，触发墙面奔跑动画和移动序列。此外，战斗命中事件可用于在拳击命中或角色受到攻击时触发伤害效果或视觉提示。当玩家角色接触到某些表面时，攀爬触发器也可用于启动特定的攀爬动画或行为。

### 实际应用

触发事件是交互式游戏设计的基石，为游戏玩法增添了深度和参与感。它们允许游戏开发者创建动态且响应迅速的环境，以对玩家的动作和决策做出反应。通过集成触发机制，你可以通过以下几种方式增强游戏体验：

*   创建交互式元素，如门、开关和陷阱
*   设计需要玩家互动才能推进的谜题和挑战
*   根据玩家的决策或游戏状态变化实现动态游戏事件
*   通过模拟游戏世界中的因果关系来增强沉浸感

### 算法概述

理解如何有效实现触发器需要一套系统的方法：

1.  **事件初始化**：首先在游戏场景中设置触发体积或触发对象。这些组件对于检测玩家何时与特定区域或对象交互至关重要。
2.  **事件检测**：持续监控玩家与触发对象之间的交互。这涉及检查指示玩家已与触发器交互的重叠或碰撞事件。
3.  **事件处理**：根据触发的事件执行预定义的动作或更改。这可能包括开门、改变游戏状态或影响游戏玩法的其他动作。
4.  **序列处理**：管理事件序列和依赖关系，以确保连贯的游戏进程。正确的序列化确保事件逻辑地展开，并且游戏状态变化得以平滑处理。

### 代码审查

`ATriggerVolume` 类定义了游戏世界中的一个区域，当玩家或其他参与者与其交互时会触发事件。它处理触发体积的初始化，并管理当参与者与其重叠时发生的事件。

以下是对代码及其在清单 1-7 中功能的详细分解：

*   **TriggerVolume 类**：此类代表游戏世界中的一个触发体积。它派生自 `AActor`，允许其被放置在关卡中并与其他参与者交互。
*   **BeginPlay 函数**：此函数在游戏开始或参与者生成时被调用。它用于特定于触发体积的任何初始化，确保所有必要的设置在游戏开始时完成。
*   **Tick 函数**：`Tick` 函数每帧被调用。虽然在此实现中它不执行任何操作，但它可用于未来的更新或与触发体积相关的持续检查。
*   **TriggerBox 属性**：这是一个 `UBoxComponent`，定义了触发体积的物理边界。它用于检测与其他参与者的重叠。
*   **OnOverlapBegin 和 OnOverlapEnd 函数**：这些是回调函数，处理当参与者开始或结束与触发体积重叠时的事件。它们可用于触发特定动作，例如开门或激活陷阱。

```
#pragma once
class ATriggerVolume
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TriggerVolume.generated.h"
UCLASS()
class MYGAME_API ATriggerVolume : public AActor
{
GENERATED_BODY()
public:
ATriggerVolume();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UBoxComponent* TriggerBox;
UFUNCTION()
void OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);
UFUNCTION()
void OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);
};
Listing 1-7
TriggerVolume.h
```

清单 1-8 突出了此代码中最重要的部分，包括 `CreateDefaultSubobject`、`SetCollisionEnabled`、`OnComponentBeginOverlap`、`OnComponentEndOverlap`、`OnOverlapBegin` 和 `OnOverlapEnd`。

*   **构造函数初始化**：`CreateDefaultSubobject` 函数创建一个名为 `TriggerBox` 的 `UBoxComponent`。此组件充当触发体积的碰撞边界。`PrimaryActorTick.bCanEverTick` 属性被设置为 `true`，以确保每帧都调用 `Tick` 函数。
*   **碰撞设置**：`SetCollisionEnabled` 方法被设置为 `ECollisionEnabled::QueryOnly`，这意味着该组件将检测重叠，但不参与物理碰撞。`SetCollisionResponseToAllChannels` 被设置为 `ECollisionResponse::ECR_Overlap`，意味着触发盒将生成与所有通道的重叠事件。
*   **事件绑定**：`OnComponentBeginOverlap` 和 `OnComponentEndOverlap` 方法分别绑定到 `OnOverlapBegin` 和 `OnOverlapEnd` 函数。此绑定允许触发体积通过执行指定的逻辑来响应重叠事件。
*   **重叠处理程序**：`OnOverlapBegin` 和 `OnOverlapEnd` 是占位函数，你可以在其中实现当参与者进入或离开触发体积时的特定逻辑。这可能包括诸如开门、激活陷阱或其他游戏特定事件等动作。

```
#include "TriggerVolume.h"
#include "Components/BoxComponent.h"
ATriggerVolume::ATriggerVolume()
{
PrimaryActorTick.bCanEverTick = true;
TriggerBox = CreateDefaultSubobject(TEXT("TriggerBox"));
RootComponent = TriggerBox;
TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Overlap);
TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &ThisClass::OnOverlapBegin);
TriggerBox->OnComponentEndOverlap.AddDynamic(this, & ThisClass::OnOverlapEnd);
}
void ATriggerVolume::BeginPlay()
{
Super::BeginPlay();
}
void ATriggerVolume::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ATriggerVolume::OnOverlapBegin(AActor* OverlappedActor, AActor* OtherActor)
{
// 在此处实现事件逻辑（例如，开门、激活陷阱）
}
void ATriggerVolume::OnOverlapEnd(AActor* OverlappedActor, AActor* OtherActor)
{
// 在此处实现事件重置逻辑（如果需要）
}
Listing 1-8
TriggerVolume.cpp
```



### 处理交互元素

游戏中的交互元素为玩家提供了与各种对象和机制互动的方式。这些对象可以包括开关、杠杆或任何对玩家动作做出响应的元素。以下是对 `AInteractiveObject` 类及其实现的详细说明。

`AInteractiveObject` 类旨在表示游戏世界中的交互元素。以下是其组件和功能的详细分解：

*   **InteractiveObject 类**：此类继承自 `AActor`，代表玩家可以与之交互的对象。它构成了诸如开关和杠杆等可被激活或停用的对象的基础。

*   **ObjectMesh 属性**：此属性是一个 `UStaticMeshComponent`，提供交互对象的视觉表示。它是根组件，意味着它构成了游戏世界中该 Actor 的基础。

*   **bIsActive 属性**：此布尔标志指示对象当前是否处于活动状态。它有助于管理对象的状态，并决定是否应执行特定操作。

*   **Interact 函数**：此函数处理与对象的交互。它在活动与非活动状态之间切换对象的状态，并根据当前状态执行相应的逻辑。

```
#pragma once
class UStaticMeshComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "InteractiveObject.generated.h"
UCLASS()
class MYGAME_API AInteractiveObject : public AActor
{
GENERATED_BODY()
public:
AInteractiveObject();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere, EditDefaultsOnly, Category = "Interactive Object")
UStaticMeshComponent* ObjectMesh;
bool bIsActive;
UFUNCTION()
void Interact();
};
Listing 1-9
InteractiveObject.h
```

提供的代码概述了游戏中交互对象的实现。以下是关键组件的详细说明：

*   **构造函数初始化**：`CreateDefaultSubobject` 函数创建交互对象的视觉组件，而 `PrimaryActorTick.bCanEverTick` 确保每帧都会调用 `Tick` 函数。

*   **状态管理**：`bIsActive` 标志跟踪对象的状态，确定其当前是否处于活动状态。此标志对于切换对象行为至关重要。

*   **交互逻辑**：`Interact` 函数定义了对象如何响应玩家交互。它切换对象的状态，并根据对象是被激活还是停用来执行特定逻辑。

```
#include "InteractiveObject.h"
#include "Components/StaticMeshComponent.h"
AInteractiveObject::AInteractiveObject()
{
PrimaryActorTick.bCanEverTick = true;
ObjectMesh = CreateDefaultSubobject(TEXT("ObjectMesh"));
RootComponent = ObjectMesh;
bIsActive = false;
}
void AInteractiveObject::BeginPlay()
{
Super::BeginPlay();
}
void AInteractiveObject::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AInteractiveObject::Interact()
{
// 如果对象已激活，则停用它并退出函数
if (bIsActive)
{
bIsActive = false;  // 停用对象（例如，关闭门，禁用陷阱）
return;  // 退出，因为无需进一步操作
}
// 如果对象未激活，则激活它
bIsActive = true;  // 激活对象（例如，打开门，触发陷阱）
// 在此处实现激活逻辑
}
Listing 1-10
InteractiveObject.cpp
```

### 实现动态事件

Unreal Engine 管理动态事件的能力使得创建复杂且引人入胜的游戏场景成为可能。通过使用事件序列，你可以编排基于特定触发器和条件而演变的动作和响应，从而增强游戏的交互性和沉浸感。`UEventChain` 类为管理此类动态事件提供了强大的机制。

#### 高级事件序列

`UEventChain` 类有助于创建和管理依赖于特定条件或触发器的事件序列。此类对于编排复杂的事件链至关重要，允许实现高级游戏场景。

`UEventChain` 类旨在管理事件序列，每个事件都可以在特定的延迟后触发。以下是其组件的详细分解：

*   **EventChain 类**：此类扩展了 `UObject` 并管理一系列事件。它通过使用计时器和委托来编排复杂的事件链。

*   **StartEventChain 函数**：此函数启动事件序列，从 `EventSequence` 数组中的第一个事件开始。它确保在调用时序列开始执行。

*   **AddEvent 函数**：此函数向序列中添加一个新事件。每个事件都与一个时间延迟和一个委托函数相关联，当事件被触发时执行该委托函数。

*   **EventTimerHandle**：一个 `FTimerHandle` 用于管理和跟踪事件的计时。它确保事件在适当的时间执行。

*   **EventSequence 数组**：此数组保存序列中每个事件的委托。它允许动态调度和执行事件。

*   **ExecuteEvent 函数**：此函数执行当前事件，并根据指定的延迟调度下一个事件。它使用计时器管理器来处理事件的计时和排序。

```
#pragma once
#include "CoreMinimal.h"
#include "UObject/NoExportTypes.h"
#include "EventChain.generated.h"
/**
*
*/
UCLASS()
class MYGAME_API UEventChain : public UObject
{
GENERATED_BODY()
public:
UEventChain();
void StartEventChain();
void AddEvent(float TimeDelay, FTimerDelegate TimerDelegate);
private:
FTimerHandle EventTimerHandle;
TArray> EventSequence;
void ExecuteEvent(int32 EventIndex);
};
Listing 1-11
EventChain.h
```

`UEventChain` 类的代码实现展示了带有延迟的事件序列的管理。以下是代码工作原理的分解：

*   **构造函数初始化**：默认构造函数初始化 `UEventChain` 实例，但在此情况下不需要特定的初始化。

*   **ExecuteEvent 函数**：此函数执行给定索引处的事件，并根据延迟调度下一个事件。lambda 函数用于捕获当前事件索引，并确保事件按顺序执行。

```
#include "EventChain.h"
#include "Engine/World.h"
UEventChain::UEventChain()
{
}
void UEventChain::StartEventChain()
{
if (EventSequence.Num() > 0)
{
ExecuteEvent(0);
}
}
void UEventChain::AddEvent(float TimeDelay, FTimerDelegate TimerDelegate)
{
// 将包含 TimeDelay 和 TimerDelegate 的元组添加到 EventSequence
EventSequence.Add({ TimeDelay, TimerDelegate });
}
void UEventChain::ExecuteEvent(int32 EventIndex)
{
if (EventIndex GetTimerManager().SetTimer(EventTimerHandle, [this, EventIndex]()
{
ExecuteEvent(EventIndex);
}, NextDelay, false);
}
}
}
Listing 1-12
EventChain.cpp
```

本节探讨了游戏开发中触发事件的机制，从基本的事件检测到高级事件序列。你已经深入了解了这些机制如何在游戏环境中创建交互式和动态的游戏体验。

在下一节中，我们将深入探讨交互检测。该主题将涵盖如何有效地检测和管理玩家与各种游戏元素的交互。

## 交互检测

游戏开发中的交互检测指的是识别玩家何时以及如何与游戏世界中的对象进行交互。这种机制能够实现对玩家动作的动态响应，例如拾取物品、开门或触发对话。

想象一下，你的角色走近一个宝箱。交互检测允许游戏识别这种接近，并触发一个事件，宝箱打开，露出其中的物品。



### 基本用法

当玩家在可交互物体附近执行操作（如按下按钮）时，便会触发交互检测。系统会检查玩家是否处于指定范围内或满足特定条件，以触发交互。

这一基础应用有助于定义游戏如何响应玩家操作，确保可交互物体能做出恰当反应。

### 高级技巧

高级技巧涉及复杂的交互系统，需要满足多个条件才能触发交互。这些系统可包含上下文相关交互，即玩家的操作会根据情境或物体而变化。

例如，按下同一个按钮，若玩家靠近门则开门，若玩家注视物品则拾取物品。

### 实际应用

交互检测在以下方面至关重要：

*   实现玩家与物体的交互
*   促进对话系统与 NPC 交互
*   管理物品栏系统与物品拾取
*   通过交互元素增强环境叙事

### 算法概述

让我们直观了解交互检测所使用的算法：

1.  **初始化**：在游戏场景中设置可交互物体并定义其属性。
2.  **条件监控**：持续监控玩家操作及其与可交互物体的距离。
3.  **交互检测**：检查交互条件是否满足（例如，玩家靠近并按下按钮）。
4.  **事件激活**：在成功检测到交互后，执行预定义的操作或状态变更。

该算法构成了在虚幻引擎中实现交互检测机制的基础。

### 代码审查

虚幻引擎中的 `InteractiveObject` 类定义了玩家可在游戏世界中交互的物体。这包括管理初始化、条件检查和交互处理。以下章节将分解 `InteractiveObject` 类，全面审视其组件与功能。

该头文件定义了 `AInteractiveObject` 类，它继承自 `AActor`，因此成为游戏世界的一部分并允许与之交互。

*   **InteractiveObject 类**：此类代表游戏中可交互的物体。它继承自 `AActor`，意味着它是一个具有物理存在和行为能力的游戏实体。

*   **AInteractiveObject 构造函数**：构造函数设置默认值并初始化物体的组件。它通过创建静态网格体组件并设置交互的初始状态，为物体在游戏中使用做好准备。

*   **OnInteract 函数**：此函数用于处理与物体的交互。交互逻辑的实现放置于此，当玩家与物体交互时执行。它会在执行前检查物体是否可交互。

```
class UStaticMeshComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "InteractiveObject.generated.h"
UCLASS()
class MYGAME_API AInteractiveObject : public AActor
{
GENERATED_BODY()
public:
AInteractiveObject();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
UStaticMeshComponent* ObjectMesh;
UFUNCTION()
void OnInteract();
bool bIsInteractable;
};
Listing 1-13
InteractiveObject.h
```

清单 1-14 提供了 `AInteractiveObject` 类的功能实现，详细说明了其在游戏过程中的行为。以下是主要组件：

*   **CreateDefaultSubobject**：此函数创建 `UStaticMeshComponent` 的实例，该组件代表可交互物体的视觉部分。此组件被设置为根组件，确保它是渲染和处理碰撞的主要组件。

*   **PrimaryActorTick.bCanEverTick**：此行代码使物体能够每帧接收更新，允许其在游戏过程中持续执行任务或检查。

*   **ObjectMesh 初始化**：`ObjectMesh` 被分配给根组件，确保它是 Actor 的主要部分，并在游戏世界中可见。

*   **bIsInteractable 初始化**：此布尔标志默认设置为 true，表示该物体可交互。它允许动态更改物体的交互状态。

*   **Interact 函数**：此函数定义了玩家与物体交互时发生的事件。它会在执行交互逻辑前检查物体是否可交互。具体的交互逻辑，例如开门或触发陷阱，将在此处实现。

```
#include "InteractiveObject.h"
#include "Components/StaticMeshComponent.h"
AInteractiveObject::AInteractiveObject()
{
PrimaryActorTick.bCanEverTick = true;
ObjectMesh = CreateDefaultSubobject(TEXT("ObjectMesh"));
RootComponent = ObjectMesh;
bIsInteractable = true;
}
void AInteractiveObject::OnInteract()
{
if (bIsInteractable)
{
// Implement interaction logic here
}
}
Listing 1-14
InteractiveObject.cpp
```



### 处理玩家交互

`PlayerCharacter` 类旨在管理玩家与游戏中可交互对象的交互。它包含设置输入绑定、检测可交互对象以及处理玩家交互输入等功能。

在清单 1-15 中，头文件概述了继承自 `ACharacter` 类的 `APlayerCharacter` 类。该类负责处理玩家操作，例如与游戏世界中的对象进行交互。它由以下组件组成：

*   **PlayerCharacter 类**：此类代表游戏中的玩家角色。它管理玩家特有的操作，包括与对象交互和处理输入。

*   **APlayerCharacter 构造函数**：构造函数初始化玩家角色，通过将 `PrimaryActorTick.bCanEverTick` 设置为 `true`，使其能够每帧接收更新。

*   **BeginPlay 函数**：此函数在游戏开始或玩家角色生成时调用。它用于设置输入绑定。具体来说，它将“Interact”操作绑定到 `OnInteract` 函数，允许玩家使用指定的输入（例如按键）执行交互。

*   **Tick 函数**：此函数每帧调用，使角色能够持续检测可交互对象。它还确保每帧都执行 `CheckForInteractableObjects` 函数，以检测附近的交互元素。

*   **OnInteract 函数**：此函数旨在处理玩家的交互输入。当玩家触发交互操作（例如，通过按键）时，将调用此函数来执行交互逻辑。

*   **CheckForInteractableObjects 函数**：此函数旨在检测玩家附近的可交互对象。它将用于确定玩家可以与哪些对象进行交互，可能涉及碰撞检测或距离检查。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "PlayerCharacter.generated.h"
UCLASS()
class MYGAME_API APlayerCharacter : public ACharacter
{
GENERATED_BODY()
public:
APlayerCharacter();
protected:
virtual void BeginPlay() override;
virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;
public:
virtual void Tick(float DeltaTime) override;
private:
UFUNCTION()
void OnInteract();
void CheckForInteractableObjects();
};
清单 1-15
PlayerCharacter.h (APlayerCharacter 类)
```

此实现文件提供了 `APlayerCharacter` 类的实际功能，详细说明了它如何处理玩家交互以及检测附近的可交互对象：

*   **PrimaryActorTick.bCanEverTick**：此行确保玩家角色每帧更新，使其能够持续执行操作和检查。

*   **定时器设置**：`SetTimer(InteractionTimerHandle, this, &APlayerCharacter::CheckForInteractableObjects, 1.0f, true)` 将每隔一秒调用一次 `CheckForInteractableObjects`。`true` 参数使其成为一个重复定时器。

*   **OnInteract 函数**：此函数是交互逻辑的占位符。当玩家发起交互时，将调用此函数来执行任何相关操作（例如，开门、拾取物品）。

*   **CheckForInteractableObjects 函数**：此函数旨在检查附近的可交互对象。实际实现将包含通过碰撞检测或在一定范围内检测对象的逻辑，如果玩家足够接近，则允许他们与之交互。

```
#include "PlayerCharacter.h"
#include "InteractiveObject.h"
#include "GameFramework/PlayerController.h"
#include "Components/InputComponent.h"
APlayerCharacter::APlayerCharacter()
{
PrimaryActorTick.bCanEverTick = true;
}
void APlayerCharacter::BeginPlay()
{
Super::BeginPlay();
InputComponent->BindAction("Interact", IE_Pressed, this, &APlayerCharacter::OnInteract);
}
void APlayerCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
CheckForInteractableObjects();
}
void APlayerCharacter::OnInteract()
{
// 在此处实现交互逻辑
}
void APlayerCharacter::CheckForInteractableObjects()
{
// 在此处实现检测附近可交互对象的逻辑
}
void APlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
Super::SetupPlayerInputComponent(PlayerInputComponent);
// 将 "Interact" 操作绑定到 OnInteract 方法
PlayerInputComponent->BindAction("Interact", IE_Pressed, this, &APlayerCharacter::OnInteract);
}
清单 1-16
PlayerCharacter.cpp (APlayerCharacter 类)
```

### 实现交互响应

在虚幻引擎中，交互可以触发一系列响应，从动画和 UI 更新到游戏状态的修改。本节将探讨用于管理复杂交互的高级系统，这些交互需要响应多种条件和上下文相关的场景。

#### 高级交互系统

`ComplexInteractionSystem` 类旨在管理复杂的交互场景，处理依赖于各种条件和上下文的交互。此类提供了一种在游戏中设置和管理交互的方法。

此头文件定义了继承自 `UObject` 的 `UComplexInteractionSystem` 类。它用于管理游戏世界中的复杂交互。

*   **ComplexInteractionSystem 类**：此类负责管理游戏中的复杂交互系统。它跟踪可交互对象及其交互状态，促进上下文相关的交互。

*   **UComplexInteractionSystem 构造函数**：构造函数初始化交互系统。它设置内部数据结构以管理可交互对象及其状态。

*   **AddInteractiveObject 函数**：此方法允许您向交互系统添加可交互对象。通过维护这些对象的列表（`InteractiveObjects`），系统可以管理并处理每个对象的交互。

*   **HandleInteraction 函数**：此函数旨在根据指定的交互类型来处理交互。它使用一个映射（`InteractionStates`）来管理和检查与不同交互类型关联的状态。

### 使用案例

*   **开门**：当玩家与门交互时（由接近触发），交互可以触发开门动画并播放音效。

*   **拾取物品**：当玩家与物品（例如钥匙或生命药水）交互时，该物品会被添加到玩家的库存中，并在 UI 中显示一条消息以通知玩家拾取成功。

*   **开始任务**：当玩家与非玩家角色（NPC）交互时，交互可以触发任务的开始，更新任务日志并显示相关的对话选项。



### 交互类型演示

*   **InteractionType::Activate**：用于与旨在被激活的物体进行交互，例如按钮、杠杆或门。例如，`InteractionType::Activate` 可以触发门的开启或陷阱的激活。

*   **InteractionType::PickUp**：用于玩家可以拾取或添加到背包中的物品。例如，当玩家从环境中拾取生命药水或武器时，可以使用 `InteractionType::PickUp`。

*   **InteractionType::Talk**：用于与 NPC 进行对话。例如，`InteractionType::Talk` 会触发与 NPC 的对话序列，可能触发一个任务或揭示故事元素。

```
#pragma once
#include "CoreMinimal.h"
#include "UObject/NoExportTypes.h"
#include "ComplexInteractionSystem.generated.h"
UCLASS()
class MYGAME_API UComplexInteractionSystem : public UObject
{
GENERATED_BODY()
public:
UComplexInteractionSystem();
void AddInteractiveObject(AInteractiveObject* InteractiveObject);
void HandleInteraction(FString InteractionType);
private:
TArray InteractiveObjects;
TMap InteractionStates;
};
Listing 1-17
ComplexInteractionSystem.h
```

该实现文件提供了 `UComplexInteractionSystem` 类的功能细节，定义了它如何管理交互和交互对象：

*   **UComplexInteractionSystem 构造函数**：构造函数确保交互系统被正确初始化。在此阶段，除了基本设置外，没有定义特定的功能。

*   **AddInteractiveObject 函数**：此方法将一个 `AInteractiveObject` 添加到 `InteractiveObjects` 数组中。这使得交互系统能够追踪游戏中的所有交互对象，从而处理与这些对象相关的交互。

```
#include "ComplexInteractionSystem.h"
#include "InteractiveObject.h"
UComplexInteractionSystem::UComplexInteractionSystem()
{
}
void UComplexInteractionSystem::AddInteractiveObject(AInteractiveObject* InteractiveObject)
{
InteractiveObjects.Add(InteractiveObject);
}
void UComplexInteractionSystem::HandleInteraction(FString InteractionType)
{
// Implement interaction handling logic here
}
Listing 1-18
ComplexInteractionSystem.cpp
```

本节探讨了游戏开发中交互检测的机制。从理解基本交互概念到实现复杂交互系统等高级技术，您已经深入了解了交互如何创造引人入胜且动态的游戏体验。

在下一节中，我们将深入探讨物理反应。在这里，我们将研究如何在游戏中模拟物理交互和反应，通过应用物理力和响应来增加游戏的真实感和深度。

## 物理反应

游戏开发中的物理反应指的是物体如何响应游戏世界中的物理交互和力。这些机制确保了物体在碰撞、下落或相互交互时，能够遵循物理定律，表现出逼真的行为。

想象一个游戏，角色向一堆板条箱扔石头。物理反应处理了石头如何撞击板条箱，使其逼真地倒塌。

### 基本用法

基本的物理反应涉及设置具有物理属性的物体，例如质量、摩擦力和恢复系数。这些属性决定了物体在施加力时如何移动和交互。这种基本应用允许开发者模拟游戏物体的逼真行为，从而增强沉浸感。

### 高级技术

高级技术包括模拟复杂的交互，例如布娃娃物理（角色身体对碰撞做出动态反应）或软体物理（物体在撞击时变形）。

例如，当一个角色被爆炸击倒时，布娃娃物理使跌倒看起来非常逼真，因为四肢会自然地响应各种力。

### 实际应用

物理反应对于以下方面至关重要：

*   模拟逼真的物体行为和交互
*   通过动态环境反应增强游戏玩法
*   创建可信的角色运动和响应
*   实现可破坏的环境和物体

### 算法概述

让我们可视化用于物理反应的算法：

1.  **初始化**：在游戏场景中设置具有物理属性的物体。
2.  **施加力**：根据玩家动作或环境因素对物体施加力。
3.  **碰撞检测**：持续检查物体之间的碰撞。
4.  **物理计算**：根据物理属性和施加的力计算产生的运动和反应。
5.  **视觉更新**：更新物体的视觉表现以反映其物理状态。

该算法构成了在虚幻引擎中实现物理反应机制的基础。

### 代码审查

`PhysicalObject` 类演示了如何在游戏环境中定义和管理物理对象。这涉及处理初始化、施加力和管理碰撞响应。

该类表示一个具有物理属性和行为的对象，包括物理模拟和碰撞处理。

*   **APhysicalObject 类**：定义一个具有物理属性的对象。它管理与物理模拟相关的初始化和设置。
*   **BeginPlay 函数**：在游戏开始时调用，初始化物理对象。
*   **Tick 函数**：每帧更新对象的状态。
*   **ObjectMesh**：一个 `UStaticMeshComponent`，表示对象的视觉和物理表现。
*   **PhysicsConstraint**：用于定义和管理对象物理约束的组件。

```
#pragma once
class UStaticMeshComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "PhysicalObject.generated.h"
UCLASS()
class MYGAME_API APhysicalObject : public AActor
{
GENERATED_BODY()
public:
APhysicalObject();
private:
UPROPERTY(VisibleAnywhere)
UStaticMeshComponent* ObjectMesh;
UPROPERTY(VisibleAnywhere)
UPhysicsConstraintComponent* PhysicsConstraint;
};
Listing 1-19
PhysicalObject.h
```

此设置确保 `PhysicalObject` 已完全准备好与游戏世界进行交互，能够有效地响应力和碰撞。

*   **APhysicalObject 构造函数**：初始化对象，设置物理模拟和碰撞检测。
*   **SetSimulatePhysics**：为对象网格启用物理模拟，使其能够对物理力做出反应。
*   **SetCollisionEnabled**：启用碰撞检测和物理响应。

```
#include "PhysicalObject.h"
#include "Components/StaticMeshComponent.h"
#include "PhysicsEngine/PhysicsConstraintComponent.h"
APhysicalObject::APhysicalObject()
{
PrimaryActorTick.bCanEverTick = true;
ObjectMesh = CreateDefaultSubobject(TEXT("ObjectMesh"));
RootComponent = ObjectMesh;
PhysicsConstraint = CreateDefaultSubobject(TEXT("PhysicsConstraint"));
PhysicsConstraint->SetupAttachment(RootComponent);
ObjectMesh->SetSimulatePhysics(true);
ObjectMesh->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);
}
void APhysicalObject::BeginPlay()
{
Super::BeginPlay();
}
void APhysicalObject::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
Listing 1-20
PhysicalObject.cpp (PhysicalObject Class)
```



### 施加力

`ApplyForce` 函数允许你根据交互或环境变化施加力，从而动态影响游戏世界中的物理对象。该函数在施加力之前会检查对象是否正在模拟物理，确保只有合适的对象对此类交互做出响应。

此外，你可以将力的方向视为动态的——通常，力可以沿着对象的前向向量（即其朝向）或法线方向施加。这让你在定义力如何影响对象时具有灵活性，例如将其向前推动或根据外部刺激施加力。

此函数对于创建响应式和交互式环境至关重要，在这种环境中，对象会以逼真的方式对玩家操作或环境刺激做出反应。

*   **ApplyForce 函数**：如果对象正在模拟物理，则对其施加指定的力

```
void APhysicalObject::ApplyForce(FVector Force)
{
// 确保启用了物理模拟
if (ObjectMesh && ObjectMesh->IsSimulatingPhysics())
{
// 可选：根据方向（前向、法线等）调整力
// 基于前向向量施加力的示例：
FVector ForceDirection = ObjectMesh->GetForwardVector();
// 在选定方向施加力，你可以根据需要缩放它
ObjectMesh->AddForce(ForceDirection * Force.Size()); // 沿前向向量方向施加缩放后的力
}
}
清单 1-21
PhysicalObject.cpp (ApplyForce 函数)
```

### 处理碰撞

`NotifyHit` 函数用于管理对象与游戏世界中其他对象碰撞时的行为。通过在此函数中实现自定义逻辑，你可以定制对碰撞的反应，例如触发效果或改变对象状态。

此函数使你能够定义对象在碰撞时的交互方式，有助于打造更沉浸、更动态的游戏体验。

*   **NotifyHit 函数**：当对象与另一个对象碰撞时调用，允许自定义碰撞反应逻辑

```
void APhysicalObject::NotifyHit(
class UPrimitiveComponent* MyComp,
AActor* Other,
class UPrimitiveComponent* OtherComp,
bool bSelfMoved,
FVector HitLocation,
FVector HitNormal,
FVector NormalImpulse,
const FHitResult& Hit)
{
// 检查对象是否处于可以对碰撞做出反应的状态
if (bCanReactToCollision)
{
// 基于自定义逻辑触发碰撞反应
// 例如，对特定对象或碰撞类型做出反应
if (Other && Other->IsA(APlayerCharacter::StaticClass()))
{
// 处理玩家与对象的交互
// 示例：施加伤害、触发事件等
HandlePlayerCollision(Other);
}
// 可选：在短暂延迟后重置标志以防止多次反应
// 这可以通过计时器或简单的标志操作来实现
bCanReactToCollision = false;
// 示例冷却时间（5 秒冷却，可自定义）
GetWorld()->GetTimerManager().SetTimer(CollisionCooldownTimerHandle, this, &APhysicalObject::ResetCollisionFlag, 5.f, false);
}
}
void APhysicalObject::ResetCollisionFlag()
{
// 冷却后再次启用碰撞反应
bCanReactToCollision = true;
}
void APhysicalObject::HandlePlayerCollision(AActor* OtherActor)
{
// 实现对象与玩家碰撞时的逻辑
// 这可能是伤害玩家、触发音效等
if (OtherActor)
{
// 示例：触发特定响应，如伤害
APlayerCharacter* Player = Cast<APlayerCharacter>(OtherActor);
if (Player)
{
// 伤害逻辑或其他交互逻辑
Player->ApplyDamage(10);
}
}
}
清单 1-22
PhysicalObject.cpp (NotifyHit 函数)
```

### 高级物理反应

在虚幻引擎中，布娃娃物理可以直接在 `ACharacter` 类中控制。通过将角色的骨骼网格设置为模拟物理并调整碰撞配置文件，角色可以动态响应物理冲击。此方法通过允许角色身体对碰撞做出自然反应来增强真实感，无需额外的类或复杂设置。

本节解释了更新后的玩家类的组件和功能：

*   **SetCollisionProfileName("Ragdoll")**：将碰撞配置文件设置为 `"Ragdoll"`，这通常是虚幻引擎中预定义的。此配置文件确保角色的网格像布娃娃一样行为，具有适当的物理和碰撞处理。

*   **SetAllBodiesBelowSimulatePhysics("root", true)**：对角色骨骼中 `"root"` 骨骼下方的所有骨骼启用物理模拟，模拟完整的布娃娃行为。

*   **DisableMovement()**：在布娃娃激活后禁用角色移动，以防止在布娃娃物理接管时玩家控制。

```
void APlayerCharacter::EnableRagdoll()
{
// 将网格的碰撞配置文件设置为 'Ragdoll'
GetMesh()->SetCollisionProfileName("Ragdoll");
// 对根骨骼下方的所有骨骼启用物理模拟
GetMesh()->SetAllBodiesBelowSimulatePhysics("root", true);
// 可选：布娃娃激活后禁用角色移动
GetCharacterMovement()->DisableMovement();
}
清单 1-23
PlayerCharacter.cpp (已更新)
```

本节探讨了游戏开发中物理反应的基础知识。我们涵盖了物理属性的基本概念、力的施加、碰撞处理以及布娃娃物理等高级技术。通过整合这些机制，你可以创建更逼真、更沉浸的游戏体验。

在下一节中，我们将深入探讨**环境效果**。我们将研究如何融入动态环境元素，以进一步增强游戏体验，并创建更具吸引力和互动性的游戏世界。

## 环境效果

游戏开发中的环境效果指的是模拟各种自然现象和环境交互，这些交互会影响游戏玩法并增强沉浸式体验。这些效果可以包括天气状况和光照变化，以及可破坏环境和动态地形变形。

想象一个游戏，角色在暴风雨中穿越森林。环境效果，如雨、风和闪电，营造出动态且沉浸的氛围。

### 基本用法

基本环境效果涉及设置模拟自然现象的静态和动态元素。这些元素可以包括雨雪等天气状况、昼夜循环等光照效果，以及可破坏物体等交互式环境组件。

这种基本应用允许开发者创建逼真且沉浸的环境，这些环境能对玩家操作做出响应，并增强整体游戏体验。

### 高级技术

高级技术包括使用粒子系统实现精细的天气效果、使用动态光照实现环境的实时变化，以及使用程序化生成创建多样且广阔的地形。

例如，程序化生成可用于创建广阔多样的森林，每次游玩都能带来独特的探索体验。此外，生成各种视觉效果，如枪口闪光、弹道轨迹和光环效果，可以增强战斗和魔法遭遇战，为游戏世界带来更多活力和沉浸感。

### 实际应用

环境效果对于以下方面至关重要：

*   创建沉浸且逼真的游戏世界
*   通过动态和交互式环境增强游戏玩法
*   模拟自然现象和环境交互
*   为游戏环境增加深度和复杂性



### 算法概述

让我们可视化用于环境效果的算法：

1.  **初始化**：使用静态和动态元素设置环境。

2.  **效果应用**：根据预设条件或玩家行为应用环境效果。

3.  **交互处理**：实现玩家与环境元素之间的交互。

4.  **视觉更新**：持续更新环境效果的视觉表现。

5.  **动态变化**：根据游戏事件或玩家行为实时调整环境效果。

该算法构成了在虚幻引擎中实现环境效果的基础。

### 代码审查

`WeatherEffect` 类旨在模拟雨、雪等环境天气效果。这包括初始化效果、在游戏环境中应用它，以及通过游戏循环管理视觉更新。

清单 1-24 解释了 `WeatherEffect` 类的以下组件和功能：

*   **WeatherEffect 类**：表示一个使用粒子系统模拟天气效果的对象
*   **UParticleSystemComponent**：管理模拟天气效果的粒子系统

```
#pragma once
class UParticleSystemComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeatherEffect.generated.h"
UCLASS()
class MYGAME_API AWeatherEffect : public AActor
{
GENERATED_BODY()
public:
AWeatherEffect();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
// 如果此属性在蓝图中设置且不在运行时设置，请使用 EditDefaultsOnly
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Weather Effects")
UParticleSystemComponent* WeatherParticleSystem;};
Listing 1-24
WeatherEffect.h
```

本节解释了 `WeatherEffect.cpp` 文件中的实现细节：

*   **AWeatherEffect 构造函数**：初始化天气效果，设置用于模拟的粒子系统
*   **BeginPlay 函数**：在游戏开始时为天气效果设置初始条件
*   **Tick 函数**：持续更新天气效果，允许在游戏过程中进行动态变化

```
#include "WeatherEffect.h"
#include "Particles/ParticleSystemComponent.h"
#include "UObject/ConstructorHelpers.h"
AWeatherEffect::AWeatherEffect()
{
PrimaryActorTick.bCanEverTick = true;
// 为天气粒子系统创建一个默认子对象
WeatherParticleSystem = CreateDefaultSubobject(TEXT("WeatherParticleSystem"));
RootComponent = WeatherParticleSystem;
// 绑定一个静态粒子系统资源（提示用于静态网格绑定）
static ConstructorHelpers::FObjectFinder ParticleAsset(TEXT("ParticleSystem'/Game/Myfiles/P_Explosion.P_Explosion'"));
if (ParticleAsset.Succeeded())
{
WeatherParticleSystem->SetTemplate(ParticleAsset.Object);  // 将粒子资源设置到组件
}
}
void AWeatherEffect::BeginPlay()
{
Super::BeginPlay();
}
void AWeatherEffect::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
Listing 1-25
WeatherEffect.cpp (WeatherEffect 类)
```

### 应用环境效果

`EffectApplication` 函数负责根据预设条件或玩家行为应用环境效果。

本节解释了 `ApplyWeatherEffect` 函数：

*   **ApplyWeatherEffect 函数**：根据指定的天气效果类型（例如，雨或雪）设置适当的粒子系统模板

```
void AWeatherEffect::ApplyWeatherEffect(FString EffectType)
{
if (EffectType == "Rain")
{
// 将雨粒子系统分配给 WeatherParticleSystem 组件
static ConstructorHelpers::FObjectFinder RainParticleAsset(TEXT("ParticleSystem'/Game/Myfiles/P_Rain.P_Rain'"));
if (RainParticleAsset.Succeeded())
{
WeatherParticleSystem->SetTemplate(RainParticleAsset.Object);
}
}
else if (EffectType == "Snow")
{
// 将雪粒子系统分配给 WeatherParticleSystem 组件
static ConstructorHelpers::FObjectFinder SnowParticleAsset(TEXT("ParticleSystem'/Game/Myfiles/P_Snow.P_Snow'"));
if (SnowParticleAsset.Succeeded())
{
WeatherParticleSystem->SetTemplate(SnowParticleAsset.Object);
}
}
}
Listing 1-26
WeatherEffect.cpp (ApplyWeatherEffect 函数)
```

### 处理交互

当玩家进入特定区域时，会调用 `OnPlayerEnter` 函数，触发天气效果（例如，雨）的应用。参见清单 1-27。

```
void AWeatherEffect::OnPlayerEnter(AActor* PlayerActor)
{
// 实现与玩家交互的逻辑
ApplyWeatherEffect("Rain");
}
Listing 1-27
WeatherEffect.cpp (用于 OnPlayerEnter 函数)
```

### 高级环境效果

`DynamicLighting` 类旨在管理游戏中的动态光照变化，例如模拟昼夜循环。它包括根据不同条件实时调整光照的方法。

本节解释了 `DynamicLighting` 头文件的组件和功能：

*   **DynamicLighting 类**：管理游戏环境中的动态光照变化
*   **UpdateLighting 函数**：根据一天中的时间调整光照设置，模拟昼夜循环

```
#pragma once
#include "CoreMinimal.h"
#include "UObject/NoExportTypes.h"
#include "DynamicLighting.generated.h"
UCLASS()
class MYGAME_API UDynamicLighting : public UObject
{
GENERATED_BODY()
public:
UDynamicLighting();
void UpdateLighting(float TimeOfDay);
};
Listing 1-28
DynamicLighting.h
```

本节解释了 `DynamicLighting.cpp` 文件中的实现细节：

*   **DynamicLighting 类**：管理游戏环境中的动态光照变化
*   **UpdateLighting 函数**：根据一天中的时间调整光照设置，在游戏中实现逼真的昼夜循环

```
#include "DynamicLighting.h"
#include "Engine/DirectionalLight.h"
UDynamicLighting::UDynamicLighting()
{
}
void UDynamicLighting::UpdateLighting(float TimeOfDay)
{
// 根据一天中的时间实现动态光照变化
if (TimeOfDay < 12.0f)
{
// 早晨光照设置
}
else
{
// 傍晚光照设置
}
}
Listing 1-29
DynamicLighting.cpp
```

本节探讨了游戏开发中环境效果的基础知识。从理解基本的天气效果到实现动态光照和程序化生成等高级技术，您已经深入了解了环境机制如何增强游戏的真实感和沉浸感。

在下一节中，我们将深入探讨命中检测。该主题涵盖了确定对象之间交互的基本过程，这对于响应式游戏玩法至关重要。我们将研究命中检测的基本和高级技术，探讨它们如何为游戏机制的准确性和深度做出贡献。

## 命中检测

游戏开发中的命中检测指的是确定对象之间何时何地发生交互的过程，通常涉及战斗或碰撞。有效的命中检测对于确保准确且响应迅速的游戏玩法至关重要，尤其是在动作类游戏中。

想象一个场景：一个角色挥剑，游戏需要判断剑是否击中了敌人。命中检测确保这些交互能够被实时且准确地检测到。

### 基本用法

基本的命中检测涉及使用包围体（如球体、盒体或胶囊体）检查对象之间的碰撞或重叠。这种技术简单高效，适用于多种类型的游戏。

这种基本应用允许开发者实现核心游戏机制，例如检测战斗中的命中或与环境的交互。



### 高级技术

高级命中检测技术包括射线投射、像素级碰撞检测和骨骼碰撞体。这些方法能提供更高的精度，并能处理复杂场景，例如检测特定身体部位的命中或在快节奏动作序列中的命中。

例如，骨骼碰撞体可用于检测角色身体不同部位的命中，从而实现更精细的伤害计算。

此外，你可以利用自定义碰撞通道来处理专门的交互。通过定义自己的碰撞通道，你可以精细调整哪些对象或角色可以相互交互，从而对命中检测和碰撞解析拥有更多控制权。这对于创建独特的游戏机制尤其有用，例如不同的伤害类型，或检测与触发器或事件等非物理对象的交互。

### 实际应用

命中检测对于以下方面至关重要：

*   实现战斗机制
*   检测碰撞与交互
*   计算伤害与效果
*   增强游戏的真实感与响应性

### 算法概述

让我们可视化用于命中检测的算法：

1.  **初始化**：设置参与命中检测的对象。
2.  **碰撞检测**：持续检查对象之间的碰撞或重叠。
3.  **命中处理**：当检测到命中时，应用适当的响应（例如，伤害、效果）。
4.  **交互处理**：根据命中类型（例如，暴击、环境交互）实现附加逻辑。
5.  **视觉更新**：更新命中的视觉表现，例如显示伤害效果或动画。

该算法构成了在虚幻引擎中实现命中检测的基础。

### 代码审查

`HitDetection` 类旨在管理命中检测逻辑，包括初始化、碰撞检测和命中处理。它利用一个球体组件来检测重叠并做出相应响应。

### 设置命中检测

`HitDetection` 类定义了一个管理游戏中命中检测的对象。它处理初始化、碰撞检测和命中事件的处理。

本节解释了 `HitDetection` 类的组件和功能：

*   **HitDetection 类**：表示一个使用球体组件管理命中检测的对象
*   **USphereComponent**：管理用于检测重叠的球体
*   **OnComponentBeginOverlap**：当有对象与球体组件重叠时触发的事件

```
#pragma once
class USphereComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "HitDetection.generated.h"
UCLASS()
class MYGAME_API AHitDetection : public AActor
{
GENERATED_BODY()
public:
AHitDetection();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
USphereComponent* HitSphere;
UFUNCTION()
void OnOverlapBegin(class UPrimitiveComponent* OverlappedComp, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
};
Listing 1-30
HitDetection.h
```

本节解释了 `HitDetection.cpp` 文件中的实现细节：

*   **AHitDetection 构造函数**：初始化命中检测组件并设置用于碰撞检测的球体
*   **BeginPlay 函数**：在游戏开始时设置命中检测的初始条件
*   **Tick 函数**：每帧持续更新命中检测逻辑
*   **OnOverlapBegin 函数**：处理当球体组件检测到重叠事件时处理命中的逻辑

```
#include "HitDetection.h"
#include "Components/SphereComponent.h"
AHitDetection::AHitDetection()
{
PrimaryActorTick.bCanEverTick = true;
HitSphere = CreateDefaultSubobject(TEXT("HitSphere"));
RootComponent = HitSphere;
HitSphere->OnComponentBeginOverlap.AddDynamic(this, &AHitDetection::OnOverlapBegin);
}
void AHitDetection::BeginPlay()
{
Super::BeginPlay();
}
void AHitDetection::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void AHitDetection::OnOverlapBegin(UPrimitiveComponent* OverlappedComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
// 如果命中已被处理，则退出函数
if (bHasHit)
{
return;
}
// 处理命中
// 在此处实现命中处理逻辑
// 将标志设置为 true 以防止重复处理同一命中
bHasHit = true;
}
Listing 1-31
HitDetection.cpp
```

### 实现命中处理

`ProcessHit` 函数负责处理命中逻辑，并对被命中的角色应用效果，例如伤害或状态效果。

本节解释了 `ProcessHit` 函数：

*   **ProcessHit 函数**：当检测到命中时，对被命中的角色应用伤害或效果

```
void AHitDetection::ProcessHit(AActor* HitActor)
{
if (HitActor)
{
// 实现向被命中角色应用伤害或效果的逻辑
}
}
Listing 1-32
HitDetection.cpp (for the ProcessHit Function)
```



### 高级命中检测技术

射线投射是一种用于精确命中检测的技术，在需要高精度的快节奏动作游戏中尤其有用。

本节将解释 `PerformRaycast` 函数：

*   **PerformRaycast 函数**：从角色的位置向前执行一次射线投射，检测沿途的所有阻挡命中。

*   **LineTraceSingleByChannel**：执行射线投射并检查沿线的碰撞，从而实现精确的命中检测。

*   **自定义碰撞通道**：将 `ECC_GameTraceChannel1` 替换为你在项目设置中定义的自定义碰撞通道。自定义碰撞通道可以精确控制射线投射与物体的交互方式。如果射线投射命中一个通道设置为“忽略”的物体，它会绕过该物体而不检测命中，这非常适合背景元素或不可交互的物体。如果响应设置为“重叠”，射线投射会检测到物体但不会阻挡或与其碰撞，非常适合触发器或非阻挡交互。如果响应设置为“阻挡”，则确保射线投射在命中自定义通道中的物体时停止，这对于屏障或墙壁非常有用。在 Actor 组件的细节面板中，你可以将碰撞预设配置为你的自定义通道，并指定它对于特定通道应执行“阻挡”、“重叠”或“忽略”操作，从而让你能够精细调整不同物体在游戏世界中的交互方式。例如，你可以设置角色的武器阻挡某些物体，同时忽略其他物体，确保动态且自定义的交互。

```
void AHitDetection::PerformRaycast()
{
FVector Start = GetActorLocation();
FVector ForwardVector = GetActorForwardVector();
FVector End = ((ForwardVector * 1000.0f) + Start);
FHitResult HitResult;
FCollisionQueryParams CollisionParams;
CollisionParams.AddIgnoredActor(this);
// 使用自定义碰撞通道以实现更精确的命中检测
// 将 ECC_MyCustomChannel 替换为你实际的自定义碰撞通道
GetWorld()->LineTraceSingleByChannel(HitResult, Start, End, ECC_MyCustomChannel, CollisionParams);
if (HitResult.bBlockingHit)
{
// 处理命中 - 在此实现与物体交互的逻辑
}
if (HitResult.bBlockingHit)
{
// 实现处理射线投射命中的逻辑
}
}
清单 1-33
HitDetection.cpp（用于 PerformRaycast 函数）
```

本节探讨了游戏开发中命中检测的基础知识。从理解基本的碰撞检测到实现像射线投射这样的高级技术，你已经深入了解了命中检测如何驱动游戏中精确且响应迅速的交互。

在下一节中，我们将探讨物品收集，这是一种通过收集各种物品来增强玩家参与度的基础游戏机制。我们将研究如何实现物品收集机制，以及它们如何有助于打造有回报的游戏体验。

## 物品收集

物品收集是许多游戏中的基础机制，它使玩家能够通过拾取物品与游戏世界进行交互。这些物品可以是简单的收藏品，如硬币和血包，也可以是更复杂的物体，如武器和强化道具。有效的物品收集机制能增强玩家的参与度并奖励探索。

想象一下，你正在设计一个寻宝游戏。玩家需要收集散落在游戏世界中的物品才能推进游戏或获得优势。物品收集机制确保了这些交互的流畅性和回报性。

### 基本用法

基本的物品收集涉及检测玩家角色何时与物品发生碰撞或交互。碰撞发生后，物品被收集，并应用任何关联效果（例如，增加玩家的分数或生命值）。

这种基本应用允许开发者实现核心游戏机制，例如奖励玩家进行探索和交互。

### 高级技术

高级物品收集技术包括库存系统、物品生成和条件收集。这些方法提供了更多的深度和复杂性，允许实现复杂的游戏场景。

例如，库存系统允许玩家策略性地管理和使用收集到的物品，而物品生成则可以根据游戏条件动态放置物品。

### 实际应用

物品收集对于以下方面至关重要：

*   实现收藏品和奖励
*   增强玩家的进度和参与度
*   促进库存管理和物品使用
*   创建动态且交互式的游戏环境

### 算法概述

让我们可视化用于物品收集的算法：

1.  **初始化**：在游戏场景中设置玩家和物品。
2.  **碰撞检测**：持续检查玩家与物品之间的碰撞或交互。
3.  **物品收集**：当检测到碰撞时，收集物品并应用任何关联效果（例如，更新库存，增加分数）。
4.  **视觉和音频反馈**：通过动画、声音或 UI 更新向玩家提供反馈。
5.  **条件收集**：为条件收集实现额外的逻辑，例如需要特定物品或条件才能收集另一个物品。

该算法构成了在虚幻引擎中实现物品收集机制的基础。



### 审查代码

`CollectibleItem` 类旨在表示游戏中的可收集物品。这包括处理其初始化、管理其视觉表示，以及检测与玩家或其他游戏元素的碰撞以完成物品收集。

本节概述了 `CollectibleItem` 类及其关键组件。

*   **CollectibleItem 类**：使用一个球体组件进行碰撞检测，以表示可收集物品。
*   **BeginPlay 函数**：在游戏开始时初始化该物品。
*   **Tick 函数**：每帧更新物品的状态。
*   **CollisionSphere**：一个 `USphereComponent`，用于检测与其他参与者（如玩家角色）的重叠事件。
*   **OnOverlapBegin 函数**：当另一个对象（如玩家）与碰撞球体重叠时触发的函数，表示物品被收集。

```
Class USphereComponent;
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "CollectibleItem.generated.h"
UCLASS()
class MYGAME_API ACollectibleItem : public AActor
{
GENERATED_BODY()
public:
ACollectibleItem();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
private:
UPROPERTY(VisibleAnywhere)
USphereComponent* CollisionSphere;
UFUNCTION()
void OnOverlapBegin(class UPrimitiveComponent* OverlappedComp, class AActor* OtherActor, class UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult);
};
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Effects")
USoundBase* CollectSound;  // 从蓝图或编辑器中分配音效
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Effects")
UParticleSystem* CollectEffect;  // 从蓝图或编辑器中分配粒子效果
Listing 1-34
CollectibleItem.h
```

本节解释了用于实现可收集物品功能的核心函数和组件。

*   **ACollectibleItem 构造函数**：初始化可收集物品，创建一个用于碰撞检测的球体组件，并将重叠事件绑定到 `OnOverlapBegin` 函数。
*   **CollisionSphere 初始化**：创建 `USphereComponent` 并将其分配为根组件，用于检测与其他参与者的重叠。
*   **OnOverlapBegin 函数**：当另一个参与者与球体重叠时触发，表示物品已被收集，随后销毁该物品。

```
#include "CollectibleItem.h"
#include "Components/SphereComponent.h"
#include "GameFramework/Actor.h"
#include "Kismet/GameplayStatics.h"
ACollectibleItem::ACollectibleItem()
{
PrimaryActorTick.bCanEverTick = true;
CollisionSphere = CreateDefaultSubobject(TEXT("CollisionSphere"));
RootComponent = CollisionSphere;
CollisionSphere->OnComponentBeginOverlap.AddDynamic(this, &ACollectibleItem::OnOverlapBegin);
}
void ACollectibleItem::BeginPlay()
{
Super::BeginPlay();
}
void ACollectibleItem::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
// 在 CollectibleItem.h 中
private:
static int32 CollectedItemCount; // 静态计数器，用于追踪已收集物品总数
// 在 CollectibleItem.cpp 中
int32 ACollectibleItem::CollectedItemCount = 0; // 初始化静态变量
void ACollectibleItem::OnOverlapBegin(UPrimitiveComponent* OverlappedComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex,
bool bFromSweep, const FHitResult & SweepResult)
{
if (OtherActor && (OtherActor != this))
{
// 当物品被收集时增加计数
CollectedItemCount++;
// 可选：打印计数以进行调试
UE_LOG(LogTemp, Log, TEXT("Items Collected: %d"), CollectedItemCount);
// 在此处实现物品收集逻辑
Destroy();
}
}
Listing 1-35
CollectibleItem.cpp
```

### 实现物品效果

`ApplyItemEffect` 函数负责在收集可收集物品时应用其特定效果（例如增加玩家分数或生命值）。它还会播放音频提示，为玩家提供反馈。

本节解释了 `ApplyItemEffect` 函数及其如何影响玩家与可收集物品的交互：

*   **声音绑定**：使用 `ConstructorHelpers::FObjectFinder<USoundBase>` 从指定位置加载 `CollectSound`。
*   **粒子效果绑定**：与声音类似，使用 `ConstructorHelpers::FObjectFinder<UParticleSystem>` 加载粒子效果，该效果在物品被收集时生成。
*   **声音和粒子效果执行**：在 `OnOverlapBegin` 方法中，如果声音和粒子资源有效，则在收集物品时播放/生成它们。

```
ACollectibleItem::ACollectibleItem()
{
PrimaryActorTick.bCanEverTick = true;
// 初始化碰撞组件
CollisionSphere = CreateDefaultSubobject(TEXT("CollisionSphere"));
RootComponent = CollisionSphere;
CollisionSphere->OnComponentBeginOverlap.AddDynamic(this, &ACollectibleItem::OnOverlapBegin);
// 通过 ConstructorHelpers 绑定声音和粒子系统资源
static ConstructorHelpers::FObjectFinder SoundAsset(TEXT("SoundWave'/Game/Audio/CollectSound.CollectSound'"));
if (SoundAsset.Succeeded())
{
CollectSound = SoundAsset.Object;
}
static ConstructorHelpers::FObjectFinder ParticleAsset(TEXT("ParticleSystem'/Game/Particles/CollectEffect.CollectEffect'"));
if (ParticleAsset.Succeeded())
{
CollectParticleEffect = ParticleAsset.Object;
}
}
void ACollectibleItem::OnOverlapBegin(UPrimitiveComponent* OverlappedComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex,
bool bFromSweep, const FHitResult & SweepResult)
{
if (OtherActor && (OtherActor != this))
{
// 当物品被收集时增加计数
CollectedItemCount++;
// 可选：打印计数以进行调试
UE_LOG(LogTemp, Log, TEXT("Items Collected: %d"), CollectedItemCount);
// 收集时播放音效
if (CollectSound)
{
UGameplayStatics::PlaySoundAtLocation(this, CollectSound, GetActorLocation());
}
// 收集时播放粒子效果
if (CollectParticleEffect)
{
UGameplayStatics::SpawnEmitterAtLocation(GetWorld(), CollectParticleEffect, GetActorLocation());
}
// 在此处实现物品收集逻辑
Destroy();
}
}
Listing 1-36
ApplyItemEffect Function in CollectibleItem.cpp
```



### 高级物品收集技术

高级物品收集系统涉及引入一个库存系统，用于追踪、存储和管理玩家收集的物品。这使得玩家能够收集多个物品并在适当时机使用，而不是让物品被立即消耗或应用。

库存系统的实现包含有效管理物品收集与使用的关键组件：

*   **InventoryComponent 类**：管理库存系统，存储已收集的物品及其用途

*   **AddItem 函数**：将物品添加到库存中，并应用其效果或更新用户界面

```
#include "InventoryComponent.h"
#include "CollectibleItem.h"
UInventoryComponent::UInventoryComponent()
{
PrimaryComponentTick.bCanEverTick = false;
}
void UInventoryComponent::BeginPlay()
{
Super::BeginPlay();
}
void UInventoryComponent::AddItem(ACollectibleItem* Item)
{
if (Item)
{
Items.Add(Item);
Item->Destroy();
// 实现更新库存 UI 或应用物品效果的逻辑
}
}
清单 1-38
InventoryComponent.cpp
```

```
#pragma once
class ACollectibleItem;
#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "InventoryComponent.generated.h"
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class MYGAME_API UInventoryComponent : public UActorComponent
{
GENERATED_BODY()
public:
UInventoryComponent();
protected:
virtual void BeginPlay() override;
public:
void AddItem(ACollectibleItem* Item);
private:
UPROPERTY(VisibleAnywhere)
TArray Items;
};
清单 1-37
InventoryComponent.h
```

本节探讨了游戏开发中物品收集机制的基础知识。从理解基本的碰撞检测到实现库存系统等高级技术，您已深入了解物品收集如何增强游戏玩法并奖励玩家互动。

## 总结

在我们结束对核心碰撞机制的探索之际，我们揭示了构成虚拟交互的基本构建模块。从阻挡移动到触发事件，再到检测交互，这些机制充当着无形的框架，支配着物体和角色如何在数字世界中导航。

碰撞不仅仅是技术细节——它们定义了交互的规则，为有意义的互动和沉浸式体验搭建了舞台。无论是拒绝打开的门、承载玩家前进的平台，还是推动进展的简单物品拾取，每一次碰撞都为游戏流程做出了贡献。

在下一章中，我们将深入探讨高级碰撞机制，超越检测范畴，进入动态反应领域。从伤害计算和击退效果，到地形变形和视觉冲击，我们将探索碰撞如何塑造充满动作的遭遇战，并以更深的真实感和交互性让世界栩栩如生。

