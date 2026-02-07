# Coelho-hub
A
-- Ao ser executado, o script irá voando velocidade 200 para o NPC "Bandit Quest Giver"

local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

local speed = 200

-- Procurar o NPC
local npc = workspace:FindFirstChild("Bandit Quest Giver", true)

if npc and npc:FindFirstChild("HumanoidRootPart") then
    local target = npc.HumanoidRootPart.Position
    
    -- Função de voo até o NPC
    local bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
    bodyVelocity.Velocity = (target - humanoidRootPart.Position).Unit * speed
    bodyVelocity.Parent = humanoidRootPart

   
    repeat
        task.wait()
    until (humanoidRootPart.Position - target).Magnitude < 5

    bodyVelocity:Destroy()
end
