## Game Engine, Platform, Other Software
- **Engine**: Godot  
- **Platform**: PC  (Windows 10+)
- **Other Tools**: Blender (for modeling and rigging), Audacity (for audio editing), Krita or Photoshop (for textures and UI assets).  

---

## Scene State Diagram
<img width="1013" height="349" alt="3dgame-scene-diagram" src="https://github.com/user-attachments/assets/6771fedc-12ed-4cdf-9d56-5576c02471e4" />


---

## Game Object / Component Diagrams


---

## Game Object List

### **Player**  
(Prefab)  

**Description**  
Contains a ball to roll upon and a frog character to "move" it. The ball rolls according to platform orientation, and the frog responds to the ball’s movement with animations to remain balanced.  

**Tags**  
Player  

**Required Components**  
- Transform  
- RigidBody  
- Collider  
- Mesh Renderer  
- PlayerController  
- Animation Controller  

**Related Game Objects**  
- Parent: n/a  
- Children: Frog Rig  
- Associations: Platforms, Goal Button, Walls  

**Comments**  
This is the main controllable object. The ball’s rotation dictates Aro’s animation and motion.  

---

### **Platform (Biaxial)**  
(Prefab)  

**Description**  
A controllable platform that can tilt along both pitch and roll axes. The player uses keyboard input to change its orientation, influencing the ball’s gravity direction.  

**Tags**  
Platform  

**Required Components**  
- Transform  
- PlatformController (Biaxial)  
- Mesh Renderer  
- Collider  

**Related Game Objects**  
- Parent: Level  
- Children: Walls, Buttons  
- Associations: Player  

**Comments**  
Used in levels with full control mechanics.  

---

### **Platform (Uniaxial)**  
(Prefab)  

**Description**  
A platform that rotates along one axis (either pitch or roll).  

**Tags**  
Platform  

**Required Components**  
- Transform  
- PlatformController (Uniaxial)  
- Mesh Renderer  
- Collider  

**Related Game Objects**  
- Parent: Level  
- Children: Walls, Buttons  
- Associations: Player  

**Comments**  
Used in stages that limit control for added challenge.  

---

### **Platform (Static)**  
(Prefab)  

**Description**  
A static platform with no player control. It maintains a fixed angle or relies on player momentum from previous platforms.  

**Tags**  
Platform  

**Required Components**  
- Transform  
- Mesh Renderer  
- Collider  

**Related Game Objects**  
- Parent: Level  
- Associations: Player  

**Comments**  
Used for transitions, obstacles, or resting areas.  

---

### **Walls**  
(Prefab)  

**Description**  
Attached structures that restrict player movement across specific areas of a platform.  

**Tags**  
Obstacle  

**Required Components**  
- Transform  
- Collider  
- Mesh Renderer  

**Related Game Objects**  
- Parent: Platform  
- Associations: Player  

**Comments**  
Prevent Aro’s ball from falling off the platform or entering restricted areas.  

---

### **Button**  
(Prefab)  

**Description**  
An interactive button that broadcasts a signal when pressed. Can trigger events such as removing barriers or revealing hidden coins.  

**Tags**  
Trigger  

**Required Components**  
- Transform  
- Collider (Trigger)  
- ButtonInteraction  

**Related Game Objects**  
- Parent: Platform  
- Associations: Barrier, Game Manager  

**Comments**  
Pressed using the rolling ball.  

---

### **Barrier**  
(Prefab)  

**Description**  
A large wall or gate placed between platforms. Can be toggled on/off via interaction with buttons.  

**Tags**  
Obstacle  

**Required Components**  
- Transform  
- Collider  
- Mesh Renderer  
- BarrierToggle  

**Related Game Objects**  
- Parent: Level  
- Associations: Button  

**Comments**  
Controls access to different sections of a stage.  

---

### **Goal Button**  
(Prefab)  

**Description**  
Final button that ends the level when pressed.  

**Tags**  
Goal  

**Required Components**  
- Transform  
- Collider (Trigger)  
- GoalTrigger  

**Related Game Objects**  
- Parent: Platform  
- Associations: Game Manager  

**Comments**  
Transitions to the next level or win screen.  

---

### **Spring**  
(Prefab)  

**Description**  
A mechanical platform object that propels the player’s ball in the direction it is facing when activated. Used to help Aro reach higher or distant platforms and add momentum-based puzzle elements.  

**Tags**  
Propulsion  

**Required Components**  
- Transform  
- Collider (Trigger)  
- Mesh Renderer  
- SpringBehavior  

**Related Game Objects**  
- Parent: Level  
- Children: n/a  
- Associations: Player, Platform  

**Comments**  
Can be angled to control launch direction and force. Plays an animation or sound effect when triggered.  


---

## Component List and Flowcharts

### **PlayerController**  

**Description**  
Handles input from the player to tilt the platform along pitch and roll axes. Communicates directly with the platform’s transform to simulate gravity movement.  

**Requirements**  
- Platform Game Object  

**Provided by Engine**  
No (custom script).  

**Comments**  
Core mechanic linking user input to Aro’s motion.  

<img width="856" height="529" alt="Screen Shot 2025-10-22 at 10 52 59 PM" src="https://github.com/user-attachments/assets/c4857d2e-61e4-4ff3-b51d-03835dc86627" />


---

### **PlatformController (Biaxial / Uniaxial)**  

**Description**  
Controls platform rotation based on allowed axes and applies forces accordingly.  

**Requirements**  
- PlayerController input  
- Platform Game Object  

**Provided by Engine**  
No (custom script).  

**Comments**  
Restricts control as needed per platform type.  

---

### **ButtonInteraction**  

**Description**  
Detects player contact with buttons and triggers linked actions (barrier toggle, coin reveal, etc.).  

**Requirements**  
- Collider (Trigger)  

**Provided by Engine**  
No (custom script).  

**Comments**  
Simple interaction logic for in-game triggers.  

---

### **BarrierToggle**  

**Description**  
Listens for button signals and toggles barrier visibility and collision.  

**Requirements**  
- ButtonInteraction reference  

**Provided by Engine**  
No (custom script).  

**Comments**  
Manages barriers dynamically throughout levels.  

---

### **GoalTrigger**  

**Description**  
Handles completion conditions and transitions to the next level or win menu.  

**Requirements**  
- Game Manager reference  

**Provided by Engine**  
No (custom script).  

**Comments**  
Used at the end of each stage to manage progression.  

---

### **SpringBehavior**  

**Description**  
Applies a directional impulse to the player’s ball when contact is detected. The spring propels the player in the direction it is facing, allowing for vertical or angled launches between platforms. The launch strength and angle can be adjusted per spring instance for level design variety.  

**Requirements**  
- Spring Game Object  
- Collider (Trigger)  
- Player RigidBody reference  

**Provided by Engine**  
No (custom script).  

**Comments**  
Used to introduce momentum-based puzzle challenges and vertical navigation. Can trigger a sound or animation when activated.  

<img width="463" height="589" alt="Screen Shot 2025-10-22 at 11 45 15 PM" src="https://github.com/user-attachments/assets/6bb41ca0-db19-4619-87d5-ca37b67102fe" />


---

### **PauseGame**  

**Description**  
Interacts with the Time Manager to control the game’s pause state. When the player pauses the game, the component sets the time scale to 0, effectively stopping the game loop. Unpausing resets the time scale to 1. It also enables or disables a GUI Pause Menu, allowing the player to either resume or return to the Main Menu.  

**Requirements**  
- GUI Label  
- Canvas (for Pause Menu display)  

**Provided by Engine**  
No (custom script).  

**Comments**  
Coordinates with the Canvas and GUI Labels to display and manage the pause menu interface.  

<img width="626" height="409" alt="Screen Shot 2025-10-22 at 11 10 41 PM" src="https://github.com/user-attachments/assets/1d232c0f-4ec2-4d1e-ae40-4cc6d1fbe901" />


