# Bin
Rblox sicrip

-- BIN GUI
-- Giao diện mẫu dành cho game của bạn

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "BIN_GUI"
gui.ResetOnSpawn = false

local frame = Instance.new("Frame")
frame.Name = "Main"
frame.Size = UDim2.fromOffset(280, 220)
frame.Position = UDim2.new(0.5, -140, 0.5, -110)
frame.BackgroundColor3 = Color3.fromRGB(20, 25, 35)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 14)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 55)
title.BackgroundTransparency = 1
title.Text = "BIN GUI"
title.TextColor3 = Color3.fromRGB(0, 255, 150)
title.TextSize = 25
title.Font = Enum.Font.GothamBold
title.Parent = frame

local info = Instance.new("TextLabel")
info.Position = UDim2.fromOffset(10, 65)
info.Size = UDim2.new(1, -20, 0, 35)
info.BackgroundTransparency = 1
info.Text = "Welcome, " .. player.DisplayName
info.TextColor3 = Color3.new(1, 1, 1)
info.TextSize = 15
info.Parent = frame

local button = Instance.new("TextButton")
button.Position = UDim2.fromOffset(20, 120)
button.Size = UDim2.new(1, -40, 0, 45)
button.Text = "CLOSE"
button.TextColor3 = Color3.new(1, 1, 1)
button.BackgroundColor3 = Color3.fromRGB(0, 170, 120)
button.Parent = frame

button.MouseButton1Click:Connect(function()
    gui.Enabled = false
    end)

    gui.Parent = player:WaitForChild("PlayerGui")
    