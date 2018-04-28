## Init Player DB and vars
    //////////////////////////////////////////////////////////////////
    // Function file for:	Arma 3
    // Created by:			Savage
    // Clan: 				CalaverasCMP
    // Web : 				www.CalaverasCMP.com
    //////////////////////////////////////////////////////////////////

    // Auto init /////////////////////////////////////////////////////

    sleep 0.001; // Wait time.
    titleCut ["", "BLACK FADED", 999]; // Start black screen intro

    _player = _this select 0;
    // _player = player; // You
    _player_id = getPlayerUID player; // Number of Steam ID
    _player_name = profileName; // Name of player

    _db = ["new", _player_id] call OO_INIDBI; // Call database
    _check_db = "exists" call _db; // Check if database exists, if exists return TRUE, if not the result is FALSE
    // systemChat format ["DataBase exists: ---%1---", _check_db]; //Debug

    sleep .001; // Wait time

    if (_check_db) then { // If _check_db is TRUE load this

        _load_profile = execVM "Load_Profile.sqf"; // Execute SQF
        sleep .001;	// Wait Time
        titleText ["Loading Your Profile...\n\nPlease Wait!","PLAIN", 5]; // Show text on center screen
        titleFadeOut 2;
        sleep 10; // Wait time
        
        } else { // If _check_db is FALSE load this
        
        _save_profile = execVM "Save_Profile.sqf"; // Execute SQF
        sleep .001; // Wait time
        titleText ["Creating your profile...\n\nPlease wait!","PLAIN", 5]; // Show text on center screen
        titleFadeOut 2;
        sleep 10; // Wait time
    };

    sleep .001; // Wait time

    "dynamicBlur" ppEffectEnable true;   
    "dynamicBlur" ppEffectAdjust [6];   
    "dynamicBlur" ppEffectCommit 0;     
    "dynamicBlur" ppEffectAdjust [0.0];  
    "dynamicBlur" ppEffectCommit 5;  
        
    titleCut ["", "BLACK IN", 5]; // Close black screen

    sleep 2; // Wait time

    // Auto Save Profile /////////////////////////////////////////////
    []spawn {
        while {true} do {
        sleep 300; // wait time (300 Seconds = 5 Minutes).
        _auto_save_profile = execVM "Save_Profile.sqf"; // Execute SQF
        systemChat "Profile Save"; // Show message on system chat
        };
    };
    //////////////////////////////////////////////////////////////////