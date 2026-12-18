
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local enabled = false
local originalValues = {}

-- Interface
local gui = Instance.new("ScreenGui")
gui.Name = "InstantInteractUI"
gui.ResetOnSpawn = false

local success = pcall(function()
    gui.Parent = CoreGui
end)

if not success then
    gui.Parent = player:WaitForChild("PlayerGui")
end

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 115)
frame.Position = UDim2.new(0.5, -110, 0.5, -57)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
frame.BorderSizePixel = 0
frame.Parent = gui

Instance.new("UICorner", frame).CornerRadius =
    UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundTransparency = 1
title.Text = "INSTANT INTERACT"
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.Parent = frame

local button = Instance.new("TextButton")
button.Size = UDim2.new(0.85, 0, 0, 40)
button.Position = UDim2.new(0.075, 0, 0, 55)
button.BackgroundColor3 = Color3.fromRGB(170, 45, 45)
button.Text = "OFF"
button.TextColor3 = Color3.new(1, 1, 1)
button.Font = Enum.Font.GothamBold
button.TextSize = 14
button.Parent = frame

Instance.new("UICorner", button).CornerRadius =
    UDim.new(0, 7)

-- Controle dos prompts
local function updatePrompt(prompt)
    if not prompt:IsA("ProximityPrompt") then
        return
    end

    if originalValues[prompt] == nil then
        originalValues[prompt] = prompt.HoldDuration
    end

    if enabled then
        prompt.HoldDuration = 0
    else
        prompt.HoldDuration = originalValues[prompt]
    end
end

local function scan()
    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("ProximityPrompt") then
            updatePrompt(object)
        end
    end
end

button.MouseButton1Click:Connect(function()
    enabled = not enabled

    button.Text = enabled and "ON" or "OFF"

    button.BackgroundColor3 = enabled
        and Color3.fromRGB(35, 170, 85)
        or Color3.fromRGB(170, 45, 45)

    scan()
end)

Workspace.DescendantAdded:Connect(function(object)
    if object:IsA("ProximityPrompt") then
        task.wait(0.1)
        updatePrompt(object)
    end
end)

scan()
