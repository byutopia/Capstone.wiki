## Model Construction and Components

### Model Platform
The model city is built on a platform constructed out of 3/4" MDF, and painted with Rust-Oleum flat black spray paint/primer 2-in-1. Three devices (Wago, Rainmachine, PurpleAir) are mounted to the front of the model, and all their necessary wiring (power, network, etc.) is run underneath. The process of wiring is discussed below.

### Model City Components
The model city is made of components designed for HO-scale model train sets (buildings, trees, people), several blue 5mm LEDs, and street lights from Woodland Scenic's Just Plug model lighting system. All of these components can be purchased online or from a hobby store, and were not customized in any significant way for our purposes, so they can be easily replaced if need be. 

### Wiring

#### PurpleAir
The only wiring PurpleAir requires is power, which is run under the box. PurpleAir only supports network connection over wifi, so no ethernet is required. 

#### Wago
##### Modules
Wago requires specific wiring between its modules in order for its program to function properly. (See image included in documentation packet).
##### Known Issues
Flipping the light switch faster than the rate at which Wago runs the program (once every 200 ms) can result in reversing the logic between Wago/web panel (i.e. web panel will say lights are on when they are off). If this becomes a problem, it could be fixed by changing the rate at which Wago runs the program. 
##### Power/wiring to lights
Wago Module 750-501 sends 24VAC/.5A to the Just Plug light hub (mounted on the underside of the platform), which then powers the individual street lights. The Just Plug light hub also has dimmer dials to control the brightness of the streetlights, which can make the street lights appear turned off/broken if they're turned down too far. 

#### Rainmachine
The Rainmachine device on the model is configured to have twelve different zones (as opposed to eleven zones and one control valve. This can be set in the settings). Each "zone" is connected to a blue LED and 230 kOhm resistor, and when the zone is activated, a 24VAC signal is sent to the LED to turn it on. All the LEDs are connected on a single common (black wire), which runs back into Rainmachine.