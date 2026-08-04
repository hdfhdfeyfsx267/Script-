-- ========================================================
-- Savannah Life - Black & Red Theme Script (English)
-- ========================================================

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local playerGui = LocalPlayer:WaitForChild("PlayerGui")

if playerGui:FindFirstChild("SavannahSimpleGUI") then
    playerGui.SavannahSimpleGUI:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SavannahSimpleGUI"
ScreenGui.Parent = playerGui
ScreenGui.ResetOnSpawn = false

-- زر الفتح والإغلاق (أسود بحدود حمراء لامعة)
local ToggleMenuBtn = Instance.new("TextButton")
ToggleMenuBtn.Parent = ScreenGui
ToggleMenuBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
ToggleMenuBtn.Position = UDim2.new(0, 20, 0.5, -100)
ToggleMenuBtn.Size = UDim2.new(0, 50, 0, 50)
ToggleMenuBtn.Font = Enum.Font.GothamBold
ToggleMenuBtn.Text = "YASS"
ToggleMenuBtn.TextColor3 = Color3.fromRGB(255, 0, 51)
ToggleMenuBtn.TextSize = 13
ToggleMenuBtn.Active = true
ToggleMenuBtn.Draggable = true

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(1, 0)
ToggleCorner.Parent = ToggleMenuBtn

local ToggleStroke = Instance.new("UIStroke")
ToggleStroke.Parent = ToggleMenuBtn
ToggleStroke.Color = Color3.fromRGB(255, 0, 51)
ToggleStroke.Thickness = 2

-- القائمة الرئيسية (سوداء داكنة مع إطار أحمر)
local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
MainFrame.Position = UDim2.new(0.5, -160, 0.5, -270)
MainFrame.Size = UDim2.new(0, 320, 0, 520)
MainFrame.Active = true
MainFrame.Draggable = true

local MainStroke = Instance.new("UIStroke")
MainStroke.Parent = MainFrame
MainStroke.Color = Color3.fromRGB(255, 0, 51)
MainStroke.Thickness = 2

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 12)
UICorner.Parent = MainFrame

ToggleMenuBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.BackgroundTransparency = 1
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Font = Enum.Font.GothamBold
Title.Text = "🔴 YASS - SAVANNAH SCRIPT 🔴"
Title.TextColor3 = Color3.fromRGB(255, 0, 51)
Title.TextSize = 13

local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = MainFrame
CloseBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
CloseBtn.Position = UDim2.new(1, -35, 0, 8)
CloseBtn.Size = UDim2.new(0, 24, 0, 24)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 12
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 6)
CloseCorner.Parent = CloseBtn

local Container = Instance.new("ScrollingFrame")
Container.Parent = MainFrame
Container.BackgroundTransparency = 1
Container.Position = UDim2.new(0, 10, 0, 45)
Container.Size = UDim2.new(0, 300, 0, 465)
Container.CanvasSize = UDim2.new(0, 0, 0, 800)
Container.ScrollBarThickness = 4

local UIList = Instance.new("UIListLayout")
UIList.Parent = Container
UIList.SortOrder = Enum.SortOrder.LayoutOrder
UIList.Padding = UDim.new(0, 6)

local function createBtn(text, callback)
    local btn = Instance.new("TextButton")
    btn.Parent = Container
    btn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    btn.Size = UDim2.new(1, 0, 0, 35)
    btn.Font = Enum.Font.GothamSemibold
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 12
    
    local stroke = Instance.new("UIStroke")
    stroke.Parent = btn
    stroke.Color = Color3.fromRGB(60, 0, 15)
    stroke.Thickness = 1
    
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = btn
    
    btn.MouseButton1Click:Connect(function()
        callback(btn)
    end)
    return btn
end

local selectedTarget = nil

local PlHeader = Instance.new("TextLabel")
PlHeader.Parent = Container
PlHeader.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
PlHeader.Size = UDim2.new(1, 0, 0, 25)
PlHeader.Font = Enum.Font.GothamBold
PlHeader.Text = "👥 Target & Search System:"
PlHeader.TextColor3 = Color3.fromRGB(255, 0, 51)
PlHeader.TextSize = 11
local plHC = Instance.new("UICorner") plHC.CornerRadius = UDim.new(0, 4) plHC.Parent = PlHeader

local SearchBox = Instance.new("TextBox")
SearchBox.Parent = Container
SearchBox.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
SearchBox.Size = UDim2.new(1, 0, 0, 30)
SearchBox.Font = Enum.Font.Gotham
SearchBox.PlaceholderText = "🔍 Type player name to search..."
SearchBox.Text = ""
SearchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
SearchBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
SearchBox.TextSize = 11
local sbC = Instance.new("UICorner") sbC.CornerRadius = UDim.new(0, 4) sbC.Parent = SearchBox

local sbStroke = Instance.new("UIStroke")
sbStroke.Parent = SearchBox
sbStroke.Color = Color3.fromRGB(255, 0, 51)
sbStroke.Thickness = 1

local PlayerScroll = Instance.new("ScrollingFrame")
PlayerScroll.Parent = Container
PlayerScroll.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
PlayerScroll.Size = UDim2.new(1, 0, 0, 90)
PlayerScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
PlayerScroll.ScrollBarThickness = 2
local psC = Instance.new("UICorner") psC.CornerRadius = UDim.new(0, 4) psC.Parent = PlayerScroll
local psL = Instance.new("UIListLayout") psL.Parent = PlayerScroll psL.Padding = UDim.new(0, 2)

local function updatePlayerList(filter)
    for _, ch in pairs(PlayerScroll:GetChildren()) do
        if ch:IsA("TextButton") then ch:Destroy() end
    end
    local count = 0
    filter = filter and string.lower(filter) or ""
    
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            if filter == "" or string.find(string.lower(p.Name), filter) or string.find(string.lower(p.DisplayName), filter) then
                count = count + 1
                local pBtn = Instance.new("TextButton")
                pBtn.Parent = PlayerScroll
                pBtn.BackgroundColor3 = (selectedTarget == p) and Color3.fromRGB(150, 0, 30) or Color3.fromRGB(25, 25, 25)
                pBtn.Size = UDim2.new(1, 0, 0, 25)
                pBtn.Font = Enum.Font.Gotham
                pBtn.Text = "🎯 " .. p.Name .. " (" .. p.DisplayName .. ")"
                pBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
                pBtn.TextSize = 11
                
                local c = Instance.new("UICorner") c.CornerRadius = UDim.new(0, 4) c.Parent = pBtn
                pBtn.MouseButton1Click:Connect(function()
                    selectedTarget = p
                    SearchBox.Text = p.Name
                    updatePlayerList(SearchBox.Text)
                end)
            end
        end
    end
    PlayerScroll.CanvasSize = UDim2.new(0, 0, 0, count * 27)
end

SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
    updatePlayerList(SearchBox.Text)
    local found = nil
    local txt = string.lower(SearchBox.Text)
    for _, p in pairs(Players:GetPlayers()) do
        if string.lower(p.Name) == txt or string.lower(p.DisplayName) == txt then
            found = p
            break
        end
    end
    if found then
        selectedTarget = found
    end
end)

task.spawn(function()
    task.wait(0.3)
    updatePlayerList()
end)
Players.PlayerAdded:Connect(function() updatePlayerList(SearchBox.Text) end)
Players.PlayerRemoving:Connect(function() updatePlayerList(SearchBox.Text) end)

createBtn("🔄 Reset / Refresh Target", function()
    selectedTarget = nil
    SearchBox.Text = ""
    updatePlayerList()
end)

local killAuraActive = false
createBtn("Kill Aura (Dmg 1-50): OFF 🔴", function(sender)
    killAuraActive = not killAuraActive
    if killAuraActive then
        sender.Text = "Kill Aura (Dmg 1-50): ON 🟢"
        sender.BackgroundColor3 = Color3.fromRGB(150, 0, 30)
        
        task.spawn(function()
            local remotes = {}
            for _, obj in ipairs(game:GetDescendants()) do
                if obj:IsA("RemoteEvent") then
                    local n = string.lower(obj.Name)
                    if n:find("attack") or n:find("hit") or n:find("damage") or n:find("combat") or n:find("bite") then
                        table.insert(remotes, obj)
                    end
                end
            end
            
            while killAuraActive do
                pcall(function()
                    local char = LocalPlayer.Character
                    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
                    local myHRP = char.HumanoidRootPart
                    
                    for _, p in pairs(Players:GetPlayers()) do
                        if p ~= LocalPlayer and p.Character then
                            local tChar = p.Character
                            local tHRP = tChar:FindFirstChild("HumanoidRootPart") or tChar:FindFirstChild("Torso")
                            local tHum = tChar:FindFirstChildOfClass("Humanoid")
                            
                            if tHRP and tHum and tHum.Health > 0 then
                                if (myHRP.Position - tHRP.Position).Magnitude <= 25 then
                                    local randomDmg = math.random(1, 50)
                                    for _, remote in ipairs(remotes) do
                                        pcall(function()
                                            remote:FireServer(tHum, randomDmg)
                                        end)
                                    end
                                    break
                                end
                            end
                        end
                    end
                end)
                task.wait(0.3)
            end
        end)
    else
        sender.Text = "Kill Aura (Dmg 1-50): OFF 🔴"
        sender.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    end
end)

local grabHeight = 2 
local HeightControlFrame = Instance.new("Frame")
HeightControlFrame.Parent = Container
HeightControlFrame.BackgroundTransparency = 1
HeightControlFrame.Size = UDim2.new(1, 0, 0, 35)

local HeightList = Instance.new("UIListLayout")
HeightList.Parent = HeightControlFrame
HeightList.FillDirection = Enum.FillDirection.Horizontal
HeightList.HorizontalAlignment = Enum.HorizontalAlignment.Center
HeightList.Padding = UDim.new(0, 10)

local HeightLabel = Instance.new("TextLabel")
HeightLabel.Parent = HeightControlFrame
HeightLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
HeightLabel.Size = UDim2.new(0, 120, 1, 0)
HeightLabel.Font = Enum.Font.GothamBold
HeightLabel.Text = "Height: " .. grabHeight
HeightLabel.TextColor3 = Color3.fromRGB(255, 0, 51)
HeightLabel.TextSize = 11
local hlC = Instance.new("UICorner") hlC.CornerRadius = UDim.new(0, 6) hlC.Parent = HeightLabel

local function createHeightBtn(text, callback)
    local btn = Instance.new("TextButton")
    btn.Parent = HeightControlFrame
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    btn.Size = UDim2.new(0, 80, 1, 0)
    btn.Font = Enum.Font.GothamBold
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 14
    local c = Instance.new("UICorner") c.CornerRadius = UDim.new(0, 6) c.Parent = btn
    btn.MouseButton1Click:Connect(callback)
    return btn
end

createHeightBtn("Down (-)", function()
    grabHeight = math.clamp(grabHeight - 1, -5, 20)
    HeightLabel.Text = "Height: " .. grabHeight
end)

createHeightBtn("Up (+)", function()
    grabHeight = math.clamp(grabHeight + 1, -5, 20)
    HeightLabel.Text = "Height: " .. grabHeight
end)

local topGrabActive = false
createBtn("Top Grab: OFF 🔴", function(sender)
    topGrabActive = not topGrabActive
    if topGrabActive then
        sender.Text = "Top Grab: ON 🟢"
        sender.BackgroundColor3 = Color3.fromRGB(150, 0, 30)
        
        task.spawn(function()
            while topGrabActive do
                pcall(function()
                    local char = LocalPlayer.Character
                    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
                    local hrp = char.HumanoidRootPart
                    
                    local target = selectedTarget
                    if not target or not target.Character then
                        local minDist = math.huge
                        for _, p in pairs(Players:GetPlayers()) do
                            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character:FindFirstChildOfClass("Humanoid") and p.Character.Humanoid.Health > 0 then
                                local dist = (hrp.Position - p.Character.HumanoidRootPart.Position).Magnitude
                                if dist < minDist then
                                    minDist = dist
                                    target = p
                                end
                            end
                        end
                    end
                    
                    if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
                        local tHRP = target.Character.HumanoidRootPart
                        local tHum = target.Character:FindFirstChildOfClass("Humanoid")
                        if tHum and tHum.Health > 0 then
                            hrp.CFrame = tHRP.CFrame * CFrame.new(0, math.abs(grabHeight), 0)
                        end
                    end
                end)
                task.wait(0.03)
            end
        end)
    else
        sender.Text = "Top Grab: OFF 🔴"
        sender.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    end
end)

local rightGrabActive = false
createBtn("Right Grab: OFF 🔴", function(sender)
    rightGrabActive = not rightGrabActive
    if rightGrabActive then
        sender.Text = "Right Grab: ON 🟢"
        sender.BackgroundColor3 = Color3.fromRGB(150, 0, 30)
        
        task.spawn(function()
            while rightGrabActive do
                pcall(function()
                    local char = LocalPlayer.Character
                    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
                    local hrp = char.HumanoidRootPart
                    
                    local target = selectedTarget
                    if not target or not target.Character then
                        local minDist = math.huge
                        for _, p in pairs(Players:GetPlayers()) do
                            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character:FindFirstChildOfClass("Humanoid") and p.Character.Humanoid.Health > 0 then
                                local dist = (hrp.Position - p.Character.HumanoidRootPart.Position).Magnitude
                                if dist < minDist then
                                    minDist = dist
                                    target = p
                                end
                            end
                        end
                    end
                    
                    if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
                        local tHRP = target.Character.HumanoidRootPart
                        local tHum = target.Character:FindFirstChildOfClass("Humanoid")
                        if tHum and tHum.Health > 0 then
                            hrp.CFrame = tHRP.CFrame * CFrame.new(2.5, 0, 0)
                        end
                    end
                end)
                task.wait(0.03)
            end
        end)
    else
        sender.Text = "Right Grab: OFF 🔴"
        sender.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    end
end)

local leftGrabActive = false
createBtn("Left Grab: OFF 🔴", function(sender)
    leftGrabActive = not leftGrabActive
    if leftGrabActive then
        sender.Text = "LeftGrab: ON 🟢"
        sender.BackgroundColor3 = Color3.fromRGB(150, 0, 30)
        
        task.spawn(function()
            while leftGrabActive do
                pcall(function()
                    local char = LocalPlayer.Character
                    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
                    local hrp = char.HumanoidRootPart
                    
                    local target = selectedTarget
                    if not target or not target.Character then
                        local minDist = math.huge
                        for _, p in pairs(Players:GetPlayers()) do
                            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character:FindFirstChildOfClass("Humanoid") and p.Character.Humanoid.Health > 0 then
                                local dist = (hrp.Position - p.Character.HumanoidRootPart.Position).Magnitude
                                if dist < minDist then
                                    minDist = dist
                                    target = p
                                end
                            end
                        end
                    end
                    
                    if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
                        local tHRP = target.Character.HumanoidRootPart
                        local tHum = target.Character:FindFirstChildOfClass("Humanoid")
                        if tHum and tHum.Health > 0 then
                            hrp.CFrame = tHRP.CFrame * CFrame.new(-2.5, 0, 0)
                        end
                    end
                end)
                task.wait(0.03)
            end
        end)
    else
        sender.Text = "Left Grab: OFF 🔴"
        sender.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    end
end)
