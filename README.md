
--// X2RewardServer
--// Local: ServerScriptService

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

--// CONFIGURAÇÕES
local MIN_INTERVAL = 0.1
local REWARD_AMOUNT = 2

--// VALIDAR CONFIGURAÇÕES
assert(MIN_INTERVAL > 0, "Intervalo inválido!")
assert(REWARD_AMOUNT > 0, "Recompensa inválida!")

--// CRIAR OU LOCALIZAR REMOTE EVENT
local remoteEvent = ReplicatedStorage:FindFirstChild("ClaimX2RewardEvent")

if remoteEvent and not remoteEvent:IsA("RemoteEvent") then
    error("ClaimX2RewardEvent existe, mas não é um RemoteEvent!")
end

if not remoteEvent then
    remoteEvent = Instance.new("RemoteEvent")
    remoteEvent.Name = "ClaimX2RewardEvent"
    remoteEvent.Parent = ReplicatedStorage
end

--// CONTROLE DE COOLDOWN
local cooldowns = {}

--// CONCEDER RECOMPENSA
local function grantReward(player)

    if not player or player.Parent ~= Players then
        return false
    end

    local leaderstats = player:FindFirstChild("leaderstats")

    if not leaderstats then
        warn("[AutoClick] Leaderstats não encontrado:", player.Name)
        return false
    end

    local coins = leaderstats:FindFirstChild("Coins")

    if not coins or not (
        coins:IsA("IntValue") or coins:IsA("NumberValue")
    ) then
        warn("[AutoClick] Coins inválido:", player.Name)
        return false
    end

    --// RECOMPENSA DE EXEMPLO
    coins.Value += REWARD_AMOUNT

    return true
end

--// RECEBER SOLICITAÇÃO
remoteEvent.OnServerEvent:Connect(function(player)

    if not player or player.Parent ~= Players then
        return
    end

    local userId = player.UserId
    local currentTime = os.clock()

    --// VERIFICAR COOLDOWN
    local lastRequest = cooldowns[userId] or 0

    if currentTime - lastRequest < MIN_INTERVAL then
        return
    end

    --// REGISTRAR COOLDOWN
    cooldowns[userId] = currentTime

    --// EXECUTAR RECOMPENSA
    local success, result = pcall(function()
        return grantReward(player)
    end)

    if not success then
        warn("[AutoClick] Erro ao conceder recompensa:", result)
        return
    end

    if result then
        print(
            "[AutoClick] Recompensa concedida:",
            player.Name,
            REWARD_AMOUNT
        )
    else
        warn("[AutoClick] Recompensa não concedida:", player.Name)
    end

end)

--// LIMPAR DADOS AO SAIR
Players.PlayerRemoving:Connect(function(player)
    cooldowns[player.UserId] = nil
end)

print("[AutoClick] Servidor iniciado com sucesso!")
