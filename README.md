-- BrainRot Hub - Com Anti-Kick
-- Script otimizado para evitar detecção

local BrainRotHub = {}
BrainRotHub.Version = "2.0"

-- Configurações de segurança
local SECURITY = {
    AntiKick = true,
    AntiLog = true,
    RandomDelay = true,
    HideScript = true
}

-- Funções principais
local function SetupAntiKick()
    if not SECURITY.AntiKick then return end
    
    -- Proteção contra kick
    local mt = getrawmetatable(game)
    local oldNamecall = mt.__namecall
    
    setreadonly(mt, false)
    
    mt.__namecall = newcclosure(function(self, ...)
        local method = getnamecallmethod()
        local args = {...}
        
        -- Bloqueia métodos de kick/ban
        if method == "Kick" or method == "kick" then
            warn("[BrainRot] Tentativa de kick bloqueada!")
            return nil
        end
        
        if method == "Destroy" and tostring(self) == "PlayerScripts" then
            warn("[BrainRot] Tentativa de destruir PlayerScripts bloqueada!")
            return nil
        end
        
        return oldNamecall(self, unpack(args))
    end)
    
    setreadonly(mt, true)
end

local function HideExecution()
    if not SECURITY.HideScript then return end
    
    -- Esconde rastros do script
    local function cleanEnvironment()
        for i,v in pairs(getgenv()) do
            if type(v) == "string" and string.find(v:lower(), "brainrot") then
                getgenv()[i] = nil
            end
        end
    end
    
    cleanEnvironment()
end

-- Sistema principal
local Player = game:GetService("Players").LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")

-- Variáveis de estado
local States = {
    Invisible = false,
    Speed = false,
    InfiniteJump = false
}

-- Função de invisibilidade
local function ToggleInvisibility()
    States.Invisible = not States.Invisible
    
    if States.Invisible then
        for _, part in pairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 1
                if part:FindFirstChildOfClass("Decal") then
                    part:FindFirstChildOfClass("Decal").Transparency = 1
                end
            end
        end
        print("[BrainRot] Invisibilidade: ON")
    else
        for _, part in pairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 0
                if part:FindFirstChildOfClass("Decal") then
                    part:FindFirstChildOfClass("Decal").Transparency = 0
                end
            end
        end
        print("[BrainRot] Invisibilidade: OFF")
    end
end

-- Função de velocidade
local function ToggleSpeed()
    States.Speed = not States.Speed
    
    if States.Speed then
        Humanoid.WalkSpeed = 50
        print("[BrainRot] Velocidade 3x: ON")
    else
        Humanoid.WalkSpeed = 16
        print("[BrainRot] Velocidade: OFF")
    end
end

-- Função de pulo infinito
local function ToggleInfiniteJump()
    States.InfiniteJump = not States.InfiniteJump
    
    if States.InfiniteJump then
        local connection
        connection = game:GetService("UserInputService").JumpRequest:Connect(function()
            if Humanoid then
                Humanoid:ChangeState("Jumping")
            end
        end)
        print("[BrainRot] Pulos Infinitos: ON")
    else
        print("[BrainRot] Pulos Infinitos: OFF")
    end
end

-- Sistema de comandos do chat
local function SetupChatCommands()
    local function ProcessMessage(msg)
        msg = msg:lower()
        
        if msg == "/invis" or msg == "!invis" then
            ToggleInvisibility()
        elseif msg == "/speed" or msg == "!speed" then
            ToggleSpeed()
        elseif msg == "/jump" or msg == "!jump" then
            ToggleInfiniteJump()
        elseif msg == "/all" or msg == "!all" then
            if not States.Invisible then ToggleInvisibility() end
            if not States.Speed then ToggleSpeed() end
            if not States.InfiniteJump then ToggleInfiniteJump() end
            print("[BrainRot] Todas as funções ativadas!")
        elseif msg == "/none" or msg == "!none" then
            if States.Invisible then ToggleInvisibility() end
            if States.Speed then ToggleSpeed() end
            if States.InfiniteJump then ToggleInfiniteJump() end
            print("[BrainRot] Todas as funções desativadas!")
        elseif msg == "/help" or msg == "!help" then
            print("[BrainRot] Comandos: /invis, /speed, /jump, /all, /none, /help")
        end
    end
    
    -- Detecta mensagens no chat
    Player.Chatted:Connect(ProcessMessage)
end

-- Auto-recarregar ao respawnar
Player.CharacterAdded:Connect(function(newChar)
    Character = newChar
    Humanoid = Character:WaitForChild("Humanoid")
    
    -- Reaplica as configurações ativas
    if States.Speed then
        wait(1)
        Humanoid.WalkSpeed = 50
    end
    
    if States.Invisible then
        wait(1)
        for _, part in pairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 1
            end
        end
    end
end)

-- Inicialização segura
local function SafeInitialize()
    -- Aplica proteções
    if SECURITY.AntiKick then
        SetupAntiKick()
    end
    
    if SECURITY.HideScript then
        HideExecution()
    end
    
    -- Delay aleatório para evitar detecção
    if SECURITY.RandomDelay then
        wait(math.random(1, 3))
    end
    
    -- Configura comandos
    SetupChatCommands()
    
    print(string.format("[BrainRot Hub v%s] Carregado com sucesso!", BrainRotHub.Version))
    print("[BrainRot] Comandos: /invis, /speed, /jump, /all, /none, /help")
    print("[BrainRot] Anti-Kick: ATIVADO")
end

-- Inicia o script
SafeInitialize()

return BrainRotHub
