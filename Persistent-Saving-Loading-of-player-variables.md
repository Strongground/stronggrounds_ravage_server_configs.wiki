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
## Save Player vars to DB
    //////////////////////////////////////////////////////////////////
    // Function file for:	Arma 3
    // Created by:			Savage
    // Clan: 				CalaverasCMP
    // Web : 				www.CalaverasCMP.com
    //////////////////////////////////////////////////////////////////

    // Save Profile //////////////////////////////////////////////////

    // _player = _this select 1;
    _player = player; // You
    _player_id = getPlayerUID player; // Number of Steam ID
    _player_name = profileName; // Name of player

    _db = ["new", _player_id] call OO_INIDBI; // Call database
    _check_db = "exists" call _db; // Check if database exists, if exists return TRUE, if not the result is FALSE
    // systemChat format ["DataBase exists: ---%1---", _check_db]; //Debug

    sleep .002; // Wait time

    //============	Save Stats
    //PLAYER
    _write_db = ["write", [_player_name, "location", position _player]] call _db;
    _write_db = ["write", [_player_name, "direction", getDir _player]] call _db;
    _write_db = ["write", [_player_name, "oxygen", getOxygenRemaining _player]] call _db;
    _write_db = ["write", [_player_name, "health", damage _player]] call _db;

    //INVENTORY
    _write_db = ["write", [_player_name, "getUnitLoadout", getUnitLoadout _player]] call _db;

    sleep .002;// Wait Time

    systemChat "Save Profile Complete"; // Show System Chat
## Load player values from DB
    //////////////////////////////////////////////////////////////////
    // Function file for:	Arma 3
    // Created by:			Savage
    // Clan: 				CalaverasCMP
    // Web : 				www.CalaverasCMP.com
    //////////////////////////////////////////////////////////////////

    // Load Profile //////////////////////////////////////////////////

    // _player = _this select 1;
    _player = player; // You
    _player_id = getPlayerUID player; // Number of Steam ID
    _player_name = profileName; // Name of player

    _db = ["new", _player_id] call OO_INIDBI; // Call database
    _check_db = "exists" call _db; // Check if database exists, if exists return TRUE, if not the result is FALSE
    // systemChat format ["DataBase exists: ---%1---", _check_db]; //Debug

    sleep .002; // Wait time

    //============	Load Stats
    // PLAYER
    _read_db = ["read", [_player_name, "location"]] call _db;
    _player setPos _read_db;
    sleep .001;

    _read_db = ["read", [_player_name, "direction"]] call _db;
    _player setDir _read_db;
    sleep .001;

    _read_db = ["read", [_player_name, "health"]] call _db;
    _player setDamage _read_db;
    sleep .001;

    _read_db = ["read", [_player_name, "oxygen"]] call _db;
    _player setOxygenRemaining _read_db;
    sleep .001;

    // INVENTORY
    _read_db = ["read", [_player_name, "getUnitLoadout"]] call _db;
    _player setUnitLoadout _read_db;
    sleep .001;

    systemChat "Load Profile Complete";