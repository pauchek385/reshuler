--[[
    VD - ESP Only Script with Rayfield UI
    Features: ESP (Killer=Red, Players=Green), Rayfield UI
]]

-- Rayfield Library
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- Configuration
local Settings = {
    ESP = true,
    ShowKiller = true,
    ShowPlayers = true,
    ESPDistance = 500
}

-- Create Window
local Window = Rayfield:CreateWindow({
    Name = "VD ESP",
    LoadingTitle = "VD ESP Loader",
    LoadingSubtitle = "by CheatCreator",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "VD_ESP_Settings",
        FileName = "Settings"
    },
    KeySystem = false,
    KeySettings = {
        Title = "VD ESP",
        Subtitle = "Enter Key",
        Note = "No key needed",
        Key = "1234",
        SaveKey = true
    }
})

-- Create Tabs
local MainTab = Window:CreateTab("Main", 4483362458)
local InfoTab = Window:CreateTab("Info", 4483362458)

-- Main Tab Elements
local ESPToggle = MainTab:CreateToggle({
    Name = "ESP Enabled",
    CurrentValue = Settings.ESP,
    Flag = "ESPToggle",
    Callback = function(Value)
        Settings.ESP = Value
    end
})

local KillerToggle = MainTab:CreateToggle({
    Name = "Show Killer (Red)",
    CurrentValue = Settings.ShowKiller,
    Flag = "KillerToggle",
    Callback = function(Value)
        Settings.ShowKiller = Value
    end
})

local PlayersToggle = MainTab:CreateToggle({
    Name = "Show Players (Green)",
    CurrentValue = Settings.ShowPlayers,
    Flag = "PlayersToggle",
    Callback = function(Value)
        Settings.ShowPlayers = Value
    end
})

local DistanceSlider = MainTab:CreateSlider({
    Name = "ESP Distance",
    Range = {100, 1000},
    Increment = 50,
    Suffix = "studs",
    CurrentValue = Settings.ESPDistance,
    Flag = "DistanceSlider",
    Callback = function(Value)
        Settings.ESPDistance = Value
    end
})

local RefreshButton = MainTab:CreateButton({
    Name = "Refresh ESP",
    Callback = function()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr.Character then
                local existing = plr.Character:FindFirstChild("VD_ESP")
                if existing then existing:Destroy() end
                local billboard = plr.Character:FindFirstChild("VD_ESP_Billboard")
                if billboard then billboard:Destroy() end
            end
        end
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr.Character then
                CreateESP(plr, IsKiller(plr))
            end
        end
        Rayfield:Notify({
            Title = "ESP Refreshed",
            Content = "All ESP elements have been updated",
            Duration = 2
        })
    end
})

-- Info Tab Elements
local InfoLabel = InfoTab:CreateLabel("VD ESP Script v1.0")
local ControlsLabel = InfoTab:CreateLabel("Controls:\n- Use toggles to control ESP\n- Adjust distance with slider\n- Refresh to update ESP")

-- ESP System
local function CreateESP(plr, isKiller)
    if plr == LocalPlayer then return end
    
    -- Highlight
    local highlight = Instance.new("Highlight")
    highlight.Name = "VD_ESP"
    highlight.FillColor = isKiller and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
    highlight.OutlineColor = isKiller and Color3.fromRGB(255, 100, 100) or Color3.fromRGB(100, 255, 100)
    highlight.FillTransparency = 0.4
    highlight.OutlineTransparency = 0.2
    highlight.Adornee = plr.Character
    highlight.Parent = plr.Character
    
    -- Billboard
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "VD_ESP_Billboard"
    billboard.Size = UDim2.new(0, 200, 0, 50)
    billboard.Adornee = plr.Character:WaitForChild("HumanoidRootPart")
    billboard.AlwaysOnTop = true
    billboard.MaxDistance = Settings.ESPDistance
    
    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, 0, 1, 0)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Text = plr.Name .. (isKiller and " [KILLER]" or "")
    nameLabel.TextColor3 = isKiller and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
    nameLabel.TextStrokeTransparency = 0.5
    nameLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextSize = 14
    nameLabel.Parent = billboard
    
    billboard.Parent = plr.Character
end

-- Detect killer (adjust this based on the game's actual killer detection)
local function IsKiller(plr)
    if plr.Character then
        local tools = plr.Character:FindFirstChildOfClass("Tool")
        if tools and (tools.Name:lower():find("knife") or tools.Name:lower():find("sword") or tools.Name:lower():find("axe") or tools.Name:lower():find("blade")) then
            return true
        end
    end
    return false
end

-- Update ESP function
local function UpdateESP()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local existing = plr.Character:FindFirstChild("VD_ESP")
            local isKiller = IsKiller(plr)
            
            if Settings.ESP and ((isKiller and Settings.ShowKiller) or (not isKiller and Settings.ShowPlayers)) then
                if not existing then
                    CreateESP(plr, isKiller)
                else
                    -- Update color if role changed
                    existing.FillColor = isKiller and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
                    existing.OutlineColor = isKiller and Color3.fromRGB(255, 100, 100) or Color3.fromRGB(100, 255, 100)
                end
            else
                if existing then
                    existing:Destroy()
                end
                local billboard = plr.Character:FindFirstChild("VD_ESP_Billboard")
                if billboard then billboard:Destroy() end
            end
        end
    end
end

-- Main loop
RunService.RenderStepped:Connect(function()
    UpdateESP()
end)

-- Player added
Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(function()
        wait(0.5)
        if Settings.ESP then
            CreateESP(plr, IsKiller(plr))
        end
    end)
end)

-- Initial load
for _, plr in ipairs(Players:GetPlayers()) do
    if plr.Character then
        CreateESP(plr, IsKiller(plr))
    end
end

Rayfield:Notify({
    Title = "VD ESP Loaded",
    Content = "Script successfully loaded",
    Duration = 3
})
