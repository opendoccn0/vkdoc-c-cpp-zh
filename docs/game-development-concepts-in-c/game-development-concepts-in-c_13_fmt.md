# 10. 网络与多人游戏

在现代游戏中，网络和多人游戏系统构成了连接全球玩家的互动体验的支柱。本章深入探讨开发多人游戏的复杂性，研究如何同步游戏状态、管理玩家交互以及实现用于通信和匹配的先进系统。网络不仅仅是实现连接，更是为了确保玩家在不同平台和环境中的无缝且引人入胜的体验。

通过理解核心网络原理，开发者可以创建能够精确高效地处理实时交互的游戏。本章重点介绍管理延迟、维护服务器权威以及实现稳健的匹配和通信系统的技术。无论你是在设计合作游戏还是竞技性多人游戏体验，掌握这些网络基础知识都至关重要。

网络和多人游戏系统对于创造动态且引人入胜的游戏体验至关重要。它们使玩家能够实时连接、竞争和合作，将全球社区聚集在一起。从与朋友的休闲比赛到大型竞技锦标赛，网络是驱动社交和互动游戏玩法的基础。掌握多人游戏开发使创作者能够提供无缝且沉浸式的体验，在数字世界中促进连接和竞争。

本章探讨了多人游戏开发的关键方面，包括基本网络概念、玩家同步和实时交互。我们将深入探讨设计多人游戏模式、构建大厅系统、管理延迟补偿以及实现语音和文本通信。在本章结束时，你将掌握创建安全、响应迅速且沉浸式的多人游戏体验所需的知识。

## 基本网络概念

网络通过允许设备实时通信和共享数据，构成了多人游戏的支柱。理解网络的基本概念对于构建可靠且高效的多人游戏系统至关重要。

### 基本网络概念的重要性

以下是掌握网络基础知识对游戏开发者至关重要的原因：
*   **无缝通信**：确保客户端和服务器之间的数据流一致
*   **可靠的游戏体验**：最大限度地减少由连接问题引起的中断
*   **可扩展的系统**：为处理大量玩家奠定基础
*   **安全性**：保护数据并确保公平游戏

### 基本网络概念的核心组件

关键方面包括：
*   **客户端-服务器模型**：一种架构，其中服务器托管游戏世界，客户端（玩家）连接到它
*   **点对点（P2P）网络**：一种去中心化的方法，每个设备直接与其他设备通信
*   **延迟与 Ping**：衡量数据在设备之间传输所需的时间
*   **数据包**：在玩家和服务器之间发送的数据单元
*   **协议**：数据传输的规则，例如 TCP（可靠）和 UDP（快速）

### 审查代码

清单 10-1 介绍了一个基础的网络管理器类，它是处理虚幻引擎中多人连接的基础。此设置对于实现玩家通信和跨网络同步游戏状态至关重要。

*   `EstablishConnection()`：一个蓝图可调用函数，用于发起网络连接，例如加入服务器或主机
*   `ANetworkingManager`：负责管理网络逻辑和事件的类

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "NetworkingManager.generated.h"
UCLASS()
class MYGAME_API ANetworkingManager : public AActor
{
GENERATED_BODY()
public:
ANetworkingManager();
protected:
virtual void BeginPlay() override;
public:
virtual void Tick(float DeltaTime) override;
UFUNCTION(BlueprintCallable, Category = "Networking")
void EstablishConnection();
};
Listing 10-1
NetworkingManager.h
```

清单 10-2 展示了网络管理器的运行时行为，说明了它如何模拟建立连接并记录网络活动。此设置为更复杂的多人游戏功能奠定了基础。

*   `EstablishConnection()`：向控制台输出一条日志，模拟网络连接的发起。此函数作为未来真实网络逻辑的占位符。
*   `UE_LOG()`：用于在输出日志中打印调试信息，指示网络处理过程处于活动状态。

```
#include "NetworkingManager.h"
ANetworkingManager::ANetworkingManager()
{
PrimaryActorTick.bCanEverTick = true;
}
void ANetworkingManager::BeginPlay()
{
Super::BeginPlay();
}
void ANetworkingManager::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
}
void ANetworkingManager::EstablishConnection()
{
UE_LOG(LogTemp, Warning, TEXT("Establishing Connection..."));
// Simulated connection logic
}
Listing 10-2
NetworkingManager.cpp
```

#### 使用示例

要创建一个功能性的多人游戏大厅，`EstablishConnection()` 函数将被扩展以包含实际的网络设置逻辑，例如连接到远程服务器或初始化 P2P 连接。

理解基本的网络概念是创建健壮的多人游戏的第一步。掌握这些基础知识能确保流畅、安全且可扩展的游戏体验。在下一节中，我们将深入探讨玩家同步，以实现无缝的实时交互。

## 玩家同步

玩家同步确保多人游戏中的所有参与者共享对游戏世界的相同视图。通过在不同设备间精确复制玩家的位置、动作和状态，它实现了无缝交互和连贯的游戏体验。

### 玩家同步的重要性

以下是同步在多人游戏中至关重要的原因：
*   **一致性**：在所有玩家之间维护共享的游戏状态
*   **实时交互**：允许玩家之间进行流畅的移动和操作
*   **公平游戏**：防止可能导致不公平优势的同步问题
*   **沉浸感**：为玩家提供可信且引人入胜的多人游戏体验

### 玩家同步的核心组件

关键要素包括：
*   **位置和旋转更新**：确保玩家移动在所有客户端上保持一致
*   **状态复制**：同步玩家动作，如射击、跳跃或与物体交互
*   **插值与预测**：为遇到延迟的客户端平滑移动
*   **权限管理**：决定客户端还是服务器控制更新
*   **增量时间调整**：考虑不同的帧率以确保统一的游戏体验

### 审查代码

清单 10-3 展示了一个玩家同步组件的运行时行为。该系统利用虚幻引擎的复制系统，确保玩家的位置和旋转在所有连接的客户端上持续更新。

*   `UpdatePositionAndRotation()`：一个自定义函数，旨在更新玩家的位置和旋转以实现网络同步。
*   `PlayerPosition`：存储玩家的当前位置，并标记为复制以确保网络一致性。
*   `PlayerRotation`：存储玩家的当前朝向，同样在网络间复制。
*   `Replicated`：`UPROPERTY(Replicated)` 说明符确保在多人游戏中变量自动从服务器同步到客户端。对于角色移动，虚幻引擎已通过 `CharacterMovementComponent` 提供了健壮的系统，该组件开箱即用地处理复制和预测。

```
#pragma once
#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "PlayerSyncComponent.generated.h"
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class MYGAME_API UPlayerSyncComponent : public UActorComponent
{
GENERATED_BODY()
public:
UPlayerSyncComponent();
protected:
virtual void BeginPlay() override;
public:
virtual void TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction) override;
UPROPERTY(Replicated, BlueprintReadWrite, Category = "Synchronization")
FVector PlayerPosition;
UPROPERTY(Replicated, BlueprintReadWrite, Category = "Synchronization")
FRotator PlayerRotation;
void UpdatePositionAndRotation();
};
Listing 10-3
PlayerSyncComponent.h
```

清单 10-4 通过处理复制和运行时更新，完成了玩家同步系统的实现。它确保所有连接的客户端实时接收到准确的玩家位置和旋转数据。

- `SetIsReplicatedByDefault(true)`：在构造函数中调用，以确保整个组件默认设置为跨网络复制
- `GetLifetimeReplicatedProps()`：重写虚幻的复制函数，以明确标记`PlayerPosition`和`PlayerRotation`用于网络同步
- `UpdatePositionAndRotation()`：更新位置和旋转值，然后这些值可以跨网络传输，以确保客户端和服务器之间的一致性

```cpp
#include "PlayerSyncComponent.h"
#include "Net/UnrealNetwork.h"
UPlayerSyncComponent::UPlayerSyncComponent()
{
    PrimaryComponentTick.bCanEverTick = true;
    SetIsReplicatedByDefault(true);
}
void UPlayerSyncComponent::BeginPlay()
{
    Super::BeginPlay();
}
void UPlayerSyncComponent::TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(DeltaTime, TickType, ThisTickFunction);
    if (GetOwnerRole() == ROLE_AutonomousProxy)
    {
        UpdatePositionAndRotation();
    }
}
void UPlayerSyncComponent::UpdatePositionAndRotation()
{
    PlayerPosition = GetOwner()->GetActorLocation();
    PlayerRotation = GetOwner()->GetActorRotation();
}
void UPlayerSyncComponent::GetLifetimeReplicatedProps(TArray& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(UPlayerSyncComponent, PlayerPosition);
    DOREPLIFETIME(UPlayerSyncComponent, PlayerRotation);
}
```
`Listing 10-4 PlayerSyncComponent.cpp`

### 使用示例

当玩家移动时，其位置和旋转会在本地更新，然后复制到其他客户端，确保所有玩家实时看到相同的移动。

玩家同步对于提供无缝的多人游戏体验至关重要。通过有效地复制玩家状态和动作，开发者可以消除同步问题，并提供流畅、实时的交互。下一节将重点介绍网络化玩家交互，增强玩家在共享游戏世界中的互动方式。

## 网络化玩家交互

网络化玩家交互是多人在线游戏的核心支柱，它使玩家能够以有意义的方式相互互动并与游戏世界互动。从物品交易到协作任务和竞争行为，交互设计必须确保在所有连接的设备上流畅运行。

### 网络化玩家交互的重要性

以下是这些交互至关重要的原因：

- **协作与竞争**：鼓励团队合作与对抗，这是多人在线体验的核心
- **沉浸感**：通过创建共享且有影响力的交互，加深玩家的参与度
- **动态玩法**：促进多样化的机制，如交易、战斗和合作解谜

### 网络化玩家交互的核心组件

关键要素包括：

- **事件复制**：确保所有玩家都能看到动作（例如，拾取物品）
- **所有权管理**：决定哪个玩家控制某个对象
- **交互范围**：定义发生交互所需的距离
- **延迟处理**：最小化交互过程中网络延迟的影响
- **冲突解决**：管理来自多个玩家的同时操作（例如，双方都试图拾取同一物品）

### 远程过程调用（RPC）与网络代理

在深入探讨清单 10-5 和 10-6 之前，理解虚幻引擎中远程过程调用（RPC）的概念非常重要：

- **服务器 RPC (`UFUNCTION(Server, Reliable)`)**：这些函数在服务器上执行，但可由客户端调用。用于权威性操作，如交互或战斗。
- **多播 RPC (`UFUNCTION(NetMulticast, Reliable)`)**：在服务器上执行，然后广播给所有客户端。非常适合同步视觉/音频反馈。
- **验证函数**：确保客户端发起的 RPC 调用的完整性，以防止作弊。
- **代理**：虚幻引擎使用自主代理和模拟代理来管理权威性和复制。自主代理（通常是本地玩家）可以请求操作。模拟代理（其他客户端）接收复制的更新。

### 审查代码

清单 10-5 引入了一个网络化交互组件，该组件使用远程过程调用（RPC）来协调服务器和客户端之间的操作。

- `Server_Interact()`：一个服务器 RPC，执行安全、权威的交互逻辑
- `Multicast_PlayInteractionEffect()`：向所有客户端广播视觉/音频提示
- **服务器验证 (`WithValidation`)**：防止来自客户端的无效或恶意 RPC 调用

```cpp
#pragma once
#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "PlayerInteractionComponent.generated.h"
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class MYGAME_API UPlayerInteractionComponent : public UActorComponent
{
    GENERATED_BODY()
public:
    UPlayerInteractionComponent();
protected:
    virtual void BeginPlay() override;
public:
    UFUNCTION(Server, Reliable, WithValidation)
    void Server_Interact(AActor* TargetActor);
    UFUNCTION(NetMulticast, Reliable)
    void Multicast_PlayInteractionEffect(AActor* TargetActor);
};
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class MYGAME_API UPlayerInteractionComponent : public UActorComponent
{
    GENERATED_BODY()
public:
    UPlayerInteractionComponent();
protected:
    virtual void BeginPlay() override;
public:
    UFUNCTION(Server, Reliable, WithValidation)
    void Server_Interact(AActor* TargetActor);
    UFUNCTION(NetMulticast, Reliable)
    void Multicast_PlayInteractionEffect(AActor* TargetActor);
};
```
`清单 10-5 PlayerInteractionComponent.h`

清单 10-6 通过实现可靠多人在线交互所需的服务器-客户端通信流程，最终完成了玩家交互组件。

- `Server_Interact()`：确保只有服务器处理关键游戏逻辑，如拾取物品或解锁门
- `Multicast_PlayInteractionEffect()`：确保所有客户端看到或听到相同的交互结果
- **验证**：防范来自客户端的未经授权或格式错误的输入


# 多人在线游戏架构

## 玩家交互组件

以下代码实现了基础的玩家交互组件，用于处理客户端到服务器的交互请求及效果广播。

```
#include "PlayerInteractionComponent.h"
#include "Net/UnrealNetwork.h"
UPlayerInteractionComponent::UPlayerInteractionComponent()
{
PrimaryComponentTick.bCanEverTick = false;
}
void UPlayerInteractionComponent::BeginPlay()
{
Super::BeginPlay();
}
void UPlayerInteractionComponent::Server_Interact_Implementation(AActor* TargetActor)
{
if (TargetActor)
{
// 执行交互逻辑
Multicast_PlayInteractionEffect(TargetActor);
}
}
bool UPlayerInteractionComponent::Server_Interact_Validate(AActor* TargetActor)
{
return true;
}
void UPlayerInteractionComponent::Multicast_PlayInteractionEffect(AActor* TargetActor)
{
if (TargetActor)
{
// 在此处播放视觉或音效
}
}
```
> 清单 10-6 PlayerInteractionComponent.cpp

### 使用示例

当玩家在多人在线游戏中打开一个宝箱时：

*   该操作通过`Server_Interact()`发送到服务器。

*   服务器验证该操作并更新游戏状态。

*   反馈（例如，声音或动画）通过`Multicast_PlayInteractionEffect()`广播给所有客户端。

网络化玩家交互构成了有意义的多人在线游戏玩法的基础。通过确保一致性、公平性和响应性，这些系统创造了无缝且引人入胜的体验。下一节将探讨多人在线游戏模式，深入探讨如何构建多样且激动人心的游戏场景。

## 多人在线游戏模式

多人在线游戏模式定义了玩家在游戏中如何互动的结构，为体验设定了规则、目标和动态。无论是基于团队的竞争、合作游戏，还是大乱斗，设计良好的游戏模式都能增强玩家的参与度和可重玩性。

### 多人在线游戏模式的重要性

多人在线游戏模式对于塑造玩家的体验、参与度和满意度至关重要。提供多样化的游戏模式有助于开发者迎合不同的游戏风格、技能水平和社交偏好。例如，一些玩家可能喜欢快节奏的竞争性游戏，而另一些玩家则更喜欢合作目标或与朋友一起休闲探索。多样化的模式还能通过提供新的挑战和动态来增加可重玩性。轮换不同的目标和格式能让玩家长期保持投入，并鼓励他们定期回归游戏。无论是策略性的夺旗战还是混乱的大逃杀，每种模式都为游戏循环带来了独特的节奏和感觉。

### 多人在线游戏模式的常见类型

多人在线游戏中有几种常见的模式类型，例如：

*   **团队死亡竞赛（TDM）**：玩家组成团队，竞争获得最高的击杀数。

*   **夺旗模式（CTF）**：团队试图夺取并带回敌方旗帜到己方基地。

*   **大逃杀**：玩家在逐渐缩小的游戏区域内战斗，成为最后的幸存者。

*   **合作模式**：玩家共同努力实现目标或击败 AI 敌人。

*   **目标导向模式**：团队竞争完成特定任务，例如占领控制点。

### 多人在线游戏模式的关键要素

多人在线游戏模式的主要要素包括：

*   **目标管理**：追踪目标，例如击杀数或夺旗数

*   **玩家队伍分配**：动态平衡队伍，确保公平竞争

*   **胜利条件**：定义比赛何时以及如何结束

*   **游戏模式规则**：自定义设置，如重生时间、回合限制和计分方式

*   **事件同步**：确保关键事件（例如，夺旗）在所有客户端上保持一致

### 审查代码

清单 10-7 介绍了一个基础的多人在线游戏模式类，它支持队伍分配和服务器权威的比赛控制。该类构成了管理竞技或合作类多人游戏体验的骨干，实现了结构化的队伍对战和比赛结束处理。

*   `AssignTeams()`：一个可调用函数，用于将玩家分配到两个队伍中，帮助在新玩家加入或重生时动态平衡游戏。

*   `Server_EndMatch()`：一个服务器端可靠函数，用于结束比赛并判定获胜队伍，从而允许在网络间安全地更新游戏状态。

*   `TeamOnePlayers`/`TeamTwoPlayers`：内部数组，用于存储每个队伍的玩家控制器，辅助实现特定队伍的逻辑，如计分、生成或通信。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "MultiplayerGameMode.generated.h"
UCLASS()
class MYGAME_API AMultiplayerGameMode : public AGameModeBase
{
GENERATED_BODY()
public:
AMultiplayerGameMode();
UFUNCTION(BlueprintCallable, Category = "GameMode")
void AssignTeams();
UFUNCTION(Server, Reliable, WithValidation)
void Server_EndMatch(bool bTeamOneWins);
protected:
virtual void BeginPlay() override;
private:
TArray TeamOnePlayers;
TArray TeamTwoPlayers;
};
```
> 清单 10-7 MultiplayerGameMode.h

清单 10-8 通过实现队伍分配和比赛结束功能，最终确定了多人游戏模式的逻辑。这段代码定义了多人比赛系统的运行时行为，并确保使用服务器权威方法在客户端之间进行正确的同步。

*   `BeginPlay()`：在比赛开始时自动调用`AssignTeams()`以将玩家分配到队伍中。

*   `AssignTeams()`：遍历所有已连接的玩家控制器，并在第一队和第二队之间交替分配，确保平衡。

*   `Server_EndMatch()`：一个服务器端函数，用于宣布比赛获胜者并记录结果。你可以扩展此函数以包含 UI 更新、奖励或比赛过渡。

*   `Server_EndMatch_Validate()`：提供基本验证，允许服务器接受结束比赛的调用。

```
#include "MultiplayerGameMode.h"
#include "GameFramework/PlayerController.h"
#include "Net/UnrealNetwork.h"
AMultiplayerGameMode::AMultiplayerGameMode()
{
PrimaryActorTick.bCanEverTick = false;
}
void AMultiplayerGameMode::BeginPlay()
{
Super::BeginPlay();
AssignTeams();
}
void AMultiplayerGameMode::AssignTeams()
{
TArray AllPlayers;
GetWorld()->GetPlayerControllerIterator().GetAll(AllPlayers);
for (int32 i = 0; i < AllPlayers.Num(); ++i)
{
if (i % 2 == 0)
{
TeamOnePlayers.Add(AllPlayers[i]);
}
else
{
TeamTwoPlayers.Add(AllPlayers[i]);
}
}
}
void AMultiplayerGameMode::Server_EndMatch_Implementation(bool bTeamOneWins)
{
FString Winner = bTeamOneWins ? TEXT("Team One") : TEXT("Team Two");
UE_LOG(LogTemp, Log, TEXT("%s wins the match!"), *Winner);
}
bool AMultiplayerGameMode::Server_EndMatch_Validate(bool bTeamOneWins)
{
return true;
}
```
> 清单 10-8 MultiplayerGameMode.cpp

### 使用示例

在团队死亡竞赛场景中：

*   使用`AssignTeams()`将玩家均匀分配到第一队和第二队。

*   当击杀被记录时，游戏模式会追踪每个队伍的得分。

*   当一队达到目标分数时，`Server_EndMatch()`宣布获胜者并结束比赛。


多人游戏模式通过定义游戏的规则、目标和动态来塑造玩家体验。通过提供多样化且精心设计的模式，开发者可以满足广泛的玩家偏好，确保持久的参与度。接下来，我们将探讨大厅系统，这是通往无缝多人游戏体验的门户。

## 大厅系统

大厅系统是多人游戏的入口点，玩家在此聚集、准备并在加入比赛前自定义他们的体验。一个设计良好的大厅能确保流畅的匹配、队伍组织和赛前互动。

### 大厅系统的重要性

以下是健壮的大厅系统至关重要的原因：
*   `无缝的比赛准备`：允许玩家设置偏好，例如游戏模式和队伍选择。
*   `玩家互动`：通过聊天或表情符号提供社交空间。
*   `可自定义选项`：让玩家调整装备、皮肤或其他设置。
*   `准备就绪检查`：确保所有玩家在游戏开始前都已准备就绪。

### 大厅系统的关键特性

任何游戏的大厅系统的关键要素：
*   `玩家列表`：显示所有已连接的玩家。
*   `队伍分配`：将玩家组织成队伍或小组。
*   `游戏设置`：允许主机配置比赛选项。
*   `准备系统`：追踪玩家是否准备好开始游戏。
*   `聊天功能`：促进玩家之间的交流。
*   `比赛倒计时`：当所有玩家准备就绪或主机发起时开始游戏。

### 审查代码

清单 10-9 介绍了一个多人游戏大厅系统的核心结构。该设置管理玩家在游戏前环境中的连接，并通过服务器端验证为比赛开始逻辑做准备。
*   `AddPlayer()`：当玩家加入时，将新的玩家控制器添加到大厅的玩家列表中
*   `RemovePlayer()`：当玩家离开大厅时，从列表中移除该玩家控制器
*   `Server_StartMatch()`：服务器授权函数，用于开始比赛，确保满足玩家准备就绪等条件
*   `AllPlayersReady()`：一个私有辅助函数，用于在开始比赛前检查所有玩家是否准备就绪

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "LobbySystem.generated.h"
UCLASS()
class MYGAME_API ALobbySystem : public AGameModeBase
{
GENERATED_BODY()
public:
ALobbySystem();
UFUNCTION(BlueprintCallable, Category = "Lobby")
void AddPlayer(APlayerController* NewPlayer);
UFUNCTION(BlueprintCallable, Category = "Lobby")
void RemovePlayer(APlayerController* ExitingPlayer);
UFUNCTION(Server, Reliable, WithValidation)
void Server_StartMatch();
protected:
virtual void BeginPlay() override;
private:
TArray ConnectedPlayers;
bool AllPlayersReady() const;
};
```
清单 10-9 `LobbySystem.h`

清单 10-10 展示了一个多人游戏大厅系统的运行时实现。它管理玩家的进入和退出，检查准备就绪条件，并允许服务器在满足条件时启动比赛。
*   `AddPlayer()`：向大厅添加新玩家并记录当前人数
*   `RemovePlayer()`：从列表中移除玩家并更新大厅状态
*   `AllPlayersReady()`：一个占位函数，用于判断是否有足够玩家开始比赛
*   `Server_StartMatch()`：在服务器上执行以验证条件并开始比赛，记录成功或失败
*   `UE_LOG()`：在输出日志中提供运行时反馈，用于调试或监控大厅活动

```cpp
#include "LobbySystem.h"
#include "Net/UnrealNetwork.h"
ALobbySystem::ALobbySystem()
{
PrimaryActorTick.bCanEverTick = false;
}
void ALobbySystem::BeginPlay()
{
Super::BeginPlay();
}
void ALobbySystem::AddPlayer(APlayerController* NewPlayer)
{
if (NewPlayer)
{
ConnectedPlayers.Add(NewPlayer);
UE_LOG(LogTemp, Log, TEXT("Player added. Total players: %d"), ConnectedPlayers.Num());
}
}
void ALobbySystem::RemovePlayer(APlayerController* ExitingPlayer)
{
if (ExitingPlayer)
{
ConnectedPlayers.Remove(ExitingPlayer);
UE_LOG(LogTemp, Log, TEXT("Player removed. Total players: %d"), ConnectedPlayers.Num());
}
}
bool ALobbySystem::AllPlayersReady() const
{
// Placeholder logic to check if all players are ready.
return ConnectedPlayers.Num() >= 2;
}
void ALobbySystem::Server_StartMatch_Implementation()
{
if (AllPlayersReady())
{
UE_LOG(LogTemp, Log, TEXT("All players ready. Starting match!"));
// Logic to transition to the game level.
}
else
{
UE_LOG(LogTemp, Warning, TEXT("Not all players are ready."));
}
}
bool ALobbySystem::Server_StartMatch_Validate()
{
return true;
}
```
清单 10-10 `LobbySystem.cpp`

## 使用示例

以下是我们如何使用这段代码：
*   玩家使用`AddPlayer()`连接到大厅。
*   准备就绪系统检查所有玩家是否已准备就绪。
*   准备就绪后，主机触发`Server_StartMatch()`开始游戏。

大厅系统充当多人游戏的组织中心，提供结构化和顺畅的比赛过渡。通过提供队伍分配、聊天和准备状态跟踪等功能，它们增强了多人游戏体验。接下来，我们将讨论网络化 AI 及其在多人游戏中的作用。

## 网络化 AI

在多人游戏中，AI 实体（如敌人、NPC 或环境元素）需要在所有客户端上表现一致。网络化 AI 确保这些元素在多人环境中同步、响应迅速且性能可靠。

### 网络化 AI 的重要性

网络化 AI 至关重要，原因如下：
*   `一致性`：确保所有玩家看到相同的 AI 行为，无论其客户端如何
*   `公平性`：通过防止利用漏洞或状态不同步来维持平衡
*   `沉浸感`：提供一个连贯的游戏世界，其中 AI 行为可预测且可靠

### 网络化 AI 的关键特性

网络化 AI 的关键特性：
*   `服务器端权威`：服务器控制 AI 行为，确保跨客户端的一致性。
*   `复制`：AI 状态和动作被发送到所有连接的玩家。
*   `寻路与决策`：基于服务器的逻辑确保统一的 AI 响应。
*   `事件处理`：AI 实时响应玩家动作或环境变化。

### 审查代码

清单 10-11 介绍了网络化 AI 管理器的基础结构。该类确保服务器发出的 AI 移动命令通过复制在所有客户端上得到反映。
*   `Server_MoveAI()`：在权威服务器上执行移动命令，以确保跨网络的一致性
*   `AIActorLocation`：一个复制的变量，保存 AI 角色的当前位置，并在客户端之间同步
*   `OnRep_AIActorLocation()`：当 `AIActorLocation` 更新时，在客户端自动触发的通知函数，允许客户端对移动变化做出响应

## 网络化 AI 管理器

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "NetworkedAIManager.generated.h"

UCLASS()
class MYGAME_API ANetworkedAIManager : public AActor
{
    GENERATED_BODY()
public:
    ANetworkedAIManager();

    UFUNCTION(Server, Reliable, WithValidation)
    void Server_MoveAI(FVector NewLocation);

protected:
    virtual void BeginPlay() override;

private:
    UPROPERTY(Replicated)
    FVector AIActorLocation;

    UFUNCTION()
    void OnRep_AIActorLocation();
};
```

清单 10-11 `NetworkedAIManager.h`

清单 10-12 展示了一个网络化 AI 同步系统的运行时实现。它使用虚幻引擎的复制框架确保所有客户端上的 AI 位置一致。

*   `Server_MoveAI()`：此服务器端方法接收移动指令，更新复制的`AIActorLocation`，并触发跨网络的位置更新。
*   `OnRep_AIActorLocation()`：当`AIActorLocation`被修改时，在客户端自动调用，此方法更新世界中角色的位置。
*   `DOREPLIFETIME`：注册`AIActorLocation`进行复制，使其在所有客户端上保持同步。
*   `SetActorLocation()`：在客户端上将 AI 角色移动到新的复制位置。

```cpp
#include "NetworkedAIManager.h"
#include "Net/UnrealNetwork.h"

ANetworkedAIManager::ANetworkedAIManager()
{
    PrimaryActorTick.bCanEverTick = false;
    bReplicates = true;
}

void ANetworkedAIManager::BeginPlay()
{
    Super::BeginPlay();
}

void ANetworkedAIManager::Server_MoveAI_Implementation(FVector NewLocation)
{
    AIActorLocation = NewLocation;
    OnRep_AIActorLocation();
}

bool ANetworkedAIManager::Server_MoveAI_Validate(FVector NewLocation)
{
    return true;
}

void ANetworkedAIManager::OnRep_AIActorLocation()
{
    AAIController* AIController = Cast(GetController());
    if (AIController)
    {
        AIController->MoveToLocation(AIActorLocation, -1.0f, true, true, true, false, 0, true);
    }
}

void ANetworkedAIManager::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(ANetworkedAIManager, AIActorLocation);
}
```

清单 10-12 `NetworkedAIManager.cpp`

网络化 AI 对于创建无缝的多人游戏体验至关重要。通过将控制权集中在服务器上并将 AI 状态复制到所有客户端，开发者可以确保公平性、一致性和沉浸感。接下来，我们将深入探讨延迟补偿，这是实现响应式多人游戏玩法的关键特性。

## 延迟补偿

延迟补偿是一种用于多人游戏中的技术，旨在减轻网络延迟的影响，确保所有玩家（无论其连接速度如何）都能获得公平且一致的体验。这在那些对时机和精度要求极高的竞技类或快节奏游戏中尤为重要。

### 延迟补偿的重要性

延迟补偿可确保：

*   **公平性**：高延迟玩家在射击或击打等交互中不会处于劣势。
*   **准确性**：操作能被正确记录，如同实时发生一般。
*   **玩家体验**：最大限度地减少因延迟导致的操作延迟或失误所带来的挫败感。

### 延迟补偿的关键特性

多人游戏中延迟补偿的关键特性包括：

*   **回滚机制**：服务器模拟过去的游戏状态，以确定玩家操作的结果。
*   **命中判定**：确保无论延迟高低，都能准确识别命中或碰撞。
*   **插值与外推**：平滑处理各客户端间玩家和物体的移动。
*   **服务器权威**：服务器验证并裁决操作，以维护公平性。

### 代码审查

清单 10-13 介绍了一个延迟补偿系统的框架。它捕获玩家快照，并允许服务器基于历史游戏状态验证命中，这对于确保网络游戏中的公平性至关重要。

*   `Server_RegisterHit()`：服务器端函数，接收来自客户端的命中请求，并使用保存的历史数据进行验证。
*   `FPlayerSnapshot`：一个轻量级结构体，存储玩家的位置、旋转以及对应的时间戳。
*   `PlayerSnapshots`：一个数组，维护玩家状态的历史记录，用于命中验证或状态回滚。
*   `SavePlayerSnapshot()`：定期捕获玩家的当前状态。
*   `ValidateHit()`：回滚时间，以验证报告的命中在给定时间戳是否有效。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "LagCompensationManager.generated.h"

UCLASS()
class MYGAME_API ALagCompensationManager : public AActor
{
    GENERATED_BODY()
public:
    ALagCompensationManager();

    UFUNCTION(Server, Reliable, WithValidation)
    void Server_RegisterHit(FVector HitLocation, float Timestamp);

protected:
    virtual void BeginPlay() override;

private:
    struct FPlayerSnapshot
    {
        FVector Location;
        FRotator Rotation;
        float Timestamp;
    };
    TArray<FPlayerSnapshot> PlayerSnapshots;

    void SavePlayerSnapshot();
    bool ValidateHit(FVector HitLocation, float Timestamp);
};
```

清单 10-13 `LagCompensationManager.h`

清单 10-14 通过记录玩家状态并使用历史数据验证命中，完善了延迟补偿系统。该机制确保了在具有不同延迟的多人游戏中，命中判定可靠。

*   `SavePlayerSnapshot()`：捕获并存储玩家的位置、旋转和当前世界时间。它仅保留最新的 50 个快照以优化性能。
*   `ValidateHit()`：将报告的命中位置和时间戳与最近的快照进行比较，同时使用时间接近度和空间距离来判断命中是否合法。
*   `Server_RegisterHit()`：由客户端远程调用以注册命中。它使用`ValidateHit()`来批准或拒绝该操作，并记录相应结果。
*   `Server_RegisterHit_Validate()`：对输入数据执行基本验证以确保安全。

# 延迟补偿与服务器权威

## 延迟补偿概述

延迟补偿确保多人游戏即使在不同的网络条件下也能保持公平和响应迅速。通过实施状态回滚和服务器验证等技术，开发者可以为所有玩家创造平衡且愉快的体验。接下来，我们将探讨服务器权威，这是维护多人游戏控制权和完整性的关键概念。

```cpp
#include "LagCompensationManager.h"
#include "GameFramework/PlayerController.h"

ALagCompensationManager::ALagCompensationManager()
{
    PrimaryActorTick.bCanEverTick = true;
}

void ALagCompensationManager::BeginPlay()
{
    Super::BeginPlay();
}

void ALagCompensationManager::SavePlayerSnapshot()
{
    FPlayerSnapshot Snapshot;
    Snapshot.Location = GetActorLocation();
    Snapshot.Rotation = GetActorRotation();
    Snapshot.Timestamp = GetWorld()->GetTimeSeconds();
    PlayerSnapshots.Add(Snapshot);

    // Remove old snapshots to optimize performance
    while (PlayerSnapshots.Num() > 50)
    {
        PlayerSnapshots.RemoveAt(0);
    }
}

bool ALagCompensationManager::ValidateHit(FVector HitLocation, float Timestamp)
{
    for (const FPlayerSnapshot& Snapshot : PlayerSnapshots)
    {
        if (FMath::Abs(Snapshot.Timestamp - Timestamp) < 0.05f)
        {
            if (FVector::Dist(Snapshot.Location, HitLocation) < 50.0f)
            {
                return true;
            }
        }
    }
    return false;
}

void ALagCompensationManager::Server_RegisterHit_Implementation(FVector HitLocation, float Timestamp)
{
    if (ValidateHit(HitLocation, Timestamp))
    {
        UE_LOG(LogTemp, Log, TEXT("Hit validated!"));
    }
    else
    {
        UE_LOG(LogTemp, Warning, TEXT("Hit rejected due to lag mismatch."));
    }
}

bool ALagCompensationManager::Server_RegisterHit_Validate(FVector HitLocation, float Timestamp)
{
    return true;
}
```
清单 10-14：`LagCompensationManager.cpp`

## 服务器权威

服务器权威是指在多人游戏中，赋予游戏服务器对游戏状态的最终控制权。这确保了所有决策、验证和更新都集中进行，从而降低了作弊、不同步以及游戏行为不一致的风险。

### 服务器权威的重要性

服务器权威对于以下方面至关重要：

*   **安全性**：通过在服务器上验证所有玩家操作来防止作弊。
*   **一致性**：确保所有玩家看到相同的游戏状态，最大限度地减少不同步问题。
*   **公平竞技**：解决客户端操作之间的冲突，以维持平衡的体验。
*   **可靠的状态管理**：服务器作为游戏世界的唯一真实数据源。

### 服务器权威的关键特性

服务器权威的关键特性包括：

*   **命令验证**：服务器在执行前验证所有玩家的输入和操作。
*   **集中式游戏逻辑**：关键的游戏机制，如物理和战斗，在服务器上处理。
*   **冲突解决**：服务器协调客户端数据之间的差异。
*   **防作弊**：客户端控制权有限，减少了漏洞。
*   **同步**：服务器持续向客户端更新最新的游戏状态。

### 审查代码

清单 10-15 引入了一个服务器权威移动系统，以确保多人游戏中玩家移动的安全性和准确性。

*   `Server_MovePlayer()`：一个服务器 RPC（远程过程调用），用于接收客户端移动输入并在服务器上应用。这可以防止因不可靠的客户端移动而导致的作弊或不同步问题。
*   `WithValidation`：确保移动请求在被接受前经过验证，从而增强安全性。
*   `Reliable`：保证从客户端发送的移动命令将被服务器接收并执行。

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ServerAuthoritativeMovement.generated.h"

UCLASS()
class MYGAME_API AServerAuthoritativeMovement : public AActor
{
    GENERATED_BODY()

public:
    AServerAuthoritativeMovement();

    UFUNCTION(Server, Reliable, WithValidation)
    void Server_MovePlayer(FVector NewLocation);

protected:
    virtual void BeginPlay() override;
};
```
清单 10-15：`ServerAuthoritativeMovement.h`

清单 10-16 完成了服务器权威移动的实现，专门在服务器上验证并应用位置更新。

*   `Server_MovePlayer_Implementation()`：在服务器上执行移动逻辑，确保仅应用权威更新。它设置 Actor 的位置并记录结果。
*   `HasAuthority()`：确认是服务器在应用移动，防止客户端侧的操作。
*   `Server_MovePlayer_Validate()`：一个占位符，用于未来的验证逻辑（例如，距离检查或允许移动区域），以防止利用性行为。
*   `UE_LOG()`：通过记录移动事件为开发者提供实时反馈。

```cpp
#include "ServerAuthoritativeMovement.h"

AServerAuthoritativeMovement::AServerAuthoritativeMovement()
{
    PrimaryActorTick.bCanEverTick = false;
}

void AServerAuthoritativeMovement::BeginPlay()
{
    Super::BeginPlay();
}

void AServerAuthoritativeMovement::Server_MovePlayer_Implementation(FVector NewLocation)
{
    if (HasAuthority())
    {
        SetActorLocation(NewLocation);
        UE_LOG(LogTemp, Log, TEXT("Player moved to: %s"), *NewLocation.ToString());
    }
}

bool AServerAuthoritativeMovement::Server_MovePlayer_Validate(FVector NewLocation)
{
    // Add validation logic here, e.g., ensuring movement is within allowed bounds
    return true;
}
```
清单 10-16：`ServerAuthoritativeMovement.cpp`

服务器权威性为多人游戏建立了安全且一致的基础。通过集中控制，它降低了作弊风险，并确保所有玩家获得一致的体验。在下一节中，我们将深入探讨匹配系统，探索如何在多人环境中有效地连接玩家。

## 匹配系统

匹配系统是多人游戏体验的基础，它将玩家分组到平衡、公平且令人愉快的游戏会话中。虽然竞技游戏可能需要基于技能、分析玩家统计数据和表现数据的匹配，但许多合作或休闲游戏则优先考虑流畅的连接、快速的排队时间和低延迟。这些系统通常会考虑玩家所在地区、网络延迟、游戏偏好以及当前大厅可用性等因素，以优化玩家体验。

### 匹配系统的重要性

让我们了解匹配系统为何重要：

*   **公平竞争**：将技能水平相近的玩家分组，确保游戏平衡。
*   **降低延迟**：根据地理位置就近匹配玩家，以最小化卡顿。
*   **提升玩家留存率**：通过确保愉快的比赛来改善玩家体验。
*   **高效游戏设置**：自动化寻找合适比赛的过程，节省玩家时间。

### 匹配系统的核心功能

以下是一些可用于玩家匹配的功能：

*   **基于技能的匹配（SBMM）**：使用玩家排名或指标来创建平衡的队伍

*   **延迟优化**：考虑服务器延迟和地理位置，实现流畅游戏

*   **自定义比赛偏好**：允许玩家指定偏好的游戏模式或角色

*   **动态队列**：在低活跃度期间调整匹配参数以减少等待时间

*   **跨平台兼容性**：支持跨不同游戏平台的匹配

### 审查代码

清单 10-17 引入了一个用于多人游戏的基本匹配管理器。它支持将玩家加入队列，并在有足够玩家准备就绪时开始比赛。

*   `AddPlayerToQueue()`：将玩家添加到匹配队列

*   `StartMatchIfReady()`：检查队列中是否有足够玩家，并启动比赛

*   `PlayerQueue`：一个私有数组，用于保存排队的玩家控制器

*   `PlayersPerMatch`：设置开始比赛所需的玩家数量（默认为 4）

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MatchmakingManager.generated.h"

UCLASS()
class MYGAME_API AMatchmakingManager : public AActor
{
    GENERATED_BODY()

public:
    AMatchmakingManager();

    UFUNCTION(BlueprintCallable, Category = "Matchmaking")
    void AddPlayerToQueue(APlayerController* Player);

    UFUNCTION(BlueprintCallable, Category = "Matchmaking")
    void StartMatchIfReady();

protected:
    virtual void BeginPlay() override;

private:
    TArray<PlayerController*> PlayerQueue;
    int32 PlayersPerMatch = 4;
};
```

清单 10-18 提供了匹配系统的实现，演示了如何将玩家添加到队列以及如何在准备就绪时触发比赛。

*   `AddPlayerToQueue()`：将玩家控制器添加到匹配队列并记录当前数量。自动调用 `StartMatchIfReady()` 以检查比赛是否准备就绪

*   `StartMatchIfReady()`：验证排队玩家数量是否满足要求，并记录比赛启动信息。启动后清空队列

*   `UE_LOG()`：用于调试并在输出日志中确认系统行为

```
#include "MatchmakingManager.h"

AMatchmakingManager::AMatchmakingManager()
{
    PrimaryActorTick.bCanEverTick = false;
}

void AMatchmakingManager::BeginPlay()
{
    Super::BeginPlay();
}

void AMatchmakingManager::AddPlayerToQueue(APlayerController* Player)
{
    if (Player)
    {
        PlayerQueue.Add(Player);
        UE_LOG(LogTemp, Log, TEXT("Player added to matchmaking queue. Total: %d"), PlayerQueue.Num());
        StartMatchIfReady();
    }
}

void AMatchmakingManager::StartMatchIfReady()
{
    if (PlayerQueue.Num() >= PlayersPerMatch)
    {
        UE_LOG(LogTemp, Log, TEXT("Match is ready to start!"));
        // Logic to group players into a match and start the game
        PlayerQueue.Empty();
    }
}
```

#### 使用示例

以下是如何在游戏中使用该代码的示例：

*   玩家通过调用 `AddPlayerToQueue()` 加入匹配队列。

*   当队列达到所需玩家数量时，触发 `StartMatchIfReady()`。

*   系统将玩家分配到一场比赛并开始游戏。

匹配系统在创造公平且引人入胜的多人游戏体验中扮演着至关重要的角色。通过根据技能、位置和偏好动态分组玩家，它们提升了玩家的满意度和留存率。在下一节中，我们将探讨语音和文本聊天，它们促进了多人环境中的沟通。

## 语音和文本聊天

语音和文本聊天系统是多人游戏的重要组成部分，使玩家能够有效地沟通和协作。这些系统增强了团队合作，促进了社交互动，并为建立强大的玩家社区提供了平台。

### 语音与文字聊天的重要性

语音与文字聊天在游戏中的重要性：

*   **团队协作**：促进实时沟通，实现更佳的合作效果

*   **增强玩家体验**：推动社交互动与社区建设

*   **游戏沉浸感**：为多人游戏体验增添真实感与连接性

*   **无障碍性**：为无法或不愿使用语音聊天的玩家提供文字替代方案

### 语音与文字聊天的核心功能

游戏中语音与文字聊天系统的主要功能：

*   **语音通信**：支持实时音频流，实现无缝沟通

*   **文字消息**：为各种游戏场景提供即时消息频道

*   **频道管理**：包含队伍专属、全局和私密频道

*   **静音/屏蔽选项**：允许玩家屏蔽不想接收的通信或静音干扰性玩家

*   **跨平台支持**：确保跨设备和平台的兼容性

*   **语言过滤器**：过滤攻击性或不当的文字消息

### 语音聊天选项

多人游戏中的语音聊天系统提供实时通信，帮助玩家更有效地协调和互动：

*   **内置子系统语音**：使用虚幻引擎的 `OnlineSubsystem`（如 Steam/EOS）进行点对点语音通信

*   **Vivox 插件**：提供跨平台的 3D 定位语音、频道控制以及静音/屏蔽功能，且对独立开发者免费

*   **自定义 `WebRTC` 或 `Mumble` 集成**：支持自定义的近距离或无线电聊天设置，并拥有完整的后端控制权

*   **主机/平台语音服务**：利用 Xbox/PlayStation 的原生聊天系统，自动管理派对和游戏通信

### 审查代码

清单 10-19 提供了虚幻引擎中基础文字聊天系统的实现，演示了玩家如何向全局或仅向自己的队伍发送消息。

*   `SendMessageToAll()`：向游戏中所有玩家广播格式化的聊天消息。适用于全局公告或开放式通信

*   `SendMessageToTeam()`：发送队伍专属消息，确保只有队友能看到该通信

*   `GEngine->AddOnScreenDebugMessage()`：用于在玩家屏幕上显示消息，用于调试或基本的聊天反馈

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ChatManager.generated.h"

UCLASS()
class MYGAME_API AChatManager : public AActor
{
    GENERATED_BODY()

public:
    AChatManager();

    UFUNCTION(BlueprintCallable, Category = "Chat")
    void SendMessageToAll(const FString& Message, APlayerController* Sender);

    UFUNCTION(BlueprintCallable, Category = "Chat")
    void SendMessageToTeam(const FString& Message, APlayerController* Sender);

protected:
    virtual void BeginPlay() override;
};
```

清单 10-20 提供了聊天管理器系统的实现，展示了消息如何被格式化并在游戏中显示给所有玩家或特定队伍。

*   `SendMessageToAll()`：格式化玩家名称和消息，然后使用 `AddOnScreenDebugMessage()` 向所有玩家广播，以实现基本的聊天可见性

*   `SendMessageToTeam()`：创建队伍专属的消息前缀，并以不同的颜色显示给队友，模拟私密的队伍聊天

## 使用`AddOnScreenDebugMessage`进行视觉反馈

`GEngine->AddOnScreenDebugMessage()`：在屏幕上显示消息以提供视觉反馈，适用于原型或轻量级消息系统

```cpp
#include "ChatManager.h"
#include "GameFramework/PlayerState.h"
AChatManager::AChatManager()
{
PrimaryActorTick.bCanEverTick = false;
}
void AChatManager::BeginPlay()
{
Super::BeginPlay();
}
void AChatManager::SendMessageToAll(const FString& Message, APlayerController* Sender)
{
if (Sender)
{
FString SenderName = Sender->PlayerState->GetPlayerName();
FString FullMessage = FString::Printf(TEXT("%s: %s"), *SenderName, *Message);
// Broadcast the message to all players
GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, FullMessage);
}
}
void AChatManager::SendMessageToTeam(const FString& Message, APlayerController* Sender)
{
if (Sender)
{
FString SenderName = Sender->PlayerState->GetPlayerName();
FString FullMessage = FString::Printf(TEXT("%s (Team): %s"), *SenderName, *Message);
// Logic to send message to team members only
GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Blue, FullMessage);
}
}
```

`ChatManager.cpp`
Listing 10-20

语音和文字聊天系统对于促进多人游戏中的沟通与团队合作至关重要。通过实现强大的聊天功能，开发者可以创造一个更具互动性和吸引力的游戏环境。

## 总结

在本章中，我们探讨了在虚幻引擎中实现多人游戏玩法的基础系统。从建立网络连接和同步玩家数据，到实现服务器权威逻辑、匹配和聊天系统，本章提供了构建可扩展且响应迅速的在线体验所需的核心机制。在下一章中，我们将讨论高级机制。