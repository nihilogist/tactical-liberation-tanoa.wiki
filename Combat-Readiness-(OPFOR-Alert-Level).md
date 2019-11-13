As currently implemented in 

[readiness_increase.sqf](https://github.com/nihilogist/tactical-liberation-tanoa/blob/master/scripts/server/battlegroup/readiness_increase.sqf)

* Capturing a capital - 1-10 increase
* Capturing a sector - 1-6 increase
* Capturing a military sector - 5-16 increase
* Capturing a factory - 3-10 increase
* Capturing a tower - 1-4 increase

[sector_liberated_remote_call.sqf](https://github.com/nihilogist/tactical-liberation-tanoa/blob/master/scripts/server/remotecall/sector_liberated_remote_call.sqf)

Every 3-6 minutes a check is done to say:

* If Blufor hold more than 90% of sectors, combat readiness decays by 0.25 if above 0
* If combat readiness is less than 35 and also less than twice the number of blufor held sectors, increment by 0.25
* If combat readines is less than 60 and also less than 1.25 times the number of blufor held sectors, increment by 0.25
* If combat readiness would be over 100, set it to 100.