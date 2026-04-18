--==================================================
-- RAYFIELD
--==================================================
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

--==================================================
-- PLAYER
--==================================================
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")

--==================================================
-- WINDOW
--==================================================
local Window = Rayfield:CreateWindow({
   Name = "Meu Hub",
   LoadingTitle = "Carregando...",
   LoadingSubtitle = "by Você",
   ConfigurationSaving = {Enabled = false}
})

local Tab = Window:CreateTab("Principal", 4483362458)

--==================================================
-- VAR
--==================================================
local savedPosition = nil

--==================================================
-- MOVIMENTO SUAVE (SEM MORRER)
--==================================================
local TweenService = game:GetService("TweenService")

local function moveToPosition(targetPos)
    if not targetPos then return end

    local startPos = hrp.Position
    local steps = 20
    local duration = 2
    local depth = 2 -- bem leve pra não matar

    for i = 1, steps do
        local alpha = i / steps

        local basePos = startPos:Lerp(targetPos, alpha)

        -- só leve "afundar", sem subir alto
        local wave = math.abs(math.sin(alpha * math.pi * 2)) * depth

        local finalPos = basePos - Vector3.new(0, wave, 0)

        local tween = TweenService:Create(hrp, TweenInfo.new(duration / steps), {
            Position = finalPos
        })

        tween:Play()
        tween.Completed:Wait()
    end

    hrp.Position = targetPos
end

--==================================================
-- BOTÕES
--==================================================
Tab:CreateButton({
   Name = "Salvar posição",
   Callback = function()
       savedPosition = hrp.Position
       Rayfield:Notify({
           Title = "Sucesso",
           Content = "Posição salva!",
           Duration = 2
       })
   end,
})

Tab:CreateButton({
   Name = "Voltar posição",
   Callback = function()
       if savedPosition then
           moveToPosition(savedPosition)
       else
           Rayfield:Notify({
               Title = "Erro",
               Content = "Nenhuma posição salva!",
               Duration = 2
           })
       end
   end,
})# Bruno
Painel 
