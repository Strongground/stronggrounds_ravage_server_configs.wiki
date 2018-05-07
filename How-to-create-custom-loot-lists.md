# Create custom loot

## For AI only
This means, the loot will not spawn in loot containers, only in bandits, loners, traders, etc.
Create your mission, add this at the end of the init.sqf of your mission:

    waitUntil {!isNil "rvg_gearlist"};
      {
        0 = rvg_mainWeapons pushBack _x;
      }
    forEach ["FLAY_CompoundBow",
    "FLAY_RecurveBow",
    "other_gun_classname_of_your_choice",
    "other_gun_classname_of_your_choice"];

This example with the classnames for Flay's bows, you can add as many class names of weapons as you want.
 
Flay's bows magazines are... one reusable arrow only. So you'll need more arrows. You can add them in the general "loot" for AIs (what you'll find in backpacks, vests, uniforms of Bandits you'll have to kill):
 
Add this to the previous script
    {
      0 = rvg_Items pushBack _x;
    } 
    forEach ["FLAY_acc_Quiver",
      "FLAY_acc_Quiver_7B",
      "FLAY_acc_Quiver_7HE"];

and you'll find all the quivers for your bow then. (The first one is "precision" arrows, the second one is broadhead arrows, the third one is "Rambo style" with explosives heads.)
 
### Loot array names
#### Gear:
* `rvg_uniforms_lv1` // Military-grade uniforms
* `rvg_uniforms_lv0` // Clothing and guerilla clothes
* `rvg_vests`
* `rvg_headGears`
* `rvg_goggles`
* `rvg_backpacks`
* `rvg_gasmasks`
* `rvg_items`
* `rvg_uniqueItems`

#### Vanilla weapons (disabled when using modded weapons):
* `rvg_weaponsA3`
* `rvg_LMGA3`
#### Modded weapons:
* `rvg_weapons`
* `rvg_LMG`

#### Misc:
* `rvg_WeaponItems` - attachments like scopes, silencers, bipods
* `rvg_WeaponLights` - flashlights, laser etc.
 
This script will only modify the GEARLIST and allow you to find added stuff on bandits, renagades and survivors, not into loot containers:

### Example from "ROADS" mod
This is the script added in the ROADS init for example:

    waitUntil {!isNil "rvg_gearlist"};
    {
      0 = rvg_mainWeapons pushBack _x;
    } 
    forEach ["FLAY_CompoundBow",
      "prpl_benelli_pgs_rail",
      "prpl_benelli_14_pgs_rail",
      "arifle_mas_aks_74_sf",
      "hgun_mas_glock_F",
      "hgun_mas_grach_F",
      "hlc_smg_mp5k_PDW",
      "hlc_smg_mp5k",
      "hlc_rifle_M4",
      "RH_python",
      "RH_cz75",
      "RH_fn57",
      "RH_g17",
      "RH_g19t",
      "RH_tec9",
      "RH_bull",
      "RH_bullb",
      "RH_muzi",
      "RH_kimber",
      "Pstl11x23_SAARevolver",
      "Pstl9x19_CZSP01",
      "Auto792x33_MP44",
      "Smg9x19_MP5A5",
      "ffaa_armas_sdass",
      "ffaa_armas_sdassc",
      "ffaa_armas_ump",
      "ffaa_armas_hkmp5pdw"];
    {
      0 = rvg_Weapons pushBack _x;
    } 
    forEach ["Ej_akmtac",
      "ej_aa12t",
      "ej_m460",
      "ej_m4a1mkey",
      "ej_hk41610mk",
      "ej_scar",
      "ej_scarstandardmk",
      "prpl_benelli_14_rail",
      "prpl_benelli_rail",
      "prpl_benelli_14_pgs_rail",
      "arifle_mas_saiga",
      "arifle_mas_aks_74_sf",
      "arifle_mas_aks_74_sf_gl",
      "ej_hk4161060",
      "hlc_rifle_M4",
      "hlc_rifle_aku12",
      "RH_g18",
      "RH_usp",
      "RH_fnp45t",
      "Auto545x39_AK105",
      "Auto556x45_CQM4",
      "AG_MP9",
      "AG_MP9_sand"];
    {
      0 = rvg_Items pushBack _x;
    } 
    forEach ["FLAY_acc_Quiver",
      "rvg_rustyCanEmpty",
      "rvg_rustyCanEmpty",
      "rvg_rustyCanEmpty",
      "rvg_beansEmpty",
      "rvg_baconEmpty",
      "rvg_spiritEmpty",
      "rvg_frantaEmpty",
      "rvg_rustyCanEmpty",
      "rvg_beansEmpty",
      "rvg_baconEmpty",
      "rvg_spiritEmpty",
      "rvg_frantaEmpty"];
    {
      0 = rvg_uniqueItems pushBack _x;
    } 
    forEach ["ej_PVS14",
      "SureFire_ej",
      "ibexsmg_ej",
      "A3_GPNVG18b_F",
      "NVGoggles_mas_18",
      "ffaa_nvgoggles",
      "FLAY_acc_Quiver_7B",
      "FLAY_acc_Quiver_7HE",
      "RH_SFM952V_tan"];
    {
      0 = rvg_uniforms_lv1 pushBack _x;
    } 
    forEach ["U_RavenPMC",
      "TRYK_U_B_BLK_OD",
      "TRYK_U_B_NATO_OCP_BLK_CombatUniform",
      "TRYK_U_pad_hood_CSATBlk",
      "U_mas_usd_B_founiform1_o",
      "U_mas_usd_B_founiform2_o",
      "U_mas_usd_B_founiform4_o"];
    {
      0 = rvg_uniforms_lv3 pushBack _x;
    } 
    forEach ["TRYK_U_B_PCUHsW3",
      "TRYK_U_B_PCUGHs",
      "TRYK_U_B_PCUGHs",
      "TRYK_U_B_PCUODHs",
      "TRYK_U_B_PCUHsW5",
      "TRYK_U_B_PCUHs",
      "U_mas_usd_B_founiform10_o",
      "U_mas_usd_B_founiform9_o",
      "U_mas_usd_B_founiform11_o",
      "U_mas_rus_O_Gorka_uniform_f",
      "U_mas_rus_O_nbc",  
      "U_mas_mar_B_wint",
      "U_mas_mar_B_nbc",
      "U_mas_it_B_pcu",
      "U_mas_uk_B_CRW",
      "U_mas_uk_B_NBC",
      "U_mas_uk_B_pcu"];
    {
      0 = rvg_WeaponItems pushBack _x;
    } 
    forEach ["muzzle_snds_L",
      "acc_mas_flash_gun",
      "muzzle_mas_snds_AK",
      "SRS_ej",
      "SureFire_ej",
      "SFLMGMini_ej",
      "HLC_Optic_1p29",
      "muzzle_snds_AK545",
      "RH_M6X",
      "RH_X2",
      "RH_X300",
      "RH_anpvs10",
      "RH_SFM952V",
      "RH_SFM952V_tan",
      "RH_eotexps3",
      "RH_eotexps3_tan",
      "ibexsmg_ej"];

## Loot List Population
### as described by halek himself
    // Wait until Ravage gearlist is initialized
    waitUntil {!isNil "rvg_gearlist"};

    // Clear the standard loot lists
    rvg_weapons = [];
    rvg_headGears = [];
    rvg_backpacks = [];
    rvg_vests = [];
    rvg_goggles = [];
    rvg_uniforms_lv0 = [];
    rvg_uniforms_lv1 = [];

    // Populate the loot lists
    {
      _tmpHandle = rvg_weapons pushBack _x;
    } forEach ["Trixie_CZ550","hlc_rifle_awcovert","SG553","kio_l85a2_ris_ng","WR5_M14_WDL_RAIL_C","C1987_MP7_wcam","prpl_benelli_14_pgs_rail","hgun_mas_m9_F","RH_Deagles","hgun_mas_acp_F","RH_python","RH_m9c","RH_mp412","RH_kimber","RH_p226s","hlc_rifle_M1903A1_unertl","hlc_rifle_auga2_t","hlc_rifle_akm_MTK","wc_us_lmg_m1918","prifle_SA_Mosin","prifle_SA_Mosin","arifle_mas_saiga","prifle_SA_MP153_Tactical","arifle_mas_lee","arifle_mas_lee","hlc_smg_mp5a3","arifle_mas_ppsh","wc_gr_rifle_kar98","wc_gr_rifle_kar98","wc_gr_smg_mp40","hlc_rifle_psg1"];

    {
      _tmpHandle = rvg_headGears pushBack _x;
    } forEach ["H_Bandanna_gry","H_Bandanna_surfer_blk","H_Bandanna_camo","H_Cap_red","H_Cap_police","H_Cap_press","H_Cap_blu","H_Cap_grn_BI","rds_police_cap","H_mas_rus_beanie_Ow","H_mas_rus_beanie_O","H_mas_rus_HelmetCrew_B","H_mas_rus_helmet_ops_sf_gog_b","H_ShemagOpen_tan","H_ShemagOpen_khk","TRYK_Kio_Balaclava","TRYK_H_Bandana_wig_g","TRYK_H_Bandana_wig","TRYK_H_ghillie_over","TRYK_H_ghillie_over_green","rds_Woodlander_cap2","rds_Woodlander_cap1","TRYK_H_woolhat_cu"];

    {
      _tmpHandle = rvg_backpacks pushBack _x;
    } forEach ["B_AssaultPack_mcamo","B_Carryall_oucamo","B_Kitbag_cbr","B_mas_m_Bergen_al","B_mas_m_Bergen_us_m","B_mas_m_Bergen_acr_c","B_mas_m_Bergen_rpg_b","TRYK_B_AssaultPack_Type2camo","TRYK_B_AssaultPack_UCP","TRYK_B_Carryall_JSDF","TRYK_B_FieldPack_Wood","TRYK_B_Medbag","TRYK_B_Medbag_ucp","B_mas_rus_m_Bergen_rust"];

    {
      _tmpHandle = rvg_vests pushBack _x;
    } forEach ["V_HarnessO_brn","V_Rangemaster_belt","V_BandollierB_cbr","V_Press_F","TRYK_V_harnes_od_L","TRYK_V_PlateCarrier_ACU","TRYK_V_PlateCarrier_wood_L","TRYK_V_TacVest_coyo","V_mas_rus_sov_belt","V_PlateCarrier_Kerry","V_I_G_resistanceLeader_F","V_HarnessOGL_gry"];

    {
      _tmpHandle = rvg_goggles pushBack _x;
    } forEach ["L_Shemagh_Tan","PU_shemagh_Tan","PU_shemagh_White","PU_shemagh_GryO","G_mas_wpn_bala_gog_b","G_Bandanna_aviator","G_Bandanna_beast","G_Bandanna_khk","G_Bandanna_sport","G_mas_wpn_gasmask","Mask_M50","Mask_M40_OD","G_Shades_Green","G_mas_wpn_shemag_mask","G_Sport_Greenblack","TRYK_kio_balaclavas","TRYK_SpsetG_Glasses","G_mas_wpn_wrap_gog","G_mas_wpn_wrap_mask_t"];

    {
      _tmpHandle = rvg_uniforms_lv1 pushBack _x;
    } forEach ["TRYK_shirts_TAN_PAD_BLU3","TRYK_shirts_DENIM_od","TRYK_shirts_OD_PAD_RED2","TRYK_U_B_Denim_T_BK","TRYK_U_B_Denim_T_BG_WH","TRYK_T_camo_Desert_marpat","TRYK_T_TAN_PAD","TRYK_U_pad_j_blk","TRYK_U_denim_jersey_blu","TRYK_U_nohoodPcu_gry","TRYK_U_denim_hood_3c","TRYK_U_hood_mc","TRYK_shirts_PAD_YEL","TRYK_shirts_DENIM_RED2","TRYK_shirts_DENIM_R","TRYK_shirts_DENIM_od","TRYK_shirts_DENIM_BWH","TRYK_shirts_DENIM_BL","TRYK_U_B_PCUGs_OD_R","TRYK_U_B_PCUGs_gry_R","TRYK_U_B_PCUHs","TRYK_U_Bts_Wood_PCUs","TRYK_U_B_MARPAT_WOOD_CombatUniformTshirt","TRYK_U_B_fleece","TRYK_U_B_ODTAN_Tshirt","TRYK_U_B_ARO1_GRY_R_CombatUniform","TRYK_U_B_ACUTshirt","U_mas_rus_O_Gorka_uniform_l","U_FRITH_RUIN_TSH_wht_stk","U_FRITH_RUIN_offgrn","U_FRITH_RUIN_SDR_snip_crow","U_FRITH_RUIN_SDR_Tshirt_wht_zap","U_FRITH_RUIN_SDR_Tshirt_cry","U_FRITH_RUIN_sdr_fabtan_rs","U_FRITH_RUIN_sdr_fabmtp_rs","U_FRITH_RUIN_sdr_fab_rs"];

    {
      _tmpHandle = rvg_uniforms_lv0 pushBack _x;
    } forEach ["TRYK_shirts_TAN_PAD_BLU3","TRYK_shirts_DENIM_od","TRYK_shirts_OD_PAD_RED2","TRYK_U_B_Denim_T_BK","TRYK_U_B_Denim_T_BG_WH","TRYK_T_camo_Desert_marpat","TRYK_T_TAN_PAD","TRYK_U_pad_j_blk","TRYK_U_denim_jersey_blu","TRYK_U_nohoodPcu_gry","TRYK_U_denim_hood_3c","TRYK_U_hood_mc","TRYK_shirts_PAD_YEL","TRYK_shirts_DENIM_RED2","TRYK_shirts_DENIM_R","TRYK_shirts_DENIM_od","TRYK_shirts_DENIM_BWH","TRYK_shirts_DENIM_BL","TRYK_U_B_PCUGs_OD_R","TRYK_U_B_PCUGs_gry_R","TRYK_U_B_PCUHs","TRYK_U_Bts_Wood_PCUs","TRYK_U_B_MARPAT_WOOD_CombatUniformTshirt","TRYK_U_B_fleece","TRYK_U_B_ODTAN_Tshirt","TRYK_U_B_ARO1_GRY_R_CombatUniform","TRYK_U_B_ACUTshirt","U_mas_rus_O_Gorka_uniform_l","U_FRITH_RUIN_TSH_wht_stk","U_FRITH_RUIN_offgrn","U_FRITH_RUIN_SDR_snip_crow","U_FRITH_RUIN_SDR_Tshirt_wht_zap","U_FRITH_RUIN_SDR_Tshirt_cry","U_FRITH_RUIN_sdr_fabtan_rs","U_FRITH_RUIN_sdr_fabmtp_rs","U_FRITH_RUIN_sdr_fab_rs"];
    // Remove temporary handle for performance reasons
    _tmpHandle = nil