# in-class-activities
## Devlogs
### W1
1. Detatching the Camera from the Cat GameObject and running the project causes the Camera to not follow the Cat - when the Cat moves, the Camera will not stay fixed within the Cat's face, but rather will stay in its initial position, floating in the air.
2. https://ani-m.itch.io/ani-m-w1-in-class-activity

### W2
1. The "r", "g", and "b" variables are all declared as Floats because the Color option on the Ball's SpriteRenderer Component will only take RBG values that are Integers or Floats, therefore excluding the String and Boolean from being potential type options. From here, the current RGB system that the SpriteRenderer Color option is set to is "RGB 0-1.0", not "RGB 0-255", which means that the Color option here is intended to take Float values.
2. "_bounces" is declared as a Integer variable because it serves the purpose of an incrementing counter. It would not make sense to have "0.1 bounces", "true bounces", or "'apple' bounces" - hence, all other variable types are not suited to the task of counting bounces, meaning that the "_bounces" variable must be an Integer.
3. The error in Step 4, Part 2 highlighted the end of the statement, indicating that a semicolon was missing there. The code would not compile without a semicolon present at the end of that line.

### W3
#### Activity 1: Methods Discussion (Table )
1. The parameters should be an Integer representing the player's dialogue choice (so 1 for the first choice, 2 for the second choice, and so on for however many choices there are), an Integer representing the player's current friendship level, and a Boolean representing whether the character secret was discovered. The return type should probably be a String representing the character's text response, but it could also be an Integer representing the appropriate response (ordered in a similar manner to the Integer for the player dialogue choice), as that could be given to another method responsible for finding and typing that response on screen.
2. This method's parameter should either be an Integer that will only range from 0-100 or a Float that will only range from 0-1 depending on personal discretion, though Float is probably more ideal. As there is not an output, the return type should likely be defined as Void.
3. The parameter should be a Float representing the exact time in which they pressed a key, as this variable needs to be a numerical value and more specific than an Integer. Depending on how specific this game will be with its ratings, the return type should either be a Boolean that signifies whether or not the time was within acceptable bounds to count as on-beat, or a String that returns the rating type ("Miss", "Poor", "Good", "Perfect", etc).

#### Activity 2: Components & Classes Metaphor (Table )
- The Class operates as a general design, or blueprint, that the Component will follow, where methods and member variables indicate specifications on the blueprint that may be modified in order to create a different type of the initial design.

#### Activity 3: Devlog Question
1. I believe this is due to the fact that the Ball's color is multiplied continuously by 1.5 in the GetColorMultiplier method if the Ball's speed exceeds the speed threshold. Therefore, the color will continue to get brighter the faster the ball is travelling.

### W4
#### Activity 1: Collision Discussion Activity (Table 18)
1. The Cat and SoccerBall do not need IsTrigger enabled, as they have to be solid objects. However, the goal does needs IsTrigger enabled as the ball needs to detect and pass through the goal when colliding, thus necessitating the goal to not physically prevent the ball from moving through it.

    As for which objects need a RigidBody Components, I would say that only Cat and SoccerBall need the RigidBody Component as they need to do physics simulations like moving around and bouncing when colliding.

2. The only error I ran into was the Cat performing a sort of "barrel roll" when touching the SoccerBall. This is because I forgot to enable the Freeze X, Y, and Z constraints to the Cat's RigidBody Component. Enabling these constraints fixed the problem.

### W5
To begin with, it's clear that requirement 2 necessitates that the class be given a MonoBehaviour in order to have it be able to be added as a Component to the Deer GameObject.

Additionally, a member variable that represents the Transform instance of the target GameObject that the deer will walk towards is needed to satisfy requirements 1 and 3.

Requirement 4 is a little confusing to me personally, but operating on the assumption that we do not need to account for a case where the GameObject which DeerW5 is a Component of has a NavMeshAgent: we can just have a member variable (not exposed to the inspector, probably unnecessary) that is instantiated with the NavMeshAgent Component reference.

As for requirement 5, I believe that this can be resolved by having Start() call the SetDestination() method from the reference to the NavMeshAgent with the Transform of the target GameObject as an argument.

### W7
#### Activity 1: Class Resource Guide
- Category Assignment - Unity Engine
- Link to document - https://docs.google.com/document/d/1XDWYyMudvxGwSmHYFAoLHSPJA9q0LByFpcUUr684WHo/edit?usp=sharing

#### Activity 2: Pair Programming
##### Specifications
- BatW6 makes the Bat chase the Cat object when enabled -> chase behavior should be in Update()
- Attachd to Bat GameObjects as a Component - Monobehaviour must be enabled
- Speed value tunable in editor - Member variable representing speed should be exposed to the Inspector via SerializeField
- BatManager must be able to call separate methods that stop and start the chasing behavior - two methods that enable/disable a check in Update() that then permits/disables chasing behavior

##### Answering Devlog Questions
- What member variables are needed?
    - Speed variable (exposed to editor, likely int)
    - WillChase variable (boolean)
- What methods does class need/what should these methods do?
    - Enabling chase behavior method (public, void, no parameters)
    - Disabling chase behavior method (public, void, no parameters)
    - Update() method (public, called every frame, used to check for/carry out chasing behavior)

### W8
1. The code of step 2 was incorrect because it did not allow for the muskrat to change position in relation to where it was looking in, but rather only in terms of the World Space. This would result in the muskrat being able to turn around just fine, but be unable to change position freely - essentially, it would appear to behave as though it were moving along an invisible line. To remedy this, I used the Transform.Translate() method and fed the Vector3 change present in the original code of step2 as an argument to the translation parameter. Using this particular method allows for the ability to specify the usage of Local Space when changing position, which is a crucial step if the muskrat is to move forward/backwards in the direction that it is facing.

### W9
Changes to the final project made during class are as follows:
- Collider Component was added to Katamari GameObject
- RigidBody Component was added to Player GameObject

The game-plan drawing that my table made can be found at the following link: https://docs.google.com/drawings/d/1FSY8yKzX0wDGC6D6kpoGuSic1ZzZS4_EXrOwKfsYx8c/edit?usp=sharing
- Nobody was assigned to a particular section as we all worked collaboratively on the document, so I'm afraid I can't clarify what particular section of this I worked on.

### W10
The modification to account for the rarity enum in our diagram breadown can be found at the following link: https://docs.google.com/drawings/d/1FSY8yKzX0wDGC6D6kpoGuSic1ZzZS4_EXrOwKfsYx8c/edit?usp=sharing
- This is the same link as last time, there has just been some changes to describe how the enum works into the system.

Changes to the final project made during class are as follows:
- Implemented explosion SFX/VFX for NPC when making colliding with something after it is ejected from the Katamari
- Background music added and looping
- GameOverUI displays correct total score according to how rarity should be factored into calculations

I believe that I have achieved the requirements for Milestone 2 already, as some features of Milestone 2 had been implemented in the check-in build, but I will double-check to see if I meet requirements. After this, the terrain needs to be actually built and properly decorated.

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
