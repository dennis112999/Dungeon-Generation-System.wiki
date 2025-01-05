# Dungeon-Generation-System Wiki

Welcome to the **Unity-Custom-Folder-Icons Wiki**! This Unity editor extension allows you to assign custom icons to folders within the Unity Project window, making it easier to organize and visually distinguish assets. This guide provides instructions for installation, usage, and customization options.

- **[Installation](#installation)**
- **[Usage](#usage)**
- **[How to Customize](#HowToCustomize)**

---

## Installation

### Step 1: Download the Unity Package

Navigate to the Releases section of this repository on GitHub and download the latest `.unitypackage` file for `Dungeon Generation System v1.0.0`.

### Step 2: Import the Package into Your Unity Project

1.  Open your Unity project where you want to use the Dungeon Generation System.
2.  In the Unity Editor, go to `Assets > Import Package > Custom Package...`.
3.  Select the downloaded `.unitypackage` file.
4. Import all included files when prompted.

### Step 3: Set Up the Dungeon Generation System

1.  Drag the `RoomManager` prefab (or script) into your scene hierarchy.
2.  Assign a room prefab to the `Room Prefab` field in the `RoomManager` component.
3.  Configure the grid size, room dimensions, and generation constraints in the `RoomManager` Inspector.

### Step 4: Test the System

1.  Press **Play** in the Unity Editor to see the procedural dungeon generation in action.
2.  Use the "Regenerate Rooms" button in the GUI or adjust the `RoomManager` parameters for testing different layouts.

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

---

## HowToCustomize

1. Modify Room Prefab:
- Add your custom art, components, or gameplay logic to the prefab assigned to _roomPrefab.

2. Adjust Parameters:
- Tweak grid size, room dimensions, and generation constraints in the RoomManager Inspector.

3. Add Features:
- Extend the Room or RoomManager scripts to include additional features such as enemies, loot, or traps.