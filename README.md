-- ==============================================================================
-- 🦖 TAKESA HUB // WATER WALK (+2 STUDS) + PLAYER ESP + SAFE ANTI-WARP (FIXED)
-- ==============================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer

local UI_NAME = "TakesaHub_SafeAntiWarpUI_v2"

local function getGuiParent()
	if typeof(gethui) == "function" then
		local ok, res = pcall(gethui)
		if ok and res then return res end
	end
	local okCore = pcall(function()
		local f = Instance.new("Folder")
		f.Parent = CoreGui
		f:Destroy()
	end)
	if okCore then return CoreGui end
	local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui", 10)
	return pg
end

local guiParent = getGuiParent()
if not guiParent then return end

for _, target in ipairs({ guiParent, CoreGui, LocalPlayer:FindFirstChild("PlayerGui") }) do
	if target then
		local old = target:FindFirstChild(UI_NAME)
		if old then pcall(function() old:Destroy() end) end
	end
end

local Config = {
	WaterWalk = true,
	LockSwimOff = true,
	PlateOffsetY = 2.0,
	PlateSize = 16,

	PlayerESP = true,

	AntiWarpLock = false,
	WarpTolerance = 18,
	WarpCooldown = 0.35,
}

-- 🌊 เดินบนน้ำห่างจากผิวน้ำ 2 สตั๊ด
local waterPlate = Instance.new("Part")
waterPlate.Name = "TakesaWaterPlate_2Studs"
waterPlate.Anchored = true
waterPlate.CanCollide = false
waterPlate.Transparency = 1
waterPlate.Size = Vector3.new(Config.PlateSize, 1, Config.PlateSize)
pcall(function()
	waterPlate.Parent = Workspace
end)

local function getChar() return LocalPlayer.Character end
local function getHum(c) return c and c:FindFirstChildOfClass("Humanoid") end
local function getRoot(c) return c and (c:FindFirstChild("HumanoidRootPart") or c:FindFirstChildWhichIsA("BasePart")) end

local function isWaterPart(part)
	if not part or not part:IsA("BasePart") then return false end
	if part == waterPlate then return false end
	if part.Material == Enum.Material.Water then return true end

	local name = string.lower(part.Name)
	if string.find(name, "water", 1, true)
		or string.find(name, "lake", 1, true)
		or string.find(name, "river", 1, true)
		or string.find(name, "pond", 1, true)
		or string.find(name, "ocean", 1, true)
		or string.find(name, "sea", 1, true)
		or string.find(name, "liquid", 1, true)
		or string.find(name, "pool", 1, true)
	then
		return true
	end

	if not part.CanCollide and part.Transparency >= 0.35 and part.Transparency < 0.98 then
		local col = part.Color
		if col.B > col.R + 0.15 and (part.Size.X > 12 and part.Size.Z > 12) then
			return true
		end
	end
	return false
end

local function findAnyWaterSurfaceY(pos)
	local char = getChar()
	local bestY = nil

	local offsets = {
		Vector3.new(0, 0, 0),
		Vector3.new(2.5, 0, 0),
		Vector3.new(-2.5, 0, 0),
		Vector3.new(0, 0, 2.5),
		Vector3.new(0, 0, -2.5),
	}

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = char and { char, waterPlate } or { waterPlate }

	for _, off in ipairs(offsets) do
		local okRay, res = pcall(function()
			return Workspace:Raycast(pos + off + Vector3.new(0, 14, 0), Vector3.new(0, -40, 0), params)
		end)
		if okRay and res and res.Instance and isWaterPart(res.Instance) then
			if not bestY or res.Position.Y > bestY then
				bestY = res.Position.Y
			end
		end
	end

	if not bestY and Workspace.Terrain then
		for dy = 8, -16, -2 do
			local probe = Vector3.new(pos.X, pos.Y + dy, pos.Z)
			local ok, mats = pcall(function()
				local reg = Region3.new(probe - Vector3.new(6, 2, 6), probe + Vector3.new(6, 2, 6)):ExpandToGrid(4)
				return Workspace.Terrain:ReadVoxels(reg, 4)
			end)
			if ok and mats then
				local sx, sy, sz = mats.Size.X, mats.Size.Y, mats.Size.Z
				local found = false
				for x = 1, sx do
					for y = 1, sy do
						for z = 1, sz do
							if mats[x][y][z] == Enum.Material.Water then
								found = true
								break
							end
						end
						if found then break end
					end
					if found then break end
				end
				if found then
					bestY = probe.Y + 2
					break
				end
			end
		end
	end

	return bestY
end

local function updateWaterWalk()
	if not waterPlate or not waterPlate.Parent then return end
	if not Config.WaterWalk then
		waterPlate.CanCollide = false
		return
	end
	local char = getChar()
	local hum = getHum(char)
	local root = getRoot(char)
	if not (char and hum and root) or hum.Health <= 0 then
		waterPlate.CanCollide = false
		return
	end

	local waterY = findAnyWaterSurfaceY(root.Position)
	if waterY then
		local plateY = waterY + Config.PlateOffsetY
		if root.Position.Y >= plateY - 6 then
			waterPlate.Size = Vector3.new(Config.PlateSize, 1, Config.PlateSize)
			waterPlate.CFrame = CFrame.new(root.Position.X, plateY, root.Position.Z)
			waterPlate.CanCollide = true

			if Config.LockSwimOff then
				pcall(function()
					hum:SetStateEnabled(Enum.HumanoidStateType.Swimming, false)
					if hum:GetState() == Enum.HumanoidStateType.Swimming then
						hum:ChangeState(Enum.HumanoidStateType.Running)
					end
				end)
			end
			return
		end
	end

	waterPlate.CanCollide = false
	if Config.LockSwimOff then
		pcall(function()
			hum:SetStateEnabled(Enum.HumanoidStateType.Swimming, true)
		end)
	end
end

-- 🏷️ มองทะลุผู้เล่น + ชื่อ/ระยะ
local espHighlights = {}
local espBillboards = {}

local function clearPlayerESP()
	for plr, hl in pairs(espHighlights) do
		if hl and hl.Parent then pcall(function() hl:Destroy() end) end
		espHighlights[plr] = nil
	end
	for plr, bb in pairs(espBillboards) do
		if bb and bb.Parent then pcall(function() bb:Destroy() end) end
		espBillboards[plr] = nil
	end
end

local function updatePlayerESP()
	if not Config.PlayerESP then
		clearPlayerESP()
		return
	end

	local myChar = getChar()
	local myRoot = getRoot(myChar)
	local active = {}

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local char = plr.Character
			local head = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
			if head and head:IsA("BasePart") then
				active[plr] = true

				local hl = espHighlights[plr]
				if not hl or hl.Adornee ~= char then
					if hl then pcall(function() hl:Destroy() end) end
					local okHl, newHl = pcall(function()
						local h = Instance.new("Highlight")
						h.Name = "TakesaESP_Highlight"
						h.Adornee = char
						h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
						h.FillColor = Color3.fromRGB(255, 90, 90)
						h.FillTransparency = 0.65
						h.OutlineColor = Color3.fromRGB(255, 235, 110)
						h.OutlineTransparency = 0.05
						h.Parent = guiParent
						return h
					end)
					if okHl then espHighlights[plr] = newHl end
				end

				local bb = espBillboards[plr]
				if not bb or bb.Adornee ~= head then
					if bb then pcall(function() bb:Destroy() end) end
					local okBb, newBb = pcall(function()
						local b = Instance.new("BillboardGui")
						b.Name = "TakesaESP_NameTag"
						b.Adornee = head
						b.AlwaysOnTop = true
						b.Size = UDim2.new(0, 180, 0, 36)
						b.StudsOffset = Vector3.new(0, 2.8, 0)
						b.Parent = guiParent

						local lbl = Instance.new("TextLabel")
						lbl.Name = "Label"
						lbl.Size = UDim2.new(1, 0, 1, 0)
						lbl.BackgroundTransparency = 0.45
						lbl.BackgroundColor3 = Color3.fromRGB(15, 20, 30)
						lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
						lbl.TextStrokeTransparency = 0.2
						lbl.Font = Enum.Font.GothamBold
						lbl.TextSize = 11
						lbl.TextWrapped = true
						lbl.Parent = b
						Instance.new("UICorner", lbl).CornerRadius = UDim.new(0, 6)
						return b
					end)
					if okBb then espBillboards[plr] = newBb end
				end

				local lbl = bb and bb:FindFirstChild("Label")
				if lbl then
					local distText = ""
					if myRoot then
						distText = string.format(" [%.0fm]", (head.Position - myRoot.Position).Magnitude)
					end
					local nameText = (plr.DisplayName == plr.Name)
						and plr.Name
						or (plr.DisplayName .. " (@" .. plr.Name .. ")")
					lbl.Text = nameText .. distText
				end
			end
		end
	end

	for plr in pairs(espHighlights) do
		if not active[plr] then
			if espHighlights[plr] then pcall(function() espHighlights[plr]:Destroy() end) espHighlights[plr] = nil end
			if espBillboards[plr] then pcall(function() espBillboards[plr]:Destroy() end) espBillboards[plr] = nil end
		end
	end
end

Players.PlayerRemoving:Connect(function(plr)
	if espHighlights[plr] then pcall(function() espHighlights[plr]:Destroy() end) espHighlights[plr] = nil end
	if espBillboards[plr] then pcall(function() espBillboards[plr]:Destroy() end) espBillboards[plr] = nil end
end)

-- 🛡️ กันวาร์ปแบบปลอดภัย
local lockedAnchorCFrame = nil
local lastWarpFix = 0

local function setAnchorHere()
	local char = getChar()
	local root = getRoot(char)
	if root then
		lockedAnchorCFrame = root.CFrame
	end
end

local function updateAntiWarp()
	if not Config.AntiWarpLock then return end
	local now = os.clock()
	if (now - lastWarpFix) < Config.WarpCooldown then return end

	local char = getChar()
	local hum = getHum(char)
	local root = getRoot(char)
	if not (char and hum and root) or hum.Health <= 0 then return end

	if not lockedAnchorCFrame then
		lockedAnchorCFrame = root.CFrame
		return
	end

	local dist = (root.Position - lockedAnchorCFrame.Position).Magnitude
	if dist > Config.WarpTolerance then
		lastWarpFix = now
		pcall(function()
			root.CFrame = lockedAnchorCFrame
		end)
	end
end

-- 🎨 UI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = UI_NAME
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = guiParent

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 310, 0, 296)
mainFrame.Position = UDim2.new(0.03, 0, 0.14, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(18, 24, 34)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)

local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 34)
header.BackgroundColor3 = Color3.fromRGB(28, 128, 210)
header.BorderSizePixel = 0
header.Parent = mainFrame
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 10)

local titleLbl = Instance.new("TextLabel")
titleLbl.Size = UDim2.new(1, -40, 1, 0)
titleLbl.Position = UDim2.new(0, 10, 0, 0)
titleLbl.BackgroundTransparency = 1
titleLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLbl.TextSize = 11
titleLbl.Font = Enum.Font.GothamBold
titleLbl.TextXAlignment = Enum.TextXAlignment.Left
titleLbl.Text = "🦖 TAKESA HUB // น้ำ +2 • ชื่อ ESP • กันวาร์ป"
titleLbl.Parent = header

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 26, 0, 22)
minBtn.Position = UDim2.new(1, -32, 0.5, -11)
minBtn.BackgroundColor3 = Color3.fromRGB(18, 80, 138)
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.TextSize = 14
minBtn.Font = Enum.Font.GothamBold
minBtn.Text = "-"
minBtn.Parent = header
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

local openBtn = Instance.new("TextButton")
openBtn.Size = UDim2.new(0, 140, 0, 32)
openBtn.Position = UDim2.new(0.03, 0, 0.14, 0)
openBtn.BackgroundColor3 = Color3.fromRGB(28, 128, 210)
openBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
openBtn.TextSize = 11
openBtn.Font = Enum.Font.GothamBold
openBtn.Text = "🦖 TAKESA HUB"
openBtn.Visible = false
openBtn.Active = true
openBtn.Draggable = true
openBtn.Parent = screenGui
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(0, 8)

local body = Instance.new("Frame")
body.Size = UDim2.new(1, -16, 1, -44)
body.Position = UDim2.new(0, 8, 0, 40)
body.BackgroundTransparency = 1
body.Parent = mainFrame

local function makeToggle(text, yPos, initial, cb)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 34)
	btn.Position = UDim2.new(0, 0, 0, yPos)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 10
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Parent = body
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

	local state = initial
	local function refresh()
		btn.BackgroundColor3 = state and Color3.fromRGB(38, 165, 105) or Color3.fromRGB(55, 68, 88)
		btn.Text = text .. (state and " [เปิด]" or " [ปิด]")
	end
	refresh()

	btn.MouseButton1Click:Connect(function()
		state = not state
		refresh()
		cb(state)
	end)
	return btn, function(s) state = s refresh() end
end

makeToggle("🌊 เดินบนน้ำ (ห่าง 2 สตั๊ด)", 0, Config.WaterWalk, function(v)
	Config.WaterWalk = v
	if not v then waterPlate.CanCollide = false end
end)

makeToggle("🏷️ มองทะลุผู้เล่น + ชื่อ/ระยะ", 40, Config.PlayerESP, function(v)
	Config.PlayerESP = v
	if not v then clearPlayerESP() end
end)

local _, setWarpBtnState = makeToggle("🛡️ กันวาร์ป (ปลอดภัย ไม่ค้าง)", 80, Config.AntiWarpLock, function(v)
	Config.AntiWarpLock = v
	if v then
		setAnchorHere()
	else
		lockedAnchorCFrame = nil
	end
end)

local reAnchorBtn = Instance.new("TextButton")
reAnchorBtn.Size = UDim2.new(1, 0, 0, 32)
reAnchorBtn.Position = UDim2.new(0, 0, 0, 120)
reAnchorBtn.Font = Enum.Font.GothamBold
reAnchorBtn.TextSize = 10
reAnchorBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
reAnchorBtn.BackgroundColor3 = Color3.fromRGB(165, 105, 30)
reAnchorBtn.Text = "📌 อัปเดตจุดล็อกกันวาร์ปเป็นที่ยืนปัจจุบัน"
reAnchorBtn.Parent = body
Instance.new("UICorner", reAnchorBtn).CornerRadius = UDim.new(0, 7)

reAnchorBtn.MouseButton1Click:Connect(function()
	setAnchorHere()
	Config.AntiWarpLock = true
	setWarpBtnState(true)
end)

local infoLbl = Instance.new("TextLabel")
infoLbl.Size = UDim2.new(1, 0, 0, 72)
infoLbl.Position = UDim2.new(0, 0, 0, 160)
infoLbl.BackgroundColor3 = Color3.fromRGB(14, 19, 28)
infoLbl.TextColor3 = Color3.fromRGB(175, 195, 220)
infoLbl.TextSize = 9
infoLbl.TextWrapped = true
infoLbl.Font = Enum.Font.Gotham
infoLbl.Text = "แก้จุดค้างตอนโหลด UI แล้ว • หากยังรันไม่ขึ้นให้ดู Console ของตัวรันว่าฟ้องบรรทัดไหน"
infoLbl.Parent = body
Instance.new("UICorner", infoLbl).CornerRadius = UDim.new(0, 7)

minBtn.MouseButton1Click:Connect(function()
	mainFrame.Visible = false
	openBtn.Visible = true
end)

openBtn.MouseButton1Click:Connect(function()
	mainFrame.Visible = true
	openBtn.Visible = false
end)

RunService.Stepped:Connect(function()
	pcall(updateWaterWalk)
	pcall(updateAntiWarp)
end)

local lastEsp = 0
RunService.RenderStepped:Connect(function()
	if os.clock() - lastEsp >= 0.15 then
		lastEsp = os.clock()
		pcall(updatePlayerESP)
	end
end)

LocalPlayer.CharacterAdded:Connect(function()
	waterPlate.CanCollide = false
	lockedAnchorCFrame = nil
	setWarpBtnState(false)
	Config.AntiWarpLock = false
	if screenGui.Parent ~= guiParent then
		screenGui.Parent = guiParent
	end
end)
