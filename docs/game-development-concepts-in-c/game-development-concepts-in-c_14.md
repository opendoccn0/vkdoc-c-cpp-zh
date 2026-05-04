# 11. 高级机制

随着游戏开发的不断发展，融入高级机制对于创造创新且引人入胜的体验至关重要。本章将深入探讨那些突破现代游戏界限的前沿技术和系统。

在本章中，我们将探索推动现代游戏开发边界的高级机制。主题包括用于创建动态且独特内容的程序化生成技术、用于实现强大且灵活的游戏状态管理的存档/读档系统，以及用于赋能社区驱动内容创作的模组支持。我们将深入探讨 VR 和 AR 机制以设计沉浸式的虚拟和增强现实，以及性能优化策略以确保游戏在各类设备上流畅运行。本章还涵盖了用于构建适配多种平台游戏的跨平台开发、用于增强游戏逻辑和功能的高级脚本技术，以及用于有效利用第三方工具的插件和中间件集成。最后，我们将探讨游戏开发的未来趋势，提供对行业未来走向的洞察。在本章结束时，你将能够整合这些高级机制，并使你的游戏在不断演变的游戏格局中保持竞争力。

高级机制是游戏创新的支柱。它们允许开发者打破常规壁垒，为玩家提供更沉浸、更具互动性和更多样化的体验。这些机制不仅增强了游戏深度，还为开发者提供了应对玩家不断变化的期望和行业趋势的工具。

## 程序化生成

程序化生成是一种通过算法而非手动制作来动态创建独特且通常是无限游戏内容的技术。它使开发者能够构建沉浸式且不可预测的体验，例如随机生成的关卡、地形，甚至整个世界。虚幻引擎结合 C++，为有效实现程序化生成提供了强大的工具。

### 程序化生成在游戏中的重要性

让我们探讨一下为什么程序化生成是一项关键机制：

*   **可重玩性**：生成独特的游戏内容，鼓励玩家多次重玩游戏
*   **开发效率**：减少手动内容创作的需求，节省时间和资源
*   **动态环境**：创造不可预测的游戏体验，增强沉浸感
*   **无限内容**：使开放世界和沙盒游戏能够提供广阔的可探索区域



### 程序化生成的核心组件

程序化生成的关键要素包括：

*   **随机种子**：一个数值，用于确保生成内容的一致性或多变性。
*   **噪声函数**：用于生成平滑自然的起伏变化，例如 Perlin 噪声或 Simplex 噪声。
*   **算法**：常用于地形和关卡生成的方法，如元胞自动机或分形。
*   **模块化资源**：预先制作好的部件，通过程序化方式组装成复杂结构。

### 代码审查

清单 11-1 介绍了一个程序化地形生成系统的头文件。该设置通过利用 Perlin 噪声并根据计算出的位置生成模块化地形瓦片，实现了动态世界创建。

*   **Width 和 Height**：定义地形的网格尺寸。
*   **TileSize**：设置每个地形瓦片之间的间距。
*   **NoiseScale**：控制用于地形高度变化的 Perlin 噪声的缩放比例。
*   **GenerateTerrain()**：处理遍历网格并应用噪声的逻辑。
*   **SpawnTile()**：一个辅助函数，用于根据位置生成单个瓦片。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ProceduralTerrainGenerator.generated.h"
UCLASS()
class MYGAME_API AProceduralTerrainGenerator : public AActor
{
GENERATED_BODY()
public:
AProceduralTerrainGenerator();
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Terrain")
int32 Width;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Terrain")
int32 Height;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Terrain")
float TileSize;
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Terrain")
float NoiseScale;
protected:
virtual void BeginPlay() override;
void GenerateTerrain();
private:
void SpawnTile(FVector Location);
};
清单 11-1
ProceduralTerrainGenerator.h
```

清单 11-2 展示了地形生成逻辑的实现。它演示了如何在二维网格中使用 Perlin 噪声来创建自然起伏的地形。

*   **GenerateTerrain()**：遍历网格（Width × Height），计算基于噪声的 Z 值，并为每个瓦片构建世界空间位置。
*   **PerlinNoise2D()**：返回一个浮点值，用于表示地形高度，模拟丘陵或山谷。
*   **SpawnTile()**：记录瓦片位置；此函数旨在扩展，用于生成网格瓦片、Actor 或实例化组件。
*   **BeginPlay()**：在关卡开始时自动触发地形生成。

```
#include "ProceduralTerrainGenerator.h"
#include "Kismet/KismetMathLibrary.h"
AProceduralTerrainGenerator::AProceduralTerrainGenerator()
{
PrimaryActorTick.bCanEverTick = false;
Width = 10;
Height = 10;
TileSize = 100.0f;
NoiseScale = 10.0f;
}
void AProceduralTerrainGenerator::BeginPlay()
{
Super::BeginPlay();
GenerateTerrain();
}
void AProceduralTerrainGenerator::GenerateTerrain()
{
for (int32 X = 0; X < Width; ++X)
{
for (int32 Y = 0; Y < Height; ++Y)
{
float NoiseValue = UKismetMathLibrary::PerlinNoise2D(FVector2D(X, Y) * NoiseScale);
FVector Location = FVector(X * TileSize, Y * TileSize, NoiseValue * 100.0f);
SpawnTile(Location);
}
}
}
void AProceduralTerrainGenerator::SpawnTile(FVector Location)
{
// 替换为生成模块化地形部件的逻辑
UE_LOG(LogTemp, Warning, TEXT("Tile spawned at: %s"), *Location.ToString());
}
清单 11-2
ProceduralTerrainGenerator.cpp
```

### 使用示例

在游戏中，你可以使用此生成器在运行时创建随机化的景观。你可以通过在编辑器中调整 Width、Height、TileSize 和 NoiseScale 等属性来控制地形的大小和复杂度。

程序化生成使开发者能够通过算法创建丰富多样的游戏环境，从而减少手动设计时间，同时提高可重玩性。从 Roguelike 地牢到广阔的开放世界地形，程序化技术通过生成能够适应玩家行为或跨游戏进程演变的内容来激发创造力。

虚幻引擎现在包含一个 **程序化内容生成（PCG）插件**，它提供了一个强大且可扩展的工具集，用于生成地形、植被、建筑等。它与蓝图和 C++ 无缝集成，使得使用基于图形的逻辑来创建运行时或编辑器中的程序化系统比以往任何时候都更容易。

PCG 插件允许设计师以可视化方式工作，同时仍然保留对生成规则、过滤逻辑和数据驱动实例化的完全控制。

接下来，我们将探讨如何构建**存档和读档系统**来管理持久化的游戏状态，这是跨游戏进程追踪玩家进度的关键功能。

## 存档和读档系统

在现代游戏开发中，为玩家提供保存和加载进度的能力至关重要。此功能确保玩家可以继续他们的旅程而不会丢失进度，从而提升用户体验和参与度。结合 C++ 的虚幻引擎提供了强大的工具来实现灵活高效的存档和读档系统。

### 存档和读档系统的重要性

让我们探讨一下存档和读档系统为何重要：

*   **玩家进度**：允许玩家保留他们的成就和进度。
*   **用户体验**：为玩家暂停和恢复游戏提供灵活性。
*   **动态世界**：能够保存复杂的游戏状态，例如角色属性、世界状态和物品栏系统。

### 存档和读档系统的核心组件

存档和读档系统的关键要素：

*   **存档游戏类**：一个用于存储游戏数据的专用类。
*   **序列化**：将数据转换为可存储的格式，并在游戏使用时将其还原。
*   **文件管理**：处理存档文件的创建、读取和写入。
*   **可自定义数据**：包括玩家属性、物品栏、世界状态等。



### 审查代码

清单 11-3 介绍了一个自定义的存档游戏类，用于存储玩家分数和位置等关键游戏数据。该结构旨在实现虚幻引擎中游戏状态的无缝保存与加载。

*   **USaveGameManager**：继承自 `USaveGame`，使其与虚幻引擎的保存/加载系统兼容
*   **PlayerScore**：保存玩家当前分数，用于追踪进度或最高分
*   **PlayerLocation**：记录玩家在世界中的位置，允许玩家从同一地点继续游戏
*   **PlayerRotation**：存储玩家面对的方向，在重新加载时增强沉浸感
*   **BlueprintReadWrite**：允许在蓝图中对这些变量进行读写访问，使设计师无需修改 C++ 代码即可使用存档系统

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/SaveGame.h"
#include "SaveGameManager.generated.h"
UCLASS()
class MYGAME_API USaveGameManager : public USaveGame
{
GENERATED_BODY()
public:
USaveGameManager();
UPROPERTY(BlueprintReadWrite, Category = "SaveData")
int32 PlayerScore;
UPROPERTY(BlueprintReadWrite, Category = "SaveData")
FVector PlayerLocation;
UPROPERTY(BlueprintReadWrite, Category = "SaveData")
FRotator PlayerRotation;
};
清单 11-3
SaveGameManager.h
```

清单 11-4 提供了一个使用 `UGameplayStatics` 在虚幻引擎中实现保存/加载系统的简单而有效的示例。此设置演示了如何在游戏会话之间保留玩家的进度和位置。

*   **CreateSaveGameObject()**：基于 `USaveGameManager` 类实例化一个新的存档游戏对象。
*   **PlayerScore****、** **PlayerLocation****、** **PlayerRotation**：将这些值分配给存档游戏实例，以存储玩家的当前状态。
*   **SaveGameToSlot()**：将初始化后的数据保存到指定的存档槽（`"PlayerSaveSlot"`）中，以便后续检索。
*   **LoadGameFromSlot()**：从同一存档槽加载已保存的游戏数据，并将其转换为 `USaveGameManager` 类型以访问已保存的属性。
*   **UE_LOG()**：将加载的数据输出到控制台进行验证，有助于调试并确认状态已正确恢复。

```
#include "SaveGameManager.h"
#include "Kismet/GameplayStatics.h"
void SaveGameState()
{
USaveGameManager* SaveGameInstance = Cast(UGameplayStatics::CreateSaveGameObject(USaveGameManager::StaticClass()));
SaveGameInstance->PlayerScore = 100; // 示例值
SaveGameInstance->PlayerLocation = FVector(200.0f, 300.0f, 400.0f); // 示例位置
SaveGameInstance->PlayerRotation = FRotator(0.0f, 45.0f, 0.0f); // 示例旋转
UGameplayStatics::SaveGameToSlot(SaveGameInstance, TEXT("PlayerSaveSlot"), 0);
}
void LoadGameState()
{
USaveGameManager* LoadedGameInstance = Cast(UGameplayStatics::LoadGameFromSlot(TEXT("PlayerSaveSlot"), 0));
if (LoadedGameInstance)
{
int32 PlayerScore = LoadedGameInstance->PlayerScore;
FVector PlayerLocation = LoadedGameInstance->PlayerLocation;
FRotator PlayerRotation = LoadedGameInstance->PlayerRotation;
// 应用加载的值（示例）
UE_LOG(LogTemp, Warning, TEXT("Score: %d, Location: %s, Rotation: %s"),
PlayerScore,
*PlayerLocation.ToString(),
*PlayerRotation.ToString());
}
}
清单 11-4
SaveGameHandler.cpp
```

保存和加载系统可确保无缝的玩家体验，保留进度并增强参与度。借助虚幻引擎的 `USaveGame` 类以及 `UGameplayStatics::SaveGameToSlot` 和 `UGameplayStatics::LoadGameFromSlot` 等内置工具，开发者可以实现适合其游戏需求的高效且灵活的存档系统。

## 模组支持

模组支持使玩家和第三方创作者能够通过引入自定义内容、机制和修改来延长游戏的生命周期。支持模组需要强大的系统，允许用户修改资源、集成自定义逻辑，并安全地部署其创作，而不会影响基础游戏。虚幻引擎提供了多种工具，帮助开发者创建支持模组的游戏。

### 模组支持的重要性

让我们探讨一下模组支持为何重要：

*   **社区参与**：鼓励玩家创造力，培养忠诚的社区
*   **生命周期**：通过用户生成的内容延长游戏的生命周期
*   **可重玩性**：为玩家增加新体验，提高游戏的可重玩性
*   **收入机会**：支持付费模组或可下载内容（DLC）扩展等盈利模式

#### 模组支持的核心组件

模组支持的关键要素：

*   **模组框架**：允许集成外部内容的系统
*   **资源加载**：动态加载自定义模型、纹理和其他资源的机制
*   **脚本执行**：通过脚本语言或插件支持自定义逻辑
*   **沙盒环境**：防止模组影响核心游戏文件



### 审查代码

清单 11-5 通过引入一个管理器类，定义了模组支持的基础系统，该类允许在运行时加载外部资源和模组包。这一设置对于支持用户生成内容以及延长游戏生命周期至关重要。

*   **类声明**：`AModdingManager` 继承自 `AActor`，作为游戏中所有模组相关操作的集中处理器。

*   **LoadModFromPath(FString ModPath)**：提供从指定目录路径动态加载模组的功能。这可以包括完整的内容包或基于脚本的行为。

*   **LoadAsset(FString AssetPath)**：允许从指定路径检索单个资源，从而实现对纹理、网格体、音效等资源的运行时访问。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ModdingManager.generated.h"
UCLASS()
class MYGAME_API AModdingManager : public AActor
{
GENERATED_BODY()
public:
AModdingManager();
UFUNCTION(BlueprintCallable, Category = "Modding")
void LoadModFromPath(FString ModPath);
UFUNCTION(BlueprintCallable, Category = "Modding")
UObject* LoadAsset(FString AssetPath);
};
清单 11-5
ModdingManager.h
```

清单 11-6 通过虚幻引擎的 `StreamableManager` 和路径验证，实现了运行时的文件和资源加载，从而完成了模组系统的构建。此功能为动态用户生成内容的集成提供了基础。

*   **FPaths::FileExists()**：检查提供的文件路径下是否存在模组文件，确保引擎不会尝试加载不存在的资源。

*   **UE_LOG()**：记录加载模组文件或资源成功或失败的尝试，有助于调试和开发反馈。

*   **FStreamableManager::LoadSynchronous()**：在运行时同步加载引用的资源，无需硬编码资源引用即可实现动态且灵活的模组集成。

*   **TSoftObjectPtr<UObject>**：对资源的软引用，确保引擎仅在需要时解析它，有助于减少内存使用和加载时间。

```
#include "ModdingManager.h"
#include "Engine/StreamableManager.h"
#include "Engine/AssetManager.h"
AModdingManager::AModdingManager()
{
PrimaryActorTick.bCanEverTick = false;
}
void AModdingManager::LoadModFromPath(FString ModPath)
{
// 示例：从文件系统加载插件或脚本
if (FPaths::FileExists(ModPath))
{
UE_LOG(LogTemp, Warning, TEXT("Mod Loaded from Path: %s"), *ModPath);
// 用于集成模组数据的自定义逻辑
}
else
{
UE_LOG(LogTemp, Error, TEXT("Mod path not found: %s"), *ModPath);
}
}
UObject* AModdingManager::LoadAsset(FString AssetPath)
{
FStreamableManager& StreamableManager = UAssetManager::GetStreamableManager();
TSoftObjectPtr AssetReference(AssetPath);
UObject* LoadedAsset = StreamableManager.LoadSynchronous(AssetReference, false);
if (LoadedAsset)
{
UE_LOG(LogTemp, Warning, TEXT("Asset Loaded: %s"), *AssetPath);
}
else
{
UE_LOG(LogTemp, Error, TEXT("Failed to Load Asset: %s"), *AssetPath);
}
return LoadedAsset;
}
清单 11-6
ModdingManager.cpp
```

模组支持能够创建一个充满活力的生态系统，让玩家直接为游戏的演进做出贡献。通过启用动态资源加载和外部模组集成，虚幻引擎使得培育一个强大的模组社区成为可能。

## VR 机制

虚拟现实（VR）机制对于创造将玩家传送到虚拟世界的沉浸式体验至关重要。为 VR 进行开发需要仔细考虑玩家交互、运动控制以及优化性能，以确保无缝的体验。虚幻引擎提供了全面的工具来高效构建 VR 应用程序，包括 VR 模板、运动追踪和交互系统。

### VR 机制的重要性

让我们深入探讨为何 VR 机制至关重要：

*   **沉浸式游戏体验**：使玩家能够感受到身体上存在于游戏世界中。

*   **自然交互**：利用运动控制器促进直观的交互。

*   **创新体验**：为独特游戏场景（如手部追踪和触觉反馈）开辟可能性。

*   **广泛的市场吸引力**：吸引寻求次世代游戏体验的受众。

### VR 机制的核心组件

VR 机制的关键元素包括：

*   **运动控制器**：追踪玩家的手部动作并将其映射到游戏世界中。

*   **头部追踪**：跟随玩家的头部方向以提供沉浸式视觉效果。

*   **交互系统**：实现抓取物体或按下按钮等操作。

*   **舒适性功能**：包括传送移动和快转视角，以最大程度减少晕动症。

*   **性能优化**：确保稳定的帧率，以获得舒适的 VR 体验。



### 审查代码

清单 11-7 介绍了在虚幻引擎中处理 VR 物体交互的基础结构，允许玩家使用运动控制器抓取和释放物体。

*   **类声明**：`AVRInteractionManager` 继承自 `AActor`，作为管理 VR 环境中物体交互的核心组件。

*   **GrabObject()**：一个可调用的函数，用于启动抓取行为，允许玩家拾取附近的物体。

*   **ReleaseObject()**：处理释放已抓取物体的逻辑。

*   **MotionController**：指向 `UMotionControllerComponent` 的指针，用于追踪 VR 控制器的空间位置和旋转。

*   **GrabbedObject**：持有对玩家当前抓取物体的引用，使系统能够适当地管理释放和物理更新。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MotionControllerComponent.h"
#include "VRInteractionManager.generated.h"
UCLASS()
class MYGAME_API AVRInteractionManager : public AActor
{
GENERATED_BODY()
public:
AVRInteractionManager();
UFUNCTION(BlueprintCallable, Category = "VR")
void GrabObject();
UFUNCTION(BlueprintCallable, Category = "VR")
void ReleaseObject();
protected:
virtual void BeginPlay() override;
private:
UPROPERTY()
UMotionControllerComponent* MotionController;
UPROPERTY()
AActor* GrabbedObject;
};
清单 11-7
VRInteractionManager.h
```

清单 11-8 实现了 VR 物体交互的运行时逻辑。它通过从运动控制器执行线追踪并适当管理物理，使玩家能够抓取和释放范围内的物体。

*   **GrabObject()**：从控制器向前执行线追踪。如果检测到物体，则使用 `AttachToComponent` 将其附加到控制器，并禁用其物理模拟以实现稳定的抓取行为。

*   **ReleaseObject()**：分离当前抓取的物体并重新启用物理，使物体在掉落后的行为自然。

*   **LineTraceSingleByChannel**：用于检测 VR 控制器前方的可交互物体。

*   **AttachToComponent()**：确保物体随运动控制器移动，营造逼真的抓取体验。

*   **SetSimulatePhysics()**：在抓取/释放时切换，以在基于物理和基于控制器的物体操作之间进行切换。

```
#include "VRInteractionManager.h"
#include "GameFramework/Actor.h"
#include "Components/PrimitiveComponent.h"
AVRInteractionManager::AVRInteractionManager()
{
PrimaryActorTick.bCanEverTick = true;
MotionController = CreateDefaultSubobject(TEXT("MotionController"));
RootComponent = MotionController;
}
void AVRInteractionManager::BeginPlay()
{
Super::BeginPlay();
}
void AVRInteractionManager::GrabObject()
{
FVector Location = MotionController->GetComponentLocation();
FHitResult Hit;
FCollisionQueryParams Params;
Params.AddIgnoredActor(this);
if (GetWorld()->LineTraceSingleByChannel(Hit, Location, Location + MotionController->GetForwardVector() * 200.0f, ECC_Visibility, Params))
{
GrabbedObject = Hit.GetActor();
if (GrabbedObject)
{
UPrimitiveComponent* Primitive = Cast(GrabbedObject->GetRootComponent());
if (Primitive)
{
Primitive->SetSimulatePhysics(false);
GrabbedObject->AttachToComponent(MotionController, FAttachmentTransformRules::SnapToTargetNotIncludingScale);
}
}
}
}
void AVRInteractionManager::ReleaseObject()
{
if (GrabbedObject)
{
GrabbedObject->DetachFromActor(FDetachmentTransformRules::KeepWorldTransform);
UPrimitiveComponent* Primitive = Cast(GrabbedObject->GetRootComponent());
if (Primitive)
{
Primitive->SetSimulatePhysics(true);
}
GrabbedObject = nullptr;
}
}
清单 11-8
VRInteractionManager.cpp
```

VR 机制为游戏带来了前所未有的沉浸感和交互性。通过利用虚幻引擎的强大工具，开发者可以创建出吸引玩家的丰富 VR 体验。上述示例演示了如何实现基本的 VR 交互，如抓取和释放物体，这构成了更复杂 VR 系统的基础。

## AR 机制

增强现实（AR）机制通过将交互式虚拟物体叠加到现实世界环境中，融合了数字世界与物理世界。开发 AR 游戏涉及集成空间追踪、现实世界物体识别和直观的交互模型。虚幻引擎通过其 AR 模板以及 ARCore/ARKit 集成，提供了 AR 开发支持。

### AR 机制的重要性

让我们看看为什么 AR 机制在游戏中至关重要：

*   **增强真实感**：将虚拟元素与现实世界环境相结合，实现沉浸式游戏体验
*   **更广泛的易用性**：利用广泛可用的支持 AR 的设备，如智能手机和平板电脑
*   **独特的游戏玩法机会**：引入物体识别和空间交互等机制
*   **跨行业吸引力**：适用于游戏、教育、培训和零售体验

### AR 机制的核心组件

AR 机制的关键元素包括：

*   **摄像头与传感器集成**：捕捉现实世界的视觉画面和传感器数据
*   **空间追踪**：检测并映射环境，以实现物体的精确定位
*   **锚点与平面**：允许虚拟物体被定位并与现实世界表面进行交互
*   **交互模型**：使玩家能够通过手势或触摸与虚拟元素进行交互
*   **性能优化**：确保 AR 渲染流畅无延迟



### 审查代码

清单 11-9 介绍了一个用于在虚幻引擎中构建增强现实（AR）交互的基础类。该类允许你检测平面，并通过 AR 在现实世界环境中生成虚拟对象。

*   **类声明**：`AARInteractionManager` 是一个自定义的 AR 管理器，负责在 AR 模式下进行平面检测和虚拟内容放置。

*   **SpawnARObject(FVector Location)**：在给定的世界位置生成指定的 `ARObjectClass` 实例。

*   **DetectARPlanes()**：使用 AR 系统收集环境中所有当前被追踪的 AR 平面。

*   **DetectedPlanes**：一个容器，用于保存所有检测到的 `UARPlaneGeometry` 对象，以便进行进一步的交互或可视化。

*   **ARObjectClass**：一个暴露给蓝图的属性，用于定义在 AR 中放置对象时要实例化的 Actor。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ARBlueprintLibrary.h"
#include "ARInteractionManager.generated.h"
UCLASS()
class MYGAME_API AARInteractionManager : public AActor
{
GENERATED_BODY()
public:
AARInteractionManager();
UFUNCTION(BlueprintCallable, Category = "AR")
void SpawnARObject(FVector Location);
UFUNCTION(BlueprintCallable, Category = "AR")
void DetectARPlanes();
protected:
virtual void BeginPlay() override;
private:
UPROPERTY()
TArray DetectedPlanes;
UPROPERTY(EditAnywhere, Category = "AR")
TSubclassOf ARObjectClass;
};
Listing 11-9
ARInteractionManager.h
```

清单 11-10 通过实现平面检测和虚拟对象生成，完善了 AR 交互系统的功能。此设置为通过 AR 在现实世界环境中放置对象奠定了基础。

*   **StartARSession()**：使用默认配置启动 AR 会话，使系统能够开始追踪表面和摄像头输入。

*   **SpawnARObject()**：使用 `ARObjectClass` 在指定的世界位置生成一个虚拟 Actor。如果未分配类，则会记录错误。

*   **GetAllTrackedPlanes()**：获取 AR 系统当前识别的所有平面，例如桌子或地板等平坦表面。

*   **DetectedPlanes**：过滤掉非追踪平面，并存储有效的几何体以供后续使用，例如放置 AR 内容。

*   **UE_LOG()**：记录生成对象和检测平面的成功或失败信息，用于调试。

```
#include "ARInteractionManager.h"
#include "ARSessionConfig.h"
#include "Engine/World.h"
AARInteractionManager::AARInteractionManager()
{
PrimaryActorTick.bCanEverTick = true;
}
void AARInteractionManager::BeginPlay()
{
Super::BeginPlay();
UARBlueprintLibrary::StartARSession(NewObject());
}
void AARInteractionManager::SpawnARObject(FVector Location)
{
if (ARObjectClass)
{
GetWorld()->SpawnActor(ARObjectClass, Location, FRotator::ZeroRotator);
UE_LOG(LogTemp, Warning, TEXT("AR Object Spawned at Location: %s"), *Location.ToString());
}
else
{
UE_LOG(LogTemp, Error, TEXT("AR Object Class not set."));
}
}
void AARInteractionManager::DetectARPlanes()
{
DetectedPlanes.Empty();
TArray AllPlanes = UARBlueprintLibrary::GetAllTrackedPlanes();
for (UARPlaneGeometry* Plane : AllPlanes)
{
if (Plane->GetTrackingState() == EARTrackingState::Tracking)
{
DetectedPlanes.Add(Plane);
UE_LOG(LogTemp, Warning, TEXT("AR Plane Detected: %s"), *Plane->GetName());
}
}
}
Listing 11-10
ARInteractionManager.cpp
```

AR 机制为玩家提供了沉浸式且创新的游戏玩法，连接了数字世界与物理世界。虚幻引擎的 AR 工具简化了对象生成和平面检测等功能的开发。该示例演示了如何将基本的 AR 功能集成到游戏中，为构建更复杂的增强体验铺平了道路。

## 性能优化

性能优化对于提供流畅的游戏体验至关重要，尤其是在资源密集型游戏中。有效的优化能确保游戏在各种平台上流畅运行，同时保持视觉质量和响应速度。虚幻引擎提供了强大的性能分析和调试工具，帮助开发者识别并解决性能瓶颈。

### 性能优化的重要性

让我们看看性能优化为何至关重要：

*   **流畅的游戏体验**：防止帧率下降和延迟，确保沉浸式体验
*   **跨平台兼容性**：使游戏适应不同的硬件性能
*   **玩家留存率**：减少因卡顿或掉帧带来的挫败感
*   **能效**：最小化资源使用，延长便携设备的电池续航

### 性能优化的核心组件

优化的关键领域：

*   **帧率管理**：通过平衡 CPU 和 GPU 负载来确保稳定的帧率
*   **关卡流式加载**：动态加载游戏资源以减少内存使用
*   **资源优化**：压缩纹理、减少多边形数量、简化材质
*   **代码性能分析**：识别游戏逻辑中的性能瓶颈
*   **渲染优化**：实施 LOD（细节层次）和剔除等技术



### 审查代码

清单 11-11 引入了一个专门的优化工具类，旨在提升运行时性能。该系统通过管理帧率控制和纹理内存优化，有助于确保更流畅的游戏体验。

*   **类声明**：`APerformanceOptimizer` 是 `AActor` 的子类，设计用于处理运行时的性能相关任务。

*   **EnableFramerateSmoothing()**：可蓝图调用的函数，用于配置虚幻引擎的帧率平滑设置，以保持一致的帧节奏并减少卡顿。

*   **OptimizeTextureSettings()**：允许动态调整纹理流送和压缩设置，以平衡画质与内存使用，在低端设备上进行性能调优时尤其有用。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "PerformanceOptimizer.generated.h"
UCLASS()
class MYGAME_API APerformanceOptimizer : public AActor
{
GENERATED_BODY()
public:
APerformanceOptimizer();
UFUNCTION(BlueprintCallable, Category = "Performance")
void EnableFramerateSmoothing();
UFUNCTION(BlueprintCallable, Category = "Performance")
void OptimizeTextureSettings();
protected:
virtual void BeginPlay() override;
};
清单 11-11
PerformanceOptimizer.h
```

清单 11-12 展示了 `APerformanceOptimizer` 类中运行时性能优化策略的实现。这些调整有助于微调游戏体验，并实时减少资源占用。

*   **BeginPlay()**：在游戏启动时自动应用帧率平滑和纹理优化。

*   **SetMaxFPS()**：使用 `GEngine->SetMaxFPS(60)` 将游戏帧率上限设为 60 FPS，有助于维持更平滑的帧节奏，并防止某些硬件过热或功耗过高。

*   **MipGenSettings = TMGS_NoMipmaps**：禁用纹理的 Mipmap 以降低内存占用，在性能受限的平台上尤其有用。

*   **CompressionSettings = TC_Default**：确保纹理使用标准的、对 GPU 高效的压缩格式，以实现最佳渲染效果。

*   **UpdateResource()**：应用对每个纹理所做的更改，使优化在运行时生效。

*   **TObjectIterator<UTexture>**：遍历所有已加载的纹理，并在循环中应用优化设置。

```
#include "PerformanceOptimizer.h"
#include "Engine/Engine.h"
#include "Engine/Texture.h"
APerformanceOptimizer::APerformanceOptimizer()
{
PrimaryActorTick.bCanEverTick = false;
}
void APerformanceOptimizer::BeginPlay()
{
Super::BeginPlay();
EnableFramerateSmoothing();
OptimizeTextureSettings();
}
void APerformanceOptimizer::EnableFramerateSmoothing()
{
if (GEngine)
{
GEngine->SetMaxFPS(60);
UE_LOG(LogTemp, Warning, TEXT("Framerate Smoothing Enabled: Max FPS set to 60."));
}
}
void APerformanceOptimizer::OptimizeTextureSettings()
{
for (TObjectIterator It; It; ++It)
{
UTexture* Texture = *It;
if (Texture)
{
Texture->MipGenSettings = TMGS_NoMipmaps;
Texture->CompressionSettings = TC_Default;
Texture->UpdateResource();
UE_LOG(LogTemp, Warning, TEXT("Texture Optimized: %s"), *Texture->GetName());
}
}
}
清单 11-12
PerformanceOptimizer.cpp
```

性能优化可确保即使在资源有限的设备上也能获得流畅愉快的游戏体验。通过利用虚幻引擎的内置工具并应用帧率平滑和资源优化等技术，开发者可以创建出视觉效果出色且能在各种硬件上高效运行的游戏。

在开发过程中，可以使用虚幻引擎的分析器实时分析性能。它提供关键统计数据，帮助识别与环境、材质、AI、角色等相关的瓶颈，从而实现有针对性的优化和更好的资源管理。

## 跨平台开发

跨平台开发使游戏能够在 PC、主机和移动设备等多个平台上无缝运行，从而触达更广泛的受众。虚幻引擎凭借其多功能工具集和跨平台支持简化了这一过程，使开发者能够高效地在不同平台上构建、测试和部署游戏，而无需重写核心功能。

### 跨平台开发的重要性

为什么要关注跨平台开发？

*   **扩大覆盖范围**：通过面向多个平台来扩大玩家基础。
*   **开发效率**：通过统一的代码库简化工作流程。
*   **收入潜力**：通过开拓不同市场来最大化收益。
*   **玩家可及性**：确保玩家能在其偏好的设备上访问游戏。

### 跨平台开发的核心组件

跨平台开发的关键方面：

*   **输入处理**：适配键盘、鼠标、手柄和触控等不同的控制方案。
*   **图形可扩展性**：根据不同的硬件能力调整设置。
*   **平台特定功能**：集成成就、排行榜和云存档等功能。
*   **构建系统**：支持高效地创建特定于平台的构建版本。
*   **测试与调试**：确保在所有目标平台上具有一致的性能和功能。



### 审查代码

清单 11-13 引入了 `ACrossPlatformManager` 类，负责检测目标平台并配置相应的输入设置。这确保了在 PC、游戏主机和移动设备等不同平台上行为的一致性和可用性。

*   **类声明**：`ACrossPlatformManager` 继承自 `AActor`，作为游戏中平台特定适配的中央处理器。

*   **DetectPlatform()**：可被蓝图调用的函数，用于检查运行时平台（例如 Windows、Android、iOS），并可用于应用定制逻辑或视觉设置。

*   **ConfigureInputSettings()**：根据平台动态设置控制映射（键盘、触控、手柄等），以确保最佳的输入响应和可访问性。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "CrossPlatformManager.generated.h"
UCLASS()
class MYGAME_API ACrossPlatformManager : public AActor
{
GENERATED_BODY()
public:
ACrossPlatformManager();
UFUNCTION(BlueprintCallable, Category = "Cross-Platform")
void DetectPlatform();
UFUNCTION(BlueprintCallable, Category = "Cross-Platform")
void ConfigureInputSettings();
};
清单 11-13
CrossPlatformManager.h
```

清单 11-14 完成了 `ACrossPlatformManager` 的实现，实现了运行时平台检测和动态输入配置。这为开发者提供了工具，以构建跨多种平台响应迅速、易于访问的体验。

*   **UGameplayStatics::GetPlatformName()**：获取当前平台的名称（例如 Windows、Android、PS5），允许有条件地执行特定于平台的逻辑。

*   **平台日志记录**：根据识别出的平台记录不同的消息，有助于调试并确保条件逻辑正确运行。

*   **AddAxisMapping()**：将输入键和游戏手柄控件（例如 W 键和游戏手柄摇杆）动态映射到共享的移动轴，确保跨设备的输入一致性。

*   **SaveKeyMappings()**：提交更新后的输入映射以供游戏内使用，允许在运行时灵活调整，而无需编辑默认配置文件。

```
#include "CrossPlatformManager.h"
#include "Engine/Engine.h"
#include "GameFramework/InputSettings.h"
ACrossPlatformManager::ACrossPlatformManager()
{
PrimaryActorTick.bCanEverTick = false;
}
void ACrossPlatformManager::DetectPlatform()
{
#if PLATFORM_WINDOWS
UE_LOG(LogTemp, Warning, TEXT("Running on Windows"));
#elif PLATFORM_ANDROID
UE_LOG(LogTemp, Warning, TEXT("Running on Android"));
#elif PLATFORM_PS5
UE_LOG(LogTemp, Warning, TEXT("Running on PlayStation 5"));
#else
UE_LOG(LogTemp, Warning, TEXT("Running on an Unknown or Unsupported Platform"));
#endif
}
void ACrossPlatformManager::ConfigureInputSettings()
{
UInputSettings* InputSettings = UInputSettings::GetInputSettings();
if (InputSettings)
{
InputSettings->AddAxisMapping(FInputAxisKeyMapping("MoveForward", EKeys::W, 1.0f));
InputSettings->AddAxisMapping(FInputAxisKeyMapping("MoveForward", EKeys::Gamepad_LeftStick_Up, 1.0f));
InputSettings->SaveKeyMappings();
UE_LOG(LogTemp, Warning, TEXT("Input settings configured for cross-platform use."));
}
}
清单 11-14
CrossPlatformManager.cpp
```

跨平台开发对于现代游戏设计至关重要，它确保游戏能够在多种平台上运行。虚幻引擎的工具和特性简化了这一过程，使开发者能够高效地检测平台、适配输入设置并实施特定于平台的优化。此示例演示了如何无缝处理不同平台上的输入。

## 高级脚本技术

高级脚本技术涉及利用虚幻引擎强大的脚本能力来构建复杂的游戏机制、系统和特性。通过将虚幻引擎的 C++ 框架与蓝图脚本结合使用，开发者可以在性能和灵活性之间取得最佳平衡，从而创建高度定制的游戏体验。

### 高级脚本技术的重要性

为什么高级脚本技术至关重要？

*   **定制化**：允许开发者实现超越引擎默认功能的独特特性。
*   **性能优化**：提供对资源密集型任务的控制。
*   **可扩展性**：有助于创建可重用和模块化的系统。
*   **灵活性**：结合 C++ 的强大功能和蓝图的快速原型开发与高效开发优势。

### 高级脚本的核心组件

虚幻引擎中高级脚本的关键要素：

*   **自定义游戏系统**：开发定制机制，如战斗系统或 AI 行为。
*   **动态内存管理**：确保系统资源的高效利用。
*   **事件驱动编程**：创建响应式和交互式的游戏玩法。
*   **蓝图与 C++ 集成**：充分利用两种工具的优势。



### 审查代码

清单 11-15 介绍了一个使用委托的自定义事件系统，能够在 C++ 和蓝图中实现响应式且可扩展的伤害处理。

*   **FOnDamageTaken 委托**：声明一个动态多播委托，接受一个浮点参数（伤害值）。该委托可在运行时绑定多个监听器，支持事件驱动设计。

*   **OnDamageTaken**：标记为 `BlueprintAssignable`，允许在蓝图中绑定和触发该委托，使设计师能够实现诸如 UI 更新、音效或动画等反应，而无需修改 C++ 代码。

*   **ApplyDamage(float Damage)**：一个可被蓝图调用的函数，用于广播 `OnDamageTaken` 委托，表明已发生伤害。它构成了模块化伤害系统的基础，多个系统可以独立对伤害做出反应。

```
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "AdvancedScriptingManager.generated.h"
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnDamageTaken, float, DamageAmount);
UCLASS()
class MYGAME_API AAdvancedScriptingManager : public AActor
{
GENERATED_BODY()
public:
AAdvancedScriptingManager();
UPROPERTY(BlueprintAssignable, Category = "Damage")
FOnDamageTaken OnDamageTaken;
UFUNCTION(BlueprintCallable, Category = "Damage")
void ApplyDamage(float Damage);
};
Listing 11-15
AdvancedScriptingManager.h
```

清单 11-16 通过实现通过委托触发自定义脚本响应的逻辑，完善了伤害事件系统。

*   **ApplyDamage()**：验证伤害值，如果大于零则广播事件。此检查可防止对无效伤害进行不必要或错误的事件调用。

*   **OnDamageTaken.Broadcast(Damage)**：通知所有绑定的监听器（例如 UI 系统、音频提示、动画触发器）已收到伤害。这种动态事件系统允许在伤害逻辑与游戏视觉或机械反应之间实现清晰分离。

*   **UE_LOG**：提供运行时调试信息，确认何时以及造成了多少伤害。

```
#include "AdvancedScriptingManager.h"
#include "GameFramework/Actor.h"
AAdvancedScriptingManager::AAdvancedScriptingManager()
{
PrimaryActorTick.bCanEverTick = false;
}
void AAdvancedScriptingManager::ApplyDamage(float Damage)
{
if (Damage > 0)
{
UE_LOG(LogTemp, Warning, TEXT("Damage Applied: %f"), Damage);
OnDamageTaken.Broadcast(Damage);
}
else
{
UE_LOG(LogTemp, Warning, TEXT("No damage to apply."));
}
}
Listing 11-16
AdvancedScriptingManager.cpp
```

#### 在蓝图中使用该系统

让我们看看如何使用它：

1.  将 AdvancedScriptingManager 角色添加到关卡中。
2.  为该角色创建一个蓝图，并将 OnDamageTaken 事件绑定到自定义逻辑（例如，更新生命值 UI 或触发粒子效果）。

高级脚本技术使开发者能够构建独特且复杂的游戏系统，从而提升游戏体验。通过将虚幻引擎的 C++ 能力与事件驱动编程和蓝图集成相结合，你可以创建高效且响应灵敏的机制。此示例演示了一个伤害系统，突出了这些技术的潜力。

## 插件与中间件集成

将插件和中间件集成到你的虚幻引擎项目中，允许开发者利用第三方工具和解决方案来扩展游戏功能。插件提供预构建的功能，而中间件则为物理模拟、音频处理或在线服务等任务提供强大的系统。这种集成减少了开发时间，同时能够使用先进技术。

### 插件与中间件集成的重要性

为什么这种集成至关重要？

*   **时间效率**：减少从头创建系统的需求
*   **增强功能**：利用专用工具处理复杂任务
*   **跨学科支持**：无缝集成物理、AI 或网络等系统
*   **行业标准**：采用经过验证的工具，确保兼容性和可扩展性

### 插件与中间件集成的核心组件

集成插件和中间件涉及的关键元素：

*   **插件安装**：添加虚幻引擎插件以增强功能
*   **中间件集成**：配置外部工具，如 Firelight Media 的声音引擎 (FMOD) 用于音频，或 Havok 用于物理
*   **自定义插件开发**：为特定游戏需求创建定制插件
*   **性能监控**：确保平稳运行，不降低性能

### 审查代码

清单 11-17 介绍了一个基本自定义插件模块的头文件结构，定义了其在虚幻引擎中的接口和生命周期钩子。

*   **IModuleInterface**：每个插件都必须实现的虚幻引擎接口。它提供了标准化的初始化和清理方法。
*   **StartupModule()**：当插件加载时，引擎会自动调用此函数。它是注册自定义组件、初始化系统或绑定事件的理想位置。
*   **ShutdownModule()**：当插件卸载时调用。它确保任何分配的资源或注册的元素都被正确清理，以避免内存泄漏或悬空引用。

```
#pragma once
#include "CoreMinimal.h"
#include "Modules/ModuleManager.h"
class FMyCustomPluginModule : public IModuleInterface
{
public:
virtual void StartupModule() override;
virtual void ShutdownModule() override;
};
Listing 11-17
MyCustomPlugin.h
```

清单 11-18 演示了如何通过定义启动和关闭行为来实现一个自定义的虚幻引擎插件。这对于使用模块化工具和功能扩展引擎功能至关重要。

*   **IMPLEMENT_MODULE**：向虚幻引擎注册模块，定义入口和出口点。它将你的插件连接到引擎的模块系统。
*   **StartupModule()**：在插件首次加载时执行逻辑——非常适合设置编辑器工具、注册组件或初始化数据系统。
*   **ShutdownModule()**：处理插件卸载时的清理工作，例如注销功能或释放资源。
*   **UE_LOG()**：输出日志消息，以便了解插件何时被激活或停用，有助于调试和跟踪插件行为。

```
#include "MyCustomPlugin.h"
#include "Modules/ModuleManager.h"
#include "Engine/Engine.h"
IMPLEMENT_MODULE(FMyCustomPluginModule, MyCustomPlugin)
void FMyCustomPluginModule::StartupModule()
{
UE_LOG(LogTemp, Warning, TEXT("My Custom Plugin Loaded!"));
}
void FMyCustomPluginModule::ShutdownModule()
{
UE_LOG(LogTemp, Warning, TEXT("My Custom Plugin Unloaded!"));
}
Listing 11-18
MyCustomPlugin.cpp
```

#### 示例：使用中间件（用于音频的 FMOD）

要集成 FMOD 中间件进行音频处理：

1.  **安装 FMOD 插件**：通过 Epic Games 启动器将 FMOD 插件添加到你的虚幻引擎项目中。
2.  **配置 FMOD**：链接你的 FMOD Studio 项目，并在编辑器中设置必要的配置。
3.  **集成音频事件**：使用蓝图或 C++ 在游戏中触发 FMOD 音频事件。

插件与中间件集成在扩展游戏能力方面潜力巨大。通过利用虚幻引擎的插件系统或第三方中间件，你可以增强功能、简化工作流程，并为音频、物理和网络等复杂系统采用行业标准技术。这种方法不仅节省时间，还能确保你的游戏在现代游戏市场中具有竞争力。



## 游戏开发的未来趋势

游戏开发行业随着技术、工具和玩家期望的进步而不断发展。未来趋势让我们得以一窥行业的发展方向，帮助开发者们为下一代游戏体验做好准备。虚幻引擎凭借其尖端功能，已经为其中许多创新铺平了道路。

### 理解未来趋势的重要性

为什么要关注未来趋势？

*   **保持竞争力**：帮助开发者在快速变化的行业中保持领先地位
*   **创新玩家体验**：融合尖端技术，打造沉浸式游戏玩法
*   **适应市场需求**：通过采用最新趋势来满足玩家期望
*   **长期可行性**：让游戏面向未来，在未来数年内保持可玩性和吸引力

### 游戏开发的核心趋势

*   **AI 驱动的游戏设计**：利用 AI 进行程序化生成、自适应游戏玩法和智能 NPC
*   **元宇宙与社交游戏**：扩展共享虚拟空间，打造协作和互动体验
*   **照片级真实感图形**：利用光线追踪和虚拟纹理等高级渲染技术
*   **云游戏**：通过流媒体服务减少对硬件的依赖
*   **可持续性**：使用节能技术构建环保游戏
*   **神经接口**：尝试脑机交互来控制游戏玩法
*   **区块链与 NFT**：探索去中心化经济和玩家拥有的数字资产

### 审查代码

清单 11-19 定义了一个自定义 AI 控制器，它能根据玩家行为或游戏条件动态调整自身行为。这种控制器对于在游戏中创建反应更灵敏、更智能的 AI 角色非常有用。

*   **AAdaptiveAIController**：`AAIController` 的一个自定义子类，为 NPC 实现动态且上下文敏感的决策能力
*   **AdjustBehaviorBasedOnPlayer()**：一个私有方法，负责修改 AI 策略，例如根据玩家的表现或距离，使 AI 变得更具攻击性或防御性

```
#pragma once
#include "CoreMinimal.h"
#include "AIController.h"
#include "AdaptiveAIController.generated.h"
UCLASS()
class MYGAME_API AAdaptiveAIController : public AAIController
{
GENERATED_BODY()
public:
virtual void Tick(float DeltaTime) override;
protected:
virtual void BeginPlay() override;
private:
void AdjustBehaviorBasedOnPlayer();
};
Listing 11-19
AIController.h
```

清单 11-20 展示了一个自适应 AI 控制器的实现，它根据玩家距离更新 NPC 行为，使敌方角色在游戏过程中反应更灵敏、更具动态性。

*   **AdjustBehaviorBasedOnPlayer()**：包含决策的核心逻辑。如果玩家在 500 单位范围内，AI 会切换到攻击性行为（例如，攻击或追击）。如果距离更远，则继续巡逻或执行其他被动行为。
*   **FVector::Dist()**：测量 AI 控制的角色与玩家之间的距离，这对于基于距离的决策至关重要。
*   **UE_LOG()**：将关键行为决策输出到日志，以便在游戏测试期间进行调试和观察。

```
#include "AdaptiveAIController.h"
#include "GameFramework/Actor.h"
void AAdaptiveAIController::BeginPlay()
{
Super::BeginPlay();
UE_LOG(LogTemp, Warning, TEXT("Adaptive AI Initialized!"));
}
void AAdaptiveAIController::Tick(float DeltaTime)
{
Super::Tick(DeltaTime);
AdjustBehaviorBasedOnPlayer();
}
void AAdaptiveAIController::AdjustBehaviorBasedOnPlayer()
{
// Example logic: Change NPC behavior based on player's actions
AActor* Player = GetWorld()->GetFirstPlayerController()->GetPawn();
if (Player)
{
FVector PlayerLocation = Player->GetActorLocation();
FVector NPCLocation = GetPawn()->GetActorLocation();
float Distance = FVector::Dist(PlayerLocation, NPCLocation);
if (Distance < 500.0f)
{
UE_LOG(LogTemp, Warning, TEXT("Player is nearby! Switching to aggressive behavior."));
}
else
{
UE_LOG(LogTemp, Warning, TEXT("Player is far away! Patrolling."));
}
}
}
Listing 11-20
AIController.cpp
```

像 AI 驱动的游戏设计、照片级真实感渲染和云游戏这样的未来趋势正在重塑游戏行业。通过保持信息更新并利用虚幻引擎的能力，开发者可以为这些变化做好准备，并创造出突破技术和玩家参与度界限的游戏。采用这些趋势能确保在充满活力和创新的游戏开发世界中保持竞争优势。

## 总结

本章探讨了广泛的先进游戏系统，这些系统使开发者能够创造沉浸式、动态和互动的体验。从程序化内容生成到跨平台支持和模组集成，本章提供了实践性的代码实现和架构策略，助你将游戏提升到新的水平。

在下一章中，我们将分析真实的案例研究和开发场景，这些场景将你目前学到的机制整合在一起。你将探索不同系统如何在完整的游戏循环中集成，包括匹配、Boss 战、任务进度、多人竞技场等等。

