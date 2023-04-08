# List of server command variables

g_gametype 0 = GT_FFA // free for all  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = GT_TOURNAMENT // one on one tournament  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = GT_SINGLE_PLAYER // single player ffa  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = GT_TEAM // team deathmatch  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 = GT_CTF // capture the flag  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 = GT_ELIMINATION // team elimination (Clan arena)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6 = GT_CTF_ELIMINATION // ctf elimination  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7 = GT_LMS // Last man standing  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8 = GT_MULTITOURNAMENT  
  
g_dmflags  
g_videoflags  
g_elimflags  
g_voteflags  
g_fraglimit  
g_timelimit  
g_capturelimit  
g_overtime  
g_friendlyFire  
g_friendlyFireReflect  
g_friendlyFireReflectFactor  
g_password  
g_passwordVerifyConnected  
g_needpass  
g_maxclients  
g_maxGameClients  
g_dedicated  
g_speed  
g_spectatorSpeed  
g_gravity  
g_gravityModifier  
g_gravityJumppadFix  
g_damageScore  
g_damageModifier  
g_damagePlums  
g_pushNotifications  
g_pushNotificationsKnockback  
g_cheats  
g_knockback  
g_quadfactor  
g_forcerespawn  
g_respawntime  
g_inactivity  
g_debugMove  
g_debugDamage  
g_debugAlloc  
g_weaponRespawn  
g_overrideWeaponRespawn  
g_weaponTeamRespawn  
g_motd  
g_motdfile  
g_helpfile  
g_helpMotdWelcomePrefix  
g_votemaps  
g_recommendedMapsFile  
g_votecustom  
g_synchronousClients  
g_warmup  
g_doWarmup  
g_restarted  
g_logIPs  
g_logfile  
g_logfileSync  
g_blood  
g_podiumDist  
g_podiumDrop  
g_allowVote  
g_balanceNextgameNeedsBalance  
g_balanceAutoGameStart  
g_balanceAutoGameStartTime  
g_balanceAutoGameStartScoreRatio  
g_balanceSkillThres  
g_balancePlaytime  
g_balancePrintRoundPrediction  
g_teamAutoJoin  
g_teamForceBalance  
g_teamForceQueue  
g_teamAntiWinJoin  
g_teamBalance  
g_teamBalanceDelay  
g_banIPs  
g_filterBan  
g_smoothClients  
pmove_fixed  
pmove_msec  
pmove_float  
g_floatPlayerPosition  
g_rankings  
g_listEntity  
g_cubeTimeout  
g_redclan  
g_blueclan  

g_enableDust  
g_enableBreath  
g_proxMineTimeout  
g_music  
g_spawnprotect  
g_freeze  
g_freezeRespawnInplace  
g_freezeHealth  
g_freezeKnockback  
g_freezeBounce  
g_thawTime  
g_thawRadius  
g_thawTimeDestroyedRemnant  
g_thawTimeDied  
g_autoThawTime  
//Following for elimination:  
g_elimination_respawn  
g_elimination_respawn_increment  
g_elimination_selfdamage  
g_elimination_startHealth  
g_elimination_startArmor  
g_elimination_healthReduction  
g_elimination_bfg  
g_elimination_grapple  
g_elimination_roundtime  
g_elimination_warmup  
g_elimination_activewarmup  
g_elimination_allgametypes  
g_elimination_spawnitems  
g_elimination_machinegun  
g_elimination_shotgun  
g_elimination_grenade  
g_elimination_rocket  
g_elimination_railgun  
g_elimination_lightning  
g_elimination_plasmagun  
g_elimination_chain  
g_elimination_mine  
g_elimination_nail  
  
g_elimination_lockspectator  
  
g_swingGrapple  
g_grapple  
  
g_rockets  
  
//dmn_clowns suggestions (with my idea of implementing):  
g_instantgib  
g_vampire  
g_vampireMaxHealth  
  
g_midAir  
  
g_coins  
g_coinsFrag  
g_coinsDefault  
g_coinTime  
  
//Regen  
g_regen  
g_lms_lives  
g_lms_mode  
g_elimination_ctf_oneway  
g_awardpushing //The server can decide if players are awarded for pushing people in lave etc.  
g_persistantpowerups //Allow missionpack style persistant powerups?  
  
g_catchup //Favors the week players  
  
g_autonextmap //Autochange map  
g_mappools //mappools to be used for autochange  
  
g_voteNames  
g_voteBan  
g_voteGametypes  
g_voteMinTimelimit  
g_voteMaxTimelimit  
g_voteMinFraglimit  
g_voteMaxFraglimit  
g_voteMinCapturelimit  
g_voteMaxCapturelimit  
g_voteMinBots  
g_voteMaxBots  
g_maxvotes  
g_voteRepeatLimit  
  
g_nextmapVote  
g_nextmapVotePlayerNumFilter  
g_nextmapVoteCmdEnabled  
g_nextmapVoteNumRecommended  
g_nextmapVoteNumGametype  
g_nextmapVoteTime  
  
g_humanplayers  
  
//used for voIP  
g_redTeamClientNumbers  
g_blueTeamClientNumbers  
  
//unlagged - server options  
g_delagHitscan  
g_delagAllowHitsAfterTele  
g_truePing  
sv_fps  
g_lagLightning //Adds a little lag to the lightninggun to make it less powerfull  
//unlagged - server options  
g_teleMissiles  
g_teleMissilesMaxTeleports  
g_pushGrenades  
g_newShotgun  
g_movement  
g_crouchSlide  
g_slideMode  
g_rampJump  
g_additiveJump  
g_fastSwim  
g_lavaDamage  
g_slimeDamage  
g_allowTimenudge  
g_fastSwitch  
g_fastWeapons  
g_regularFootsteps  
g_smoothStairs  
g_overbounce  
g_bobup  
g_passThroughInvisWalls  
g_ambientSound   
g_rocketSpeed   
g_maxExtrapolatedFrames   
g_delagMissileMaxLatency   
g_delagMissileDebug   
g_delagMissiles   
g_delagMissileLimitVariance  
g_delagMissileLimitVarianceMs  
g_delagMissileBaseNudge   
g_delagMissileLatencyMode   
g_delagMissileCorrectFrameOffset   
g_delagMissileNudgeOnly   
g_delagMissileImmediateRun   
  
g_teleporterPrediction   
  
//g_tournamentMinSpawnDistance  
g_tournamentSpawnsystem  
g_ffaSpawnsystem  
  
g_ra3compat  
g_ra3maxArena  
g_ra3forceArena  
g_ra3nextForceArena  
  
#ifdef WITH_MULTITOURNAMENT  
g_multiTournamentGames  
g_multiTournamentAutoRePair  
g_multiTournamentEndgameRePair  
#endif  
  
g_enableGreenArmor  
  
g_readSpawnVarFiles  
  
g_damageThroughWalls  
  
g_pingEqualizer  
g_eqpingMax  
g_eqpingAuto  
g_eqpingAutoConvergeFactor  
g_eqpingAutoInterval  
g_eqpingSavedPing  
g_eqpingAutoTourney  
  
g_autoClans  
  
g_quadWhore  
  
g_killDropsFlag  
  
g_killSafety  
g_killDisable  
  
g_startWhenReady  
g_autoStartTime  
g_autoStartMinPlayers  
g_countDownHealthArmor  
g_spawnHealthBonus  
g_powerupGlows  
g_screenShake  
g_allowForcedModels  
g_brightModels  
g_brightPlayerShells  
g_brightPlayerOutlines  
g_friendsWallHack  
g_friendsFlagIndicator  
g_specShowZoom  
g_itemPickup  
g_itemDrop  
g_usesRatVM  
g_usesRatEngine  
g_mixedMode  
g_broadcastClients  
g_useExtendedScores  
g_statsboard  
g_duelStats  
g_exportStats  
g_exportStatsServerId  
g_predictMissiles  
g_altFlags  
g_maxBrightShellAlpha  
g_allowDuplicateGuid  
  
g_botshandicapped  
g_bots_randomcolors  
  
g_pingLocationAllowed  
g_pingLocationRadius  
g_pingLocationFov  
  
g_tauntAllowed  
g_tauntForceOn  
g_tauntTime  
g_tauntAfterDeathTime  
  
// weapon config  
g_mgDamage  
g_mgTeamDamage  
g_railgunDamage  
g_lgDamage  
g_gauntDamage  
  
g_railJump  
  
g_teamslocked  
g_autoTeamsUnlock  
g_autoTeamsLock  
g_tourneylocked  
g_specMuted  
g_tournamentMuteSpec  
  
g_timeoutAllowed  
g_timeinAllowed  
g_timeoutTime  
g_timeoutOvertimeStep  
  
g_autoFollowKiller  
g_autoFollowSwitchTime  
  
g_shaderremap  
g_shaderremap_flag  
g_shaderremap_flagreset  
g_shaderremap_banner  
g_shaderremap_bannerreset  
  
//KK-OAX  
g_sprees  
g_altExcellent  
g_spreeDiv  
  
//Command/Chat spamming/flooding  
g_floodMaxDemerits  
g_floodMinTime  
g_floodChatMaxDemerits  
g_floodChatMinTime  
g_floodLimitUserinfo  
  
//Admin  
g_admin  
g_adminLog  
g_adminParseSay  
g_adminNameProtect  
g_adminTempBan  
g_adminMaxBan  
g_specChat  
g_publicAdminMessages  
  
g_maxWarnings  
g_warningExpire  
  
g_minNameChangePeriod  
g_maxNameChanges  
  
g_allowDuplicateNames  
  
g_unnamedPlayersAllowed  
g_unnamedRenameAdjlist  
g_unnamedRenameNounlist  
  
g_timestamp_startgame  
  
//Devotion  
pmove_autohop