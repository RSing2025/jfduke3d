# Technical map v0.1

| File | Inspected anchors | Responsibility |
|---|---|---|
| player.c | getinput 1863; processinput 2343; shoot 312; displayweapon 1355; incur_damage 62 | Player and weapons |
| actors.c | addammo 115; addweapon 144; hitradius 278; moveweapons 2298; moveactors 2989 | Actors and combat |
| sector.c | operatesectors 552; checkhitswitch 1157; breakwall 1558; checksectors 2924 | World interaction |
| menues.c | menus 1107; saveplayer 484; loadplayer 171; drawoverheadmap 4019; playanm 4445 | Interface and persistence |
| premap.c | cachespritenum 65; setupbackdrop 672; prelevel 702; newgame 1018; enterlevel 1412 | Initialization and assets |

Full game.c request failed. Build submodule, CON scripts, map data, exact behaviors and call graphs pending. Source anchors refer to inspected default branch snapshot; line numbers may drift. No code copied into STATION ZERO.
