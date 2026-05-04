# 5. 角色机制

玩家控制和与其角色互动的方式，是创造引人入胜的游戏体验的基础。角色机制涵盖了从基本移动到复杂能力的方方面面，赋予玩家一种自主感以及与虚拟角色的连接感。无论是奔跑、跳跃还是参与战斗，每一种机制都为游戏世界增添了深度和沉浸感，影响着玩家如何与环境互动、克服挑战以及进行策略性游戏。本章将介绍让玩家能够控制角色物理动作和能力的技巧与系统，从而实现与游戏世界的动态交互。

角色机制的核心在于让玩家能够在游戏环境中移动、跳跃和交互。基础组件包括基本移动（如行走、奔跑和蹲伏）以及情境动作（如与物体交互或发起对话）。这些核心机制构成了基础模块，让玩家能够控制角色的移动，并与周围世界进行无缝交互。

在本章中，我们将介绍角色移动、跳跃机制和基本交互等关键技术，为你创建响应灵敏且直观的玩家控制打下基础。

高级角色机制超越了简单的移动，为玩家提供了增强的能力和更深的策略选择。游泳、攀爬和战斗等机制引入了复杂的交互，要求开发者考虑物理、动画混合以及特定环境的行为。潜行机制、技能树和自定义系统进一步扩展了游戏玩法选项，允许玩家个性化他们的方法和成长路径。掌握这些高级技术能增强参与度，因为玩家获得了更多与游戏世界互动并对其产生影响的方式。

在本章中，我们将探讨这些复杂的机制，讨论它们如何从流畅的攀爬系统到强大的战斗机制和角色自定义，为游戏玩法的多样性和可重玩性做出贡献。

本章将指导你实现一系列角色机制，从基本移动到高级能力。你将获得核心动作（如行走和跳跃）的实践经验，并深入探讨战斗、潜行和技能树等更复杂的系统。到本章结束时，你将理解如何创建一个多功能且响应灵敏的角色，能够以多种方式与游戏环境交互。这些机制构成了沉浸式游戏玩法的基础，随着玩家与游戏角色的连接，增加了深度和参与度。

## 角色移动

角色移动是任何游戏中最基本的机制之一，它决定了玩家如何在环境中导航。其核心是涉及行走、奔跑和冲刺等基本动作，但也可以扩展到包含更细微的元素，如侧移、加速和减速。有效的角色移动机制通过让控制感觉响应灵敏且自然，有助于营造沉浸式体验，让玩家感觉掌控自如并与虚拟环境相连。

### 角色移动的基本用法

在最简单的形式中，角色移动由基本的方向输入组成，这些输入控制角色向前、向后、向左和向右移动。这种移动通常涉及实现：

*   **行走/奔跑/冲刺**：角色的移动速度根据其是行走、奔跑还是冲刺而变化。
*   **加速/减速**：这些参数在速度变化时（例如开始或停止移动时）产生逼真的变化。
*   **重力**：确保角色贴地，或在脚下无地面时下落。

在大多数引擎中，这些机制通过角色控制器来处理，角色控制器管理输入如何转化为游戏世界中的移动。



### 高级技巧

更高级的运动机制能增加游戏深度，并提升角色与环境互动的真实感。这些机制可能包括：

*   **方向与侧移控制**：允许玩家同时向多个方向移动，增强战斗或探索时的操控性。
*   **斜坡处理**：使角色能够在斜坡上真实移动，在陡峭表面下滑或在平缓斜坡上攀爬。
*   **障碍物规避与跨越**：自动检测角色路径上的障碍物，并允许角色跨越或绕行。
*   **动态运动调整**：根据地形类型调整角色速度，例如在沙地或泥地上减速。

通过实现这些功能，游戏世界将更具互动性，玩家也能获得更大的自由来探索和与环境互动。

### 实际应用

角色运动机制广泛应用于各种游戏类型，每种类型可能侧重不同的运动方面：

*   **射击游戏**：注重精确操控和侧移，以实现有效的瞄准和闪避。
*   **平台游戏**：需要紧凑、响应灵敏的控制，以实现精准的跳跃和动作。
*   **开放世界游戏**：强调奔跑、行走和冲刺之间的平滑过渡，实现无缝探索。

### 算法概述

为了开发有效的角色运动机制，通常会实现以下系统：

1.  **输入系统**：捕获玩家输入（键盘或控制器），并将其转换为方向性运动。
2.  **角色控制器**：处理输入并将其应用于角色的位置和朝向。
3.  **物理交互**：确保重力、摩擦力及其他物理属性真实地影响角色运动。
4.  **碰撞检测**：防止角色穿过物体，并调整运动以绕过障碍物。

### 代码审查

下面是一个角色运动系统的基本实现，重点在于捕获输入并将其应用于在游戏世界中移动角色。

清单 5-1 定义了 `ACharacterMovementController` 类，该类管理玩家移动和冲刺机制。关键组件包括用于移动控制的 `WalkSpeed` 和 `SprintSpeed`、用于方向输入的 `MoveForward()` 和 `MoveRight()`，以及用于动态调整移动速度的 `StartSprinting()` 和 `StopSprinting()`。

*   **ACharacterMovementController**：通过跟踪和响应玩家输入来管理角色的移动。
*   **WalkSpeed**：确定角色的默认行走速度。
*   **SprintSpeed**：调整角色冲刺时的速度。
*   **MoveForward****/MoveRight**：根据玩家输入实现方向移动的函数。
*   **StartSprinting****/StopSprinting**：根据玩家是否在冲刺来调整角色速度。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "CharacterMovementController.generated.h"
UCLASS()
class MYGAME_API ACharacterMovementController : public ACharacter
{
GENERATED_BODY()
public:
ACharacterMovementController();
protected:
virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Movement")
float WalkSpeed;  // 角色的行走速度
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Movement")
float SprintSpeed;  // 角色的冲刺速度
UFUNCTION(BlueprintCallable, Category = "Movement")
void MoveForward(float Value);
UFUNCTION(BlueprintCallable, Category = "Movement")
void MoveRight(float Value);
UFUNCTION(BlueprintCallable, Category = "Movement")
void StartSprinting();
UFUNCTION(BlueprintCallable, Category = "Movement")
void StopSprinting();
};
清单 5-1
CharacterMovementController.h
```

清单 5-2 实现了移动功能，其中 `MoveForward()` 和 `MoveRight()` 根据控制器的旋转计算方向移动，而 `StartSprinting()` 和 `StopSprinting()` 则动态调整角色的速度。

*   **MoveForward()** **和** **MoveRight()**：这些函数根据控制器的旋转计算前进和右向，并沿该方向施加移动。
*   **StartSprinting()** **和** **StopSprinting()**：通过根据玩家是否冲刺来设置最大行走速度，从而调整角色速度。

为确保此代码正常工作，请确保在项目设置中定义这些操作：

*   打开 **编辑** ➤ **项目设置**。
*   在 **引擎** 部分下导航到 **输入**。
*   在 **操作映射** 下，点击“+”图标添加新操作。
*   命名该操作，例如“Sprint”（与代码完全匹配）。
*   分配一个按键（例如左 Shift）来触发冲刺行为。

```
#include "CharacterMovementController.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Components/InputComponent.h"
ACharacterMovementController::ACharacterMovementController()
{
PrimaryActorTick.bCanEverTick = true;
WalkSpeed = 300.0f;
SprintSpeed = 600.0f;
}
void ACharacterMovementController::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
Super::SetupPlayerInputComponent(PlayerInputComponent);
PlayerInputComponent->BindAxis("MoveForward", this, &ACharacterMovementController::MoveForward);
PlayerInputComponent->BindAxis("MoveRight", this, &ACharacterMovementController::MoveRight);
PlayerInputComponent->BindAction("Sprint", IE_Pressed, this, &ACharacterMovementController::StartSprinting);
PlayerInputComponent->BindAction("Sprint", IE_Released, this, &ACharacterMovementController::StopSprinting);
}
void ACharacterMovementController::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ACharacterMovementController::MoveForward(float Value)
{
if ((Controller != nullptr) && (Value != 0.0f))
{
const FVector Direction = FRotationMatrix(Controller->GetControlRotation()).GetUnitAxis(EAxis::X);
AddMovementInput(Direction, Value);
}
}
void ACharacterMovementController::MoveRight(float Value)
{
if ((Controller != nullptr) && (Value != 0.0f))
{
const FVector Direction = FRotationMatrix(Controller->GetControlRotation()).GetUnitAxis(EAxis::Y);
AddMovementInput(Direction, Value);
}
}
void ACharacterMovementController::StartSprinting()
{
GetCharacterMovement()->MaxWalkSpeed = SprintSpeed;
}
void ACharacterMovementController::StopSprinting()
{
GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
}
清单 5-2
CharacterMovementController.cpp
```

在本节中，您学习了实现角色移动的基础知识，从基本行走到冲刺。这些机制对于构建响应灵敏、直观的控制至关重要，可帮助玩家舒适地导航和探索游戏环境。在下一节中，我们将深入探讨跳跃机制，在角色移动的基础上引入垂直导航和环境交互。

## 跳跃机制

跳跃机制允许玩家穿越垂直障碍物、到达高处区域并躲避地面危险，从而增加游戏深度。跳跃的复杂程度差异很大——从简单的预设跳跃到响应玩家输入的、基于物理的动态跳跃。基础跳跃可能仅短暂改变玩家的垂直位置，而更高级的机制可能涉及基于体力的跳跃、二段跳、蹬墙跳等。



### 基本用法

跳跃的核心是玩家发起的向上运动，最终被重力抵消。基本跳跃的典型组成部分包括：

*   **垂直速度**：用于将玩家向上推进的力
*   **重力**：将玩家拉回地面的向下力
*   **地面检测**：检查玩家是否在地面上以启用跳跃

在简单的跳跃系统中，玩家按下按钮触发向上运动，游戏的物理系统控制下落过程。

### 高级技巧

高级跳跃机制增加了游戏玩法的复杂性，并挑战玩家掌握不同的跳跃类型。以下是一些示例：

*   **二段跳**：允许玩家在空中再次跳跃，提供额外的高度或距离
*   **蹬墙跳**：允许玩家从墙壁上蹬离，以到达更高区域或在空中改变方向
*   **蓄力跳**：根据玩家按住跳跃按钮的时间长短来增加跳跃高度和距离
*   **基于体力的跳跃**：一种消耗体力来跳跃的系统，限制连续跳跃次数并增加策略性

### 实际应用

跳跃机制增强了玩家在各种游戏类型中的机动性，包括：

*   **平台游戏**：对于跨越间隙、到达新区域和避开障碍物至关重要。
*   **冒险与开放世界游戏**：用于探索高地地形、攀爬建筑物或与环境互动。
*   **动作与格斗游戏**：跳跃允许玩家躲避攻击、占据有利位置或从上方发动攻击。

### 算法概述

跳跃系统通常涉及多个相互作用的系统，以营造自然跳跃的感觉。以下是关键组件的分解：

*   **输入处理**：检测来自玩家的跳跃指令
*   **地面检测系统**：确定玩家是在坚实地面还是空中
*   **物理系统**：施加力以启动跳跃，处理重力，并调整空中控制
*   **碰撞检测**：检测着陆，并在玩家接触地面时重置跳跃能力

### 代码审查

以下代码提供了实现基本跳跃机制的模板，涵盖了垂直速度、重力和地面检测等基本元素。

清单 5-3 定义了包含跳跃机制的 `APlayerCharacter` 类。关键组件包括用于自定义跳跃高度的 `JumpHeight`、用于跟踪地面状态的 `bIsGrounded`、用于触发跳跃的 `PerformJump()` 以及用于重置跳跃可用性的 `CheckGroundStatus()`。

*   **APlayerCharacter**：此类定义角色并包含与跳跃相关的属性。
*   **JumpHeight**：指定跳跃高度，允许为不同角色或能力增强进行自定义。
*   **bIsGrounded**：跟踪玩家是否在地面上以及是否可以跳跃。
*   **PerformJump()**：一个在角色接地时触发跳跃的函数。
*   **CheckGroundStatus()**：一个辅助函数，用于验证玩家是否在坚实地面上，用于重置跳跃可用性。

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
public:
virtual void Tick(float DeltaTime) override;
virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Jump")
float JumpHeight; // 控制角色跳跃的高度
UFUNCTION(BlueprintCallable, Category = "Jump")
void PerformJump();
private:
void CheckGroundStatus();
};
清单 5-3
PlayerCharacter.h
```

清单 5-4 实现了跳跃机制，其中 `Tick()` 更新 `bIsGrounded`，`PerformJump()` 触发跳跃并将 `bIsGrounded` 设置为 false，`CheckGroundStatus()` 使用 `IsMovingOnGround()` 来验证地面状态并管理跳跃可用性。

*   **Tick()**：持续检查玩家是否接地，并相应地更新 bIsGrounded 变量。
*   **PerformJump()**：此方法检查玩家是否接地，然后通过将角色向上发射来启动跳跃。一旦角色跳跃，bIsGrounded 被设置为 false。
*   **CheckGroundStatus()**：此函数使用 Unreal 的 `IsMovingOnGround()` 方法来验证玩家的接地状态，从而相应地启用或禁用跳跃。

```
#include "PlayerCharacter.h"
#include "GameFramework/CharacterMovementComponent.h"
APlayerCharacter::APlayerCharacter()
{
PrimaryActorTick.bCanEverTick = true;
JumpHeight = 600.0f;
bIsGrounded = true;
}
void APlayerCharacter::BeginPlay()
{
Super::BeginPlay();
}
void APlayerCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
// 检查玩家是否接地
CheckGroundStatus();
}
void APlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
Super::SetupPlayerInputComponent(PlayerInputComponent);
// 绑定跳跃动作
PlayerInputComponent->BindAction("Jump", IE_Pressed, this, &APlayerCharacter::PerformJump);
}
void APlayerCharacter::PerformJump()
{
if (!GetCharacterMovement()->IsFalling())
{
LaunchCharacter(FVector(0, 0, JumpHeight), false, true);
}
}
void APlayerCharacter::CheckGroundStatus()
{
// 简单的地面检测逻辑
if (GetCharacterMovement()->IsMovingOnGround())
{
bIsGrounded = true;
}
}
清单 5-4
PlayerCharacter.cpp
```

本节介绍了实现跳跃机制的基本要素，从基本跳跃到更高级的变体，如二段跳和蹬墙跳。我们涵盖了关键概念，如地面检测、输入处理以及应用物理来创建响应灵敏且身临其境的跳跃动作。在下一节中，我们将探讨蹲伏和匍匐机制及其创建方法。

## 蹲伏与匍匐机制

蹲伏和匍匐机制允许玩家改变姿态，从而影响他们的移动、可见性以及与环境的互动。这些机制在潜行和战术游戏中通常至关重要，玩家需要保持隐蔽或穿越低矮障碍物。蹲伏会略微降低玩家的姿态，而匍匐则更进一步，使玩家几乎完全贴近地面，从而获得更好的隐蔽性或稳定性，但代价是移动速度降低。

### 蹲伏与匍匐的主要区别

*   **蹲伏**：降低玩家高度，使其不易被发现，并允许他们在低矮障碍物下移动。蹲伏通常会适度降低速度，但仍保持一定的机动性。
*   **匍匐**：使玩家完全趴在地上，最大限度地降低对敌人的可见性，并形成稳定的射击姿态。匍匐通常会显著降低速度，将玩家的移动限制为爬行。

### 实际应用

蹲伏和匍匐机制常用于各种游戏类型，用途各异：

*   **潜行游戏**：使玩家能够保持隐蔽、避免被发现并悄无声息地移动
*   **第一人称射击游戏**：为射击提供稳定性或降低玩家的可见性
*   **平台游戏与解谜游戏**：允许玩家与低矮障碍物互动或在下方移动

### 基本结构

蹲伏和匍匐机制涉及几个核心要素：

1.  **输入处理**：检测玩家蹲伏或匍匐的指令
2.  **移动调整**：调整玩家的移动速度、碰撞体积和摄像机高度
3.  **动画触发**：切换到蹲伏或匍匐动画（如果可用）
4.  **转换约束**：限制或阻止姿态变化的条件（例如，在某些情况下从蹲伏变为匍匐）



### 蹲伏代码实现

以下是在虚幻引擎中实现基本蹲伏功能的模板。该代码涵盖了蹲伏时调整玩家姿态、速度和摄像机高度的内容。

代码清单 5-5 实现了蹲伏机制，其中 `CrouchSpeed` 和 `StandSpeed` 定义了移动速度，`bIsCrouching` 用于追踪蹲伏状态，而 `StartCrouch()`、`EndCrouch()` 和 `AdjustCrouchState()` 等函数则负责管理状态转换及相关调整。

*   **CrouchSpeed** 和 **StandSpeed**：定义蹲伏或站立时的不同移动速度
*   **bIsCrouching**：一个标志位，用于指示角色当前是否处于蹲伏状态
*   **StartCrouch()** 和 **EndCrouch()**：用于启动和停止蹲伏的函数，并相应地调整速度和碰撞
*   **AdjustCrouchState()**：一个辅助函数，用于在蹲伏和站立状态之间切换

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
public:
virtual void Tick(float DeltaTime) override;
virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Crouch")
float CrouchSpeed; // 蹲伏时的速度
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Crouch")
float StandSpeed; // 站立时的速度
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Crouch")
bool bIsCrouching; // 追踪蹲伏状态
UFUNCTION(BlueprintCallable, Category = "Crouch")
void StartCrouch();
UFUNCTION(BlueprintCallable, Category = "Crouch")
void EndCrouch();
private:
void AdjustCrouchState(bool bCrouch);
};
代码清单 5-5
PlayerCharacter.h
```

代码清单 5-6 实现了蹲伏功能，其中 `StartCrouch()` 和 `EndCrouch()` 触发蹲伏状态转换，`AdjustCrouchState()` 管理移动速度，并通过 `Crouch()` 和 `UnCrouch()` 调整碰撞体大小。

*   **StartCrouch()** 和 **EndCrouch()**：当玩家按下和释放蹲伏按钮时调用。这些函数会调用 `AdjustCrouchState()` 来管理蹲伏和站立的转换。
*   **AdjustCrouchState()**：通过改变玩家的移动速度并调用 `Crouch()` 或 `UnCrouch()` 方法来处理蹲伏状态，这些方法会调整玩家的碰撞体大小。

```
#include "PlayerCharacter.h"
#include "GameFramework/CharacterMovementComponent.h"
APlayerCharacter::APlayerCharacter()
{
PrimaryActorTick.bCanEverTick = true;
CrouchSpeed = 300.0f;
StandSpeed = 600.0f;
bIsCrouching = false;
}
void APlayerCharacter::BeginPlay()
{
Super::BeginPlay();
}
void APlayerCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void APlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
Super::SetupPlayerInputComponent(PlayerInputComponent);
PlayerInputComponent->BindAction("Crouch", IE_Pressed, this, &APlayerCharacter::StartCrouch);
PlayerInputComponent->BindAction("Crouch", IE_Released, this, &APlayerCharacter::EndCrouch);
}
void APlayerCharacter::StartCrouch()
{
AdjustCrouchState(true);
}
void APlayerCharacter::EndCrouch()
{
AdjustCrouchState(false);
}
void APlayerCharacter::AdjustCrouchState(bool bCrouch)
{
if (bCrouch)
{
Crouch();
GetCharacterMovement()->MaxWalkSpeed = CrouchSpeed;
bIsCrouching = true;
}
else
{
UnCrouch();
GetCharacterMovement()->MaxWalkSpeed = StandSpeed;
bIsCrouching = false;
}
}
代码清单 5-6
PlayerCharacter.cpp
```

### 匍匐机制扩展

添加匍匐机制涉及类似的原理，但通常包含进入或退出匍匐状态的额外检查。

#### PlayerCharacter 类扩展

代码清单 5-7 引入了匍匐状态，添加了 `ProneSpeed` 来定义匍匐时的移动速度，`bIsProne` 来追踪角色的匍匐状态，以及 `StartProne()` 和 `EndProne()` 函数来管理匍匐与站立状态之间的转换。

*   **ProneSpeed** 和 **bIsProne**：定义匍匐速度和状态。
*   **StartProne()** 和 **EndProne()**：与蹲伏函数类似，这些方法在匍匐时改变角色的速度和状态。必要时可以应用额外的碰撞调整和动画。

```
APlayerCharacter::APlayerCharacter()
{
ProneSpeed = 150.0f; // 匍匐移动速度
bIsProne = false;
}
void APlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
Super::SetupPlayerInputComponent(PlayerInputComponent);
PlayerInputComponent->BindAction("Prone", IE_Pressed, this, &APlayerCharacter::StartProne);
PlayerInputComponent->BindAction("Prone", IE_Released, this, &APlayerCharacter::EndProne);
}
void APlayerCharacter::StartProne()
{
if (!bIsCrouching && !bIsProne)  // 仅在未蹲伏或未匍匐时进入匍匐状态
{
GetCharacterMovement()->MaxWalkSpeed = ProneSpeed;
bIsProne = true;
// 根据需要添加匍匐动画、碰撞调整
}
}
void APlayerCharacter::EndProne()
{
if (bIsProne)
{
GetCharacterMovement()->MaxWalkSpeed = StandSpeed;
bIsProne = false;
// 重置站立时的动画、碰撞
}
}
代码清单 5-8
Playercharacter.cpp (为同时支持蹲伏和匍匐而更新)
```

```
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Prone")
float ProneSpeed;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Prone")
bool bIsProne;
UFUNCTION(BlueprintCallable, Category = "Prone")
void StartProne();
UFUNCTION(BlueprintCallable, Category = "Prone")
void EndProne();
代码清单 5-7
Playercharacter.h (为匍匐机制添加)
```

蹲伏和匍匐机制通过引入影响可见性、速度和环境交互的姿态来增强玩家移动。通过允许玩家以蹲伏或匍匐姿势移动，你可以增加策略层次，这在潜行和战术玩法中尤其有用。在下一节中，我们将探讨游泳机制，其中将涵盖实现水下移动、浮力效果以及为流体运动调整控制的技术。

## 游泳机制

游泳机制为游戏玩法引入了独特的维度，允许玩家在水体环境中导航，这需要对控制、物理和动画进行调整。通过让角色能够游泳，你可以开辟探索区域、隐藏挑战，甚至水下战斗。有效实现游泳需要处理浮力、呼吸限制以及响应灵敏且逼真的流体运动。

### 基本实现

在基本层面上，游泳机制会在角色接触水体时调整其移动。基本功能通常包括：

*   **修改后的移动速度**：游泳速度通常比在陆地上行走或奔跑慢。
*   **垂直和水平控制**：允许玩家在水中上升或下降，并具有响应灵敏的方向控制。
*   **呼吸管理**：大多数游戏会设定角色在水下停留的时间限制，通过呼吸条或计时器来指示氧气水平。

一种直接的游泳机制实现方法涉及检测角色何时进入水体并切换游泳模式，这会相应地改变角色的移动属性和动画。



### 高级技巧

为游泳机制增加更多深度涉及一系列视觉、听觉和游戏玩法元素，使水体交互更具沉浸感：

*   **浮力与重力**：在水下应用不同的重力和浮力值，以模拟流体阻力和自然的漂浮效果。这能让角色的动作感觉失重且逼真。

*   **水下物理**：改变跳跃和下落物理，减缓动作速度以获得更流畅的感觉，因为在水中的运动通常阻力更大。

*   **能见度调整**：水下能见度降低可以营造悬念或带来挑战。基于深度的能见度降低和水体清晰度效果可以增强沉浸感。

*   **专用动画**：集成动画，实现游泳划水、水面踩水和下潜之间的自然过渡，提升玩家体验。

*   **音效与滤镜**：添加音效和闷音效果以模拟水下声学，营造更孤立、更具氛围感的感觉。

这些高级方法有助于打造更丰富的游泳体验，增加响应玩家动作和环境条件的视觉与物理层次。

### 实际应用

游泳机制被应用于多种游戏类型：

*   **冒险与探索游戏**：游戏常设有水下探索区域，游泳是进入隐藏区域或解决谜题的关键。

*   **生存游戏**：游泳机制可引入危险元素，如呼吸限制和水下敌人，增加生存挑战。

*   **开放世界游戏**：大型游戏利用游泳增强世界穿越能力，让玩家能在岛屿间移动、探索水下宝藏或通过水域逃离敌人。

### 算法概述

游泳机制的基本算法包含以下步骤：

1.  **水体检测**：检测玩家何时进入水体体积，并相应切换至游泳模式。

2.  **调整移动物理**：改变重力、阻力、速度等移动属性，以模拟水下运动。

3.  **管理呼吸条**：追踪水下时间，减少呼吸条或氧气值，直至玩家浮出水面。

4.  **移动控制**：启用全方向控制和游泳动画以实现流畅运动，允许玩家上升、下潜和向任意方向移动。

5.  **离开水体**：当玩家离开水体时，恢复标准移动属性并重置呼吸条。

### 代码审查

清单 5-9 实现了 `ASwimmingCharacter` 类，通过 `SwimSpeed` 管理移动速度，`MaxBreathTime` 管理呼吸控制，以及 `StartSwimming()`、`StopSwimming()` 和 `UpdateBreath()` 等函数来处理入水、出水及呼吸耗尽。

*   **ASwimmingCharacter**：管理游泳动作和属性
*   **SwimSpeed**：调整玩家在水中的速度
*   **MaxBreathTime**：设置角色可保持在水下的最长时间
*   **StartSwimming()/StopSwimming()**：在入水和出水时触发游泳模式
*   **UpdateBreath()**：在水下时追踪并随时间减少呼吸值

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "SwimmingCharacter.generated.h"
UCLASS()
class MYGAME_API ASwimmingCharacter : public ACharacter
{
GENERATED_BODY()
public:
ASwimmingCharacter();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Swimming")
float SwimSpeed;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Swimming")
float MaxBreathTime;
UFUNCTION(BlueprintCallable, Category = "Swimming")
void StartSwimming();
UFUNCTION(BlueprintCallable, Category = "Swimming")
void StopSwimming();
private:
float BreathRemaining;
bool bIsSwimming;
// Breath management
void DecreaseBreath();
FTimerHandle BreathTimerHandle;
};
Listing 5-9
SwimmingCharacter.h
```

清单 5-10 实现了游泳机制，其中 `Tick()` 更新呼吸等级和移动速度，`StartSwimming()` 和 `StopSwimming()` 切换游泳状态，`UpdateBreath()` 管理呼吸消耗并在完全耗尽时触发事件。

*   **Tick()**：每帧运行，更新呼吸等级并在游泳模式下调整移动速度
*   **StartSwimming()/StopSwimming()**：启用或禁用游泳，设置相应的移动模式
*   **UpdateBreath()**：在水下时持续减少剩余呼吸时间，最终在呼吸完全耗尽时触发事件

```
#include "SwimmingCharacter.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "TimerManager.h"
ASwimmingCharacter::ASwimmingCharacter()
{
SwimSpeed = 300.0f;
MaxBreathTime = 15.0f;
BreathRemaining = MaxBreathTime;
bIsSwimming = false;
}
void ASwimmingCharacter::BeginPlay()
{
Super::BeginPlay();
}
void ASwimmingCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
if (bIsSwimming)
{
GetCharacterMovement()->MaxWalkSpeed = SwimSpeed;
}
}
void ASwimmingCharacter::StartSwimming()
{
bIsSwimming = true;
GetCharacterMovement()->SetMovementMode(EMovementMode::MOVE_Flying);
// Start breath timer
GetWorldTimerManager().SetTimer(BreathTimerHandle, this, &ASwimmingCharacter::DecreaseBreath, 0.5f, true);
}
void ASwimmingCharacter::StopSwimming()
{
bIsSwimming = false;
GetCharacterMovement()->SetMovementMode(EMovementMode::MOVE_Walking);
BreathRemaining = MaxBreathTime;
// Stop breath timer
GetWorldTimerManager().ClearTimer(BreathTimerHandle);
}
void ASwimmingCharacter::DecreaseBreath()
{
if (bIsSwimming && BreathRemaining > 0.0f)
{
BreathRemaining = FMath::Max(BreathRemaining - 1.0f, 0.0f);
if (BreathRemaining <= 0.0f)
{
// Handle breath depletion logic here (e.g., apply damage)
}
}
}
Listing 5-10
SwimmingCharacter.cpp
```

本节探讨了实现游泳机制的核心要素，涵盖了移动物理、呼吸管理以及游泳对游戏玩法的影响。一个恰当集成的游泳系统可以为玩家增加探索机会和动态挑战。下一节，我们将介绍攀爬系统，深入探讨允许玩家攀爬墙壁、梯子和其他垂直障碍物以扩展世界穿越能力的机制。

## 攀爬机制

攀爬机制允许玩家穿越墙壁、梯子和悬崖等垂直表面，扩展移动选项并为游戏玩法增加深度。有效集成攀爬机制需要专门的动画、物理和环境检测。攀爬为探索和策略增添了激动人心的层次，玩家可利用它到达原本无法到达的区域或避开障碍物。

### 基础实现

攀爬系统的核心包括：

*   **表面检测**：当玩家接触墙壁或边缘时，识别可攀爬的表面
*   **移动限制**：调整玩家移动以贴合表面，攀爬时仅允许垂直或横向移动
*   **攀爬动画**：触发代表攀爬动作的动画，如手部抓握和脚部放置

要创建基础攀爬机制，需检测玩家何时与可攀爬表面交互，切换至攀爬模式，并调整移动输入以允许在该表面上进行垂直和水平移动。



### 高级技巧

增强攀爬机制可以使体验更具沉浸感和流畅性。一些高级技巧包括：

*   **边缘检测与抓手点**：实现抓手点检测以实现更真实的攀爬，角色可以触及表面上的特定点。
*   **抓取边缘**：允许玩家抓住边缘并向上拉起，即使最初无法触及，也能实现更灵活的移动。
*   **耐力系统**：添加耐力条以限制攀爬时长或动作，营造真实的挑战感，尤其在激烈的攀爬场景中。
*   **动态过渡**：在攀爬、跳跃和从墙壁或边缘下落之间实现平滑过渡，增强移动的流畅性。
*   **障碍物交互**：允许角色在攀爬时避开或绕过障碍物，为玩家提供更具挑战性的体验。

### 实际应用

攀爬机制广泛应用于各种游戏类型，例如：

*   **冒险游戏**：玩家攀爬以到达高处视点、寻找隐藏物品或解决环境谜题。
*   **动作游戏**：攀爬使玩家能够逃离危险、占据高地以获得战术优势或进行伏击。
*   **平台游戏**：攀爬为移动挑战增加了层次，让玩家可以选择攀爬墙壁并在多层环境中穿行。

### 算法概述

一个基本的攀爬算法包含以下步骤：

1.  **表面检测**：检测玩家角色是否与可攀爬表面接触。
2.  **激活攀爬模式**：切换移动输入处理，以允许沿表面进行垂直和水平移动。
3.  **执行攀爬动画**：根据表面方向和玩家位置，启动相应的攀爬动画。
4.  **处理过渡**：允许玩家在适当时从攀爬状态跳跃或跳下。
5.  **退出攀爬模式**：当玩家离开表面时，切换回标准移动模式。

### 代码审查

清单 5-11 定义了管理攀爬机制的 `AClimbingCharacter` 类。关键属性包括用于控制攀爬移动的 `ClimbSpeed`、用于检测可攀爬表面的 `bCanClimb`，以及根据玩家输入和表面交互来激活或停用攀爬的 `StartClimbing()`/`StopClimbing()`。

*   **AClimbingCharacter**：管理攀爬动作和属性
*   **ClimbSpeed**：调整玩家在表面上的攀爬速度
*   **bCanClimb**：追踪表面是否被检测为可攀爬
*   **StartClimbing()**/**StopClimbing()**：根据玩家输入和表面检测来切换攀爬模式的方法

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "ClimbingCharacter.generated.h"
UCLASS()
class MYGAME_API AClimbingCharacter : public ACharacter
{
GENERATED_BODY()
public:
AClimbingCharacter();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Climbing")
float ClimbSpeed; // 设置攀爬速度
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Climbing")
bool bCanClimb; // 检测表面是否可攀爬
UFUNCTION(BlueprintCallable, Category = "Climbing")
void StartClimbing();
UFUNCTION(BlueprintCallable, Category = "Climbing")
void StopClimbing();
private:
bool bIsClimbing; // 确定角色当前是否正在攀爬
};
清单 5-11
ClimbingCharacter.h
```

清单 5-12 实现了攀爬行为，其中 `StartClimbing()` 和 `StopClimbing()` 根据表面检测来切换攀爬模式。它利用 `MOVE_Flying` 实现无限制移动，非常适合攀爬机制。

*   **StartClimbing()**/**StopClimbing()**：根据是否检测到可攀爬表面来切换攀爬模式。
*   **MOVE_Flying**：使用飞行移动模式允许在所有方向上进行无限制移动，使其成为攀爬机制的理想选择。

```
#include "ClimbingCharacter.h"
#include "GameFramework/CharacterMovementComponent.h"
AClimbingCharacter::AClimbingCharacter()
{
ClimbSpeed = 200.0f;
bIsClimbing = false;
bCanClimb = false;
}
void AClimbingCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
if (bIsClimbing)
{
GetCharacterMovement()->MaxWalkSpeed = ClimbSpeed;
// 在此处应用攀爬移动控制
}
}
void AClimbingCharacter::StartClimbing()
{
if (bCanClimb)
{
bIsClimbing = true;
GetCharacterMovement()->SetMovementMode(MOVE_Flying);
// 可选：将速度归零以防止意外漂移
GetCharacterMovement()->Velocity = FVector::ZeroVector;
// 可选：将移动输入限制为仅垂直轴
// 您可以在输入处理程序中设置一个标志来忽略 MoveRight/Forward
}
}
void AClimbingCharacter::StopClimbing()
{
bIsClimbing = false;
GetCharacterMovement()->SetMovementMode(EMovementMode::MOVE_Walking);
}
清单 5-12
ClimbingCharacter.cpp
```

攀爬机制为游戏玩法增添了引人入胜的垂直维度，使玩家能够更动态地探索环境并与之互动。通过结合基础和高级攀爬功能，开发者可以创造一种沉浸式体验，丰富玩家的交互和探索。下一节，我们将介绍潜行机制。

## 潜行机制

潜行机制引入了策略元素，允许玩家避免被发现、潜行绕过敌人，并在不被察觉的情况下完成任务。这种机制可以营造紧张和悬疑感，因为玩家需要利用掩体、阴影和干扰物来保持隐蔽，在关卡中穿行。有效实施潜行需要平衡可见度、声音和 AI 检测，以创造沉浸式体验。

### 潜行机制的关键要素

潜行机制需要特定的系统来管理玩家检测和反应：

*   **可见度检测**：判断玩家是否在敌人的视线范围内，通常考虑距离、光照和障碍物等因素。
*   **声音检测**：检测玩家产生的噪音，例如脚步声或与物体交互的声音，这些噪音可能会惊动附近的敌人。
*   **AI 警觉状态**：敌方 AI 通常在不同的警觉状态下运行，从“空闲”到“警觉”或当玩家被发现时的“调查”状态。
*   **掩体系统**：允许玩家隐藏在物体后面或融入阴影中以避免被发现。
*   **干扰工具**：诸如投掷石块、设置陷阱或制造声音以引诱敌人离开的物品或能力。

### 基本实现

对于一个基本的潜行系统，需要几个核心元素：

1.  **视线检测**：使用射线投射来确定敌人是否对玩家有直接的视线，并考虑障碍物因素。
2.  **声音半径**：在玩家周围实现一个根据移动产生声音的半径，潜行动作产生的噪音更小。
3.  **AI 状态管理**：编写 AI 状态代码，使其根据可见度和声音在空闲、搜索和警觉状态之间切换。
4.  **掩体与隐蔽**：创建玩家可以隐藏的物体或区域，以降低可见度和噪音。



### 高级技巧

为了增强潜行玩法，请考虑以下高级功能：

*   **动态光照与阴影**：根据环境中的光照强度调整敌人的侦测能力。黑暗会使玩家更难被发现，而光亮则会暴露玩家。

*   **噪音等级**：为奔跑、行走或跳跃等不同动作分配噪音值，影响敌人侦测玩家的半径范围。

*   **伪装与迷彩**：允许玩家使用伪装或融入周围环境，使其有机会在众目睽睽之下隐藏或误导敌人。

*   **潜行技能**：增加诸如蹲伏、无声移动或短暂隐形等技能，让玩家更容易避免被侦测。

*   **敌人巡逻模式**：创建可预测的敌人巡逻路线，鼓励玩家把握移动时机，寻找敌人防线中的突破口。

### 实际应用

潜行机制可应用于多种游戏类型，例如：

*   **潜行动作游戏**：玩家专注于潜行绕过敌人，尽可能避免战斗。

*   **恐怖游戏**：潜行机制通常是生存的关键，玩家需要躲避怪物而非与之战斗。

*   **冒险游戏**：潜行元素鼓励在开放世界中进行策略性导航，让玩家能够绕过挑战或到达隐藏区域。

### 算法概述

一个简单的潜行算法包含以下步骤：

1.  **视线侦测**：通过从敌人眼睛到玩家进行射线投射，检查敌人是否拥有清晰的玩家视野。

2.  **声音侦测**：根据玩家的移动和动作定义一个声音半径，当敌人处于该半径内时即可侦测到玩家。

3.  **AI 状态切换**：根据玩家是否被视觉或声音侦测到，使敌人 AI 在空闲、警戒和搜索状态之间切换。

4.  **掩体侦测**：允许玩家进入某些区域或躲在物体后方，以降低其可见度和声音输出。

5.  **玩家动作响应**：对玩家动作进行编程以影响潜行等级，使其能够通过蹲伏、躲藏或使用干扰物来规避侦测。

### 代码审查

清单 5-13 定义了 `AStealthCharacter` 类，通过 `StealthSoundRadius` 和 `LineOfSightRange` 等属性以及 `CheckForEnemies()`、`EnterStealthMode()` 和 `ExitStealthMode()` 等函数来管理潜行机制，以侦测威胁并切换潜行状态。

*   **AStealthCharacter**：定义玩家角色的潜行属性和函数
*   **StealthSoundRadius**：设置角色周围可被侦测到的声音半径
*   **LineOfSightRange**：设置敌人的侦测范围
*   **CheckForEnemies()**：在范围内和视线内扫描敌人
*   **EnterStealthMode()** / **ExitStealthMode()**：根据玩家动作切换潜行模式的方法

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "StealthCharacter.generated.h"
UCLASS()
class MYGAME_API AStealthCharacter : public ACharacter
{
GENERATED_BODY()
public:
AStealthCharacter();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stealth")
float StealthSoundRadius; // 设置声音侦测半径
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stealth")
float LineOfSightRange; // 设置敌人视野范围
UFUNCTION(BlueprintCallable, Category = "Stealth")
void CheckForEnemies();
UFUNCTION(BlueprintCallable, Category = "Stealth")
void EnterStealthMode();
UFUNCTION(BlueprintCallable, Category = "Stealth")
void ExitStealthMode();
private:
bool bIsStealthy; // 判断角色是否处于潜行模式
};
清单 5-13
StealthCharacter.h
```

清单 5-14 实现了 `AStealthCharacter` 的功能，其中 `Tick()` 在潜行期间持续监控敌人侦测，`CheckForEnemies()` 评估敌人的接近程度和视线，`EnterStealthMode()` / `ExitStealthMode()` 通过修改可见度和声音输出来切换潜行状态。

*   **CheckForEnemies()**：评估敌人是否在视线和警戒范围内的逻辑
*   **EnterStealthMode()** / **ExitStealthMode()**：切换玩家的潜行模式，相应调整其可见度和声音输出

```
#include "StealthCharacter.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Kismet/KismetSystemLibrary.h"
AStealthCharacter::AStealthCharacter()
{
StealthSoundRadius = 300.0f;
LineOfSightRange = 1000.0f;
bIsStealthy = false;
}
void AStealthCharacter::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
if (bIsStealthy)
{
CheckForEnemies();
}
}
void AStealthCharacter::CheckForEnemies()
{
// 实现逻辑以检查 LineOfSightRange 内的敌人
// 并根据可见度和声音判断玩家是否被侦测到
}
void AStealthCharacter::EnterStealthMode()
{
bIsStealthy = true;
// 为潜行调整移动或可见度属性
}
void AStealthCharacter::ExitStealthMode()
{
bIsStealthy = false;
// 将移动或可见度属性恢复为正常
}
清单 5-14
StealthCharacter.cpp
```

潜行机制增加了游戏深度，允许玩家选择非对抗性的方式，并制定策略以避免被侦测。通过仔细平衡可见度、声音和 AI 响应，开发者可以创造出紧张且回报丰厚的潜行体验。在下一节中，我们将深入探讨**战斗机制**，探索用于提供响应迅速、激动人心且身临其境的战斗体验的系统和技术，让玩家在高压行动中保持投入。

## 战斗机制

战斗机制是任何动作导向游戏中最关键的系统之一。一个设计良好的战斗系统不仅能让玩家与敌人互动，还能提供基于技能成长、响应性和战术决策的令人满意的体验。有效的战斗机制整合了时机、玩家控制、伤害计算以及视觉和声音反馈等元素，以创造从快节奏格斗到策略性、深思熟虑的遭遇战等动态体验。

### 基础战斗机制

战斗系统的核心应为玩家提供执行基础攻击、格挡和闪避动作的手段，使其能够掌控角色和战斗结果。以下是基本要素：

*   **攻击**：玩家发起一个动作来对敌人造成伤害。基础攻击可以映射到不同的输入按钮，每个按钮触发独特的动画和伤害输出。

*   **格挡/招架**：格挡可以减少或抵消受到的伤害，而招架则需要精确的时机，可能使敌人露出破绽，便于进行反击。

*   **闪避**：闪避允许玩家通过快速移动避开危险，从而躲避敌人的攻击。它通常与一个无敌帧相关联，以确保有效使用。

这些基础机制可以组合起来，创造出一个基本的战斗体验，让玩家拥有多种进攻和防御选择。



### 高级战斗技巧

在掌握基础之后，高级技巧可以扩展并深化战斗体验。一些例子包括：

*   **连击链**：允许玩家将一系列攻击衔接成流畅、连续的动作。连击可以奖励玩家更高的伤害、更快的攻击速度，甚至在连击链末端触发特殊招式。

*   **耐力管理**：耐力条限制了玩家执行攻击、格挡或闪避等动作的能力。有效管理耐力成为一项战术要素，因为耐力耗尽会使玩家陷入脆弱状态。

*   **特殊攻击与能力**：除了标准招式外，玩家可能获得消耗特殊资源或有冷却时间的独特能力或强力攻击。这些可以为战斗策略增添多样性和深度。

*   **受击反应与击退**：玩家和敌人在被击中时都应有视觉和物理上的反应。击退、眩晕或硬直状态增加了真实感，并允许创造性的战斗流程。

高级战斗机制提供了更广泛的策略选择，增加了游戏深度，能够适应不同的游戏风格和技能水平。

### 实际应用

战斗机制因游戏类型而异，并可在游戏中扮演不同角色：

*   **动作角色扮演游戏**：这类游戏通常采用复杂的连击系统、技能树和特殊攻击，允许玩家根据角色职业和能力选择战斗风格和战术。

*   **射击游戏**：对于包含近战元素的射击游戏，战斗系统可能较为简化但响应迅速，侧重于快速击杀或近距离攻击。

*   **格斗游戏**：格斗游戏通常侧重于连击时机、高级格挡和反击技巧，为玩家提供一套需要精通的详细系统。

*   **潜行动作游戏**：此类游戏的战斗可能强调无声击杀、快速逃脱和策略性接敌，以避免陷入压倒性的劣势。

### 算法概述

一个战斗系统通常包含几个协同工作的关键组件。以下是该系统可能如何运作的概要：

1.  **输入处理**：捕获玩家输入以执行攻击、闪避或防御动作。

2.  **动画控制**：根据输入和角色状态，触发攻击、格挡或闪避的相关动画。

3.  **命中检测**：判断玩家的攻击是否命中敌人，并记录命中。

4.  **伤害计算**：根据玩家的攻击力、敌人的防御力以及任何暴击倍率计算造成的伤害。

5.  **生命值调整**：根据成功的命中、格挡或治疗动作，更新玩家或敌人的生命值。

6.  **反馈与效果**：提供视觉和听觉提示，以指示成功命中、攻击未命中或格挡伤害。

### 代码审查

清单 5-15 定义了 `ACombatManager` 类，管理核心战斗机制，如攻击、格挡和闪避。关键元素包括用于基础伤害的 `AttackDamage`、用于动作管理的 `StaminaCost`，以及用于处理玩家战斗交互的 `PerformAttack()`、`BlockAttack()` 和 `Dodge()` 等函数。

*   **ACombatManager**：管理核心战斗功能，如攻击、格挡和闪避。

*   **AttackDamage**：决定每次攻击造成的基础伤害。

*   **StaminaCost**：指定每个动作消耗的耐力值，影响玩家的持久力。

*   **PerformAttack()**：执行一次标准攻击，计算命中判定和伤害。

*   **BlockAttack()**：启用格挡，减少受到的伤害。

*   **Dodge()**：实现闪避功能，允许玩家暂时躲避攻击。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "CombatManager.generated.h"
UCLASS()
class MYGAME_API ACombatManager : public AActor
{
GENERATED_BODY()
public:
ACombatManager();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat")
float AttackDamage;  // 每次攻击造成的基础伤害
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat")
float StaminaCost;  // 每个动作消耗的耐力
UFUNCTION(BlueprintCallable, Category = "Combat")
void PerformAttack();
UFUNCTION(BlueprintCallable, Category = "Combat")
void BlockAttack();
UFUNCTION(BlueprintCallable, Category = "Combat")
void Dodge();
};
清单 5-15
CombatManager.h
```

清单 5-16 展示了一个实现核心战斗动作的 cpp 文件，其中 `PerformAttack()` 在应用伤害和减少耐力前检查条件，`BlockAttack()` 通过格挡实现伤害减免，而 `Dodge()` 允许闪避，同时消耗标准攻击一半的耐力。

```
#include "CombatManager.h"
// 构造函数
ACombatManager::ACombatManager()
{
PrimaryActorTick.bCanEverTick = true;
AttackDamage = 25.0f;
StaminaCost = 10.0f;
}
// BeginPlay: 初始化战斗设置
void ACombatManager::BeginPlay()
{
Super::BeginPlay();
}
// Tick: 每帧更新
void ACombatManager::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
// PerformAttack: 执行攻击，若成功则造成伤害
void ACombatManager::PerformAttack()
{
if (CanAttack())
{
DealDamage(AttackDamage);
ReduceStamina(StaminaCost);
PlayAttackAnimation();
}
}
// BlockAttack: 格挡时减少伤害
void ACombatManager::BlockAttack()
{
if (CanBlock())
{
ActivateBlock();
PlayBlockAnimation();
}
}
// Dodge: 闪避来袭攻击
void ACombatManager::Dodge()
{
if (CanDodge())
{
Evade();
ReduceStamina(StaminaCost / 2);
PlayDodgeAnimation();
}
}
清单 5-16
CombatManager.cpp
```

本节涵盖了在游戏中创建战斗机制的基础知识，重点是为玩家提供响应迅速且引人入胜的交互。战斗机制对于打造沉浸式体验至关重要，它使每次遭遇都富有意义，并允许多样化的策略。

为了增强战斗动作的真实感和冲击力，开发者可以集成运动扭曲——一个强大的系统，能在播放动画蒙太奇时动态调整角色的位置和旋转。通过使用运动扭曲，闪避、攻击或执行终结技等动作可以在视觉和物理上与场景中的目标同步，提供流畅、电影般的动作，感觉既响应迅速又意图明确。

在扎实理解核心战斗机制和运动驱动增强功能后，下一节将深入探讨生命值与耐力系统。这些系统对于增加游戏深度至关重要，直接影响玩家在战斗场景中的选择、节奏和风险管理。

## 生命值与耐力系统

生命值与耐力系统是维持游戏平衡与节奏的基础。生命值决定了角色的生存能力，而耐力则为物理动作引入了限制，增加了策略元素，鼓励玩家明智地管理资源。这两个系统共同构建了一个评估风险、鼓励谨慎游戏并为玩家决策增添策略层次的框架。



### 生命值与耐力系统的基本用法

一个直观的生命值与耐力系统是任何动作或冒险游戏的基础。在这些系统中：

*   **生命值** 充当玩家的“生命条”。当生命值归零时，角色死亡或游戏失败。

*   **耐力值** 管理诸如冲刺、闪避、攻击等体力消耗大的动作。

基础系统通常包含：

1.  **生命值条**：可视化显示玩家剩余生命值，通常以条状或数字形式呈现。

2.  **耐力值条**：显示玩家的耐力值，该值会因特定动作而消耗，并随时间逐渐恢复。

3.  **恢复机制**：耐力在不使用时通常恢复较快，而生命值恢复（如果启用）则较慢，可能需要道具或技能。

这些系统确保了行动的平衡，防止玩家过度使用强力招式，并鼓励策略性游玩。

### 进阶技巧

进阶的生命值与耐力系统引入了独特功能，例如：

1.  **基于耐力的攻击限制**：某些招式或连招可能消耗更多耐力，促使玩家在使用强力攻击前考虑耐力成本。

2.  **疲劳系统**：长时间处于低耐力状态会降低整体耐力恢复速度，或限制某些行动（如冲刺、跳跃），直到耐力恢复。

3.  **生命状态**：玩家可能根据生命状态承受临时效果（如流血、中毒或护甲降低），需要使用医疗物品或技能来应对。

4.  **动态生命值与耐力恢复**：时间、环境危害或特定增益效果等因素会影响恢复速率。

5.  **环境影响**：不同环境可能影响耐力消耗，例如在寒冷区域或攀爬斜坡时耐力消耗更高。

这些技巧为生命值与耐力系统增添了深度，将其融入游戏的整体策略中，并增强了玩家的沉浸感。

### 实际应用

生命值与耐力系统常用于：

*   **生存游戏**：生命值与耐力管理对生存至关重要，因为采集、狩猎和战斗等活动都消耗大量耐力。

*   **动作角色扮演游戏**：耐力系统限制了战斗和移动，鼓励策略性节奏以及攻击与闪避的平衡使用。

*   **模拟与拟真类游戏**：在注重真实体力消耗的游戏中，耐力模拟了现实中的疲劳感。

### 算法概述

以下是管理生命值与耐力的核心系统的高级概述：

1.  **生命值管理器**：追踪玩家当前生命值，处理伤害输入，并在生命值归零时触发角色死亡。

2.  **耐力值管理器**：监控当前耐力值，处理消耗与恢复，并在耐力不足时限制特定动作。

3.  **恢复逻辑**：管理生命值与耐力随时间恢复的过程，可根据游戏内因素或玩家状态调整速率。

4.  **用户界面**：通过条状、数字或图标显示生命值与耐力状态，为玩家提供实时反馈。

### 代码审查

清单 5-17 使用 `MaxHealth` 和 `CurrentHealth` 追踪生命值，`MaxStamina` 和 `CurrentStamina` 管理耐力值，以及 `StaminaRegenRate` 控制恢复速率。关键函数包括用于减少生命值的 `ApplyDamage()`、用于在动作中扣除耐力的 `ConsumeStamina()`，以及用于随时间恢复耐力的 `RegenerateStamina()`。

*   **MaxHealth** 和 **CurrentHealth**：存储并追踪玩家的生命值。
*   **MaxStamina** 和 **CurrentStamina**：管理玩家的耐力值。
*   **StaminaRegenRate**：控制耐力恢复的速率。
*   **ApplyDamage()**：根据伤害量减少生命值。
*   **ConsumeStamina()**：根据动作的耐力消耗减少耐力值。
*   **RegenerateStamina()**：在未达到最大值时随时间增加耐力值。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "HealthStaminaManager.generated.h"
UCLASS()
class MYGAME_API AHealthStaminaManager : public AActor
{
GENERATED_BODY()
public:
AHealthStaminaManager();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Health")
float MaxHealth;
UPROPERTY(BlueprintReadOnly, Category = "Health")
float CurrentHealth;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stamina")
float MaxStamina;
UPROPERTY(BlueprintReadOnly, Category = "Stamina")
float CurrentStamina;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Regeneration")
float StaminaRegenRate;
UFUNCTION(BlueprintCallable, Category = "Health")
void ApplyDamage(float DamageAmount);
UFUNCTION(BlueprintCallable, Category = "Stamina")
void ConsumeStamina(float StaminaCost);
private:
// 基于计时器的耐力恢复
FTimerHandle StaminaRecoverTimer;
UFUNCTION()
void StaminaRecovery(); // 由计时器定期调用
};
清单 5-17
HealthStaminaManager.h
```

清单 5-18 处理玩家状态的实时更新，其中 `Tick()` 每帧调用 `RegenerateStamina()`，`ApplyDamage()` 减少生命值并检查是否死亡，`ConsumeStamina()` 根据动作扣除耐力，`RegenerateStamina()` 在耐力低于最大值时逐步恢复。

*   **Tick()**：每帧调用 **RegenerateStamina** 以随时间恢复耐力。
*   **ApplyDamage()**：减少生命值并检查玩家是否死亡。
*   **ConsumeStamina()**：根据动作消耗减少耐力值。
*   **RegenerateStamina()**：在耐力低于最大值时逐步恢复。

```
#include "HealthStaminaManager.h"
#include "TimerManager.h"
AHealthStaminaManager::AHealthStaminaManager()
{
PrimaryActorTick.bCanEverTick = true;
MaxHealth = 100.0f;
CurrentHealth = MaxHealth;
MaxStamina = 100.0f;
CurrentStamina = MaxStamina;
StaminaRegenRate = 5.0f;
}
void AHealthStaminaManager::BeginPlay()
{
Super::BeginPlay();
// 启动计时器，每 0.5 秒恢复耐力
GetWorldTimerManager().SetTimer(StaminaRecoverTimer, this, &AHealthStaminaManager::StaminaRecovery, 0.5f, true);
}
void AHealthStaminaManager::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
// 此处不再进行耐力恢复——由计时器处理
}
void AHealthStaminaManager::ApplyDamage(float DamageAmount)
{
CurrentHealth -= DamageAmount;
if (CurrentHealth = StaminaCost)
{
CurrentStamina -= StaminaCost;
}
}
void AHealthStaminaManager::StaminaRecovery()
{
if (CurrentStamina < MaxStamina)
{
CurrentStamina = FMath::Min(CurrentStamina + (StaminaRegenRate * 0.5f), MaxStamina);
}
}
清单 5-18
HealthStaminaManager.cpp
```

生命值与耐力系统对于平衡行动与耐力至关重要，为玩家提供了一种必须谨慎管理的资源，以求得生存和有效战斗。本节涵盖了基础与进阶机制，以及它们在不同游戏类型中的实际应用。你现在已掌握了实现生命值与耐力系统的基础知识，这些系统能为你的游戏玩法增添深度。在下一节中，我们将探讨**技能树与能力**，了解这些元素如何增强角色成长并定制游戏风格。

## 技能树与能力

技能树与能力是许多角色扮演和动作游戏中增强角色成长的核心系统。它们允许玩家通过从一系列能力、天赋或属性中进行选择，来自定义自己的游戏风格。一个设计良好的技能树系统不仅能提供深度，还能鼓励重复可玩性，因为玩家可以尝试不同的构建和应对挑战的方法。



### 技能树的基本结构

一个基础的技能树由通过分支连接的节点组成，每个节点代表一项特定的能力、升级或属性提升。这些节点按层级组织，通常设有前置条件，必须先解锁这些条件才能学习某些技能。

**技能树的核心要素**

1.  **节点**：每个节点代表一项特定的技能或能力。这些能力可以是简单的被动增益（例如，提高生命恢复速度），也可以是复杂的主动技能（例如，一次强力攻击）。

2.  **分支**：一组相互连接的节点，通向不同的路径。一个分支可能代表某种专精方向，例如战斗、魔法或制造。

3.  **前置条件**：某些技能或能力只有在玩家解锁了其他特定能力或达到特定等级后才能解锁。

4.  **解锁与成长**：玩家在游戏进程中通常会获得经验值或其他资源。这些点数被用于在技能树中解锁或升级能力。

### 能力与技能的类型

技能树中的能力大致可分为**主动**和**被动**两类：

1.  **主动能力**
    *   这些能力需要玩家直接操作，例如使用特殊攻击、施放法术或执行闪避动作。

    *   示例包括：
        *   **魔法法术**：火球术、冰霜护盾、传送术
        *   **战斗技巧**：强力打击、连击技、防御姿态
        *   **实用技能**：黑客技术、开锁、制造

2.  **被动能力**
    *   这些能力无需直接操作即可提供持续增益，提升整体属性、抗性，或自动增强某些行动。

    *   示例包括：
        *   **生命恢复**：随时间逐渐恢复生命值
        *   **伤害加成**：增加使用特定武器或技能造成的伤害
        *   **速度提升**：提高移动速度或减少耐力消耗

### 高级技能树技巧

通过融入以下元素，可以使高级技能树系统更具动态性：

1.  **分支路径**
    *   技能树可以提供多条路径供玩家选择，而非单一的线性进程。每条路径侧重于角色的不同方面（例如，攻击、防御、潜行或魔法）。这增加了游戏的可重玩性，并允许构建更专精的角色。

2.  **多分支专精**
    *   一些游戏采用混合技能树，玩家可以选择结合多个技能类别中的能力。例如，一个角色可能同时融合魔法和物理战斗能力，从而创造出独特的玩法风格。

3.  **技能协同**
    *   某些技能与其他技能组合使用时效果更佳。例如，专精于潜行的角色可能会解锁一套与攻击连击技产生协同效应的能力，从而实现更具策略性的战斗方式。

4.  **技能等级**
    *   高阶能力通常要求玩家将低阶能力完全升级。这种渐进式的解锁机制确保了强大能力在游戏进程系统中保持平衡。

5.  **角色特质与亲和力**
    *   除了基础技能外，一些游戏还融入了特质、亲和力或个人品质，这些会影响角色在技能树中的成长。它们可能代表与不同能力相符的特定道德选择或个性特征（例如，“战士”特质增强物理战斗能力，或“贤者”特质增强魔法能力）。

### 实际应用

技能树和能力最常用于：

*   **角色扮演游戏**：允许玩家定义角色的定位，例如坦克、治疗者或伤害输出者
*   **动作冒险游戏**：通过解锁新能力或技巧来增强战斗和探索
*   **生存游戏**：提供有助于资源收集、战斗和生存的技能升级
*   **策略游戏**：通过解锁各种单位、科技或能力来实现战术灵活性

### 算法概述

一个典型的技能树系统涉及管理技能成长、根据条件解锁能力以及向玩家提供反馈。以下是该算法运作方式的概述：

1.  **经验与等级系统**：玩家通过各种行动（例如，战斗、任务、探索）获得经验值。这些点数用于解锁技能树中的技能。

2.  **技能解锁**：当满足特定前置条件时（例如，达到特定等级或解锁低阶能力），能力即被解锁。

3.  **主动能力激活**：主动技能根据玩家的操作触发，并伴有冷却时间或资源管理（例如，耐力、法力值）。

4.  **被动效果**：被动能力一旦解锁便持续生效，不断影响玩家的属性或能力。



### 审查代码

以下是一个如何在虚幻引擎中使用 C++ 实现简单技能树和技能系统的示例。

清单 5-19 通过 `AvailableSkills`（所有可解锁技能）、`UnlockedSkills`（追踪已习得技能）以及 `UnlockSkill()`（授予新技能）和 `UseSkill()`（在游戏过程中激活技能）等函数来管理技能系统。

*   **AvailableSkills**：所有可解锁技能的列表
*   **UnlockedSkills**：玩家已解锁技能的列表
*   **UnlockSkill()**：当玩家满足条件时，用于解锁指定技能的函数
*   **UseSkill()**：用于激活技能的函数

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "SkillTreeManager.generated.h"
UCLASS()
class MYGAME_API ASkillTreeManager : public AActor
{
GENERATED_BODY()
public:
ASkillTreeManager();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
PROPERTY(EditAnywhere, BlueprintReadWrite, Category="SkillTree")
TArray AvailableSkills;
UPROPERTY(BlueprintReadOnly, Category="SkillTree")
TArray UnlockedSkills;
UFUNCTION(BlueprintCallable, Category="SkillTree")
void UnlockSkill(class USkill* Skill);
UFUNCTION(BlueprintCallable, Category="SkillTree")
void UseSkill(class USkill* Skill);
};
清单 5-19
SkillTreeManager.h
```

清单 5-20 实现了技能系统逻辑，其中 `UnlockSkill()` 负责验证并将新技能添加到已解锁列表，而 `UseSkill()` 则在技能已解锁的情况下执行相应操作。

*   **UnlockSkill()**：检查技能是否已解锁，若未解锁则将其添加到已解锁列表
*   **UseSkill()**：如果技能已解锁则执行该技能，允许玩家执行与该技能相关的操作

```
#include "SkillTreeManager.h"
#include "Skill.h"
ASkillTreeManager::ASkillTreeManager()
{
PrimaryActorTick.bCanEverTick = true;
}
void ASkillTreeManager::BeginPlay()
{
Super::BeginPlay();
}
void ASkillTreeManager::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ASkillTreeManager::UnlockSkill(USkill* Skill)
{
if (Skill && !UnlockedSkills.Contains(Skill))
{
UnlockedSkills.Add(Skill);
// 触发任何额外操作，例如更新 UI
}
}
void ASkillTreeManager::UseSkill(USkill* Skill)
{
if (UnlockedSkills.Contains(Skill))
{
// 应用技能效果（例如，施放法术或提升属性）
}
}
清单 5-20
SkillTreeManager.cpp
```

技能树和技能是角色成长的核心系统，为玩家提供了根据自己偏好的玩法风格自由定制和专精角色的空间。通过有效实现技能树和技能，你可以创造一种引人入胜且回报丰厚的体验，让玩家持续投入于角色的成长。

接下来，我们将探索角色自定义功能，这是一个关键特性，允许玩家个性化他们的虚拟形象，调整外观、装备，甚至技能，以匹配他们独特的偏好和游戏风格。

## 角色自定义

角色自定义是现代游戏设计中最吸引人的方面之一，它允许玩家根据自己的偏好塑造游戏中的虚拟形象。此功能提供了调整视觉方面的机会，例如外观、服装和装备，以及影响游戏玩法的更深层次修改，例如选择特定的技能或装备来配合玩家偏好的玩法风格。

### 基本用法

在最简单的形式中，角色自定义允许玩家修改视觉特征，使他们能够更改以下方面：

*   **面部特征**：调整面部结构、肤色、眼睛、头发颜色和发型
*   **体型**：自定义身体形状和尺寸，有时还包括更详细的选项，如肌肉线条或身高
*   **服装和护甲**：装备不同的服装或护甲部件，这些部件在外观和功能上可能有所不同
*   **配饰**：添加额外的细节，如纹身、伤疤、眼镜或其他装饰物

这些选项通常通过用户友好的界面来处理，例如角色创建界面，玩家可以在其中浏览菜单或使用滑块来微调其虚拟形象的外观。一些游戏还提供预设的自定义选项，提供具有一组预定义特征的不同角色原型。

### 高级自定义

为了获得更深入的游戏沉浸感，高级角色自定义可以超越外观，扩展到直接影响游戏机制的方面：

*   **技能选择**：玩家可以从一系列特殊能力中进行选择，决定其角色在战斗、探索或解决问题中的表现。这些能力可以包括独特的攻击、被动加成或特殊动作，如潜行或魔法。
*   **属性和数值**：玩家可以选择将点数投入到各种属性中，例如力量、敏捷、智力等。这使得角色能够在游戏的某些领域变得更加专精，从而影响他们与世界的互动方式。
*   **装备和配置**：提供多种多样的武器、工具和护甲，让玩家可以灵活地自定义其战斗风格。一些游戏允许玩家选择特定的装备，这些装备不仅会改变角色的外观，还能提供实际的好处，例如增强防御或特殊攻击。
*   **对话和行为选择**：一些角色扮演游戏和冒险游戏允许玩家选择角色如何与非玩家角色互动，这可以改变故事情节以及游戏世界对玩家的反应。

### 实际应用

角色自定义被用于许多游戏类型中，每种类型都以独特的方式应用它：

*   **角色扮演游戏**：在角色扮演游戏中，角色自定义通常与叙事和游戏玩法相关联。它允许玩家与主角建立个人联系，并做出反映其选择的游戏决策。
*   **生存游戏**：在生存游戏中，自定义可能对于根据玩家收集的物品或面临的挑战来发展角色的技能或外观至关重要。
*   **第一人称和第三人称射击游戏**：在射击游戏中，自定义通常扩展到武器配置，让玩家控制他们使用的武器类型以及如何为每个任务或战斗进行装备。
*   **格斗游戏**：格斗游戏中的自定义可以影响美学特征（例如皮肤或服装）和战斗能力，允许玩家根据自己的策略或风格定制角色。

### 算法概述

要实现角色自定义，你必须创建一个支持多层个性化的系统。以下是所涉及的主要系统的概述：

1.  **外观系统**：管理角色自定义的所有视觉方面，从面部特征到服装。该系统与各种资源（纹理、网格体、动画）配合工作，以反映玩家所做的更改。
2.  **数值/属性系统**：追踪角色的能力和进度，允许玩家根据其选择提升属性或解锁新能力。
3.  **装备系统**：处理玩家的库存和已装备物品，确保他们选择的任何装备都能影响角色的外观和游戏机制。
4.  **对话/行为系统**：如果适用，该系统管理玩家的选择如何影响对话选项和与非玩家角色的互动，从而相应地改变叙事和游戏玩法。



### 审查代码

清单 5-21 和 5-22 定义了 `ACharacterCustomizationManager` 类，该类负责角色外观和装备的自定义。它包含用于骨骼网格体引用的 `CharacterMesh`、用于可选视觉选项的 `AvailableSkinTones`，以及用于追踪已选装备的 `SelectedWeapon`。诸如 `ApplyAppearanceChanges()` 和 `ApplyWeaponSelection()` 之类的函数会根据玩家输入应用这些自定义设置。

```
#include "CharacterCustomizationManager.h"
#include "Components/SkeletalMeshComponent.h"
#include "Engine/World.h"
#include "Weapon.h"
// 构造函数：设置默认值
ACharacterCustomizationManager::ACharacterCustomizationManager()
{
PrimaryActorTick.bCanEverTick = true;
Strength = 10;  // 默认值
Agility = 10;   // 默认值
}
// BeginPlay：游戏开始时调用
void ACharacterCustomizationManager::BeginPlay()
{
Super::BeginPlay();
}
// Tick：每帧调用
void ACharacterCustomizationManager::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
// ApplyAppearanceChanges：根据玩家选择更改肤色
void ACharacterCustomizationManager::ApplyAppearanceChanges(int32 SkinToneIndex)
{
if (AvailableSkinTones.IsValidIndex(SkinToneIndex))
{
CharacterMesh->SetMaterial(0, AvailableSkinTones[SkinToneIndex]);
}
}
// ApplyWeaponSelection：更新已选武器
void ACharacterCustomizationManager::ApplyWeaponSelection(AWeapon* Weapon)
{
SelectedWeapon = Weapon;
}
清单 5-22
CharacterCustomizationManager.cpp
```

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "CharacterCustomizationManager.generated.h"
UCLASS()
class MYGAME_API ACharacterCustomizationManager : public AActor
{
GENERATED_BODY()
public:
ACharacterCustomizationManager();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Appearance")
class USkeletalMeshComponent* CharacterMesh; // 角色的网格体
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Appearance")
TArray AvailableSkinTones; // 角色可用的肤色
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Equipment")
class AWeapon* SelectedWeapon; // 玩家选择的武器
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
int32 Strength; // 角色的力量属性
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
int32 Agility; // 角色的敏捷属性
UFUNCTION(BlueprintCallable, Category = "Customization")
void ApplyAppearanceChanges(int32 SkinToneIndex);
UFUNCTION(BlueprintCallable, Category = "Customization")
void ApplyWeaponSelection(AWeapon* Weapon);
};
清单 5-21
CharacterCustomizationManager.h
```

在本章中，我们探讨了**角色自定义**的关键要素，让玩家能够个性化定制游戏内角色的外观、装备和能力。该系统增强了玩家的沉浸感，使玩家与角色建立更深层次的联系，并提供量身定制的游戏体验。无论是视觉调整、技能选择还是装备自定义，角色自定义都赋予了玩家根据自己独特风格调整游戏玩法的自由。

## 总结

在掌握了角色自定义的基础知识后，我们现在将转向战斗机制。在下一章中，我们将探讨战斗的各个方面，从基本的近战和远程战斗，到 Boss 战、特殊招式以及战斗 AI 的复杂性。理解这些机制对于创建引人入胜、动态十足的战斗系统至关重要，这样的系统既能挑战玩家，又能让他们沉浸在动作之中。

