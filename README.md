-- LOCK TRACKING + DASH BOOST
-- Single LocalScript prototype for your own Roblox experience

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- SETTINGS
local tracking = false
local prediction = false
local espEnabled = false
local fov = 180

local multipliers = {1, 1.5, 2, 3}
local multiplierIndex = 1

local target = nil
local highlights = {}

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "CombatPanel"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(235, 330)
panel.Position = UDim2.new(0, 15, 0.35, 0)
panel.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
panel.BorderSizePixel = 0
panel.Parent = gui

Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 12)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(40, 55, 85)
title.Text = "LOCK + DASH PANEL"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Parent = panel

Instance.new("UICorner", title).CornerRadius = UDim.new(0, 12)

local function button(name, y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -20, 0, 38)
    b.Position = UDim2.fromOffset(10, y)
    b.BackgroundColor3 = Color3.fromRGB(48, 55, 72)
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 13
    b.Text = name
    b.Parent = panel
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
    return b
end

local lockBtn = button("LOCK TRACKING: OFF", 50)
local predBtn = button("PREDICTION: OFF", 95)
local espBtn = button("ESP: OFF", 140)
local fovBtn = button("FOV: 180", 185)
local dashBtn = button("DASH BOOST: 1x", 230)
local activateBtn = button("DASH", 275)

-- FOV CIRCLE
local circle = Instance.new("Frame")
circle.AnchorPoint = Vector2.new(0.5, 0.5)
circle.Position = UDim2.fromScale(0.5, 0.5)
circle.Size = UDim2.fromOffset(fov * 2, fov * 2)
circle.BackgroundTransparency = 1
circle.Visible = false
circle.Parent = gui

Instance.new("UICorner", circle).CornerRadius = UDim.new(1, 0)

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(60, 160, 255)
stroke.Thickness = 2
stroke.Parent = circle

-- TARGET SELECTION
local function getTarget()
    local closest
    local shortest = fov

    for _, other in ipairs(Players:GetPlayers()) do
        if other ~= player and other.Character then
            local root = other.Character:FindFirstChild("HumanoidRootPart")
            local hum = other.Character:FindFirstChildOfClass("Humanoid")

            if root and hum and hum.Health > 0 then
                local pos, visible = camera:WorldToViewportPoint(root.Position)

                if visible then
                    local center = camera.ViewportSize / 2
                    local distance = (
                        Vector2.new(pos.X, pos.Y) - center
                    ).Magnitude

                    if distance < shortest then
                        shortest = distance
                        closest = other
                    end
                end
            end
        end
    end

    return closest
end

-- BUTTONS
lockBtn.MouseButton1Click:Connect(function()
    tracking = not tracking
    lockBtn.Text = tracking and "LOCK TRACKING: ON" or "LOCK TRACKING: OFF"
    circle.Visible = tracking
end)

predBtn.MouseButton1Click:Connect(function()
    prediction = not prediction
    predBtn.Text = prediction and "PREDICTION: ON" or "PREDICTION: OFF"
end)

espBtn.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    espBtn.Text = espEnabled and "ESP: ON" or "ESP: OFF"
end)

fovBtn.MouseButton1Click:Connect(function()
    fov = fov == 180 and 240 or fov == 240 and 120 or 180
    fovBtn.Text = "FOV: " .. fov
    circle.Size = UDim2.fromOffset(fov * 2, fov * 2)
end)

dashBtn.MouseButton1Click:Connect(function()
    multiplierIndex = multiplierIndex % #multipliers + 1
    dashBtn.Text = "DASH BOOST: " .. multipliers[multiplierIndex] .. "x"
end)

-- LOCAL DASH PROTOTYPE
activateBtn.MouseButton1Click:Connect(function()
    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if root then
        local direction = camera.CFrame.LookVector
        local power = 55 * multipliers[multiplierIndex]

        root:ApplyImpulse(
            Vector3.new(direction.X, 0, direction.Z).Unit
            * root.AssemblyMass * power
        )
    end
end)

-- ESP
local function updateESP()
    for _, other in ipairs(Players:GetPlayers()) do
        if other ~= player and other.Character then
            if espEnabled then
                if not highlights[other] then
                    local h = Instance.new("Highlight")
                    h.FillTransparency = 0.8
                    h.OutlineColor = Color3.fromRGB(0, 170, 255)
                    h.Parent = gui
                    highlights[other] = h
                end

                highlights[other].Adornee = other.Character
            elseif highlights[other] then
                highlights[other]:Destroy()
                highlights[other] = nil
            end
        end
    end
end

-- TRACKING
RunService.RenderStepped:Connect(function()
    if espEnabled then
        updateESP()
    end

    if tracking then
        target = getTarget()

        if target and target.Character then
            local root = target.Character:FindFirstChild("HumanoidRootPart")

            if root then
                local position = root.Position

                if prediction then
                    position += root.AssemblyLinearVelocity * 0.12
                end

                local desired = CFrame.lookAt(
                    camera.CFrame.Position,
                    position
                )

                camera.CFrame = camera.CFrame:Lerp(desired, 0.12)
            end
        end
    end
end)

-- DRAGGABLE PANEL
local dragging = false
local dragStart
local startPosition

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPosition = panel.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseMovement
    ) then
        local delta = input.Position - dragStart

        panel.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

print("LOCK + DASH PANEL LOADED")