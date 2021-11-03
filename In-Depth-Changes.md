Golems
All Golums useable at the same Time
Walk/Runspeed Increased
Clay		8/8		to		12/14
Blood		9/9		to		13/15
Iron		9/9		to		13/15
Fire		10/10	to		14/16

Threat Level Increased
All		11		to		13

Golem Stats
Golem Mastery
20	HP % baseline	20	HP % per level	0	Velocity % Min	40	Velocity % Max	25	Attack Rating baseline	25	Attack Rating per level
40	HP % baseline	30	HP % per level	5	Velocity % Min	60	Velocity % Max	50	Attack Rating baseline	50	Attack Rating per level

Clay Golem
35	HP % per level	35	Damage % per level	0	Slow % Min	75	Slow % Max							20	Clay Golem Attack Rating synergy
55	HP % per level	55	Damage % per level	10	Slow % Min	100	Slow % Max							30	Clay Golem Attack Rating synergy

Blood Golem
75	Lifesteal % Min	150	Lifesteal % Max	30	Lifesteal % transferred to caster	35	Damage % per level	0	Damage Received % transferred to caster	25	Caster Healing % transferred to golem			5	Blood Golem HP % synergy
100	Lifesteal % Min	200	Lifesteal % Max	40	Lifesteal % transferred to caster	55	Damage % per level	0	Damage Received % transferred to caster	35	Caster Healing % transferred to golem			10	Blood Golem HP % synergy


Iron Golem
150	Damage % returned baseline	15	Damage % returned per level											35	Iron Golem Armor synergy
200	Damage % returned baseline	20	Damage % returned per level											45	Iron Golem Armor synergy


Necro Skeletons
Walk/Runspeed Increased
Warriors	13/15		15/17
Mages		12/14 		13/15

Threat Level Increased
Warriors		10		to		12

Skeleton Mastery
8	HP per level	2	Damage per level	5	Revive Synergy HP % per level	10	Revive Synergy Damage % per level
16	HP per level	4	Damage per level	10	Revive Synergy HP % per level	20	Revive Synergy Damage % per level	

Revive Skeleton
(lvl < 4) ?lvl:(2+lvl/3)
(lvl < 4) ?lvl:(2+lvl/2)

50	HP % per level	7	Damage % per level	15	Attack Rating per level	15	Armor per level	
75	HP % per level	7	Damage % per level	15	Attack Rating per level	20	Armor per level	

Revive Skeletal Mages
7	HP % per level					10	Armor per level		
14	HP % per level					15	Armor per level

skill('Skeleton Mastery'.lvl)
(skill('Skeleton Mastery'.lvl)*2)
(Missle Damage doubled)



Summon Resist
20	Resistance % Min	75	Resistance % Max
25	Resistance % Min	125	Resistance % Max








Teeth Scaling
Mana reduced 6 to 4
Damage 4-8 to 6-10
Level Scaling Increased 
mag	4	2	2	3	4	5	8	2	3	4	5	6
mag	6	3	4	5	6	8	10	3	4	5	8	10





Bone Spear
par7 = 18 par8 = 5
(skill('Bone Wall'.blvl)+skill('Bone Prison'.blvl)+skill('Teeth'.blvl)+skill('Bone Spirit'.blvl))*par8					
(skill('Bone Prison'.blvl))*par8+(skill('Bone Armor'.blvl)+skill('Teeth'.blvl)+skill('Bone Spirit'.blvl))*par7					


Bone Spirit
par7 = 15 par8 = 5
(skill('Bone Wall'.blvl)+skill('Bone Prison'.blvl)+skill('Teeth'.blvl)+skill('Bone Spear'.blvl))*par8
(skill('Bone Prison'.blvl))*par8+(skill('Bone Armor'.blvl)+skill('Teeth'.blvl)+skill('Bone Spear'.blvl))*par7	















----------------------------------------------------------------------------------------------------------------

Druide
Ravens
5	# of max ravens					12	# of hits baseline
2	1	1	1	1	1	4	1	1	1	1	1	
10	# of max ravens					20	# of hits baseline	1	# of hits per level
4	2	3	4	5	6	8	2	3	4	5	6	(skill('Hurricane'.blvl))*par8
par8 = 50

Tornado
+skill('Raven'.blvl)*par6
par6 = 3


Hurricane
250	Duration baseline	0	Duration per level	9	Radius	20	Periodic Damage Delay					50	Duration synergy	9
500	Duration baseline	10	Duration per level	11	Radius	10	Periodic Damage Delay			5	Damage synergy	50	Duration synergy	10	Damage synergy

Spirit Wolfs
50	Attack Rating % baseline (also used for synergy)	25	Attack Rating % per level (also used for synergy)	5	# of max wolves	7	Armor % per level	50	Armor % baseline (also used for synergy)	10	Armor % per level (also used for synergy)	0	Resistance % baseline	5	Resistance % per level	1	75	20						8		2	1	2	4	5	8	6	1	2	4	5	8	

55	Attack Rating % baseline (also used for synergy)	28	Attack Rating % per level (also used for synergy)	7	# of max wolves	7	Armor % per level	50	Armor % baseline (also used for synergy)	15	Armor % per level (also used for synergy)	10	Resistance % baseline	8	Resistance % per level	1	75	20						8		4	2	4	5	8	10	8	2	4	5	8	10

Fenris
50	HP % baseline (also used for synergy)	25	HP % per level (also used for synergy)	3	# of max wolves					4	Armor % per level	0	Resistance % baseline	5	Resistance % per level	1	150	20						8		7	2	3	6	8	11	12	2	3	6	9	13
55	HP % baseline (also used for synergy)	28	HP % per level (also used for synergy)	5	# of max wolves					5	Armor % per level	10	Resistance % baseline	8	Resistance % per level	1	150	20						8		10	3	6	8	11	13	14	3	6	9	13	15

Schock Wave
Stun Length	40	Stun Length baseline	15	Stun Length per level
Stun Length 20	Stun Length baseline	10	Stun Length per level
75% Weapon Damage


Grizzly
25	Damage % baseline (also used for synergy)	10	Damage % per level (also used for synergy)									0	Resistance % baseline	5	Resistance % per level
30	Damage % baseline (also used for synergy)	15	Damage % per level (also used for synergy)	2								10	Resistance % baseline	8	Resistance % per level

Fury
100	% Anim frame rollback	100	Damage % baseline	17	Damage % per level	2	# of hits Min	5	# of hits Max
50	% Anim frame rollback	100	Damage % baseline	19	Damage % per level	2	# of hits Min	5	# of hits Max