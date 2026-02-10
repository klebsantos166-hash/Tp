local _L = game:GetService("Players").LocalPlayer
local _R = game:GetService("RunService")
local _P = nil

local function _X(_0x1) local _0x2 = "" for _0x3 = 1, #_0x1 do _0x2 = _0x2 .. string.char(string.byte(_0x1, _0x3) - 1) end return _0x2 end

-- Interface obfuscada
local _S = Instance.new("ScreenGui", _L.PlayerGui)
_S.Name = "CLT_TP_V1"
_S.ResetOnSpawn = false

local _M = Instance.new("Part", workspace)
_M.Anchored = true; _M.CanCollide = false; _M.Size = Vector3.new(5, 0.5, 5)
_M.Material = Enum.Material.Neon; _M.Color = Color3.fromRGB(138, 43, 226); _M.Transparency = 1

local _A = Instance.new("Attachment", _M)
local _B = Instance.new("Beam", _M)
_B.Width0, _B.Width1 = 1.5, 1.5
_B.Color = ColorSequence.new(Color3.fromRGB(138, 43, 226))
_B.Attachment0 = _A; _B.Enabled = false

local _F = Instance.new("Frame", _S)
_F.Size = UDim2.new(0, 200, 0, 160)
_F.Position = UDim2.new(0.5, -100, 0.4, 0)
_F.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
_F.Draggable = true; _F.Active = true
Instance.new("UIStroke", _F).Color = Color3.fromRGB(138, 43, 226)
Instance.new("UICorner", _F)

local _T = Instance.new("TextLabel", _F)
_T.Size = UDim2.new(1, 0, 0, 40); _T.Text = "CLT TP V1"; _T.TextColor3 = Color3.fromRGB(138, 43, 226)
_T.BackgroundTransparency = 1; _T.Font = Enum.Font.SourceSansBold; _T.TextSize = 20

local _B1 = Instance.new("TextButton", _F)
_B1.Size = UDim2.new(0.85, 0, 0, 35); _B1.Position = UDim2.new(0.075, 0, 0.3, 0)
_B1.Text = "SALVAR POSIÇÃO"; _B1.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
_B1.TextColor3 = Color3.new(1, 1, 1); Instance.new("UICorner", _B1)

local _B2 = Instance.new("TextButton", _F)
_B2.Size = UDim2.new(0.85, 0, 0, 45); _B2.Position = UDim2.new(0.075, 0, 0.6, 0)
_B2.Text = "INSTA TP"; _B2.BackgroundColor3 = Color3.fromRGB(40, 10, 10)
_B2.TextColor3 = Color3.new(1, 1, 1); _B2.Font = Enum.Font.SourceSansBold; Instance.new("UICorner", _B2)

_B1.MouseButton1Click:Connect(function()
    local h = _L.Character and _L.Character:FindFirstChild("HumanoidRootPart")
    if h then
        _P = h.Position
        _M.Position = _P - Vector3.new(0, 3, 0)
        _M.Transparency = 0.4
        local a = h:FindFirstChild("BA") or Instance.new("Attachment", h); a.Name = "BA"
        _B.Attachment1 = a; _B.Enabled = true
        _B1.Text = "SALVO!"; task.wait(0.5); _B1.Text = "SALVAR POSIÇÃO"
    end
end)

_B2.MouseButton1Click:Connect(function()
    if not _P then _B2.Text = "SEM POS!"; task.wait(1); _B2.Text = "INSTA TP" return end
    local h = _L.Character and _L.Character:FindFirstChild("HumanoidRootPart")
    if h then
        h.CFrame = CFrame.new(_P + Vector3.new(0, 3, 0))
        _B2.Text = "TP FEITO!"; _B2.BackgroundColor3 = Color3.fromRGB(0, 60, 0)
        task.wait(0.5); _B2.Text = "INSTA TP"; _B2.BackgroundColor3 = Color3.fromRGB(40, 10, 10)
    end
end)

_R.RenderStepped:Connect(function()
    if _B.Enabled then
        local h = _L.Character and _L.Character:FindFirstChild("HumanoidRootPart")
        if h then _B.Attachment1 = h:FindFirstChild("BA") else _B.Enabled = false end
    end
end)
