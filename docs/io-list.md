# I/O list

Tag table `PP_IO_FactoryIO`, exported from TIA Portal. NC = normally closed (TRUE at rest).

| Tag | Address | Type | Comment |
|---|---|---|---|
| PB_Start | %I0.4 | Bool | Start button panel |
| PB_Reset | %I0.5 | Bool | Reset button panel |
| PB_Stop | %I0.6 | Bool | Stop button panel (NC) |
| Sen_BoxAtPlace | %I0.0 | Bool | Box at place |
| Sen_PartAtPlace | %I0.1 | Bool | Part at place |
| Sen_Detected | %I0.2 | Bool | Object Detected |
| Sen_C_limit | %I0.3 | Bool | C limit |
| ES_Emergency | %I0.7 | Bool | Emergency Stop Button (NC) |
| Sel_Auto | %I1.0 | Bool | Automatic |
| FIO_Running | %I1.1 | Bool | FactoryIO running |
| Pos_X | %ID30 | Real | Position X |
| Pos_Y | %ID34 | Real | Position Y |
| Pos_Z | %ID38 | Real | Position Z |
| Conv_Box | %Q0.0 | Bool | Conveyor Box |
| Conv_Part | %Q0.1 | Bool | Conveyor Part |
| Conv_Exit | %Q0.2 | Bool | Conveyor Exit |
| Rot_C_Plus | %Q0.3 | Bool | Gripper rotation C+ (not used) |
| Grip_Grab | %Q0.4 | Bool | Grab |
| Light_Green | %Q0.5 | Bool | Stack Light Green |
| Light_Yellow | %Q0.6 | Bool | Stack Light Yellow |
| Light_Red | %Q0.7 | Bool | Stack Light Red |
| Lamp_Start | %Q1.0 | Bool | Start Light |
| Lamp_Reset | %Q1.1 | Bool | Reset Light |
| Lamp_Stop | %Q1.2 | Bool | Stop Light |
| SP_X | %QD30 | Real | Set point X |
| SP_Y | %QD34 | Real | Set point Y |
| SP_Z | %QD38 | Real | Set point Z |
| Disp_Counter | %QD42 | DInt | Display Counter |
