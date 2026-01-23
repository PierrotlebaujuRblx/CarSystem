--[[
This module is used to handle vehicul physics mainly cars but also any other vehiculs with wheels

It has one dependancy which is ImGizmo (https://devforum.roblox.com/t/ceive-imgizmo-a-debug-gizmo-library/2470790)

It is ran on both client and server side

it is probably the last version that will only be used as a showcase of what i can do it is not meant to be perfectly optimised or to be game ready.
the only point of this is to show i can create realistic physic entity.
]]
-- Services and requirings
local ReplicatedStorage = game:GetService("ReplicatedStorage") 
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local Gizmo = require(script.Gizmo) -- A library can be found on the devforum just by typing gizmo

-- The required config of the vehicul it can have more for animation data but its not handled here
export type VehicleConfig = {
	Stiffness:number; -- The Stiffness force factor
	Damper:number; -- The Dampening force factor
	Acceleration:number; --How fast the car accelerate
	SteerAngle:number; -- The max steer angle of the wheels
	SteerSpeed:number; -- How fast the car steer
	Torque:number; -- The max torque of the engine of the car
	MaxSpeed:number; -- The max speed of the car
	SuspensionMaxLenght:number; -- The max lenght the suspension can go to
	SuspensionRestLenght:number; -- The "Rest Lenght" of the suspension its where it dont apply any force anymore but it can be higher than the max lenght
	SuspensionSmoothing:number; -- Entirely for look its how fast the wheel fall basically

	WheelFriction:number; -- How much the tire react to the velocity it recieve
	MaxGrip:number; -- The maximum the tire can apply force before it start losing grip
}

local module = {}

module.initiated = false -- to avoid duplicates

module.Cars = {} -- to handle every car with a single Stepped

--[[
Ensure the vehicul is valid
]]
function module.IsCarValid(Car:Model) 
	local Valid = true
	Valid = Car:FindFirstChildOfClass("VehicleSeat") and Valid 
	Valid = Car:FindFirstChild("Chassis") and Valid 
	Valid = Car:FindFirstChild("AnimationData") and Valid 
	Valid = Car:FindFirstChild("AnimationData"):FindFirstChild("SmoothSteer") and Valid 
	Valid = Car:FindFirstChild("AnimationData"):FindFirstChild("SmoothThrottle") and Valid 
	Valid = Car:FindFirstChild("AnimationData"):FindFirstChild("SlipAngle") and Valid 
	Valid = Car:FindFirstChild("Wheels") and Valid 
	Valid = Car:FindFirstChild("Config") and Car:FindFirstChild("Config"):IsA("ModuleScript") and Valid 
	return Valid
end

--[[
The main function of the module

Its tasks:
-- Suspension simulation
-- Tire grip simulation
-- Set Animation Data for other needs
-- Basic wheel animation and replication

]]
function module.HandleCar(Car:Model)
	if not module.IsCarValid(Car) then return end
	local data = {} -- the beginning of an OOP system i dont think ill work on this again and this is why it isnt complete.
	data.Car = Car
	data.Chassis = Car.Chassis
	
	local Chassis:Part = data.Chassis
	local Seat = Car:FindFirstChildOfClass("VehicleSeat")

	local Player = Players.LocalPlayer
	
	
	-- Animation Data
	local SmoothSteer = 0 
	local SmoothThrottle = 0
	local LDirection = 1 

	local LOffset = {} -- got unused but i have plans to reimplement it later
	local LRotation = {} -- rotation of each wheel because aproximations were looking pretty bad
	-- theses two can still get accessed if ever needed

	--[[
	Setup the car tires
	(Attachments Forces and the Trail)
	]]
	for i,v in Car.Wheels:GetChildren() do -- setting up every wheel
		-- Animation Data
		
		LOffset[v.Name]= 0
		LRotation[v.Name]=0
		
		-- Physic stuff

		local Att = Instance.new("Attachment")
		Att.Visible = true
		local Force = Instance.new("VectorForce")

		Force.Attachment0 = Att
		Force.RelativeTo = Enum.ActuatorRelativeTo.World
		Force.Force = Vector3.zero

		Att.Parent = v.Hitbox
		Force.Parent = v.Hitbox
		
		-- Drift trail
		
		local AttS1 = Instance.new("Attachment")
		AttS1.Position = Vector3.xAxis*v.Hitbox.Size.X
		AttS1.Parent=Att
		
		local AttS2 = Instance.new("Attachment")
		AttS2.Position = -Vector3.xAxis*v.Hitbox.Size.X
		AttS2.Parent=Att
		
		local Trail = script.Trail:Clone()
		Trail.Attachment0 = AttS1
		Trail.Attachment1 = AttS2
		Trail.Parent = Att
	end

	local Config:VehicleConfig = require(Car:FindFirstChild("Config"))
	
	local RayParams = RaycastParams.new() -- small optimisation so it isnt called multiple time
	
	-- Main loop
	function data.run(delta)
		if not Chassis then warn("Out of renderDistance") return end

		local WN:number = #Car.Wheels:GetChildren() -- WheelNumber
		WN = (WN==0 and 1 or WN) -- if the player is out of render distance of wheels but not the car

		local Smoother = math.exp(-Config.SuspensionSmoothing*delta) -- i could have used delta but i prefer the feel of this one

		if RunService:IsServer() then
			Seat:SetNetworkOwner(Seat.Occupant and Players:GetPlayerFromCharacter(Seat.Occupant.Parent) or nil) -- does this need an explanation? and yes i know this can be exploited if a cheater is using a car to edit its pos and such
		end

		RayParams.FilterDescendantsInstances = {Car,workspace.Characters} -- the workspace.Characters is needed because roblox characters are really finnicky and could well jump from place to place really quickly and make the car jump

		if Chassis.Position~=Chassis.Position then  -- if this happen then the player got in the void or got to the floating point zone
			warn("Something very wrong hapened resetting position") -- you can actually see that in the console if it happens saved me a lot of time wondering if i pressed jump
			Car:PivotTo(CFrame.new(Vector3.yAxis*100))
			Seat:Sit(nil) -- get the player out of the car
		end

		-- updating smooth values and the car animation data
		SmoothSteer = math.abs(Seat.SteerFloat-SmoothSteer)<=delta*Config.SteerSpeed and Seat.SteerFloat or SmoothSteer+math.sign(Seat.SteerFloat-SmoothSteer)*delta*Config.SteerSpeed -- Steering smoothing
		SmoothThrottle = math.abs(math.abs(Seat.ThrottleFloat)-SmoothThrottle)*Config.Acceleration<=delta and math.abs(Seat.ThrottleFloat) or SmoothThrottle+math.sign(math.abs(Seat.ThrottleFloat)-SmoothThrottle)*delta*Config.Acceleration -- This is actually the acceleration of the car

		if RunService:IsClient() then -- Since not all cars have animations its run in a seperate module
			Car.AnimationData.SmoothSteer.Value = SmoothSteer
			Car.AnimationData.SmoothThrottle.Value = SmoothThrottle 
			Car.AnimationData.SlipAngle.Value = 0 -- Reset
		end

		for i,Wheel in Car.Wheels:GetChildren() do
			if not Wheel:FindFirstChild("Hitbox") then continue end
			local Part:BasePart = Wheel.Hitbox -- Part is shorter than Hitbox (how lazy can i be?)

			local MaxWheelAnimSize = math.min(Config.SuspensionRestLenght,Config.SuspensionMaxLenght) -- The two are possible so the minimum on is the right one

			if Part.CFrame.UpVector*-Config.SuspensionMaxLenght~=Part.CFrame.UpVector*-Config.SuspensionMaxLenght or Wheel.Weld.CurrentAngle~=Wheel.Weld.CurrentAngle then -- if this happen then the player got in the void or got to the floating point zone
				Wheel.Weld.Transform = CFrame.identity -- trying to fix the wheel if possible
			end

			local result = workspace:Shapecast(Part,Part.CFrame.UpVector*-math.clamp(Config.SuspensionMaxLenght,1,100),RayParams) -- this could be replaced by a raycast for better optimisation buuuut i like my perfect hitbox 

			local AnimationOffset
			if result and result.Position then
				AnimationOffset = math.clamp(math.min(math.lerp(LOffset[Wheel.Name],result.Distance+.3,Smoother),result.Distance),0,result.Distance) -- Smoothing the wheel height
			else
				if RunService:IsClient() then
					Part.Attachment:FindFirstChildOfClass("Trail").Enabled = false -- imagine forgetting this could not be me
					AnimationOffset = math.lerp(LOffset[Wheel.Name],MaxWheelAnimSize,Smoother) -- Smoothing the wheel height
					LRotation[Wheel.Name]+=(Config.MaxSpeed*SmoothThrottle*Seat.ThrottleFloat)%math.pi*2 -- fun fact i started from the bottom and got to the top to add the comments so its explained later
					Wheel.Weld.Transform = ( -- explained right after
						CFrame.new(Vector3.yAxis*-AnimationOffset)
							*(string.sub(Wheel.Name,1,1)=="F" and CFrame.Angles(0,math.rad(-30*SmoothSteer),0) or CFrame.identity)
							*CFrame.Angles(LRotation[Wheel.Name]*(string.sub(Wheel.Name,2,2) == "L" and -1 or 1),0,0)
					)
					LOffset[Wheel.Name] = AnimationOffset -- Set the animation offset to give the illision the wheels are off the ground
				end
				Part:FindFirstChildOfClass("VectorForce").Force = Vector3.zero -- god i forgot that before the cars were flying
				continue
			end

			local GVel = result.Instance.AssemblyLinearVelocity -- Velocity of the ground
			local ForceCFrame = Chassis.CFrame-Chassis.Position -- just in case i use the position of that CFrame later
			if Wheel.Name:sub(1,1) == "F" then
				ForceCFrame *= CFrame.fromEulerAngles(0,math.rad(-Config.SteerAngle*SmoothSteer),0) -- steering 
			end

			local LocalVelocity = ForceCFrame:ToObjectSpace(CFrame.new(Part:GetVelocityAtPosition(result.Position)-GVel)) -- recalculating it with the ForceCFrame
			LRotation[Wheel.Name]+=math.rad(LocalVelocity.Z)%math.pi*2 -- Rotating the wheel

			if RunService:IsClient() then
				-- Positioning the wheel
				Wheel.Weld.Transform = (
					CFrame.new(Vector3.yAxis*-AnimationOffset) -- Height
						*(string.sub(Wheel.Name,1,1)=="F" and CFrame.Angles(0,math.rad(-Config.SteerAngle*SmoothSteer),0) or CFrame.identity) -- Steer
						*CFrame.Angles(LRotation[Wheel.Name]*(string.sub(Wheel.Name,2,2) == "L" and -1 or 1),0,0) -- Rotation
				)
			end

			LOffset[Wheel.Name] = AnimationOffset -- Set the offset for the next .Stepped

			local SpringUpVector = Part.CFrame.UpVector -- a shortcut for the next parts
			local Offset = Config.SuspensionRestLenght-result.Distance -- Im only adding a comment because y'all absolutely want them every where but this dont need to be explained
			local Damping = LocalVelocity.Position.Y -- before it was calculated with LOffset and spoiler alert it was an horrible idea
			local h = math.clamp(1 - math.min(1,LocalVelocity.Z/Config.MaxSpeed*LDirection*-1),-1,1) --1 - math.min(1,math.abs(LocalVelocity.Z)/Config.MaxSpeed)
			LDirection = Seat.ThrottleFloat~=0 and Seat.ThrottleFloat or LDirection -- Makes sure the car dont go in the wrong direction after releasing throttle
			local Throttle = SmoothThrottle*Config.Torque*math.sign(Seat.ThrottleFloat+.001*LDirection) -- should never be 0

			local ForwardVel = LocalVelocity.Z --ForceCFrame.LookVector:Dot(Part.AssemblyLinearVelocity)
			local ZForce = math.lerp(ForwardVel*Config.WheelFriction,Throttle*h,SmoothThrottle)
			local SlipAngle = math.atan2(LocalVelocity.X, math.abs(LocalVelocity.Z)) -- Used for animations
			Car.AnimationData.SlipAngle.Value += SlipAngle


			local RightVel = LocalVelocity.X -- i was gonna use that later but i think i wont use it still letting it in case i do use it
			local XForce = -RightVel*Config.WheelFriction -- The friction

			local Drifting = 1 -- was a boolean before but this gives me more control 

			local combined = math.sqrt(ZForce^2 + XForce^2)
			if combined > Config.MaxGrip then
				local scale = Config.MaxGrip / combined -- Basically math.Clamp() but give me the Drifting value
				ZForce *= scale 
				XForce *= scale 
				Drifting=scale
			end

			Part.Attachment:FindFirstChildOfClass("Trail").Enabled = Drifting<1 -- Honestly does this need to be explained?

			if not ((RunService:IsClient() and Seat.Occupant == Player.Character:FindFirstChildOfClass("Humanoid")) or (RunService:IsServer() and Seat.Occupant == nil)) then continue end -- if this line is removed then the car would accumulate velocity on the unused size and fling itself

			Part:FindFirstChildOfClass("Attachment").CFrame = CFrame.new(Vector3.yAxis*(-result.Distance-Part.Size.Y/2))
			Part:FindFirstChildOfClass("VectorForce").Force = (
				SpringUpVector*Offset*Config.Stiffness -- Spring Force
				-SpringUpVector*Damping*Config.Damper -- Dampening Force
					+ForceCFrame.LookVector*ZForce -- ZForce
					+ForceCFrame.RightVector*XForce -- XForce
					+GVel*Part.AssemblyMass /WN -- applying velocity from the ground
			) 

			if RunService:IsClient() then
				-- it look like a dumb idea but its needed for the Gizmos to show
				-- it would get removed outside of testing

				task.spawn(function()
					RunService.RenderStepped:Wait()
					Gizmo.SetStyle(Color3.new(0,0,1),0,true)
					Gizmo.Arrow:Draw(Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position,Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position+SpringUpVector*Offset*Config.Stiffness/Part.AssemblyMass,1,1,10)
					Gizmo.SetStyle(Color3.new(0,1,0),0,true)
					Gizmo.Arrow:Draw(Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position,Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position+SpringUpVector*Damping/Part.AssemblyMass,1,1,10)
					Gizmo.SetStyle((Drifting<1 and Color3.new(0.313725, 0, 0) or Color3.new(1,0,0)),0,true)
					Gizmo.Arrow:Draw(Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position,Part:FindFirstChildOfClass("Attachment").WorldCFrame.Position+(ForceCFrame.RightVector*XForce+ForceCFrame.LookVector*ZForce)/Part.AssemblyMass,1,1,10)
				end)
			end
		end
	end
	
	table.insert(module.Cars,data)
	
	data.Car.Destroying:Connect(function()
		table.remove(module.Cars,table.find(module.Cars,data))
	end)
	
	return data
end

function module.Init() -- a convenient function to handle all the cars on client and server
	if module.initiated then return end -- as said before duplicate would be a terrible problem
	module.initiated = true

	for i,Car in workspace.Cars:GetChildren() do -- just get every cars
		module.HandleCar(Car) -- handle them
	end

	workspace.Cars.ChildAdded:Connect(module.HandleCar) -- and handle future cars
	
	RunService.Stepped:Connect(function(t,delta) -- run every car to avoid nesting
		for i,v in module.Cars do
			v.run(delta)
		end
	end)
end

return module
