# 7. 物理与动力学

物理与动力学是创建逼真且沉浸式游戏世界的基础组成部分。无论是物体之间的相互作用方式、角色的移动方式，还是风力和重力等环境力量对游戏玩法的影响，物理系统都能为你的游戏带来真实感和深度。本章将引导你了解物理与动力学的核心要素，涵盖刚体动力学、流体模拟和重力操控等主题，以及可破坏环境和力场等更高级的概念。

从根本上说，游戏中的物理通过确保世界中的交互感觉一致且可信来增强沉浸感。通过模拟运动和力的自然法则，玩家能够感受到对环境及其反应的控制力。在本章中，我们将分解物理模拟和动力学的基础知识，并探讨如何在游戏引擎中实现它们。从物体碰撞等简单交互到绳索物理和流体动力学等更复杂的系统，本章将涵盖你理解游戏世界运转所需的一切动力学知识。

随着物理系统复杂性的增加，它们可以通过模拟动态和交互元素为游戏世界增添更多深度。更高级的物理模拟可以引入诸如软体动力学、车辆物理、流体模拟和可破坏环境等内容，这些都能显著提升游戏玩法和真实感。

本节将深入探讨这些高级系统，展示如何实现布料模拟、可破坏环境和力场等复杂行为与交互。这些系统提供了更具沉浸感和互动性的环境，让玩家能够以令人兴奋的方式操控世界。

## 物理系统的实际应用

物理系统被应用于各种游戏玩法场景中，以创造互动和沉浸式的体验。无论是设计角色和车辆的真实运动、模拟风和水等环境力量，还是创建动态破坏效果，这些系统都在玩家的体验中扮演着至关重要的角色。

在本节中，我们将探讨如何将物理与动力学整合到不同的游戏类型和玩法场景中。从赛车游戏中真实的车辆操控到动作冒险游戏中的交互式环境破坏，物理系统的潜在应用非常广泛。

## 关键应用

*   **解谜游戏**：基于物理的谜题，玩家必须利用物理定律来操控物体、解决问题并应对挑战（例如《传送门》或《不可思议的机器》等游戏）
*   **赛车游戏**：模拟真实的汽车行为，包括悬挂、摩擦和碰撞，以创造逼真的赛车体验
*   **动作/冒险游戏**：融入环境破坏、重力操控和车辆物理，以增强游戏玩法和沉浸感
*   **体育游戏**：模拟球员动作、球类动力学和碰撞，以重现真实的体育场景（例如橄榄球、足球或网球）
*   **平台游戏**：利用重力和碰撞检测，确保角色移动以及与物体的交互流畅且响应迅速

在本章中，我们将探索为游戏世界注入活力所必需的物理与动力学系统。我们将涵盖基础与高级主题，确保你理解核心原理，并掌握实现复杂系统的工具。

到本章结束时，你将扎实掌握如何在游戏中实现和微调物理与动力学。无论你是在创建一款具有真实车辆物理的赛车游戏，还是一个拥有可破坏环境的动作冒险游戏，你都将具备设计交互式、沉浸式物理系统的知识，从而增强游戏玩法并创造动态世界。

## 刚体动力学

刚体动力学是电子游戏中用于创建物体间真实运动和交互的物理模拟中的关键组成部分。这个概念指的是在施加力时不会变形或改变形状的固体物体的行为。在游戏中实现刚体动力学有助于创建沉浸式环境，使物体的行为符合玩家的预期，例如弹跳、碰撞或对施加的力做出反应。无论是角色投掷木桶、汽车撞墙，还是物体落向地面，刚体动力学都能确保物理效果感觉真实且一致。

### 刚体动力学的基本用法

刚体动力学的核心是运动、力和碰撞等关键原理。在电子游戏中，这通常由物理引擎处理，这些引擎根据质量、速度和加速度等物理属性模拟物体的运动。刚体动力学的基本组成部分包括：

*   **碰撞检测**：识别两个物体何时何地发生交互或碰撞。
*   **力和扭矩**：施加力（例如重力、摩擦力或施加的冲量）和旋转力来改变物体的运动。
*   **动量和惯性**：物体根据牛顿运动定律运动，其质量、速度等属性会影响其行为。
*   **刚体约束**：管理物体运动的限制，例如锁定某些旋转或位置，以创建更复杂的交互。

这些核心原理被集成到与游戏环境协同工作的物理引擎中，确保物体在受到力的影响时表现真实。

### 高级技术

随着刚体动力学的发展，它们引入了更多的复杂性，以确保物体在动态的游戏世界中行为可信。高级技术包括：

*   **复杂碰撞**：高级碰撞检测，考虑物体不同的形状和大小，确保它们在相交时做出适当的响应。
*   **软体动力学**：介于刚体和可变形体物理之间的混合体，允许某些物体在压力下弯曲或变形。
*   **摩擦和材质属性**：修改物体与表面的交互方式，包括表面摩擦、弹性或物体滑动或粘滞等因素。
*   **真实冲量反应**：当一个物体与另一个物体碰撞时，计算冲击力并应用真实的反弹或破坏行为。

通过实现这些高级特性，游戏中的物体可以对玩家的动作和环境变化做出更真实的反应，从而增强游戏世界的沉浸感和动态交互。

### 实际应用

刚体动力学广泛应用于各种重视物理交互的游戏和类型中。例如：

*   **平台游戏**：玩家可以移动或与之交互的物体，如木桶或板条箱，在被推、扔或碰撞时应做出真实反应。
*   **赛车游戏**：车辆与地形和障碍物交互，需要物理引擎来模拟正确的操控、碰撞和对力的反应。
*   **解谜游戏**：玩家为解谜而操控的物体，如旋转方块或翻滚的物体，严重依赖刚体物理才能正常运行。
*   **动作游戏**：爆炸、可破坏环境或大规模环境交互，都由模拟刚体动力学的物理引擎驱动。

### 算法概述

要在游戏中有效实现刚体动力学，需要多个系统和算法协同工作：

*   **物理引擎**：处理物体间的所有交互，包括运动计算、碰撞检测以及对力的响应。
*   **力应用系统**：一种向物体施加力的方法，用于模拟重力、推力、拉力或冲击力。
*   **碰撞检测与响应系统**：检测两个物体何时相交，并决定它们应如何响应（弹跳、滑动、停止等）。
*   **时间步长管理**：处理每帧物理计算的更新方式，确保模拟过程平滑且稳定。

### 代码回顾

清单 7-1 定义了一个基本的刚体控制器，包含速度、重力和质量属性。它提供了用于施加力和模拟重力的实用函数。这些属性构成了自定义物理行为的基础。

*   **速度**：物体当前的速率和方向。
*   **重力**：作用于物体上的重力。
*   **质量**：物体的质量会影响其对力的响应。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "RigidBodyController.generated.h"

UCLASS()
class MYGAME_API ARigidBodyController : public AActor
{
    GENERATED_BODY()

public:
    ARigidBodyController();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    // Mesh with physics
    UPROPERTY(VisibleAnywhere)
    UStaticMeshComponent* MeshComponent;

    // Apply custom external force
    UFUNCTION(BlueprintCallable, Category = "Physics")
    void ApplyForce(const FVector& Force);
};
```

清单 7-1 `RigidBodyController.h`

清单 7-2 通过随时间施加力和模拟重力，实现了刚体控制器的核心物理逻辑。这些函数直接影响物体的速度和运动。

```
#include "RigidBodyController.h"
#include "Components/StaticMeshComponent.h"
ARigidBodyController::ARigidBodyController()
{
    PrimaryActorTick.bCanEverTick = true;
    // Set up mesh and enable physics
    MeshComponent = CreateDefaultSubobject(TEXT("MeshComponent"));
    RootComponent = MeshComponent;
    MeshComponent->SetSimulatePhysics(true); // Physics will now handle gravity, velocity, mass, etc.
}
void ARigidBodyController::BeginPlay()
{
    Super::BeginPlay();
}
void ARigidBodyController::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    // No need to manually apply gravity here; it's automatic
}
void ARigidBodyController::ApplyForce(const FVector& Force)
{
    if (MeshComponent && MeshComponent->IsSimulatingPhysics())
    {
        MeshComponent->AddForce(Force);
    }
}
```
`RigidBodyController.cpp`

在本节中，您学习了刚体动力学的基础知识，包括力、碰撞以及质量和速度等物理属性如何影响物体行为。这些机制对于在游戏世界中创建逼真的交互至关重要。在下一节中，我们将探讨更复杂的物理交互，例如软体动力学和流体模拟。

## 软体动力学

软体动力学是游戏和物理引擎中使用的一种模拟方法，用于复制可以变形、拉伸、压缩和弯曲的物体。与保持形状不变的刚体不同，软体具有柔韧性，并且可以在外力作用下发生形变。这使得它们非常适合模拟橡胶、布料和果冻状物质等材料，这些材料对于在游戏中创建更逼真的环境和交互至关重要，尤其是在基于物理的谜题、动作序列甚至角色动画领域。软体动力学旨在以一种增加游戏深度和沉浸感的方式来模拟现实世界中的材料。

### 软体动力学的基本用法

简单来说，软体动力学指的是非刚性的物体，它们可以根据重力、碰撞或压力等外力发生变形或弯曲。软体动力学的关键概念包括：
*   `变形`：物体在受力时改变形状的能力。
*   `弹性`：材料在变形后恢复其原始形状的能力。
*   `碰撞处理`：管理软体如何与其他物体或表面交互，它们可以在碰撞时发生变形。
*   `阻尼`：随时间减少变形能量，帮助软体恢复到静止状态。

这些元素使得软体动力学在模拟橡胶球、软布或可变形果冻表面等材料时至关重要，从而增强了物理交互的真实感。

### 高级技术

高级软体动力学技术提供了与这些柔性材料的更深层交互，使其在游戏中更加逼真和实用。这些技术包括：
*   `拉伸与压缩`：根据材料属性，模拟软体内部的拉伸和挤压能力。
*   `抗弯性`：一种抵抗弯曲力的属性，有助于模拟皮革或橡胶等硬质材料。
*   `材料属性`：调整弹性、摩擦力和密度等因素，以精确模拟不同类型的软材料。
*   `同步变形与碰撞`：更高级的模拟允许软体在变形的同时与刚体进行实时交互，例如挂在角色身上的布料或在地面上弹跳的橡胶球。

### 实际应用

软体动力学在游戏中常用于多种目的：
*   `角色动画`：软体动力学可应用于角色身体或服装中需要更自然表现的部分，例如布料、头发或某些身体部位的晃动。
*   `环境交互`：模拟环境元素，如水、果冻状表面或柔软可弯曲的物体，这些物体能对玩家的动作做出动态反应。
*   `基于物理的谜题`：在解谜游戏中，软体动力学可用于模拟可变形物体，玩家必须操纵这些物体来解决挑战，例如挤压或拉伸物体以穿过空间或解开某个机制。

### 算法概述

软体动力学的实现通常涉及求解复杂的微分方程，以模拟软物体的变形、压力和张力。所涉及的核心系统包括：
*   `弹簧-质点模型`：一种模拟软体的常用方法，其中物体由弹簧和质点网络表示。每个质点代表软体中的一个点，而弹簧则代表材料对拉伸或压缩的阻力。
*   `有限元法`：一种更复杂的技术，它将软物体划分为多个小单元，每个单元都可以根据物理定律变形。这种方法计算量更大，但提供了更高的真实感。
*   `基于粒子的方法`：这些方法使用相互作用的粒子，产生更类似流体的动态效果，适用于模拟水或软流体等材料。

### 审查代码

清单 7-3 介绍了软体模拟系统的基础组件。该实现使用弹簧力和质点来模拟可变形物体，从而实现逼真的挤压与拉伸物理行为。
*   `SpringConstant`：此属性定义了软体的刚度。值越大，施加力时变形越小，使物体更坚硬。
*   `Damping`：阻尼系数会随时间减少作用于软体上的力，帮助其更平滑地恢复原始形状。
*   `Masses`：该数组存储构成软体的点的位置，本质上代表一个可变形点的网格。
*   `Velocities`：该数组存储每个质点的速度，使我们能够根据作用于其上的力随时间更新它们的位置。
*   `ApplyForce()`：此函数将外力（如重力或玩家交互）施加到指定质点上，影响其速度。
*   `SimulateSoftBody()`：此函数通过计算质点之间的力（弹簧力）并相应更新其位置来模拟软体动力学。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "SoftBodyController.generated.h"
UCLASS()
class MYGAME_API ASoftBodyController : public AActor
{
    GENERATED_BODY()
public:
    ASoftBodyController();
protected:
    virtual void BeginPlay() override;
public:
    virtual void Tick(float DeltaTime) override;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Soft Body")
    float SpringConstant; // 软体的刚度
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Soft Body")
    float Damping; // 弹簧力的阻尼
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Soft Body")
    TArray<FVector> Masses; // 代表软体的点
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Soft Body")
    TArray<FVector> Velocities; // 每个质点的速度
    void ApplyForce(FVector Force, int32 MassIndex);
    void SimulateSoftBody(float DeltaTime);
};
```
清单 7-3 `SoftBodyController.h`

清单 7-4 概述了在 `SoftBodyController.cpp` 中实现的实际软体模拟过程。它详细说明了力、阻尼和基于弹簧的交互如何协同工作，以模拟逼真的软体变形。
*   `SpringConstant`：此值决定了连接质点的弹簧的刚度。弹簧常数越高，受力时变形越小，物体越硬。
*   `Damping`：阻尼系数会随时间降低每个质点的速度，模拟摩擦或内部能量耗散等阻力，使系统恢复平衡。
*   `Masses`：数组 `Masses` 包含软体网格中每个点（质点）的位置。这些位置会随时间更新，以反映运动和变形。
*   `Velocities`：此数组保存每个质点的速度。速度根据施加的力进行更新，并用于更新质点的位置。
*   `ApplyForce()`：此函数将力施加到特定质点，并相应地更新其速度。该力可能来自外部源，如玩家交互或环境力。
*   `SimulateSoftBody()`：主模拟函数计算相邻质点之间的弹簧力，并应用阻尼来减少振荡。它根据弹簧力和阻尼更新质点的位置和速度。

# 软体动力学与粒子系统

## 软体动力学

软体动力学允许创建能够以逼真方式变形并对力做出反应的材料。虽然这里的实现为了便于理解而进行了简化，但它为涉及软材料的更复杂系统奠定了基础。这些机制可用于许多应用，从角色动画到动态环境交互。

```cpp
#include "SoftBodyController.h"
ASoftBodyController::ASoftBodyController()
{
    PrimaryActorTick.bCanEverTick = true;
    SpringConstant = 1000.0f;
    Damping = 0.1f;
}
void ASoftBodyController::BeginPlay()
{
    Super::BeginPlay();
    // 用质点和速度初始化软体
    // 为简单起见，我们从几个代表软体的点开始
    Masses.Add(FVector(0, 0, 0)); // 第一个质点
    Masses.Add(FVector(100, 0, 0)); // 第二个质点
    Velocities.Add(FVector(0, 0, 0)); // 初始速度
    Velocities.Add(FVector(0, 0, 0)); // 第二个质点的初始速度
}
void ASoftBodyController::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    SimulateSoftBody(DeltaTime); // 每帧模拟软体动力学
}
void ASoftBodyController::ApplyForce(FVector Force, int32 MassIndex)
{
    // 将力施加到指定的质点
    if (MassIndex >= 0 && MassIndex < Masses.Num())
    {
        Velocities[MassIndex] += Force;
    }
}
void ASoftBodyController::SimulateSoftBody(float DeltaTime)
{
    // 简单的弹簧-质点模拟：计算力并更新位置
    for (int32 i = 0; i < Masses.Num(); ++i)
    {
        FVector Force = FVector(0, 0, 0); // 重置该质点的力
        // 基于相邻质点施加弹簧力（为简单起见）
        if (i < Masses.Num() - 1) // 检查是否存在相邻质点
        {
            FVector Direction = Masses[i + 1] - Masses[i];
            float Distance = Direction.Size();
            Direction.Normalize();
            float SpringForce = SpringConstant * (Distance - 100.0f); // 与静止距离的变形量
            Force += Direction * SpringForce; // 沿弹簧方向施加力
            // 对速度施加阻尼
            Velocities[i] -= Velocities[i] * Damping;
        }
        // 根据施加的力更新质点位置
        Masses[i] += Velocities[i] * DeltaTime; // 简单更新：位置 += 速度 * 时间
    }
}
```

清单 7-4: `SoftBodyController.cpp`

## 粒子系统

粒子系统是一种在游戏和模拟中广泛使用的技术，用于创建动态视觉效果，例如火焰、烟雾、爆炸、雨水和魔法咒语。这些效果通过模拟大量随时间移动并改变大小、颜色或形状的小粒子来实现。粒子系统允许高度可定制的效果，对于为游戏世界增加真实感或风格化视觉效果至关重要。通过控制发射速率、生命周期、速度和重力等各种参数，粒子系统可以创建令人惊叹的视觉效果，从而增强玩家的体验。

### 粒子系统的基本用法

粒子系统的核心是代表空间中点的单个粒子，通常具有以下属性：

*   发射速率：生成新粒子的速率
*   生命周期：每个粒子在消失前存在的时间
*   速度：粒子运动的速度和方向
*   重力：重力对粒子的影响
*   生命周期颜色：粒子随时间老化而改变颜色的能力

这些基本参数在系统中被控制，以创建各种类型的效果，无论是炽热的爆炸、轻柔的雪花飘落，还是魔法光环的漩涡。

### 高级技术

高级粒子系统可以整合多种额外技术，以进一步增强视觉效果：

*   **粒子吸引器**：能够将粒子拉向特定点的力，用于模拟磁场、爆炸或重力效应。
*   **碰撞检测**：粒子可以与环境中的其他物体（如撞击墙壁或水面）相互作用，并相应地改变其行为。
*   **子发射器系统**：粒子可以发射其他粒子，从而创建复杂的特效链，例如爆炸后的火花或烟雾尾迹。
*   **自定义着色器**：为了实现更高级的效果，可以对粒子应用自定义着色器，从而产生发光、反射或其他材质特定的行为。

通过集成这些高级功能，粒子系统可以演变为强大的工具，用于创建复杂且逼真的视觉效果。

### 实际应用

粒子系统广泛应用于各种类型的游戏和模拟中，以增强真实感和游戏性：

*   **动作游戏**：利用粒子系统增强爆炸、枪火和魔法效果，以传达攻击的威力和冲击力。
*   **模拟游戏**：可以使用粒子系统模拟雨、雾、风等环境效果，为游戏世界增添深度。
*   **角色扮演游戏**：魔法咒语、火球和附魔通常使用粒子效果来呈现，赋予它们视觉冲击力和独特性。

### 算法概述

粒子系统建立在几个关键算法和数据结构之上：

*   **粒子发射器**：系统中负责生成新粒子并初始化其属性（速度、大小、颜色等）的部分。
*   **粒子更新循环**：一个循环，在每一帧更新每个粒子的状态，根据经过的时间调整位置、速度、大小和其他属性。
*   **粒子渲染器**：该组件负责处理粒子在屏幕上的绘制方式，通常使用诸如公告牌（billboarding）之类的高效技术，使粒子始终面向摄像机。

这些系统协同工作，实时模拟和显示复杂效果。

### 代码审查

清单 7-5 展示了一个基本粒子系统的核心元素，概述了粒子如何随时间创建、更新和移除。该系统作为引擎级粒子发射器的轻量级自定义替代方案。

*   `MaxParticles`：定义此发射器可以生成的最大粒子数量。
*   `ParticleLifetime`：控制每个粒子在消失前存在的时间。
*   `ParticleVelocity`：设置新生成粒子的速度。
*   `Particles` 和 `Lifetimes`：存储所有活动粒子位置和生命周期的数组。
*   `EmitParticle()`：用于创建新粒子并初始化其位置和速度的函数。
*   `UpdateParticles()`：根据每个粒子的速度更新其位置，并减少其生命周期。如果粒子的生命周期结束，则将其从系统中移除。

清单 7-5: `ParticleEmitter.h`

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ParticleEmitter.generated.h"
UCLASS()
class MYGAME_API AParticleEmitter : public AActor
{
    GENERATED_BODY()
public:
    AParticleEmitter();
protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
public:
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Particle") int32 MaxParticles;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Particle") float ParticleLifetime;
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Particle")
    FVector ParticleVelocity;
    TArray<FVector> Particles;  // 用于存储粒子位置的数组
    TArray<float> Lifetimes;    // 用于存储每个粒子生命周期的数组
    void EmitParticle();
    void UpdateParticles(float DeltaTime);
};
```

清单 7-6 详细解析了驱动每一帧粒子发射和更新的逻辑。它通过移动、老化以及在系统内回收粒子，确保粒子行为逼真。

*   `EmitParticle()`：在每一帧中，如果粒子的生命周期结束，则发射新粒子。粒子在发射器的位置初始化，并赋予默认速度和生命周期。
*   `UpdateParticles()`：此函数负责更新每个粒子的位置和生命周期。随着粒子老化，其生命周期减少。一旦生命周期归零，粒子被重置，过程重新开始。


## 布料模拟

布料模拟是游戏物理的一个关键方面，涉及复制织物和柔性材料在现实生活中的行为方式。该系统使服装、旗帜、窗帘或任何柔软材料等物体能够与风力、重力以及与其他物体的碰撞等力进行动态交互。布料模拟的目标是让这些材料根据环境自然移动，提供更沉浸和逼真的体验。

### 布料模拟的基本用法

布料模拟的核心是将布料表示为相互连接的顶点网格，每个顶点模拟织物上一个点的行为。这些顶点受到重力和碰撞等力的影响，其位置在每一帧都会更新。布料模拟的关键组成部分包括：

*   **顶点模拟**：布料被建模为一个顶点网格。每个顶点与其相邻顶点相连，形成一个模拟织物的网格。
*   **作用于布料的力**：重力、风力和其他环境力会影响布料的运动和变形。
*   **碰撞**：布料与环境中的其他物体相互作用。这些物体可以包括角色、地形以及其他静态或动态物体。
*   **拉伸与压缩**：布料模拟同时考虑了拉伸力和压缩力，确保织物在张力或压力下表现逼真。

这些组件协同工作，在动态环境中创建织物和柔软材料的逼真模拟，从而实现自然的运动和交互。

### 高级技术

随着模拟变得愈发复杂，需要采用更多技术来提升真实感和性能：

*   **风力模拟**：布料可受风力影响而改变运动轨迹，模拟其在风中飘扬或微风中摆动的效果。
*   **自碰撞检测**：在更高级的模拟中，布料能检测自身各部分是否重叠或碰撞，在处理复杂服装或帷幔时增加真实感。
*   **撕裂效果**：在某些情况下，布料在极端受力下可能撕裂，模拟织物受损或承受压力的状态。
*   **阻尼与摩擦**：阻尼指随时间推移减缓布料运动，而摩擦则有助于模拟布料与接触表面及物体间的相互作用。

通过整合这些高级技术，布料模拟系统能够创造出对游戏世界中的环境与交互做出动态响应的织物。

### 实际应用

布料模拟在不同类型的游戏中有着广泛的应用场景：

*   **角色服装**：动作游戏或角色扮演游戏中的角色常穿着披风、长裙或盔甲等飘逸服饰，需要逼真的布料模拟来自然响应动作与环境因素。
*   **环境元素**：布料模拟常用于旗帜、横幅或帐篷等随风互动的物体，营造动态且视觉丰富的世界。
*   **交互物体**：降落伞或船帆等物体可能需要模拟布料在风力和运动作用下的行为，为游戏玩法增添复杂性。

### 算法概述

要实现高效的布料模拟系统，必须整合以下几个核心要素：

*   **顶点定位**：根据重力、风力及碰撞等作用力更新每个顶点的位置。
*   **弹簧约束**：布料被建模为由弹簧连接的顶点网格，每个弹簧维持两个连接顶点间的距离。
*   **碰撞处理**：检测并解决布料与其他物体之间的碰撞。
*   **时间步长整合**：通过施加作用力并更新顶点位置，在每一帧更新模拟状态。

### 代码回顾

清单 7-7 使用自定义类定义了基础布料模拟系统，该类对顶点行为与边缘约束进行建模。它为在动态游戏环境中模拟类布料运动奠定了基础。

*   **GravityStrength**：定义重力对布料顶点的影响强度。
*   **ClothVertices**：存储布料网格中每个顶点的位置。
*   **ClothEdges**：存储顶点之间的连接（边缘），用于模拟布料的拉伸与弯曲。
*   `UpdateCloth()`：根据施加在顶点上的作用力（如重力或风力）更新顶点位置的函数。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ClothSimulation.generated.h"

UCLASS()
class MYGAME_API AClothSimulation : public AActor
{
    GENERATED_BODY()

public:
    AClothSimulation();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Cloth")
    float GravityStrength;  // 影响布料的重力强度

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Cloth")
    TArray<FVector> ClothVertices;
    // 用于存储布料顶点位置的数组

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Cloth")
    TArray<FEdge> ClothEdges;
    // 连接顶点的边缘

    void UpdateCloth(float DeltaTime);
};
```

清单 7-7 ClothSimulation.h

清单 7-8 聚焦于 `UpdateCloth()` 函数，该函数通过逐帧调整顶点位置来模拟布料网格上的重力效果。这一基础实现可创建逼真的下垂与运动效果。

*   `UpdateCloth()`：此函数通过每帧施加重力来更新布料网格中每个顶点的位置。
*   **重力作用力**：重力作用力施加于每个顶点，根据定义的 `GravityStrength` 将其向下拉动。

```cpp
#include "ClothSimulation.h"
#include "Engine/World.h"

AClothSimulation::AClothSimulation()
{
    PrimaryActorTick.bCanEverTick = true;
    GravityStrength = 9.8f;
}

void AClothSimulation::BeginPlay()
{
    Super::BeginPlay();
}

void AClothSimulation::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    // 每帧更新布料模拟
    UpdateCloth(DeltaTime);
}

void AClothSimulation::UpdateCloth(float DeltaTime)
{
    for (int32 i = 0; i < ClothVertices.Num(); i++)
    {
        // 对每个顶点施加重力作用力
        ClothVertices[i] += FVector(0, 0, -GravityStrength) * DeltaTime;
        // 在此处添加其他作用力（风力、碰撞等）
    }
}
```

清单 7-8 ClothSimulation.cpp

在本节中，我们探讨了布料模拟的基础知识，涵盖了顶点定位、作用力及碰撞处理等关键要素。我们还介绍了可增强布料系统真实感的高级技术，包括风力模拟与撕裂效果。最后，我们通过代码演示了如何实现基础布料模拟系统。下一节将深入探讨车辆物理，研究车辆如何与作用力及地形进行交互。

## 车辆物理

车辆物理是许多模拟类、竞速类及开放世界游戏的关键组成部分。它涉及复制车辆在现实世界中的行为，包括加速、制动、转向及操控，同时考虑摩擦力、重力及空气动力学等因素。实现逼真的车辆物理能增强玩家的沉浸感，并提供更真实的驾驶体验。

### 车辆物理的基本用法

车辆物理的核心建立在以下原理与机制之上：

### 代码回顾

清单 7-9 定义了基础车辆物理类的核心结构，包含了驱动、转向及悬挂系统的基本属性。

*   **MaxSpeed**：定义车辆可达到的最大速度。
*   **Acceleration**：控制车辆的加速度。
*   **TurnRate**：定义车辆的转向灵敏度。
*   **SuspensionLength**：表示车辆悬挂系统的长度，用于影响操控性和行驶平稳性。
*   `UpdateVehicleMovement()`：每帧更新车辆位置、速度和悬挂状态的核心函数。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Pawn.h"
#include "VehiclePawn.generated.h"

UCLASS()
class MYGAME_API AVehiclePawn : public APawn
{
    GENERATED_BODY()

public:
    AVehiclePawn();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;
    virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;

    // 车辆属性
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Vehicle")
    float MaxSpeed;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Vehicle")
    float Acceleration;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Vehicle")
    float TurnRate;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Vehicle")
    float SuspensionLength;

    // 输入函数
    void MoveForward(float Value);
    void TurnRight(float Value);

    // 核心模拟函数
    void UpdateVehicleMovement(float DeltaTime);

    FVector CurrentVelocity;
    float CurrentThrottle;
    float CurrentSteering;
};
```

清单 7-9 VehiclePawn.h

清单 7-10 实现了车辆移动的基本逻辑，包括根据输入加速、转向以及简单的物理模拟。

*   `UpdateVehicleMovement()`：此函数处理速度计算、转向以及应用简单的重力影响。
*   **速度与加速度**：通过 `CurrentThrottle` 与 `Acceleration` 相乘得到车辆的速度增量。
*   **转向控制**：通过 `CurrentSteering` 与 `TurnRate` 的乘积改变车辆的朝向。

```cpp
#include "VehiclePawn.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Kismet/GameplayStatics.h"

AVehiclePawn::AVehiclePawn()
{
    PrimaryActorTick.bCanEverTick = true;
    MaxSpeed = 1200.0f;
    Acceleration = 500.0f;
    TurnRate = 50.0f;
    SuspensionLength = 30.0f;

    CurrentVelocity = FVector::ZeroVector;
    CurrentThrottle = 0.0f;
    CurrentSteering = 0.0f;
}

void AVehiclePawn::BeginPlay()
{
    Super::BeginPlay();
}

void AVehiclePawn::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    UpdateVehicleMovement(DeltaTime);
}

void AVehiclePawn::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
    PlayerInputComponent->BindAxis("MoveForward", this, &AVehiclePawn::MoveForward);
    PlayerInputComponent->BindAxis("TurnRight", this, &AVehiclePawn::TurnRight);
}

void AVehiclePawn::MoveForward(float Value)
{
    CurrentThrottle = Value;
}

void AVehiclePawn::TurnRight(float Value)
{
    CurrentSteering = Value;
}

void AVehiclePawn::UpdateVehicleMovement(float DeltaTime)
{
    // 1. 应用转向
    FRotator DeltaRotation = FRotator(0, CurrentSteering * TurnRate * DeltaTime, 0);
    AddActorLocalRotation(DeltaRotation);

    // 2. 计算前进方向并施加速度
    FVector ForwardDirection = GetActorForwardVector();
    FVector DeltaVelocity = ForwardDirection * CurrentThrottle * Acceleration * DeltaTime;
    CurrentVelocity += DeltaVelocity;

    // 3. 限制最大速度
    if (CurrentVelocity.SizeSquared() > FMath::Square(MaxSpeed))
    {
        CurrentVelocity = CurrentVelocity.GetSafeNormal() * MaxSpeed;
    }

    // 4. 应用简单阻力（减速）
    CurrentVelocity *= FMath::Clamp(1.0f - (0.5f * DeltaTime), 0.0f, 1.0f);

    // 5. 移动角色
    FVector NewLocation = GetActorLocation() + CurrentVelocity * DeltaTime;
    // 简单的地面检测与悬挂（简化示例）
    FHitResult Hit;
    FVector TraceStart = NewLocation;
    FVector TraceEnd = NewLocation - FVector(0, 0, SuspensionLength);
    if (GetWorld()->LineTraceSingleByChannel(Hit, TraceStart, TraceEnd, ECC_Visibility))
    {
        NewLocation.Z = Hit.ImpactPoint.Z + SuspensionLength; // 应用悬挂
    }

    SetActorLocation(NewLocation);
}
```

清单 7-10 VehiclePawn.cpp

在本节中，我们分析了构建一个基础但功能完整的车辆物理系统所需的组成部分。我们定义了控制车辆速度、转向和悬挂的核心属性，并实现了处理玩家输入、更新车辆状态以及模拟简单物理交互的核心逻辑。这一基础架构为添加更复杂的轮胎摩擦、空气阻力以及更精细的悬挂动力学提供了坚实的起点。


# 车辆物理系统概述

车辆物理系统是游戏中实现逼真驾驶体验的核心。一个完整的车辆物理模拟通常包含以下基础要素：

*   **悬挂系统**：模拟车辆车轮的行为及其与地形的交互方式，考虑不平整路面与减震效果
*   **牵引力与轮胎摩擦力**：模拟车辆轮胎与地面之间的相互作用，影响抓地力、打滑及过弯性能
*   **发动机与变速箱**：复制动力输出与齿轮系统，控制车辆的加速方式及最高速度
*   **转向动力学**：处理车辆对转向及过弯输入的响应，通常包含转向过度或转向不足的系统
*   **制动系统**：模拟制动机制，包括用于在紧急制动时增强控制的防抱死制动系统（`ABS`）

这些基础要素构成了逼真车辆物理系统的核心，确保车辆在各种驾驶条件下以可信的方式运行。

## 高级技术

为进一步提升真实感，可融入以下高级技术：

*   **漂移与侧滑机制**：增加车辆失去牵引力并执行可控或不可控侧滑的能力
*   **空气动力学**：模拟空气阻力、下压力及升力，影响高速稳定性与过弯性能
*   **重量转移**：模拟车辆在加速、制动及转向过程中重量的转移，影响抓地力与操控性
*   **损坏系统**：当车辆与物体或其他车辆碰撞时，融入物理变形及性能影响
*   **环境交互**：考虑天气条件、路面状况及障碍物等因素，这些因素会影响车辆性能

这些技术深化了驾驶体验，使车辆物理系统能够适应多样化的游戏场景。

## 实际应用

车辆物理系统广泛应用于各类游戏类型中，各有侧重：

*   **竞速游戏**：侧重于高速动力学、过弯精度以及针对竞技驾驶的性能调校
*   **模拟游戏**：优先考虑真实的车辆行为，包括燃油消耗、磨损以及高级驾驶机制
*   **开放世界游戏**：在真实感与易用性之间取得平衡，确保车辆既有趣又易于操控，同时保留一定的真实物理特性

## 算法概述

车辆物理的实现涉及多种模拟技术与算法的结合：

*   **力计算**：确定作用于车辆上的力，例如发动机推力、空气阻力和重力
*   **车轮碰撞器**：模拟车轮与地面的交互，包括悬挂和牵引力机制
*   **刚体动力学**：利用物理引擎管理车辆的运动和旋转
*   **转向与制动**：实现控制算法，确保操控平顺且制动响应有效

## 代码回顾

清单 7-9 介绍了使用虚幻引擎的 `WheeledVehiclePawn` 构建基本车辆控制器的核心组件。此设置允许车辆通过原生车辆物理系统进行移动、转向并响应玩家输入。

*   **`AMyWheeledVehiclePawn`**：继承自 `AWheeledVehiclePawn`，从而能够访问虚幻引擎内置的车辆模拟系统
*   **`SetupPlayerInputComponent()`**：将玩家输入（键盘/控制器）绑定到油门和转向控制
*   **`MoveForward()`**：用于加速或倒车的函数
*   **`TurnRight()`**：用于控制车辆左转或右转的函数

```cpp
#pragma once
#include "CoreMinimal.h"
#include "WheeledVehiclePawn.h"
#include "MyWheeledVehiclePawn.generated.h"

UCLASS()
class MYGAME_API AMyWheeledVehiclePawn : public AWheeledVehiclePawn
{
    GENERATED_BODY()
public:
    AMyWheeledVehiclePawn();
protected:
    virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;
    void MoveForward(float Value);
    void TurnRight(float Value);
};
```
**清单 7-9：MyWheeledVehiclePawn.h**

清单 7-10 实现了将玩家输入与车辆运动连接起来的逻辑。它利用原生的 `WheeledVehicleMovementComponent` 进行油门和转向控制。

*   **`SetupPlayerInputComponent()`**：将 `MoveForward` 和 `TurnRight` 函数绑定到相应的输入轴映射
*   **`MoveForward()`**：应用油门输入，控制加速和制动
*   **`TurnRight()`**：发送转向输入，使车辆左转或右转
*   **`GetVehicleMovementComponent()`**：访问内置的车辆运动系统，处理所有物理交互，如车轮扭矩、悬挂和摩擦力

```cpp
#include "MyWheeledVehiclePawn.h"
#include "WheeledVehicleMovementComponent.h"

AMyWheeledVehiclePawn::AMyWheeledVehiclePawn()
{
    // 可选的初始化代码
}

void AMyWheeledVehiclePawn::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
    PlayerInputComponent->BindAxis("MoveForward", this, &AMyWheeledVehiclePawn::MoveForward);
    PlayerInputComponent->BindAxis("TurnRight", this, &AMyWheeledVehiclePawn::TurnRight);
}

void AMyWheeledVehiclePawn::MoveForward(float Value)
{
    GetVehicleMovementComponent()->SetThrottleInput(Value);
}

void AMyWheeledVehiclePawn::TurnRight(float Value)
{
    GetVehicleMovementComponent()->SetSteeringInput(Value);
}
```
**清单 7-10：MyWheeledVehiclePawn.cpp**

车辆物理对于在游戏中模拟逼真且引人入胜的车辆行为至关重要。本子主题概述了基本机制、高级技术以及车辆动力学的代码实现。接下来，我们将探索绳索和链条物理，深入研究如何逼真地模拟柔性物体。

## 绳索与链条物理

绳索与链条物理常用于游戏中，模拟绳索、链条、缆绳或藤蔓等柔性且相互连接的物体。这些系统对于创建动态且可交互的环境至关重要，允许玩家以逼真的方式摆动、拉动或操控物体。

### 绳索与链条物理的重要性

绳索与链条物理通过以下方式增强游戏体验：

*   **增加真实感**：模拟自然的弯曲、摆动和拉伸行为
*   **提升交互性**：允许玩家动态地与物体交互，例如攀爬绳索或使用链条提起重物
*   **创造谜题机制**：在需要张力、重量平衡或移动的谜题中使用绳索或链条

### 绳索与链条物理的核心组件

一个逼真的绳索或链条物理系统通常包括：

*   **节点与链接**：将绳索或链条表示为一系列相连的粒子或刚体
*   **约束**：确保链接之间保持一致的间距，以模拟绳索或链条的刚性
*   **力**：应用重力、张力和外力来创建逼真的运动
*   **碰撞检测**：防止绳索或链条穿过物体或自身

### 审查代码

清单 7-11 介绍了使用自定义物理的绳索模拟系统的头文件结构。绳索被表示为节点链，每个节点存储位置和速度，以模拟实时的绳索行为。

*   **`FNode`**：表示绳索中的每个点（或链节），包含位置和速度
*   **`NumNodes`**：定义构成绳索的节点数量
*   **`NodeMass`**：控制外力（如重力）如何影响每个节点
*   **`SpringStiffness`**：决定绳索的刚度或弹性
*   **`RopeNodes`**：将所有绳索点存储为 `FNode` 数组
*   **`SimulateRope()`**/**`ApplyForces()`**/**`EnforceConstraints()`**：自定义物理逻辑，决定绳索如何移动以及如何响应力

# 绳索与可破坏环境物理

本节将讨论绳索物理、链条物理以及可破坏环境。

## 绳索物理

清单 7-11 定义了绳索物理组件的数据结构。`FNode` 结构体存储每个节点的位置和速度，而 `URopePhysicsComponent` 类则管理整个绳索的模拟。

清单 7-11
`RopePhysicsComponent.h`

清单 7-12 提供了模拟绳索物理行为的运行时实现。每一帧都会对绳索节点施加重力并强制执行距离约束。

*   `ApplyForces()`：对每个绳索节点施加重力，更新速度和位置
*   `EnforceConstraints()`：确保节点像绳索一样保持连接，防止过度拉伸

```
#include "RopePhysicsComponent.h"

URopePhysicsComponent::URopePhysicsComponent()
{
    PrimaryComponentTick.bCanEverTick = true;

    NumNodes = 10;
    NodeMass = 1.0f;
    SpringStiffness = 100.0f;
}

void URopePhysicsComponent::BeginPlay()
{
    Super::BeginPlay();

    // Initialize rope nodes
    for (int32 i = 0; i < NumNodes; ++i)
    {
        FNode Node;
        Node.Position = GetOwner()->GetActorLocation() + FVector(0, 0, -i * 10.0f);
        Node.Velocity = FVector::ZeroVector;
        RopeNodes.Add(Node);
    }
}

void URopePhysicsComponent::TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(DeltaTime, TickType, ThisTickFunction);
    SimulateRope(DeltaTime);
}

void URopePhysicsComponent::SimulateRope(float DeltaTime)
{
    ApplyForces(DeltaTime);
    EnforceConstraints();
}

void URopePhysicsComponent::ApplyForces(float DeltaTime)
{
    for (FNode& Node : RopeNodes)
    {
        FVector Gravity = FVector(0, 0, -980.0f); // Gravity force
        Node.Velocity += (Gravity / NodeMass) * DeltaTime;
        Node.Position += Node.Velocity * DeltaTime;
    }
}

void URopePhysicsComponent::EnforceConstraints()
{
    for (int32 i = 1; i < RopeNodes.Num(); ++i)
    {
        FVector& CurrentPosition = RopeNodes[i].Position;
        FVector& PreviousPosition = RopeNodes[i - 1].Position;

        FVector Direction = (CurrentPosition - PreviousPosition).GetSafeNormal();
        float Distance = FVector::Dist(CurrentPosition, PreviousPosition);
        float Correction = (Distance - 10.0f) * SpringStiffness;
        FVector CorrectionVector = Direction * Correction;

        CurrentPosition -= CorrectionVector * 0.5f;
        PreviousPosition += CorrectionVector * 0.5f;
    }
}
```

清单 7-12
`RopePhysicsComponent.cpp`

绳索和链条物理为游戏增添了动态真实感和交互性。本子主题介绍了它们的核心原理、实际应用以及一个代码示例。接下来，我们将探讨可破坏环境，其重点在于创建逼真的可破坏物体和环境。

## 可破坏环境

可破坏环境通过允许玩家实时与物体交互并将其摧毁，为游戏带来动态且沉浸式的体验。此功能增强了真实感，并提供了令人兴奋的游戏机制，例如打破墙壁、推倒建筑物或击碎玻璃。

### 可破坏环境的重要性

*   **增强真实感**：为游戏世界增加深度和可信度
*   **交互式玩法**：鼓励玩家探索和操控周围环境
*   **策略性元素**：引入战术性玩法，例如通过摧毁障碍物来制造掩体

### 可破坏环境的核心组件

可破坏环境的关键元素包括：

*   **物理集成**：模拟逼真的物体破碎和碎片行为
*   **损坏阈值**：确定物体在破碎前能承受多大的力或伤害
*   **动态碎裂**：在破坏过程中将物体分裂成更小的碎片
*   **性能优化**：确保在复杂计算破碎物体时仍能流畅运行

### 审查代码

清单 7-13 概述了可破坏物体系统的核心组件。该系统允许游戏对象响应伤害，并根据损坏阈值动态地碎裂。

*   `DamageThreshold`：指定破坏物体所需的伤害量
*   `ApplyDamage()`：处理传入的伤害并检查是否超过阈值
*   `DestroyObject()`：在超过损坏阈值时将物体破碎成碎片
*   `bIsDestroyed`：追踪物体是否已被摧毁

# 可破坏环境

## 说明

此头文件引入了以下概念。

清单 7-14 描述了可破坏物体的运行时行为。它重点说明了如何评估伤害，以及如何通过相应的反馈元素触发破坏。

*   `ApplyDamage()`：判断物体是否受到足以破碎的伤害。如果伤害超过阈值，则触发破坏。

*   `DestroyObject()`：生成视觉和音效，然后将物体从游戏中移除。

## 代码回顾

清单 7-14

`DestructibleComponent.h`

```cpp
#pragma once
#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "DestructibleComponent.generated.h"
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class MYGAME_API UDestructibleComponent : public UActorComponent
{
GENERATED_BODY()
public:
UDestructibleComponent();
protected:
virtual void BeginPlay() override;
public:
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Destruction")
float DamageThreshold;
UFUNCTION(BlueprintCallable, Category = "Destruction")
void ApplyDamage(float Damage, const FVector& HitLocation);
UFUNCTION(BlueprintCallable, Category = "Destruction")
void DestroyObject();
private:
bool bIsDestroyed;
};
```

清单 7-14

`DestructibleComponent.cpp`

```cpp
#include "DestructibleComponent.h"
#include "Kismet/GameplayStatics.h"
UDestructibleComponent::UDestructibleComponent()
{
PrimaryComponentTick.bCanEverTick = false;
DamageThreshold = 50.0f;
bIsDestroyed = false;
}
void UDestructibleComponent::BeginPlay()
{
Super::BeginPlay();
}
void UDestructibleComponent::ApplyDamage(float Damage, const FVector& HitLocation)
{
if (bIsDestroyed)
return;
if (Damage >= DamageThreshold)
{
DestroyObject();
}
}
void UDestructibleComponent::DestroyObject()
{
if (bIsDestroyed)
return;
bIsDestroyed = true;
// Simulate destruction (e.g., spawn debris, play sound effects)
UGameplayStatics::SpawnEmitterAtLocation(GetWorld(), DestructionEffect, GetOwner()->GetActorLocation());
GetOwner()->Destroy();
}
```

## 可选：使用 Chaos 破坏与碎裂

对于希望获得更高级、视觉效果更丰富的破坏效果的开发者，虚幻引擎提供了强大的 Chaos 破坏系统。该系统允许你对网格体进行碎裂，并模拟真实的物理破坏，而无需手动编写伤害阈值或碎片生成的代码。

**设置步骤**

1.  **启用 Chaos 破坏插件**

    1.  前往 `编辑 ➤ 插件`。

    2.  搜索 **Chaos 破坏** 并启用它。

    3.  重启编辑器。

2.  **碎裂一个网格体**

    1.  在内容浏览器中选择一个静态网格体。

    2.  右键点击 ➤ **创建 Chaos 可破坏网格体**。

    3.  打开新的 Chaos 可破坏网格体并应用 **碎裂工具**（例如，均匀或簇状）。

3.  **放置到世界中并激活物理**

    1.  将碎裂后的网格体放置到关卡中。

    2.  确保勾选了 `模拟物理` 和 `启用 Chaos`。

清单 7-14A 介绍了使用虚幻引擎的 `GeometryCollectionComponent` 实现 Chaos 破坏。这段代码展示了如何使用 Chaos 物理对可破坏资源施加实时伤害。它实现了诸如碎裂和基于冲量的断裂等高级破坏行为。

*   `AGeometryCollectionActor`：一个 Chaos 专属的 Actor 类，支持动态碎裂和破坏。

*   `GetGeometryCollectionComponent()`：获取负责模拟 Chaos 物理和处理碎裂逻辑的组件。

*   `ApplyDamage()`：一个方法，用于在指定位置和半径内施加定向力和伤害。

清单 7-14A

`TriggeringChaosDestruction.cpp`

```cpp
#include "GeometryCollectionActor.h"
#include "GeometryCollectionComponent.h"
void AMyActor::ApplyDamageToGeometry()
{
AGeometryCollectionActor* DestructibleActor = Cast(TargetActor);
if (DestructibleActor && DestructibleActor->GetGeometryCollectionComponent())
{
DestructibleActor->GetGeometryCollectionComponent()->ApplyDamage(
100.0f,                      // 伤害值
HitLocation,                 // 撞击位置
FVector::UpVector * 500.0f,  // 冲量方向/强度
1000.0f                      // 半径
);
}
}
```

可破坏的环境通过允许玩家与周围环境互动并改变它，增加了游戏的刺激感和真实感。本小节演示了其核心原理、实际应用和代码实现。接下来，我们将探索流体动力学，重点模拟逼真的液体和其他流动物质。

# 流体动力学

游戏开发中的流体动力学专注于模拟液体和气体的行为。这包括水、烟雾、岩浆和其他流动物质，从而营造出逼真且沉浸的环境。流体模拟的范围可以从简单的粒子效果到高级的实时流体交互。

## 流体动力学的重要性

*   **真实感**：通过模仿自然流体行为，为环境增加深度。

*   **交互性**：允许玩家与动态液体或气体进行交互。

*   **视觉吸引力**：通过流动的水、烟雾轨迹和爆炸效果增强游戏的视觉美感。

## 流体动力学的核心组件

关键要素包括

1.  **基于粒子的模拟**：使用粒子来表示流体元素。

2.  **纳维-斯托克斯方程**：用于计算流体流动，包括速度和压力。

3.  **体积渲染**：渲染逼真的流体体积，例如水花和波浪。

4.  **性能优化**：确保流体模拟在实时应用中具有计算效率。

## 代码回顾

清单 7-15 介绍了一个使用基于粒子方法的流体模拟系统。这个头文件设置了可配置的参数和管理流体动力学及渲染的基本方法。

*   `MaxParticles`：指定模拟中允许的最大流体粒子数量，有助于控制性能和密度。

*   `ParticleRadius`：决定每个粒子的物理大小，这会影响粒子的视觉外观和空间交互方式。

*   `Viscosity`：定义流体流动的阻力大小。较高的值会产生更粘稠、流动更慢的流体，而较低的值则模拟更自由的流动行为。

*   `AddParticle()`：向模拟中添加一个新的流体粒子，通常带有初始位置和速度。

*   `UpdateParticles()`：通过基于重力、与邻居的相互作用以及粘度等力更新每个粒子的速度和位置，来推进模拟。

*   `RenderParticles()`：处理流体粒子的视觉表示，通常使用精灵、网格体或基于着色器的渲染。


```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "FluidSimulator.generated.h"
UCLASS()
class MYGAME_API AFluidSimulator : public AActor
{
GENERATED_BODY()
public:
AFluidSimulator();
protected:
virtual void BeginPlay() override;
virtual void Tick(float DeltaTime) override;
public:
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Fluid")
int32 MaxParticles;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Fluid")
float ParticleRadius;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Fluid")
float Viscosity;
UFUNCTION(BlueprintCallable, Category = "Fluid")
void AddParticle(const FVector& Position, const FVector& Velocity);
private:
TArray ParticlePositions;
TArray ParticleVelocities;
void UpdateParticles(float DeltaTime);
void RenderParticles();
};
清单 7-15
FluidSimulator.h
```

清单 7-16 描述了基于粒子的流体模拟的核心逻辑，重点介绍了粒子如何在游戏环境中被引入、更新和渲染。

*   `AddParticle()`：使用特定的位置和速度初始化新粒子。当流体被发射到世界中或模拟开始时，通常会调用此函数。

*   `UpdateParticles()`：通过更新粒子的速度和位置来模拟流体粒子的运动。它结合了粘度来模拟流动阻力，有助于实现更逼真的行为。

*   `RenderParticles()`：将每个流体粒子绘制为场景中的可见实体——通常使用球体等基本几何体，或通过专门的着色器来实现更平滑的流体视觉效果。

```
#include "FluidSimulator.h"
AFluidSimulator::AFluidSimulator()
{
PrimaryActorTick.bCanEverTick = true;
MaxParticles = 1000;
ParticleRadius = 10.0f;
Viscosity = 0.1f;
}
void AFluidSimulator::BeginPlay()
{
Super::BeginPlay();
}
void AFluidSimulator::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
UpdateParticles(DeltaTime);
RenderParticles();
}
void AFluidSimulator::AddParticle(const FVector& Position, const FVector& Velocity)
{
if (ParticlePositions.Num() >= MaxParticles)
return;
ParticlePositions.Add(Position);
ParticleVelocities.Add(Velocity);
}
void AFluidSimulator::UpdateParticles(float DeltaTime)
{
for (int32 i = 0; i < ParticlePositions.Num(); i++)
{
FVector& Position = ParticlePositions[i];
FVector& Velocity = ParticleVelocities[i];
// 应用速度
Position += Velocity * DeltaTime;
// 应用粘度（阻尼）
Velocity *= 1.0f - Viscosity * DeltaTime;
}
}
void AFluidSimulator::RenderParticles()
{
for (const FVector& Position : ParticlePositions)
{
// 可视化逻辑（例如，在粒子位置绘制球体）
DrawDebugSphere(GetWorld(), Position, ParticleRadius, 12, FColor::Blue, false, -1.0f);
}
}
清单 7-16
FluidSimulator.cpp
```

流体动力学通过模拟逼真的流体行为，为环境注入了生命力。本小节展示了其原理、用途和一个实际的代码示例。接下来，我们将讨论重力操控，探索改变重力如何影响游戏机制和环境交互。

## 重力操控

在游戏开发中，重力操控涉及动态改变重力以影响物体、角色或环境。这种机制允许玩家或物体抵抗、反转或自定义重力，从而创造创新的游戏体验。

### 重力操控的核心组件

关键方面包括：

*   **全局重力变化**：改变世界的重力大小

*   **物体特定重力**：为单个物体或角色自定义重力

*   **定向重力**：调整重力使其作用于特定方向

*   **过渡效果**：在重力状态之间平滑过渡以增强真实感

### 代码审查

清单 7-17 概述了一个可自定义重力系统的结构。该头文件提供了控制重力在非标准方向和大小下行为所需的核心属性和函数。

*   `GravityDirection`：指定重力作用的方向

*   `GravityStrength`：定义重力的大小

*   `SetGravity()`：允许动态改变重力的方向和强度

*   `ApplyGravity()`：将自定义重力应用于游戏对象

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "GravityManipulator.generated.h"
UCLASS()
class MYGAME_API AGravityManipulator : public AActor
{
GENERATED_BODY()
public:
AGravityManipulator();
protected:
virtual void BeginPlay() override;
virtual void Tick(float DeltaTime) override;
public:
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Gravity")
FVector GravityDirection;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Gravity")
float GravityStrength;
UFUNCTION(BlueprintCallable, Category = "Gravity")
void SetGravity(const FVector& NewDirection, float NewStrength);
private:
void ApplyGravity();
};
Listing 7-17
GravityManipulator.h
```

清单 7-18 展示了一个灵活重力系统的实现，演示了如何动态地重新定义重力并将其应用于游戏对象。

*   `SetGravity()`：根据输入值动态更新 `GravityDirection` 和 `GravityStrength`。这允许环境在游戏过程中改变重力行为，从而实现诸如旋转世界或重力谜题等场景。

*   `ApplyGravity()`：将重力应用于场景中所有相关的物理对象。它将归一化的 `GravityDirection` 乘以 `GravityStrength`，并相应地更新每个对象的速度或受力。

*   `GravityDirection`：该方向向量是系统的核心元素，可以自定义以模拟非常规效果，例如反转重力、侧向拉力或零重力区域。


# 重力操控与力场

重力操控为独特的游戏机制和沉浸式体验开辟了新的可能性。本小节演示了其概念和一个实现示例。接下来，我们将探讨力场，涵盖其在游戏中的用途以及模拟它们的技巧。

## 力场

在游戏开发中，力场用于创建与物体和角色交互的隐形屏障、影响区域或防护罩。它们通过影响移动、弹丸或环境效果来增加动态游戏元素。

### 力场的重要性

*   **游戏交互**：力场可以排斥、吸引或阻挡物体，从而影响游戏策略。

*   **真实物理**：模拟磁力、电力或其他基于力的交互。

*   **沉浸式机制**：通过能量护盾、防护屏障或危险区域来增强环境。

### 力场的核心组件

力场的关键方面包括：

*   `排斥` 或 `吸引`：将物体推离或拉向源头的力

*   `激活区域`：力场效果生效的区域

*   `可自定义强度`：可调整的参数以控制力的强度

*   `交互效果`：表示力场存在的视觉和听觉反馈

### 审查代码

清单 7-19 介绍了一个力场系统的关键组件，该系统旨在通过可自定义的半径和力强度与附近物体进行交互。

*   `ForceStrength`：决定施加于物体的力的大小

*   `FieldRadius`：指定力场的有效范围

*   `SetForceStrength()`：动态调整力强度

*   `SetFieldRadius()`：修改力场的有效半径

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ForceField.generated.h"

UCLASS()
class MYGAME_API AForceField : public AActor
{
    GENERATED_BODY()
    
public:  
    AForceField();

protected:
    virtual void BeginPlay() override;

public:  
    virtual void Tick(float DeltaTime) override;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Force Field")
    float ForceStrength;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Force Field")
    float FieldRadius;

    UFUNCTION(BlueprintCallable, Category = "Force Field")
    void SetForceStrength(float NewStrength);

    UFUNCTION(BlueprintCallable, Category = "Force Field")
    void SetFieldRadius(float NewRadius);

private:
    void ApplyForceToObjects();
};
```

清单 7-20 详细说明了力场系统如何实时应用，根据物体相对于力场原点的位置动态与之交互。

*   `ApplyForceToObjects()`：根据与力场中心的距离和方向计算并施加力

*   `ForceStrength`：缩放力的强度

*   `FieldRadius`：确保效果仅作用于指定范围内的物体

```
#include "ForceField.h"
#include "GameFramework/Actor.h"

AForceField::AForceField()
{
    PrimaryActorTick.bCanEverTick = true;
    ForceStrength = 500.0f;
    FieldRadius = 300.0f;
}

void AForceField::BeginPlay()
{
    Super::BeginPlay();
}

void AForceField::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    ApplyForceToObjects();
}

void AForceField::SetForceStrength(float NewStrength)
{
    ForceStrength = NewStrength;
}

void AForceField::SetFieldRadius(float NewRadius)
{
    FieldRadius = NewRadius;
}

void AForceField::ApplyForceToObjects()
{
    TArray<AActor*> OverlappingActors;
    GetOverlappingActors(OverlappingActors);
    for (AActor* Actor : OverlappingActors)
    {
        if (Actor->GetRootComponent() && Actor->GetRootComponent()->IsSimulatingPhysics())
        {
            FVector Direction = Actor->GetActorLocation() - GetActorLocation();
            float Distance = Direction.Size();
            if (Distance < FieldRadius)
            {
                FVector Force = Direction.GetSafeNormal() * ForceStrength;
                Actor->GetRootComponent()->AddForce(Force);
            }
        }
    }
}
```

力场通过影响其范围内的物体和角色，增加了动态交互性和沉浸感。本小节演示了其概念和一个实现示例。

## 总结

本章探讨了驱动游戏世界中运动和交互的系统。从刚体动力学开始，我们学习了如何模拟质量、重力和力。接着，我们涵盖了软体动力学、粒子系统、布料、车辆和绳索物理，每一个都为游戏玩法增添了真实感层次。本章还介绍了自定义重力和力场，提供了创建独特交互和环境效果的方法。这些机制共同构成了构建动态、响应迅速且沉浸式游戏环境的基础。

现在，让我们转向游戏开发的另一个核心方面：音频和视觉效果。

---
### 附录：重力操控器实现代码

`GravityManipulator.cpp`

```cpp
#include "GravityManipulator.h"
#include "GameFramework/Actor.h"

AGravityManipulator::AGravityManipulator()
{
    PrimaryActorTick.bCanEverTick = true;
    GravityDirection = FVector(0.0f, 0.0f, -1.0f);
    GravityStrength = 980.0f; // Default gravity strength in cm/s2
}

void AGravityManipulator::BeginPlay()
{
    Super::BeginPlay();
}

void AGravityManipulator::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    ApplyGravity();
}

void AGravityManipulator::SetGravity(const FVector& NewDirection, float NewStrength)
{
    GravityDirection = NewDirection.GetSafeNormal(); // Normalize the direction vector
    GravityStrength = NewStrength;
}

void AGravityManipulator::ApplyGravity()
{
    for (TActorIterator<AActor> ActorItr(GetWorld()); ActorItr; ++ActorItr)
    {
        AActor* Actor = *ActorItr;
        if (Actor && Actor->GetRootComponent() && Actor->GetRootComponent()->IsSimulatingPhysics())
        {
            FVector Force = GravityDirection * GravityStrength * Actor->GetRootComponent()->GetMass();
            Actor->GetRootComponent()->AddForce(Force);
        }
    }
}
```