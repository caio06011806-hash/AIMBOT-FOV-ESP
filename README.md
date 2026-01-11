
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- CONFIGURAÇÕES
local settings = {
    aimbot = false,
    wallCheck = true,
    fovSize = 150, 
    espCaixa = false,
    espLinha = false,
    espInfo = false,
    maxDist = 895,
    menuAtivo = true
}

local espObjects = {}

-- --- CÍRCULO DE FOV FIXO NO CENTRO ---
local fovCircle = Drawing.new("Circle")
fovCircle.Thickness = 1.5
fovCircle.NumSides = 64
fovCircle.Filled = false
fovCircle.Visible = true -- Garante que apareça
fovCircle.Position = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

-- --- WALL CHECK ---
local function estaVisivel(part)
    if not settings.wallCheck then return true end
    local rayparams = RaycastParams.new()
    rayparams.FilterDescendantsInstances = {LocalPlayer.Character, camera}
    rayparams.FilterType = Enum.RaycastFilterType.Exclude
    local result = workspace:Raycast(camera.CFrame.Position, part.Position - camera.CFrame.Position, rayparams)
    if result then return result.Instance:IsDescendantOf(part.Parent) end
    return true
end

-- --- LÓGICA DO ESP ---
local function criarESP(p)
    if p == LocalPlayer then return end
    local d = {
        box = Drawing.new("Square"),
        line = Drawing.new("Line"),
        info = Drawing.new("Text")
    }
    d.box.Thickness = 1.5
    d.box.Filled = false
    d.line.Thickness = 1.5
    d.info.Size = 13
    d.info.Center = true
    d.info.Outline = true
    d.info.Color = Color3.new(1, 1, 1)
    espObjects[p] = d
end

-- --- INTERFACE DO MENU ---
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.ResetOnSpawn = false

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 200, 0, 360)
MainFrame.Position = UDim2.new(0.05, 0, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
MainFrame.Active, MainFrame.Draggable = true, true
Instance.new("UICorner", MainFrame)

local Title = Instance.new("TextLabel", MainFrame)
Title.Size, Title.Text = UDim2.new(1, 0, 0, 35), "ELITE RAINBOW V10"
Title.TextColor3, Title.BackgroundColor3 = Color3.new(1,1,1), Color3.fromRGB(25, 25, 25)
Title.Font = Enum.Font.GothamBold
Instance.new("UICorner", Title)

-- BOTAO MINIMIZAR (CORRIGIDO)
local MinBtn = Instance.new("TextButton", MainFrame)
MinBtn.Size = UDim2.new(0, 30, 0, 30)
MinBtn.Position = UDim2.new(1, -35, 0, 2)
MinBtn.Text = "-"
MinBtn.TextColor3 = Color3.new(1,1,1)
MinBtn.BackgroundTransparency = 1
MinBtn.TextSize = 25

local Container = Instance.new("Frame", MainFrame)
Container.Size, Container.Position, Container.BackgroundTransparency = UDim2.new(1,0,0.85,0), UDim2.new(0,0,0.12,0), 1

local function createToggle(name, y, prop)
    local btn = Instance.new("TextButton", Container)
    btn.Size, btn.Position, btn.Text = UDim2.new(0.9,0,0,30), UDim2.new(0.05,0,0,y), name..": OFF"
    btn.BackgroundColor3, btn.TextColor3 = Color3.fromRGB(30, 30, 30), Color3.new(1,1,1)
    Instance.new("UICorner", btn)
    btn.MouseButton1Click:Connect(function()
        settings[prop] = not settings[prop]
        btn.Text = name..": "..(settings[prop] and "ON" or "OFF")
        btn.BackgroundColor3 = settings[prop] and Color3.fromHSV(tick() % 5 / 5, 0.7, 0.8) or Color3.fromRGB(30, 30, 30)
    end)
end

createToggle("AIMBOT CENTRAL", 10, "aimbot")
createToggle("WALL CHECK", 45, "wallCheck")
createToggle("CAIXA RAINBOW", 80, "espCaixa")
createToggle("LINHA RAINBOW", 115, "espLinha")
createToggle("INFO JOGADOR", 150, "espInfo")

local DistLabel = Instance.new("TextLabel", Container)
DistLabel.Size, DistLabel.Position, DistLabel.Text = UDim2.new(1,0,0,25), UDim2.new(0,0,0,195), "DISTÂNCIA: "..settings.maxDist.."m"
DistLabel.TextColor3, DistLabel.BackgroundTransparency = Color3.new(1,1,1), 1

local MinusDist = Instance.new("TextButton", Container)
MinusDist.Size, MinusDist.Position, MinusDist.Text = UDim2.new(0,40,0,30), UDim2.new(0.1,0,0,225), "-"
MinusDist.BackgroundColor3, MinusDist.TextColor3 = Color3.fromRGB(50,20,20), Color3.new(1,1,1)
Instance.new("UICorner", MinusDist)

local PlusDist = Instance.new("TextButton", Container)
PlusDist.Size, PlusDist.Position, PlusDist.Text = UDim2.new(0,40,0,30), UDim2.new(0.7,0,0,225), "+"
PlusDist.BackgroundColor3, PlusDist.TextColor3 = Color3.fromRGB(20,50,20), Color3.new(1,1,1)
Instance.new("UICorner", PlusDist)

MinusDist.MouseButton1Click:Connect(function() settings.maxDist = math.max(0, settings.maxDist-50); DistLabel.Text = "DISTÂNCIA: "..settings.maxDist.."m" end)
PlusDist.MouseButton1Click:Connect(function() settings.maxDist = settings.maxDist+50; DistLabel.Text = "DISTÂNCIA: "..settings.maxDist.."m" end)

MinBtn.MouseButton1Click:Connect(function()
    settings.menuAtivo = not settings.menuAtivo
    Container.Visible = settings.menuAtivo
    MainFrame:TweenSize(settings.menuAtivo and UDim2.new(0, 200, 0, 360) or UDim2.new(0, 200, 0, 35), "Out", "Quad", 0.3)
    MinBtn.Text = settings.menuAtivo and "-" or "+"
end)

-- --- LOOP DE RENDERIZAÇÃO ---
RunService.RenderStepped:Connect(function()
    local rainbowColor = Color3.fromHSV(tick() % 5 / 5, 1, 1)
    
    fovCircle.Position = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    fovCircle.Color = rainbowColor
    fovCircle.Radius = settings.fovSize
    
    local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")

    if settings.aimbot and myRoot then
        local target, distFOV = nil, settings.fovSize
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Head") then
                local realDist = (p.Character.Head.Position - myRoot.Position).Magnitude
                if realDist <= settings.maxDist then
                    local pos, onScreen = camera:WorldToViewportPoint(p.Character.Head.Position)
                    if onScreen then
                        local mag = (Vector2.new(pos.X, pos.Y) - Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)).Magnitude
                        if mag < distFOV and estaVisivel(p.Character.Head) then
                            target, distFOV = p.Character.Head, mag
                        end
                    end
                end
            end
        end
        if target then camera.CFrame = CFrame.new(camera.CFrame.Position, target.Position) end
    end

    for p, d in pairs(espObjects) do
        local root = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
        if root and p.Character.Humanoid.Health > 0 and myRoot then
            local realDist = (root.Position - myRoot.Position).Magnitude
            if realDist <= settings.maxDist then
                local pos, onScreen = camera:WorldToViewportPoint(root.Position)
                if onScreen then
                    d.box.Visible, d.box.Color = settings.espCaixa, rainbowColor
                    if d.box.Visible then
                        local sX, sY = 2500/pos.Z, 3500/pos.Z
                        d.box.Size, d.box.Position = Vector2.new(sX, sY), Vector2.new(pos.X - sX/2, pos.Y - sY/2)
                    end
                    d.line.Visible, d.line.Color = settings.espLinha, rainbowColor
                    if d.line.Visible then
                        d.line.From, d.line.To = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y), Vector2.new(pos.X, pos.Y)
                    end
                    d.info.Visible = settings.espInfo
                    if d.info.Visible then
                        d.info.Position = Vector2.new(pos.X, pos.Y + (3500/pos.Z)/2 + 5)
                        d.info.Text = string.format("%s\n%d HP - %dm", p.Name, math.floor(p.Character.Humanoid.Health), math.floor(realDist))
                    end
                else d.box.Visible, d.line.Visible, d.info.Visible = false, false, false end
            else d.box.Visible, d.line.Visible, d.info.Visible = false, false, false end
        else d.box.Visible, d.line.Visible, d.info.Visible = false, false, false end
    end
end)

for _, p in pairs(Players:GetPlayers()) do criarESP(p) end
Players.PlayerAdded:Connect(criarESP)

