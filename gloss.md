Welcome to the CO2MPAS-TA wiki!
* NEDC: New European Driving Cycle
* WLTP: Worldwide harmonized Light vehicles Test Procedures
 
* fuel_type: diesel, gasoline, LPG, NG or biomethane, ethanol(E85), biodiesel
* engine_fuel_lower_heating_value: Lower heating value of fuel used in the test
* fuel_carbon_content_percentage: The amount of carbon produced when a gram of fuel is burned
* ignition_type: Positive ignition or compression ignition
* engine_capacity: The total volume of all the cylinders in cubic meters
* engine_stroke:  A stroke refers to the full travel of the piston along the cylinder, in either direction  
* target engine_max_power: Engine nominal power [kW/min]. This is the maximum power of the T1 map 
* target engine_speed_at_max_power: Engine nominal speed [RPM]. This is the engine speed at engine nominal power of the T1 map.
* engine_max_speed: Engine max speed [RPM]. This is the  maximum engine speed allowed by the engine.
* target engine_max_torque: Engine nominal torque [Nm/min].  This is the engine torque at engine nominal power of the T1 map.
* idle_engine_speed_median: Idle engine speed [RPM] at warm conditions.
* engine_idle_fuel_consumption: Idle fuel consumption of the vehicle in warm conditions. What is the idling fuel consumption of the vehicle when velocity is 0, Start-stop system is disengaged, and battery SOC is at balance conditions?
* final_drive_ratio: Final drive ratio, if included in the gearbox ratios put 1. If a car has two different final drive ratios please set this variable to 1 and provide the total ratios in gear_box_ratios tab.
* tyre_code: Tyre code of the tyres used in the WLTP test (_e.g.,P195/55R16 85H_)
* gear_box_type: Gearbox type: _automatic/manual/CVT_
* start_stop_activation_time: Start/stop activation time elapsed from test start, how many seconds after the NEDC test the _S/S_ system is expected to be enabled.
* alternator_nomimal_voltage: Alternator nomimal voltage.
* alternator_nomimal_power: Alternator maximum power.
* battery_capacity: Battery capacity.
* initial_temperature WLTP-H: Initial temperature of the test cell during WLTP-H test. _Default value = 23 C_
* initial_temperature WLTP-L: Initial temperature of the test cell during WLTP-L test. _Default value = 23 C_
* alternator_efficiency: Average alternator efficiency as declared by the manufacturer, if not provided equal to _default value=0.67_
* target velocity_speed_ratios: 
* gear_box_ratios:
* full_load_speeds:
* full_load_torques:
* full_load_powers: 