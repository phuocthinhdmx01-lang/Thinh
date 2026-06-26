--[[
    ROBLOX AUTO-LOOT / ITEM MAGNET SCRIPT
    Hỗ trợ gom tất cả vật phẩm trên bản đồ về vị trí người chơi
--]]

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer

-- CẤU HÌNH (Thay đổi cho phù hợp với game của bạn)
local ITEM_CONTAINER = Workspace -- Thư mục chứa vật phẩm (Ví dụ: Workspace.Items hoặc Workspace.Debris)
local MAGNET_RADIUS = 500 -- Khoảng cách tối đa để hút vật phẩm (đơn vị studs)
local TOGGLE_AUTOFARM = true -- Bật/Tắt hút đồ

print("[Auto-Loot] Script đã kích hoạt! Đang quét vật phẩm...")

-- Hàm kiểm tra xem một Object có phải là vật phẩm nhặt được không
local function isCollectableItem(object)
    -- Điều kiện 1: Phải là một Part/MeshPart cấu thành vật thể
    if not object:IsA("BasePart") then return false end
    
    -- Điều kiện 2: Tránh hút chính nhân vật của mình hoặc các mảnh sàn, hòn đảo
    if object:IsDescendantOf(LocalPlayer.Character) then return false end
    if object.Anchored and object.Size.Magnitude > 20 then return false end -- Bỏ qua các mảng đất/sàn lớn
    
    -- Điều kiện 3 (Quan trọng): Thường vật phẩm nhặt được sẽ có một "TouchTransmitter" (bộ cảm biến chạm) 
    -- Hoặc bạn có thể lọc theo tên, ví dụ: string.find(object.Name, "Wood") hoặc object.Name == "Coin"
    if object:FindFirstChildOfClass("TouchTransmitter") then
        return true
    end
    
    -- Bạn có thể thêm điều kiện tên vật phẩm của game 100 Days At Sea ở đây:
    -- local validNames = {"Wood", "Plank", "Scrap", "Metal", "Chest", "Barrel"}
    -- if table.find(validNames, object.Name) then return true end

    return false
end

-- Vòng lặp tự động hút đồ
task.spawn(function()
    while TOGGLE_AUTOFARM do
        task.wait(0.5) -- Quét mỗi 0.5 giây để tránh làm sập/lag game
        
        local character = LocalPlayer.Character
        local rootPart = character and character:FindFirstChild("HumanoidRootPart")
        
        if rootPart then
            -- Duyệt qua tất cả các object trong vùng chứa
            for _, object in ipairs(ITEM_CONTAINER:GetDescendants()) do
                if isCollectableItem(object) then
                    -- Tính khoảng cách từ bạn đến vật phẩm
                    local distance = (object.Position - rootPart.Position).Magnitude
                    
                    if distance <= MAGNET_RADIUS then
                        -- Cách 1: Dịch chuyển vật phẩm trực tiếp đến chân bạn để kích hoạt cơ chế nhặt
                        object.CFrame = rootPart.CFrame + Vector3.new(0, -2, 0)
                        object.Velocity = Vector3.new(0, 0, 0) -- Triệt tiêu lực quán tính để đồ không bị văng mất
                        
                        -- Cách 2 (Nếu game bắt phải đi bộ chạm vào): Bạn có thể đổi thành dịch chuyển Nhân vật tới đồ vật
                        -- rootPart.CFrame = object.CFrame
                        -- task.wait(0.1)
                    end
                end
            end
        end
    end
end)

