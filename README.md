-- made by deivy | visual modernizado por GPT-5

--=== CONFIGURAÇÃO ===--
local EmoteId = 101852027997337 -- ID da animação
local BodyId = 100839513065432 -- corpo opcional
--=====================--

-- Tenta mudar o corpo (opcional)
pcall(function()
	game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("ChangeCharacterBody"):InvokeServer({BodyId})
end)

-- Serviços
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

--=== Garantir Humanoid ===--
local function getHumanoid()
	local char = player.Character or player.CharacterAdded:Wait()
	local hum = char:FindFirstChildOfClass("Humanoid")
	while not hum do
		char = player.Character or player.CharacterAdded:Wait()
		hum = char:FindFirstChildOfClass("Humanoid")
		task.wait(0.1)
	end
	return hum
end

local humanoid = getHumanoid()

player.CharacterAdded:Connect(function(char)
	task.wait(1)
	humanoid = getHumanoid()
end)

--=== Controle da animação ===--
local CurrentTrack
local animationAtiva = false

local function playAnimation()
	if not humanoid then humanoid = getHumanoid() end
	if not humanoid then
		warn("❌ Humanoid não encontrado!")
		return
	end

	if CurrentTrack then
		pcall(function() CurrentTrack:Stop(0.1) end)
	end

	local anim = Instance.new("Animation")
	anim.AnimationId = "rbxassetid://" .. tostring(EmoteId)

	local track
	local ok, err = pcall(function()
		track = humanoid:LoadAnimation(anim)
	end)
	if not ok or not track then
		warn("⚠️ Falha ao carregar animação:", err)
		return
	end

	track.Priority = Enum.AnimationPriority.Action4
	track:Play(0.1, 1, 1)
	CurrentTrack = track
	print("✅ Animação iniciada")
end

local function stopAnimation()
	if CurrentTrack then
		pcall(function() CurrentTrack:Stop(0.2) end)
		CurrentTrack = nil
		print("⏹️ Animação parada")
	end
end

local function toggleAnimation()
	if animationAtiva then
		stopAnimation()
	else
		playAnimation()
	end
	animationAtiva = not animationAtiva
	updateButton()
end

--=== Interface moderna ===--
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
ScreenGui.Name = "AnimToggleUI"

local Button = Instance.new("TextButton", ScreenGui)
Button.Size = UDim2.new(0, 140, 0, 45)
Button.Position = UDim2.new(0.05, 0, 0.15, 0)
Button.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
Button.TextColor3 = Color3.fromRGB(255, 255, 255)
Button.Text = "Ativar Animação"
Button.Font = Enum.Font.GothamBold
Button.TextSize = 16
Button.Active = true
Button.Draggable = true

-- Bordas e sombra
local UICorner = Instance.new("UICorner", Button)
UICorner.CornerRadius = UDim.new(0, 12)

local Shadow = Instance.new("ImageLabel", Button)
Shadow.ZIndex = 0
Shadow.Size = UDim2.new(1, 8, 1, 8)
Shadow.Position = UDim2.new(0, -4, 0, -2)
Shadow.BackgroundTransparency = 1
Shadow.Image = "rbxassetid://1316045217"
Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
Shadow.ImageTransparency = 0.6
Shadow.ScaleType = Enum.ScaleType.Slice
Shadow.SliceCenter = Rect.new(10, 10, 118, 118)

-- Atualizar botão visual
function updateButton()
	if animationAtiva then
		Button.Text = "Desativar"
		TweenService:Create(Button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(0, 170, 85)}):Play()
	else
		Button.Text = "Ativar"
		TweenService:Create(Button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(180, 50, 50)}):Play()
	end
end

-- Clique no botão
Button.MouseButton1Click:Connect(function()
	toggleAnimation()
end)

-- Estado inicial
updateButton()
print("💡 Clique no botão para ligar/desligar a animação!")
