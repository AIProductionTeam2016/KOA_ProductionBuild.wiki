Right now the base monster class, KOA_BASE_Monster, has no movement component. So if you try to make a blueprint of that class, you'll have a difficult time controlling him through blueprint programming. The solution is to create your own custom monster classes. To do this, create a c++ class that inherits from KOA_BASE_Monster, and add this little bit of code to it.

h file:
```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "KOA_BASE_Monster.h"
#include "KOA_TEST_SubMonster.generated.h"

/**
 * 
 */
UCLASS()
class KOA_PROTO_API AKOA_TEST_SubMonster : public AKOA_BASE_Monster
{
	GENERATED_BODY()
	
public:
	// Sets default values for this pawn's properties
	AKOA_TEST_SubMonster(const FObjectInitializer& ObjectInitializer);

private:
	/** AKOA_TEST_SubMonster movement component */
	UPROPERTY(Category = Pawn, VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	UPawnMovementComponent* MovementComponent;
};
```
cpp file:
```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#include "KOA_PROTO.h"
#include "KOA_TEST_SubMonster.h"

AKOA_TEST_SubMonster::AKOA_TEST_SubMonster(const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer)
{
	MovementComponent = CreateDefaultSubobject<UPawnMovementComponent, UFloatingPawnMovement>(TEXT("Movement Component"));
	MovementComponent->UpdatedComponent = CollisionCapsule;
}
```

In both, replace AKOA_TEST_SubMonster with whatever you've named your monster class. In the cpp file, I chose to use UFloatingPawnMovement as the movement class for my pawn, but you can also use your own custom pawn movement class that you create (if you feel up to the challenge). Just include that class's h file in the cpp for your monster class, and substitute UFloatingPawnMovement with the name of your own custom pawn movement class.