--[[
سكربت Poop Minigame GUI نهائي + حقوق KZBR
مميزات:
- أيقونة 💩 قابلة للسحب بحواف نيون متغيرة
- زر تبرز تلقائي
- زر NoClip لتفعيل اختراق الجدران
- زر تغيير اللغة بين العربية والإنجليزية
- زر X لإيقاف وحذف السكربت
- عداد وقت تشغيل السكربت
- قائمة ثانية للرابط مع حقل نسخ وزر رجوع
- أشعار كل 25 ثانية: "اللهم صلِ على محمد وآل محمد"
]]

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local enabled = false
local connection
local language = "ar" -- ar / en
local noclipEnabled = false
local elapsedTime = 0

-- إنشاء واجهة GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "KZBR_PoopGUI"
ScreenGui.Parent = PlayerGui

-- أيقونة التحكم 💩
local IconButton = Instance.new("TextButton")
IconButton.Size = UDim2.new(0,50,0,50)
IconButton.Position = UDim2.new(0,30,0,30)
IconButton.BackgroundColor3 = Color3.fromRGB(0,0,0)
IconButton.BorderSizePixel = 0
IconButton.Text = "💩"
IconButton.TextScaled = true
IconButton.Font = Enum.Font.Gotham
IconButton.Parent = ScreenGui

local IconUICorner = Instance.new("UICorner")
IconUICorner.CornerRadius = UDim.new(0,15)
IconUICorner.Parent = IconButton

local IconUIStroke = Instance.new("UIStroke")
IconUIStroke.Thickness = 3
IconUIStroke.Color = Color3.fromRGB(0,255,255)
IconUIStroke.Parent = IconButton

-- قائمة السكربت
local MenuFrame = Instance.new("Frame")
MenuFrame.Size = UDim2.new(0,240,0,250)
MenuFrame.Position = UDim2.new(0,30,0,90)
MenuFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
MenuFrame.Visible = false
MenuFrame.Parent = ScreenGui

local MenuUICorner = Instance.new("UICorner")
MenuUICorner.CornerRadius = UDim.new(0,15)
MenuUICorner.Parent = MenuFrame

local MenuUIStroke = Instance.new("UIStroke")
MenuUIStroke.Thickness = 3
MenuUIStroke.Color = Color3.fromRGB(0,255,255)
MenuUIStroke.Parent = MenuFrame

-- زر X لإيقاف وحذف السكربت
local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0,25,0,25)
CloseButton.Position = UDim2.new(0,5,0,5)
CloseButton.BackgroundTransparency = 1
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255,0,0)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.TextScaled = true
CloseButton.Parent = MenuFrame

CloseButton.MouseButton1Click:Connect(function()
    if connection then connection:Disconnect() end
    ScreenGui:Destroy()
end)

-- عداد وقت التشغيل
local TimerLabel = Instance.new("TextLabel")
TimerLabel.Size = UDim2.new(0,60,0,25)
TimerLabel.Position = UDim2.new(0,35,0,5)
TimerLabel.BackgroundTransparency = 1
TimerLabel.TextColor3 = Color3.fromRGB(0,255,0)
TimerLabel.Text = "0s"
TimerLabel.Font = Enum.Font.Gotham
TimerLabel.TextScaled = true
TimerLabel.Parent = MenuFrame

-- حقوق KZBR
local RightsLabel = Instance.new("TextLabel")
RightsLabel.Size = UDim2.new(1,0,0,25)
RightsLabel.Position = UDim2.new(0,0,0,35)
RightsLabel.BackgroundTransparency = 1
RightsLabel.TextColor3 = Color3.fromRGB(255,0,0)
RightsLabel.Text = "KZBR"
RightsLabel.Font = Enum.Font.GothamBold
RightsLabel.TextScaled = true
RightsLabel.Parent = MenuFrame

-- زر تبرز تلقائي
local PoopButton = Instance.new("TextButton")
PoopButton.Size = UDim2.new(0,200,0,40)
PoopButton.Position = UDim2.new(0,20,0,65)
PoopButton.BackgroundColor3 = Color3.fromRGB(20,20,20)
PoopButton.TextColor3 = Color3.fromRGB(255,255,255)
PoopButton.Font = Enum.Font.Gotham
PoopButton.TextScaled = true
PoopButton.Text = "تبرز تلقائي"
PoopButton.Parent = MenuFrame

local PoopUICorner = Instance.new("UICorner")
PoopUICorner.CornerRadius = UDim.new(0,12)
PoopUICorner.Parent = PoopButton

local PoopUIStroke = Instance.new("UIStroke")
PoopUIStroke.Thickness = 2
PoopUIStroke.Color = Color3.fromRGB(0,255,255)
PoopUIStroke.Parent = PoopButton

-- زر NoClip
local NoClipButton = Instance.new("TextButton")
NoClipButton.Size = UDim2.new(0,200,0,40)
NoClipButton.Position = UDim2.new(0,20,0,115)
NoClipButton.BackgroundColor3 = Color3.fromRGB(20,20,20)
NoClipButton.TextColor3 = Color3.fromRGB(255,255,255)
NoClipButton.Font = Enum.Font.Gotham
NoClipButton.TextScaled = true
NoClipButton.Text = "تفعيل اختراق الجدران"
NoClipButton.Parent = MenuFrame

local NoClipUICorner = Instance.new("UICorner")
NoClipUICorner.CornerRadius = UDim.new(0,12)
NoClipUICorner.Parent = NoClipButton

local NoClipUIStroke = Instance.new("UIStroke")
NoClipUIStroke.Thickness = 2
NoClipUIStroke.Color = Color3.fromRGB(0,255,255)
NoClipUIStroke.Parent = NoClipButton

-- زر تغيير اللغة
local LangButton = Instance.new("TextButton")
LangButton.Size = UDim2.new(0,200,0,40)
LangButton.Position = UDim2.new(0,20,0,165)
LangButton.BackgroundColor3 = Color3.fromRGB(30,30,30)
LangButton.TextColor3 = Color3.fromRGB(255,255,255)
LangButton.Font = Enum.Font.Gotham
LangButton.TextScaled = true
LangButton.Text = "اللغة: العربية"
LangButton.Parent = MenuFrame

local LangUICorner = Instance.new("UICorner")
LangUICorner.CornerRadius = UDim.new(0,12)
LangUICorner.Parent = LangButton

local LangUIStroke = Instance.new("UIStroke")
LangUIStroke.Thickness = 2
LangUIStroke.Color = Color3.fromRGB(0,255,255)
LangUIStroke.Parent = LangButton

-- قائمة الرابط
local LinkFrame = Instance.new("Frame")
LinkFrame.Size = UDim2.new(0,240,0,150)
LinkFrame.Position = UDim2.new(0,30,0,90)
LinkFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
LinkFrame.Visible = false
LinkFrame.Parent = ScreenGui

local LinkUICorner = Instance.new("UICorner")
LinkUICorner.CornerRadius = UDim.new(0,15)
LinkUICorner.Parent = LinkFrame

local LinkUIStroke = Instance.new("UIStroke")
LinkUIStroke.Thickness = 2
LinkUIStroke.Color = Color3.fromRGB(0,255,255)
LinkUIStroke.Parent = LinkFrame

local LinkTextBox = Instance.new("TextBox")
LinkTextBox.Size = UDim2.new(0,200,0,30)
LinkTextBox.Position = UDim2.new(0,20,0,50)
LinkTextBox.BackgroundColor3 = Color3.fromRGB(30,30,30)
LinkTextBox.TextColor3 = Color3.fromRGB(255,255,255)
LinkTextBox.Text = "https://t.me/KZBR7"
LinkTextBox.ClearTextOnFocus = false
LinkTextBox.Font = Enum.Font.Gotham
LinkTextBox.TextScaled = true
LinkTextBox.Parent = LinkFrame

local CopyButton = Instance.new("TextButton")
CopyButton.Size = UDim2.new(0,80,0,30)
CopyButton.Position = UDim2.new(0,20,0,90)
CopyButton.BackgroundColor3 = Color3.fromRGB(20,20,20)
CopyButton.TextColor3 = Color3.fromRGB(255,255,255)
CopyButton.Font = Enum.Font.Gotham
CopyButton.TextScaled = true
CopyButton.Text = "نسخ"
CopyButton.Parent = LinkFrame

local BackButton = Instance.new("TextButton")
BackButton.Size = UDim2.new(0,80,0,30)
BackButton.Position = UDim2.new(0,140,0,90)
BackButton.BackgroundColor3 = Color3.fromRGB(20,20,20)
BackButton.TextColor3 = Color3.fromRGB(255,255,255)
BackButton.Font = Enum.Font.Gotham
BackButton.TextScaled = true
BackButton.Text = "رجوع"
BackButton.Parent = LinkFrame

-- وظائف القوائم والأزرار
IconButton.MouseButton1Click:Connect(function()
    MenuFrame.Visible = not MenuFrame.Visible
    LinkFrame.Visible = false
end)

BackButton.MouseButton1Click:Connect(function()
    LinkFrame.Visible = false
    MenuFrame.Visible = true
end)

CopyButton.MouseButton1Click:Connect(function()
    setclipboard(LinkTextBox.Text)
    if language=="ar" then
        game.StarterGui:SetCore("SendNotification",{Title="KZBR";Text="الصق الرابط في المتصفح";Duration=3})
    else
        game.StarterGui:SetCore("SendNotification",{Title="KZBR";Text="Paste the link in browser";Duration=3})
    end
end)

-- زر فتح الرابط
local OpenLinkButton = Instance.new("TextButton")
OpenLinkButton.Size = UDim2.new(0,30,0,30)
OpenLinkButton.Position = UDim2.new(0,200,0,5)
OpenLinkButton.BackgroundTransparency = 1
OpenLinkButton.Text = "‹"
OpenLinkButton.TextColor3 = Color3.fromRGB(0,255,255)
OpenLinkButton.Font = Enum.Font.GothamBold
OpenLinkButton.TextScaled = true
OpenLinkButton.Parent = MenuFrame

OpenLinkButton.MouseButton1Click:Connect(function()
    MenuFrame.Visible = false
    LinkFrame.Visible = true
end)

-- وظائف التبرز التلقائي
local function runPoopScript()
    return RunService.RenderStepped:Connect(function()
        if enabled then
            local StartPoop = ReplicatedStorage:WaitForChild("StartPoopMinigameServer")
            local PoopBrain = ReplicatedStorage:WaitForChild("PoopBrainrotEvent")
            local PoopSuccess = ReplicatedStorage:WaitForChild("PoopSuccessEvent")
            StartPoop:FireServer()
            for i=1,15 do
                PoopBrain:FireServer(2,6)
            end
            PoopSuccess:FireServer()
        end
    end)
end

PoopButton.MouseButton1Click:Connect(function()
    enabled = not enabled
    if enabled then
        PoopButton.Text = language=="ar" and "إيقاف التبرز" or "Stop Poop"
        connection = runPoopScript()
    else
        PoopButton.Text = language=="ar" and "تبرز تلقائي" or "Auto Poop"
        if connection then connection:Disconnect() end
    end
end)

-- تفعيل/إيقاف NoClip
NoClipButton.MouseButton1Click:Connect(function()
    noclipEnabled = not noclipEnabled
    NoClipButton.Text = noclipEnabled and (language=="ar" and "إيقاف اختراق الجدران" or "Disable NoClip")
                                           or (language=="ar" and "تفعيل اختراق الجدران" or "Enable NoClip")
end)

RunService.RenderStepped:Connect(function()
    if noclipEnabled and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        for _, part in pairs(LocalPlayer.Character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    elseif LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
    -- تحديث العداد
    if enabled then
        elapsedTime = elapsedTime + RunService.RenderStepped:Wait()
        TimerLabel.Text = math.floor(elapsedTime).."s"
    end
end)

-- تغيير اللغة
LangButton.MouseButton1Click:Connect(function()
    if language=="ar" then
        language="en"
        LangButton.Text="Language: English"
        PoopButton.Text = enabled and "Stop Poop" or "Auto Poop"
        NoClipButton.Text = noclipEnabled and "Disable NoClip" or "Enable NoClip"
    else
        language="ar"
        LangButton.Text="اللغة: العربية"
        PoopButton.Text = enabled and "إيقاف التبرز" or "تبرز تلقائي"
        NoClipButton.Text = noclipEnabled and "إيقاف اختراق الجدران" or "تفعيل اختراق الجدران"
    end
end)

-- أشعار كل 25 ثانية
spawn(function()
    while true do
        wait(25)
        if language=="ar" then
            game.StarterGui:SetCore("SendNotification",{Title="KZBR";Text="اللهم صلِ على محمد وآل محمد";Duration=3})
        else
            game.StarterGui:SetCore("SendNotification",{Title="KZBR";Text="Pray for Muhammad and his family";Duration=3})
        end
    end
end)