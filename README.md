
--[[
    AERO HUB | ROUBE UM BRASIL
    Roblox Studio - LocalScript
    Interface de testes para seu próprio jogo
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer

local Config = {
    Speed = 40,
    JumpPower = 50,
    SpeedEnabled = false,
    InfiniteJump = false,
    Noclip = false,
    MenuOpen = true
}

local Character, Humanoid

local function updateCharacter(char)
    Character = char
    Humanoid = char:WaitForChild("Humanoid")
end

if Player.Character then
    updateCharacter(Player.Character)
end

Player.CharacterAdded:Connect(updateCharacter)

-- THEME
local Theme = {
    Background = Color3.fromRGB(13, 14, 20),
    Sidebar = Color3.fromRGB(18, 19, 27),
    Card = Color3.fromRGB(25, 27, 38),
    Accent = Color3.fromRGB(145, 90, 255),
    Text = Color3.fromRGB(245, 245, 255),
    Muted = Color3.fromRGB(140, 145, 165),
    Green = Color3.fromRGB(65, 220, 145)
}

-- GUI
local Gui = Instance.new("ScreenGui")
Gui.Name = "AeroHub"
Gui.ResetOnSpawn = false
Gui.Parent = Player:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(650, 420)
Main.Position = UDim2.new(0.5, -325, 0.5, -210)
Main.BackgroundColor3 = Theme.Background
Main.BorderSizePixel = 0
Main.Parent = Gui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

local function create(class, props, parent)
    local obj = Instance.new(class)
    for key, value in pairs(props) do
        obj[key] = value
    end
    obj.Parent = parent
    return obj
end

-- HEADER
local Header = create("Frame", {
    Size = UDim2.new(1, 0, 0, 55),
    BackgroundColor3 = Theme.Sidebar,
    BorderSizePixel = 0
}, Main)

create("TextLabel", {
    Size = UDim2.new(0, 300, 1, 0),
    Position = UDim2.fromOffset(18, 0),
    BackgroundTransparency = 1,
    Text = "AERO HUB  /  ROUBe UM BRASIL",
    TextColor3 = Theme.Text,
    Font = Enum.Font.GothamBold,
    TextSize = 15,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

local Close = create("TextButton", {
    Size = UDim2.fromOffset(35, 35),
    Position = UDim2.new(1, -45, 0, 10),
    Text = "X",
    TextColor3 = Theme.Text,
    BackgroundColor3 = Color3.fromRGB(190, 55, 75),
    Font = Enum.Font.GothamBold,
    TextSize = 14
}, Header)

-- DRAG
local dragging = false
local dragStart, startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- SIDEBAR
local Sidebar = create("Frame", {
    Position = UDim2.fromOffset(0, 55),
    Size = UDim2.new(0, 155, 1, -55),
    BackgroundColor3 = Theme.Sidebar,
    BorderSizePixel = 0
}, Main)

local Content = create("Frame", {
    Position = UDim2.fromOffset(170, 70),
    Size = UDim2.new(1, -185, 1, -85),
    BackgroundTransparency = 1
}, Main)

local Pages = {}
local CurrentPage

local function createPage(name)
    local page = create("ScrollingFrame", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Theme.Accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        Visible = false
    }, Content)

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 10)
    layout.Parent = page

    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.fromOffset(0, layout.AbsoluteContentSize.Y + 10)
    end)

    Pages[name] = page
    return page
end

local function switchPage(name)
    for pageName, page in pairs(Pages) do
        page.Visible = pageName == name
    end
    CurrentPage = name
end

local function navButton(name, icon, index)
    local button = create("TextButton", {
        Size = UDim2.new(1, -16, 0, 38),
        Position = UDim2.fromOffset(8, 15 + (index - 1) * 45),
        BackgroundColor3 = Theme.Card,
        Text = icon .. "  " .. name,
        TextColor3 = Theme.Text,
        Font = Enum.Font.GothamMedium,
        TextSize = 12
    }, Sidebar)

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)
    button.MouseButton1Click:Connect(function()
        switchPage(name)
    end)
end

-- PAGES
local Movement = createPage("Movement")
local PlayerPage = createPage("Player")
local Interaction = createPage("Interaction")
local Visuals = createPage("Visuals")
local Settings = createPage("Settings")

navButton("Movement", "⚡", 1)
navButton("Player", "👤", 2)
navButton("Interaction", "⌨", 3)
navButton("Visuals", "◉", 4)
navButton("Settings", "⚙", 5)

-- COMPONENTS
local function section(parent, text)
    return create("TextLabel", {
        Size = UDim2.new(1, -5, 0, 30),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Accent,
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent)
end

local function toggle(parent, name, callback)
    local enabled = false

    local button = create("TextButton", {
        Size = UDim2.new(1, -5, 0, 42),
        BackgroundColor3 = Theme.Card,
        Text = "  " .. name .. "     [OFF]",
        TextColor3 = Theme.Text,
        Font = Enum.Font.GothamMedium,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent)

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        button.Text = "  " .. name .. (enabled and "     [ON]" or "     [OFF]")
        button.BackgroundColor3 = enabled and
            Color3.fromRGB(47, 40, 75) or Theme.Card

        callback(enabled)
    end)

    return button
end

local function slider(parent, name, minimum, maximum, default, callback)
    local value = default

    local holder = create("Frame", {
        Size = UDim2.new(1, -5, 0, 65),
        BackgroundColor3 = Theme.Card
    }, parent)

    Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 7)

    local label = create("TextLabel", {
        Size = UDim2.new(1, -20, 0, 25),
        Position = UDim2.fromOffset(10, 3),
        BackgroundTransparency = 1,
        Text = name .. ": " .. value,
        TextColor3 = Theme.Text,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left
    }, holder)

    local bar = create("TextButton", {
        Size = UDim2.new(1, -20, 0, 10),
        Position = UDim2.fromOffset(10, 40),
        BackgroundColor3 = Theme.Muted,
        Text = "",
        AutoButtonColor = false
    }, holder)

    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local fill = create("Frame", {
        Size = UDim2.new((value - minimum) / (maximum - minimum), 0, 1, 0),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0
    }, bar)

    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

    local function setValue(inputX)
        local percent = math.clamp(
            (inputX - bar.AbsolutePosition.X) / bar.AbsoluteSize.X,
            0, 1
        )

        value = math.floor(minimum + percent * (maximum - minimum))
        fill.Size = UDim2.new(percent, 0, 1, 0)
        label.Text = name .. ": " .. value
        callback(value)
    end

    bar.MouseButton1Down:Connect(function()
        setValue(UIS:GetMouseLocation().X)
    end)

    UIS.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            and UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
            and bar.Parent then
            -- Slider control is handled by its own click.
        end
    end)

    return holder
end

-- MOVEMENT
section(Movement, "MOVEMENT FEATURES")

toggle(Movement, "Speed Hack", function(state)
    Config.SpeedEnabled = state
    if Humanoid then
        Humanoid.WalkSpeed = state and Config.Speed or 16
    end
end)

slider(Movement, "Walk Speed", 16, 200, 40, function(value)
    Config.Speed = value
    if Config.SpeedEnabled and Humanoid then
        Humanoid.WalkSpeed = value
    end
end)

toggle(Movement, "Infinite Jump", function(state)
    Config.InfiniteJump = state
end)

toggle(Movement, "Noclip", function(state)
    Config.Noclip = state
end)

-- PLAYER
section(PlayerPage, "PLAYER SETTINGS")

slider(PlayerPage, "Jump Power", 20, 150, 50, function(value)
    Config.JumpPower = value
    if Humanoid then
        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = value
    end
end)

toggle(PlayerPage, "Restore Walk Speed", function(state)
    if state and Humanoid then
        Config.SpeedEnabled = false
        Humanoid.WalkSpeed = 16
    end
end)

-- INTERACTION
section(Interaction, "INTERACTION")

create("TextLabel", {
    Size = UDim2.new(1, -5, 0, 70),
    BackgroundColor3 = Theme.Card,
    Text = "Instant Interact\nAguardando integração com o sistema de interação do jogo.",
    TextColor3 = Theme.Muted,
    Font = Enum.Font.Gotham,
    TextSize = 12
}, Interaction)

-- VISUALS
section(Visuals, "VISUAL SETTINGS")

create("TextLabel", {
    Size = UDim2.new(1, -5, 0, 45),
    BackgroundColor3 = Theme.Card,
    Text = "Visual options for your own test environment.",
    TextColor3 = Theme.Muted,
    Font = Enum.Font.Gotham,
    TextSize = 12
}, Visuals)

-- SETTINGS
section(Settings, "CONFIGURATION")

toggle(Settings, "Hide Menu", function(state)
    Content.Visible = not state
    Sidebar.Visible = not state
end)

toggle(Settings, "Reset Movement", function(state)
    if state then
        Config.SpeedEnabled = false
        Config.InfiniteJump = false
        Config.Noclip = false
        Config.Speed = 40
        if Humanoid then
            Humanoid.WalkSpeed = 16
            Humanoid.JumpPower = 50
        end
    end
end)

-- RUN LOOPS
UIS.JumpRequest:Connect(function()
    if Config.InfiniteJump and Humanoid then
        Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

RunService.Stepped:Connect(function()
    if Config.Noclip and Character then
        for _, object in ipairs(Character:GetDescendants()) do
            if object:IsA("BasePart") then
                object.CanCollide = false
            end
        end
    end
end)

RunService.Heartbeat:Connect(function()
    if Config.SpeedEnabled and Humanoid then
        Humanoid.WalkSpeed = Config.Speed
    end
end)

Close.MouseButton1Click:Connect(function()
    Gui:Destroy()
end)

switchPage("Movement")

print("[AERO HUB] Loaded successfully")
