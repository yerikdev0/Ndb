local Players = game:GetService("Players")

local function duplicarTool(player)
	local character = player.Character
	if not character then return end

	-- Pega a Tool equipada
	local tool = character:FindFirstChildOfClass("Tool")
	if not tool then
		warn(player.Name .. " tentou duplicar sem Tool equipada")
		return
	end

	local clone = tool:Clone()
	clone.Name = tool.Name .. "_" .. math.random(10000, 99999)
	clone.Parent = player.Backpack
end

Players.PlayerAdded:Connect(function(player)
	player.Chatted:Connect(function(msg)
		if msg:lower() == "/dup" then
			duplicarTool(player)
		end
	end)
end)
