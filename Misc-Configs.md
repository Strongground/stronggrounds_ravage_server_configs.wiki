## Vehicles (used for spawn and AI vehicles
Contains RDS Civilian Pack vehicles and some vanilla ones.
    ``["RDS_Gaz24_Civ_03","RDS_Gaz24_Civ_02","RDS_Gaz24_Civ_01","RDS_Golf4_Civ_01","RDS_Ikarus_Civ_01","RDS_Ikarus_Civ_02","RDS_S1203_Civ_01","RDS_S1203_Civ_02","RDS_Octavia_Civ_01","RDS_Lada_Civ_01","RDS_Lada_Civ_02","RDS_Lada_Civ_03","RDS_Lada_Civ_04","RDS_Lada_Civ_05","C_Offroad_01_F","C_Truck_02_covered_F","C_Truck_02_transport_F","C_Hatchback_01_F","C_SUV_01_F","C_Truck_02_fuel_F","C_Van_01_transport_F","C_Van_01_box_F","C_Van_01_fuel_F","C_Offroad_02_unarmed_F","C_Van_02_transport_F","C_Van_02_vehicle_F"]``

## Custom Weapons Pool "Deutsches Waffengesetz" 

This is meant to represent what kind of guns people in a country with restrictive gun ownership laws like Germany could access during the first days of an Apocalypse, i.e. what they have legally available in their home or in their gun club. Modset is RHS+IFA3+WARFARETHAI+BWMOD 


``"rhs_weap_m38","hgun_ACPC2_F","rhs_weap_XM2010","hgun_Rook40_F",
"Bolt792x57_CZ550","rhsusf_weap_m1911a1","rhs_weap_m40a5","hgun_Pistol_heavy_02_F",
"Shotgun12Ga_SPAS12","rhsusf_weap_m9","rhs_weap_M590_8RD","hgun_P07_khk_F",
"Shotgun12Ga_M37","Pstl9x19_92FS","rhs_weap_M590_5RD","rhsusf_weap_glock17g4",
"Bolt762x51_M24SWS_Blk","Pstl9x19_FNGP35",rhs_weap_m38_rail","hgun_P07_F",
"rhs_weap_kar98k","hgun_Pistol_heavy_01_F","Bolt762x54_M9130_RIS","Pstl9x19_CZ75B",
"Shotgun12Ga_M870","Pstl9x19_N213B","LIB_K98_Late","Pstl11x23_SAARevolver",
"Bolt77x56_SMLE_RIS","Pstl9x19_NP22","LIB_K98ZF39","Pstl11x23_Revolver",
"LIB_G3340","Pstl9x19_NP42","LIB_M1903A3_Springfield","BWA3_P8",
"LIB_G43","Pstl9x19_P99","LIB_M1903A4_Springfield","Pstl9x19_FNGP35",
"Shotgun12Ga_MB590","Pstl11x23_M1911","Bolt792x57_Kar98K_RIS","Pstl9x19_CZSP01",
"LIB_Colt_M1911","LIB_M38","LIB_P08","Pstl11x23_SAARevolver",
"LIB_M44","LIB_P38","Pstl11x23_Revolver","LIB_SVT_40",
"LIB_WaltherPPK","BWA3_P8","Pstl9x19_P99","Pstl9x19_FNGP35",
"LIB_M9130","LIB_M1895","LIB_M9130PU","LIB_M1896"``

## Catch Fish 

Needs HEROS Survive for the fish and the wire items.

``THIS IS A FISHING SCRIPT EXECUTED FROM A TRIGGER OVER DESIRED WATER SURFACE:

CONDITION:

Any Player Present (repeatable)

this && "herl_ma_wire" in items player;

ON ACTIVATION:

player addItem "herl_eat_Fish";"PETRI HEIL!" HintC ["Du hast einen Fisch an Land gezogen!"];

MORE BELIEVABLE WITH TIMEOUT!!!``  

## Milk Animals & Harvest Apples

THIS IS A HARVESTING SCRIPT EXECUTED FROM A TRIGGER; NOTE: YOU NEED TO PLACE CUP APPLE TREES (OR ANY OTHER TREES OF THE KIND YOU WANT TO "GIVE" THE HARVEST) INTO THE AREAS WHERE THESE TREES ARE AS MAP OBJECTS;THE CODE DOESN'T WORK ON THE MAP OBJECTS!!!  ACTION IS AVAILABLE FROM ABOUT 5 METERS ACTIVATION DISTANCE AWAY.


CONDITION:

Any Player Present (repeatable)


ON ACTIVATION:  

player addAction ["Äpfel ernten",{player addItem "herl_eat_apple"; 
 "AN APPLE A DAY KEEPS THE DOCTOR AWAY!" 
 HintC ["Dieser Apfel ist garantiert ungespritzt - da kann ich die Schale mitessen!"];},[],0,true,true,"","typeOf cursorObject isEqualTo 't_malus1s'"]; 

player addAction ["Äpfel ernten",{player addItem "herl_eat_apple"; 
 "AN APPLE A DAY KEEPS THE DOCTOR AWAY!" 
 HintC ["Dieser Apfel ist garantiert ungespritzt - da kann ich die Schale mitessen!"];},[],0,true,true,"","typeOf cursorObject isEqualTo 'CUP_t_malus1s'"]; 

player addAction ["Ziege melken",{player addItem "herl_dri_milk"; 
 "DIE MILCH MACHT'S!" 
 HintC ["Mmmh, Ziegenmilch - sehr reich an Mineralien, Eiweiß und Fett!"];},[],0,true,true,"","typeOf cursorObject isEqualTo 'Goat_random_F'"];

## Recruit ALL units, placed or spawned! 

Makes all units recruitable by the RAVAGE code used for making the BLUFOR survivors recruitable. Create an .sqf with this code 

["man", "init", {

    _unit addAction ["Recruit Unit", "\ravage\actions\recruit.sqf",[_unit], 1, false, true, "", "alive _target && {group _target != group _this}"];

   _unit addAction ["Dismiss Unit", "\ravage\actions\dismiss.sqf",[_unit], 1, false, true, "", "alive _target && {group _target == group _this}"];

}, true, [], true] call CBA_fnc_addClassEventHandler;

and call it with execVM from the init.sqf
