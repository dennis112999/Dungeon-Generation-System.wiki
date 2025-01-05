# Dungeon-Generation-System Wiki

Welcome to the **Unity-Custom-Folder-Icons Wiki**! This Unity editor extension allows you to assign custom icons to folders within the Unity Project window, making it easier to organize and visually distinguish assets. This guide provides instructions for installation, usage, and customization options.

- **[Installation](#installation)**
- **[Usage](#usage)**
- **[How to Customize](#HowToCustomize)**

---
## Usage
1. RoomManager Settings
- Room Prefab: Assign a prefab with a `Room` component.
- Grid Settings:
   - `Grid Size X` and `Grid Size Y`: Adjust the dungeon grid dimensions.
   - `Room Width` and `Room Height`: Define room dimensions.
- Room Generation Settings:
   - `Max Rooms`: Set the maximum number of rooms. 
   - `Min Rooms`: Set the minimum number of rooms.

2. Runtime Controls
- Regenerate Rooms: Press the "Regenerate Rooms" button in the Unity GUI to generate a new dungeon layout.
- Debug View: View the grid and room positions in the Unity Editor using Gizmos.


## HowToCustomize

1. Modify Room Prefab:
- Add your custom art, components, or gameplay logic to the prefab assigned to _roomPrefab.

2. Adjust Parameters:
- Tweak grid size, room dimensions, and generation constraints in the RoomManager Inspector.

3. Add Features:
- Extend the Room or RoomManager scripts to include additional features such as enemies, loot, or traps.