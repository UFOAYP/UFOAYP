-- [[ Knife Duel Hub Full GUI Script ]] --
-- This script creates a full GUI for Knife Duel maps
-- Includes: Mobile ShiftLock, Reach, Hitbox, Speed, and more.

-- [[ SERVICES ]] --
local Services = {
    Players = game:GetService("Players"),
    RunService = game:GetService("RunService"),
    StarterGui = game:GetService("StarterGui"),
    CoreGui = game:GetService("CoreGui")
}

local LocalPlayer = Services.Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local RootPart = Character:WaitForChild("HumanoidRootPart")

-- [[ GUI SETUP ]] --
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local FunctionScroll = Instance.new("ScrollingFrame")
local UICorner = Instance.new("UICorner")
local UIListLayout = Instance.new("UIListLayout")
local CloseBtn = Instance.new("TextButton")

ScreenGui.Name = "KnifeDuelHub"
ScreenGui.Parent = Services.CoreGui or LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Position = UDim2.new(0.3, 0, 0.25, 0)
MainFrame.Size = UDim2.new(0, 250, 0, 300)
MainFrame.Active = true
MainFrame.Draggable = true

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)

Title.Name = "Title"
Title.Parent = MainFrame
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Font = Enum.Font.SourceSansBold
Title.Text = "Knife Duel Hub (RED)"
Title.TextColor3 = Color3.fromRGB(255, 50, 50) -- RED TITLE
Title.TextSize = 20.000

Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 10)

FunctionScroll.Name = "FunctionScroll"
FunctionScroll.Parent = MainFrame
FunctionScroll.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
FunctionScroll.Position = UDim2.new(0.05, 0, 0.15, 0)
FunctionScroll.Size = UDim2.new(0.9, 0, 0.75, 0)
FunctionScroll.CanvasSize = UDim2.new(0, 0, 2, 0)
FunctionScroll.ScrollBarThickness = 5

UIListLayout.Parent = FunctionScroll
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Padding = UDim.new(0, 8)

CloseBtn.Name = "CloseBtn"
CloseBtn.Parent = MainFrame
CloseBtn.BackgroundColor3 = Color3.fromRGB(220, 50, 50)
CloseBtn.Position = UDim2.new(0.85, 0, -0.05, 0)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Font = Enum.Font.SourceSansBold
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 18.000
CloseBtn.ZIndex = 5

Instance.new("UICorner", CloseBtn).CornerRadius = UDIm.new(1, 0)

-- [[ UTILITY FUNCTIONS ]] --
local function CreateFunctionButton(name, text, color, parent)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Parent = parent
    button.BackgroundColor3 = color
    button.Size = UDim2.new(0.9, 0, 0, 40)
    button.Font = Enum.Font.SourceSans
    button.Text = text
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.TextSize = 16.000
    Instance.new("UICorner", button)
    return button
end

-- [[ GAME FUNCTIONS ]] --

-- 1. Mobile ShiftLock
local slBtn = CreateFunctionButton("ShiftLockBtn", "Enable Mobile ShiftLock", Color3.fromRGB(50, 150, 255), FunctionScroll)
slBtn.MouseButton1Click:Connect(function()
    loadstring(game:HttpGet('https://folv.org/scripts/shiftlock.lua'))()
end)

-- 2. Reach (Increase Tool Distance)
local reachEnabled = false
local reachBtn = CreateFunctionButton("ReachBtn", "Knife Reach (Off)", Color3.fromRGB(150, 50, 255), FunctionScroll)
reachBtn.MouseButton1Click:Connect(function()
    reachEnabled = not reachEnabled
    if reachEnabled then
        reachBtn.Text = "Knife Reach (On - 20ft)"
        reachBtn.BackgroundColor3 = Color3.fromRGB(100, 200, 50)
        -- Reach Loop
        Services.RunService.Heartbeat:Connect(function()
            if not reachEnabled then return end
            for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                if tool:IsA("Tool") and tool:FindFirstChild("Handle") then
                    tool.Handle.Size = Vector3.new(20, 20, 20) -- Increase Size
                end
            end
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Tool") then
                local tool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
                if tool:FindFirstChild("Handle") then
                    tool.Handle.Size = Vector3.new(20, 20, 20)
                end
            end
        end)
    else
        reachBtn.Text = "Knife Reach (Off)"
        reachBtn.BackgroundColor3 = Color3.fromRGB(150, 50, 255)
        -- Reset Reach
        for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
            if tool:IsA("Tool") and tool:FindFirstChild("Handle") then
                tool.Handle.Size = Vector3.new(1, 1, 1) -- Standard Size
            end
        end
    end
end)

-- 3. Kill Aura / Auto Hit
local auraEnabled = false
local auraBtn = CreateFunctionButton("AuraBtn", "Kill Aura (Off)", Color3.fromRGB(255, 50, 50), FunctionScroll)
auraBtn.MouseButton1Click:Connect(function()
    auraEnabled = not auraEnabled
    if auraEnabled then
        auraBtn.Text = "Kill Aura (On)"
        auraBtn.BackgroundColor3 = Color3.fromRGB(100, 200, 50)
        -- Aura Loop
        Services.RunService.Heartbeat:Connect(function()
            if not auraEnabled then return end
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Tool") then
                local knife = LocalPlayer.Character:FindFirstChildOfClass("Tool")
                for _, pl in pairs(Services.Players:GetPlayers()) do
                    if pl ~= LocalPlayer and pl.Character and pl.Character:FindFirstChild("Humanoid") and pl.Character:FindFirstChild("HumanoidRootPart") then
                        local dist = (RootPart.Position - pl.Character.HumanoidRootPart.Position).Magnitude
                        if dist < 15 then -- Aura Range
                            local humanoid = pl.Character.Humanoid
                            -- Simulating Tool Touched Event
                            if knife:FindFirstChild("Handle") then
                                firetouchinterest(knife.Handle, pl.Character.HumanoidRootPart, 0)
                                wait(0.05)
                                firetouchinterest(knife.Handle, pl.Character.HumanoidRootPart, 1)
                            end
                        end
                    end
                end
            end
        end)
    else
        auraBtn.Text = "Kill Aura (Off)"
        auraBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    end
end)

-- 4. Speed Hack
local speedBtn = CreateFunctionButton("SpeedBtn", "Speed (Normal)", Color3.fromRGB(50, 200, 100), FunctionScroll)
local currentSpeed = 16
speedBtn.MouseButton1Click:Connect(function()
    if currentSpeed == 16 then
        currentSpeed = 50
        speedBtn.Text = "Speed (Fast - 50)"
    elseif currentSpeed == 50 then
        currentSpeed = 100
        speedBtn.Text = "Speed (Zoom - 100)"
    else
        currentSpeed = 16
        speedBtn.Text = "Speed (Normal)"
    end
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = currentSpeed
    end
end)

-- 5. Open Infinite Yield (Admin)
local iyBtn = CreateFunctionButton("IYBtn", "Open Infinite Yield", Color3.fromRGB(200, 200, 50), FunctionScroll)
iyBtn.MouseButton1Click:Connect(function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source'))()
end)

-- [[ GUI EVENTS ]] --
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- แจ้งเตือนเมื่อสคริปต์โหลดเสร็จ
Services.StarterGui:SetCore("SendNotification", {
    Title = "Knife Duel RED Loaded",
    Text = "เปิดหน้าต่างเมนู Knife Duel เรียบร้อย!",
    Duration = 5
})
