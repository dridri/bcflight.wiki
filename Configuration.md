Ground and flight controllers configurations are managed by a LuaJIT instance, allowing a great flexibility of use.

# Flight controller

## Mandatory variables
The flight controller is not garanteed to fly if any of these are not set up.

* ### frame
#### Example
```lua
frame = Multicopter {
	maxspeed = 1.0,
	air_mode = {
		trigger = 0.25,
		speed = 0.15
	},
	-- Set how many motors are used, and how each of them should be controled
	motors = {
		DShot( 4 ),
		DShot( 5 ),
		DShot( 6 ),
		DShot( 7 ),
	},
	-- Set multipliers for each motor ( input is : { Roll, Pitch, Yaw, Thrust }, output is how much it will affect the motor )
	matrix = {
		Vector( -1.0,  1.0, -1.0, 1.0 ), -- motor 0 = -1*roll + 1*pitch - 1*yaw + 1*thurst
		Vector(  1.0,  1.0,  1.0, 1.0 ), -- motor 1 =  1*roll + 1*pitch + 1*yaw + 1*thurst
		Vector( -1.0, -1.0,  1.0, 1.0 ), -- motor 2 = -1*roll - 1*pitch + 1*yaw + 1*thurst
		Vector(  1.0, -1.0, -1.0, 1.0 )  -- motor 3 =  1*roll - 1*pitch - 1*yaw + 1*thurst
	}
}
```

***

* ### imu
#### Example
```lua
-- Instanciate an ICM4xxxx sensors connected to SPI0, CS0 with 4MHz data rate
local imu_sensor = ICM4xxxx {
	bus = SPI( "/dev/spidev0.0", 4000000 )
}

imu = IMU {
	gyroscopes = { imu_sensor.gyroscope },
	accelerometers = { imu_sensor.accelerometer },
	magnetometers = {},
	altimeters = {},
	gpses = {},
	-- Setup Kalman filters
	-- 'input' represents the amount of smoothing ( higher values mean better stability, but slower reactions, between interval ]0.0;+inf[ )
	-- 'output' represents the quantity of the filtered results that is integrated over time ( between interval ]0.0;1.0[ )
	filters = {
		-- gyroscopes filtering
		rates = {
			input = Vector( 80, 80, 80 ),
			output = Vector( 0.25, 0.25, 0.25 ),
		},
		-- accelerometers filtering
		accelerometer = {
			input = Vector( 350, 350, 350 ),
			output = Vector( 0.1, 0.1, 0.1 ),
		},
		-- attitude filtering (gyroscopes + accelerometers fusion)
		attitude = {
			input = {
				accelerometer = Vector( 85, 85, 100 ),
				rates = Vector( 12, 12, 12 ),
			},
			output = Vector( 0.45, 0.45, 0.45 ),
		},
	}
}
```

***

* ### stabilizer
#### Example
```lua
-- same scales as betaflight
PID.pscale = 0.032029
PID.iscale = 0.244381
PID.dscale = 0.000529
--- Setup stabilizer
stabilizer = Stabilizer {
	loop_time = 500, -- 500 µs => 2000Hz stabilizer update
	rate_speed = 1000, -- deg/sec
	pid_roll = PID( 45, 70, 40 ),
	pid_pitch = PID( 46, 70, 40 ),
	pid_yaw = PID( 45, 90, 2 ),
	horizon_angles = Vector( 20.0, 20.0 ), -- max inclination in degrees
	pid_horizon = PID( 5.0, 0.0, 0.0 )
}
```

***

* ### controller

#### Example
```lua
controller = Controller {
	expo = Vector(
		4,      -- ROLL : ( exp( joystick_input * expo_roll ) - 1 )  /  ( exp( expo_roll ) - 1 )   => must be greater than 0
		4,     -- PITCH : ( exp( joystick_input * expo_pitch ) - 1 )  /  ( exp( expo_pitch ) - 1 ) => must be greater than 0
		3.5,     -- YAW : ( exp( joystick_input * expo_yaw ) - 1 )  /  ( exp( expo_yaw ) - 1 )     => must be greater than 0
		2.25 -- THURST : log( input * ( thrust - 1 ) + 1 )  /  log( thrust )   => must be greater than 1
	),
	link = Socket {
		type = Socket.UDP,
		port = 2020,
		read_timeout = 500
	},
	telemetry_rate = 20,
	full_telemetry = true
}
```