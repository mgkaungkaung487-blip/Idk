-- God Mode System - Safe Version
local GodMode = {
    Version = "1.0",
    Features = {
        Invincibility = true,
        SuperSpeed = true,
        SuperJump = true
    }
}

-- Main toggle function
local function toggleGodMode()
    local player = game.Players.LocalPlayer
    local character = player.Character
    if not character then return end
    
    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid then return end
    
    GodMode.Active = not GodMode.Active
    
    if GodMode.Active then
        humanoid.WalkSpeed = 32
        humanoid.JumpPower = 100
        print("✅ God Mode Activated")
    else
        humanoid.WalkSpeed = 16
        humanoid.JumpPower = 50
        print("❌ God Mode Deactivated")
    end
end

-- Keybind
game:GetService("UserInputService").InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.G then
        toggleGodMode()
    end
end)

print("🚀 God Mode Loader Ready - Press G to toggle")
