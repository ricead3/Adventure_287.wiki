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

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8183fdfa-7fff-47e3-e926-6ce1507a7bb4"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Module Breakdown</span></h3><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Module | Role & Signals
-- | --
VGA Sync | Generates hsync, vsync, video_on, and raster counters pixel_x and pixel_y at 25 MHz
Room Modules | Each room is its own module mapping pixel_x [9:4] (40 columns) and pixel_y [8:4] (30 rows) onto a grid to create the room. Each one outputs its room’s wall color so it can be drawn correctly. It also outputs wall_hit used for collision detection.
Room Router | Instantiates all 14 room modules using their room IDs and uses a MUX to figure out what room needs to be displayed and collision set.
Collision Check | Instantiates room router using a bounding box (bx, by) to output a ‘blocked’ signal. This is used with the movement since it proposes the movement first to check if it’s valid before letting the player move.
Player Controller | Updates the player movement, item pickup/dropping, gate unlocking, edge transitions between rooms, and the blue maze paths on frame tick.
Playfield Renderer | Priority encodes the pixel colors. Things like the player square color matching the room color, the item sprites for the keys and chalice, and the walls and gates.
Sword Controller | Manages sword pickup, dropping, direction, and dragon defeat
Dragon Controller | Creates dragon graphics and movement for the dragon, and detects player collisions for game restart
issp_ctrl | Provides communication between joystick software and FPGA
Top de1 | Connects all game modules and manages user inputs, signals, and VGA outputs

</div><br /></b><!--EndFragment-->
</body>
</html>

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

**Clock Divider**

[DE1-SoC User Manual](https://www.mouser.com/datasheet/2/598/DE1-SoC_User_manual_v06-1214842.pdf)