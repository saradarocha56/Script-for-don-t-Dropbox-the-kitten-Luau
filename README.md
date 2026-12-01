# Script-for-don-t-Dropbox-the-kitten-Luau
local RunService = game:GetService("RunService")
local kitten = workspace.Kitten
local spawnPosition = kitten:GetPivot()

local function resetKitten()
    kitten:PivotTo(spawnPosition)
    print("Kitten rescued!")
end

RunService.Heartbeat:Connect(function()
    if kitten:GetPivot().Position.Y < 2 then
        resetKitten()
    end
end)
