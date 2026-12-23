-- FlyHub: self-contained multi-mode Roblox flight hub
-- WASD / left stick move - Space up - LeftControl or LeftShift down - F toggles the selected module

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

local LP = Players.LocalPlayer

local refreshUI
local shutdown

local Theme = {
	Background = Color3.fromRGB(13, 14, 20),
	Panel = Color3.fromRGB(20, 22, 31),
	Card = Color3.fromRGB(30, 33, 47),
	Stroke = Color3.fromRGB(42, 46, 64),
	Text = Color3.fromRGB(238, 240, 250),
	Muted = Color3.fromRGB(128, 136, 160),
	Accent = Color3.fromRGB(122, 92, 255),
	AccentSoft = Color3.fromRGB(178, 160, 255),
	Success = Color3.fromRGB(84, 224, 142),
	SuccessBg = Color3.fromRGB(20, 52, 36),
	Danger = Color3.fromRGB(224, 82, 96),
}

local function new(className, props)
	local inst = Instance.new(className)
	local parent
	for key, value in pairs(props or {}) do
		if key == "Parent" then
			parent = value
		else
			inst[key] = value
		end
	end
	if parent then
		inst.Parent = parent
	end
	return inst
end

local function round(parent, radius)
	return new("UICorner", {
		CornerRadius = UDim.new(0, radius or 8),
		Parent = parent,
	})
end

local function outline(parent, color, thickness, transparency)
	return new("UIStroke", {
		Color = color or Theme.Stroke,
		Thickness = thickness or 1,
		Transparency = transparency or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		Parent = parent,
	})
end

local function pad(parent, top, right, bottom, left)
	return new("UIPadding", {
		PaddingTop = UDim.new(0, top),
		PaddingRight = UDim.new(0, right or top),
		PaddingBottom = UDim.new(0, bottom or top),
		PaddingLeft = UDim.new(0, left or right or top),
		Parent = parent,
	})
end

local Settings = {
	Speed = 60,
	VerticalSpeed = 45,
}

local function getCharacterParts()
	local character = LP.Character
	if not character then
		return nil, nil
	end
	return character:FindFirstChildOfClass("Humanoid"), character:FindFirstChild("HumanoidRootPart")
end

local function setPlatformStand(enabled)
	local humanoid = getCharacterParts()
	if humanoid then
		humanoid.PlatformStand = enabled
	end
end

local function readAxes()
	local forward, strafe, vertical = 0, 0, 0

	if UserInputService:IsKeyDown(Enum.KeyCode.W) then forward = forward + 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.S) then forward = forward - 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.D) then strafe = strafe + 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.A) then strafe = strafe - 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.Space) then vertical = vertical + 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
		vertical = vertical - 1
	end

	if UserInputService.GamepadEnabled then
		local ok, state = pcall(UserInputService.GetGamepadState, UserInputService, Enum.UserInputType.Gamepad1)
		if ok and state then
			for _, input in ipairs(state) do
				if input.KeyCode == Enum.KeyCode.Thumbstick1 then
					local pos = input.Position
					if math.abs(pos.X) > 0.12 then strafe = strafe + pos.X end
					if math.abs(pos.Y) > 0.12 then forward = forward + pos.Y end
				end
			end
		end
	end

	return forward, strafe, vertical
end

local function getMoveVector()
	local forward, strafe, vertical = readAxes()
	local direction = Vector3.zero
	local camera = workspace.CurrentCamera

	if camera and (forward ~= 0 or strafe ~= 0) then
		local look = camera.CFrame.LookVector
		local right = camera.CFrame.RightVector
		local flatLook = Vector3.new(look.X, 0, look.Z)
		local flatRight = Vector3.new(right.X, 0, right.Z)
		if flatLook.Magnitude > 1e-3 then flatLook = flatLook.Unit end
		if flatRight.Magnitude > 1e-3 then flatRight = flatRight.Unit end
		direction = flatLook * forward + flatRight * strafe
		if direction.Magnitude > 1 then direction = direction.Unit end
	end

	if direction.Magnitude == 0 then
		local humanoid = getCharacterParts()
		local move = humanoid and humanoid.MoveDirection
		if move then
			local flat = Vector3.new(move.X, 0, move.Z)
			if flat.Magnitude > 0.05 then
				direction = flat.Magnitude > 1 and flat.Unit or flat
			end
		end
	end

	return direction, math.clamp(vertical, -1, 1)
end

local function makeBodyVelocity(root)
	local body = Instance.new("BodyVelocity")
	body.Name = "FlyHubVelocity"
	body.MaxForce = Vector3.new(1e6, 1e6, 1e6)
	body.P = 12500
	body.Velocity = Vector3.zero
	body.Parent = root
	return body
end

local VelocityFly = {
	id = "velocity",
	name = "Velocity",
	tag = "ENGINE · BODYVELOCITY",
	summary = "Camera-relative BodyVelocity flight. Smooth physics and a steady hover when idle.",
	active = false,
}

function VelocityFly:_drop()
	if self.body then
		self.body:Destroy()
		self.body = nil
	end
	self.root = nil
end

function VelocityFly:_build(root)
	self:_drop()
	self.body = makeBodyVelocity(root)
	self.root = root
end

function VelocityFly:Activate()
	local humanoid, root = getCharacterParts()
	if humanoid then
		humanoid.PlatformStand = true
	end
	if root then
		self:_build(root)
	end
end

function VelocityFly:Deactivate()
	self:_drop()
	setPlatformStand(false)
end

function VelocityFly:Step(dt)
	local humanoid, root = getCharacterParts()
	if not root then
		self:_drop()
		return
	end
	if humanoid and not humanoid.PlatformStand then
		humanoid.PlatformStand = true
	end
	if self.root ~= root or not self.body then
		self:_build(root)
	end
	local direction, vertical = getMoveVector()
	self.body.Velocity = direction * Settings.Speed + Vector3.new(0, vertical * Settings.VerticalSpeed, 0)
end

local CFrameFly = {
	id = "cframe",
	name = "CFrame",
	tag = "ENGINE · RENDERSTEP",
	summary = "Direct CFrame stepping every frame. Instant response and passes through geometry.",
	active = false,
}

function CFrameFly:Activate()
	setPlatformStand(true)
end

function CFrameFly:Deactivate()
	setPlatformStand(false)
end

function CFrameFly:Step(dt)
	local humanoid, root = getCharacterParts()
	if not root then
		return
	end
	if humanoid and not humanoid.PlatformStand then
		humanoid.PlatformStand = true
	end
	local direction, vertical = getMoveVector()
	local velocity = direction * Settings.Speed + Vector3.new(0, vertical * Settings.VerticalSpeed, 0)
	root.CFrame = root.CFrame + velocity * dt
	root.AssemblyLinearVelocity = Vector3.zero
	root.AssemblyAngularVelocity = Vector3.zero
end

local PlatformFly = {
	id = "platform",
	name = "Platform",
	tag = "ENGINE · WELD",
	summary = "Anchored invisible platform welded under your feet. Classic carpet flight.",
	active = false,
}

function PlatformFly:_drop()
	if self.weld then
		self.weld:Destroy()
		self.weld = nil
	end
	if self.part then
		self.part:Destroy()
		self.part = nil
	end
	self.root = nil
end

function PlatformFly:_build(root)
	self:_drop()
	local part = Instance.new("Part")
	part.Name = "FlyHubPlatform"
	part.Size = Vector3.new(6, 0.5, 6)
	part.Transparency = 1
	part.Anchored = true
	part.CanCollide = false
	part.CanQuery = false
	part.CanTouch = false
	part.CastShadow = false
	part.Massless = true
	part.CFrame = CFrame.new(root.Position - Vector3.new(0, 3.1, 0))
	part.Parent = workspace
	local weld = Instance.new("WeldConstraint")
	weld.Part0 = root
	weld.Part1 = part
	weld.Parent = part
	self.part = part
	self.weld = weld
	self.root = root
end

function PlatformFly:_lockJump(humanoid)
	if humanoid and self.jumpLocked ~= humanoid then
		pcall(humanoid.SetStateEnabled, humanoid, Enum.HumanoidStateType.Jumping, false)
		self.jumpLocked = humanoid
	end
end

function PlatformFly:Activate()
	local humanoid, root = getCharacterParts()
	self:_lockJump(humanoid)
	if root then
		self:_build(root)
	end
end

function PlatformFly:Deactivate()
	self:_drop()
	if self.jumpLocked then
		pcall(self.jumpLocked.SetStateEnabled, self.jumpLocked, Enum.HumanoidStateType.Jumping, true)
		self.jumpLocked = nil
	end
	local humanoid = getCharacterParts()
	if humanoid then
		pcall(humanoid.SetStateEnabled, humanoid, Enum.HumanoidStateType.Jumping, true)
	end
end

function PlatformFly:Step(dt)
	local humanoid, root = getCharacterParts()
	if not root or (humanoid and humanoid.Health <= 0) then
		self:_drop()
		return
	end
	self:_lockJump(humanoid)
	if self.root ~= root or not self.part then
		self:_build(root)
	end
	local direction, vertical = getMoveVector()
	local velocity = direction * Settings.Speed + Vector3.new(0, vertical * Settings.VerticalSpeed, 0)
	if velocity.Magnitude > 0 then
		self.part.CFrame = self.part.CFrame + velocity * dt
	end
end

local GyroFly = {
	id = "gyro",
	name = "Gyro",
	tag = "ENGINE · BODYGYRO",
	summary = "BodyVelocity with BodyGyro. Locks your facing to the camera while flying.",
	active = false,
}

function GyroFly:_drop()
	if self.body then
		self.body:Destroy()
		self.body = nil
	end
	if self.gyro then
		self.gyro:Destroy()
		self.gyro = nil
	end
	self.root = nil
end

function GyroFly:_build(root)
	self:_drop()
	self.body = makeBodyVelocity(root)
	local gyro = Instance.new("BodyGyro")
	gyro.Name = "FlyHubGyro"
	gyro.MaxTorque = Vector3.new(4e5, 4e5, 4e5)
	gyro.P = 10000
	gyro.D = 500
	gyro.CFrame = root.CFrame
	gyro.Parent = root
	self.gyro = gyro
	self.root = root
end

function GyroFly:Activate()
	local humanoid, root = getCharacterParts()
	if humanoid then
		humanoid.PlatformStand = true
	end
	if root then
		self:_build(root)
	end
end

function GyroFly:Deactivate()
	self:_drop()
	setPlatformStand(false)
end

function GyroFly:Step(dt)
	local humanoid, root = getCharacterParts()
	if not root then
		self:_drop()
		return
	end
	if humanoid and not humanoid.PlatformStand then
		humanoid.PlatformStand = true
	end
	if self.root ~= root or not self.body or not self.gyro then
		self:_build(root)
	end
	local direction, vertical = getMoveVector()
	self.body.Velocity = direction * Settings.Speed + Vector3.new(0, vertical * Settings.VerticalSpeed, 0)
	local camera = workspace.CurrentCamera
	if camera then
		local look = camera.CFrame.LookVector
		local flat = Vector3.new(look.X, 0, look.Z)
		if flat.Magnitude > 1e-3 then
			local position = root.Position
			self.gyro.CFrame = CFrame.lookAt(position, position + flat.Unit)
		end
	end
end

local Modes = { VelocityFly, CFrameFly, PlatformFly, GyroFly }

local Hub = {
	active = nil,
	selected = VelocityFly,
}

local function stopActive()
	local mode = Hub.active
	if not mode then
		return
	end
	Hub.active = nil
	mode.active = false
	mode:Deactivate()
	refreshUI()
end

local function startMode(mode)
	if Hub.active == mode then
		return
	end
	if Hub.active then
		stopActive()
	end
	local humanoid, root = getCharacterParts()
	if not (humanoid and root) then
		warn("FlyHub: character not ready")
		refreshUI()
		return
	end
	Hub.active = mode
	mode.active = true
	mode:Activate()
	refreshUI()
end

local function toggleMode(mode)
	if not mode then
		return
	end
	if mode.active then
		stopActive()
	else
		startMode(mode)
	end
end

local runtimeConnections = {}

local function holdConnection(connection)
	table.insert(runtimeConnections, connection)
	return connection
end

local function dropConnections()
	for _, connection in ipairs(runtimeConnections) do
		connection:Disconnect()
	end
	table.clear(runtimeConnections)
end

pcall(function()
	local old = CoreGui:FindFirstChild("FlyHub")
	if old then
		old:Destroy()
	end
end)
do
	local playerGui = LP:FindFirstChildOfClass("PlayerGui")
	local old = playerGui and playerGui:FindFirstChild("FlyHub")
	if old then
		old:Destroy()
	end
end

local gui = new("ScreenGui", {
	Name = "FlyHub",
	ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	IgnoreGuiInset = true,
	DisplayOrder = 100,
})

local coreParented = pcall(function()
	gui.Parent = CoreGui
end)
if not coreParented or not gui.Parent then
	gui.Parent = LP:WaitForChild("PlayerGui")
end

local WINDOW_WIDTH = 560
local WINDOW_HEIGHT = 388
local TITLE_HEIGHT = 44

local window = new("Frame", {
	Name = "Window",
	Size = UDim2.fromOffset(WINDOW_WIDTH, WINDOW_HEIGHT),
	Position = UDim2.new(0.5, -WINDOW_WIDTH / 2, 0.5, -WINDOW_HEIGHT / 2),
	BackgroundColor3 = Theme.Background,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Parent = gui,
})
round(window, 14)
outline(window, Theme.Stroke, 1, 0.25)

local titleBar = new("Frame", {
	Name = "TitleBar",
	Size = UDim2.new(1, 0, 0, TITLE_HEIGHT),
	BackgroundTransparency = 1,
	Active = true,
	Parent = window,
})

local logo = new("Frame", {
	Position = UDim2.new(0, 16, 0.5, -12),
	Size = UDim2.fromOffset(24, 24),
	BackgroundColor3 = Theme.Accent,
	BorderSizePixel = 0,
	Parent = titleBar,
})
round(logo, 7)
new("TextLabel", {
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	Text = "F",
	TextColor3 = Color3.new(1, 1, 1),
	Font = Enum.Font.GothamBold,
	TextSize = 14,
	Parent = logo,
})
new("TextLabel", {
	Position = UDim2.fromOffset(50, 0),
	Size = UDim2.new(0, 240, 1, 0),
	BackgroundTransparency = 1,
	Text = "FLY HUB",
	TextColor3 = Theme.Text,
	Font = Enum.Font.GothamBold,
	TextSize = 15,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = titleBar,
})
new("Frame", {
	Position = UDim2.new(0, 0, 1, -1),
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = Theme.Stroke,
	BackgroundTransparency = 0.4,
	BorderSizePixel = 0,
	Parent = titleBar,
})

local function makeControl(text, xOffset, hoverColor)
	local button = new("TextButton", {
		Size = UDim2.fromOffset(28, 28),
		Position = UDim2.new(1, xOffset, 0.5, -14),
		BackgroundColor3 = Theme.Panel,
		BorderSizePixel = 0,
		Text = text,
		TextColor3 = Theme.Muted,
		Font = Enum.Font.GothamBold,
		TextSize = 15,
		AutoButtonColor = false,
		Parent = titleBar,
	})
	round(button, 8)
	button.MouseEnter:Connect(function()
		button.BackgroundColor3 = Theme.Card
		button.TextColor3 = hoverColor
	end)
	button.MouseLeave:Connect(function()
		button.BackgroundColor3 = Theme.Panel
		button.TextColor3 = Theme.Muted
	end)
	return button
end

local minimizeButton = makeControl("–", -78, Theme.Text)
local closeButton = makeControl("×", -44, Theme.Danger)

local body = new("Frame", {
	Name = "Body",
	Position = UDim2.fromOffset(0, TITLE_HEIGHT),
	Size = UDim2.new(1, 0, 1, -TITLE_HEIGHT),
	BackgroundTransparency = 1,
	Parent = window,
})

local sidebar = new("Frame", {
	Name = "Sidebar",
	Position = UDim2.fromOffset(12, 12),
	Size = UDim2.new(0, 140, 1, -24),
	BackgroundColor3 = Theme.Panel,
	BorderSizePixel = 0,
	Parent = body,
})
round(sidebar, 10)
pad(sidebar, 8)
new("UIListLayout", {
	Padding = UDim.new(0, 4),
	SortOrder = Enum.SortOrder.LayoutOrder,
	Parent = sidebar,
})

local content = new("Frame", {
	Name = "Content",
	Position = UDim2.fromOffset(164, 12),
	Size = UDim2.new(1, -176, 1, -24),
	BackgroundTransparency = 1,
	Parent = body,
})

local tabViews = {}

for index, mode in ipairs(Modes) do
	local tab = new("TextButton", {
		Name = mode.name,
		LayoutOrder = index,
		Size = UDim2.new(1, 0, 0, 38),
		BackgroundColor3 = Theme.Card,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Text = "",
		AutoButtonColor = false,
		Parent = sidebar,
	})
	round(tab, 8)
	local dot = new("Frame", {
		Size = UDim2.fromOffset(6, 6),
		Position = UDim2.new(0, 11, 0.5, -3),
		BackgroundColor3 = Theme.Muted,
		BorderSizePixel = 0,
		Parent = tab,
	})
	round(dot, 3)
	local label = new("TextLabel", {
		Position = UDim2.fromOffset(25, 0),
		Size = UDim2.new(1, -30, 1, 0),
		BackgroundTransparency = 1,
		Text = mode.name,
		TextColor3 = Theme.Muted,
		Font = Enum.Font.Gotham,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = tab,
	})
	tab.MouseEnter:Connect(function()
		tab.BackgroundTransparency = (Hub.selected == mode) and 0 or 0.55
		label.TextColor3 = Theme.Text
	end)
	tab.MouseLeave:Connect(function()
		refreshUI()
	end)
	tab.MouseButton1Click:Connect(function()
		Hub.selected = mode
		refreshUI()
	end)
	tabViews[mode] = { button = tab, dot = dot, label = label }
end

local modeName = new("TextLabel", {
	Size = UDim2.new(0, 220, 0, 24),
	BackgroundTransparency = 1,
	Text = "",
	TextColor3 = Theme.Text,
	Font = Enum.Font.GothamBold,
	TextSize = 20,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = content,
})

local modeTag = new("TextLabel", {
	Position = UDim2.fromOffset(0, 27),
	Size = UDim2.new(1, 0, 0, 14),
	BackgroundTransparency = 1,
	Text = "",
	TextColor3 = Theme.AccentSoft,
	Font = Enum.Font.GothamBold,
	TextSize = 10,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = content,
})

local statusPill = new("Frame", {
	AnchorPoint = Vector2.new(1, 0),
	Position = UDim2.new(1, 0, 0, 2),
	Size = UDim2.fromOffset(128, 22),
	BackgroundColor3 = Theme.Card,
	BorderSizePixel = 0,
	Parent = content,
})
round(statusPill, 11)
local statusLabel = new("TextLabel", {
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	Text = "IDLE",
	TextColor3 = Theme.Muted,
	Font = Enum.Font.GothamBold,
	TextSize = 10,
	Parent = statusPill,
})

local modeSummary = new("TextLabel", {
	Position = UDim2.fromOffset(0, 46),
	Size = UDim2.new(1, 0, 0, 40),
	BackgroundTransparency = 1,
	Text = "",
	TextColor3 = Theme.Muted,
	Font = Enum.Font.Gotham,
	TextSize = 13,
	TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextYAlignment = Enum.TextYAlignment.Top,
	Parent = content,
})

local toggleBase = Theme.Accent

local toggleButton = new("TextButton", {
	Position = UDim2.fromOffset(0, 94),
	Size = UDim2.new(1, 0, 0, 48),
	BackgroundColor3 = Theme.Accent,
	BorderSizePixel = 0,
	Text = "ACTIVATE FLIGHT  ·  F",
	TextColor3 = Color3.new(1, 1, 1),
	Font = Enum.Font.GothamBold,
	TextSize = 15,
	AutoButtonColor = false,
	Parent = content,
})
round(toggleButton, 10)
toggleButton.MouseEnter:Connect(function()
	toggleButton.BackgroundColor3 = toggleBase:Lerp(Color3.new(1, 1, 1), 0.12)
end)
toggleButton.MouseLeave:Connect(function()
	toggleButton.BackgroundColor3 = toggleBase
end)
toggleButton.MouseButton1Click:Connect(function()
	toggleMode(Hub.selected)
end)

local function createSlider(parent, layoutOrder, title, min, max, value, formatValue, onChange)
	local row = new("Frame", {
		Size = UDim2.new(1, 0, 0, 36),
		BackgroundTransparency = 1,
		LayoutOrder = layoutOrder,
		Parent = parent,
	})
	new("TextLabel", {
		Size = UDim2.new(0, 160, 0, 16),
		BackgroundTransparency = 1,
		Text = title,
		TextColor3 = Theme.Text,
		Font = Enum.Font.Gotham,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = row,
	})
	local valueLabel = new("TextLabel", {
		AnchorPoint = Vector2.new(1, 0),
		Position = UDim2.new(1, 0, 0, 0),
		Size = UDim2.new(0, 140, 0, 16),
		BackgroundTransparency = 1,
		Text = formatValue(value),
		TextColor3 = Theme.Muted,
		Font = Enum.Font.Gotham,
		TextSize = 12,
		TextXAlignment = Enum.TextXAlignment.Right,
		Parent = row,
	})
	local track = new("Frame", {
		Position = UDim2.fromOffset(0, 24),
		Size = UDim2.new(1, 0, 0, 8),
		BackgroundColor3 = Theme.Stroke,
		BorderSizePixel = 0,
		Active = true,
		Parent = row,
	})
	round(track, 4)
	local fill = new("Frame", {
		Size = UDim2.fromScale(0, 1),
		BackgroundColor3 = Theme.Accent,
		BorderSizePixel = 0,
		Parent = track,
	})
	round(fill, 4)
	local knob = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0, 0.5),
		Size = UDim2.fromOffset(14, 14),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		Parent = track,
	})
	round(knob, 7)

	local function apply(alpha)
		alpha = math.clamp(alpha, 0, 1)
		local newValue = math.floor(min + (max - min) * alpha + 0.5)
		fill.Size = UDim2.fromScale(alpha, 1)
		knob.Position = UDim2.fromScale(alpha, 0.5)
		valueLabel.Text = formatValue(newValue)
		onChange(newValue)
	end

	local function setFromX(x)
		local left = track.AbsolutePosition.X
		local width = math.max(track.AbsoluteSize.X, 1)
		apply((x - left) / width)
	end

	local dragging = false
	track.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			setFromX(input.Position.X)
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)
	holdConnection(UserInputService.InputChanged:Connect(function(input)
		if not dragging then
			return
		end
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			setFromX(input.Position.X)
		end
	end))
	holdConnection(UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end))

	apply((value - min) / (max - min))
	return row
end

local settingsBox = new("Frame", {
	Position = UDim2.fromOffset(0, 160),
	Size = UDim2.new(1, 0, 0, 98),
	BackgroundColor3 = Theme.Panel,
	BorderSizePixel = 0,
	Parent = content,
})
round(settingsBox, 10)
pad(settingsBox, 10, 12, 10, 12)
new("UIListLayout", {
	Padding = UDim.new(0, 6),
	SortOrder = Enum.SortOrder.LayoutOrder,
	Parent = settingsBox,
})

createSlider(settingsBox, 1, "Speed", 5, 400, Settings.Speed, function(v)
	return v .. " studs/s"
end, function(v)
	Settings.Speed = v
end)

createSlider(settingsBox, 2, "Vertical speed", 5, 300, Settings.VerticalSpeed, function(v)
	return v .. " studs/s"
end, function(v)
	Settings.VerticalSpeed = v
end)

new("TextLabel", {
	Position = UDim2.fromOffset(0, 276),
	Size = UDim2.new(1, 0, 0, 18),
	BackgroundTransparency = 1,
	Text = "WASD move  ·  Space up  ·  Ctrl / Shift down  ·  F toggle",
	TextColor3 = Theme.Muted,
	Font = Enum.Font.Gotham,
	TextSize = 11,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = content,
})

local mobileButton
if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
	mobileButton = new("TextButton", {
		Name = "MobileToggle",
		Size = UDim2.fromOffset(58, 58),
		Position = UDim2.new(1, -78, 1, -78),
		BackgroundColor3 = Theme.Accent,
		BorderSizePixel = 0,
		Text = "FLY",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 12,
		AutoButtonColor = false,
		Parent = gui,
	})
	round(mobileButton, 29)
	outline(mobileButton, Color3.new(1, 1, 1), 1, 0.75)
	mobileButton.MouseButton1Click:Connect(function()
		toggleMode(Hub.selected)
	end)
end

refreshUI = function()
	for mode, view in pairs(tabViews) do
		local selected = Hub.selected == mode
		view.button.BackgroundColor3 = Theme.Card
		view.button.BackgroundTransparency = selected and 0 or 1
		view.label.TextColor3 = selected and Theme.Text or Theme.Muted
		if mode.active then
			view.dot.BackgroundColor3 = Theme.Success
		elseif selected then
			view.dot.BackgroundColor3 = Theme.Accent
		else
			view.dot.BackgroundColor3 = Theme.Stroke
		end
	end

	local mode = Hub.selected
	modeName.Text = mode.name
	modeTag.Text = mode.tag
	modeSummary.Text = mode.summary

	if mode.active then
		toggleBase = Theme.Danger
		toggleButton.Text = "DEACTIVATE FLIGHT  ·  F"
	else
		toggleBase = Theme.Accent
		toggleButton.Text = "ACTIVATE FLIGHT  ·  F"
	end
	toggleButton.BackgroundColor3 = toggleBase

	if Hub.active then
		statusPill.BackgroundColor3 = Theme.SuccessBg
		statusLabel.TextColor3 = Theme.Success
		statusLabel.Text = "ACTIVE · " .. Hub.active.name:upper()
	else
		statusPill.BackgroundColor3 = Theme.Card
		statusLabel.TextColor3 = Theme.Muted
		statusLabel.Text = "IDLE"
	end

	if mobileButton then
		mobileButton.BackgroundColor3 = Hub.active and Theme.Danger or Theme.Accent
	end
end

local draggingWindow = false
local dragStart, dragOrigin

titleBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingWindow = true
		dragStart = input.Position
		dragOrigin = window.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				draggingWindow = false
			end
		end)
	end
end)

holdConnection(UserInputService.InputChanged:Connect(function(input)
	if not draggingWindow then
		return
	end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		local delta = input.Position - dragStart
		window.Position = UDim2.new(
			dragOrigin.X.Scale,
			dragOrigin.X.Offset + delta.X,
			dragOrigin.Y.Scale,
			dragOrigin.Y.Offset + delta.Y
		)
	end
end))

local minimized = false

minimizeButton.MouseButton1Click:Connect(function()
	minimized = not minimized
	body.Visible = not minimized
	TweenService:Create(window, TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Size = UDim2.fromOffset(WINDOW_WIDTH, minimized and TITLE_HEIGHT or WINDOW_HEIGHT),
	}):Play()
end)

closeButton.MouseButton1Click:Connect(function()
	shutdown()
end)

holdConnection(UserInputService.InputBegan:Connect(function(input)
	if input.UserInputType ~= Enum.UserInputType.Keyboard then
		return
	end
	if input.KeyCode == Enum.KeyCode.F then
		if UserInputService:GetFocusedTextBox() then
			return
		end
		toggleMode(Hub.selected)
	end
end))

holdConnection(RunService.RenderStepped:Connect(function(dt)
	local mode = Hub.active
	if not mode then
		return
	end
	local ok, err = pcall(mode.Step, mode, math.min(dt, 0.1))
	if not ok then
		warn("FlyHub: " .. mode.name .. " step failed: " .. tostring(err))
		stopActive()
	end
end))

shutdown = function()
	stopActive()
	dropConnections()
	gui:Destroy()
end

refreshUI()

return Hub
