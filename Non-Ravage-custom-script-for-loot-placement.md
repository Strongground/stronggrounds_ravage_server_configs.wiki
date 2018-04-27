## Loot Init
    // Code taken from user "redarmy" from this forum thread: https://forums.bohemia.net/forums/topic/183264-ravage-mod/?page=156
    // All rights belong to original author. This code is unchanged except for legibility changes and indentation.
    if(isServer) then {

      // Set probability of loot spawning 1-100%
      _probability=100;

      // Show loot position and type on map (Debugging)
      _showLoot=true;

      // Set Weapon loot: Primary weapons, secondary weapons, Sidearms.
      weaponsLoot= ["Trixie_CZ550","hgun_mas_m9_F","hlc_rifle_awcovert","SG553","kio_l85a2_ris_ng","WR5_M14_WDL_RAIL_C","prpl_benelli_14_pgs_rail","C1987_MP7_wcam","RH_Deagles","hgun_mas_acp_F","RH_python","RH_m9c","RH_mp412","RH_kimber","RH_p226s","hlc_rifle_M1903A1_unertl","wc_us_smg_m1a1","rhs_weap_M590_5RD","hlc_rifle_auga2_t","hlc_rifle_akm_MTK","rhs_weap_m24sws_ghillie","prifle_SA_Mosin","prifle_SA_Mosin","arifle_mas_saiga","rhs_weap_asval_grip","prifle_SA_MP153_Tactical","arifle_mas_lee","arifle_mas_lee","hlc_smg_mp5a3","rhs_weap_m4_carryhandle","arifle_mas_ppsh","wc_gr_rifle_kar98","wc_gr_rifle_kar98","wc_gr_smg_mp40","hlc_rifle_psg1"];
      // Set items: Weapon attachments, first-aid, Binoculars
      itemsLoot= ["rvg_plasticBottleEmpty","rhs_mag_rgo","FirstAidKit","SmokeShellYellow","rhs_mag_rgn","SmokeShellBlue","rhs_mag_nspn_green","Chemlight_red","Chemlight_blue","APERSTripMine_Wire_Mag","rhs_mag_an_m14_th3","rhs_mag_fakel","rhs_pdu4","Rangefinder","Itemwatch","ItemGPS","rvg_ItemMap","ItemCompass","ItemRadio","rvg_canteenEmpty","rvg_canOpener","rvg_plasticBottle","rvg_plasticBottlePurified","rvg_spirit","rvg_franta","rvg_beans","rvg_beans","rvg_bacon","rvg_milk","rvg_rice","rvg_rice","rvg_rice","rvg_rustyCan","rvg_hose","rvg_guttingKnife","rvg_tire","rvg_purificationTablets","rvg_flare","rvg_rustyCanEmpty","rvg_beansEmpty","rvg_matches","rvg_matches","rvg_baconEmpty","rvg_spiritEmpty","rvg_frantaEmpty","rvg_canisterFuel_Empty","rvg_Geiger","rvg_docFolder","rvg_toolkit","rvg_antiRad","rvg_sleepingBag_Blue","rvg_foldedTent","rvg_money","rvg_notepad"];
      // Set Clothing: Hats, Helmets, Uniforms
      clothesLoot= ["TRYK_shirts_TAN_PAD_BLU3","TRYK_shirts_DENIM_od","TRYK_shirts_OD_PAD_RED2","TRYK_U_B_Denim_T_BK","TRYK_U_B_Denim_T_BG_WH","TRYK_T_camo_Desert_marpat","TRYK_T_TAN_PAD","TRYK_U_pad_j_blk","TRYK_U_denim_jersey_blu","TRYK_U_nohoodPcu_gry","TRYK_U_denim_hood_3c","TRYK_U_hood_mc","TRYK_shirts_PAD_YEL","TRYK_shirts_DENIM_RED2","TRYK_shirts_DENIM_R","TRYK_shirts_DENIM_od","TRYK_shirts_DENIM_BWH","TRYK_shirts_DENIM_BL","TRYK_U_B_PCUGs_OD_R","TRYK_U_B_PCUGs_gry_R","TRYK_U_B_PCUHs","TRYK_U_Bts_Wood_PCUs","TRYK_U_B_MARPAT_WOOD_CombatUniformTshirt","TRYK_U_B_fleece","TRYK_U_B_ODTAN_Tshirt","TRYK_U_B_ARO1_GRY_R_CombatUniform","TRYK_U_B_ACUTshirt","U_mas_rus_O_Gorka_uniform_l","rhs_uniform_gorka_r_y","U_FRITH_RUIN_TSH_wht_stk","U_FRITH_RUIN_offgrn","U_FRITH_RUIN_SDR_snip_crow","U_FRITH_RUIN_SDR_Tshirt_wht_zap","U_FRITH_RUIN_SDR_Tshirt_cry","U_FRITH_RUIN_sdr_fabtan_rs","U_FRITH_RUIN_sdr_fabmtp_rs","U_FRITH_RUIN_sdr_fab_rs","L_Shemagh_Tan","PU_shemagh_Tan","PU_shemagh_White","PU_shemagh_GryO","G_mas_wpn_bala_gog_b","G_Bandanna_aviator","G_Bandanna_beast","G_Bandanna_khk","G_Bandanna_sport","G_mas_wpn_gasmask","Mask_M50","Mask_M40_OD","rhs_scarf","G_Shades_Green","G_mas_wpn_shemag_mask","G_Sport_Greenblack","TRYK_kio_balaclavas","TRYK_SpsetG_Glasses","G_mas_wpn_wrap_gog","G_mas_wpn_wrap_mask_t"];
      // Set Vests: Any vests
      vestsLoot= ["rhs_acc_2dpZenit_ris","optic_Hamr","optic_DMS","wr5_m14_bipod","wr5_m14wdl_silencer","muzzle_snds_btrotex556","muzzle_snds_M","kio_muzzle_bfa","rhsusf_acc_M952V","C1987_o_suppressor_wcam","C1987_zeiss_AIM_wcam","bipod_01_F_mtp","FHQ_optic_MARS","FHQ_optic_LeupoldERT_tan","FHQ_optic_HWS","FHQ_optic_AimM_BLK","rhsusf_acc_grip3","FHQ_optic_HWS_G33","FHQ_optic_AIM","FHQ_optic_ACOG","FHQ_optic_AC11704","FHQ_optic_AC11704_tan","FHQ_optic_AC12136","HLC_Optic_1p29","hlc_muzzle_762SUP_AK","rhs_acc_dtk","rhsusf_acc_rotex5_tan","rhs_acc_rakursPM","rhsusf_acc_compm4","RH_suppr9","muzzle_snds_acp","RH_X300","RH_m9qd","rhs_weap_tr8","acc_mas_flash_gun","optic_mas_MRD","muzzle_mas_snds_LM","muzzle_snds_B","muzzle_mas_snds_L","bipod_03_F_blk","optic_mas_zeiss_c","prpl_benelli_muzzle_break","rhsusf_acc_nt4_tan","optic_DMS","hlc_acc_Surefiregrip","rhs_acc_1p63","optic_SOS","rhs_acc_ekp1","hlc_muzzle_762SUP_AK","rhs_acc_dtk1","rhsusf_acc_M2A1","hlc_optic_kobra","hlc_muzzle_Tundra","muzzle_snds_M","rhs_acc_rakursPM","acc_flashlight","rhsusf_acc_eotech_xps3","optic_MRCO","optic_Arco","rhsusf_acc_SpecterDR_D","V_HarnessO_brn","V_Rangemaster_belt","V_BandollierB_cbr","V_Press_F","TRYK_V_harnes_od_L","TRYK_V_PlateCarrier_ACU","TRYK_V_PlateCarrier_wood_L","TRYK_V_TacVest_coyo","V_mas_rus_sov_belt","V_PlateCarrier_Kerry","V_I_G_resistanceLeader_F","V_HarnessOGL_gry"];
      // Set Backpacks: Any packpacks
      backpacksLoot= ["rhs_6b27m_green_ess_bala","H_Bandanna_gry","H_Bandanna_surfer_blk","H_Bandanna_camo","rhs_beret_mp1","rhs_beret_vdv3","rhs_beret_milp","rhs_Booniehat_ucp","rhs_Booniehat_m81","H_Cap_red","H_Cap_police","H_Cap_press","H_Cap_blu","H_Cap_grn_BI","rhs_fieldcap_digi2","rhsusf_lwh_helmet_marpatd_headset","rds_police_cap","H_mas_rus_beanie_Ow","H_mas_rus_beanie_O","H_mas_rus_HelmetCrew_B","H_mas_rus_helmet_ops_sf_gog_b","H_ShemagOpen_tan","H_ShemagOpen_khk","TRYK_Kio_Balaclava","TRYK_H_Bandana_wig_g","TRYK_H_Bandana_wig","TRYK_H_ghillie_over","TRYK_H_ghillie_over_green","rds_Woodlander_cap2","rds_Woodlander_cap1","TRYK_H_woolhat_cu","B_AssaultPack_mcamo","B_Carryall_oucamo","B_Kitbag_cbr","rhs_sidor","rhs_rpg_empty","B_mas_m_Bergen_al","B_mas_m_Bergen_us_m","B_mas_m_Bergen_acr_c","B_mas_m_Bergen_rpg_b","TRYK_B_AssaultPack_Type2camo","TRYK_B_AssaultPack_UCP","TRYK_B_Carryall_JSDF","TRYK_B_FieldPack_Wood","TRYK_B_Medbag","TRYK_B_Medbag_ucp","B_mas_rus_m_Bergen_rust"];

      // Exclude buildings from loot spawn. Use 'TYPEOF' to find building name
      _exclusionList= ["Land_Pier_F","Land_Pier_small_F","Land_NavigLight","Land_LampHarbour_F"];

      private ["_distance","_houseList"];
      _mkr=(_this select 0);
      _mkr setmarkerAlpha 0;
      _pos=markerpos _mkr;
      _mkrY= getmarkerSize _mkr select 0;
      _mkrX= getmarkerSize _mkr select 1;

      _distance=_mkrX;
      if (_mkrY > _mkrX) then {
        _distance=_mkrY;
      };

      _houseList= _pos nearObjects ["House",_distance];

      {
        _house=_X;

        if (!(typeOf _house in _exclusionList)) then {
          for "_n" from 0 to 50 do {
            _buildingPos=_house buildingpos _n;
            if (str _buildingPos == "[0,0,0]") exitwith {};
            if (_probability > random 100) then {
              null=[_buildingPos,_showLoot] execVM "spawnloot.sqf";
            };
          };
        };
      } foreach _houseList;

    };//ISSERVER

## Spawn
    // Code taken from user "redarmy" from this forum thread: https://forums.bohemia.net/forums/topic/183264-ravage-mod/?page=156
    // All rights belong to original author. This code is unchanged except for legibility changes and indentation.
    if(isServer) then {
      _pos= (_this select 0);
      _pos0= (_pos select 0);
      _pos1= (_pos select 1);
      _pos2= (_pos select 2);
      _showLoot= (_this select 1);

      _BARREL = createVehicle ["Land_BarrelEmpty_F",[_pos0,_pos1,_pos2+0.1], [], 0, "can_Collide"];
      sleep 0.5;
      _holder = createVehicle ["groundweaponholder",[_pos0,_pos1,(getposATL _BARREL select 2)], [], 0, "can_Collide"];
      deletevehicle _BARREL;

      _type=floor (random 5);

      if (_showLoot) then {
        _id=format ["%1",_pos];
        _debug=createMarker [_id,GETPOS _holder];
        _debug setMarkerShape "ICON";
        _debug setMarkerType "hd_dot";
        _debug setMarkerColor "ColorRed";
        _txt=format ["%1",_type];
        _debug setMarkerText _txt;
      };

      // Spawn Weapon
      if (_type == 0) then {
        _weapon= weaponsLoot call bis_fnc_selectRandom;

        _magazines = getArray (configFile / "CfgWeapons" / _weapon / "magazines");
        _magazineClass = _magazines call bis_fnc_selectRandom;

        _holder addWeaponCargoGlobal [_weapon, 1];
        _holder addMagazineCargoGlobal [_magazineClass, 3];
      };

      // Spawn Magazines
      if (_type == 1) then {
        _weapon= weaponsLoot call bis_fnc_selectRandom;
        _magazines = getArray (configFile / "CfgWeapons" / _weapon / "magazines");
        _magazineClass = _magazines call bis_fnc_selectRandom;

        _holder addMagazineCargoGlobal [_magazineClass, 2];
      };

      // Spawn Items
      if (_type == 2) then {
        _item= itemsLoot call bis_fnc_selectRandom;
        _holder addItemCargoGlobal [_item, 1];

        _clothing= clothesLoot call bis_fnc_selectRandom;
        _holder addItemCargoGlobal [_clothing, 1];
      };

      // Spawn Vests
      if (_type == 3) then {
        _vest= vestsLoot call bis_fnc_selectRandom;
        _holder addItemCargoGlobal [_vest, 1];
      };

      // Spawn Backpacks
      if (_type == 4) then {
        _backpack= backpacksLoot call bis_fnc_selectRandom;
        _holder addBackpackCargoGlobal [_backpack, 1];
      };
    };//IsServer