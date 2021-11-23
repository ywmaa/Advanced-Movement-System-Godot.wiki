# GD Script Files

### "CharacterMovement_Base.gd" : The Movement System is Written here,
### so the movement could be used in player or AI by triggering some functions

### "PlayerGameplay.gd" : here it calls the functions that causes the player to move as an example for how the system should work  

### "Camera.gd" : handles the camera movement

### "Global.gd" : Has all global variables and enums

### "Interaction.gd" : attached to a raycast to do simple interaction system

### "Interactable.gd" : a simple script to extend to be able to turn an object into interactable

# Main Functions And its uses

## "CharacterMovement_Base.gd" main functions : 

### `AddMovementInput(direction: Vector3, Speed: float , Acceleration: float)`

### it makes the character move and calculates all the stuff like : 
### InputSpeed,
### InputIsMoving,
### InputAcceleration,
### ActualAcceleration,
### ActualSpeed


### `jump()`
### obvious, it makes the character jump :)



### `IKLookAt(position: Vector3)`
### makes the character look at a target 



# Variables And its uses


