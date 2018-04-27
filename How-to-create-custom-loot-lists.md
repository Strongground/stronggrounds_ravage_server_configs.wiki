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