Betaflight 4.4 brings improvements in the altitude, velocity, flightpath accuracy and landing behaviour of the GPS Rescue code, and includes many error handling changes.

## Intent

GPS Rescue is a safety feature intended to autonomously fly the quad back closer to the pilot.  This can be useful when:

- the radio link to the craft is lost (requires failsafe stage 2 to be configured to GPS Rescue)
- the video link to an FPV-controlled craft is lost, where the (requires switch activation of GPS Rescue)

In 4.4, and only when when working properly, the GPS Rescue process should:
- enable level mode
- climb to a defined altitude, 
- turn and point towards home, 
- fly the craft towards home at a set velocity,
- descend at a controlled rate once within a set distance from home,
- reduce forward velocity as the craft gets closer to home
- enable impact detection when below a set landing altitude
- automatically disarm on touching down

## Important General notes

GPS Rescue functionality can be very helpful, but does require a lot of setup, testing and checking.  If configured incorrectly you may have a flyaway, or the quad may just drop and be lost.  

You must test GPS Rescue very carefully before relying on it.  

Even if you do everything right, GPS Rescue may not bring the craft home.

**Remember:  The sticks MUST be wobbled by more than 30% to regain control after a real failsafe.**  (Stick wobbling is ignored during a switch induced rescue; control is immediately returned once the switch is reset).

Logging is very useful to check rescue performance, sensor data quality, and to tune the rescue altitude, heading and speed PIDs.

## Known issues

- Heading may occasionally be incorrect right at the start, and take several seconds of flying time to point to home.  This happens when the IMU has not had enough clean forward flight time to get enough GPS data to correctly determine the attitude of the quad in the lead to the rescue initiation.
- Sometimes, after a rescue, Level mode may acquire a fixed offset that is only cleared by a power cycle.  
- GPS units configured to use NMEA often update only once per second, or even slower.  This makes GPS Rescue very jerky, and almost unusuable. It's better to use UBlox, which by default return data regularly at 5 times a second.
- SBAS mode may cause problems with reliable GPS data, try turning SBAS mode to off if you have problems with SBAS on.

## Hardware requirements

GPS Rescue basically requires a working GPS module only.  Modern Ublox units work best.
If a baro is present, activating it may improve IMU altitude estimations.
If a compass (mag) is available, and if it has been properly calibrated, and the data is noise free, it may improve heading estimation.  Using an incorrectly calibrated or noisy compass will adversely affect the rescue.  Be sure to log your compass data and check that it is accurate and clean before enabling it.

## Important setup notes:

- **DO NOT FORGET: the GPS Rescue Hover throttle value MUST be set accurately!**   The correct value should cause the quad to climb while in level mode with the heaviest battery you intend to use.  You can test the right value by configuring Failsafe Stage 1 to enable Level mode, and adjust the level 1 throttle value so that the quad climbs a little bit in stage 1.
- **Always ensure that level mode hovers flat and true** before taking off.  GPS Rescue modifies the level mode set points, but if they are bad, it will have a lot of difficulty returning properly.  If the quad drifts sideways during return, it's usually because the accelerometer has a roll offset.
- **Always ensure the GPS unit has a strong satellite lock before relying on GPS Rescue**.  If the 'home point' is not set correctly before takeoff, the quad may target an incorrect home point or get the landing altitude completely wrong.  I recommend at least 8 satellites, and preferably 10, as seen in the OSD, before taking off.  At present, you can arm after only 5 satellites have a lock.  Wait for 30s after you can arm (ie after 10 satellites) for the home position to stabilise.  Running the quad for some time on an external battery before connecting your flight battery will result in a quicker lock when you need it.
- For mission critical use, plug the quad into a laptop at the take off point, and check how long it takes for the altitude and velocity values in the GPS tab to become stable.  This usually requires much more time than the blue flashing light or the ability to arm. The blue flashing light only means that 5 satellites have returned position data, not that estimate of home position is stable or accurate.  Once the GPS unit has learned which satellites are available, future accurate locks are much quicker, so there is a lot to be gained from bringing your laptop to the field and checking the GPS before takeoff.
- Think carefully about configuring the reset the home position on each arm option. Resetting on every new arm is OK for testing and normal use, since each time you arm, your home position is updated, and as the home position accuracy improves over time, you're sure to get the best home position estimate when you really do take off.  The downside is that if you disarm during the flight, GPS rescue will take you back to the new arm point, not to home.  So you only get 'one chance' at retrieving the quad - if it disarms in a bad spot, even if you get signal back, it will will never fly home.  In contrast, if you choose to only set the home position once, at first arm, it's important to delay arming until you are sure you have a solid home position estimate.  If you are just flicking the arm switch, impatiently, and take off as soon as you can arm, it is unlikely that you will have an accurate home position to return to.  Be patient when using the first arm only method.
- **Always confirm normal GPS Rescue behaviour at the start of a critical flight by performance testing with a switch**.  The GPS Rescue Mode switch will immediately enter GPS Rescue.  A better test of what actually happens is to emulate failsafe with a switch, since this shows what happens during the stage 1 period as well.  You can enter and leave GPS Rescue via the switch with immediate on and off effect.  Once a suitable switch is configured, check that the quad rotates and flies towards home and does all the right things before you are so far away that a true failsafe may occur.  
- In strong winds a lot of max angle may be required, and the craft may overshoot or land roughly.
- For real failsafe applications, the Stage 1 configuration is important, and the defaults must be changed.  There are two alternatives.  The first is to set stage 1 to hold all channels, including holding throttle at current values.  If you then get transient dropouts of less than Stage 1 duration, the quad will just keep flying straight, or, at whatever values it had just before the signal loss, and you'll temporarily have no control.  For long-range cruising this keeps the flight smooth despite brief dropouts.  The pilot must monitor the Rx link in the OSD or they may not realise they getting dropouts.  The second option for Stage 1, and probably the safest, is to enable Level Mode on an aux channel, and then enable Level mode, centre pitch, roll and yaw, and set throttle to a value that will make the quad climb.  This will jerk the quad around in Stage 1 whenever there is link loss of more than 300ms, but will provide the cleanest initiation of the Rescue process by getting the quad level for the climb.  Note that if signal restores during stage 1, the failsafe will not continue.  For most purposes a stage 1 period of 1.0 - 1.5s is optimal for long-range flying, since you then won't enter the rescue until you get dropouts of more than a second.
- Without a compass, the quad 'sets' the IMU attitude of the quad to the direction of travel over ground from data provided by the GPS.  **The quad must be travelling at least 2m/s, for at least several seconds, for the quad's attitude to be correctly adjusted by the GPS data.** The estimate at slow speeds is not very accurate, and may become inaccurate during dynamic acro flight.  The orientation data will be much more accurate if the quad is travelling fast and straight ahead some time previous to the rescue.  It's important fly straight and fast this before testing GPS Rescue at close range, or the IMU may be confused about the direction home.  Do not set a return velocity under 2m/s or the quad may not return accurately since the craft needs that return speed to update the IMU heading. 
- The GPS Rescue 'mode' switch will immediately initiate GPS Rescue when activated.  This can be used as an 'emergency' rescue for loss of FPV signal or for disorientation when flying LOS.  If a failsafe switch is configured, a similar outcome can be achieved by setting the switch mode to immediately action Stage 2.  There will be only a short delay before the quad should level out and climb, but its momentum will keep it moving as it was for at least a few seconds, so don't expect miracles.

## Tuning suggestions:

- Yaw P should be high enough that the quad rotates well enough at the chosen speed to track to home properly.  If too high, the nose of the quad will wander left to right as you return.  Default is pretty good.
- RollMix at 100 gives approximately the correct amount of roll to make 'co-ordinated' turns in level mode.  A higher value increases the relative amount of roll:yaw and may be needed for higher speed returns.  Zero means no roll at all.  Use the debug GPS_RESCUE_HEADING to see the amount of yaw and roll applied, while comparing the attitude of the quad to the angle to home.
- Altitude PIDs (throttle PIDs) are best adjusted with a very low set groundspeed (eg 50 cm/s), the quad pointing to home when initiating GPS Return, and a relatively sudden climb rate at the start.  PIDs too high lead to vertical oscillations after the initial climb.  Try to minimise them using classical PID control methods.  There is a very big delay from pushing the motors to gaining altitude.  The debug DEBUG_GPS_RESCUE_THROTTLE_PID will be most useful, it has throttle P and D, with the measured altitude vs the altitude target.
- Velocity PIDs are best adjusted after setting the altitude PIDs.  They directly control the pitch angle of the quad.  Too much P and/or D may cause slow oscillations on pitch.  Too much I may cause overshoot.  DEBUG_GPS_RESCUE_VELOCITY shows P and D with the speed to home and velocity targets.  Tune these with zero I.  Then add I until you see excessive over- and under- shoot.  
- The defaults should be 'about right' for a typical 5" freestyle quad. 
- The quad targets velocity in the direction of home.  If it must fly into wind, the maximum angle must be sufficient for the quad to overcome the wind.  Provided the angle is sufficient, the return home velocity should be reasonably accurately maintained.  Velocity I is important when flying into the wind.  On windy days, always confirm that the quad can overcome the wind.  A lot of battery power can be consumed flying into the wind, so don't leave it too late.


## Expected behaviours

- The disarm with remains active during switch-induced failsafe, including GPS Rescue.  Take care with disarm if the craft is configured to reset the home point after a disarm.
- To prevent flyaways, the low satellite sanity check will abort the rescue if satellite count falls below half the set GPS Rescue minimum sats for a cumulative increment/decrement period exceeding 10s.  
- At the point of initiation of a rescue, if the basic initial sanity checks fail (eg not enough satellites), there is a 20s 'do nothing but hover' period, before the craft disarms.  This applies, for example, in video loss scenarios where the pilot hits the switch and perhaps there were not enough satellites at the time.  The craft should level out at the hover throttle value and wait for pilot input or for the sanity check to get corrected.
- Even if all sanity checks are disabled, there is now an incremental up/down limit of 20s of sanity failure before the quad will be disarmed.  In other words, the quad will disarm itself, even if all sanity checks are 'off', in extreme failures of this kind.  If you don't like this, speak up.  It is a safety feature to prevent otherwise indefinite flyaways that could occur if sanity checks are disabled by the user.  The all sanity checks off option is intended only for testing, not for actual use.
- The minimum velocity required for IMU orientation from a GPS over-ground path is 2m/s
- When GPS Rescue is switch-initiated via a failsafe switch, there is no need to move the sticks more than 30% to regain control.  Control is regained immediately the switch is reversed.
- Minimum initiation distances of 20m, and altitudes as low as 2m allow closer range LOS setup, testing and tuning.  Closer distances may be useful when GPS Rescue is used as a emergency safety switch for LOS beginners.
- The default minimum initiation distance of 30m and minimum initiation altitude of 5m allow easier setup and testing in a small park.  
- GPS distance from home is measured and logged in cm (not metres) and angle in tenths of a degrees (not degrees) to improve accuracy and smoothness.
- If the user initiates GPS Rescue on a switch, the Aux channels are still "live".  This allows disarming, starting or stopping logging, etc, during a switch induced failsafe.  Flight channels (RPTY) will be set or held according to failsafe settings, and are live stick values are never passed during a failsafe, though the stick position is monitored since 30% stick wiggling is needed to exit GPS Rescue by stick movement.
- pitch angle change is limited to 25 deg/s.
- ascent and descent rates are user-configurable.
- max descent rate, when dropping from considerable height, is 2x the configured descent rate, reducing proportionally to the set descent rate as the craft gets closer to ground level.
- roll is mixed with the yaw correction to better maintain the intended path to home, especially in wind
- the default amount of roll is set as a percentage of the yaw value, with the default at 100 resulting in equal roll and yaw for small yaw rates, linearly reducing to no roll component at high yaw values
- the minimum return home altitude is always 5m above the home point, regardless of altitude control mode
- Landing box set to 5x5m by default, once within this box the landing phase starts
- Once below the landing altitude, even transiently, the craft enters `landing mode`, and descends at the set descent rate until it hits the ground.  The auto-disarm trigger is active only in landing mode.  While in landing mode, the craft can rotate to keep pointing to home, and some pitch control is retained, with the intent of opposing wind during the final landing stages.
- Descent phase involves inexorable reductions in target altitude, and reductions in velocity, as we approach home.  The descent rate starts at twice the set descent rate falling to the set descent rate when inside the landing box.
- Landing descent is terminated on impact, not on altitude, and the impact test is now much faster and more reliable, minimising bouncing or early in-the-air disarm issues. The threshold is not adjustable.  Noisy or damaged quads may falsely trigger the disarm.
- GPS Rescue settings are now included in the blackbox log header fields.
- Debugs to compare set altitude and velocity are provided
- There are five phases, `ASCEND`,`ROTATE`, `FLY HOME`, `DESCEND`, `LAND`.  Altitude control is active in each phase.  A `DO_NOTHING` phase, with a 10s limit, is applied in some situations while waiting for pilot input.
- `ASCEND` involves levelling, vertical ascent to the target altitude at the set ascend rate, and rotation to the maximum 90 deg/s. 
- `ROTATE` enables control of all axes other than Roll. The velocity target increases to the set value over one second. The return home altitude target is set.  Typically there is some passive altitude overshoot.  The code avoids undershooting more strongly.  The quad completes this phase when heading error is less than 5 degrees.
- `FLY HOME` The quad updates its heading, adding roll to the yaw to assist with wind control, and attempts to maintain altitude and velocity targets while flying home.  Pitch is allowed in the forwards direction only.  All axes are active.  Descent phase is entered once the quad is close enough to home.
- `DESCENT`Velocity and altitude targets are attenuated in proportion to proximity to home.  Backward pitch is permitted to help slow the quad down.  All axes are active.
- `LANDING` phase starts when inside the "landing box" and results in a fixed rate descent at the set descent speed.  The quad can turn to oppose the wind, and can pitch a bit.  On windy days it may drift.  The quad disarms on gentle impact with the ground.

| Phase | Function | Process | Termination |
| --- | ----------- | ----------- | ----------- |
| `ASCEND` | Level Mode, yaw and pitch active | Altitude target increased at ascend rate | Target height attained |
| ` ROTATE` | All axes except roll | Max 90 deg/s yaw | Yaw error < 15 degrees |
| `FLY HOME` | All axes active | Altitude, velocity and heading control | Within descent distance |
| `DESCEND` | All axes active | Altitude and velocity reduced steadily | Within landing box |
| `LAND` | Throttle, yaw and pitch (no roll) | Stepwise altitude reduction | Impact with ground |

## Problems and solutions

| Problem | Solution |
| -------- | --------  |
| Can't arm | GPS hasn't enough satellites. 10 is best.  Be patient. |
| Floats around on switch initiation | In "Do nothing" mode due to failure to initialise, reverse the switch |
| Doesn't level out for 1 second | Wasn't set to enter level mode in Stage 1 failsafe |
| Suddenly drops on initiation, but recovers | Stage 1 throttle value set too low, or not set |
| Drops 1s after initiation, stays low | GPS Rescue hover throttle value set too low |
| Tracks to one side during return | Level mode not calibrated properly, or calibration lost during flight |
| Drifts in final landing phase | Level mode not calibrated properly, or lost calibration during flight |
| Disarms while flying home | Not within 50% of target velocity or altitude for 20s or more in fly home phase |
| Altitude on return consistently low or high | Hover value not set correctly, not enough throttle I |
| Altitude on return randomly low or high | GPS Altitude drift - check its stability before takeoff |
| Altitude overshoots at start | Normal behaviour |
| Altitude droops below target at start | Set a higher altitude buffer if using current altitude `gps_rescue_alt_buffer`|
| Altitude droops below target at start | Throttle P and D too low |
| Altitude wobbles quickly during return | Throttle P and D too high |
| Altitude wobbles slowly during return | Throttle I too high |
| Long delay before turning | Delay reaching target altitude - large climb distance with ascent rate too slow |
| Long delay before turning | Delay reaching target altitude - hover value too low |
| Goes in wrong direction on initiation | Didn't fly forward at > 2m/s long enough for IMU to calibrate to GPS |
| Goes in wrong direction on initiation | Random unknown longstanding bug causing incorrect IMU heading value |
| Goes in wrong direction on initiation | Mag is used but is reporting bad information |
| Pitch wobbles up/down quickly during return | Pitch P and D are too high |
| Pitch wobbles up/down slowly return | Pitch P and D are too low, or pitch I is too high |
| Overshoots target on landing | Pitch I is too high, descent too fast or short |
| Yaw wobbles left/right all the time | Yaw P too high (unusual) |
| Yaw control is loose | Yaw P too low (likely only on large machines) |
| Landing is hard and doesn't disarm | GPS Altitude drift downwards, hits ground before landing altitude is reached - check GPS altitude stability before takeoff |
| Large control jumps every second | GPS unit is reporting values only once a second.  If NMEA, use UBlox mode |

## Notes about Sanity Check options

Sanity checks monitor the rescue.  They do this for both switch-induced, and real loss, GPS Rescues.  They are last ditch responses to a failure of the rescue process.  They validate that:

- the craft is outside the minimum distance at the start of the rescue
- satellite count is OK at the start of the rescue
- the satellite count stays OK during the rescue
- during the `ASCEND` phase, the quad is not stuck in a tree or otherwise can't climb
- during the `FLY_HOME` phase, that velocity to home is at least half the set velocity during the fly home phase
- during the `LANDING` phase and descent phase, that the descent rate is at least half the set descent rate (not stuck in a tree)

If any sanity check fails, the craft cannot complete the rescue successfully.  It either has no idea where to go, or is already going in the wrong direction, or is stuck.  After some reasonable time, the craft should be disarmed so that it will fall without travelling too far or climbing too high, or not flatten the battery or burn the motors.  If not stuck, it will fall without the levelling mode and motors active, to avoid injury to people or property below.

Sanity checks do not cover every failure possibility.  There is no check on absolute altitude during the fly home phase, for example. If sanity checks are too aggressive, they can cause false or premature termination of the rescue, leading to an unnecessary disarm and crash.  It is very difficult to find the right balance.

Note that 'performance based' sanity checks rely on GPS data.  False or erratic data may not only send the craft the wrong way (without us having any way of knowing), it may also falsely trigger a sanity check, or may prevent sanity checks from identifying a true failure.

A sanity check failure due to signal loss will inevitably be a disarm the craft, to prevent indefinite flyaways.  For switch-induced failsafe, sanity checks have an extra delay period, to allow the pilot time to reverse the switch.

There are three sanity check modes:
- `RESCUE_SANITY_ON` - this gives the strongest sanity check behaviour, and does the same thing if the rescue was stick initiated or due to real signal loss 
- `RESCUE_SANITY_FS_ONLY`- this is the default, giving strong sanity check behaviour for true RC link loss, and additional time to reverse the switch for switch-induced failsafe.
- `RESCUE_SANITY_OFF` - this is intended for testing only.  It does not not really turn "all checks off" anymore.  The quad will still disarm, but after an extra delay period. 

For sanity checks with a time element, we use a cumulative up/down counter.  Starting from zero, the counter increases by 1 every second the value is 'bad', and decreases by 1 every second it is 'good'.  Once the accumulator reaches the sanity check time-out, the sanity check fails.


This table explains the currently implemented sanity checks. 

|  Mode  |  `SANITY_ON`, or true failsafe in `SANITY_FS_ONLY`  | Stick induced `SANITY_FS_ONLY`, or `SANITY_OFF`  |  Notes  |
|  -------------  |  ------------  |  -------------  |  ------------  | 

| No Home Fix on initiation | Immediate disarm | `Do_Nothing` for 10s then disarm | Usually it is impossible to arm with no home fix. |
| Initiate inside min DTH | immediately enters landing mode  | immediately enters landing mode | Craft should slowly land itself and disarm on touch-down |
| GPS hardware failure | immediate disarm  | disarm after 10s | Should never occur mid-flight |
| Initiate but in crash recovery mode | immediate disarm | disarm after 10s | GPS Rescue cannot function while in crash recovery mode |
| Climb Phase failure | disarm after 10s | disarm after 10s | climb rate less than half the set rate for cumulative 10s |
| Low Sats | disarm after 10s | count 10s, `Do Nothing` for 10s, then disarm | sat count less than half the GPS Rescue minimum number |
| FlyHome failure | 20s then disarm | count 20s, `Do Nothing` for 10s | can't maintain at at least half the set velocity in the direction of home for cumulative 20s. |
| Landing Phase failure | 10s then disarm | 10s then disarm | descend rate less than half the set rate for cumulative 10s |

* 'Do Nothing' centres sticks and hovers to give the user time to reverse the failsafe switch, if used.
** In `SANITY_OFF` mode, the craft can be armed with no home fix, but the rescue will fail, and the craft will disarm and crash after 10s of hovering, whenever the pilot attempts to enable a GPS Rescue.


The 4.4 default is `RESCUE_SANITY_FS_ONLY`.  In this mode, only true failsafe will if the switch is activated, the machine will try to fly home.  If the rescue is initiated inside the `MIN_DTH` limit, the quad will enter `LANDING_PHASE`, rotate, and slowly drop.  If the sat count is too low at the start, there will be a 10s period where the quad will try to handle the situation with the data it has, which could result in erratic behaviour, before the sanity counter reaches 10.  After that, there will be a further 10s hover in level mode (the "do nothing" period), before the quad disarms.  The pilot can undo the switch at any point to recover control.  Similarly, if, during the rescue, the quad flies off the wrong way, there is a 20s timer on the failure itself, plus a further 10s for the pilot to undo the switch.  For all switch initiated rescues, the best action, as soon as the pilot realises the rescue is failing, is to undo the switch, and take control back; if they wait too long, the quad may drop and crash, or get so far away that it becomes irrecoverable.

A common use model is to initiate switch failsafe rescue when FPV video is lost.  Provided the sat count is good, the rescue should work properly.  It should not take long to climb enough to get video back.  If, at the same time, something else went wrong, ie a low sat count, the rescue may fail, and the quad may float around or climb slowly waiting to get useful GPS data.  Without video, the pilot won't know what is going on.  The craft could be flying away in a weird direction, or stuck in a tree, or almost anything.  A good rule of thumb would be that if the video has not come back within 20s, it's best to undo the failsafe switch and disarm.  

`RESCUE_SANITY_ON` results in immediate When using GPS Rescue for long-range, a failure of the rescue will mean loss of the quad.  It may be preferable to lose the quad somewhere close to where the link failed, especially if it tries to fly off in the wrong direction.  In this case, an immediate disarm as soon as the sanity check timer fails may be preferable.  Using `RESCUE_SANITY_ON` may make more sense in this scenario.  It will disarm as soon as the sanity check fails, without the countdown timers.

The last option is `RESCUE_SANITY_OFF`.  This basically ignores the sanity checks.  It should never be use for normal flight. It is intended for close range testing or debugging only.  To avoid flyaways, a rescue failure for more than 10s will disarm the quad, even in this mode.


**Sanity checks `OFF`:**
- *Never fly with sanity checks off, for safety reasons*.
- With sanity checks off, the craft will ignore sanity checks for 10s then disarm.
- It is safer for the quad to disarm itself than to actively flyaway without any flightpath or safety checks.
- Sanity checks off only makes sense for close range switch testing, because the pilot can regain control, in the event of a rescue failure, by reversing the switch
- Sanity checks off may be used to test outcomes with true link loss ONLY if the quad is tethered or otherwise immobilised.

**Sanity checks `ON`:**
- The machine will disarm on a Sanity check failure as soon as it times out, whether from a real Rx loss failsafe or a switch induced failsafe.
- This mode is most useful for situations where it is best to crash (disarm) as soon as the failure to rescue is detected

**Sanity checks `FAILSAFE ONLY`:**
- During a `true` Rx Link Loss failsafe, a sanity check failure will disarm the craft as per Sanity Checks `ON`.
- During a switch activated GPS Rescue, an additional 10s `DO NOTHING` hover time applies, giving the pilot time to reverse the switch.
- This is useful when testing switch-induced GPS rescue, or when using GPS rescue by switch to handle FPV loss or as an emergency 'get me home' switch.

**Allow arming without fix (hazardous!):**
- Never allow arming without a home point fix if you want GPS Rescue to get you home!
- Without a GPS Home Point fix, the machine may not know where to fly home to
- If it doesn't know where to fly home to, an incorrect flightpath flyaway may occur
- Arming without fix may be used to test rescue outcomes under failure conditions ONLY if the quad is tethered or otherwise immobilised.

<HR>

Flash usage on F411 is reduced by half a percent.

The PR code has been flight tested on typical 5" quads with good results, including on windy days.  The image shows the 'tracking' debug with typical response.
 
![Typical flightpath](https://user-images.githubusercontent.com/11737748/169495063-fb1bf3cc-efcd-42d8-bc93-c318c884c3af.jpg)