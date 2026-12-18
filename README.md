
local Players = game:GetService("Players")
local ProximityPromptService = game:GetService("ProximityPromptService")

local player = Players.LocalPlayer

local enabled = false

-- Interface
local gui = Instance.new("ScreenGui")
gui.Name = "InstantInteract"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(220, 110)
frame.Position = UDim2.new(0.5, -110, 0.5, -55)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
frame.BorderSizePixel = 0
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundTransparency = 1
title.Text = "INSTANT INTERACT"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 15
title.Font = Enum.Font.GothamBold
title.Parent = frame

local button = Instance.new("TextButton")
button.Size = UDim2.new(0.8, 0, 0, 38)
button.Position = UDim2.new(0.1, 0, 0, 55)
button.BackgroundColor3 = Color3.fromRGB(170, 45, 45)
button.Text = "DESATIVADO"
button.TextColor3 = Color3.new(1, 1, 1)
button.TextSize = 14
button.Font = Enum.Font.GothamBold
button.Parent = frame

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 7)
buttonCorner.Parent = button

-- Controle
local function UpdatePrompts()
    for _, prompt in ipairs(
        workspace:GetDescendants()
    ) do
        if prompt:IsA("ProximityPrompt") then
            prompt.HoldDuration = enabled and 0 or prompt:GetAttribute("OriginalHoldDuration") or prompt.HoldDuration
        end
    end
end

for _, prompt in ipairs(workspace:GetDescendants()) do
    if prompt:IsA("ProximityPrompt") then
        if prompt:GetAttribute("OriginalHoldDuration") == nil then
            prompt:SetAttribute(
                "OriginalHoldDuration",
                prompt.HoldDuration
            )
        end
    end
end

button.MouseButton1Click:Connect(function()
    enabled = not enabled

    button.Text = enabled and "ATIVADO" or "DESATIVADO"

    button.BackgroundColor3 = enabled
        and Color3.fromRGB(35, 170, 85)
        or Color3.fromRGB(170, 45, 45)

    UpdatePrompts()
end)

workspace.DescendantAdded:Connect(function(object)
    if object:IsA("ProximityPrompt") then
        task.wait()

        if object:GetAttribute("OriginalHoldDuration") == nil then
            object:SetAttribute(
                "OriginalHoldDuration",
                object.HoldDuration
            )
        end

        if enabled then
            object.HoldDuration = 0
        end
    end
end)
