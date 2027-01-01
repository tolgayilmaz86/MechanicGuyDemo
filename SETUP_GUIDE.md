# Racing Setup Quick Reference Guide

This document shows all the recommendations of MechanicsGuy and what each setup change does.
The tables come from [`guide.json`](guide.json), the same data that the app uses. To get the app, go to the [main page](README.md).

## How to read the recommendations

Start with a dry, open setup for your car and track. Check which controls the series permits.
These priorities are starting points for testing. They do not predict the fastest setup.

1. Select the symptom that occurs first.
2. Read the hint and the note for the lowest priority number.
3. Skip a change if its condition does not apply.
4. Test one small change at a time. For a **Combined test**, use the steps together.
   Compare laps with similar fuel loads, tire wear and track conditions.
5. Restore the previous value if the symptom gets worse.

The arrows show the intended effect. ↑ means more and ↓ means less.
The tables use ± for a check that can lead to either direction. The app shows a neutral marker.
A higher garage number can give less damping or less intervention.

For a snap, the app combines all three phases at the selected speed.
If two symptoms require opposite changes, open **Conflicting changes**. Select the item to compare the symptoms.
The app excludes that item from the checklist. Identify which symptom occurs first before you choose a direction.

**Primary** changes have priorities 1 to 3. **Secondary** changes start at 4.
**Conditional** can appear at any priority. Check the condition even if you hide hints and notes.
A **Combined test** appears only for the exact selection shown in [Combined tests](#combined-tests).

For example, if the car runs wide on a fast exit, check front suspension travel at the apex and exit.
A larger front bump rubber gap delays contact. If the suspension never reaches the rubber, skip this test.
Restore the previous gap if the splitter touches or the car becomes unstable.

The [Aston Martin manual, pages 14 and 15](https://s100.iracing.com/wp-content/uploads/2026/01/Aston-Martin-GT3-Evo-V1.pdf#page=14)
explains bump rubber clearance. The exit test applies this principle to a possible cause of understeer.
The [BMW M4 GT3 manual, page 16](https://s100.iracing.com/wp-content/uploads/2024/07/BMW-M4-GT3-Manual_V3.pdf#page=16)
describes the combined rear spring and ride height test. Check the available adjustments for your car.

## Terms

### Turn phases

- **Entry**: Braking and initial steering input
- **Apex**: Mid-corner before acceleration
- **Exit**: Acceleration as you release steering lock

### Turn speeds

- **Low-Speed**: Slow corners where mechanical grip has the most effect
- **Mid-Hi-Speed**: Faster corners where aerodynamic balance can affect grip

### Car behaviors

- **Understeer**: The front tires lose grip first. The car turns less than you intend.
- **Oversteer**: The rear tires lose grip first. The car rotates more than you intend.
- **Snap, understeer to oversteer**: The car runs wide, then the rear slides in the same corner.
- **Snap, oversteer to understeer**: The rear slides, then the car runs wide in the same corner.

### General symptoms

- **Braking Instability**: The rear moves sideways or the rear wheels lock during braking.
- **Power Wheelspin**: One or both rear wheels spin under power. Check which wheel spins first.
- **Straight-Line Instability**: The car wanders on a straight with steady steering input.
- **Low Straight Speed**: Top speed stays low after a clean exit. Check for damage and the rev limiter first.
- **Bumps/Kerbs Issues**: The tires lose contact or the car changes direction over bumps or kerbs.
- **Aero Bottoming Out**: The floor or splitter contacts the track under sustained aerodynamic load.
- **Tire Balance**: Tire temperatures or wear vary across the tread or between tires.
- **Tires Overheating**: The tires lose grip as they get too hot. Identify the affected tires first.
- **Tires Too Cold**: The tires stay cold and lack grip after a representative run.
- **Downshift Oversteer**: The rear slides during a downshift. Try a later downshift before you change the setup.

## Car classes

Select **OPTIONS** and choose **GT3** or **Generic** in the **Car class** list.
GT3 hides separate differential ramps and bump stop rates. Friction faces change locking on power and on coast.
The bump rubber gap controls when contact starts. The bump stop rate controls stiffness after contact.

The GT3 names come from the iRacing garage of the BMW M4 GT3. Some labels are different in other GT3 cars, for example
"FARB setting" in the Porsche 911 GT3 R (992).

**Check the control direction for your car.** In the Aston Martin Vantage GT3 EVO, a higher front ARB blade number gives a softer bar.
A higher rear blade number gives a stiffer bar. The [Aston Martin manual](https://s100.iracing.com/wp-content/uploads/2026/01/Aston-Martin-GT3-Evo-V1.pdf#page=12)
describes the controls for each axle. Check the garage tooltips for damping, ABS and traction control.

"Front RH at speed" and "Rear RH at speed" are inputs of the aero calculator. They do not change the car. Change the
ride height on the Chassis page.

### GT3

| Guide item | Name in the garage |
| --- | --- |
| Wing Angle | Wing angle |
| Ride Height | Ride height |
| Spring Rate | Spring rate |
| Anti-Roll Bar / Sway Bar | ARB blades |
| Packers / Bump Stop Gap | Bump rubber gap |
| Damper Compression (Low-Speed) | Low Speed Compression damping |
| Damper Compression (High-Speed) | High Speed Compression damping |
| Damper Rebound (Low-Speed) | Low Speed Rebound damping |
| Damper Rebound (High-Speed) | High Speed Rebound damping |
| Diff Preload | Diff preload |
| Friction Faces | Friction Faces |
| Brake Bias | Brake pressure bias |
| ABS Setting | ABS setting |
| TC | TC setting |
| Tire Pressure (Cold) | Starting pressure |
| Camber | Camber |
| Toe (front) | Total toe-in |
| Toe | Toe-in |

| Guide change that the garage does not have | The app shows |
| --- | --- |
| ↑ Overall Rake (more rake) | Hidden |
| ↓ Overall Rake (less rake) | Hidden |
| ↑ Overall Heave Spring / 3rd Element (stiffer) | Hidden |
| ↓ Front Bump Stop Rate (softer after contact) | Hidden |
| ↓ Rear Bump Stop Rate (softer after contact) | Hidden |
| ↑ Rear Diff Coast Ramp / Diff Coast % (more coast locking) | Hidden |
| ↓ Rear Diff Coast Ramp / Diff Coast % (less coast locking) | Hidden |
| ↑ Rear Diff Power Ramp / Diff Power % (more power locking) | Hidden |
| ↓ Rear Diff Power Ramp / Diff Power % (less power locking) | Hidden |
| ↓ Overall Engine Braking Map (less engine braking) | Hidden |
| ↓ Overall Regen Map (less regeneration) | Hidden |
| ↓ Overall TC Slip Target (less permitted slip) | Hidden |
| ↑ Front Caster (more caster) | Hidden |

## First changes to try

Each table shows all recommendations for one problem at a time. The numbers match the app.
A hidden item can leave a gap in the sequence. See the [GT3 table](#gt3-recommendations) or the [Generic table](#generic-recommendations).

### GT3 recommendations

| Problem | Phase | Speed | Changes by priority |
| --- | --- | --- | --- |
| Understeer | Entry | Low-Speed | 1. **Conditional** ↓ Overall Brake pressure bias (rearward while braking) — You still apply the brakes when the front starts to slide.<br>2. **Primary** ↓ Rear Diff preload (less preload)<br>3. **Primary** ↓ Front ARB blades (softer)<br>4. **Secondary** ↓ Front Low Speed Compression damping (softer during braking)<br>5. **Secondary** ↓ Front Total toe-in (toward toe-out)<br>6. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>8. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>9. **Secondary** ↓ Front Spring rate (softer)<br>10. **Secondary** ↓ Overall ABS setting (only if ABS acts early)<br>11. **Conditional** ↓ Rear Low Speed Rebound damping (softer during braking) — The rear extends slowly and the car resists turning during brake release. |
| Understeer | Entry | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing angle (less angle)<br>3. **Primary** ↓ Front Ride height (lower)<br>4. **Secondary** ↑ Rear Ride height (higher)<br>5. **Conditional** ↓ Overall Brake pressure bias (rearward while braking) — You still apply the brakes when the front starts to slide.<br>6. **Secondary** ↓ Rear Diff preload (less preload)<br>7. **Secondary** ↓ Front ARB blades (softer)<br>8. **Secondary** ↓ Front Low Speed Compression damping (softer during braking)<br>9. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>11. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>12. **Conditional** ↓ Rear Low Speed Rebound damping (softer during braking) — The rear extends slowly and the car resists turning during brake release.<br>13. **Conditional** ↓ Front Spring rate (softer) — The front skips over bumps and still has suspension travel. |
| Understeer | Apex | Low-Speed | 1. **Primary** ↓ Front ARB blades (softer)<br>2. **Primary** ↑ Rear ARB blades (stiffer)<br>3. **Primary** ↓ Front Spring rate (softer)<br>4. **Secondary** ↓ Front Camber (more negative)<br>5. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>6. **Secondary** ↓ Front Starting pressure (if hot pressure is high)<br>7. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes. |
| Understeer | Apex | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing angle (less angle)<br>3. **Primary** ↓ Front Ride height (lower)<br>4. **Secondary** ↑ Rear Ride height (higher)<br>5. **Secondary** ↓ Front ARB blades (softer)<br>6. **Secondary** ↑ Rear ARB blades (stiffer)<br>7. **Secondary** ↓ Front Camber (more negative)<br>8. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>10. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>11. **Conditional** ↓ Front Spring rate (softer) — The front skips over bumps and still has suspension travel. |
| Understeer | Exit | Low-Speed | 1. **Primary** ↓ Front ARB blades (softer)<br>2. **Primary** ↓ Front Low Speed Rebound damping (softer on power)<br>3. **Primary** ↓ Rear Low Speed Compression damping (softer on power)<br>4. **Secondary** ↑ Rear ARB blades (stiffer)<br>5. **Secondary** ↓ Front Spring rate (softer)<br>6. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide. |
| Understeer | Exit | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing angle (less angle)<br>3. **Primary** ↑ Rear Ride height (higher)<br>4. **Secondary** ↓ Front ARB blades (softer)<br>5. **Secondary** ↓ Front Low Speed Rebound damping (softer on power)<br>6. **Secondary** ↓ Rear Low Speed Compression damping (softer on power)<br>7. **Secondary** ↑ Rear ARB blades (stiffer)<br>9. **Conditional** ↑ Front Bump rubber gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>10. **Conditional** ↓ Front Spring rate (softer) — The front skips over bumps and still has suspension travel.<br>11. **Conditional** ↓ Front Ride height (lower) — Aero balance moves rearward on exit. Check splitter clearance before lowering the front. |
| Oversteer | Entry | Low-Speed | 1. **Conditional** ↑ Overall Brake pressure bias (forward under braking) — You still apply the brakes when the rear starts to slide.<br>2. **Primary** ↑ Rear Diff preload (more preload)<br>3. **Conditional** ↑ Rear Friction Faces (more faces) — The rear slides during sustained braking or coasting.<br>4. **Secondary** ↓ Rear ARB blades (softer)<br>5. **Secondary** ↑ Rear Low Speed Rebound damping (stiffer during braking)<br>6. **Secondary** ↑ Rear Toe-in (more toe-in)<br>8. **Secondary** ↑ Overall ABS setting (more ABS if wheels lock)<br>9. **Conditional** ↑ Front Low Speed Compression damping (stiffer during braking) — The front dives rapidly under braking.<br>10. **Conditional** ↑ Rear Bump rubber gap (more gap) — A kerb compresses the outside rear onto the bump rubber during turn-in. |
| Oversteer | Entry | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing angle (more angle)<br>3. **Primary** ↑ Front Ride height (higher)<br>4. **Secondary** ↓ Rear Ride height (lower)<br>5. **Conditional** ↑ Overall Brake pressure bias (forward under braking) — You still apply the brakes when the rear starts to slide.<br>6. **Secondary** ↑ Rear Diff preload (more preload)<br>7. **Secondary** ↑ Rear Low Speed Rebound damping (stiffer during braking)<br>8. **Secondary** ↓ Rear ARB blades (softer)<br>10. **Conditional** ↑ Rear Bump rubber gap (more gap) — A kerb compresses the outside rear onto the bump rubber during turn-in.<br>11. **Conditional** ↑ Rear Friction Faces (more faces) — The rear slides during sustained braking or coasting.<br>12. **Conditional** ↑ Front Low Speed Compression damping (stiffer during braking) — The front dives rapidly under braking.<br>13. **Conditional** ↓ Rear Spring rate (softer) — The rear skips over bumps and still has suspension travel. |
| Oversteer | Apex | Low-Speed | 1. **Primary** ↓ Rear ARB blades (softer)<br>2. **Primary** ↑ Front ARB blades (stiffer)<br>3. **Primary** ↓ Rear Spring rate (softer)<br>4. **Secondary** ↓ Rear Camber (more negative)<br>5. **Conditional** ↑ Rear Bump rubber gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>6. **Secondary** ↓ Rear Starting pressure (if hot pressure is high) |
| Oversteer | Apex | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing angle (more angle)<br>3. **Primary** ↓ Rear Ride height (lower)<br>4. **Secondary** ↑ Front Ride height (higher)<br>5. **Secondary** ↓ Rear ARB blades (softer)<br>6. **Secondary** ↑ Front ARB blades (stiffer)<br>7. **Secondary** ↓ Rear Camber (more negative)<br>9. **Conditional** ↑ Rear Bump rubber gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>10. **Conditional** ↓ Rear Spring rate (softer) — The rear skips over bumps and still has suspension travel. |
| Oversteer | Exit | Low-Speed | 1. **Primary** ↑ Overall TC setting (more TC if wheels spin)<br>2. **Primary** ↓ Rear ARB blades (softer)<br>3. **Conditional** ↓ Rear Friction Faces (fewer faces) — Both rear tires slide under sustained power. Check for inside wheelspin first.<br>4. **Conditional** ↓ Rear Diff preload (less preload) — Both rear tires slide as you first apply power.<br>5. **Secondary** ↑ Rear Toe-in (more toe-in)<br>6. **Secondary** ↓ Rear Spring rate (softer)<br>7. **Secondary** ↑ Rear Camber (less negative)<br>9. **Secondary** ↑ Rear Low Speed Compression damping (stiffer on power)<br>10. **Conditional** ↑ Rear Bump rubber gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide. |
| Oversteer | Exit | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing angle (more angle)<br>3. **Primary** ↓ Rear Ride height (lower)<br>4. **Secondary** ↓ Rear ARB blades (softer)<br>5. **Secondary** ↑ Overall TC setting (more TC if wheels spin)<br>6. **Conditional** ↓ Rear Friction Faces (fewer faces) — Both rear tires slide under sustained power. Check for inside wheelspin first.<br>7. **Conditional** ↓ Rear Diff preload (less preload) — Both rear tires slide as you first apply power.<br>8. **Secondary** ↑ Rear Toe-in (more toe-in)<br>11. **Conditional** ↑ Rear Bump rubber gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>12. **Conditional** ↓ Rear Spring rate (softer) — The rear skips over bumps and still has suspension travel.<br>13. **Conditional** ↑ Front Ride height (higher) — Aero balance moves too far forward on exit. Check the effect in the aero calculator. |
| Snap, understeer to oversteer | All | Low-Speed | 1. **Conditional** ↓ Rear Diff preload (less preload) — The slide starts on power. For a slide on lift-off, check entry oversteer.<br>2. **Primary** ↑ Rear Toe-in (more toe-in)<br>3. **Primary** ↓ Rear ARB blades (softer)<br>4. **Secondary** ↑ Overall TC setting (more TC if wheels spin)<br>5. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car runs wide on coast and both rear tires slide on power. |
| Snap, understeer to oversteer | All | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing angle (more angle)<br>3. **Primary** ↓ Rear ARB blades (softer)<br>4. **Secondary** ↓ Rear Ride height (lower)<br>5. **Secondary** ↑ Overall TC setting (more TC if wheels spin)<br>6. **Conditional** ↓ Rear Diff preload (less preload) — The slide starts on power. For a slide on lift-off, check entry oversteer.<br>7. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car runs wide on coast and both rear tires slide on power. |
| Snap, oversteer to understeer | All | Low-Speed | 1. **Conditional** ↑ Rear Diff preload (more preload) — The initial slide starts when you release the throttle.<br>2. **Primary** ↓ Front ARB blades (softer)<br>3. **Primary** ↓ Front Low Speed Rebound damping (softer on power)<br>3. **Conditional** ↓ Rear ARB blades (softer) — The rear slides under lateral load before the front loses grip. |
| Snap, oversteer to understeer | All | Mid-Hi-Speed | 1. **Primary** ± Overall Ride height (check dynamic heights)<br>2. **Conditional** ↑ Rear Diff preload (more preload) — The initial slide starts when you release the throttle.<br>3. **Primary** ↓ Front ARB blades (softer)<br>3. **Conditional** ↑ Front Low Speed Compression damping (stiffer during braking) — The initial slide coincides with rapid front dive under braking.<br>4. **Secondary** ↓ Front Low Speed Rebound damping (softer on power) |
| Braking Instability | All | All | 1. **Primary** ↑ Overall Brake pressure bias (forward under braking)<br>2. **Primary** ↑ Overall ABS setting (more ABS if wheels lock)<br>3. **Primary** ↑ Rear Toe-in (more toe-in)<br>4. **Secondary** ↑ Rear Low Speed Rebound damping (stiffer during braking)<br>5. **Secondary** ↑ Rear Diff preload (more preload)<br>6. **Secondary** ↑ Rear Friction Faces (more faces)<br>7. **Secondary** ↑ Front Low Speed Compression damping (stiffer during braking)<br>9. **Conditional** ↑ Rear Wing angle (more angle) — The rear loses grip only during fast braking. Check aerodynamic balance first.<br>10. **Conditional** ↑ Front Ride height (higher) — The splitter touches under braking or aero balance moves too far forward. |
| Power Wheelspin | All | All | 1. **Primary** ↑ Overall TC setting (more TC if wheels spin)<br>2. **Conditional** ↑ Rear Friction Faces (more faces) — Only the inside rear spins under sustained power or over a kerb.<br>3. **Primary** ↓ Rear ARB blades (softer)<br>4. **Secondary** ↓ Rear Spring rate (softer)<br>5. **Secondary** ↑ Rear Camber (less negative)<br>6. **Secondary** ↑ Rear Low Speed Compression damping (stiffer on power)<br>9. **Conditional** ↑ Rear Diff preload (more preload) — Only the inside rear spins as you first apply power on a slow exit.<br>10. **Conditional** ↑ Rear Bump rubber gap (more gap) — The rear contacts the bump rubbers as wheelspin starts on a rough exit. |
| Straight-Line Instability | All | All | 1. **Primary** ↑ Front Total toe-in (toward toe-in)<br>2. **Primary** ↑ Rear Toe-in (more toe-in)<br>4. **Conditional** ± Overall Ride height (check dynamic heights) — The car wanders only at high speed. Check for floor contact. |
| Low Straight Speed | All | All | 1. **Primary** ↓ Rear Wing angle (less angle)<br>2. **Primary** ↓ Rear Ride height (lower)<br>3. **Primary** ± Overall Toe-in (trim excess toe) |
| Bumps/Kerbs Issues | All | All | 1. **Primary** ↓ Front High Speed Compression damping (softer over bumps)<br>2. **Primary** ↓ Rear High Speed Compression damping (softer over bumps)<br>3. **Primary** ↓ Front High Speed Rebound damping (softer after bumps)<br>4. **Secondary** ↓ Rear High Speed Rebound damping (softer after bumps)<br>5. **Conditional** ↑ Front Bump rubber gap (more gap) — The front bump rubbers engage before the suspension absorbs the bump.<br>6. **Conditional** ↑ Rear Bump rubber gap (more gap) — The rear bump rubbers engage before the suspension absorbs the bump.<br>7. **Secondary** ↓ Front Spring rate (softer)<br>8. **Secondary** ↓ Rear Spring rate (softer)<br>9. **Conditional** ↑ Front Ride height (higher) — The front of the floor contacts the track on bumps.<br>10. **Conditional** ↑ Rear Ride height (higher) — The rear of the floor contacts the track on bumps.<br>13. **Conditional** ↓ Front ARB blades (softer) — One front wheel skips over a kerb without floor contact.<br>14. **Conditional** ↓ Rear ARB blades (softer) — One rear wheel skips over a kerb without floor contact. |
| Aero Bottoming Out | All | All | 1. **Primary** ↑ Front Ride height (higher)<br>2. **Primary** ↑ Rear Ride height (higher)<br>3. **Primary** ↓ Front Bump rubber gap (less gap)<br>4. **Secondary** ↓ Rear Bump rubber gap (less gap)<br>5. **Secondary** ↑ Front Spring rate (stiffer)<br>6. **Secondary** ↑ Rear Spring rate (stiffer) |
| Tire Balance | All | All | 1. **Primary** ± Overall Starting pressure (check hot pressures)<br>2. **Primary** ± Overall Camber (check shoulder wear)<br>3. **Primary** ± Overall Toe-in (trim excess toe) |
| Tires Overheating | All | All | 1. **Primary** ± Overall Starting pressure (check heat and pressure)<br>2. **Primary** ± Overall Toe-in (trim excess toe)<br>3. **Primary** ± Overall Camber (check shoulder wear)<br>4. **Conditional** ↓ Front ARB blades (softer) — The front tires slide and overheat under sustained lateral load. Check the balance after each step.<br>5. **Conditional** ↓ Rear ARB blades (softer) — The rear tires slide and overheat under sustained lateral load. Check the balance after each step. |
| Tires Too Cold | All | All | 1. **Primary** ↓ Overall Starting pressure (if set too high)<br>2. **Conditional** ↓ Front Total toe-in (toward toe-out) — Only the front tires stay cold after warm-up. Check straight-line stability and drag. |
| Downshift Oversteer | All | All | 1. **Conditional** ↑ Overall Brake pressure bias (forward if rear locks) — The rear wheels still lock under braking after you delay the downshift.<br>2. **Primary** ↑ Overall ABS setting (more ABS if wheels lock)<br>3. **Primary** ↑ Rear Diff preload (more preload)<br>4. **Secondary** ↑ Rear Low Speed Rebound damping (stiffer during braking)<br>8. **Conditional** ↑ Rear Friction Faces (more faces) — The rear continues to slide under sustained braking even after you delay the shift. |

### Generic recommendations

| Problem | Phase | Speed | Changes by priority |
| --- | --- | --- | --- |
| Understeer | Entry | Low-Speed | 1. **Conditional** ↓ Overall Brake Bias (rearward while braking) — You still apply the brakes when the front starts to slide.<br>2. **Primary** ↓ Rear Diff Preload (less preload)<br>3. **Primary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>4. **Secondary** ↓ Front Damper Compression (Low-Speed) (softer during braking)<br>5. **Secondary** ↓ Front Toe (toward toe-out)<br>6. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>7. **Secondary** ↓ Rear Diff Coast Ramp / Diff Coast % (less coast locking)<br>8. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>9. **Secondary** ↓ Front Spring Rate (softer)<br>10. **Secondary** ↓ Overall ABS Setting (only if ABS acts early)<br>11. **Conditional** ↓ Rear Damper Rebound (Low-Speed) (softer during braking) — The rear extends slowly and the car resists turning during brake release. |
| Understeer | Entry | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing Angle (less angle)<br>3. **Primary** ↓ Front Ride Height (lower)<br>4. **Secondary** ↑ Rear Ride Height (higher)<br>5. **Conditional** ↓ Overall Brake Bias (rearward while braking) — You still apply the brakes when the front starts to slide.<br>6. **Secondary** ↓ Rear Diff Preload (less preload)<br>7. **Secondary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>8. **Secondary** ↓ Front Damper Compression (Low-Speed) (softer during braking)<br>9. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>10. **Secondary** ↑ Overall Rake (more rake)<br>11. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>12. **Conditional** ↓ Rear Damper Rebound (Low-Speed) (softer during braking) — The rear extends slowly and the car resists turning during brake release.<br>13. **Conditional** ↓ Front Spring Rate (softer) — The front skips over bumps and still has suspension travel. |
| Understeer | Apex | Low-Speed | 1. **Primary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>2. **Primary** ↑ Rear Anti-Roll Bar / Sway Bar (stiffer)<br>3. **Primary** ↓ Front Spring Rate (softer)<br>4. **Secondary** ↓ Front Camber (more negative)<br>5. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>6. **Secondary** ↓ Front Tire Pressure (Cold) (if hot pressure is high)<br>7. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes. |
| Understeer | Apex | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing Angle (less angle)<br>3. **Primary** ↓ Front Ride Height (lower)<br>4. **Secondary** ↑ Rear Ride Height (higher)<br>5. **Secondary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>6. **Secondary** ↑ Rear Anti-Roll Bar / Sway Bar (stiffer)<br>7. **Secondary** ↓ Front Camber (more negative)<br>8. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>9. **Secondary** ↑ Overall Rake (more rake)<br>10. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car still runs wide on coast after you release the brakes.<br>11. **Conditional** ↓ Front Spring Rate (softer) — The front skips over bumps and still has suspension travel. |
| Understeer | Exit | Low-Speed | 1. **Primary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>2. **Primary** ↓ Front Damper Rebound (Low-Speed) (softer on power)<br>3. **Primary** ↓ Rear Damper Compression (Low-Speed) (softer on power)<br>4. **Secondary** ↑ Rear Anti-Roll Bar / Sway Bar (stiffer)<br>5. **Secondary** ↓ Front Spring Rate (softer)<br>6. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide. |
| Understeer | Exit | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↓ Rear Wing Angle (less angle)<br>3. **Primary** ↑ Rear Ride Height (higher)<br>4. **Secondary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>5. **Secondary** ↓ Front Damper Rebound (Low-Speed) (softer on power)<br>6. **Secondary** ↓ Rear Damper Compression (Low-Speed) (softer on power)<br>7. **Secondary** ↑ Rear Anti-Roll Bar / Sway Bar (stiffer)<br>8. **Secondary** ↑ Overall Rake (more rake)<br>9. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The outside front reaches the bump rubber as the car starts to run wide.<br>10. **Conditional** ↓ Front Spring Rate (softer) — The front skips over bumps and still has suspension travel.<br>11. **Conditional** ↓ Front Ride Height (lower) — Aero balance moves rearward on exit. Check splitter clearance before lowering the front. |
| Oversteer | Entry | Low-Speed | 1. **Conditional** ↑ Overall Brake Bias (forward under braking) — You still apply the brakes when the rear starts to slide.<br>2. **Primary** ↑ Rear Diff Preload (more preload)<br>3. **Conditional** ↑ Rear Friction Faces (more faces) — The rear slides during sustained braking or coasting.<br>4. **Secondary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>5. **Secondary** ↑ Rear Damper Rebound (Low-Speed) (stiffer during braking)<br>6. **Secondary** ↑ Rear Toe (more toe-in)<br>7. **Secondary** ↑ Rear Diff Coast Ramp / Diff Coast % (more coast locking)<br>8. **Secondary** ↑ Overall ABS Setting (more ABS if wheels lock)<br>9. **Conditional** ↑ Front Damper Compression (Low-Speed) (stiffer during braking) — The front dives rapidly under braking.<br>10. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — A kerb compresses the outside rear onto the bump rubber during turn-in. |
| Oversteer | Entry | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing Angle (more angle)<br>3. **Primary** ↑ Front Ride Height (higher)<br>4. **Secondary** ↓ Rear Ride Height (lower)<br>5. **Conditional** ↑ Overall Brake Bias (forward under braking) — You still apply the brakes when the rear starts to slide.<br>6. **Secondary** ↑ Rear Diff Preload (more preload)<br>7. **Secondary** ↑ Rear Damper Rebound (Low-Speed) (stiffer during braking)<br>8. **Secondary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>9. **Secondary** ↓ Overall Rake (less rake)<br>10. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — A kerb compresses the outside rear onto the bump rubber during turn-in.<br>11. **Conditional** ↑ Rear Friction Faces (more faces) — The rear slides during sustained braking or coasting.<br>12. **Conditional** ↑ Front Damper Compression (Low-Speed) (stiffer during braking) — The front dives rapidly under braking.<br>13. **Conditional** ↓ Rear Spring Rate (softer) — The rear skips over bumps and still has suspension travel. |
| Oversteer | Apex | Low-Speed | 1. **Primary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>2. **Primary** ↑ Front Anti-Roll Bar / Sway Bar (stiffer)<br>3. **Primary** ↓ Rear Spring Rate (softer)<br>4. **Secondary** ↓ Rear Camber (more negative)<br>5. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>6. **Secondary** ↓ Rear Tire Pressure (Cold) (if hot pressure is high) |
| Oversteer | Apex | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing Angle (more angle)<br>3. **Primary** ↓ Rear Ride Height (lower)<br>4. **Secondary** ↑ Front Ride Height (higher)<br>5. **Secondary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>6. **Secondary** ↑ Front Anti-Roll Bar / Sway Bar (stiffer)<br>7. **Secondary** ↓ Rear Camber (more negative)<br>8. **Secondary** ↓ Overall Rake (less rake)<br>9. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>10. **Conditional** ↓ Rear Spring Rate (softer) — The rear skips over bumps and still has suspension travel. |
| Oversteer | Exit | Low-Speed | 1. **Primary** ↑ Overall TC (more TC if wheels spin)<br>2. **Primary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>3. **Conditional** ↓ Rear Friction Faces (fewer faces) — Both rear tires slide under sustained power. Check for inside wheelspin first.<br>4. **Conditional** ↓ Rear Diff Preload (less preload) — Both rear tires slide as you first apply power.<br>5. **Secondary** ↑ Rear Toe (more toe-in)<br>6. **Secondary** ↓ Rear Spring Rate (softer)<br>7. **Secondary** ↑ Rear Camber (less negative)<br>8. **Secondary** ↓ Rear Diff Power Ramp / Diff Power % (less power locking)<br>9. **Secondary** ↑ Rear Damper Compression (Low-Speed) (stiffer on power)<br>10. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide. |
| Oversteer | Exit | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing Angle (more angle)<br>3. **Primary** ↓ Rear Ride Height (lower)<br>4. **Secondary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>5. **Secondary** ↑ Overall TC (more TC if wheels spin)<br>6. **Conditional** ↓ Rear Friction Faces (fewer faces) — Both rear tires slide under sustained power. Check for inside wheelspin first.<br>7. **Conditional** ↓ Rear Diff Preload (less preload) — Both rear tires slide as you first apply power.<br>8. **Secondary** ↑ Rear Toe (more toe-in)<br>9. **Secondary** ↓ Overall Rake (less rake)<br>10. **Secondary** ↓ Rear Diff Power Ramp / Diff Power % (less power locking)<br>11. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The outside rear reaches the bump rubber as the rear starts to slide.<br>12. **Conditional** ↓ Rear Spring Rate (softer) — The rear skips over bumps and still has suspension travel.<br>13. **Conditional** ↑ Front Ride Height (higher) — Aero balance moves too far forward on exit. Check the effect in the aero calculator. |
| Snap, understeer to oversteer | All | Low-Speed | 1. **Conditional** ↓ Rear Diff Preload (less preload) — The slide starts on power. For a slide on lift-off, check entry oversteer.<br>2. **Primary** ↑ Rear Toe (more toe-in)<br>3. **Primary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>4. **Secondary** ↑ Overall TC (more TC if wheels spin)<br>5. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car runs wide on coast and both rear tires slide on power. |
| Snap, understeer to oversteer | All | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Primary** ↑ Rear Wing Angle (more angle)<br>3. **Primary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>4. **Secondary** ↓ Rear Ride Height (lower)<br>5. **Secondary** ↑ Overall TC (more TC if wheels spin)<br>6. **Conditional** ↓ Rear Diff Preload (less preload) — The slide starts on power. For a slide on lift-off, check entry oversteer.<br>7. **Conditional** ↓ Rear Friction Faces (fewer faces) — The car runs wide on coast and both rear tires slide on power. |
| Snap, oversteer to understeer | All | Low-Speed | 1. **Conditional** ↑ Rear Diff Preload (more preload) — The initial slide starts when you release the throttle.<br>2. **Primary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>3. **Primary** ↓ Front Damper Rebound (Low-Speed) (softer on power)<br>3. **Conditional** ↓ Rear Anti-Roll Bar / Sway Bar (softer) — The rear slides under lateral load before the front loses grip. |
| Snap, oversteer to understeer | All | Mid-Hi-Speed | 1. **Primary** ± Overall Ride Height (check dynamic heights)<br>2. **Conditional** ↑ Rear Diff Preload (more preload) — The initial slide starts when you release the throttle.<br>3. **Primary** ↓ Front Anti-Roll Bar / Sway Bar (softer)<br>3. **Conditional** ↑ Front Damper Compression (Low-Speed) (stiffer during braking) — The initial slide coincides with rapid front dive under braking.<br>4. **Secondary** ↓ Front Damper Rebound (Low-Speed) (softer on power) |
| Braking Instability | All | All | 1. **Primary** ↑ Overall Brake Bias (forward under braking)<br>2. **Primary** ↑ Overall ABS Setting (more ABS if wheels lock)<br>3. **Primary** ↑ Rear Toe (more toe-in)<br>4. **Secondary** ↑ Rear Damper Rebound (Low-Speed) (stiffer during braking)<br>5. **Secondary** ↑ Rear Diff Preload (more preload)<br>6. **Secondary** ↑ Rear Friction Faces (more faces)<br>7. **Secondary** ↑ Front Damper Compression (Low-Speed) (stiffer during braking)<br>8. **Secondary** ↑ Rear Diff Coast Ramp / Diff Coast % (more coast locking)<br>9. **Conditional** ↑ Rear Wing Angle (more angle) — The rear loses grip only during fast braking. Check aerodynamic balance first.<br>10. **Conditional** ↑ Front Ride Height (higher) — The splitter touches under braking or aero balance moves too far forward. |
| Power Wheelspin | All | All | 1. **Primary** ↑ Overall TC (more TC if wheels spin)<br>2. **Conditional** ↑ Rear Friction Faces (more faces) — Only the inside rear spins under sustained power or over a kerb.<br>3. **Primary** ↓ Rear Anti-Roll Bar / Sway Bar (softer)<br>4. **Secondary** ↓ Rear Spring Rate (softer)<br>5. **Secondary** ↑ Rear Camber (less negative)<br>6. **Secondary** ↑ Rear Damper Compression (Low-Speed) (stiffer on power)<br>7. **Secondary** ↓ Overall TC Slip Target (less permitted slip)<br>8. **Conditional** ↑ Rear Diff Power Ramp / Diff Power % (more power locking) — Only the inside rear spins under sustained power.<br>9. **Conditional** ↑ Rear Diff Preload (more preload) — Only the inside rear spins as you first apply power on a slow exit.<br>10. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The rear contacts the bump rubbers as wheelspin starts on a rough exit. |
| Straight-Line Instability | All | All | 1. **Primary** ↑ Front Toe (toward toe-in)<br>2. **Primary** ↑ Rear Toe (more toe-in)<br>3. **Primary** ↑ Front Caster (more caster)<br>4. **Conditional** ± Overall Ride Height (check dynamic heights) — The car wanders only at high speed. Check for floor contact. |
| Low Straight Speed | All | All | 1. **Primary** ↓ Rear Wing Angle (less angle)<br>2. **Primary** ↓ Rear Ride Height (lower)<br>3. **Primary** ± Overall Toe (trim excess toe) |
| Bumps/Kerbs Issues | All | All | 1. **Primary** ↓ Front Damper Compression (High-Speed) (softer over bumps)<br>2. **Primary** ↓ Rear Damper Compression (High-Speed) (softer over bumps)<br>3. **Primary** ↓ Front Damper Rebound (High-Speed) (softer after bumps)<br>4. **Secondary** ↓ Rear Damper Rebound (High-Speed) (softer after bumps)<br>5. **Conditional** ↑ Front Packers / Bump Stop Gap (more gap) — The front bump rubbers engage before the suspension absorbs the bump.<br>6. **Conditional** ↑ Rear Packers / Bump Stop Gap (more gap) — The rear bump rubbers engage before the suspension absorbs the bump.<br>7. **Secondary** ↓ Front Spring Rate (softer)<br>8. **Secondary** ↓ Rear Spring Rate (softer)<br>9. **Conditional** ↑ Front Ride Height (higher) — The front of the floor contacts the track on bumps.<br>10. **Conditional** ↑ Rear Ride Height (higher) — The rear of the floor contacts the track on bumps.<br>11. **Secondary** ↓ Front Bump Stop Rate (softer after contact)<br>12. **Secondary** ↓ Rear Bump Stop Rate (softer after contact)<br>13. **Conditional** ↓ Front Anti-Roll Bar / Sway Bar (softer) — One front wheel skips over a kerb without floor contact.<br>14. **Conditional** ↓ Rear Anti-Roll Bar / Sway Bar (softer) — One rear wheel skips over a kerb without floor contact. |
| Aero Bottoming Out | All | All | 1. **Primary** ↑ Front Ride Height (higher)<br>2. **Primary** ↑ Rear Ride Height (higher)<br>3. **Primary** ↓ Front Packers / Bump Stop Gap (less gap)<br>4. **Secondary** ↓ Rear Packers / Bump Stop Gap (less gap)<br>5. **Secondary** ↑ Front Spring Rate (stiffer)<br>6. **Secondary** ↑ Rear Spring Rate (stiffer)<br>7. **Secondary** ↑ Overall Heave Spring / 3rd Element (stiffer) |
| Tire Balance | All | All | 1. **Primary** ± Overall Tire Pressure (Cold) (check hot pressures)<br>2. **Primary** ± Overall Camber (check shoulder wear)<br>3. **Primary** ± Overall Toe (trim excess toe) |
| Tires Overheating | All | All | 1. **Primary** ± Overall Tire Pressure (Cold) (check heat and pressure)<br>2. **Primary** ± Overall Toe (trim excess toe)<br>3. **Primary** ± Overall Camber (check shoulder wear)<br>4. **Conditional** ↓ Front Anti-Roll Bar / Sway Bar (softer) — The front tires slide and overheat under sustained lateral load. Check the balance after each step.<br>5. **Conditional** ↓ Rear Anti-Roll Bar / Sway Bar (softer) — The rear tires slide and overheat under sustained lateral load. Check the balance after each step. |
| Tires Too Cold | All | All | 1. **Primary** ↓ Overall Tire Pressure (Cold) (if set too high)<br>2. **Conditional** ↓ Front Toe (toward toe-out) — Only the front tires stay cold after warm-up. Check straight-line stability and drag. |
| Downshift Oversteer | All | All | 1. **Conditional** ↑ Overall Brake Bias (forward if rear locks) — The rear wheels still lock under braking after you delay the downshift.<br>2. **Primary** ↑ Overall ABS Setting (more ABS if wheels lock)<br>3. **Primary** ↑ Rear Diff Preload (more preload)<br>4. **Secondary** ↑ Rear Damper Rebound (Low-Speed) (stiffer during braking)<br>5. **Secondary** ↓ Overall Engine Braking Map (less engine braking)<br>6. **Secondary** ↓ Overall Regen Map (less regeneration)<br>7. **Secondary** ↑ Rear Diff Coast Ramp / Diff Coast % (more coast locking)<br>8. **Conditional** ↑ Rear Friction Faces (more faces) — The rear continues to slide under sustained braking even after you delay the shift. |

### Combined tests

#### Slow apex oversteer with fast apex understeer

Select only these conditions.

- Oversteer / Apex / Low-Speed
- Understeer / Apex / Mid-Hi-Speed

1. Record the static and dynamic rear ride heights at the same fuel load.
2. Increase rear spring stiffness one step.
3. Lower the static rear ride height. Check that the rear stays at least as high in fast corners as before.

Test both changes together. Skip the individual spring and ride height tests. Restore the baseline if clearance or traction decreases.

## What each change does

These tables use Generic names. For GT3, check the [garage names and hidden items](#car-classes).

### Aerodynamics and ride height

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↑ Rear Wing Angle (more angle) | More rear wing angle usually increases rear downforce and can improve stability in fast corners. Check the aero calculator first. More drag can reduce top speed. | Oversteer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Snap, understeer to oversteer: Mid-Hi-Speed<br>Braking Instability |
| ↓ Rear Wing Angle (less angle) | Less rear wing angle usually reduces drag and rear downforce. It can reduce understeer in fast corners. Check the aero calculator first. Check fast corner stability. To reduce drag alone, preserve the original aerodynamic balance. | Understeer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Low Straight Speed |
| ↑ Front Ride Height (higher) | A higher front ride height increases splitter clearance and reduces rake. This can move aerodynamic balance rearward. Check dynamic ride heights and aerodynamic balance. Check that the setup passes inspection. | Oversteer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Braking Instability<br>Bumps/Kerbs Issues<br>Aero Bottoming Out |
| ↓ Front Ride Height (lower) | Lowering the front increases rake and can move aerodynamic balance forward. Check the aero calculator at representative ride heights. Check ground clearance under load. | Understeer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed) |
| ↑ Rear Ride Height (higher) | A higher rear ride height increases rear clearance and rake. This can move aerodynamic balance forward. Check dynamic ride heights and aerodynamic balance. Check that the setup passes inspection. | Understeer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Bumps/Kerbs Issues<br>Aero Bottoming Out |
| ↓ Rear Ride Height (lower) | Lowering the rear reduces rake and can move aerodynamic balance rearward. It can also reduce drag. Check the aero calculator at representative ride heights. Check ground clearance under load. | Oversteer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Snap, understeer to oversteer: Mid-Hi-Speed<br>Low Straight Speed |
| ± Overall Ride Height (check dynamic heights) | Enter the measured ride heights in the aero calculator if available. Compare the front share of downforce through the corner. Calculator inputs only estimate balance. Use the chassis settings to change ride height. | Understeer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Oversteer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed)<br>Snap, understeer to oversteer: Mid-Hi-Speed<br>Snap, oversteer to understeer: Mid-Hi-Speed<br>Straight-Line Instability |
| ↑ Overall Rake (more rake) | More rear ride height relative to the front can move aerodynamic balance forward. Check dynamic ride heights before you lower the front or raise the rear. | Understeer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed) |
| ↓ Overall Rake (less rake) | Less rear ride height relative to the front can move aerodynamic balance rearward. Check dynamic ride heights before you raise the front or lower the rear. | Oversteer: entry (Mid-Hi-Speed), apex (Mid-Hi-Speed), exit (Mid-Hi-Speed) |
| ↑ Overall Heave Spring / 3rd Element (stiffer) | A stiffer heave spring can limit suspension compression under aerodynamic load. Check grip over bumps. | Aero Bottoming Out |

### Springs, anti-roll bars and bump stops

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↑ Front Spring Rate (stiffer) | Stiffer front springs reduce suspension travel under load. This can limit changes in ride height at speed. Check the static ride heights again. Stiffer springs can reduce front grip on bumps. | Aero Bottoming Out |
| ↓ Front Spring Rate (softer) | Softer front springs can improve grip on rough surfaces. They also allow more suspension travel under load. Restore the previous static ride heights to isolate the spring effect. Check for bump rubber and floor contact. | Understeer: entry, apex, exit<br>Bumps/Kerbs Issues |
| ↑ Rear Spring Rate (stiffer) | Stiffer rear springs reduce suspension travel under load. This can limit changes in ride height at speed. Check the static ride heights again. Stiffer springs can reduce rear grip on bumps. | Aero Bottoming Out |
| ↓ Rear Spring Rate (softer) | Softer rear springs can improve grip on rough surfaces. They also allow more suspension travel under load. Restore the previous static ride heights to isolate the spring effect. Check for bump rubber and floor contact. | Oversteer: entry (Mid-Hi-Speed), apex, exit<br>Power Wheelspin<br>Bumps/Kerbs Issues |
| ↑ Front Anti-Roll Bar / Sway Bar (stiffer) | A stiffer front bar can reduce oversteer by increasing the front share of lateral load transfer. Check for understeer and loss of grip over kerbs. | Oversteer: apex |
| ↓ Front Anti-Roll Bar / Sway Bar (softer) | A softer front bar reduces the front share of lateral load transfer. This can improve front grip in a turn. Check body roll and steering response. A higher blade number can give a softer bar. | Understeer: entry, apex, exit<br>Snap, oversteer to understeer<br>Bumps/Kerbs Issues<br>Tires Overheating |
| ↑ Rear Anti-Roll Bar / Sway Bar (stiffer) | A stiffer rear bar can improve rotation by reducing rear grip in a turn. Use this change only if the rear tires have enough grip. Check for inside wheelspin on exit. | Understeer: apex, exit |
| ↓ Rear Anti-Roll Bar / Sway Bar (softer) | A softer rear bar reduces the rear share of lateral load transfer. This can improve rear grip. Check for understeer on exit. Change the stiffness one step at a time. | Oversteer: entry, apex, exit<br>Snap, understeer to oversteer<br>Snap, oversteer to understeer: Low-Speed<br>Power Wheelspin<br>Bumps/Kerbs Issues<br>Tires Overheating |
| ↓ Front Bump Stop Rate (softer after contact) | Softer front bump stops resist compression less after contact. The gap determines when contact starts. Check for floor contact. Use this adjustment only if the car has an adjustable bump stop rate. | Bumps/Kerbs Issues |
| ↓ Rear Bump Stop Rate (softer after contact) | Softer rear bump stops resist compression less after contact. The gap determines when contact starts. Check for floor contact. Use this adjustment only if the car has an adjustable bump stop rate. | Bumps/Kerbs Issues |
| ↑ Front Packers / Bump Stop Gap (more gap) | A larger gap delays contact with the front bump rubbers. This can improve grip if contact occurs too early. Check the preceding apex too. Restore the previous gap if the splitter touches or fast corners become unstable. | Understeer: entry, apex, exit<br>Bumps/Kerbs Issues |
| ↓ Front Packers / Bump Stop Gap (less gap) | A smaller gap makes the front bump rubbers engage earlier. This can limit travel under high load. Check for loss of grip over kerbs. The gap controls when contact starts. | Aero Bottoming Out |
| ↑ Rear Packers / Bump Stop Gap (more gap) | A larger gap delays contact with the rear bump rubbers. This can improve grip if contact occurs too early. Check rear travel. Restore the previous gap if the floor touches or the car squats too far on exit. | Oversteer: entry, apex, exit<br>Power Wheelspin<br>Bumps/Kerbs Issues |
| ↓ Rear Packers / Bump Stop Gap (less gap) | A smaller gap makes the rear bump rubbers engage earlier. This can limit travel under high load. Check for loss of grip over kerbs. The gap controls when contact starts. | Aero Bottoming Out |

### Dampers

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↑ Front Damper Compression (Low-Speed) (stiffer during braking) | More front compression damping slows front dive during initial braking. It can increase entry understeer. Check braking grip. Restore the previous setting if the car resists turning. | Oversteer: entry<br>Snap, oversteer to understeer: Mid-Hi-Speed<br>Braking Instability |
| ↓ Front Damper Compression (Low-Speed) (softer during braking) | Less front compression damping can improve front grip as the suspension compresses on entry. Check for excessive dive and splitter contact. | Understeer: entry |
| ↑ Rear Damper Compression (Low-Speed) (stiffer on power) | More rear compression damping slows rear squat as you apply power. It can improve initial traction on smooth surfaces. Check for understeer on exit and loss of traction over bumps. | Oversteer: exit (Low-Speed)<br>Power Wheelspin |
| ↓ Rear Damper Compression (Low-Speed) (softer on power) | Less rear compression damping lets the rear suspension compress more easily under power. This can reduce exit understeer and help on rough exits. Check for power oversteer, excessive squat and bump rubber contact. | Understeer: exit |
| ↓ Front Damper Compression (High-Speed) (softer over bumps) | Less compression damping lets the front suspension compress more easily during a kerb strike. Check for bottoming. High speed refers to the damper shaft speed. | Bumps/Kerbs Issues |
| ↓ Rear Damper Compression (High-Speed) (softer over bumps) | Less compression damping lets the rear suspension compress more easily during a kerb strike. Check for bottoming. High speed refers to the damper shaft speed. | Bumps/Kerbs Issues |
| ↓ Front Damper Rebound (Low-Speed) (softer on power) | Less front rebound damping lets the front suspension extend faster under power. This can reduce exit understeer. Check for excessive front lift and a change in aerodynamic balance. | Understeer: exit<br>Snap, oversteer to understeer |
| ↑ Rear Damper Rebound (Low-Speed) (stiffer during braking) | More rear rebound damping slows rear suspension extension under braking. This can improve entry stability. Excessive damping can prevent the tires from following the track over crests. | Oversteer: entry<br>Braking Instability<br>Downshift Oversteer |
| ↓ Rear Damper Rebound (Low-Speed) (softer during braking) | Less rear rebound damping lets the rear suspension extend faster. This can improve rotation as you release the brakes. Restore the previous setting if the rear becomes unstable under braking. | Understeer: entry |
| ↓ Front Damper Rebound (High-Speed) (softer after bumps) | Less rebound damping lets the front suspension extend faster between bumps. Try this if the suspension cannot recover between bumps. Check for repeated bouncing. | Bumps/Kerbs Issues |
| ↓ Rear Damper Rebound (High-Speed) (softer after bumps) | Less rebound damping lets the rear suspension extend faster between bumps. Try this if the suspension cannot recover between bumps. Check for repeated bouncing. | Bumps/Kerbs Issues |

### Differential

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↑ Rear Diff Preload (more preload) | More preload can stabilize the rear on lift-off. It can also reduce inside wheelspin as you first apply power. Check for understeer on coast and sudden oversteer on power. | Oversteer: entry<br>Snap, oversteer to understeer<br>Braking Instability<br>Power Wheelspin<br>Downshift Oversteer |
| ↓ Rear Diff Preload (less preload) | Less preload can improve rotation off throttle or reduce power oversteer. Check for instability on lift-off and inside wheelspin on exit. | Understeer: entry<br>Oversteer: exit<br>Snap, understeer to oversteer |
| ↑ Rear Friction Faces (more faces) | More friction faces increase locking on power and on coast. This can reduce inside wheelspin over kerbs and improve stability under braking. Check for understeer on coast and oversteer on power. | Oversteer: entry<br>Braking Instability<br>Power Wheelspin<br>Downshift Oversteer |
| ↓ Rear Friction Faces (fewer faces) | Fewer friction faces reduce locking on power and on coast. This can reduce coast understeer or power oversteer. Check for inside wheelspin on power and instability on lift-off. | Understeer: entry, apex<br>Oversteer: exit<br>Snap, understeer to oversteer |
| ↑ Rear Diff Coast Ramp / Diff Coast % (more coast locking) | More coast locking can improve entry stability but can increase understeer. Use a separate locking control if available. A smaller ramp angle can increase locking. | Oversteer: entry (Low-Speed)<br>Braking Instability<br>Downshift Oversteer |
| ↓ Rear Diff Coast Ramp / Diff Coast % (less coast locking) | Less coast locking can improve rotation but can reduce entry stability. Use a separate locking control if available. A smaller ramp angle can increase locking. | Understeer: entry (Low-Speed) |
| ↑ Rear Diff Power Ramp / Diff Power % (more power locking) | More power locking can reduce inside wheelspin but can increase power oversteer. Use a separate locking control if available. A smaller ramp angle can increase locking. | Power Wheelspin |
| ↓ Rear Diff Power Ramp / Diff Power % (less power locking) | Less power locking can reduce power oversteer but can increase inside wheelspin. Use a separate locking control if available. A smaller ramp angle can increase locking. | Oversteer: exit |

### Brakes and electronics

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↑ Overall Brake Bias (forward if rear locks) | Try a later downshift first. If the rear still locks under braking, move brake bias forward one step. Brake bias only affects the wheel brakes. Check for front lockup. | Downshift Oversteer |
| ↑ Overall Brake Bias (forward under braking) | More front brake bias reduces rear brake demand. This can prevent rear lockup during braking. Check for front lockup and entry understeer. Bias has no effect after you release the brakes. | Oversteer: entry<br>Braking Instability |
| ↓ Overall Brake Bias (rearward while braking) | Use this change only if you still brake as you turn. Less front brake bias can improve rotation. Use one small step. Restore the previous bias if the rear wheels lock or the rear slides. | Understeer: entry |
| ↑ Overall ABS Setting (more ABS if wheels lock) | If the wheels lock, try more ABS intervention. Excessive intervention can increase braking distance. Check the series rules and the ABS map for your car. Check which direction increases intervention. | Oversteer: entry (Low-Speed)<br>Braking Instability<br>Downshift Oversteer |
| ↓ Overall ABS Setting (only if ABS acts early) | Less ABS intervention can help if the system limits braking too early. Check brake input first. Restore the previous setting if the wheels lock. | Understeer: entry (Low-Speed) |
| ↓ Overall Engine Braking Map (less engine braking) | Less engine braking reduces the braking force at the driven wheels during a downshift. Check your braking distance. | Downshift Oversteer |
| ↓ Overall Regen Map (less regeneration) | Less regeneration reduces braking torque at the driven wheels on a hybrid car. Check braking distance and energy recovery. | Downshift Oversteer |
| ↑ Overall TC (more TC if wheels spin) | More traction control intervention limits rear wheelspin. Excessive intervention can reduce acceleration. Check the series rules and the map for the fitted tires. A higher number can give less intervention. | Oversteer: exit<br>Snap, understeer to oversteer<br>Power Wheelspin |
| ↓ Overall TC Slip Target (less permitted slip) | A lower slip target can make traction control intervene earlier. Use this only if the car has a separate slip target. Check exit speed. | Power Wheelspin |

### Tires and alignment

| Change | Effect | Recommended for |
| --- | --- | --- |
| ↓ Front Tire Pressure (Cold) (if hot pressure is high) | Lower starting pressure can reduce front hot pressure. It can also increase tire flex and heat generation. Use the smallest available step within the permitted range. Compare hot pressures after similar runs. | Understeer: apex (Low-Speed) |
| ↓ Rear Tire Pressure (Cold) (if hot pressure is high) | Lower starting pressure can reduce rear hot pressure. It can also increase tire flex and heat generation. Use the smallest available step within the permitted range. Compare hot pressures after similar runs. | Oversteer: apex (Low-Speed) |
| ± Overall Tire Pressure (Cold) (check heat and pressure) | Identify the hot tires. Check for sliding, brake lockup or wheelspin before you change starting pressure. Low pressure can increase heat from tire flex. High hot pressure alone does not prove overheating. | Tires Overheating |
| ± Overall Tire Pressure (Cold) (check hot pressures) | Compare starting and hot pressures for each tire after similar runs. A larger increase can indicate more tire load. Adjust only the affected tire within the permitted range. Different tires can require different pressures. | Tire Balance |
| ↓ Overall Tire Pressure (Cold) (if set too high) | Check tire temperatures after warm-up. If starting pressure is too high, less pressure can increase heat from flex. Check the minimum permitted pressure. If you already use it, check the track conditions and tire compound. | Tires Too Cold |
| ↓ Front Camber (more negative) | More negative front camber can improve lateral grip on the loaded outside tire. Check outer shoulder wear first. Excessive negative camber can reduce braking grip. | Understeer: apex |
| ↑ Rear Camber (less negative) | Less negative rear camber can improve traction under power if the inner shoulder carries too much load. For example, change -3.0 to -2.8 degrees. Check lateral grip again. | Oversteer: exit (Low-Speed)<br>Power Wheelspin |
| ↓ Rear Camber (more negative) | More negative rear camber can improve lateral grip if the outside shoulder carries too much load. Check wear and temperatures across the tread. Excessive negative camber can reduce traction on exit. | Oversteer: apex |
| ± Overall Camber (check shoulder wear) | Compare inner and outer shoulder wear and temperatures. Excessive inner wear can indicate too much negative camber. Check for outer shoulder overload before you add negative camber. A temperature difference can be normal. | Tire Balance<br>Tires Overheating |
| ↑ Front Toe (toward toe-in) | Less front toe-out or more toe-in can improve stability on straights. Check steering response. Excessive toe-in increases scrub. | Straight-Line Instability |
| ↓ Front Toe (toward toe-out) | More front toe-out can improve initial steering response. It can also reduce stability on straights. More slip at the inside tire adds front tire heat. A more negative total toe value means more toe-out. Excessive toe-out increases scrub. | Understeer: entry (Low-Speed)<br>Tires Too Cold |
| ↑ Rear Toe (more toe-in) | More rear toe-in can improve stability during braking and acceleration. Adjust both rear wheels equally. Excessive toe-in increases drag and tire temperatures. | Oversteer: entry (Low-Speed), exit<br>Snap, understeer to oversteer: Low-Speed<br>Braking Instability<br>Straight-Line Instability |
| ± Overall Toe (trim excess toe) | Less toe magnitude can reduce tire scrub, heat and drag. Increase a negative value or decrease a positive value. Check front total toe and rear toe per wheel. Keep enough rear toe-in for stability. | Low Straight Speed<br>Tire Balance<br>Tires Overheating |
| ↑ Front Caster (more caster) | More positive caster can increase steering self-centering. Check steering effort and cornering grip. | Straight-Line Instability |

## How to check the cause

- **Corner entry** — If the rear slides only during a downshift, delay the shift first. Brake bias only affects the wheel brakes.
- **Corner exit** — Check which rear wheel spins. More differential locking can help an unloaded inside wheel. It can worsen a slide under power.
- **Snap** — Check when you release the brakes or apply power. Stabilize the first loss of grip before you correct the second symptom. For a slide after understeer, less preload helps if the rear slides on power. If the rear slides when you release the throttle, use the *Oversteer, entry* advice.
- **Bumps** — High and low speed refer to damper shaft speed. Compression resists shortening. Rebound resists extension.
- **Bottoming** — Check which end contacts the track. Check clearance under load after each spring or height change.
- **Tires** — Compare pressures, temperatures and wear after similar runs. A rise in pressure alone does not prove overheating.
- **Wet conditions** — Start with the wet setup for the car. Check which traction control maps the fitted tires permit.

## iRacing references

The [Ford Mustang GT3 manual](https://s100.iracing.com/wp-content/uploads/2024/06/Mustang-GT3_Manual_V2.pdf#page=23)
explains anti-roll bars and differential locking.
The [BMW M4 GT3 manual](https://s100.iracing.com/wp-content/uploads/2024/07/BMW-M4-GT3-Manual_V3.pdf#page=21)
explains wing and ride height compensation.
The [Aston Martin Vantage GT3 EVO manual](https://s100.iracing.com/wp-content/uploads/2026/01/Aston-Martin-GT3-Evo-V1.pdf#page=18)
explains damper settings and the [Acura NSX GT3 EVO manual](https://s100.iracing.com/wp-content/uploads/2024/12/Acura-GT3_Manual_V2.pdf#page=11)
explains tire measurements.
Check the [GT3 series rules and electronics updates](https://support.iracing.com/support/solutions/articles/31000179016)
before you change ABS or traction control.
