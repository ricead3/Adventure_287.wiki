# Atari Adventure – ECE 287 Final Project

## Definition of the Problem

The objective of this project was to recreate a fully playable version of the Atari game *Adventure*. The original game requires players to move between interconnected rooms, collect items like keys and swords, unlock doors, and defeat dragons. The game must support real-time player controls, VGA graphics, collision detection, and game management while providing visual feedback for player actions, death, and victory.

## Background Information

### Original Game (Adventure, 1980)

*Adventure* was created in 1980 by Warren Robinett for the Atari 2600 Video Computer System and was inspired by the text-based game *Colossal Cave Adventure*.

The player controls a square avatar on a quest to find the magical chalice and return it to the Golden Castle. The first map variation, which we recreated, consists of a 14-room world containing two castles, yellow (gold) and black, that each require a key to unlock.

A three-segment green hallway connects the lower-right orange room and the entrance to the blue maze. The maze contains standard screen-edge transitions and non-Euclidean paths that wrap around to other sections of the maze. At the end of the maze is the Black Castle, which leads to orange and purple rooms containing the chalice needed to win the game.

### Hardware Platform and Video Timing

- **FPGA:** Altera Cyclone V (5CSEMA5F31C6)
- **Development Board:** DE1-SoC
- **System Clock:** 50 MHz
- **Pixel Clock:** 25 MHz
- **VGA Output:** 640x480 at approximately 60 Hz using the Analog Devices ADV7123 triple video DAC
- **Controller:** Atari 2600 9-pin joystick converted to a 5-bit bus (Up, Down, Left, Right, Fire)

## Description of Design

Our project is an FPGA-based version of the original Atari game *Adventure*. We developed the game in Verilog using Quartus Prime and implemented it on the DE1-SoC board. We handled player controls through an Atari 2600 joystick.

The player navigates connected rooms, collects items like keys and swords, defeats dragons, and returns the chalice to the upper golden room to win the game. Once the player completes this objective, the room displays a rainbow effect to celebrate the victory.

We used separate design modules to handle VGA output, movement, room creation, collision detection, dragons, and item interactions. We incorporated concepts learned throughout ECE 287, including FSMs, registers, counters, multiplexers, and comparators.

### Module Breakdown

| Module | Description |
| :--- | :--- |
| VGA Sync | Generates `hsync`, `vsync`, `video_on`, `pixel_x`, and `pixel_y` at 25 MHz. |
| Room Modules | Maps `pixel_x[9:4]` and `pixel_y[8:4]` onto a 40x30 grid. Outputs wall colors and `wall_hit` for collision detection. |
| Room Router | Instantiates all 14 room modules and uses a MUX to select the appropriate room and collision information. |
| Collision Check | Uses a bounding box (`bx`, `by`) to generate a `blocked` signal before allowing player movement. |
| Player Controller | Handles movement, item interactions, gate unlocking, room transitions, and blue maze navigation. |
| Playfield Renderer | Determines pixel color priority for the player, items, walls, and gates. |
| Sword Controller | Manages sword pickup, dropping, direction, and dragon defeat. |
| Dragon Controller | Handles dragon graphics, movement, player collisions, and game restart. |
| issp_ctrl | Provides communication between the joystick software and FPGA. |
| Top DE1 | Connects all game modules and manages inputs, signals, and VGA outputs. |



### Joystick Input

The joystick uses a combination of a Python Pygame script and a Tcl script to send signals to the FPGA board.

The Python script uses `pygame.joystick` to read controller inputs at 60 Hz and converts the controls (Up, Down, Left, Right, Fire) into a 5-bit string. It then uses `subprocess.Popen` to launch the Tcl script through Quartus and stream the controller data.

The Tcl script uses Quartus commands to communicate through JTAG and access the In-System Sources and Probes (ISSP) interface inside the FPGA. It also filters out the Hard Processor System (HPS) to ensure it targets the correct device.

## Results and Design Improvements

During the early stages of development, all rooms were contained within a single file. Eventually, we realized that managing 14 rooms in one file made development and debugging difficult. We separated each room into its own module and implemented a room router to select each room when needed.

Another improvement involved synchronizing player movement, room transitions, and blue maze paths and portals with a common frame update. This helped prevent screen tearing and reduced the risk of room transitions triggering multiple times when crossing screen boundaries.

The final result of our project was a success. The game is fully playable from start to finish.

## Conclusion

Our project demonstrated how digital logic concepts can be used to create a fully playable Atari game on the DE1-SoC. By combining our Verilog modules, we successfully created a complete game design.

Throughout the project, we deepened our understanding of ECE 287 concepts such as FSMs, registers, counters, and combinational logic while gaining experience in hardware implementation, debugging, and teamwork. We also completed a technical engineering project that we can showcase on our resumes, GitHub, and LinkedIn.

## Pictures and Videos
Adventure on DE1 SoC - Full Playthrough Video \
[![Adventure on DE1 SoC - Full Playthrough Video](https://i9.ytimg.com/vi_webp/FR0V1ZRAdrM/mq2.webp?sqp=COzs7dgG-oaymwEmCMACELQB8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGBMgJih_MA8=&rs=AOn4CLDfH9oH9NM8tWO0fTUKefCf5B1urw)](https://www.youtube.com/watch?v=FR0V1ZRAdrM) \
Key Pickup \
[![Dragon Death](https://i9.ytimg.com/vi/Gfu9EUbH9q4/sd2.jpg?sqp=CPDz7dgG-oaymwEoCIAFEOAD8quKqQMcGADwAQH4AbYIgAKAD4oCDAgAEAEYRiBTKGUwDw==&rs=AOn4CLDUO4JVKhDb505WKeUrUKCRoq-S4A)](https://youtube.com/shorts/Gfu9EUbH9q4) \
Gate Opening \
[![Gate Opening](https://i9.ytimg.com/vi/_dsa1nWicVA/sd2.jpg?sqp=CPDz7dgG-oaymwEoCIAFEOAD8quKqQMcGADwAQH4AbYIgAKAD4oCDAgAEAEYRSBWKGUwDw==&rs=AOn4CLAq51s3i6Iaam9A7o6qvahFJDq7HQ)](https://youtube.com/shorts/_dsa1nWicVA) \
Sword Pickup and Movement \
[![Sword Pickup and Movement](https://i9.ytimg.com/vi/q-lq8QmLdh0/sd2.jpg?sqp=CPDz7dgG-oaymwEoCIAFEOAD8quKqQMcGADwAQH4AbYIgAKAD4oCDAgAEAEYSSBYKGUwDw==&rs=AOn4CLDYIZVKZHS7W-CO1-mYkFDUQEYA_A)](https://youtube.com/shorts/q-lq8QmLdh0) \
Dragon Kill \
[![Dragon Kill](https://i9.ytimg.com/vi/2mE7qgHNPEQ/sd2.jpg?sqp=CJz27dgG-oaymwEoCIAFEOAD8quKqQMcGADwAQH4AbYIgAKAD4oCDAgAEAEYRCBXKGUwDw==&rs=AOn4CLB-rjI5DLYHjduJzL8Rov33SDTELg)](https://youtube.com/shorts/2mE7qgHNPEQ) \
Dragon Death \
[![Dragon Death](https://i9.ytimg.com/vi/nZH8_6E0_z8/sd2.jpg?sqp=CJz27dgG-oaymwEoCIAFEOAD8quKqQMcGADwAQH4AbYIgAKAD4oCDAgAEAEYSCBZKGUwDw==&rs=AOn4CLAM3LuRh5ITB3gYAKpN5nrMO-2J_g)](https://youtube.com/shorts/nZH8_6E0_z8) \
Chalice Victory \
[![Chalice Victory](https://i9.ytimg.com/vi/5OzcbeeOxs4/mq2.jpg?sqp=CPDz7dgG-oaymwEmCMACELQB8quKqQMa8AEB-AHUBoAC4AOKAgwIABABGEkgVyhlMA8=&rs=AOn4CLBe1uSOVZb6ztCOJl4TGdsuNAzlWw)](https://youtu.be/5OzcbeeOxs4) 

## Citations

**Original Game Concept and Map Layout**

Warren Robinett. *Adventure*. Atari, Inc., 1980.

**VGA Timing Parameters and Standard Sync Counter Structure (vga_sync.v)**

Pong P. Chu, *FPGA Prototyping by Verilog Examples: Xilinx Spartan-3 Version* (Wiley, 2008), Chapter 13, "VGA Controller I: Graphic." Standard 640x480 at 60 Hz VESA timing constants.

**Highlighted Code**

    hsync <= ~((pixel_x >= (H_DISPLAY + H_FRONT)) &&
               (pixel_x < (H_DISPLAY + H_FRONT + H_SYNC)));

    vsync <= ~((pixel_y >= (V_DISPLAY + V_FRONT)) &&
               (pixel_y < (V_DISPLAY + V_FRONT + V_SYNC)));

    assign video_on = (pixel_x < H_DISPLAY) &&
                      (pixel_y < V_DISPLAY);

**Clock Divider and USB Blaster JTAG Information**

[DE1-SoC User Manual](https://www.mouser.com/datasheet/2/598/DE1-SoC_User_manual_v06-1214842.pdf) \
[Cyclone V SoC Development Board Reference Manual](https://docs.rs-online.com/2c99/0900766b8148c94d.pdf)