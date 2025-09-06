local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ixi363"
local Frame = Instance.new("Frame")
local UIListLayout = Instance.new("UIListLayout")
local Titulo = Instance.new("TextLabel")
local Fechar = Instance.new("TextButton")
local Minimizar = Instance.new("TextButton")
local TextBox = Instance.new("TextBox")

ScreenGui.Parent = game.CoreGui
Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(0,0,0)
Frame.Size = UDim2.new(0,220,0,450)
Frame.Position = UDim2.new(0.05,0,0.3,0)
Frame.BorderSizePixel = 0
Frame.Active = true
Frame.Draggable = true

UIListLayout.Parent = Frame
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Padding = UDim.new(0,5)

Titulo.Parent = Frame
Titulo.Size = UDim2.new(1,-40,0,40)
Titulo.BackgroundTransparency = 1
Titulo.Text = "ixi363 "
Titulo.TextColor3 = Color3.fromRGB(255,255,255)
Titulo.TextScaled = true
Titulo.Font = Enum.Font.SourceSansBold
Titulo.TextXAlignment = Enum.TextXAlignment.Left

Fechar.Parent = Frame
Fechar.Size = UDim2.new(0,30,0,30)
Fechar.Position = UDim2.new(1,-35,0,5)
Fechar.Text = "X"
Fechar.TextColor3 = Color3.fromRGB(255,50,50)
Fechar.BackgroundColor3 = Color3.fromRGB(40,40,40)
Fechar.Font = Enum.Font.SourceSansBold
Fechar.TextScaled = true
Fechar.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

Minimizar.Parent = Frame
Minimizar.Size = UDim2.new(0,30,0,30)
Minimizar.Position = UDim2.new(1,-70,0,5)
Minimizar.Text = "-"
Minimizar.TextColor3 = Color3.fromRGB(255,255,0)
Minimizar.BackgroundColor3 = Color3.fromRGB(40,40,40)
Minimizar.Font = Enum.Font.SourceSansBold
Minimizar.TextScaled = true

local minimizado = false
Minimizar.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    for _, obj in pairs(Frame:GetChildren()) do
        if obj:IsA("TextButton") and obj ~= Fechar and obj ~= Minimizar then
            obj.Visible = not minimizado
        end
        if obj:IsA("TextBox") then
            obj.Visible = not minimizado
        end
    end
    if minimizado then
        Frame.Size = UDim2.new(0,220,0,50)
    else
        Frame.Size = UDim2.new(0,220,0,450)
    end
end)

TextBox.Parent = Frame
TextBox.Size = UDim2.new(1,-10,0,35)
TextBox.PlaceholderText = "Digite o nome do player"
TextBox.Text = ""
TextBox.BackgroundColor3 = Color3.fromRGB(40,40,40)
TextBox.TextColor3 = Color3.fromRGB(255,255,255)
TextBox.Font = Enum.Font.SourceSans
TextBox.TextScaled = true
TextBox.ClearTextOnFocus = false

local function criarBotao(nome, cor)
    local btn = Instance.new("TextButton")
    btn.Parent = Frame
    btn.Size = UDim2.new(1,-10,0,40)
    btn.Text = nome
    btn.BackgroundColor3 = cor
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextScaled = true
    btn.BorderSizePixel = 0
    return btn
end

local Kill = criarBotao("Kill", Color3.fromRGB(200,50,50))
local Freeze = criarBotao("Freeze", Color3.fromRGB(50,150,255))
local Fly = criarBotao("Fly", Color3.fromRGB(100,255,100))
local Jail = criarBotao("Jail", Color3.fromRGB(255,200,0))
local Kick = criarBotao("Kick", Color3.fromRGB(180,0,255))

local Players = game:GetService("Players")
local function getTarget()
    local name = TextBox.Text
    if name == "" then return nil end
    for _, plr in pairs(Players:GetPlayers()) do
        if string.find(plr.Name:lower(), name:lower()) then
            return plr
        end
    end
    return nil
end

Kill.MouseButton1Click:Connect(function()
    local target = getTarget()
    if target and target.Character and target.Character:FindFirstChild("Humanoid") then
        target.Character.Humanoid.Health = 0
    end
end)

Freeze.MouseButton1Click:Connect(function()
    local target = getTarget()
    if target and target.Character then
        for _, part in ipairs(target.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Anchored = true
            end
        end
    end
end)

Fly.MouseButton1Click:Connect(function()
    local target = getTarget()
    if target and target == Players.LocalPlayer then
        loadstring(game:HttpGet("https://raw.githubusercontent.com/roblox-scripts-hub/fly/main/fly.lua"))()
    end
end)

Jail.MouseButton1Click:Connect(function()
    local target = getTarget()
    if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
        target.Character.HumanoidRootPart.CFrame = CFrame.new(9999,9999,9999)
    end
end)

Kick.MouseButton1Click:Connect(function()
    local target = getTarget()
    if target then
        target:Kick("Expulso pelo ixi363 🚀")
    end
end)
