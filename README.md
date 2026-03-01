-- ScriptBlox UI - Improved "This Game" Search
-- Matches scripts more accurately like the original website

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Destroy existing UI
if PlayerGui:FindFirstChild("ScriptBloxUI") then
    PlayerGui.ScriptBloxUI:Destroy()
end

-- Settings
local UITransparency = 0.3

-- Colors
local Colors = {
    Background = Color3.fromRGB(17, 17, 27),
    Secondary = Color3.fromRGB(24, 24, 37),
    Card = Color3.fromRGB(30, 30, 46),
    Primary = Color3.fromRGB(137, 180, 250),
    Green = Color3.fromRGB(166, 227, 161),
    Red = Color3.fromRGB(243, 139, 168),
    Yellow = Color3.fromRGB(249, 226, 175),
    Orange = Color3.fromRGB(250, 179, 135),
    Purple = Color3.fromRGB(203, 166, 247),
    Teal = Color3.fromRGB(148, 226, 213),
    Pink = Color3.fromRGB(245, 194, 231),
    Cyan = Color3.fromRGB(137, 220, 235),
    Text = Color3.fromRGB(205, 214, 244),
    SubText = Color3.fromRGB(147, 153, 178),
    Border = Color3.fromRGB(49, 50, 68),
    Like = Color3.fromRGB(255, 85, 85),
    Dislike = Color3.fromRGB(150, 150, 150),
}

-- State
local State = {
    currentPage = 1,
    maxPerPage = 20,
    totalPages = 1,
    isLoading = false,
    hasMore = true,
    currentQuery = nil,
    currentMode = nil,
    currentGameId = nil,
    currentGameName = nil,
    isGameSearch = false,
    loadedScripts = {},
    currentScript = "",
    currentKeyLink = "",
    currentScriptUrl = "",
    currentSlug = "",
    totalLoaded = 0,
    isMinimized = false,
    totalScriptsForGame = 0
}

-- Helper Functions
local function FormatNumber(num)
    if not num or num == 0 then return "0" end
    if num >= 1000000 then
        return string.format("%.1fM", num / 1000000):gsub("%.0M", "M")
    elseif num >= 1000 then
        return string.format("%.1fK", num / 1000):gsub("%.0K", "K")
    end
    return tostring(num)
end

local function GetLikePercentage(likes, dislikes)
    local total = (likes or 0) + (dislikes or 0)
    if total == 0 then return 100 end
    return math.floor(((likes or 0) / total) * 100)
end

local function FormatTimeAgo(dateString)
    if not dateString then return "?" end
    local ok, result = pcall(function()
        local y, mo, d, h, mi, s = dateString:match("(%d+)-(%d+)-(%d+)T(%d+):(%d+):(%d+)")
        if not y then return "?" end
        local scriptTime = os.time({year=tonumber(y), month=tonumber(mo), day=tonumber(d), hour=tonumber(h), min=tonumber(mi), sec=tonumber(s)})
        local diff = os.time() - scriptTime
        if diff < 60 then return "now"
        elseif diff < 3600 then return math.floor(diff/60).."m"
        elseif diff < 86400 then return math.floor(diff/3600).."h"
        elseif diff < 604800 then return math.floor(diff/86400).."d"
        else return math.floor(diff/604800).."w" end
    end)
    return ok and result or "?"
end

local function GetScriptUrl(slug)
    return slug and slug ~= "" and ("https://scriptblox.com/script/"..slug) or ""
end

local function GetCurrentGameInfo()
    local gameId = game.PlaceId
    local universeId = game.GameId
    local gameName = "Unknown Game"
    
    pcall(function()
        local info = MarketplaceService:GetProductInfo(gameId)
        if info and info.Name then 
            gameName = info.Name 
        end
    end)
    
    return gameId, gameName, universeId
end

-- Screen size and joystick detection
local function getScreenSize()
    local camera = workspace.CurrentCamera
    return camera and camera.ViewportSize or Vector2.new(1920, 1080)
end

local function isInMobileControlZone(position)
    local screenSize = getScreenSize()
    local inJoystick = position.X < screenSize.X * 0.4 and position.Y > screenSize.Y * 0.5
    local inJump = position.X > screenSize.X * 0.65 and position.Y > screenSize.Y * 0.6
    return inJoystick or inJump
end

-- HTTP Request
local function HttpRequest(url)
    local success, result = pcall(function()
        if syn and syn.request then
            return HttpService:JSONDecode(syn.request({Url = url, Method = "GET"}).Body)
        elseif http_request then
            return HttpService:JSONDecode(http_request({Url = url, Method = "GET"}).Body)
        elseif request then
            return HttpService:JSONDecode(request({Url = url, Method = "GET"}).Body)
        elseif http and http.request then
            return HttpService:JSONDecode(http.request({Url = url, Method = "GET"}).Body)
        end
        return nil
    end)
    return success and result or nil
end

-- Create ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ScriptBloxUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 5
ScreenGui.Parent = PlayerGui

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Name = "Main"
MainFrame.Size = UDim2.new(0, 520, 0, 420)
MainFrame.Position = UDim2.new(0.5, -260, 0.5, -210)
MainFrame.BackgroundColor3 = Colors.Background
MainFrame.BackgroundTransparency = UITransparency
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", MainFrame).Color = Colors.Border

-- Toggle Button
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Name = "ToggleButton"
ToggleBtn.Size = UDim2.new(0, 60, 0, 60)
ToggleBtn.Position = UDim2.new(1, -80, 0.5, -30)
ToggleBtn.BackgroundColor3 = Colors.Primary
ToggleBtn.Text = "📜"
ToggleBtn.TextSize = 28
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextColor3 = Colors.Background
ToggleBtn.Visible = false
ToggleBtn.ZIndex = 100
ToggleBtn.Parent = ScreenGui

Instance.new("UICorner", ToggleBtn).CornerRadius = UDim.new(0, 15)
Instance.new("UIStroke", ToggleBtn).Color = Colors.Text

-- Toggle drag system
local toggleDragging = false
local toggleDragStart, toggleStartPos

ToggleBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if isInMobileControlZone(input.Position) then return end
        toggleDragging = true
        toggleDragStart = Vector2.new(input.Position.X, input.Position.Y)
        toggleStartPos = ToggleBtn.Position
    end
end)

ToggleBtn.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if toggleDragging then
            local delta = Vector2.new(input.Position.X, input.Position.Y) - toggleDragStart
            if delta.Magnitude < 10 then
                MainFrame.Visible = true
                ToggleBtn.Visible = false
            end
            toggleDragging = false
        end
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if toggleDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        if isInMobileControlZone(input.Position) then return end
        local delta = Vector2.new(input.Position.X, input.Position.Y) - toggleDragStart
        ToggleBtn.Position = UDim2.new(toggleStartPos.X.Scale, toggleStartPos.X.Offset + delta.X, toggleStartPos.Y.Scale, toggleStartPos.Y.Offset + delta.Y)
    end
end)

-- Header
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 45)
Header.BackgroundColor3 = Colors.Secondary
Header.BackgroundTransparency = UITransparency
Header.Parent = MainFrame

Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 8)

-- Header drag
local headerDragging = false
local headerDragStart, headerStartPos

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        if isInMobileControlZone(input.Position) then return end
        headerDragging = true
        headerDragStart = Vector2.new(input.Position.X, input.Position.Y)
        headerStartPos = MainFrame.Position
    end
end)

Header.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        headerDragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if headerDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        if isInMobileControlZone(input.Position) then return end
        local delta = Vector2.new(input.Position.X, input.Position.Y) - headerDragStart
        MainFrame.Position = UDim2.new(headerStartPos.X.Scale, headerStartPos.X.Offset + delta.X, headerStartPos.Y.Scale, headerStartPos.Y.Offset + delta.Y)
    end
end)

-- Logo
local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(0, 100, 0, 45)
Logo.Position = UDim2.new(0, 10, 0, 0)
Logo.BackgroundTransparency = 1
Logo.Text = "📜 ScriptBlox"
Logo.TextColor3 = Colors.Text
Logo.TextSize = 14
Logo.Font = Enum.Font.GothamBold
Logo.TextXAlignment = Enum.TextXAlignment.Left
Logo.Parent = Header

-- Search
local SearchFrame = Instance.new("Frame")
SearchFrame.Size = UDim2.new(0, 200, 0, 28)
SearchFrame.Position = UDim2.new(0, 115, 0.5, -14)
SearchFrame.BackgroundColor3 = Colors.Background
SearchFrame.BackgroundTransparency = UITransparency
SearchFrame.Parent = Header

Instance.new("UICorner", SearchFrame).CornerRadius = UDim.new(0, 6)

local SearchBox = Instance.new("TextBox")
SearchBox.Size = UDim2.new(1, -35, 1, 0)
SearchBox.Position = UDim2.new(0, 8, 0, 0)
SearchBox.BackgroundTransparency = 1
SearchBox.PlaceholderText = "Search scripts..."
SearchBox.PlaceholderColor3 = Colors.SubText
SearchBox.TextColor3 = Colors.Text
SearchBox.TextSize = 11
SearchBox.Font = Enum.Font.Gotham
SearchBox.TextXAlignment = Enum.TextXAlignment.Left
SearchBox.ClearTextOnFocus = false
SearchBox.Parent = SearchFrame

local SearchBtn = Instance.new("TextButton")
SearchBtn.Size = UDim2.new(0, 28, 1, 0)
SearchBtn.Position = UDim2.new(1, -28, 0, 0)
SearchBtn.BackgroundColor3 = Colors.Primary
SearchBtn.Text = "→"
SearchBtn.TextColor3 = Colors.Background
SearchBtn.TextSize = 14
SearchBtn.Font = Enum.Font.GothamBold
SearchBtn.Parent = SearchFrame

Instance.new("UICorner", SearchBtn).CornerRadius = UDim.new(0, 6)

-- Close Button
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 24, 0, 24)
CloseBtn.Position = UDim2.new(1, -32, 0.5, -12)
CloseBtn.BackgroundColor3 = Colors.Red
CloseBtn.Text = "×"
CloseBtn.TextColor3 = Colors.Text
CloseBtn.TextSize = 16
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = Header

Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(1, 0)

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- Minimize Button
local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 24, 0, 24)
MinBtn.Position = UDim2.new(1, -60, 0.5, -12)
MinBtn.BackgroundColor3 = Colors.Yellow
MinBtn.Text = "-"
MinBtn.TextColor3 = Colors.Background
MinBtn.TextSize = 18
MinBtn.Font = Enum.Font.GothamBold
MinBtn.Parent = Header

Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(1, 0)

MinBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    ToggleBtn.Visible = true
end)

-- Tab Bar
local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, 0, 0, 32)
TabBar.Position = UDim2.new(0, 0, 0, 45)
TabBar.BackgroundColor3 = Colors.Secondary
TabBar.BackgroundTransparency = UITransparency
TabBar.Parent = MainFrame

local TabLayout = Instance.new("UIListLayout")
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.Padding = UDim.new(0, 6)
TabLayout.VerticalAlignment = Enum.VerticalAlignment.Center
TabLayout.Parent = TabBar

local TabPadding = Instance.new("UIPadding")
TabPadding.PaddingLeft = UDim.new(0, 8)
TabPadding.Parent = TabBar

-- Free Tab
local FreeTab = Instance.new("TextButton")
FreeTab.Size = UDim2.new(0, 55, 0, 22)
FreeTab.BackgroundColor3 = Colors.Green
FreeTab.Text = "✨ Free"
FreeTab.TextColor3 = Colors.Background
FreeTab.TextSize = 10
FreeTab.Font = Enum.Font.GothamBold
FreeTab.Parent = TabBar

Instance.new("UICorner", FreeTab).CornerRadius = UDim.new(0, 5)

-- This Game Tab
local ThisGameTab = Instance.new("TextButton")
ThisGameTab.Size = UDim2.new(0, 75, 0, 22)
ThisGameTab.BackgroundColor3 = Colors.Cyan
ThisGameTab.Text = "🎯 This Game"
ThisGameTab.TextColor3 = Colors.Background
ThisGameTab.TextSize = 10
ThisGameTab.Font = Enum.Font.GothamBold
ThisGameTab.Parent = TabBar

Instance.new("UICorner", ThisGameTab).CornerRadius = UDim.new(0, 5)

-- Refresh Tab
local RefreshTab = Instance.new("TextButton")
RefreshTab.Size = UDim2.new(0, 65, 0, 22)
RefreshTab.BackgroundColor3 = Colors.Orange
RefreshTab.Text = "🔄 Refresh"
RefreshTab.TextColor3 = Colors.Background
RefreshTab.TextSize = 10
RefreshTab.Font = Enum.Font.GothamBold
RefreshTab.Parent = TabBar

Instance.new("UICorner", RefreshTab).CornerRadius = UDim.new(0, 5)

-- Status
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(0, 180, 0, 22)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = "🔍 Search or click a tab"
StatusLabel.TextColor3 = Colors.SubText
StatusLabel.TextSize = 9
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left
StatusLabel.Parent = TabBar

-- Game Info Bar
local GameInfoBar = Instance.new("Frame")
GameInfoBar.Size = UDim2.new(1, 0, 0, 20)
GameInfoBar.Position = UDim2.new(0, 0, 0, 77)
GameInfoBar.BackgroundColor3 = Colors.Cyan
GameInfoBar.BackgroundTransparency = 0.85
GameInfoBar.Parent = MainFrame

local GameInfoLabel = Instance.new("TextLabel")
GameInfoLabel.Size = UDim2.new(1, -16, 1, 0)
GameInfoLabel.Position = UDim2.new(0, 8, 0, 0)
GameInfoLabel.BackgroundTransparency = 1
GameInfoLabel.Text = "🎮 Loading game info..."
GameInfoLabel.TextColor3 = Colors.Cyan
GameInfoLabel.TextSize = 9
GameInfoLabel.Font = Enum.Font.GothamMedium
GameInfoLabel.TextXAlignment = Enum.TextXAlignment.Left
GameInfoLabel.TextTruncate = Enum.TextTruncate.AtEnd
GameInfoLabel.Parent = GameInfoBar

-- Store game info globally
local CurrentGameId, CurrentGameName, CurrentUniverseId = 0, "", 0

task.spawn(function()
    CurrentGameId, CurrentGameName, CurrentUniverseId = GetCurrentGameInfo()
    GameInfoLabel.Text = "🎮 " .. CurrentGameName .. " (ID: " .. CurrentGameId .. ")"
end)

-- Content
local Content = Instance.new("ScrollingFrame")
Content.Size = UDim2.new(1, -16, 1, -105)
Content.Position = UDim2.new(0, 8, 0, 100)
Content.BackgroundTransparency = 1
Content.ScrollBarThickness = 4
Content.ScrollBarImageColor3 = Colors.Primary
Content.CanvasSize = UDim2.new(0, 0, 0, 0)
Content.Parent = MainFrame

local GridLayout = Instance.new("UIGridLayout")
GridLayout.CellSize = UDim2.new(0, 160, 0, 175)
GridLayout.CellPadding = UDim2.new(0, 6, 0, 6)
GridLayout.SortOrder = Enum.SortOrder.LayoutOrder
GridLayout.Parent = Content

-- Loading Frame
local LoadingFrame = Instance.new("Frame")
LoadingFrame.Size = UDim2.new(1, 0, 1, 0)
LoadingFrame.BackgroundColor3 = Colors.Background
LoadingFrame.BackgroundTransparency = 0.5
LoadingFrame.Visible = false
LoadingFrame.ZIndex = 50
LoadingFrame.Parent = MainFrame

local LoadingText = Instance.new("TextLabel")
LoadingText.Size = UDim2.new(1, 0, 1, 0)
LoadingText.BackgroundTransparency = 1
LoadingText.Text = "🔄 Loading..."
LoadingText.TextColor3 = Colors.Primary
LoadingText.TextSize = 18
LoadingText.Font = Enum.Font.GothamBold
LoadingText.ZIndex = 51
LoadingText.Parent = LoadingFrame

-- Modal
local ModalOverlay = Instance.new("Frame")
ModalOverlay.Size = UDim2.new(1, 0, 1, 0)
ModalOverlay.BackgroundColor3 = Color3.new(0, 0, 0)
ModalOverlay.BackgroundTransparency = 0.5
ModalOverlay.Visible = false
ModalOverlay.ZIndex = 60
ModalOverlay.Parent = MainFrame

local Modal = Instance.new("Frame")
Modal.Size = UDim2.new(0, 440, 0, 340)
Modal.Position = UDim2.new(0.5, -220, 0.5, -170)
Modal.BackgroundColor3 = Colors.Card
Modal.BackgroundTransparency = UITransparency
Modal.ZIndex = 61
Modal.Parent = ModalOverlay

Instance.new("UICorner", Modal).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", Modal).Color = Colors.Border

-- Modal Header
local ModalHeader = Instance.new("Frame")
ModalHeader.Size = UDim2.new(1, 0, 0, 35)
ModalHeader.BackgroundColor3 = Colors.Secondary
ModalHeader.BackgroundTransparency = UITransparency
ModalHeader.ZIndex = 62
ModalHeader.Parent = Modal

Instance.new("UICorner", ModalHeader).CornerRadius = UDim.new(0, 8)

local ModalTitle = Instance.new("TextLabel")
ModalTitle.Size = UDim2.new(1, -50, 1, 0)
ModalTitle.Position = UDim2.new(0, 10, 0, 0)
ModalTitle.BackgroundTransparency = 1
ModalTitle.Text = "📜 Script Viewer"
ModalTitle.TextColor3 = Colors.Text
ModalTitle.TextSize = 12
ModalTitle.Font = Enum.Font.GothamBold
ModalTitle.TextXAlignment = Enum.TextXAlignment.Left
ModalTitle.TextTruncate = Enum.TextTruncate.AtEnd
ModalTitle.ZIndex = 62
ModalTitle.Parent = ModalHeader

local ModalClose = Instance.new("TextButton")
ModalClose.Size = UDim2.new(0, 25, 0, 25)
ModalClose.Position = UDim2.new(1, -30, 0.5, -12)
ModalClose.BackgroundColor3 = Colors.Red
ModalClose.Text = "×"
ModalClose.TextColor3 = Colors.Text
ModalClose.TextSize = 14
ModalClose.Font = Enum.Font.GothamBold
ModalClose.ZIndex = 63
ModalClose.Parent = ModalHeader

Instance.new("UICorner", ModalClose).CornerRadius = UDim.new(0, 6)

ModalClose.MouseButton1Click:Connect(function()
    ModalOverlay.Visible = false
end)

-- Modal Info Bar
local ModalInfo = Instance.new("Frame")
ModalInfo.Size = UDim2.new(1, -16, 0, 20)
ModalInfo.Position = UDim2.new(0, 8, 0, 40)
ModalInfo.BackgroundTransparency = 1
ModalInfo.ZIndex = 62
ModalInfo.Parent = Modal

local GameBadge = Instance.new("TextLabel")
GameBadge.Size = UDim2.new(0, 120, 0, 16)
GameBadge.BackgroundColor3 = Colors.Primary
GameBadge.BackgroundTransparency = 0.7
GameBadge.Text = "🎮 Game"
GameBadge.TextColor3 = Colors.Primary
GameBadge.TextSize = 8
GameBadge.Font = Enum.Font.GothamMedium
GameBadge.TextTruncate = Enum.TextTruncate.AtEnd
GameBadge.ZIndex = 62
GameBadge.Parent = ModalInfo

Instance.new("UICorner", GameBadge).CornerRadius = UDim.new(0, 4)

local StatusBadge = Instance.new("TextLabel")
StatusBadge.Size = UDim2.new(0, 55, 0, 16)
StatusBadge.Position = UDim2.new(0, 125, 0, 0)
StatusBadge.BackgroundColor3 = Colors.Green
StatusBadge.Text = "✓ Working"
StatusBadge.TextColor3 = Colors.Background
StatusBadge.TextSize = 7
StatusBadge.Font = Enum.Font.GothamBold
StatusBadge.ZIndex = 62
StatusBadge.Parent = ModalInfo

Instance.new("UICorner", StatusBadge).CornerRadius = UDim.new(0, 4)

local ModalLikesLabel = Instance.new("TextLabel")
ModalLikesLabel.Size = UDim2.new(0, 120, 0, 16)
ModalLikesLabel.Position = UDim2.new(0, 185, 0, 0)
ModalLikesLabel.BackgroundTransparency = 1
ModalLikesLabel.Text = "❤️ 0 | 👎 0"
ModalLikesLabel.TextColor3 = Colors.SubText
ModalLikesLabel.TextSize = 9
ModalLikesLabel.Font = Enum.Font.GothamMedium
ModalLikesLabel.TextXAlignment = Enum.TextXAlignment.Left
ModalLikesLabel.ZIndex = 62
ModalLikesLabel.Parent = ModalInfo

-- Script Scroll
local ScriptScroll = Instance.new("ScrollingFrame")
ScriptScroll.Size = UDim2.new(1, -16, 1, -130)
ScriptScroll.Position = UDim2.new(0, 8, 0, 65)
ScriptScroll.BackgroundColor3 = Colors.Background
ScriptScroll.BackgroundTransparency = UITransparency
ScriptScroll.ScrollBarThickness = 4
ScriptScroll.ScrollBarImageColor3 = Colors.Primary
ScriptScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
ScriptScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
ScriptScroll.ZIndex = 62
ScriptScroll.Parent = Modal

Instance.new("UICorner", ScriptScroll).CornerRadius = UDim.new(0, 6)

local ScriptCode = Instance.new("TextLabel")
ScriptCode.Size = UDim2.new(1, -10, 0, 0)
ScriptCode.Position = UDim2.new(0, 5, 0, 5)
ScriptCode.BackgroundTransparency = 1
ScriptCode.Text = ""
ScriptCode.TextColor3 = Colors.Green
ScriptCode.TextSize = 9
ScriptCode.Font = Enum.Font.Code
ScriptCode.TextXAlignment = Enum.TextXAlignment.Left
ScriptCode.TextYAlignment = Enum.TextYAlignment.Top
ScriptCode.TextWrapped = true
ScriptCode.AutomaticSize = Enum.AutomaticSize.Y
ScriptCode.ZIndex = 62
ScriptCode.Parent = ScriptScroll

-- Modal Buttons
local ModalButtons = Instance.new("Frame")
ModalButtons.Size = UDim2.new(1, -16, 0, 50)
ModalButtons.Position = UDim2.new(0, 8, 1, -58)
ModalButtons.BackgroundTransparency = 1
ModalButtons.ZIndex = 62
ModalButtons.Parent = Modal

local CopyScriptBtn = Instance.new("TextButton")
CopyScriptBtn.Size = UDim2.new(0.32, -2, 0, 22)
CopyScriptBtn.BackgroundColor3 = Colors.Secondary
CopyScriptBtn.Text = "📋 Copy"
CopyScriptBtn.TextColor3 = Colors.Text
CopyScriptBtn.TextSize = 10
CopyScriptBtn.Font = Enum.Font.GothamMedium
CopyScriptBtn.ZIndex = 63
CopyScriptBtn.Parent = ModalButtons

Instance.new("UICorner", CopyScriptBtn).CornerRadius = UDim.new(0, 5)

local ExecuteBtn = Instance.new("TextButton")
ExecuteBtn.Size = UDim2.new(0.32, -2, 0, 22)
ExecuteBtn.Position = UDim2.new(0.33, 0, 0, 0)
ExecuteBtn.BackgroundColor3 = Colors.Primary
ExecuteBtn.Text = "▶ Execute"
ExecuteBtn.TextColor3 = Colors.Background
ExecuteBtn.TextSize = 10
ExecuteBtn.Font = Enum.Font.GothamBold
ExecuteBtn.ZIndex = 63
ExecuteBtn.Parent = ModalButtons

Instance.new("UICorner", ExecuteBtn).CornerRadius = UDim.new(0, 5)

local CopyUrlBtn = Instance.new("TextButton")
CopyUrlBtn.Size = UDim2.new(0.32, -2, 0, 22)
CopyUrlBtn.Position = UDim2.new(0.66, 0, 0, 0)
CopyUrlBtn.BackgroundColor3 = Colors.Pink
CopyUrlBtn.Text = "🔗 URL"
CopyUrlBtn.TextColor3 = Colors.Background
CopyUrlBtn.TextSize = 10
CopyUrlBtn.Font = Enum.Font.GothamBold
CopyUrlBtn.ZIndex = 63
CopyUrlBtn.Parent = ModalButtons

Instance.new("UICorner", CopyUrlBtn).CornerRadius = UDim.new(0, 5)

CopyScriptBtn.MouseButton1Click:Connect(function()
    pcall(function()
        if setclipboard then setclipboard(State.currentScript)
        elseif toclipboard then toclipboard(State.currentScript) end
    end)
    CopyScriptBtn.Text = "✓ Copied!"
    task.delay(1, function() CopyScriptBtn.Text = "📋 Copy" end)
end)

ExecuteBtn.MouseButton1Click:Connect(function()
    ExecuteBtn.Text = "⏳..."
    task.spawn(function()
        local ok = pcall(function() loadstring(State.currentScript)() end)
        ExecuteBtn.Text = ok and "✓ Done!" or "✕ Error"
        task.delay(1, function() ExecuteBtn.Text = "▶ Execute" end)
    end)
end)

CopyUrlBtn.MouseButton1Click:Connect(function()
    if State.currentScriptUrl ~= "" then
        pcall(function()
            if setclipboard then setclipboard(State.currentScriptUrl)
            elseif toclipboard then toclipboard(State.currentScriptUrl) end
        end)
        CopyUrlBtn.Text = "✓"
        task.delay(1, function() CopyUrlBtn.Text = "🔗 URL" end)
    end
end)

-- Update canvas
local function UpdateCanvas()
    task.defer(function()
        Content.CanvasSize = UDim2.new(0, 0, 0, GridLayout.AbsoluteContentSize.Y + 10)
    end)
end

-- Clear content
local function ClearContent()
    for _, child in pairs(Content:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
    State.totalLoaded = 0
    State.loadedScripts = {}
end

-- Reset state
local function ResetState()
    State.currentPage = 1
    State.isLoading = false
    State.hasMore = true
    State.totalPages = 1
    State.currentGameId = nil
    State.currentGameName = nil
    State.isGameSearch = false
    State.totalScriptsForGame = 0
end

-- Filter scripts by game ID
local function FilterScriptsByGame(scripts, targetGameId)
    local filtered = {}
    for _, script in ipairs(scripts) do
        if script.game then
            local scriptGameId = script.game.gameId or script.game.placeId or script.game.id
            if scriptGameId and tonumber(scriptGameId) == tonumber(targetGameId) then
                table.insert(filtered, script)
            end
        end
    end
    return filtered
end

-- Create card
local function CreateCard(data, index)
    local id = data._id or data.slug or tostring(index)..tostring(tick())
    if State.loadedScripts[id] then return end
    State.loadedScripts[id] = true
    State.totalLoaded = State.totalLoaded + 1
    
    local hasKey = data.key or data.keySystem or data.hasKey or false
    local keyLink = data.keyLink or data.key_link or ""
    local slug = data.slug or ""
    local scriptUrl = GetScriptUrl(slug)
    
    local likes = data.likes or data.likeCount or 0
    local dislikes = data.dislikes or data.dislikeCount or 0
    local views = data.views or 0
    local likePercentage = GetLikePercentage(likes, dislikes)
    
    local gameId, gameName = nil, "Universal"
    if data.game then
        gameId = data.game.gameId or data.game.placeId or data.game.id
        gameName = data.game.name or "Unknown"
    end
    
    local uploadTime = FormatTimeAgo(data.createdAt or data.updatedAt)
    local imageUrl = data.game and data.game.imageUrl and ("https://scriptblox.com"..data.game.imageUrl) or nil
    
    -- Check if this script matches current game (for highlighting)
    local isCurrentGame = gameId and tonumber(gameId) == tonumber(CurrentGameId)
    
    local card = Instance.new("Frame")
    card.Name = "Card_"..State.totalLoaded
    card.BackgroundColor3 = Colors.Card
    card.BackgroundTransparency = UITransparency
    card.LayoutOrder = State.totalLoaded
    card.Parent = Content
    
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 6)
    local cardStroke = Instance.new("UIStroke", card)
    cardStroke.Color = isCurrentGame and Colors.Cyan or Colors.Border
    cardStroke.Transparency = UITransparency
    cardStroke.Thickness = isCurrentGame and 2 or 1
    
    -- Image
    local imgArea = Instance.new("Frame")
    imgArea.Size = UDim2.new(1, 0, 0, 50)
    imgArea.BackgroundColor3 = Colors.Secondary
    imgArea.ClipsDescendants = true
    imgArea.Parent = card
    
    Instance.new("UICorner", imgArea).CornerRadius = UDim.new(0, 6)
    
    local gameImage = Instance.new("ImageLabel")
    gameImage.Size = UDim2.new(1, 0, 1, 0)
    gameImage.BackgroundTransparency = 1
    gameImage.ScaleType = Enum.ScaleType.Crop
    gameImage.Parent = imgArea
    
    local fallback = Instance.new("TextLabel")
    fallback.Size = UDim2.new(1, 0, 1, 0)
    fallback.BackgroundTransparency = 1
    fallback.Text = "🎮"
    fallback.TextSize = 22
    fallback.Parent = imgArea
    
    task.spawn(function()
        if imageUrl then
            pcall(function()
                gameImage.Image = imageUrl
                task.wait(0.2)
                if gameImage.Image ~= "" then fallback.Visible = false end
            end)
        end
        if fallback.Visible and gameId then
            pcall(function()
                gameImage.Image = "rbxthumb://type=GameIcon&id="..tostring(gameId).."&w=150&h=150"
                task.wait(0.2)
                if gameImage.Image ~= "" then fallback.Visible = false end
            end)
        end
    end)
    
    -- Status badge
    local status = Instance.new("TextLabel")
    status.Size = UDim2.new(0, 42, 0, 12)
    status.Position = UDim2.new(0, 3, 0, 3)
    status.BackgroundColor3 = data.isPatched and Colors.Red or Colors.Green
    status.BackgroundTransparency = 0.15
    status.Text = data.isPatched and "Patched" or "Working"
    status.TextColor3 = Colors.Text
    status.TextSize = 7
    status.Font = Enum.Font.GothamBold
    status.ZIndex = 2
    status.Parent = imgArea
    
    Instance.new("UICorner", status).CornerRadius = UDim.new(0, 3)
    
    -- Key badge
    local keyBadge = Instance.new("TextLabel")
    keyBadge.Size = UDim2.new(0, 35, 0, 12)
    keyBadge.Position = UDim2.new(1, -38, 0, 3)
    keyBadge.BackgroundColor3 = hasKey and Colors.Orange or Colors.Purple
    keyBadge.BackgroundTransparency = 0.15
    keyBadge.Text = hasKey and "🔑Key" or "🔓Free"
    keyBadge.TextColor3 = Colors.Text
    keyBadge.TextSize = 6
    keyBadge.Font = Enum.Font.GothamBold
    keyBadge.ZIndex = 2
    keyBadge.Parent = imgArea
    
    Instance.new("UICorner", keyBadge).CornerRadius = UDim.new(0, 3)
    
    -- "This Game" indicator badge
    if isCurrentGame and State.isGameSearch then
        local thisGameBadge = Instance.new("TextLabel")
        thisGameBadge.Size = UDim2.new(0, 50, 0, 12)
        thisGameBadge.Position = UDim2.new(0, 3, 1, -15)
        thisGameBadge.BackgroundColor3 = Colors.Cyan
        thisGameBadge.BackgroundTransparency = 0.15
        thisGameBadge.Text = "✓ Match"
        thisGameBadge.TextColor3 = Colors.Background
        thisGameBadge.TextSize = 7
        thisGameBadge.Font = Enum.Font.GothamBold
        thisGameBadge.ZIndex = 2
        thisGameBadge.Parent = imgArea
        
        Instance.new("UICorner", thisGameBadge).CornerRadius = UDim.new(0, 3)
    end
    
    -- Title
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -6, 0, 14)
    title.Position = UDim2.new(0, 3, 0, 52)
    title.BackgroundTransparency = 1
    title.Text = data.title or "Unknown"
    title.TextColor3 = Colors.Text
    title.TextSize = 9
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.TextTruncate = Enum.TextTruncate.AtEnd
    title.Parent = card
    
    -- Game
    local gameLabel = Instance.new("TextLabel")
    gameLabel.Size = UDim2.new(1, -6, 0, 11)
    gameLabel.Position = UDim2.new(0, 3, 0, 66)
    gameLabel.BackgroundTransparency = 1
    gameLabel.Text = "🎮 "..gameName
    gameLabel.TextColor3 = isCurrentGame and Colors.Cyan or Colors.SubText
    gameLabel.TextSize = 7
    gameLabel.Font = Enum.Font.Gotham
    gameLabel.TextXAlignment = Enum.TextXAlignment.Left
    gameLabel.TextTruncate = Enum.TextTruncate.AtEnd
    gameLabel.Parent = card
    
    -- Stats row
    local statsRow = Instance.new("Frame")
    statsRow.Size = UDim2.new(1, -6, 0, 14)
    statsRow.Position = UDim2.new(0, 3, 0, 78)
    statsRow.BackgroundTransparency = 1
    statsRow.Parent = card
    
    local likesText = Instance.new("TextLabel")
    likesText.Size = UDim2.new(1, 0, 1, 0)
    likesText.BackgroundTransparency = 1
    likesText.Text = string.format("❤️%s  👎%s  👁%s", FormatNumber(likes), FormatNumber(dislikes), FormatNumber(views))
    likesText.TextColor3 = Colors.SubText
    likesText.TextSize = 7
    likesText.Font = Enum.Font.Gotham
    likesText.TextXAlignment = Enum.TextXAlignment.Left
    likesText.Parent = statsRow
    
    -- Like bar
    local likeBarBg = Instance.new("Frame")
    likeBarBg.Size = UDim2.new(1, -6, 0, 4)
    likeBarBg.Position = UDim2.new(0, 3, 0, 94)
    likeBarBg.BackgroundColor3 = Colors.Dislike
    likeBarBg.BackgroundTransparency = 0.5
    likeBarBg.Parent = card
    
    Instance.new("UICorner", likeBarBg).CornerRadius = UDim.new(1, 0)
    
    local likeBarFill = Instance.new("Frame")
    likeBarFill.Size = UDim2.new(likePercentage / 100, 0, 1, 0)
    likeBarFill.BackgroundColor3 = likePercentage >= 50 and Colors.Green or Colors.Red
    likeBarFill.Parent = likeBarBg
    
    Instance.new("UICorner", likeBarFill).CornerRadius = UDim.new(1, 0)
    
    -- Time
    local timeLabel = Instance.new("TextLabel")
    timeLabel.Size = UDim2.new(1, -6, 0, 12)
    timeLabel.Position = UDim2.new(0, 3, 0, 100)
    timeLabel.BackgroundTransparency = 1
    timeLabel.Text = "🕐 " .. uploadTime .. " | " .. likePercentage .. "% 👍"
    timeLabel.TextColor3 = Colors.Teal
    timeLabel.TextSize = 7
    timeLabel.Font = Enum.Font.Gotham
    timeLabel.TextXAlignment = Enum.TextXAlignment.Left
    timeLabel.Parent = card
    
    -- Buttons
    local viewBtn = Instance.new("TextButton")
    viewBtn.Size = UDim2.new(0.48, -2, 0, 20)
    viewBtn.Position = UDim2.new(0, 3, 0, 115)
    viewBtn.BackgroundColor3 = Colors.Secondary
    viewBtn.Text = "👁 View"
    viewBtn.TextColor3 = Colors.Text
    viewBtn.TextSize = 8
    viewBtn.Font = Enum.Font.GothamMedium
    viewBtn.Parent = card
    
    Instance.new("UICorner", viewBtn).CornerRadius = UDim.new(0, 5)
    
    local runBtn = Instance.new("TextButton")
    runBtn.Size = UDim2.new(0.48, -2, 0, 20)
    runBtn.Position = UDim2.new(0.5, 1, 0, 115)
    runBtn.BackgroundColor3 = hasKey and Colors.Orange or Colors.Primary
    runBtn.Text = hasKey and "🔑 Run" or "▶ Run"
    runBtn.TextColor3 = Colors.Background
    runBtn.TextSize = 8
    runBtn.Font = Enum.Font.GothamBold
    runBtn.Parent = card
    
    Instance.new("UICorner", runBtn).CornerRadius = UDim.new(0, 5)
    
    local copyBtn = Instance.new("TextButton")
    copyBtn.Size = UDim2.new(1, -6, 0, 18)
    copyBtn.Position = UDim2.new(0, 3, 0, 138)
    copyBtn.BackgroundColor3 = Colors.Pink
    copyBtn.Text = "🔗 Copy URL"
    copyBtn.TextColor3 = Colors.Background
    copyBtn.TextSize = 8
    copyBtn.Font = Enum.Font.GothamBold
    copyBtn.Parent = card
    
    Instance.new("UICorner", copyBtn).CornerRadius = UDim.new(0, 5)
    
    -- Hover
    card.MouseEnter:Connect(function()
        TweenService:Create(cardStroke, TweenInfo.new(0.15), {Color = Colors.Primary}):Play()
    end)
    card.MouseLeave:Connect(function()
        TweenService:Create(cardStroke, TweenInfo.new(0.15), {Color = isCurrentGame and Colors.Cyan or Colors.Border}):Play()
    end)
    
    -- View click
    viewBtn.MouseButton1Click:Connect(function()
        State.currentScript = data.script or "-- No script available"
        State.currentKeyLink = keyLink
        State.currentScriptUrl = scriptUrl
        State.currentSlug = slug
        
        ModalTitle.Text = "📜 " .. (data.title or "Script")
        GameBadge.Text = "🎮 " .. gameName
        StatusBadge.Text = data.isPatched and "✕ Patched" or "✓ Working"
        StatusBadge.BackgroundColor3 = data.isPatched and Colors.Red or Colors.Green
        ModalLikesLabel.Text = string.format("❤️ %s | 👎 %s | %d%%", FormatNumber(likes), FormatNumber(dislikes), likePercentage)
        ScriptCode.Text = State.currentScript
        
        ModalOverlay.Visible = true
    end)
    
    -- Run click
    runBtn.MouseButton1Click:Connect(function()
        local script = data.script or ""
        if script ~= "" then
            runBtn.Text = "⏳..."
            task.spawn(function()
                local ok = pcall(function() loadstring(script)() end)
                runBtn.Text = ok and "✓" or "✕"
                task.delay(1, function() runBtn.Text = hasKey and "🔑 Run" or "▶ Run" end)
            end)
        end
    end)
    
    -- Copy URL click
    copyBtn.MouseButton1Click:Connect(function()
        if scriptUrl ~= "" then
            pcall(function()
                if setclipboard then setclipboard(scriptUrl)
                elseif toclipboard then toclipboard(scriptUrl) end
            end)
            copyBtn.Text = "✓ Copied!"
            task.delay(1, function() copyBtn.Text = "🔗 Copy URL" end)
        end
    end)
end

-- Load more for game search
local function LoadMoreGameScripts()
    if State.isLoading or not State.hasMore then return end
    State.isLoading = true
    
    task.spawn(function()
        local url = string.format(
            "https://scriptblox.com/api/script/search?q=%s&page=%d&max=%d",
            HttpService:UrlEncode(State.currentGameName or ""),
            State.currentPage,
            50 -- Fetch more to filter
        )
        
        local result = HttpRequest(url)
        State.isLoading = false
        
        if result and result.result then
            local scripts = result.result.scripts or {}
            State.totalPages = result.result.totalPages or 1
            
            -- Filter scripts that match our game
            local filteredScripts = FilterScriptsByGame(scripts, State.currentGameId)
            
            if #filteredScripts > 0 then
                for _, data in ipairs(filteredScripts) do
                    CreateCard(data, State.totalLoaded + 1)
                end
                StatusLabel.Text = string.format("🎯 %d scripts for this game", State.totalLoaded)
                UpdateCanvas()
            end
            
            State.currentPage = State.currentPage + 1
            State.hasMore = State.currentPage <= State.totalPages
        end
    end)
end

-- Load more
local function LoadMore()
    if State.isGameSearch then
        LoadMoreGameScripts()
        return
    end
    
    if State.isLoading or not State.hasMore then return end
    State.isLoading = true
    
    task.spawn(function()
        local url
        if State.currentMode then
            url = string.format("https://scriptblox.com/api/script/fetch?page=%d&max=%d&mode=%s", State.currentPage, State.maxPerPage, State.currentMode)
        else
            url = string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=%d", HttpService:UrlEncode(State.currentQuery or ""), State.currentPage, State.maxPerPage)
        end
        
        local result = HttpRequest(url)
        State.isLoading = false
        
        if result and result.result then
            local scripts = result.result.scripts or {}
            State.totalPages = result.result.totalPages or 1
            
            if #scripts > 0 then
                for _, data in ipairs(scripts) do
                    CreateCard(data, State.totalLoaded + 1)
                end
                State.currentPage = State.currentPage + 1
                State.hasMore = State.currentPage <= State.totalPages
                StatusLabel.Text = "📊 " .. State.totalLoaded .. " loaded"
                UpdateCanvas()
            else
                State.hasMore = false
            end
        end
    end)
end

-- Search
local function Search(query, mode)
    ClearContent()
    ResetState()
    LoadingFrame.Visible = true
    StatusLabel.Text = "🔍 Searching..."
    
    State.currentQuery = query
    State.currentMode = mode
    
    task.spawn(function()
        local url
        if mode then
            url = string.format("https://scriptblox.com/api/script/fetch?page=1&max=%d&mode=%s", State.maxPerPage, mode)
        else
            url = string.format("https://scriptblox.com/api/script/search?q=%s&page=1&max=%d", HttpService:UrlEncode(query or ""), State.maxPerPage)
        end
        
        local result = HttpRequest(url)
        LoadingFrame.Visible = false
        
        if result and result.result then
            local scripts = result.result.scripts or {}
            State.totalPages = result.result.totalPages or 1
            
            if #scripts > 0 then
                StatusLabel.Text = "📊 " .. (result.result.total or #scripts) .. " found"
                for i, data in ipairs(scripts) do
                    CreateCard(data, i)
                end
                State.currentPage = 2
                State.hasMore = State.currentPage <= State.totalPages
                UpdateCanvas()
            else
                StatusLabel.Text = "❌ No scripts found"
            end
        else
            StatusLabel.Text = "⚠️ Error loading"
        end
    end)
end

-- Search this game (IMPROVED - like original website)
local function SearchThisGame()
    ClearContent()
    ResetState()
    LoadingFrame.Visible = true
    
    -- Get fresh game info
    local gameId, gameName, universeId = GetCurrentGameInfo()
    CurrentGameId = gameId
    CurrentGameName = gameName
    CurrentUniverseId = universeId
    
    State.currentGameId = gameId
    State.currentGameName = gameName
    State.isGameSearch = true
    State.currentQuery = nil
    State.currentMode = nil
    
    StatusLabel.Text = "🎯 Searching for " .. gameName .. "..."
    GameInfoLabel.Text = "🎮 " .. gameName .. " (ID: " .. gameId .. ")"
    
    task.spawn(function()
        local allMatchingScripts = {}
        local searchTerms = {}
        
        -- Create multiple search terms for better matching
        -- 1. Full game name
        table.insert(searchTerms, gameName)
        
        -- 2. Game name without special characters
        local cleanName = gameName:gsub("[^%w%s]", ""):gsub("%s+", " ")
        if cleanName ~= gameName then
            table.insert(searchTerms, cleanName)
        end
        
        -- 3. First few words (for long names)
        local words = {}
        for word in gameName:gmatch("%S+") do
            table.insert(words, word)
        end
        if #words > 2 then
            table.insert(searchTerms, table.concat(words, " ", 1, math.min(3, #words)))
        end
        
        -- 4. Search by game ID
        table.insert(searchTerms, tostring(gameId))
        
        -- Try each search term
        for _, searchTerm in ipairs(searchTerms) do
            if #allMatchingScripts >= 50 then break end -- Limit total results
            
            local url = string.format(
                "https://scriptblox.com/api/script/search?q=%s&page=1&max=50",
                HttpService:UrlEncode(searchTerm)
            )
            
            local result = HttpRequest(url)
            
            if result and result.result and result.result.scripts then
                for _, script in ipairs(result.result.scripts) do
                    -- Check if script matches our game by ID
                    if script.game then
                        local scriptGameId = script.game.gameId or script.game.placeId or script.game.id
                        if scriptGameId and tonumber(scriptGameId) == tonumber(gameId) then
                            -- Check if we already have this script
                            local isDuplicate = false
                            for _, existing in ipairs(allMatchingScripts) do
                                if existing._id == script._id or existing.slug == script.slug then
                                    isDuplicate = true
                                    break
                                end
                            end
                            
                            if not isDuplicate then
                                table.insert(allMatchingScripts, script)
                            end
                        end
                    end
                end
            end
            
            -- Small delay between requests
            task.wait(0.1)
        end
        
        -- Also try the game filter API
        local filterUrl = string.format(
            "https://scriptblox.com/api/script/fetch?page=1&max=50&filters.game=%d",
            gameId
        )
        
        local filterResult = HttpRequest(filterUrl)
        if filterResult and filterResult.result and filterResult.result.scripts then
            for _, script in ipairs(filterResult.result.scripts) do
                local isDuplicate = false
                for _, existing in ipairs(allMatchingScripts) do
                    if existing._id == script._id or existing.slug == script.slug then
                        isDuplicate = true
                        break
                    end
                end
                
                if not isDuplicate then
                    table.insert(allMatchingScripts, script)
                end
            end
        end
        
        LoadingFrame.Visible = false
        
        if #allMatchingScripts > 0 then
            -- Sort by likes (most popular first)
            table.sort(allMatchingScripts, function(a, b)
                local likesA = a.likes or a.likeCount or 0
                local likesB = b.likes or b.likeCount or 0
                return likesA > likesB
            end)
            
            State.totalScriptsForGame = #allMatchingScripts
            StatusLabel.Text = string.format("🎯 %d scripts for %s", #allMatchingScripts, gameName)
            
            for i, data in ipairs(allMatchingScripts) do
                CreateCard(data, i)
            end
            
            UpdateCanvas()
            State.hasMore = false -- We've loaded all matching scripts
        else
            StatusLabel.Text = "❌ No scripts found for " .. gameName
            
            -- Show a helpful message
            local noResultsFrame = Instance.new("Frame")
            noResultsFrame.Size = UDim2.new(1, -20, 0, 100)
            noResultsFrame.Position = UDim2.new(0, 10, 0, 10)
            noResultsFrame.BackgroundColor3 = Colors.Secondary
            noResultsFrame.BackgroundTransparency = 0.5
            noResultsFrame.Parent = Content
            
            Instance.new("UICorner", noResultsFrame).CornerRadius = UDim.new(0, 8)
            
            local noResultsText = Instance.new("TextLabel")
            noResultsText.Size = UDim2.new(1, -20, 1, 0)
            noResultsText.Position = UDim2.new(0, 10, 0, 0)
            noResultsText.BackgroundTransparency = 1
            noResultsText.Text = "😔 No scripts found for:\n" .. gameName .. "\n\nGame ID: " .. gameId .. "\n\nTry searching manually or check ScriptBlox.com"
            noResultsText.TextColor3 = Colors.SubText
            noResultsText.TextSize = 11
            noResultsText.Font = Enum.Font.Gotham
            noResultsText.TextWrapped = true
            noResultsText.Parent = noResultsFrame
            
            UpdateCanvas()
        end
    end)
end

-- Infinite scroll
Content:GetPropertyChangedSignal("CanvasPosition"):Connect(function()
    local scrollPos = Content.CanvasPosition.Y
    local canvasH = Content.CanvasSize.Y.Offset
    local frameH = Content.AbsoluteSize.Y
    
    if canvasH - scrollPos - frameH < 150 and State.hasMore and not State.isLoading then
        LoadMore()
    end
end)

-- Button events
SearchBtn.MouseButton1Click:Connect(function()
    if SearchBox.Text ~= "" then Search(SearchBox.Text, nil) end
end)

SearchBox.FocusLost:Connect(function(enter)
    if enter and SearchBox.Text ~= "" then Search(SearchBox.Text, nil) end
end)

FreeTab.MouseButton1Click:Connect(function()
    Search(nil, "free")
end)

ThisGameTab.MouseButton1Click:Connect(function()
    SearchThisGame()
end)

RefreshTab.MouseButton1Click:Connect(function()
    if State.isGameSearch then 
        SearchThisGame()
    elseif State.currentMode then 
        Search(nil, State.currentMode)
    elseif State.currentQuery then 
        Search(State.currentQuery, nil)
    else 
        Search(nil, "free") 
    end
end)

-- Print loaded
print("═══════════════════════════════════════")
print("✅ ScriptBlox UI Loaded!")
print("═══════════════════════════════════════")
print("📜 Features:")
print("  • 🔍 Search scripts")
print("  • ✨ Free scripts tab")
print("  • 🎯 This Game (IMPROVED)")
print("     - Multiple search strategies")
print("     - Filters by exact Game ID")
print("     - Sorted by popularity")
print("     - Highlights matching scripts")
print("  • ❤️ Likes/Dislikes display")
print("  • 📊 Like percentage bar")
print("  • 🔗 Copy URL")
print("  • ▶ Execute scripts")
print("═══════════════════════════════════════")
print("📱 Mobile-friendly: Joystick zones ignored")
print("═══════════════════════════════════════")
print("🎮 Current Game: " .. CurrentGameName)
print("🆔 Game ID: " .. CurrentGameId)
print("═══════════════════════════════════════")
