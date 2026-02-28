local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local RS = game:GetService("ReplicatedStorage")

local ROLLSKIN = RS:WaitForChild("Remotes"):WaitForChild("RollSkin")

if CoreGui:FindFirstChild("BC9_Main") then CoreGui.BC9_Main:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BC9_Main"
ScreenGui.Parent = CoreGui

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 300, 0, 115)
Main.Position = UDim2.new(0.5, -150, 0.5, -55)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Main.BorderSizePixel = 0
Main.Active = true
Main.ClipsDescendants = true
Main.Parent = ScreenGui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 6)
local UIStroke = Instance.new("UIStroke", Main)
UIStroke.Color = Color3.fromRGB(255, 255, 255)
UIStroke.Thickness = 1

local Header = Instance.new("TextButton")
Header.Size = UDim2.new(1, 0, 0, 35)
Header.BackgroundTransparency = 1
Header.Text = "  BC9 HUB"
Header.TextColor3 = Color3.fromRGB(255, 255, 255)
Header.Font = Enum.Font.GothamBold
Header.TextSize = 13
Header.TextXAlignment = Enum.TextXAlignment.Left
Header.Parent = Main

local SubText = Instance.new("TextLabel")
SubText.Size = UDim2.new(0, 100, 0, 35)
SubText.Position = UDim2.new(1, -110, 0, 0)
SubText.BackgroundTransparency = 1
SubText.Text = "[Click to Toggle]"
SubText.TextColor3 = Color3.fromRGB(150, 150, 150)
SubText.Font = Enum.Font.Gotham
SubText.TextSize = 10
SubText.TextXAlignment = Enum.TextXAlignment.Right
SubText.Parent = Header

local ActionBtn = Instance.new("TextButton")
ActionBtn.Size = UDim2.new(1, -20, 0, 50)
ActionBtn.Position = UDim2.new(0, 10, 0, 50)
ActionBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
ActionBtn.Text = "INF MONEY"
ActionBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ActionBtn.Font = Enum.Font.GothamMedium
ActionBtn.TextSize = 13
ActionBtn.AutoButtonColor = false
ActionBtn.Parent = Main
Instance.new("UICorner", ActionBtn)

-- Minimize Logic
local minimized = false
Header.MouseButton1Click:Connect(function()
	minimized = not minimized
	local targetSize = minimized and UDim2.new(0, 300, 0, 35) or UDim2.new(0, 300, 0, 115)
	TweenService:Create(Main, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {Size = targetSize}):Play()
end)

-- Dragging Logic
local dragging, dragInput, dragStart, startPos
Main.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = Main.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then dragging = false end
		end)
	end
end)

Main.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		local delta = input.Position - dragStart
		Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- Exploit Execution
local cooldown = false
ActionBtn.MouseButton1Click:Connect(function()
	if cooldown then return end
	cooldown = true
	
	ROLLSKIN:FireServer(0, -9000000000)
	
	ActionBtn.Text = "INF MONEY : DONE"
	
	task.wait(3)
	
	ActionBtn.Text = "INF MONEY"
	cooldown = false
end)
