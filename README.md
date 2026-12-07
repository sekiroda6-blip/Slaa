--[[
    AUTO CLICKER X2
    Painel + sistema de recompensa
    Coloque em ServerScriptService
]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- CONFIGURAÇÕES
local CLICK_INTERVAL = 0.5
local REWARD_AMOUNT = 2
local BUTTON_NAME = "X2Button"

-- RemoteEvent
local remote = ReplicatedStorage:FindFirstChild("ClaimX2RewardEvent")

if not remote then
    remote = Instance.new("RemoteEvent")
    remote.Name = "ClaimX2RewardEvent"
    remote.Parent = ReplicatedStorage
end

local cooldowns = {}

-- RECOMPENSA NO SERVIDOR
local function giveReward(player)
    local leaderstats = player:FindFirstChild("leaderstats")
    if not leaderstats then return false end

    local coins = leaderstats:FindFirstChild("Coins")

    if not coins then return false end
    if not (coins:IsA("IntValue") or coins:IsA("NumberValue")) then
        return false
    end

    coins.Value += REWARD_AMOUNT
    return true
end

remote.OnServerEvent:Connect(function(player)
    local now = os.clock()
    local lastClick = cooldowns[player.UserId] or 0

    if now - lastClick < CLICK_INTERVAL then
        return
    end

    cooldowns[player.UserId] = now
    giveReward(player)
end)

Players.PlayerRemoving:Connect(function(player)
    cooldowns[player.UserId] = nil
end)

-- CRIAÇÃO DO PAINEL NO JOGADOR
local function createPanel(player)
    local playerGui = player:WaitForChild("PlayerGui")

    local oldGui = playerGui:FindFirstChild("AutoClickInterface")
    if oldGui then
        oldGui:Destroy()
    end

    local gui = Instance.new("ScreenGui")
    gui.Name = "AutoClickInterface"
    gui.ResetOnSpawn = false
    gui.Parent = playerGui

    local panel = Instance.new("Frame")
    panel.Size = UDim2.fromOffset(310, 220)
    panel.Position = UDim2.new(0.5, -155, 0.5, -110)
    panel.BackgroundColor3 = Color3.fromRGB(17, 17, 23)
    panel.Parent = gui

    Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 14)

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(145, 70, 255)
    stroke.Thickness = 2
    stroke.Parent = panel

    local function createText(name, text, size, position, parent)
        local label = Instance.new("TextLabel")
        label.Name = name
        label.Size = size
        label.Position = position
        label.BackgroundTransparency = 1
        label.Text = text
        label.TextColor3 = Color3.fromRGB(245, 245, 255)
        label.Font = Enum.Font.GothamBold
        label.TextSize = 15
        label.Parent = parent
        return label
    end

    createText(
        "Title",
        "AUTO CLICKER",
        UDim2.fromOffset(250, 35),
        UDim2.fromOffset(15, 12),
        panel
    )

    createText(
        "Subtitle",
        "Sistema automático de recompensa",
        UDim2.fromOffset(280, 22),
        UDim2.fromOffset(15, 45),
        panel
    ).TextSize = 11

    local status = createText(
        "Status",
        "STATUS: DESATIVADO",
        UDim2.fromOffset(280, 30),
        UDim2.fromOffset(15, 85),
        panel
    )

    status.TextColor3 = Color3.fromRGB(255, 90, 90)

    local toggle = Instance.new("TextButton")
    toggle.Name = "Toggle"
    toggle.Size = UDim2.fromOffset(270, 42)
    toggle.Position = UDim2.fromOffset(20, 125)
    toggle.BackgroundColor3 = Color3.fromRGB(110, 50, 200)
    toggle.Text = "ATIVAR AUTO CLICK"
    toggle.TextColor3 = Color3.new(1, 1, 1)
    toggle.Font = Enum.Font.GothamBold
    toggle.TextSize = 14
    toggle.Parent = panel

    Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 9)

    local enabled = false
    local running = true
    local totalClicks = 0

    local counter = createText(
        "Counter",
        "Recompensas solicitadas: 0",
        UDim2.fromOffset(280, 25),
        UDim2.fromOffset(15, 177),
        panel
    )

    counter.TextSize = 11

    toggle.Activated:Connect(function()
        enabled = not enabled

        if enabled then
            toggle.Text = "DESATIVAR AUTO CLICK"
            toggle.BackgroundColor3 = Color3.fromRGB(190, 60, 90)
            status.Text = "STATUS: ATIVADO"
            status.TextColor3 = Color3.fromRGB(80, 255, 140)
        else
            toggle.Text = "ATIVAR AUTO CLICK"
            toggle.BackgroundColor3 = Color3.fromRGB(110, 50, 200)
            status.Text = "STATUS: DESATIVADO"
            status.TextColor3 = Color3.fromRGB(255, 90, 90)
        end
    end)

    -- Envia solicitações enquanto estiver ativado
    task.spawn(function()
        while running and gui.Parent do
            if enabled then
                remote:FireServer()

                totalClicks += 1
                counter.Text = "Recompensas solicitadas: " .. totalClicks
            end

            task.wait(CLICK_INTERVAL)
        end
    end)

    gui.Destroying:Connect(function()
        running = false
    end)
end

Players.PlayerAdded:Connect(createPanel)

for _, player in ipairs(Players:GetPlayers()) do
    task.spawn(createPanel, player)
end
