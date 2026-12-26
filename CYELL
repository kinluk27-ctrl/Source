local librarySource = game:HttpGet("https://raw.githubusercontent.com/kinluk27-ctrl/Source/refs/heads/main/Library%20(6).lua")

librarySource = string.gsub(librarySource, "\r", "")

local function patch(old, new)
    local first, last = string.find(librarySource, old, 1, true)
    while first do
        librarySource = string.sub(librarySource, 1, first - 1) .. new .. string.sub(librarySource, last + 1)
        first, last = string.find(librarySource, old, first + #new, true)
    end
end

patch("UDim2.fromOffset(41, 22)", "UDim2.fromOffset(34, 18)")
patch("DisplayContainer.AbsoluteSize.Y + 1.5", "DisplayContainer.AbsoluteSize.Y + 4")
patch("local ItemHeight = 21", "local ItemHeight = 32")
patch("ConfigButton.MouseButton1Click:Connect(function()\n            if OpenConfigPanel then OpenConfigPanel() end\n        end)", "Library.ToggleConfigPanel = function()\n            if OpenConfigPanel then OpenConfigPanel() end\n        end\n        ConfigButton.MouseButton1Click:Connect(function()\n            if Library.ToggleConfigPanel then Library.ToggleConfigPanel() end\n        end)")

patch("Button.TextSize = 13\n                Icon(IconName, Button, 11, Color)",
    "Button.TextSize = 13\n                Button.Text = \"          \" .. Text\n                Button.TextXAlignment = Enum.TextXAlignment.Left\n                Icon(IconName, Button, 12, Color)")
patch("AutoLoadButton.Text = (Selected and Manager.AutoLoad == Selected) and \"Remove Auto Load\" or \"Set Auto Load\"",
    "AutoLoadButton.Text = \"          \" .. ((Selected and Manager.AutoLoad == Selected) and \"Remove Auto Load\" or \"Set Auto Load\")")
patch("Position = UDim2.fromOffset(2, 194),\n                Size = UDim2.new(1, -2, 1, -194),",
    "Position = UDim2.fromOffset(0, 192),\n                Size = UDim2.new(1, 0, 1, -192),\n                BorderSizePixel = 0,")
patch("AutoSaveKnob.Position = Manager.AutoSave",
    "local accent = Library.Scheme.AccentColor\n                AutoSaveKnob.BackgroundColor3 = (Manager.AutoSave and accent.R * 0.299 + accent.G * 0.587 + accent.B * 0.114 > 0.68) and Color3.fromRGB(9, 9, 11) or Color3.new(1, 1, 1)\n                AutoSaveKnob.Position = Manager.AutoSave")

local Library = loadstring(librarySource)()

do
    local originalNotify = Library.Notify
    local silent = setmetatable({}, { __index = function() return function() end end })
    function Library.Notify(self, ...)
        if self.CyellMuteNotify then return silent end
        return originalNotify(self, ...)
    end
end

do
    local Manager = Library.ConfigManager
    local originalApplyEntry = Manager.ApplyEntry
    local originalSetAutoSave = Manager.SetAutoSave
    local HttpService = game:GetService("HttpService")
    Manager.IgnoreIndexes["CY_Config_AutoSave"] = true

    local function applyEntry(manager, entry)
        local ok, err = pcall(originalApplyEntry, manager, entry)
        if not ok then warn("[CYELL config] gagal memuat", tostring(entry.idx), err) end
    end

    function Manager:Load(name)
        if not self:HasFileSystem() then
            return false, "Executor tidak mendukung penyimpanan file"
        end
        name = self:SanitizeName(name)
        local path = self:Path(name)
        if name == "" or not isfile(path) then
            return false, "Config tidak ditemukan"
        end
        local ok, data = pcall(function()
            return game:GetService("HttpService"):JSONDecode(readfile(path))
        end)
        if not ok or type(data) ~= "table" then
            return false, "File config rusak"
        end

        self.Loading = true
        for _, entry in ipairs(data) do
            if entry.type == "Dropdown" and entry.idx == "CY_UI_ThemePreset" then
                applyEntry(self, entry)
                break
            end
        end
        for _, entry in ipairs(data) do
            if not (entry.type == "Dropdown" and entry.idx == "CY_UI_ThemePreset") then
                applyEntry(self, entry)
            end
        end
        self.Loading = false
        self.CurrentConfig = name
        self.LastSaved = self:Encode()
        self:SaveSettings()
        return true
    end

    function Manager:SetAutoSave(enabled)
        originalSetAutoSave(self, enabled == true)
        local toggle = Library.Toggles and Library.Toggles["CY_Config_AutoSave"]
        if toggle and toggle.Value ~= self.AutoSave then
            toggle:SetValue(self.AutoSave)
        end
    end

    function Manager:LoadAutoload(silent)
        local name = self.AutoLoad or (self.AutoSave and self.CurrentConfig) or nil
        if not name or not self:HasFileSystem() or not isfile(self:Path(name)) then
            return false
        end
        local ok = self:Load(name)
        if ok and not silent then
            Library:Notify({ Title = "Config dimuat: " .. name, Time = 3 })
        end
        return ok
    end
end

local function addSlider(panel, id, info)
    local before = {}
    for _, child in panel.Container:GetChildren() do
        before[child] = true
    end
    local slider = panel:AddSlider(id, info)
    for _, holder in panel.Container:GetChildren() do
        if before[holder] then continue end
        local label, bar
        for _, child in holder:GetChildren() do
            if child:IsA("TextLabel") and child.Size == UDim2.fromOffset(27, 21) then
                label = child
            elseif child:IsA("TextButton") then
                bar = child
            end
        end
        if not label or not bar then continue end
        label.Size = UDim2.fromOffset(56, 21)
        bar.Size -= UDim2.fromOffset(29, 0)

        local box = Instance.new("TextBox")
        box.BackgroundTransparency = 1
        box.Size = UDim2.fromScale(1, 1)
        box.Text = ""
        box.TextSize = 13
        box.FontFace = label.FontFace
        box.TextColor3 = label.TextColor3
        box.ClearTextOnFocus = false
        box.ZIndex = label.ZIndex + 1
        box.Parent = label

        box.Focused:Connect(function()
            box.Text = tostring(slider.Value)
            box.CursorPosition = #box.Text + 1
            box.SelectionStart = 1
            label.Text = ""
        end)
        box.FocusLost:Connect(function()
            local number = tonumber((box.Text:gsub(",", ".")))
            box.Text = ""
            if number then
                local factor = 10 ^ (info.Rounding or 0)
                slider:SetValue(math.floor(number * factor + 0.5) / factor)
            end
            slider:Display()
        end)
    end
    return slider
end

local Popup = {}
do
    local TweenService = game:GetService("TweenService")
    local current

    local function make(class, parent, props)
        local object = Instance.new(class)
        for key, value in props do
            object[key] = value
        end
        object.Parent = parent
        return object
    end

    function Popup.Close()
        local active = current
        if not active then return end
        current = nil
        if active.Gui then
            active.Gui:Destroy()
        end
    end

    function Popup.Open(options)
        Popup.Close()
        if type(options) ~= "table" or type(options.Options) ~= "table" or #options.Options == 0 then
            return
        end

        local scheme = Library.Scheme
        local camera = workspace.CurrentCamera
        local viewport = camera and camera.ViewportSize or Vector2.new(800, 600)
        local parent = (gethui and gethui()) or game:GetService("CoreGui")

        local gui = make("ScreenGui", parent, {
            Name = "CYELL_Popup",
            IgnoreGuiInset = true,
            ResetOnSpawn = false,
            DisplayOrder = 2147483647,
            ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        })
        current = { Gui = gui }

        local backdrop = make("Frame", gui, {
            BackgroundTransparency = 1,
            Size = UDim2.fromScale(1, 1),
        })
        local dismiss = make("TextButton", backdrop, {
            Active = true,
            AutoButtonColor = false,
            BackgroundColor3 = Color3.new(0, 0, 0),
            BackgroundTransparency = 0.62,
            BorderSizePixel = 0,
            Size = UDim2.fromScale(1, 1),
            Text = "",
            ZIndex = 1,
        })
        dismiss.Activated:Connect(Popup.Close)

        local rowHeight, gap, padding = 30, 3, 6
        local count = #options.Options
        local fullHeight = count * rowHeight + math.max(0, count - 1) * gap + padding * 2
        local maxHeight = math.min(viewport.Y - 20, 6 * rowHeight + 5 * gap + padding * 2)
        local height = math.min(fullHeight, maxHeight)
        local maxWidth = math.max(120, viewport.X - 16)
        local width = math.min(options.Width or 190, maxWidth)
        local x, y

        local anchor = options.Anchor
        if anchor and anchor.Parent then
            local position = anchor.AbsolutePosition
            local size = anchor.AbsoluteSize
            if not options.Width then
                width = math.min(math.max(size.X, 160), math.min(230, maxWidth))
            end

            local left = position.X
            if left + width > viewport.X - 8 then
                left = position.X + size.X - width
            end
            x = math.clamp(left, 8, math.max(8, viewport.X - width - 8))

            local below = viewport.Y - (position.Y + size.Y) - 8
            local above = position.Y - 8
            if below >= math.min(height, 150) or below >= above then
                height = math.max(90, math.min(height, below))
                y = position.Y + size.Y + 4
            else
                height = math.max(90, math.min(height, above))
                y = position.Y - height - 4
            end
            y = math.clamp(y, 8, math.max(8, viewport.Y - height - 8))
        else
            x = (viewport.X - width) / 2
            y = (viewport.Y - height) / 2
        end

        local list = make("ScrollingFrame", gui, {
            Active = true,
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            BackgroundColor3 = scheme.BackgroundColor,
            BorderSizePixel = 0,
            CanvasSize = UDim2.new(),
            ClipsDescendants = true,
            Position = UDim2.fromOffset(x, y),
            ScrollBarImageColor3 = scheme.OutlineColor,
            ScrollBarThickness = fullHeight > height and 3 or 0,
            Size = UDim2.fromOffset(width, height),
            ZIndex = 10,
        })
        make("UICorner", list, { CornerRadius = UDim.new(0, 8) })
        make("UIStroke", list, {
            Color = scheme.OutlineColor,
            Transparency = 0.08,
            Thickness = 1,
        })
        make("UIPadding", list, {
            PaddingTop = UDim.new(0, padding),
            PaddingBottom = UDim.new(0, padding),
            PaddingLeft = UDim.new(0, padding),
            PaddingRight = UDim.new(0, padding),
        })
        make("UIListLayout", list, {
            Padding = UDim.new(0, gap),
            SortOrder = Enum.SortOrder.LayoutOrder,
        })

        local scale = make("UIScale", list, { Scale = 0.96 })
        TweenService:Create(scale, TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Scale = 1,
        }):Play()

        for index, option in ipairs(options.Options) do
            local selected = option.Selected == true
            local row = make("TextButton", list, {
                AutoButtonColor = false,
                BackgroundColor3 = selected and scheme.AccentColor or scheme.MainColor,
                BackgroundTransparency = selected and 0.22 or 1,
                BorderSizePixel = 0,
                FontFace = scheme.Font,
                LayoutOrder = index,
                Size = UDim2.new(1, 0, 0, rowHeight),
                Text = "",
                ZIndex = 11,
            })
            make("UICorner", row, { CornerRadius = UDim.new(0, 5) })
            make("TextLabel", row, {
                BackgroundTransparency = 1,
                FontFace = scheme.Font,
                Position = UDim2.fromOffset(10, 0),
                Size = UDim2.new(1, -30, 1, 0),
                Text = tostring(option.Text),
                TextColor3 = scheme.FontColor,
                TextSize = 13,
                TextXAlignment = Enum.TextXAlignment.Left,
                ZIndex = 12,
            })

            if selected then
                local dot = make("Frame", row, {
                    AnchorPoint = Vector2.new(1, 0.5),
                    BackgroundColor3 = Color3.new(1, 1, 1),
                    BorderSizePixel = 0,
                    Position = UDim2.new(1, -10, 0.5, 0),
                    Size = UDim2.fromOffset(6, 6),
                    ZIndex = 12,
                })
                make("UICorner", dot, { CornerRadius = UDim.new(1, 0) })
            end

            row.MouseEnter:Connect(function()
                if not selected then
                    TweenService:Create(row, TweenInfo.new(0.1), {
                        BackgroundTransparency = 0.55,
                    }):Play()
                end
            end)
            row.MouseLeave:Connect(function()
                if not selected then
                    TweenService:Create(row, TweenInfo.new(0.1), {
                        BackgroundTransparency = 1,
                    }):Play()
                end
            end)

            local selectedOption = option
            row.Activated:Connect(function()
                Popup.Close()
                if selectedOption.Callback then
                    task.spawn(selectedOption.Callback)
                end
            end)
        end
    end
end
Library:OnUnload(Popup.Close)

local function addDropdown(panel, id, info)
    local dropdown = panel:AddDropdown(id, info)
    local menu = dropdown.Menu
    if menu and not info.Multi then
        function menu:Open()
            local options = {}
            for _, value in dropdown.Values do
                table.insert(options, {
                    Text = tostring(value),
                    Selected = dropdown.Value == value,
                    Callback = function()
                        dropdown:SetValue(value)
                    end,
                })
            end

            local anchor = dropdown.Holder
            if anchor then
                for _, child in anchor:GetChildren() do
                    if child:IsA("TextButton") then
                        anchor = child
                        break
                    end
                end
            end
            Popup.Open({ Anchor = anchor, Options = options })
        end
    end
    return dropdown
end

local CONFIG = {
    Enabled = true,
    ParryRange = 13,
    SkillLeadMs = 200,
    FaceSensitivity = 65,
    AggressiveMode = false,
    ShowCircle = false,
    CircleColor = Color3.fromRGB(255, 70, 70),
    Debounce = 0.05,
    CheckActionSafety = true,
    ControllerScanInterval = 4,

    ExtraAnimationIds = {},
}

do
    local UIS = game:GetService("UserInputService")
    local originalMakeDraggable = Library.MakeDraggable

    function Library:MakeDraggable(ui, dragFrame, ignoreToggled, isMainWindow, ...)
        if isMainWindow then
            return originalMakeDraggable(self, ui, dragFrame, ignoreToggled, isMainWindow, ...)
        end

        local activeInput, startInput, startPosition

        Library:GiveSignal(dragFrame.InputBegan:Connect(function(input)
            local kind = input.UserInputType
            if activeInput
                or input.UserInputState ~= Enum.UserInputState.Begin
                or (kind ~= Enum.UserInputType.Touch and kind ~= Enum.UserInputType.MouseButton1) then
                return
            end

            activeInput, startInput, startPosition = input, input.Position, ui.Position

            local changed
            changed = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End
                    or input.UserInputState == Enum.UserInputState.Cancel then
                    activeInput = nil
                    changed:Disconnect()
                end
            end)
        end))

        Library:GiveSignal(UIS.InputChanged:Connect(function(input)
            if not activeInput or (not ignoreToggled and not Library.Toggled) then
                return
            end

            local mouse = activeInput.UserInputType == Enum.UserInputType.MouseButton1
                and input.UserInputType == Enum.UserInputType.MouseMovement
            if input ~= activeInput and not mouse then
                return
            end

            local delta = input.Position - startInput
            ui.Position = UDim2.new(
                startPosition.X.Scale, startPosition.X.Offset + delta.X,
                startPosition.Y.Scale, startPosition.Y.Offset + delta.Y
            )
        end))
    end
end

local Window = Library:CreateWindow({
    Title = "CYELL HUB",
    Footer = "Survivor | Killer | Visual | Setting",
    Size = UDim2.fromOffset(620, 460),
    Center = true,
    AutoShow = true,
    Resizable = true,
    ShowMobileButtons = true,
    EnableCompacting = true
})

Window.ShowTabInfo = function() end
Window:HideTabInfo()

local SurvivorTab = Window:AddTab({ Name = "Survivor", Icon = "users", Description = "Survivor features" })
local KillerTab = Window:AddTab({ Name = "Killer", Icon = "skull", Description = "Killer features" })
local VisualTab = Window:AddTab({ Name = "Visual", Icon = "eye", Description = "Visual settings" })
local SettingTab = Window:AddTab({ Name = "Setting", Icon = "settings", Description = "Hub configuration" })

local refreshParryShortcut

local ParryPanel = SurvivorTab:AddGroupbox({ Name = "Auto Parry", Side = 2 })
ParryPanel:AddToggle("VD_AutoParry", {
    Text = "Auto Parry",
    Default = CONFIG.Enabled,
    Callback = function(value)
        CONFIG.Enabled = value
        if refreshParryShortcut then
            refreshParryShortcut()
        end
    end
})
ParryPanel:AddToggle("VD_ShowCircle", {
    Text = "Show Circle",
    Default = CONFIG.ShowCircle,
    Callback = function(value)
        CONFIG.ShowCircle = value
    end
}):AddColorPicker("VD_CircleColor", {
    Default = CONFIG.CircleColor,
    Title = "Circle Color",
    Callback = function(value)
        CONFIG.CircleColor = value
    end
})
addSlider(ParryPanel, "VD_ParryRange", {
    Text = "Parry Range",
    Default = CONFIG.ParryRange,
    Min = 1,
    Max = 50,
    Rounding = 1,
    Suffix = " studs",
    Callback = function(value)
        CONFIG.ParryRange = value
    end
})
addSlider(ParryPanel, "VD_ParryMS", {
    Text = "Parry MS",
    Default = CONFIG.SkillLeadMs,
    Min = 0,
    Max = 500,
    Rounding = 0,
    Suffix = " ms",
    Callback = function(value)
        CONFIG.SkillLeadMs = value
    end
})
addSlider(ParryPanel, "VD_FaceSensitivity", {
    Text = "Face Sensitivity",
    Default = CONFIG.FaceSensitivity,
    Min = 0,
    Max = 180,
    Rounding = 0,
    Suffix = " deg",
    Callback = function(value)
        CONFIG.FaceSensitivity = value
    end
})
ParryPanel:AddToggle("VD_AggressiveMode", {
    Text = "Aggressive Mode",
    Default = CONFIG.AggressiveMode,
    Callback = function(value)
        CONFIG.AggressiveMode = value
    end
})

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

local function createParryShortcut()
    local float = Library:AddDraggableButton({
        Text = "",
        Callback = function()
            local value = not CONFIG.Enabled
            local toggle = Library.Toggles and Library.Toggles.VD_AutoParry
            if toggle then
                toggle:SetValue(value)
            else
                CONFIG.Enabled = value
                refreshParryShortcut()
            end
        end,
    })

    local button = float.Button
    button.Size = UDim2.fromOffset(124, 36)
    button.AnchorPoint = Vector2.new(1, 0.5)
    button.Position = UDim2.new(1, -14, 0.55, 0)
    button.BackgroundColor3 = Color3.fromRGB(28, 28, 28)
    button.BackgroundTransparency = 0

    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(12, 12, 12)),
        ColorSequenceKeypoint.new(0.48, Color3.fromRGB(38, 38, 38)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(76, 76, 76)),
    })
    gradient.Rotation = 90
    gradient.Parent = button

    local gradientStroke = Instance.new("UIStroke")
    gradientStroke.Color = Color3.fromRGB(92, 92, 92)
    gradientStroke.Transparency = 0.28
    gradientStroke.Thickness = 1
    gradientStroke.Parent = button

    local function make(class, props, theme)
        local object = Instance.new(class)
        for property, value in props do
            object[property] = value
        end
        if theme then
            for property, key in theme do
                object[property] = Library.Scheme[key]
            end
            Library:AddToRegistry(object, theme)
        end
        return object
    end

    make("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(10, 0),
        Size = UDim2.new(1, -50, 1, 0),
        Text = "Auto Parry",
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left,
        Parent = button,
    }, { TextColor3 = "FontColor", FontFace = "Font" })

    local state = make("TextLabel", {
        AnchorPoint = Vector2.new(1, 0),
        BackgroundTransparency = 1,
        Position = UDim2.new(1, -10, 0, 0),
        Size = UDim2.new(0, 30, 1, 0),
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Right,
        Parent = button,
    }, { FontFace = "Font", TextColor3 = "FontColor" })

    local function refresh()
        local key = CONFIG.Enabled and "AccentColor" or "FontColor"
        state.Text = CONFIG.Enabled and "ON" or "OFF"
        state.TextColor3 = Library.Scheme[key]
        Library.Registry[state].TextColor3 = key
    end
    refreshParryShortcut = refresh
    refresh()

    return float
end

local parryShortcutGui = nil
local showParryShortcut = false

ParryPanel:AddToggle("VD_ShowParryShortcut", {
    Text = "Show Floating Shortcut",
    Default = showParryShortcut,
    Callback = function(value)
        showParryShortcut = value == true
        if showParryShortcut then
            if not parryShortcutGui then
                parryShortcutGui = createParryShortcut()
            end
        elseif parryShortcutGui then
            parryShortcutGui:Destroy()
            parryShortcutGui = nil
        end
    end,
})

local ENV = (type(getgenv) == "function" and getgenv()) or _G
local SESSION_KEY = "__VD_AUTO_PARRY_STANDALONE"

if type(ENV[SESSION_KEY]) == "table" and type(ENV[SESSION_KEY].Stop) == "function" then
    pcall(ENV[SESSION_KEY].Stop)
end

local VD_VALID_PARRY_IDS = {
["127417297154354"] = "Lungehold New",
["83333467665074"] = "Attack New",
["135002183282873"] = "Lungehold",
["121216847022485"] = "Attack",
["105374834496520"] = "Lungehold",
["111920872708571"] = "Attack",
["129626174716003"] = "Lunge",
["113691709436161"] = "Attack",
["81963230963908"] = "Attack",
["84926129581106"] = "Lungehold",
["101636125032002"] = "Attack",
["125430111937587"] = "Lunge",
["100014992013740"] = "Abyss S1",
["88848807662765"] = "Hidden S2",
["123809268724645"] = "Hidden S2",
["74968262036854"] = "Attack",
["113255068724446"] = "Lunge",
["93902163029544"] = "Lunge",
["75618342544502"] = "Attack",
["104540716539347"] = "Frenzy Lungehold",
["79310600168078"] = "Frenzy Attack",
["117042998468241"] = "Lunge",
["133963973694098"] = "Attack",
["106871536134254"] = "ID Extra",
["138720291317243"] = "ID Extra",
["71008020992570"] = "Lunge",
["72742711718023"] = "Lunge",
["72908958549833"] = "Lunge",
["73923929500477"] = "Lunge",
["75857500533792"] = "Lunge",
["76385865186777"] = "Lunge",
["76503974441748"] = "Lunge",
["77081789642514"] = "Lunge",
["78432063483146"] = "Lunge",
["78935059863801"] = "Lunge",
["79935565590141"] = "Lunge",
["79965656177566"] = "Lunge",
["80411309607666"] = "Lunge",
["82666958311998"] = "Lunge",
["83873880822918"] = "Lunge",
["84525330720658"] = "Lunge",
["85030641905220"] = "Lunge",
["89185525343404"] = "Lunge",
["92125118598365"] = "Lunge",
["92362656727126"] = "Lunge",
["92554564590253"] = "Lunge",
["96839438835309"] = "Lunge",
["99472251587670"] = "Lunge",
["102055678391920"] = "Lunge",
["104689417033027"] = "Lunge",
["109402730355822"] = "Lunge",
["112166042383605"] = "Lunge",
["112633191985365"] = "Lunge",
["112840768179724"] = "Lunge",
["115244153053858"] = "Lunge",
["117207742458428"] = "Lunge",
["118907603246885"] = "Lunge",
["119752564209631"] = "Lunge",
["121571390309073"] = "Lunge",
["122812055447896"] = "Lunge",
["123047897844134"] = "Lunge",
["123812278891591"] = "Lunge",
["124706657239027"] = "Lunge",
["124735239320776"] = "Lunge",
["125224839697689"] = "Lunge",
["126081405469607"] = "Lunge",
["126497551689502"] = "Lunge",
["126527634689050"] = "Lunge",
["126626340093785"] = "Lunge",
["126751859125353"] = "Lunge",
["128241974219045"] = "Lunge",
["129784271201071"] = "Lunge",
["130012819736632"] = "Lunge",
["130585295123651"] = "Lunge",
["130593238885843"] = "Lunge",
["132817836308238"] = "Lunge",
["133002120549396"] = "Lunge",
["133881825716964"] = "Lunge",
["134838390519433"] = "Lunge",
["135403091566760"] = "Lunge",
["135727476735024"] = "Lunge",
["136365031119137"] = "Lunge",
["137504605181913"] = "Lunge",
["137688077908355"] = "Lunge",
["137795837089724"] = "Lunge",
["137846825408335"] = "Lunge",
["138045669415653"] = "Lunge",
["117187218825161"] = "Lunge",
["105221485497534"] = "Lunge",
["86868198964957"] = "Lunge",
["134758728973154"] = "Lunge",
["132636403911470"] = "Lunge",
["125350153877085"] = "Lunge",
["2874840706"] = "Lunge",
["110850539331763"] = "Lunge",
["72042024"] = "Lunge",
["139369275981139"] = "Lunge",
["117070354890871"] = "Masked Alex Lunge",
["73681849513551"] = "Hidden S2",
}

local W_SKIP_IDS = {
["127622545856523"] = "x",
["102746205979822"] = "x",
["76744850905644"] = "x",
["98163597193511"] = "x",
["129669521834246"] = "x",
["135181748009911"] = "x",
["92098503722633"] = "x",
["75258958842388"] = "x",
["108211560927158"] = "x",
["101443662521580"] = "x",
["99210996402874"] = "x",
["93136435416899"] = "x",
["84093948968516"] = "x",
["77210283630654"] = "x",
["110466971021611"] = "x",
["86266790353635"] = "x",
["121108316060822"] = "x",
["110355011987939"] = "x",
["109257644640676"] = "x",
["111223305405046"] = "x",
["104192089592095"] = "x",
["109928123357793"] = "x",
["117886494230451"] = "x",
["71001061734896"] = "x",
}

local ATTACK_WINDUP = {
    ["100014992013740"] = 0.8,
}

local WAVE_SKILL_ANIMS = {
    ["100014992013740"] = true,
}

for _, id in ipairs(CONFIG.ExtraAnimationIds) do
    VD_VALID_PARRY_IDS[tostring(id)] = "Extra"
end

local running = true
local heartbeatConnection
local controllerCache = {}
local lastParryAt = 0
local lastControllerScanAt = 0
local handledTracks = setmetatable({}, { __mode = "k" })

local function getRoot(character)
    if not character then
        return nil
    end
    local root = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Head")
    if root and root:IsA("BasePart") then
        return root
    end
    return nil
end

local function isKiller(player)
    local team = player.Team
    if team and team.Name == "Killer" then
        return true
    end

    if player:FindFirstChild("IsKiller") then
        return true
    end

    local role = player:GetAttribute("Role") or player:GetAttribute("Team")
    if type(role) == "string" then
        local value = string.lower(role)
        for _, keyword in ipairs({
            "slasher", "stalker", "killer", "hidden", "masked",
            "abysswalker", "veil", "cure", "jeff", "butcher",
        }) do
            if string.find(value, keyword, 1, true) then
                return true
            end
        end
    end

    return false
end

local function nearestKiller(maxDistance)
    local myCharacter = LocalPlayer.Character
    local myRoot = getRoot(myCharacter)
    if not myRoot then
        return nil
    end

    local nearest = nil
    local nearestDistance = maxDistance

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and isKiller(player) then
            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            local root = getRoot(character)

            if humanoid and humanoid.Health > 0 and root then
                local distance = (root.Position - myRoot.Position).Magnitude
                if distance <= nearestDistance then
                    nearestDistance = distance
                    nearest = {
                        Player = player,
                        Character = character,
                        RootPart = root,
                        Distance = distance,
                        Position = root.Position,
                    }
                end
            end
        end
    end

    return nearest
end

local SilentAimGun = (function()
    local ENV_TOF = (type(getgenv) == "function" and getgenv()) or _G
    if type(ENV_TOF.__CYELL_TOF_SILENTAIM) == "table"
        and type(ENV_TOF.__CYELL_TOF_SILENTAIM.Destroy) == "function" then
        pcall(function() ENV_TOF.__CYELL_TOF_SILENTAIM:Destroy() end)
    end

    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local State = {
        Enabled = false,
        AimPart = "UpperTorso",
        Predict = true,
        PredictionStrength = 100,
        AutoLead = false,
        ShowLaser = false,
    }

    local destroyed = false
    local effectsModule, originalAimDirection
    local installing = false
    local lastInstallAttempt = 0
    local history = setmetatable({}, { __mode = "k" })
    local motionState = setmetatable({}, { __mode = "k" })
    local laserPart
    local laserOrigin, laserDestination, laserTarget
    local lastAimCall = 0
    local renderName = "CYELL_TOF_SilentAim_" .. tostring(LocalPlayer.UserId)

    local function getTOFGunPart(character)
        local tool = character and character:FindFirstChild("Twist of Fate", true)
        if not tool then return nil end

        local rightArm = tool:FindFirstChild("Right Arm", true)
        if rightArm then
            for _, name in ipairs({ "gun", "EmperorGun" }) do
                local gun = rightArm:FindFirstChild(name)
                if gun then
                    if gun:IsA("BasePart") then return gun end
                    local part = gun:FindFirstChildWhichIsA("BasePart", true)
                    if part then return part end
                end
            end
        end

        if tool:IsA("BasePart") then return tool end
        return tool:FindFirstChildWhichIsA("BasePart", true)
    end

    local function getMuzzlePosition(character)
        local gunPart = getTOFGunPart(character)
        if not gunPart then return nil end
        local holders = { gunPart, gunPart.Parent }
        for _, holder in ipairs(holders) do
            if holder then
                for _, descendant in ipairs(holder:GetDescendants()) do
                    if descendant:IsA("Attachment") then
                        local name = string.lower(descendant.Name)
                        if name:find("muzzle", 1, true) or name:find("barrel", 1, true)
                            or name:find("firepoint", 1, true) or name:find("shoot", 1, true)
                            or name:find("tip", 1, true) or name:find("bullet", 1, true) then
                            return descendant.WorldPosition
                        end
                    end
                end
            end
        end
        return gunPart.Position
    end

    local function hasTOF(character)
        if not character then return false end
        if character:FindFirstChild("Twist of Fate", true) then return true end
        local equipped = string.lower(tostring(LocalPlayer:GetAttribute("EquippedItem") or ""))
        return equipped:find("twist", 1, true) ~= nil or equipped:find("fate", 1, true) ~= nil
    end

    local function isKillerCharacter(character, player)
        if not character or not character:IsA("Model") then return false end
        if player and isKiller(player) then return true end

        local role = character:GetAttribute("Role") or character:GetAttribute("TeamRole")
        if type(role) == "string" then
            local lowerRole = role:lower()
            for _, keyword in ipairs({ "killer", "slasher", "stalker", "hidden", "masked", "abysswalker", "veil", "butcher" }) do
                if lowerRole:find(keyword, 1, true) then return true end
            end
        end
        if character:GetAttribute("IsKiller") == true or character:FindFirstChild("Lookscriptkiller", true) then
            return true
        end

        local okTag, tagged = pcall(function()
            return game:GetService("CollectionService"):HasTag(character, "Killer")
        end)
        if okTag and tagged then return true end

        local name = string.lower(character.Name)
        for _, keyword in ipairs({ "killer", "slasher", "stalker", "monster", "hunter", "veil", "butcher", "abysswalker", "masked" }) do
            if name:find(keyword, 1, true) then return true end
        end
        return false
    end

    local function getTargetPart(character)
        if not character then return nil end
        if State.AimPart == "Head" then
            return character:FindFirstChild("Head") or character:FindFirstChild("UpperTorso")
        elseif State.AimPart == "HumanoidRootPart" then
            return character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
        end
        return character:FindFirstChild("UpperTorso") or character:FindFirstChild("Torso")
            or character:FindFirstChild("HumanoidRootPart")
    end

    local function collectTargets()
        local result, seen = {}, {}
        local function add(character, player)
            if not character or character == LocalPlayer.Character or seen[character] then return end
            if not isKillerCharacter(character, player) then return end
            local humanoid = character:FindFirstChildOfClass("Humanoid")
            local root = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
            local part = getTargetPart(character)
            if not humanoid or humanoid.Health <= 0 or not (root and root:IsA("BasePart"))
                or not (part and part:IsA("BasePart")) then return end
            seen[character] = true
            result[#result + 1] = { Character = character, Player = player, Humanoid = humanoid, Root = root, Part = part }
        end

        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then add(player.Character, player) end
        end

        local killerFolder = workspace:FindFirstChild("Killers")
        if killerFolder then
            for _, descendant in ipairs(killerFolder:GetDescendants()) do
                if descendant:IsA("Model") then add(descendant, Players:GetPlayerFromCharacter(descendant)) end
            end
        end
        return result
    end

    local function getPingSeconds()
        local ok, ping = pcall(function() return LocalPlayer:GetNetworkPing() end)
        if not ok or type(ping) ~= "number" then return 0.08 end
        return math.clamp(ping, 0, 0.4)
    end

    local function record(root)
        local samples = history[root]
        if not samples then
            samples = {}
            history[root] = samples
        end
        local now, position = os.clock(), root.Position
        local last = samples[#samples]
        if last then
            if now - last.t < 0.004 then return samples end
            if (position - last.p).Magnitude > 12 then table.clear(samples) end
        end
        samples[#samples + 1] = { t = now, p = position }
        while #samples > 2 and now - samples[1].t > 0.6 do
            table.remove(samples, 1)
        end
        return samples
    end

    local function velocityOver(samples, window)
        local last = samples[#samples]
        local first
        for index = #samples - 1, 1, -1 do
            first = samples[index]
            if last.t - first.t >= window then break end
        end
        if not first or last.t - first.t < window * 0.6 then return nil end
        local v = (last.p - first.p) / (last.t - first.t)
        return Vector3.new(v.X, 0, v.Z)
    end

    local function getVelocity(target)
        local samples = record(target.Root)
        local live = target.Root.AssemblyLinearVelocity
        local liveFlat = Vector3.new(live.X, 0, live.Z)
        local short = velocityOver(samples, 0.1)
        local long = velocityOver(samples, 0.25)
        local velocity
        if short and long then
            if short.Magnitude < 1.5 then
                velocity = Vector3.zero
            elseif short:Dot(long) < 0 then
                velocity = short
            else
                velocity = long * 0.6 + short * 0.4
                if liveFlat.Magnitude > 2 and liveFlat.Unit:Dot(velocity.Unit) > 0.9 then
                    velocity = velocity:Lerp(liveFlat, 0.4)
                end
            end
        else
            velocity = liveFlat
        end
        if velocity.Magnitude > 40 then velocity = velocity.Unit * 40 end
        return velocity
    end

    local autoState = setmetatable({}, { __mode = "k" })
    local function autoLead(target, distance, velocity)
        local byDistance
        if distance <= 30 then
            byDistance = 0.85 + 0.15 * math.clamp((distance - 10) / 20, 0, 1)
        else
            byDistance = 1 + 0.15 * math.clamp((distance - 30) / 70, 0, 1)
        end

        local steady = 1
        local samples = history[target.Root]
        local recent = samples and velocityOver(samples, 0.1)
        local older = samples and velocityOver(samples, 0.45)
        if recent and older and recent.Magnitude > 2 and older.Magnitude > 2 then
            steady = math.clamp(0.55 + 0.45 * recent.Unit:Dot(older.Unit), 0.55, 1)
        end

        local goal = byDistance * steady
        local now = os.clock()
        local state = autoState[target.Root]
        if not state or now - state.t > 0.3 then
            state = { v = goal, t = now }
            autoState[target.Root] = state
        else
            state.v += (goal - state.v) * math.clamp((now - state.t) * 10, 0, 1)
            state.t = now
        end
        return state.v
    end

    local function predictPosition(target, origin)
        local part = target.Part
        local position = part.Position
        if not State.Predict then return position end

        local center = Vector3.new(target.Root.Position.X, position.Y, target.Root.Position.Z)
        if (center - position).Magnitude <= 1.6 then position = center end

        local velocity = getVelocity(target)
        if velocity.Magnitude < 1.5 then return position end

        local distance = (position - origin).Magnitude
        local latency = getPingSeconds() + 0.08
        local strength = math.clamp((tonumber(State.PredictionStrength) or 100) / 100, 0.5, 2.5)
        if State.AutoLead then
            strength = autoLead(target, distance, velocity)
        end
        local maxLead = math.clamp(distance * 0.6, 3, 45)
        local predicted = position
        for _ = 1, 3 do
            local travel = (predicted - origin).Magnitude / 800
            local offset = velocity * ((travel + latency) * strength)
            if offset.Magnitude > maxLead then offset = offset.Unit * maxLead end
            predicted = position + offset
        end
        return predicted
    end

    local function selectTarget(character)
        local camera = workspace.CurrentCamera
        local origin = getMuzzlePosition(character)
        if not camera or not origin then return nil end

        local best, bestScore
        for _, target in ipairs(collectTargets()) do
            local predicted = predictPosition(target, origin)
            local direction = predicted - camera.CFrame.Position
            local angle = 180
            if direction.Magnitude > 0.01 then
                angle = math.deg(math.acos(math.clamp(camera.CFrame.LookVector:Dot(direction.Unit), -1, 1)))
            end
            local distance = (predicted - origin).Magnitude
            local score = angle * 3 + distance * 0.001
            if not bestScore or score < bestScore then
                bestScore = score
                best = { Data = target, Position = predicted, Origin = origin, Distance = distance }
            end
        end
        return best
    end

    local function hideLaser()
        if laserPart then laserPart.Transparency = 1 end
        laserOrigin, laserDestination, laserTarget = nil, nil, nil
    end

    local function updateLaser(origin, destination, targetKey, deltaTime)
        if not (laserPart and laserPart.Parent) then
            local part = Instance.new("Part")
            part.Name = "CYELL_TOF_SilentAim_Laser"
            part.Anchored = true
            part.CanCollide = false
            part.CanQuery = false
            part.CanTouch = false
            part.CastShadow = false
            part.Material = Enum.Material.Neon
            part.Color = Color3.fromRGB(255, 70, 70)
            part.Transparency = 1
            part.Parent = workspace
            laserPart = part
        end

        if laserTarget ~= targetKey or not laserDestination or not laserOrigin
            or (destination - laserDestination).Magnitude > 30 then
            laserOrigin, laserDestination = origin, destination
        else
            local dt = math.clamp(deltaTime or 1 / 60, 0, 0.1)
            laserOrigin = laserOrigin:Lerp(origin, 1 - math.exp(-dt * 40))
            laserDestination = laserDestination:Lerp(destination, 1 - math.exp(-dt * 14))
        end
        laserTarget = targetKey

        local delta = laserDestination - laserOrigin
        local distance = delta.Magnitude
        if distance < 0.5 then return hideLaser() end
        laserPart.Size = Vector3.new(0.12, 0.12, distance)
        laserPart.CFrame = CFrame.lookAt(laserOrigin + delta * 0.5, laserDestination)
        laserPart.Transparency = 0
    end

    local remoteEvents = {}
    local aimRemoteSeen, aimRemoteHeld, aimRemoteAt = false, false, 0
    local namecallOld

    local function installRemoteWatcher()
        if namecallOld or destroyed or type(hookmetamethod) ~= "function" or type(getnamecallmethod) ~= "function" then
            return
        end
        local wrapper = function(self, ...)
            if not destroyed and getnamecallmethod() == "FireServer" and typeof(self) == "Instance"
                and self.ClassName == "RemoteEvent" then
                local name = string.lower(self.Name)
                local parent = self.Parent
                local parentName = parent and string.lower(parent.Name) or ""
                local inTof = string.find(parentName, "twist", 1, true) or string.find(parentName, "fate", 1, true)
                -- hanya remote AimHold serta remote tembak/lepas/batal milik Twist of Fate; remote lain (equip dll) diabaikan
                if name == "aimhold" or (inTof and (name == "fire" or name == "shoot"
                    or string.find(name, "release", 1, true) or string.find(name, "cancel", 1, true))) then
                    if #remoteEvents < 32 then
                        remoteEvents[#remoteEvents + 1] = { Name = name, Arg = (...), Time = os.clock() }
                    end
                end
            end
            return namecallOld(self, ...)
        end
        if type(newcclosure) == "function" then wrapper = newcclosure(wrapper) end
        local ok, old = pcall(hookmetamethod, game, "__namecall", wrapper)
        if ok then namecallOld = old end
    end

    local function processRemoteEvents()
        if #remoteEvents == 0 then return end
        local events = remoteEvents
        remoteEvents = {}
        if not hasTOF(LocalPlayer.Character) then return end
        for _, event in ipairs(events) do
            local held
            if event.Name == "aimhold" then
                held = type(event.Arg) ~= "boolean" or event.Arg == true
                aimRemoteSeen = true
            else
                held = false -- ditembak / dilepas / dibatalkan
            end
            aimRemoteHeld = held
            aimRemoteAt = event.Time
        end
    end

    local UserInputService = game:GetService("UserInputService")
    local function isAimHeld(character)
        processRemoteEvents()
        if aimRemoteSeen then
            -- status dari remote AimHold; batas 20 dtk hanya pengaman kalau event lepas terlewat
            return aimRemoteHeld and os.clock() - aimRemoteAt < 20
        end
        -- cadangan (remote belum pernah terlihat): hanya tombol kanan atau animasi aim yang sedang jalan.
        -- Klik kiri dan pemanggilan aimDirection TIDAK dihitung supaya laser tidak muncul di luar aim hold.
        if UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
            return true
        end
        local animator = character and character:FindFirstChildWhichIsA("Animator", true)
        if animator then
            for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                if track.IsPlaying and track.WeightCurrent > 0.5 then
                    local name = string.lower(tostring(track.Name) .. " " .. (track.Animation and tostring(track.Animation.Name) or ""))
                    if name:find("aim", 1, true) then return true end
                end
            end
        end
        return false
    end

    local function restoreHook()
        if effectsModule and originalAimDirection then
            pcall(function()
                effectsModule.aimDirection = originalAimDirection
            end)
        end
    end

    local function installHook()
        if destroyed or originalAimDirection or installing or os.clock() - lastInstallAttempt < 2 then return end
        installing = true
        lastInstallAttempt = os.clock()
        task.spawn(function()
            local ok = pcall(function()
                local modules = ReplicatedStorage:WaitForChild("Modules", 10)
                local items = modules and modules:WaitForChild("Items", 10)
                local tof = items and items:WaitForChild("TwistOfFate", 10)
                local effects = tof and tof:WaitForChild("TwistoffateEffects", 10)
                if not effects then error("TwistoffateEffects module not found") end
                local module = require(effects)
                if type(module) ~= "table" or type(module.aimDirection) ~= "function" then
                    error("Twist of Fate aimDirection unavailable")
                end

                local original = module.aimDirection
                module.aimDirection = function(character, cameraCFrame, ...)
                    lastAimCall = os.clock()
                    if destroyed or not State.Enabled then
                        return original(character, cameraCFrame, ...)
                    end
                    local shooter = character or LocalPlayer.Character
                    if not hasTOF(shooter) then
                        return original(character, cameraCFrame, ...)
                    end
                    local okAim, selected = pcall(selectTarget, shooter)
                    if okAim and selected and selected.Position and selected.Origin then
                        local direction = selected.Position - selected.Origin
                        if direction.Magnitude > 0.01 then
                            return direction.Unit
                        end
                    end
                    return original(character, cameraCFrame, ...)
                end

                effectsModule = module
                originalAimDirection = original
            end)
            installing = false
            if not ok then
            elseif destroyed then
                restoreHook()
            end
        end)
    end

    local sampler = RunService.Heartbeat:Connect(function()
        if destroyed or not (State.Enabled and State.Predict) then return end
        for _, target in collectTargets() do
            record(target.Root)
        end
    end)

    RunService:BindToRenderStep(renderName, Enum.RenderPriority.Last.Value, function(deltaTime)
        if destroyed then return end
        local camera = workspace.CurrentCamera

        if not State.Enabled or not State.ShowLaser then
            hideLaser()
            if State.Enabled and not originalAimDirection then installHook() end
            return
        end

        local character = LocalPlayer.Character
        if not hasTOF(character) then
            aimRemoteHeld = false
            hideLaser()
            return
        end

        if not originalAimDirection then installHook() end
        if not isAimHeld(character) then
            hideLaser()
            return
        end
        local selected
        local okTarget, result = pcall(selectTarget, character)
        if okTarget then selected = result end
        if selected and selected.Origin and selected.Position then
            updateLaser(selected.Origin, selected.Position, selected.Data and selected.Data.Character, deltaTime)
        else
            hideLaser()
        end
    end)

    local API = {}
    function API:Set(key, value)
        if destroyed or State[key] == nil then return end
        State[key] = value
        if key == "Enabled" and value == true then installHook() end
        if key == "ShowLaser" and value == true then installRemoteWatcher() end
        if key == "Enabled" and value ~= true then hideLaser() end
    end
    function API:GetState()
        return State
    end
    function API:Destroy()
        if destroyed then return end
        destroyed = true
        State.Enabled = false
        pcall(function() RunService:UnbindFromRenderStep(renderName) end)
        sampler:Disconnect()
        restoreHook()
        if laserPart then pcall(function() laserPart:Destroy() end); laserPart = nil end
        table.clear(history)
        table.clear(motionState)
        if ENV_TOF.__CYELL_TOF_SILENTAIM == API then
            ENV_TOF.__CYELL_TOF_SILENTAIM = nil
        end
    end

    ENV_TOF.__CYELL_TOF_SILENTAIM = API
    return API
end)()
Library:OnUnload(function()
    SilentAimGun:Destroy()
end)

local function killerRecovering(character)
    if character:GetAttribute("LowerBodyStabilize") ~= true then
        return false
    end
    local allowedSpeed = character:GetAttribute("AC_AllowedSpeed")
    return not (type(allowedSpeed) == "number" and allowedSpeed >= 10)
end

local function hasAttackAnimation(killerCharacter, lead, windupOnly)
    local humanoid = killerCharacter and killerCharacter:FindFirstChildOfClass("Humanoid")
    local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
    if not animator then
        return nil
    end

    for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
        if track.IsPlaying and track.Animation and not handledTracks[track] then
            local id = string.match(track.Animation.AnimationId, "%d+")
            if id and VD_VALID_PARRY_IDS[id] and not W_SKIP_IDS[id] then
                local windup = ATTACK_WINDUP[id]
                local skipWave = windupOnly ~= nil and WAVE_SKILL_ANIMS[id] == true
                local skipNonWindup = windupOnly == true and windup == nil
                if not skipWave and not skipNonWindup then
                    if lead == nil or windup == nil or track.TimePosition >= windup - lead then
                        return track
                    end
                end
            end
        end
    end

    return nil
end

local function getDagger()
    local character = LocalPlayer.Character
    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
    return (character and character:FindFirstChild("Parrying Dagger"))
        or (backpack and backpack:FindFirstChild("Parrying Dagger"))
end

local function ownsDagger(controller, dagger)
    local tool = rawget(controller, "tool")
    return tool == dagger or (typeof(tool) == "Instance" and tool:IsDescendantOf(dagger))
end

local function rememberController(controller)
    if type(controller) ~= "table" then
        return
    end
    local ok, method = pcall(function()
        return controller.Parry
    end)
    if ok and type(method) == "function" then
        controllerCache[controller] = true
    end
end

local function scanParryControllers(force)
    local now = os.clock()
    if not force and now - lastControllerScanAt < CONFIG.ControllerScanInterval then
        return
    end
    lastControllerScanAt = now

    local getgcFunction = getgc
    if type(getgcFunction) ~= "function" then
        return
    end

    local ok, objects = pcall(getgcFunction, true)
    if not ok or type(objects) ~= "table" then
        return
    end

    for _, object in pairs(objects) do
        if type(object) == "table"
            and rawget(object, "cooldownToken") ~= nil
            and rawget(object, "isParryOnCooldown") ~= nil then
            rememberController(object)
        end
    end
end

local ACTION_BLOCK_ATTRIBUTES = {
    "isVaulting", "IsVaulting", "isSliding", "IsSliding",
    "isRepairing", "IsRepairing", "isHealing", "IsHealing",
    "isRescuing", "IsRescuing", "isUnhooking", "IsUnhooking",
    "isInteracting", "IsInteracting",
}

local function performingBlockedAction()
    if not CONFIG.CheckActionSafety then
        return false
    end

    local character = LocalPlayer.Character
    for _, object in ipairs({LocalPlayer, character}) do
        if object then
            for _, attribute in ipairs(ACTION_BLOCK_ATTRIBUTES) do
                if object:GetAttribute(attribute) == true then
                    return true
                end
            end
        end
    end

    return false
end

local function hardBusy(controller)
    local character = controller.character
    return character == nil
        or character:GetAttribute("Trapped") == true
        or character:GetAttribute("IsCarried") == true
        or character:GetAttribute("IsHooked") == true
        or LocalPlayer:GetAttribute("IsDead") == true
end

local function executeParry()
    local character = LocalPlayer.Character
    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
    local dagger = getDagger()

    if not dagger then
        return
    end

    if backpack and dagger.Parent == backpack then
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            pcall(function()
                humanoid:EquipTool(dagger)
            end)
            RunService.Heartbeat:Wait()
        end
    end

    local hasOwnedController = false
    for controller in pairs(controllerCache) do
        if ownsDagger(controller, dagger) then
            hasOwnedController = true
            break
        end
    end

    if not hasOwnedController then
        scanParryControllers(true)
    end

    for controller in pairs(controllerCache) do
        if ownsDagger(controller, dagger) then
            if not controller.isParryOnCooldown then
                local oldBusy = rawget(controller, "_isBusy")
                local okBusy = pcall(function()
                    rawset(controller, "_isBusy", hardBusy)
                end)

                local canUse = true
                local okCanUse, canUseResult = pcall(function()
                    return type(controller.CanUse) ~= "function" or controller:CanUse()
                end)
                if okCanUse then
                    canUse = canUseResult == true
                else
                    canUse = false
                end

                if canUse then
                    local okParry, parryMethod = pcall(function()
                        return controller.Parry
                    end)
                    if okParry and type(parryMethod) == "function" then
                        task.spawn(function()
                            pcall(parryMethod, controller)
                        end)
                    end
                end

                if okBusy then
                    pcall(function()
                        rawset(controller, "_isBusy", oldBusy)
                    end)
                end
            end
        end
    end

end

local circlePart
local function updateCircle()
    local root = getRoot(LocalPlayer.Character)
    if not CONFIG.Enabled or not CONFIG.ShowCircle or not root then
        if circlePart then
            circlePart:Destroy()
            circlePart = nil
        end
        return
    end

    if not circlePart or not circlePart.Parent then
        circlePart = Instance.new("Part")
        circlePart.Name = "CYELL_ParryRangeCircle"
        circlePart.Anchored = true
        circlePart.CanCollide = false
        circlePart.CanTouch = false
        circlePart.CanQuery = false
        circlePart.CastShadow = false
        circlePart.Transparency = 1
        circlePart.Size = Vector3.new(0.05, 0.05, 0.05)
        for index = 1, 128 do
            local segment = Instance.new("BoxHandleAdornment")
            segment.Name = tostring(index)
            segment.Adornee = circlePart
            segment.Transparency = 0
            segment.ZIndex = 1
            segment.Parent = circlePart
        end
        circlePart.Parent = workspace.CurrentCamera
    end

    local radius = CONFIG.ParryRange
    if circlePart:GetAttribute("Radius") ~= radius or circlePart:GetAttribute("Color") ~= CONFIG.CircleColor then
        circlePart:SetAttribute("Radius", radius)
        circlePart:SetAttribute("Color", CONFIG.CircleColor)
        local step = math.pi * 2 / 128
        local length = 2 * radius * math.tan(step / 2) + 0.02
        for index = 1, 128 do
            local segment = circlePart:FindFirstChild(tostring(index))
            if segment then
                local angle = step * index
                segment.Color3 = CONFIG.CircleColor
                segment.Size = Vector3.new(0.16, 0.06, length)
                segment.CFrame = CFrame.Angles(0, angle, 0) * CFrame.new(radius, 0, 0)
            end
        end
    end
    circlePart.CFrame = CFrame.new(root.Position.X, root.Position.Y - 2.85, root.Position.Z)
end

local function isFacingKiller(target)
    local character = LocalPlayer.Character
    local root = getRoot(character)
    if not root or not target or not target.RootPart then
        return false
    end

    local offset = target.RootPart.Position - root.Position
    if offset.Magnitude <= 0.001 then
        return true
    end

    local direction = offset.Unit
    local dot = math.clamp(root.CFrame.LookVector:Dot(direction), -1, 1)
    local angle = math.deg(math.acos(dot))
    return angle <= CONFIG.FaceSensitivity
end

local function heartbeatTick()
    if not running then
        return
    end
    updateCircle()
    if not CONFIG.Enabled then
        return
    end

    if performingBlockedAction() then
        return
    end

    if getDagger() then
        scanParryControllers(false)
    end

    local okPing, ping = pcall(function()
        return LocalPlayer:GetNetworkPing()
    end)
    if not okPing or type(ping) ~= "number" then
        ping = 0
    end
    local lead = CONFIG.SkillLeadMs / 1000 + ping

    local target = nearestKiller(CONFIG.ParryRange)
    local now = os.clock()
    if not target or killerRecovering(target.Character) then
        return
    end
    if not CONFIG.AggressiveMode and not isFacingKiller(target) then
        return
    end

    local attackTrack = hasAttackAnimation(target.Character, lead, nil)
    if not attackTrack then
        return
    end

    if now - lastParryAt < CONFIG.Debounce then
        return
    end

    handledTracks[attackTrack] = true
    lastParryAt = now
    task.spawn(executeParry)
end

heartbeatConnection = RunService.Heartbeat:Connect(function()
    pcall(heartbeatTick)
end)

ENV[SESSION_KEY] = {
    Stop = function()
        running = false
        if heartbeatConnection then
            heartbeatConnection:Disconnect()
            heartbeatConnection = nil
        end
        table.clear(controllerCache)
        if circlePart then
            circlePart:Destroy()
            circlePart = nil
        end
        if parryShortcutGui then
            parryShortcutGui:Destroy()
            parryShortcutGui = nil
        end
    end,
}

local function startPlayerESP()
if type(_G.SUKIPlayerESP_Unload) == "function" then pcall(_G.SUKIPlayerESP_Unload) end
if type(getgenv) == "function" and getgenv().KinonStandalonePlayerESP then
    pcall(function() getgenv().KinonStandalonePlayerESP:Destroy() end)
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TextService = game:GetService("TextService")
local CollectionService = game:GetService("CollectionService")
local LocalPlayer = Players.LocalPlayer

local CONFIG = {
    ShowSurvivor = false,
    ShowKiller = false,
    ShowName = true,
    ShowDistance = true,
    ShowStatus = true,
    ShowItem = false,
    ShowHookCount = true,
    Highlight = false,
    Outline = true,
    FillTransparency = 0,
    MaxDistance = 1500,
    SurvivorColor = Color3.fromRGB(57, 255, 20),
    KillerColor = Color3.fromRGB(255, 40, 40),
    InjuredColor = Color3.fromRGB(255, 140, 0),
    HookedColor = Color3.fromRGB(240, 240, 255),
    CarriedColor = Color3.fromRGB(255, 220, 100),
    DownedColor = Color3.fromRGB(255, 40, 40),
}

local running = true
local tracked = {}
local connections = {}
local hookRecords = setmetatable({}, {__mode = "k"})
local iconCache, itemIndex, itemIndexAt = {}, nil, 0

local function connect(signal, callback)
    local c = signal:Connect(callback)
    connections[#connections + 1] = c
    return c
end

local function roleOf(player, character)
    local teamName = player and player.Team and string.lower(player.Team.Name) or ""
    if teamName:find("killer", 1, true) then return "Killer" end
    if teamName:find("survivor", 1, true) then return "Survivor" end

    local role = character and (character:GetAttribute("Role") or character:GetAttribute("TeamRole")
        or character:GetAttribute("Team"))
    if role == nil and player then role = player:GetAttribute("Role") or player:GetAttribute("Team") end
    if type(role) == "string" then
        local value = role:lower()
        for _, keyword in ipairs({ "killer", "slasher", "stalker", "monster", "hunter", "hidden", "masked", "abysswalker", "veil", "butcher" }) do
            if value:find(keyword, 1, true) then return "Killer" end
        end
        if value:find("survivor", 1, true) then return "Survivor" end
    end

    if character then
        if character:GetAttribute("IsKiller") == true or character:GetAttribute("IsMonster") == true
            or character:GetAttribute("MorphedKiller") == true or character:FindFirstChild("Lookscriptkiller", true) then
            return "Killer"
        end
        for _, tag in ipairs({ "Killer", "KillerBot", "Monster", "Slasher" }) do
            local ok, tagged = pcall(CollectionService.HasTag, CollectionService, character, tag)
            if ok and tagged then return "Killer" end
        end
        local name = string.lower(character.Name)
        for _, keyword in ipairs({ "killer", "slasher", "stalker", "monster", "hunter", "hidden", "masked", "abysswalker", "veil", "butcher" }) do
            if name:find(keyword, 1, true) then return "Killer" end
        end
        if character:GetAttribute("IsSurvivor") == true or character:GetAttribute("IsSurvivorBot") == true then
            return "Survivor"
        end
        for _, tag in ipairs({ "Survivor", "SurvivorBot", "SurvivorNPC" }) do
            local ok, tagged = pcall(CollectionService.HasTag, CollectionService, character, tag)
            if ok and tagged then return "Survivor" end
        end
    end
    return "Survivor"
end

local function hookCountOf(player, character)
    if not player then return 0 end
    for _, key in ipairs({"HookCount", "Hooks", "HookedCount", "HookStages"}) do
        local value = character:GetAttribute(key)
        if value == nil then value = player:GetAttribute(key) end
        if typeof(value) == "number" then
            return math.max(0, math.floor(value))
        end
    end

    local record = hookRecords[player]
    if not record or record.character ~= character then
        record = {
            character = character,
            count = character:GetAttribute("IsHooked") == true and 1 or 0,
            last = character:GetAttribute("IsHooked") == true,
            lastAt = 0,
        }
        hookRecords[player] = record
        connect(character:GetAttributeChangedSignal("IsHooked"), function()
            if hookRecords[player] ~= record then return end
            local hooked = character:GetAttribute("IsHooked") == true
            if hooked and not record.last and os.clock() - record.lastAt > 1 then
                record.count += 1
                record.lastAt = os.clock()
            end
            record.last = hooked
        end)
    end
    return record.count
end

local function statusOf(character)
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if character:GetAttribute("IsHooked") == true then
        return "HOOKED", CONFIG.HookedColor
    end
    if character:GetAttribute("IsCarried") == true then
        return "CARRIED", CONFIG.CarriedColor
    end
    if character:GetAttribute("Knocked") == true or character:GetAttribute("Downed") == true
        or character:GetAttribute("IsDowned") == true then
        return "DOWNED", CONFIG.DownedColor
    end
    if humanoid then
        if humanoid.Health <= 0 then return "DEAD", CONFIG.DownedColor end
        if humanoid.Health < humanoid.MaxHealth - 0.01 then
            return "INJURED", CONFIG.InjuredColor
        end
    end
    return "ALIVE", nil
end

local function toThumbnail(value)
    if value == nil then return nil end
    local id = tostring(value)
    if id == "" then return nil end
    if id:find("rbxthumb://", 1, true) then return id end
    local assetId = id:match("%d+")
    if assetId then
        return ("rbxthumb://type=Asset&id=%s&w=150&h=150"):format(assetId)
    end
    return nil
end

local function readIcon(instance)
    if not instance then return nil end
    for _, property in ipairs({"Texture", "TextureId", "Image", "ImageId", "Icon", "Thumbnail", "ThumbnailImage"}) do
        local ok, value = pcall(function() return instance[property] end)
        if ok and type(value) == "string" then
            local result = toThumbnail(value)
            if result then return result end
        end
        local attribute = instance:GetAttribute(property)
        if type(attribute) == "string" or type(attribute) == "number" then
            local result = toThumbnail(attribute)
            if result then return result end
        end
    end
    for _, descendant in ipairs(instance:GetDescendants()) do
        if descendant:IsA("ImageLabel") or descendant:IsA("ImageButton") then
            local result = toThumbnail(descendant.Image)
            if result then return result end
        elseif descendant:IsA("Decal") or descendant:IsA("Texture") then
            local result = toThumbnail(descendant.Texture)
            if result then return result end
        end
    end
    return nil
end

local function findItemTemplate(name)
    local itemsFolder = ReplicatedStorage:FindFirstChild("Items")
    local direct = itemsFolder and itemsFolder:FindFirstChild(name)
    if direct then return direct end

    if not itemIndex or os.clock() - itemIndexAt > 120 then
        itemIndex, itemIndexAt = {}, os.clock()
        for _, instance in ipairs(ReplicatedStorage:GetDescendants()) do
            if instance:IsA("Tool") or instance:IsA("Folder") or instance:IsA("Model")
                or instance:IsA("Configuration") or instance:IsA("StringValue") then
                itemIndex[instance.Name] = itemIndex[instance.Name] or instance
            end
        end
    end
    return itemIndex[name]
end

local function itemIcon(name, player)
    if not name or name == "" then return nil end
    if iconCache[name] then return iconCache[name] end
    local template = findItemTemplate(name)
    local icon = template and readIcon(template)

    if not icon and player then
        local backpack = player:FindFirstChildOfClass("Backpack")
        for _, holder in ipairs({player.Character, backpack}) do
            local tool = holder and holder:FindFirstChild(name)
            if tool then
                icon = readIcon(tool)
                if icon then break end
            end
        end
    end
    if icon then iconCache[name] = icon end
    return icon
end

local function equippedItem(player, character)
    local attr = player and player:GetAttribute("EquippedItem") or nil
    if attr == nil or attr == "" then attr = character:GetAttribute("EquippedItem") end
    if attr ~= nil and tostring(attr) ~= "" then return tostring(attr) end

    local tool = character:FindFirstChildOfClass("Tool")
    if tool then return tool.Name end

    local backpack = player and player:FindFirstChildOfClass("Backpack")
    if backpack then
        local equippedName = (player and player:GetAttribute("Item")) or character:GetAttribute("Item")
        if equippedName then return tostring(equippedName) end
    end
    return nil
end

local gui = Instance.new("ScreenGui")
gui.Name = "CYELL_PlayerESP"
gui.IgnoreGuiInset = true
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")

local function make(class, parent, props)
    local object = Instance.new(class)
    for key, value in props do object[key] = value end
    object.Parent = parent
    return object
end

local function makeText(parent, size)
    return make("TextLabel", parent, {
        AnchorPoint = Vector2.new(0.5, 0.5),
        BackgroundTransparency = 1,
        Size = UDim2.fromOffset(620, size + 4),
        Font = Enum.Font.GothamBold,
        TextSize = size,
        TextXAlignment = Enum.TextXAlignment.Center,
        TextYAlignment = Enum.TextYAlignment.Center,
        TextWrapped = false,
        TextTruncate = Enum.TextTruncate.AtEnd,
        TextStrokeColor3 = Color3.new(0, 0, 0),
        TextStrokeTransparency = 0.12,
        Visible = false,
    })
end

local function escapeRichText(value)
    return tostring(value)
        :gsub("&", "&amp;")
        :gsub("<", "&lt;")
        :gsub(">", "&gt;")
        :gsub('"', "&quot;")
        :gsub("'", "&apos;")
end

local function colorToHex(color)
    return string.format("#%02X%02X%02X",
        math.floor(color.R * 255 + 0.5),
        math.floor(color.G * 255 + 0.5),
        math.floor(color.B * 255 + 0.5)
    )
end

local function clearPlayer(player)
    local entry = tracked[player]
    if not entry then return end
    entry.root:Destroy()
    if entry.highlight then entry.highlight:Destroy() end
    tracked[player] = nil
end

local function makeEntry(player)
    local root = make("BillboardGui", gui.Parent, {
        Name = "CYELL_ESPTag",
        AlwaysOnTop = true,
        LightInfluence = 0,
        ResetOnSpawn = false,
        Size = UDim2.fromOffset(620, 34),
        SizeOffset = Vector2.new(0, 0.5),
        StudsOffsetWorldSpace = Vector3.new(0, 1.4, 0),
        Enabled = false,
    })
    local entry = {root = root}
    entry.name = makeText(root, 12)
    entry.name.RichText = true
    entry.status = makeText(root, 10)
    entry.status.Visible = false
    entry.info = makeText(root, 10)
    entry.info.AnchorPoint = Vector2.new(0.5, 0.5)
    entry.icon = make("ImageLabel", root, {
        AnchorPoint = Vector2.new(0, 0.5),
        BackgroundTransparency = 1,
        Size = UDim2.fromOffset(16, 16),
        ScaleType = Enum.ScaleType.Fit,
        Visible = false,
    })
    tracked[player] = entry
    return entry
end

local function updateTarget(targetKey, character, player, isBot)
    if player == LocalPlayer or not character then return end
    local camera = workspace.CurrentCamera
    local root = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Head")
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not camera or not root or not humanoid then clearPlayer(targetKey) return end

    local killer = roleOf(player, character) == "Killer"
    local wanted = (killer and CONFIG.ShowKiller) or (not killer and CONFIG.ShowSurvivor)
    local distance = (camera.CFrame.Position - root.Position).Magnitude
    if not wanted or distance > CONFIG.MaxDistance then clearPlayer(targetKey) return end

    local entry = tracked[targetKey] or makeEntry(targetKey)
    local base = killer and CONFIG.KillerColor or CONFIG.SurvivorColor
    local status, statusColor = statusOf(character)
    local color = statusColor or base

    do
        if not entry.highlight or entry.highlight.Parent ~= character then
            if entry.highlight then entry.highlight:Destroy() end
            entry.highlight = make("Highlight", character, {DepthMode = Enum.HighlightDepthMode.AlwaysOnTop})
        end
        entry.highlight.FillColor = base
        entry.highlight.OutlineColor = color
        entry.highlight.FillTransparency = CONFIG.Highlight and CONFIG.FillTransparency or 1
        entry.highlight.OutlineTransparency = CONFIG.Outline and 0 or 1
    end

    local viewport = camera.ViewportSize
    entry.root.Adornee = character:FindFirstChild("Head") or root
    entry.root.Enabled = true

    local displayName
    if player then
        displayName = player.DisplayName ~= "" and player.DisplayName or player.Name
    else
        displayName = tostring(character:GetAttribute("DisplayName") or character.Name)
    end
    local roleText = killer and "KILLER" or "SURVIVOR"
    local titleParts = {
        '<font color="' .. colorToHex(base) .. '">[' .. roleText .. ']</font>'
    }
    if isBot then
        titleParts[#titleParts + 1] = '<font color="#FFFFFF">[BOT]</font>'
    end
    if CONFIG.ShowName then
        titleParts[#titleParts + 1] = '<font color="#FFFFFF">' .. escapeRichText(displayName) .. '</font>'
    end
    if CONFIG.ShowDistance then
        titleParts[#titleParts + 1] = '<font color="#D5D9E0">' .. tostring(math.floor(distance)) .. 'm</font>'
    end

    entry.name.Size = UDim2.fromOffset(math.max(180, math.min(viewport.X - 16, 680)), 17)
    entry.name.Text = table.concat(titleParts, "  ")
    entry.name.TextColor3 = color
        entry.name.Visible = true

    local detailParts = {}
    if CONFIG.ShowStatus then
        local healthPercent = humanoid.MaxHealth > 0
            and math.clamp(math.floor((humanoid.Health / humanoid.MaxHealth) * 100 + 0.5), 0, 100)
            or 0
        detailParts[#detailParts + 1] = "HP: " .. tostring(healthPercent) .. "%"
        if status ~= "ALIVE" then detailParts[#detailParts + 1] = status end
    end

    if CONFIG.ShowHookCount and not killer and player then
        detailParts[#detailParts + 1] = "Hook Count: " .. tostring(hookCountOf(player, character))
    end
    local item = CONFIG.ShowItem and equippedItem(player, character) or nil
    if item then detailParts[#detailParts + 1] = "Item: " .. escapeRichText(item) end

    local detailsText = table.concat(detailParts, "  |  ")
    local textWidth = 0
    if detailsText ~= "" then
        local measured = TextService:GetTextSize(detailsText, 10, Enum.Font.GothamBold, Vector2.new(4000, 20))
        textWidth = math.ceil(measured.X) + 8
    end

    entry.name.Position = UDim2.new(0.5, 0, 0, detailsText ~= "" and 9 or 25)
    entry.info.Text = detailsText
    entry.info.TextColor3 = statusColor or Color3.fromRGB(235, 238, 242)
    entry.info.Size = UDim2.fromOffset(math.max(textWidth, 1), 14)
    entry.info.Position = UDim2.new(0.5, 0, 0, 26)
    entry.info.Visible = detailsText ~= ""
    entry.icon.Image = ""
    entry.icon.Visible = false
end

local function updatePlayer(player)
    updateTarget(player, player and player.Character, player, false)
end

local survivorBotCache, survivorBotCacheAt = {}, 0
local function refreshSurvivorBots()
    local now = os.clock()
    if now - survivorBotCacheAt < 0.45 then return survivorBotCache end
    survivorBotCacheAt = now

    local list, seen = {}, {}
    local function add(model)
        if not model or not model:IsA("Model") or seen[model]
            or Players:GetPlayerFromCharacter(model) or model == LocalPlayer.Character then return end
        if not model:FindFirstChildOfClass("Humanoid") or roleOf(nil, model) ~= "Survivor" then return end
        seen[model] = true
        list[#list + 1] = model
    end

    for _, tag in ipairs({ "SurvivorBot", "Survivor", "SurvivorNPC" }) do
        pcall(function()
            for _, model in ipairs(CollectionService:GetTagged(tag)) do add(model) end
        end)
    end
    for _, folderName in ipairs({ "Survivors", "SurvivorBots", "Bots", "NPCs", "Characters", "Entities" }) do
        local folder = workspace:FindFirstChild(folderName)
        if folder then
            for _, descendant in ipairs(folder:GetDescendants()) do
                if descendant:IsA("Model") then add(descendant) end
            end
        end
    end
    survivorBotCache = list
    return list
end

local BIND = "CYELL_PlayerESP"
pcall(function() RunService:UnbindFromRenderStep(BIND) end)
RunService:BindToRenderStep(BIND, Enum.RenderPriority.Last.Value + 1, function()
    if not running then return end
    local activeBots = {}
    for _, player in Players:GetPlayers() do
        pcall(updatePlayer, player)
    end
    for _, model in ipairs(refreshSurvivorBots()) do
        activeBots[model] = true
        pcall(updateTarget, model, model, Players:GetPlayerFromCharacter(model), true)
    end
    for targetKey in pairs(tracked) do
        if typeof(targetKey) == "Instance" and targetKey:IsA("Model") and not activeBots[targetKey] then
            clearPlayer(targetKey)
        end
    end
end)
connect(Players.PlayerRemoving, clearPlayer)

local API = {Config = CONFIG}

function API:Destroy()
    if not running then return end
    running = false
    pcall(function() RunService:UnbindFromRenderStep(BIND) end)
    for _, connection in connections do connection:Disconnect() end
    for player in tracked do clearPlayer(player) end
    gui:Destroy()
end

if type(getgenv) == "function" then getgenv().KinonStandalonePlayerESP = API end
return API
end

local ESP = startPlayerESP()
Library:OnUnload(function()
    ESP:Destroy()
end)

local ESPPanel = VisualTab:AddGroupbox({ Name = "Player ESP", Side = 1 })

local function addESPToggle(key, text)
    return ESPPanel:AddToggle("CY_ESP_" .. key, {
        Text = text,
        Default = ESP.Config[key],
        Callback = function(value)
            ESP.Config[key] = value
        end,
    })
end

for _, role in { "Survivor", "Killer" } do
    addESPToggle("Show" .. role, "Show " .. role):AddColorPicker("CY_ESP_" .. role .. "Color", {
        Default = ESP.Config[role .. "Color"],
        Title = role .. " Color",
        Callback = function(color)
            ESP.Config[role .. "Color"] = color
        end,
    })
end
addESPToggle("ShowName", "Show Name")
addESPToggle("ShowDistance", "Show Distance")
addESPToggle("ShowStatus", "Show Status")
ESPPanel:AddToggle("CY_ESP_ShowItem", {
    Text = "Show Item",
    Default = ESP.Config.ShowItem,
    Callback = function(value)
        ESP.Config.ShowItem = value
        if not value then Popup.Close() end
    end,
})
addESPToggle("ShowHookCount", "Hook Count")
addESPToggle("Highlight", "Highlight Fill")
addSlider(ESPPanel, "CY_ESP_FillStrength", {
    Text = "Fill Strength",
    Default = math.floor((1 - ESP.Config.FillTransparency) * 100 + 0.5),
    Min = 0,
    Max = 100,
    Rounding = 0,
    Suffix = "%",
    Callback = function(value)
        ESP.Config.FillTransparency = 1 - math.clamp(value, 0, 100) / 100
    end,
})
ESPPanel:AddToggle("CY_ESP_OutlineOn", {
    Text = "Highlight Outline",
    Default = true,
    Callback = function(value)
        ESP.Config.Outline = value == true
    end,
})
addSlider(ESPPanel, "CY_ESP_MaxDistance", {
    Text = "Max Distance",
    Default = ESP.Config.MaxDistance,
    Min = 100,
    Max = 3000,
    Rounding = 0,
    Suffix = "m",
    Callback = function(value)
        ESP.Config.MaxDistance = value
    end,
})

local function startSkillCheck()
    local ENV = (type(getgenv) == "function" and getgenv()) or _G
    if type(ENV.KinonAutoSkillCheckUnload) == "function" then
        pcall(ENV.KinonAutoSkillCheckUnload)
    end

    local CFG = {
        Generator = false,
        GeneratorMode = "Legit",
        Beartrap = false,
        BeartrapMode = "Legit",
    }

    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local VirtualInputManager = game:GetService("VirtualInputManager")
    local GuiService = game:GetService("GuiService")
    local LocalPlayer = Players.LocalPlayer

    local running = true
    local busy = false
    local busySince = 0
    local genConnection
    local trapConnection
    local activeLine
    local activeRotation
    local hookInstalled = false
    local instantRemoteHookInstalled = false
    local method = 1
    local failCount = 0
    local promptAt
    local promptTarget
    local methodChangedAt = 0
    local trapBusy = false
    local trapCheck
    local trapLastRotation
    local trapLastTime
    local trapOmega = 0
    local trapDeltaTime = 0.016
    local API = {}

    local function playerGui()
        return LocalPlayer and LocalPlayer:FindFirstChildOfClass("PlayerGui")
    end

    local function activeCheck()
        local guiParent = playerGui()
        if not guiParent then return nil end

        for _, name in ipairs({"SkillCheckPromptGui", "SkillCheckPromptGui-con"}) do
            local screen = guiParent:FindFirstChild(name)
            if screen and screen.Enabled ~= false then
                local check = screen:FindFirstChild("Check")
                if check and check.Visible then return check end
            end
        end
        return nil
    end

    local function actionButton()
        local guiParent = playerGui()
        local mobileGui = guiParent and guiParent:FindFirstChild("Survivor-mob")
        local controls = mobileGui and mobileGui:FindFirstChild("Controls")
        if not controls then return nil end

        local action = controls:FindFirstChild("action")
        if action and action:IsA("GuiObject") then return action end
        return controls:FindFirstChild("check", true)
    end

    local function buttonCenter(button)
        local position = button.AbsolutePosition
        local size = button.AbsoluteSize
        local insetX, insetY = 0, 0
        local screenGui = button:FindFirstAncestorWhichIsA("ScreenGui")
        if not (screenGui and screenGui.IgnoreGuiInset) then
            local inset = GuiService:GetGuiInset()
            insetX, insetY = inset.X, inset.Y
        end
        return position.X + size.X * 0.5 + insetX,
            position.Y + size.Y * 0.5 + insetY
    end

    local function pressStep(kind, button, visible)
        if kind == 1 then
            if not visible or type(firesignal) ~= "function" then return false end
            return pcall(function()
                firesignal(button.MouseButton1Down)
                task.wait(0.005)
                firesignal(button.MouseButton1Up)
            end)
        elseif kind == 2 then
            if not visible then return false end
            return pcall(function()
                local x, y = buttonCenter(button)
                local touchId = 8822 + math.random(1, 9999)
                VirtualInputManager:SendTouchEvent(touchId, 0, x, y)
                task.wait(0.005)
                VirtualInputManager:SendTouchEvent(touchId, 2, x, y)
            end)
        end
        return pcall(function()
            VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
            task.wait(0.005)
            VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
        end)
    end

    local PRESS_ORDERS = {
        {1, 2, 3},
        {2, 3, 1},
        {3, 1, 2},
    }

    local function goalRotationOf(check)
        local goal = check and check:FindFirstChild("Goal")
        return goal and goal.Rotation or nil
    end

    local function press()
        if not running then return false end
        if method ~= 1 and os.clock() - methodChangedAt > 25 then
            method = 1
        end

        local button = actionButton()
        local visible = button and button:IsA("GuiObject") and button.Visible
        local checkAtPress = activeCheck()
        local goalAtPress = goalRotationOf(checkAtPress)

        for _, kind in ipairs(PRESS_ORDERS[method]) do
            if pressStep(kind, button, visible) then break end
        end

        task.delay(0.4, function()
            if not running then return end
            local currentCheck = activeCheck()
            if currentCheck and checkAtPress and currentCheck == checkAtPress
                and goalRotationOf(currentCheck) == goalAtPress then
                failCount += 1
                if failCount >= 3 then
                    failCount = 0
                    method = method % #PRESS_ORDERS + 1
                    methodChangedAt = os.clock()
                end
            else
                failCount = 0
            end
        end)
        return true
    end

    local function inRange(lineRotation, goalRotation, minOffset, maxOffset)
        lineRotation = lineRotation % 360
        local minAngle = (goalRotation + minOffset) % 360
        local maxAngle = (goalRotation + maxOffset) % 360
        if maxAngle < minAngle then
            return lineRotation >= minAngle or lineRotation <= maxAngle
        end
        return lineRotation >= minAngle and lineRotation <= maxAngle
    end

    local function getPing()
        local value = 0.06
        pcall(function()
            local ping = LocalPlayer:GetNetworkPing()
            if type(ping) == "number" and ping > 0 then value = ping end
        end)
        return value
    end

    local function calledByExecutor()
        if type(checkcaller) ~= "function" then return false end
        local ok, value = pcall(checkcaller)
        return ok and value == true
    end

    local function installRotationHook()
        if hookInstalled or type(hookmetamethod) ~= "function" then return end
        local wrap = type(newcclosure) == "function" and newcclosure or function(fn) return fn end
        local originalIndex
        local ok = pcall(function()
            originalIndex = hookmetamethod(game, "__index", wrap(function(self, key)
                if running and key == "Rotation" and activeLine and self == activeLine
                    and activeRotation and not calledByExecutor() then
                    return activeRotation
                end
                return originalIndex(self, key)
            end))
        end)
        hookInstalled = ok and originalIndex ~= nil
    end

    local function installInstantRemoteHook()
        if instantRemoteHookInstalled
            or type(hookmetamethod) ~= "function"
            or type(getnamecallmethod) ~= "function" then
            return
        end

        local wrap = type(newcclosure) == "function" and newcclosure or function(fn) return fn end
        local originalNamecall
        local ok = pcall(function()
            originalNamecall = hookmetamethod(game, "__namecall", wrap(function(self, ...)
                local callMethod = getnamecallmethod()
                if running and callMethod == "FireServer" and typeof(self) == "Instance"
                    and self.ClassName == "RemoteEvent" and not calledByExecutor() then
                    local remoteName = self.Name

                    if CFG.Generator and CFG.GeneratorMode == "Instant" then
                        if remoteName == "SkillCheckFailEvent" then
                            local remoteParent = self.Parent
                            local validEvent = remoteParent and (
                                remoteParent:FindFirstChild("Skillcheckvalidated")
                                or remoteParent:FindFirstChild("SkillCheckResultEvent")
                            )
                            if validEvent and validEvent.ClassName == "RemoteEvent" then
                                local fire = validEvent.FireServer
                                return fire(validEvent, true)
                            end
                            return nil
                        elseif remoteName == "SkillCheckResultEvent" or remoteName == "Skillcheckvalidated" then
                            local args = table.pack(...)
                            if args.n == 0 then args.n = 1 end
                            args[1] = true
                            return originalNamecall(self, table.unpack(args, 1, args.n))
                        end
                    end

                    if CFG.Beartrap and CFG.BeartrapMode == "Instant"
                        and remoteName == "TrapSkillResult" then
                        local args = table.pack(...)
                        for index = 1, args.n do
                            if type(args[index]) == "boolean" then
                                args[index] = true
                            elseif type(args[index]) == "string" then
                                local value = string.lower(args[index])
                                if value == "fail" or value == "miss" or value == "bad" then
                                    args[index] = "Perfect"
                                end
                            end
                        end
                        return originalNamecall(self, table.unpack(args, 1, args.n))
                    end
                end
                return originalNamecall(self, ...)
            end))
        end)
        instantRemoteHookInstalled = ok and originalNamecall ~= nil
    end

    local function trapVisible(check)
        local perfect = check and check:FindFirstChild("TrapPerfect")
        local goal = check and check:FindFirstChild("TrapGoal")
        return (perfect and perfect.Visible) or (goal and goal.Visible) or false
    end

    local function generatorStep()
        if not running or not CFG.Generator then return end

        if busy and os.clock() - busySince > 1.2 then
            busy = false
            activeLine = nil
            activeRotation = nil
            promptAt = nil
            promptTarget = nil
        end
        if busy then return end

        local check = activeCheck()
        if not check then
            promptAt = nil
            promptTarget = nil
            return
        end

        local line = check:FindFirstChild("Line")
        local goal = check:FindFirstChild("Goal")
        if not line or not goal then return end

        local character = LocalPlayer.Character
        if trapVisible(check) or (character and (
            character:GetAttribute("Trapped") == true
            or character:GetAttribute("EscapingTrap") == true
        )) then
            return
        end

        if CFG.GeneratorMode == "Instant" then
            installRotationHook()
            if promptAt == nil or promptTarget ~= goal then
                promptAt = os.clock()
                promptTarget = goal
            end

            if os.clock() - promptAt < math.clamp(0.12 + getPing() * 0.6, 0.14, 0.28) then
                return
            end

            busy = true
            busySince = os.clock()
            local targetRotation = (goal.Rotation + 109) % 360
            activeLine = line
            activeRotation = targetRotation
            pcall(function() line.Rotation = targetRotation end)

            task.spawn(function()
                local lockRotation = true
                local renderConnection = RunService.RenderStepped:Connect(function()
                    if lockRotation and line and line.Parent then
                        pcall(function() line.Rotation = targetRotation end)
                    end
                end)

                pcall(function()
                    for _ = 1, 2 do
                        line.Rotation = targetRotation
                        RunService.Heartbeat:Wait()
                    end
                    press()
                end)

                pcall(function()
                    task.wait(0.1)
                    lockRotation = false
                    renderConnection:Disconnect()
                    task.wait(0.15)
                end)

                lockRotation = false
                pcall(function() renderConnection:Disconnect() end)
                if activeLine == line then
                    activeLine = nil
                    activeRotation = nil
                end
                promptAt = nil
                promptTarget = nil
                task.wait(0.12)
                busy = false
            end)
            return
        end

        local lineRotation = line.Rotation % 360
        local goalRotation = goal.Rotation % 360
        local minOffset, maxOffset = 102, 116
        if CFG.GeneratorMode == "Normal" then
            minOffset, maxOffset = 116, 140
        end
        if not inRange(lineRotation, goalRotation, minOffset, maxOffset) then return end

        busy = true
        busySince = os.clock()
        task.spawn(function()
            pcall(press)
            task.wait(0.05)
            busy = false
        end)
    end

    local function beartrapStep()
        if not running or not CFG.Beartrap or trapBusy then return end
        local check = activeCheck()
        if not check then
            trapCheck = nil
            trapLastRotation = nil
            trapLastTime = nil
            trapOmega = 0
            return
        end

        local goal
        for _, name in ipairs({"TrapPerfect", "TrapGoal"}) do
            local object = check:FindFirstChild(name)
            if object and object.Visible then
                goal = object
                break
            end
        end
        local line = check:FindFirstChild("Line")
        if not goal or not line then return end

        if CFG.BeartrapMode == "Instant" then
            pcall(function() line.Rotation = goal.Rotation + 109 end)
            trapBusy = true
            task.spawn(function()
                pcall(press)
                task.wait(0.4)
                trapBusy = false
            end)
            return
        end

        local now = os.clock()
        local lineRotation = line.Rotation % 360
        local goalRotation = goal.Rotation % 360
        local targetRotation = (goalRotation + 109) % 360

        if trapCheck ~= check then
            trapCheck = check
            trapLastRotation = nil
            trapLastTime = nil
            trapOmega = 0
        end

        local shouldPress = inRange(lineRotation, goalRotation, 102, 116)
        if trapLastRotation then
            local deltaTime = now - trapLastTime
            if deltaTime > 0.001 and deltaTime < 0.5 then
                local delta = ((lineRotation - trapLastRotation + 540) % 360) - 180
                local omega = delta / deltaTime
                trapDeltaTime = trapDeltaTime * 0.7 + deltaTime * 0.3
                trapOmega = trapOmega == 0 and omega or (trapOmega * 0.5 + omega * 0.5)

                local toTarget = ((targetRotation - trapLastRotation + 540) % 360) - 180
                if (delta > 0 and toTarget >= 0 and toTarget <= delta)
                    or (delta < 0 and toTarget <= 0 and toTarget >= delta) then
                    shouldPress = true
                end
            end
        end

        trapLastRotation = lineRotation
        trapLastTime = now
        if not shouldPress and math.abs(trapOmega) > 20 then
            local lead = math.clamp(trapDeltaTime, 0.008, 0.05)
            local toTarget = ((targetRotation - lineRotation + 540) % 360) - 180
            local ahead = trapOmega > 0 and toTarget or -toTarget
            if ahead > 0 and ahead <= math.abs(trapOmega) * lead then
                shouldPress = true
            end
        end

        if shouldPress then
            trapBusy = true
            trapCheck = nil
            trapLastRotation = nil
            task.spawn(function()
                pcall(press)
                task.wait(0.4)
                trapBusy = false
            end)
        end
    end

    local function start()
        if not running then return end

        if CFG.Generator and not genConnection then
            genConnection = RunService.Heartbeat:Connect(function()
                pcall(generatorStep)
            end)
        elseif not CFG.Generator and genConnection then
            genConnection:Disconnect()
            genConnection = nil
            busy = false
            activeLine = nil
            activeRotation = nil
            promptAt = nil
            promptTarget = nil
        end

        if CFG.Beartrap and not trapConnection then
            trapConnection = RunService.RenderStepped:Connect(function()
                pcall(beartrapStep)
            end)
        elseif not CFG.Beartrap and trapConnection then
            trapConnection:Disconnect()
            trapConnection = nil
            trapBusy = false
            trapCheck = nil
            trapLastRotation = nil
            trapLastTime = nil
            trapOmega = 0
        end
    end

    local function setGeneratorEnabled(value)
        CFG.Generator = value == true
        start()
    end

    local function setGeneratorMode(mode)
        assert(mode == "Legit" or mode == "Normal" or mode == "Instant",
            "GeneratorMode must be Legit, Normal, or Instant")
        CFG.GeneratorMode = mode
        if mode == "Instant" or CFG.BeartrapMode == "Instant" then
            installInstantRemoteHook()
        end
    end

    local function setBeartrapEnabled(value)
        CFG.Beartrap = value == true
        start()
    end

    local function setBeartrapMode(mode)
        assert(mode == "Legit" or mode == "Instant",
            "BeartrapMode must be Legit or Instant")
        CFG.BeartrapMode = mode
        if mode == "Instant" or CFG.GeneratorMode == "Instant" then
            installInstantRemoteHook()
        end
    end

    local function unload()
        if not running then return end
        running = false
        CFG.Generator = false
        CFG.Beartrap = false

        if genConnection then
            genConnection:Disconnect()
            genConnection = nil
        end
        if trapConnection then
            trapConnection:Disconnect()
            trapConnection = nil
        end

        activeLine = nil
        activeRotation = nil
        busy = false
        trapBusy = false
        promptAt = nil
        promptTarget = nil
        trapCheck = nil
        trapLastRotation = nil
        trapLastTime = nil

        if ENV.KinonAutoSkillCheckUnload == unload then
            ENV.KinonAutoSkillCheckUnload = nil
        end
        if ENV.__CYELL_SKILLCHECK == API then
            ENV.__CYELL_SKILLCHECK = nil
        end
    end

    API.Config = CFG
    API.Start = start
    API.SetGeneratorEnabled = setGeneratorEnabled
    API.SetGeneratorMode = setGeneratorMode
    API.SetBeartrapEnabled = setBeartrapEnabled
    API.SetBeartrapMode = setBeartrapMode
    API.Destroy = unload
    API.Unload = unload

    ENV.KinonAutoSkillCheckUnload = unload
    start()
    return API
end

local ENV_SC = (type(getgenv) == "function" and getgenv()) or _G
if type(ENV_SC.__CYELL_SKILLCHECK) == "table" then
    pcall(ENV_SC.__CYELL_SKILLCHECK.Destroy)
end
local SkillCheck = startSkillCheck()
ENV_SC.__CYELL_SKILLCHECK = SkillCheck
Library:OnUnload(function()
    SkillCheck.Destroy()
end)

local SkillPanel = SurvivorTab:AddGroupbox({ Name = "Auto Skill Check", Side = 1 })

SkillPanel:AddToggle("CY_SC_Generator", {
    Text = "Generator Skill Check",
    Default = SkillCheck.Config.Generator,
    Callback = function(value)
        SkillCheck.SetGeneratorEnabled(value)
    end,
})
addDropdown(SkillPanel, "CY_SC_GeneratorMode", {
    Text = "Generator Mode",
    Values = {"Legit", "Normal", "Instant"},
    Default = SkillCheck.Config.GeneratorMode,
    Callback = function(value)
        SkillCheck.SetGeneratorMode(value)
    end,
})
SkillPanel:AddToggle("CY_SC_Beartrap", {
    Text = "Beartrap Skill Check",
    Default = SkillCheck.Config.Beartrap,
    Callback = function(value)
        SkillCheck.SetBeartrapEnabled(value)
    end,
})
addDropdown(SkillPanel, "CY_SC_BeartrapMode", {
    Text = "Beartrap Mode",
    Values = {"Legit", "Instant"},
    Default = SkillCheck.Config.BeartrapMode,
    Callback = function(value)
        SkillCheck.SetBeartrapMode(value)
    end,
})

local function startAutoDropPallet()
    local ENV = (type(getgenv) == "function" and getgenv()) or _G
    if type(ENV.StandaloneAutoDropPallet) == "table"
        and type(ENV.StandaloneAutoDropPallet.Destroy) == "function" then
        pcall(function()
            ENV.StandaloneAutoDropPallet:Destroy()
        end)
    end

    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local CollectionService = game:GetService("CollectionService")
    local LP = Players.LocalPlayer

    local CFG = {
        Distance = 6,
        Method = "Remote",
        Reach = 12,
        Cooldown = 0,
        PerPallet = 1.4,
        MaxTries = 4,
        Lead = 0.12,
        Margin = 2,
        BaitWindow = 0.3,
        Retreat = 0.6,
    }

    local pallets, used, tries, prompts = {}, {}, {}, {}
    local lastFire = 0
    local active = false
    local destroyed = false
    local conns = {}
    local killerCache, killerCacheAt = {}, 0
    local hist = setmetatable({}, { __mode = "k" })

    local HINTS = {
        "zombie", "slasher", "monster", "killer", "veil", "stalker",
        "masked", "abysswalker", "hunter", "butcher", "nina",
    }

    local function findPalletRoot(point)
        local ancestor = point.Parent
        while ancestor and ancestor ~= workspace do
            if ancestor:IsA("Model") or ancestor:IsA("Folder") then
                return ancestor
            end
            ancestor = ancestor.Parent
        end
        return point.Parent
    end

    local function addPallet(object)
        if not active or not object then return end
        if object.Name == "PalletPoint" or object.Name == "PalletPointSlide" then
            local root = findPalletRoot(object)
            if root and not pallets[root] then
                pallets[root] = true
            end
        elseif (object.Name == "Pallet" or object.Name == "Palletwrong")
            and (object:IsA("Model") or object:IsA("Folder")) then
            if not pallets[object] then
                pallets[object] = true
            end
        end
    end

    local function scan()
        local map = workspace:FindFirstChild("Map") or workspace
        task.spawn(function()
            for index, object in ipairs(map:GetDescendants()) do
                if not active then break end
                addPallet(object)
                if index % 400 == 0 then task.wait() end
            end
        end)
    end

    local pointCache = setmetatable({}, { __mode = "k" })
    local function getPoint(pallet)
        local point = pointCache[pallet]
        if point and point.Parent then return point end
        point = pallet:FindFirstChild("PalletPoint", true)
            or pallet:FindFirstChild("PalletPointSlide", true)
            or pallet:FindFirstChildWhichIsA("BasePart", true)
        pointCache[pallet] = point
        return point
    end

    local function getSlidePoint(pallet)
        return pallet:FindFirstChild("PalletPointSlide", true)
            or pallet:FindFirstChild("PalletPoint", true)
    end

    local function getPrompt(pallet)
        if prompts[pallet] and prompts[pallet].Parent then
            return prompts[pallet]
        end
        for _, object in ipairs(pallet:GetDescendants()) do
            if object:IsA("ProximityPrompt") then
                prompts[pallet] = object
                return object
            end
        end
        return nil
    end

    local function isKillerChar(character)
        if not character or not character:FindFirstChildOfClass("Humanoid") then
            return false
        end

        local roleOK, role = pcall(function()
            return character:GetAttribute("Role")
        end)
        local isKillerOK, isKiller = pcall(function()
            return character:GetAttribute("IsKiller")
        end)
        if (roleOK and role == "Killer") or (isKillerOK and isKiller == true) then
            return true
        end

        local tagOK, tagged = pcall(
            CollectionService.HasTag, CollectionService, character, "Killer"
        )
        if tagOK and tagged then return true end

        local player = Players:GetPlayerFromCharacter(character)
        if player and player.Team
            and string.lower(player.Team.Name):find("killer", 1, true) then
            return true
        end

        local name = string.lower(character.Name)
        for _, hint in ipairs(HINTS) do
            if name:find(hint, 1, true) then return true end
        end
        return false
    end

    local function getKillers()
        local now = os.clock()
        if now - killerCacheAt < 0.5 then
            return killerCache
        end
        killerCacheAt = now

        local list = {}
        local function push(model, rootPart)
            if not rootPart then return end
            for _, entry in ipairs(list) do
                if entry.hrp == rootPart then return end
            end
            list[#list + 1] = { hrp = rootPart, name = model.Name }
        end

        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LP and player.Character and isKillerChar(player.Character) then
                push(player.Character, player.Character:FindFirstChild("HumanoidRootPart"))
            end
        end

        local killerFolder = workspace:FindFirstChild("Killers")
        if killerFolder then
            for _, descendant in ipairs(killerFolder:GetDescendants()) do
                if descendant:IsA("Model") and isKillerChar(descendant) then
                    push(descendant, descendant:FindFirstChild("HumanoidRootPart"))
                end
            end
        end

        for _, child in ipairs(workspace:GetChildren()) do
            if child:IsA("Model")
                and not Players:GetPlayerFromCharacter(child)
                and isKillerChar(child) then
                push(child, child:FindFirstChild("HumanoidRootPart"))
            end
        end

        killerCache = list
        return list
    end

    local function recordKillers()
        local now = os.clock()
        for _, entry in ipairs(getKillers()) do
            local rootPart = entry.hrp
            if rootPart and rootPart.Parent then
                local history = hist[rootPart]
                if not history then
                    history = {}
                    hist[rootPart] = history
                end
                history[#history + 1] = { t = now, pos = rootPart.Position }
                while #history > 1 and now - history[1].t > 0.6 do
                    table.remove(history, 1)
                end
            end
        end
    end

    local function flatDist(a, b)
        local dx, dz = a.X - b.X, a.Z - b.Z
        return math.sqrt(dx * dx + dz * dz)
    end

    local function canStun(rootPart, point)
        local history = hist[rootPart]
        if not history or #history < 3 then return false end

        local pointPosition = point.Position
        local newest = history[#history]
        if math.abs(newest.pos.Y - pointPosition.Y) > 8 then
            return false
        end

        local past
        for index = #history - 1, 1, -1 do
            if newest.t - history[index].t >= 0.06 then
                past = history[index]
                break
            end
        end
        if not past then return false end

        local velocity = (newest.pos - past.pos) / (newest.t - past.t)
        velocity = Vector3.new(velocity.X, 0, velocity.Z)

        local distanceNow = flatDist(newest.pos, pointPosition)
        local distanceNext = flatDist(newest.pos + velocity * CFG.Lead, pointPosition)
        if distanceNow > CFG.Distance + CFG.Margin or distanceNext > CFG.Distance then
            return false
        end

        if velocity.Magnitude > 2 then
            local look = rootPart.CFrame.LookVector
            local flatLook = Vector3.new(look.X, 0, look.Z)
            if flatLook.Magnitude > 0.1
                and velocity.Unit:Dot(flatLook.Unit) < -0.5 then
                return false
            end
        end

        local closest = math.huge
        for index = 1, #history do
            if newest.t - history[index].t <= CFG.BaitWindow then
                local distance = flatDist(history[index].pos, pointPosition)
                if distance - closest > CFG.Retreat then
                    return false
                end
                closest = math.min(closest, distance)
            end
        end
        return true
    end

    local function killerEntering(point)
        for _, entry in ipairs(getKillers()) do
            local rootPart = entry.hrp
            if rootPart and rootPart.Parent and canStun(rootPart, point) then
                return true
            end
        end
        return false
    end

    local function dropPallet(pallet)
        local fired = false
        if CFG.Method ~= "Prompt" then
            local remotes = ReplicatedStorage:FindFirstChild("Remotes")
            local folder = remotes and remotes:FindFirstChild("Pallet")
            local event = folder and folder:FindFirstChild("PalletDropEvent")
            local target = getSlidePoint(pallet)
            if event and target then
                fired = pcall(function()
                    event:FireServer(target)
                end)
            end
        end

        if CFG.Method ~= "Remote" then
            local prompt = getPrompt(pallet)
            if prompt and typeof(fireproximityprompt) == "function" then
                local ok = pcall(fireproximityprompt, prompt)
                fired = fired or ok
            end
        end
        return fired
    end

    local function step()
        if not active or os.clock() - lastFire < CFG.Cooldown then
            return
        end

        local team = LP.Team
        if team and string.lower(team.Name):find("killer", 1, true) then
            return
        end

        local character = LP.Character
        local rootPart = character and character:FindFirstChild("HumanoidRootPart")
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        if not rootPart or not humanoid or humanoid.Health <= 0 then
            return
        end
        if #getKillers() == 0 then return end
        recordKillers()

        local best, bestDistance = nil, CFG.Reach
        for pallet in pairs(pallets) do
            if not pallet.Parent then
                pallets[pallet] = nil
            elseif not used[pallet] or os.clock() - used[pallet] >= CFG.PerPallet then
                local point = getPoint(pallet)
                local destroyedPallet =
                    pallet:GetAttribute("Destroyed") or pallet:GetAttribute("Broken")
                if point and not destroyedPallet
                    and (tries[pallet] or 0) < CFG.MaxTries then
                    local playerDistance = (rootPart.Position - point.Position).Magnitude
                    if playerDistance < bestDistance and killerEntering(point) then
                        best, bestDistance = pallet, playerDistance
                    end
                end
            end
        end

        if best then
            lastFire = os.clock()
            used[best] = lastFire
            tries[best] = (tries[best] or 0) + 1
            dropPallet(best)
        end
    end

    local function stop()
        active = false
        for _, connection in ipairs(conns) do
            pcall(function() connection:Disconnect() end)
        end
        table.clear(conns)
        table.clear(pallets)
        table.clear(used)
        table.clear(tries)
        table.clear(prompts)
        table.clear(killerCache)
        killerCacheAt = 0
        hist = setmetatable({}, { __mode = "k" })
    end

    local function start()
        if active or destroyed then return end
        active = true
        lastFire = 0
        killerCacheAt = 0
        scan()
        conns[#conns + 1] = workspace.DescendantAdded:Connect(addPallet)
        local nextStep = 0
        conns[#conns + 1] = RunService.Heartbeat:Connect(function()
            if os.clock() < nextStep then return end
            nextStep = os.clock() + 1 / 30
            pcall(step)
        end)
        conns[#conns + 1] = LP.CharacterAdded:Connect(function()
            table.clear(used)
            table.clear(tries)
        end)
    end

    local API = {}

    function API:SetRange(value)
        CFG.Distance = math.clamp(tonumber(value) or 6, 3, 40)
    end

    function API:SetReach(value)
        CFG.Reach = math.clamp(tonumber(value) or 12, 3, 40)
    end

    function API:SetMethod(value)
        assert(value == "Remote" or value == "Prompt" or value == "Both",
            "Method must be Remote, Prompt, or Both")
        CFG.Method = value
    end

    function API:SetEnabled(on)
        if destroyed then return end
        on = on == true
        if active == on then return end
        if on then
            start()
        else
            stop()
        end
    end

    function API:Destroy()
        if destroyed then return end
        stop()
        destroyed = true
        if ENV.StandaloneAutoDropPallet == API then
            ENV.StandaloneAutoDropPallet = nil
        end
    end

    function API:GetConfig()
        return CFG
    end

    ENV.StandaloneAutoDropPallet = API
    return API
end

local DropPallet = startAutoDropPallet()
Library:OnUnload(function()
    DropPallet:Destroy()
end)

local GameplayPanel = SurvivorTab:AddGroupbox({ Name = "Survivor Gameplay", Side = 2 })
local dropConfig = DropPallet:GetConfig()

GameplayPanel:AddToggle("CY_DP_Enabled", {
    Text = "Auto Drop Pallet",
    Default = false,
    Callback = function(value)
        DropPallet:SetEnabled(value)
    end,
})
addSlider(GameplayPanel, "CY_DP_Range", {
    Text = "Killer Distance",
    Default = dropConfig.Distance,
    Min = 3,
    Max = 40,
    Rounding = 0,
    Suffix = " studs",
    Callback = function(value)
        DropPallet:SetRange(value)
    end,
})
addSlider(GameplayPanel, "CY_DP_Reach", {
    Text = "Pallet Reach",
    Default = dropConfig.Reach,
    Min = 3,
    Max = 40,
    Rounding = 0,
    Suffix = " studs",
    Callback = function(value)
        DropPallet:SetReach(value)
    end,
})

local TapShoot = (function()
    local ENV_TAP = (type(getgenv) == "function" and getgenv()) or _G
    local KEY = "__CYELL_TOF_TAP_SHOOT"
    local state = { Enabled = false, Tuning = nil, OriginalAt = {}, MaxStep = 0 }
    local oldStepFor
    local patchedTuning
    local destroyed = false

    local function getLiveModule(copy, key)
        if type(copy) ~= "table" then return copy end
        if type(getgc) == "function" then
            local ok, objects = pcall(getgc, true)
            if ok and type(objects) == "table" then
                for _, obj in objects do
                    if type(obj) == "table" and obj ~= copy and type(rawget(obj, key)) == "function" then
                        local same = true
                        for k in copy do
                            if type(k) == "string" and string.sub(k, 1, 8) ~= "_sukihub" and rawget(obj, k) == nil then
                                same = false
                                break
                            end
                        end
                        if same then return obj end
                    end
                end
            end
        end
        return copy
    end

    local function requireChild(parent, name)
        if not parent then return nil end
        local child = parent:WaitForChild(name, 10)
        if not child or not child:IsA("ModuleScript") then return nil end
        local ok, result = pcall(require, child)
        if ok and type(result) == "table" then return result end
        return nil
    end

    local function initialize()
        if state.Tuning and type(state.Tuning.STEPS) == "table" then return true end
        local replicated = game:GetService("ReplicatedStorage")
        local modules = replicated:WaitForChild("Modules", 15)
        local items = modules and modules:WaitForChild("Items", 10)
        local folder = items and items:WaitForChild("TwistOfFate", 10)
        if not folder then warn("[Tap Shoot] TwistOfFate folder tidak ditemukan") return false end
        local copy = requireChild(folder, "TwistoffateTuning")
        local tuning = getLiveModule(copy, "stepFor")
        if type(tuning) ~= "table" or type(tuning.STEPS) ~= "table" then
            warn("[Tap Shoot] TwistoffateTuning belum tersedia")
            return false
        end
        local originalAt = {}
        for i, step in tuning.STEPS do
            if type(step) == "table" and type(step.at) == "number" then
                local saved = rawget(step, "_cyellTapShootOrigAt")
                originalAt[i] = if type(saved) == "number" then saved else step.at
                if type(saved) ~= "number" then rawset(step, "_cyellTapShootOrigAt", step.at) end
            end
        end
        state.Tuning = tuning
        state.OriginalAt = originalAt
        state.MaxStep = #tuning.STEPS
        if type(tuning.stepFor) == "function" and not rawget(tuning, "_cyellTapShootPatched") then
            rawset(tuning, "_cyellTapShootPatched", true)
            oldStepFor = tuning.stepFor
            patchedTuning = tuning
            tuning.stepFor = function(...)
                local active = ENV_TAP[KEY]
                if active and active.Enabled then return active.MaxStep end
                return oldStepFor(...)
            end
        end
        return state.MaxStep > 0
    end

    function state:SetEnabled(enabled)
        if destroyed then return end
        if enabled and not initialize() then
            self.Enabled = false
            return
        end
        self.Enabled = enabled == true
        if self.Tuning and type(self.Tuning.STEPS) == "table" then
            for i, step in self.Tuning.STEPS do
                if type(step) == "table" and type(self.OriginalAt[i]) == "number" then
                    step.at = self.Enabled and 0 or self.OriginalAt[i]
                end
            end
        end
    end

    function state:Destroy()
        if destroyed then return end
        self:SetEnabled(false)
        destroyed = true
        if patchedTuning and oldStepFor and rawget(patchedTuning, "stepFor") then
            patchedTuning.stepFor = oldStepFor
        end
        if ENV_TAP[KEY] == self then ENV_TAP[KEY] = nil end
    end

    ENV_TAP[KEY] = state
    return state
end)()
Library:OnUnload(function()
    TapShoot:Destroy()
end)

local SilentAimVeil = (function()
    local ENV = (type(getgenv) == "function" and getgenv()) or _G
    local KEY = "__CYELL_SILENT_AIM_VEIL"
    if type(ENV[KEY]) == "table" and type(ENV[KEY].Destroy) == "function" then
        pcall(function() ENV[KEY]:Destroy() end)
    end

    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local CollectionService = game:GetService("CollectionService")
    local LP = LocalPlayer
    local Cfg = {
        Enabled = false,
        Predict = true,
        ShowLine = false,
        ShowHighlight = false,
        ShowTrajectory = false,
        MaxRange = 500,
        SpearSpeed = 180,
        Drop = 0.5,
        Lead = 1,
    }

    local alive, hooked, destroyed = true, false, false
    local oldNamecall
    local target, targetInfo
    local botCache, botCacheAt = {}, 0
    local tracker = { Character = nil, Samples = {}, LastSampleAt = 0, LastSpeed = 0 }
    local viewDelayFn
    local renderConnection
    local targetHighlight
    local screenGui, targetLine, targetDot
    local previewFolder
    local previewParts = {}
    local function hidePreview()
        for _, part in previewParts do
            part.Transparency = 1
        end
    end

    local amKiller = false
    local function refreshRole()
        local character = LP.Character
        amKiller = isKiller(LP) == true
            or LP:GetAttribute("IsKiller") == true
            or (character ~= nil and (character:GetAttribute("IsKiller") == true
                or character:FindFirstChild("IsKiller") ~= nil))
    end

    local function wrap(fn)
        return (type(newcclosure) == "function" and newcclosure(fn)) or fn
    end

    local function getGravity()
        return Vector3.new(0, -math.max(0, tonumber(workspace.Gravity) or 196.2) * math.clamp(Cfg.Drop, 0, 1), 0)
    end

    local function getPingHalf()
        local ok, ping = pcall(function() return LP:GetNetworkPing() end)
        if ok and type(ping) == "number" and ping > 0 then
            return math.clamp(ping * 0.5, 0, 0.2)
        end
        return 0.04
    end

    local function isKillerCharacter(character, player)
        if not character then return false end
        if player and isKiller(player) then return true end
        local role = character:GetAttribute("Role") or character:GetAttribute("TeamRole")
        if type(role) == "string" and string.lower(role):find("killer", 1, true) then return true end
        if character:GetAttribute("IsKiller") == true or character:GetAttribute("IsMonster") == true then return true end
        local okTag, tagged = pcall(function()
            return CollectionService:HasTag(character, "Killer")
                or CollectionService:HasTag(character, "KillerBot")
                or CollectionService:HasTag(character, "Monster")
        end)
        if okTag and tagged then return true end
        local folder = workspace:FindFirstChild("Killers")
        if folder and character:IsDescendantOf(folder) then return true end
        local name = string.lower(tostring(character.Name))
        for _, word in ipairs({ "killer", "slasher", "stalker", "monster", "hunter", "veil", "butcher", "abysswalker", "masked" }) do
            if name:find(word, 1, true) then return true end
        end
        return false
    end

    local function isSurvivorBot(character)
        if not character or not character:IsA("Model") or character == LP.Character
            or Players:GetPlayerFromCharacter(character) or isKillerCharacter(character) then
            return false
        end

        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid or humanoid.Health <= 0 then return false end

        if character:GetAttribute("IsSurvivor") == true or character:GetAttribute("IsSurvivorBot") == true then
            return true
        end
        local role = character:GetAttribute("Role") or character:GetAttribute("TeamRole")
            or character:GetAttribute("Team")
        if type(role) == "string" and role:lower():find("survivor", 1, true) then
            return true
        end

        local okTag, tagged = pcall(function()
            return CollectionService:HasTag(character, "SurvivorBot")
                or CollectionService:HasTag(character, "Survivor")
                or CollectionService:HasTag(character, "SurvivorNPC")
        end)
        if okTag and tagged then return true end

        local ancestor = character.Parent
        while ancestor and ancestor ~= workspace do
            if ancestor.Name == "Survivors" or ancestor.Name == "SurvivorBots"
                or ancestor.Name == "Bots" or ancestor.Name == "NPCs"
                or ancestor.Name == "Characters" or ancestor.Name == "Entities" then
                return true
            end
            ancestor = ancestor.Parent
        end
        return false
    end

    local function refreshBots()
        local now = os.clock()
        if now - botCacheAt < 0.7 then return botCache end
        botCacheAt = now
        local list, seen = {}, {}
        local function add(model)
            if model and not seen[model] and isSurvivorBot(model) then
                seen[model] = true
                list[#list + 1] = model
            end
        end

        for _, tag in ipairs({ "SurvivorBot", "Survivor", "SurvivorNPC" }) do
            pcall(function()
                for _, model in ipairs(CollectionService:GetTagged(tag)) do add(model) end
            end)
        end
        for _, folderName in ipairs({ "Survivors", "SurvivorBots", "Bots", "NPCs", "Characters", "Entities" }) do
            local folder = workspace:FindFirstChild(folderName)
            if folder then
                for _, descendant in ipairs(folder:GetDescendants()) do
                    if descendant:IsA("Model") then add(descendant) end
                end
            end
        end
        botCache = list
        return list
    end

    local function collectCandidates()
        local list, seen = {}, {}
        local camera = workspace.CurrentCamera
        local myChar = LP.Character
        local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not camera or not myRoot then return list end
        local center = camera.ViewportSize / 2
        local function add(character, player)
            if not character or character == myChar or seen[character] then return end
            if isKillerCharacter(character, player) then return end
            local hum = character:FindFirstChildOfClass("Humanoid")
            local root = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
            if not hum or hum.Health <= 0 or not root or not root:IsA("BasePart") then return end
            if character:GetAttribute("Immobile") == true or character:GetAttribute("IsHooked") == true
                or character:GetAttribute("Knocked") == true then return end
            local distance = (root.Position - myRoot.Position).Magnitude
            if distance > Cfg.MaxRange then return end
            local projected, visible = camera:WorldToViewportPoint(root.Position)
            local screenDistance = 1e9
            if visible and projected.Z > 0 then
                screenDistance = (Vector2.new(projected.X, projected.Y) - center).Magnitude
            end
            seen[character] = true
            list[#list + 1] = {
                Character = character,
                Player = player,
                Humanoid = hum,
                Root = root,
                Distance = distance,
                ScreenDistance = screenDistance,
                OnScreen = visible and projected.Z > 0,
            }
        end
        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LP and not isKiller(player) then add(player.Character, player) end
        end
        for _, bot in ipairs(refreshBots()) do add(bot, Players:GetPlayerFromCharacter(bot)) end
        return list
    end

    local function chooseTarget(list)
        if #list == 0 then return nil end
        local best, bestScore
        for _, item in ipairs(list) do
            local score = item.OnScreen and item.ScreenDistance or (100000 + item.Distance)
            if score < (bestScore or math.huge) then best, bestScore = item, score end
        end
        if target and target.Parent then
            for _, item in ipairs(list) do
                if item.Character == target then
                    local score = item.OnScreen and item.ScreenDistance or (100000 + item.Distance)
                    if score <= (bestScore or math.huge) + 22 then return item end
                    break
                end
            end
        end
        return best
    end

local Motion = {}
do
    local M = Motion
    local exp = math.exp
    function M.Regress(list, tn, window, tau)
        if not list then return nil end
        local sw, sdt, sdt2, n = 0, 0, 0, 0
        local sp, sdtp = Vector3.zero, Vector3.zero
        for i = #list, 1, -1 do
            local e = list[i]
            local dt = e.t - tn
            if dt < -window then break end
            local w = exp(dt / tau)
            sw = sw + w
            sdt = sdt + w * dt
            sdt2 = sdt2 + w * dt * dt
            sp = sp + e.p * w
            sdtp = sdtp + e.p * (w * dt)
            n = n + 1
        end
        if n < 3 then return nil end
        local denom = sw * sdt2 - sdt * sdt
        if denom < 1e-9 then return nil end
        local slope = (sdtp * sw - sp * sdt) / denom
        local c = (sp - slope * sdt) / sw
        return slope, c, n
    end
    function M.Estimate(list)
        if not list or #list < 4 then return nil end
        local tn = list[#list].t
        local vS = M.Regress(list, tn, 0.14, 0.07)
        local vL = M.Regress(list, tn, 0.40, 0.2)
        if not vS and not vL then return nil end
        if not vS then return vL, Vector3.zero, false end
        if not vL then return vS, Vector3.zero, false end
        local fs, fl = Vector3.new(vS.X, 0, vS.Z), Vector3.new(vL.X, 0, vL.Z)
        local reversal = fl.Magnitude > 2 and fs.Magnitude > 2 and fs:Dot(fl) < 0
        local vel = reversal and vS or (vS * 0.7 + vL * 0.3)
        local acc = (vS - vL) / 0.12
        if acc.Magnitude > 50 then acc = acc.Unit * 50 end
        return vel, acc, reversal
    end
end

    local velCache = setmetatable({}, { __mode = "k" })
    local pingSmooth, pingStamp = nil, 0

    local function readPing()
        local now = os.clock()
        if pingSmooth and now - pingStamp < 0.08 then return pingSmooth end
        local ok, ping = pcall(function() return LP:GetNetworkPing() end)
        if ok and type(ping) == "number" and ping > 0 then
            ping = math.clamp(ping, 0.005, 0.35)
            if pingSmooth then
                local rate = ping > pingSmooth and 0.5 or 0.25
                pingSmooth = pingSmooth + (ping - pingSmooth) * rate
            else
                pingSmooth = ping
            end
        else
            pingSmooth = pingSmooth or 0.05
        end
        pingStamp = now
        return pingSmooth
    end

    local function getLatencyLead(farLead)
        local ping = readPing()
        local comp = ping * 1.3 + 0.03 + 0.025 * (farLead or 0)
        return math.clamp(comp, 0.05, 0.34)
    end

    local INTERACT_ATTR = { "repair", "generator", "heal", "unhook", "rescu", "gate", "interact", "opening", "working", "search", "chest", "sabotage", "cleanse", "totem", "pickup" }
    local INTERACT_ANIM = { "repair", "generator", "heal", "unhook", "rescue", "gate", "search", "chest", "sabotage", "cleanse", "totem", "pickup" }

    local function isInteracting(char)
        local okA, attrs = pcall(function() return char:GetAttributes() end)
        if okA and type(attrs) == "table" then
            for name, value in pairs(attrs) do
                if value == true then
                    local n = string.lower(tostring(name))
                    if not (n:find("^can") or n:find("^has") or n:find("^allow")) then
                        for _, key in ipairs(INTERACT_ATTR) do
                            if n:find(key, 1, true) then return true end
                        end
                    end
                end
            end
        end
        local hum = char:FindFirstChildOfClass("Humanoid")
        local animator = hum and hum:FindFirstChildOfClass("Animator")
        if animator then
            local okT, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
            if okT and tracks then
                for _, tr in ipairs(tracks) do
                    local label = ""
                    pcall(function()
                        label = string.lower(tostring(tr.Name) .. " " .. tostring(tr.Animation and tr.Animation.Name or ""))
                    end)
                    if label ~= "" then
                        for _, key in ipairs(INTERACT_ANIM) do
                            if label:find(key, 1, true) then return true end
                        end
                    end
                end
            end
        end
        return false
    end

    local function trackTarget(character, root)
        local now = os.clock()
        if tracker.Character ~= character then
            tracker.Character = character
            tracker.Samples = {}
        end
        local samples = tracker.Samples
        samples[#samples + 1] = { t = now, p = root.Position }
        while #samples > 2 and now - samples[1].t > 0.9 do
            table.remove(samples, 1)
        end
    end

    local function stationaryByHistory(char)
        local smp = tracker.Samples
        if tracker.Character ~= char or #smp < 6 then return false end
        local last = smp[#smp]
        local first
        for i = #smp, 1, -1 do
            if last.t - smp[i].t >= 0.5 then first = smp[i]; break end
        end
        if not first then return false end
        local d = last.p - first.p
        return Vector3.new(d.X, 0, d.Z).Magnitude < 0.9
    end

    local function estimateVelocity(char, hrp)
        local hum = char:FindFirstChildOfClass("Humanoid")
        local live = hrp.AssemblyLinearVelocity or Vector3.zero
        local liveY = math.clamp(live.Y, -14, 14)
        local liveFlat = Vector3.new(live.X, 0, live.Z)
        local samples = tracker.Character == char and tracker.Samples or {}
        local historyVelocity, historyAcceleration

        if #samples >= 4 and Motion and Motion.Estimate then
            local ok, velocity, acceleration = pcall(Motion.Estimate, samples)
            if ok then
                historyVelocity = velocity
                historyAcceleration = acceleration
            end
        end
        if not historyVelocity and #samples >= 3 and Motion and Motion.Regress then
            local ok, velocity = pcall(Motion.Regress, samples, samples[#samples].t, 0.24, 0.09)
            if ok then historyVelocity = velocity end
        end

        local historyFlat = historyVelocity and Vector3.new(historyVelocity.X, 0, historyVelocity.Z) or Vector3.zero
        local moveFlat = Vector3.zero
        local moveVelocity = Vector3.zero
        if hum then
            local move = hum.MoveDirection
            moveFlat = Vector3.new(move.X, 0, move.Z)
            if moveFlat.Magnitude >= 0.08 then
                local walkSpeed = math.clamp(tonumber(hum.WalkSpeed) or 16, 5, 28)
                moveVelocity = moveFlat.Unit * walkSpeed
            end
        end

        local desired
        if historyFlat.Magnitude >= 1.25 then
            if liveFlat.Magnitude >= 1.5 then
                if historyFlat.Unit:Dot(liveFlat.Unit) < -0.2 then
                    desired = liveFlat
                else
                    desired = historyFlat * 0.65 + liveFlat * 0.35
                end
            else
                desired = historyFlat
            end
        elseif liveFlat.Magnitude >= 2 then
            desired = liveFlat
        elseif moveVelocity.Magnitude > 0 then
            desired = moveVelocity
        else
            desired = Vector3.zero
        end

        if desired.Magnitude < 1.25 then
            local old = velCache[char]
            if old and old.time and tick() - old.time <= 0.2
                and old.velocity and old.velocity.Magnitude >= 2 then
                desired = Vector3.new(old.velocity.X, 0, old.velocity.Z) * 0.35
            end
        end
        if desired.Magnitude > 32 then
            desired = desired.Unit * 32
        end

        local walkSpeed = hum and math.clamp(tonumber(hum.WalkSpeed) or 16, 0, 40) or 16
        local flatSpeed = desired.Magnitude
        local idle = false
        if flatSpeed < 3.5 and isInteracting(char) then idle = true end
        if not idle and stationaryByHistory(char) then idle = true end

        if idle then
            desired = Vector3.zero
        elseif flatSpeed >= 1.25 then
            local dir = desired.Unit
            if moveFlat.Magnitude >= 0.08 and dir:Dot(moveFlat.Unit) > 0.35 then
                local mixed = dir * 0.65 + moveFlat.Unit * 0.35
                if mixed.Magnitude > 0.01 then dir = mixed.Unit end
            end
            local spd = flatSpeed
            if walkSpeed > 1 and spd >= walkSpeed * 0.8 and spd < walkSpeed then
                spd = spd + (walkSpeed - spd) * 0.5
            end
            desired = dir * spd
        end

        local acceleration = historyAcceleration and Vector3.new(historyAcceleration.X, 0, historyAcceleration.Z) or Vector3.zero
        if idle then acceleration = Vector3.zero end
        if acceleration.Magnitude > 20 then acceleration = acceleration.Unit * 20 end
        velCache[char] = { velocity = desired, time = tick(), lastPos = hrp.Position }
        return Vector3.new(desired.X, liveY * 0.5, desired.Z), acceleration
    end
    local function solveThrow(character, origin, chargeTime)
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if not root then return nil end
        local dist = (root.Position - origin).Magnitude
        local farFactor = math.clamp((dist - 45) / 35, 0, 1)
        local baseSpeed = math.clamp(tonumber(Cfg.SpearSpeed) or 180, 60, 350)
        local speed = baseSpeed + (math.min(150, baseSpeed) - baseSpeed) * farFactor
        local launchSpeed = math.clamp((chargeTime or 1) * speed, 1, speed)
        local gravity = getGravity()
        local gMag = math.abs(gravity.Y)
        local farLead = math.clamp((dist - 30) / 170, 0, 1)
        local latency = getLatencyLead(farLead)
        local leadMul = (0.9 + 0.3 * farLead) * math.clamp(tonumber(Cfg.Lead) or 1, 0.5, 2.5)
        local aimPoint = root.Position + Vector3.new(0, 0.2, 0)

        local velocity, accel = Vector3.zero, Vector3.zero
        if Cfg.Predict then
            velocity, accel = estimateVelocity(character, root)
            velocity = Vector3.new(velocity.X, math.clamp(velocity.Y, -14, 14), velocity.Z)
            accel = accel or Vector3.zero
        end
        local maxLead = math.clamp(dist * (0.5 - 0.1 * farLead), 3, 60) * math.max(1, leadMul)
        local function leadOffset(t)
            local horizon = math.clamp((t + latency) * leadMul, 0.05, 2.4)
            local extra = accel * (0.3 * horizon * horizon)
            local limit = math.min(4, maxLead * 0.15)
            if extra.Magnitude > limit then extra = extra.Unit * limit end
            local offset = velocity * horizon + extra
            if offset.Magnitude > maxLead then offset = offset.Unit * maxLead end
            return offset
        end

        local t = math.max(0.04, (aimPoint + leadOffset(0.3) - origin).Magnitude / launchSpeed)
        local reachable = true
        for _ = 1, 5 do
            local toTarget = aimPoint + leadOffset(t) - origin
            local flat = Vector3.new(toTarget.X, 0, toTarget.Z).Magnitude
            local a = 0.25 * gMag * gMag
            local b = toTarget.Y * gMag - launchSpeed * launchSpeed
            local c = flat * flat + toTarget.Y * toTarget.Y
            local disc = b * b - 4 * a * c
            if gMag < 0.001 then
                t = math.max(0.04, toTarget.Magnitude / launchSpeed)
            elseif disc >= 0 then
                local r = (-b - math.sqrt(disc)) / (2 * a)
                t = r > 0 and math.sqrt(r) or math.max(0.04, toTarget.Magnitude / launchSpeed)
            else
                reachable = false
                t = math.max(0.04, toTarget.Magnitude / launchSpeed)
                break
            end
        end

        local rel = aimPoint + leadOffset(t) - origin
        if not reachable and gMag > 0.001 then
            local flat = Vector3.new(rel.X, 0, rel.Z)
            local flatDir = flat.Magnitude > 0.001 and flat.Unit or Vector3.new(0, 0, -1)
            local num = launchSpeed * launchSpeed - 2 * gMag * rel.Y
            local angle = num > 0 and math.atan(launchSpeed / math.sqrt(num)) or math.rad(45)
            return (flatDir * math.cos(angle) + Vector3.new(0, math.sin(angle), 0)).Unit, launchSpeed
        end
        local dir = (rel - 0.5 * gravity * t * t) / t
        if dir.Magnitude < 0.001 then return nil end
        return dir.Unit, launchSpeed
    end

    local function isSpearActive(character)
        if not character then return false end
        if character:GetAttribute("MorphedKiller") == "Veil"
            or character:GetAttribute("Veil") == true
            or character:GetAttribute("spearmode") == true
            or character:GetAttribute("VeilSpearEquipped") == true then return true end
        local spear = character:FindFirstChild("Spear")
        if spear then
            local inner = spear:FindFirstChild("Spear")
            if inner and inner:IsA("BasePart") then return inner.Transparency < 0.5 end
            return true
        end
        return false
    end

    local endAttackCache, endAttackAnimations, endAttackSearched
    local function ensureChargeFunction()
        local character = LP.Character
        local animations = character and character:FindFirstChild("Animations")
        if not animations or type(getgc) ~= "function" or type(getupvalues) ~= "function" then return end
        if endAttackAnimations ~= animations then
            endAttackAnimations, endAttackCache, endAttackSearched = animations, nil, false
        end
        if endAttackCache or endAttackSearched then return end
        endAttackSearched = true
        pcall(function()
            for _, fn in ipairs(getgc()) do
                if type(fn) == "function" and (not islclosure or islclosure(fn)) then
                    if debug.info(fn, "n") == "endAttack" and getfenv(fn).script == animations then
                        endAttackCache = fn
                        break
                    end
                end
            end
        end)
    end

    local function getChargeTime()
        if not endAttackCache then return 1 end
        local ok, values = pcall(getupvalues, endAttackCache)
        if ok and values then
            local thrown = values[2] == true
            local startedAt = tonumber(values[9]) or 0
            if thrown and startedAt > 0 then
                return math.clamp(workspace:GetServerTimeNow() - startedAt, 0.3, 1)
            end
        end
        return 1
    end

    task.spawn(function()
        for _ = 1, 16 do
            if not alive or destroyed or viewDelayFn then return end
            pcall(function()
                local modules = ReplicatedStorage:FindFirstChild("Modules")
                local world = modules and modules:FindFirstChild("World")
                local visuals = world and world:FindFirstChild("ProjectileVisualsClient")
                if visuals and visuals:IsA("ModuleScript") then
                    local module = require(visuals)
                    if module and type(module.viewDelay) == "function" then viewDelayFn = module.viewDelay end
                end
            end)
            task.wait(0.25)
        end
    end)

    local function getOriginAndTrailData(args)
        local camera = workspace.CurrentCamera
        local payload = type(args[1]) == "table" and args[1] or nil
        local origin
        if payload and typeof(payload.Origin) == "Vector3" then
            origin = payload.Origin
        elseif typeof(args[1]) == "Vector3" and typeof(args[2]) == "Vector3" then
            origin = args[1]
        else
            origin = camera and (camera.CFrame.Position + camera.CFrame.LookVector * 3) or Vector3.zero
        end
        local direction = payload and payload.Direction or nil
        local speed = payload and typeof(payload.Velocity) == "Vector3" and payload.Velocity.Magnitude or nil
        if not direction then
            if typeof(args[1]) == "Vector3" and typeof(args[2]) == "Vector3" then
                direction = args[2]
            elseif typeof(args[1]) == "Vector3" and type(args[2]) == "number" then
                direction = args[1]
                speed = args[2]
            elseif typeof(args[1]) == "Vector3" then
                direction = args[1]
            end
        end
        return origin, direction, speed or Cfg.SpearSpeed, payload
    end

    local function attachTrail(projectile)
        task.spawn(function()
            local mainPart
            local waited = 0
            while projectile.Parent and waited < 1 do
                if projectile:IsA("BasePart") then
                    mainPart = projectile
                else
                    mainPart = projectile:FindFirstChild("Hitbox") or projectile:FindFirstChild("Spear1")
                        or projectile.PrimaryPart or projectile:FindFirstChildWhichIsA("BasePart", true)
                end
                if mainPart and mainPart:IsA("BasePart") then break end
                mainPart = nil
                waited += 0.05
                task.wait(0.05)
            end
            if not mainPart or not projectile.Parent then return end

            local top = Instance.new("Attachment")
            top.Name = "CYELL_TrailTop"
            top.Position = Vector3.new(0, 0.07, 0)
            top.Parent = mainPart
            local bottom = Instance.new("Attachment")
            bottom.Name = "CYELL_TrailBottom"
            bottom.Position = Vector3.new(0, -0.07, 0)
            bottom.Parent = mainPart

            local trail = Instance.new("Trail")
            trail.Name = "CYELL_SpearTrail"
            trail.Attachment0 = top
            trail.Attachment1 = bottom
            trail.Color = ColorSequence.new(Color3.fromRGB(255, 255, 255))
            trail.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.05),
                NumberSequenceKeypoint.new(1, 1),
            })
            trail.LightEmission = 1
            trail.Lifetime = 0.9
            trail.MinLength = 0.05
            trail.FaceCamera = true
            trail.Parent = mainPart

            while projectile.Parent and alive and not destroyed do
                trail.Enabled = Cfg.Enabled and amKiller and Cfg.ShowTrajectory == true
                RunService.Heartbeat:Wait()
            end
            pcall(function() trail:Destroy() end)
        end)
    end

    local projectileConnection = workspace.ChildAdded:Connect(function(child)
        if child.Name == "Spearprojectile" and alive and not destroyed
            and Cfg.Enabled and amKiller and Cfg.ShowTrajectory then
            attachTrail(child)
        end
    end)

    local function applyPayload(payload, origin, direction, speed)
        payload.Origin = origin
        payload.Direction = direction
        if payload.Velocity ~= nil then payload.Velocity = direction * speed end
        if viewDelayFn then pcall(function() payload.ViewDelay = viewDelayFn(origin, direction) end) end
    end

    local function handleSpear(args)
        local character = LP.Character
        local camera = workspace.CurrentCamera
        if not (camera and character and isSpearActive(character)) then return nil end
        local origin, originalDirection, originalSpeed, payload = getOriginAndTrailData(args)
        local trailOrigin, trailDirection, trailSpeed = origin, originalDirection, originalSpeed
        if Cfg.Enabled and target and target.Parent then
            local charge = getChargeTime()
            local direction, speed = solveThrow(target, origin, charge)
            if direction then
                local redirected = false
                if payload then
                    local copy = table.clone(payload)
                    local ok = pcall(applyPayload, copy, origin, direction, speed)
                    if ok then args[1] = copy; redirected = true end
                elseif typeof(args[1]) == "Vector3" and typeof(args[2]) == "Vector3" then
                    args[1], args[2] = origin, direction
                    redirected = true
                elseif typeof(args[1]) == "Vector3" and type(args[2]) == "number" then
                    args[1], args[2] = direction, speed
                    redirected = true
                elseif typeof(args[1]) == "Vector3" then
                    args[1] = direction
                    redirected = true
                end
                if redirected then trailOrigin, trailDirection, trailSpeed = origin, direction, speed end
            end
        end
        if trailDirection then return trailOrigin, trailDirection, trailSpeed end
        return nil
    end

    local function installHook()
        if hooked or type(hookmetamethod) ~= "function" or type(getnamecallmethod) ~= "function" then return end
        local ok = pcall(function()
            oldNamecall = hookmetamethod(game, "__namecall", wrap(function(self, ...)
                local enabled = alive and not destroyed and Cfg.Enabled and amKiller
                if not enabled then return oldNamecall(self, ...) end
                local method = getnamecallmethod()
                if method == "FireServer" and typeof(self) == "Instance" and self.ClassName == "RemoteEvent"
                    and string.lower(self.Name) == "spearthrow" then
                    local calledByExecutor = false
                    if type(checkcaller) == "function" then
                        pcall(function() calledByExecutor = checkcaller() == true end)
                    end
                    if not calledByExecutor then
                        local args = table.pack(...)
                        pcall(function()
                            handleSpear(args)
                        end)
                        local fire = self.FireServer
                        local result = fire(self, table.unpack(args, 1, args.n))
                        return result
                    end
                end
                return oldNamecall(self, ...)
            end))
        end)
        hooked = ok and oldNamecall ~= nil
    end

    local function createVisuals()
        local parent
        pcall(function()
            if type(gethui) == "function" then parent = gethui() end
        end)
        parent = parent or game:GetService("CoreGui")
        if not parent then parent = LP:WaitForChild("PlayerGui") end
        screenGui = Instance.new("ScreenGui")
        screenGui.Name = "CYELL_VeilVisuals"
        screenGui.ResetOnSpawn = false
        screenGui.IgnoreGuiInset = true
        screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        screenGui.Parent = parent
        targetLine = Instance.new("Frame")
        targetLine.Name = "TargetLine"
        targetLine.AnchorPoint = Vector2.new(0.5, 0.5)
        targetLine.Size = UDim2.fromOffset(0, 2)
        targetLine.BackgroundColor3 = Color3.fromRGB(235, 235, 235)
        targetLine.BackgroundTransparency = 0.12
        targetLine.BorderSizePixel = 0
        targetLine.Visible = false
        targetLine.Parent = screenGui
        targetDot = Instance.new("Frame")
        targetDot.Name = "TargetLineEndpoint"
        targetDot.AnchorPoint = Vector2.new(0.5, 0.5)
        targetDot.Size = UDim2.fromOffset(10, 10)
        targetDot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        targetDot.BorderSizePixel = 0
        targetDot.Visible = false
        targetDot.ZIndex = 5
        targetDot.Parent = screenGui
        local dotCorner = Instance.new("UICorner")
        dotCorner.CornerRadius = UDim.new(1, 0)
        dotCorner.Parent = targetDot
        local dotStroke = Instance.new("UIStroke")
        dotStroke.Color = Color3.fromRGB(255, 255, 255)
        dotStroke.Thickness = 1.5
        dotStroke.Parent = targetDot
        targetHighlight = Instance.new("Highlight")
        targetHighlight.Name = "CYELL_VeilTargetHighlight"
        targetHighlight.FillColor = Color3.fromRGB(255, 25, 25)
        targetHighlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        targetHighlight.FillTransparency = 0.48
        targetHighlight.OutlineTransparency = 0
        targetHighlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        targetHighlight.Enabled = false
        targetHighlight.Parent = workspace
    end

    local function clearTargetVisuals()
        if targetLine then targetLine.Visible = false end
        if targetDot then targetDot.Visible = false end
        if targetHighlight then
            targetHighlight.Enabled = false
            targetHighlight.Adornee = nil
        end
    end

    local function updateVisuals()
        local camera = workspace.CurrentCamera
        local chosen = targetInfo
        if not (Cfg.Enabled and amKiller)
            or not chosen or not chosen.Character or not chosen.Character.Parent
            or not chosen.Root or not chosen.Root.Parent then
            clearTargetVisuals()
            return
        end
        if targetHighlight then
            targetHighlight.Adornee = chosen.Character
            targetHighlight.Enabled = Cfg.ShowHighlight == true
        end
        if targetLine and Cfg.ShowLine and camera then
            local root = chosen.Root
            local point, visible = camera:WorldToViewportPoint(root.Position)
            if visible and point.Z > 0 then
                local center = camera.ViewportSize / 2
                local endpoint = Vector2.new(point.X, point.Y)
                local delta = endpoint - center
                targetLine.Position = UDim2.fromOffset(center.X + delta.X * 0.5, center.Y + delta.Y * 0.5)
                targetLine.Size = UDim2.fromOffset(delta.Magnitude, 2)
                targetLine.Rotation = math.deg(math.atan2(delta.Y, delta.X))
                targetLine.Visible = true
                if targetDot then
                    targetDot.Position = UDim2.fromOffset(endpoint.X, endpoint.Y)
                    targetDot.Visible = true
                end
            else
                targetLine.Visible = false
                if targetDot then targetDot.Visible = false end
            end
        elseif targetLine then
            targetLine.Visible = false
            if targetDot then targetDot.Visible = false end
        end
    end

    createVisuals()
    local nextTargetRefresh = 0

    renderConnection = RunService.RenderStepped:Connect(function()
        if not alive or destroyed then return end
        refreshRole()
        if not (Cfg.Enabled and amKiller) then
            hidePreview()
            target, targetInfo = nil, nil
            tracker.Character, tracker.Samples, tracker.LastSpeed = nil, {}, 0
            clearTargetVisuals()
            return
        end
        local now = os.clock()
        if now >= nextTargetRefresh then
            nextTargetRefresh = now + 0.08
            local selected = chooseTarget(collectCandidates())
            targetInfo = selected
            target = selected and selected.Character or nil
            if selected then
                trackTarget(selected.Character, selected.Root)
                estimateVelocity(selected.Character, selected.Root, selected.Humanoid)
            else
                tracker.Character, tracker.Samples, tracker.LastSpeed = nil, {}, 0
            end
        elseif targetInfo and targetInfo.Character and targetInfo.Character.Parent
            and targetInfo.Root and targetInfo.Root.Parent and targetInfo.Humanoid then
            trackTarget(targetInfo.Character, targetInfo.Root)
            estimateVelocity(targetInfo.Character, targetInfo.Root, targetInfo.Humanoid)
        end
        updateVisuals()
    end)

    task.spawn(function()
        while alive and not destroyed do
            if Cfg.Enabled and amKiller then
                pcall(ensureChargeFunction)
                installHook()
            end
            task.wait(0.8)
        end
    end)

    local API = {}
    function API:IsKillerRole()
        refreshRole()
        return amKiller
    end
    function API:Set(key, value)
        if destroyed or Cfg[key] == nil then return end
        Cfg[key] = value
        if key == "Enabled" and value == true then installHook() end
        if key == "ShowTrajectory" and value == true then installHook() end
        if key == "Enabled" and value ~= true then
            target, targetInfo = nil, nil
            clearTargetVisuals()
            hidePreview()
        end
    end
    function API:GetState()
        return Cfg
    end
    function API:Destroy()
        if destroyed then return end
        destroyed = true
        alive = false
        Cfg.Enabled = false
        if renderConnection then pcall(function() renderConnection:Disconnect() end) end
        if projectileConnection then pcall(function() projectileConnection:Disconnect() end) end
        clearTargetVisuals()
        hidePreview()
        if previewFolder then previewFolder:Destroy(); previewFolder = nil end
        if targetHighlight then pcall(function() targetHighlight:Destroy() end); targetHighlight = nil end
        if screenGui then pcall(function() screenGui:Destroy() end); screenGui = nil end
        table.clear(tracker.Samples)
        table.clear(botCache)
        if ENV[KEY] == API then ENV[KEY] = nil end
    end
    ENV[KEY] = API
    return API
end)()
Library:OnUnload(function()
    SilentAimVeil:Destroy()
end)

local function lockChildren(ids, enabled)
    for _, id in ids do
        local item = Library.Toggles[id] or Library.Options[id]
        if item and item.SetDisabled then
            item:SetDisabled(not enabled)
            if enabled and item.Callback then
                Library:SafeCallback(item.Callback, item.Value)
            end
        end
    end
end
local VEIL_CHILDREN = { "CY_Veil_Predict", "CY_Veil_Lead", "CY_Veil_Line", "CY_Veil_Highlight",
    "CY_Veil_Trajectory", "CY_Veil_MaxRange", "CY_Veil_SpearSpeed", "CY_Veil_ShotDrop" }
local TOF_CHILDREN = { "CY_TOF_TapShoot", "CY_TOF_TargetBody", "CY_TOF_Predict",
    "CY_TOF_AutoLead", "CY_TOF_PredictionStrength", "CY_TOF_ShowLaser" }

local VeilPanel = KillerTab:AddGroupbox({ Name = "Silent Aim Veil | Spear", Side = 1 })
VeilPanel:AddToggle("CY_Veil_Enabled", {
    Text = "Silent Aim Veil",
    Default = false,
    Callback = function(value)
        SilentAimVeil:Set("Enabled", value == true)
        if value and not SilentAimVeil:IsKillerRole() then
            Library:Notify({ Title = "Veil aktif saat kamu jadi Killer", Time = 3 })
        end
        lockChildren(VEIL_CHILDREN, value == true)
    end,
})
VeilPanel:AddToggle("CY_Veil_Predict", {
    Text = "Predict",
    Default = true,
    Callback = function(value) SilentAimVeil:Set("Predict", value == true) end,
})
addSlider(VeilPanel, "CY_Veil_Lead", {
    Text = "Lead Strength",
    Default = 100,
    Min = 50,
    Max = 250,
    Rounding = 0,
    Suffix = "%",
    Callback = function(value) SilentAimVeil:Set("Lead", value / 100) end,
})
VeilPanel:AddToggle("CY_Veil_Line", {
    Text = "Line Target",
    Default = false,
    Callback = function(value) SilentAimVeil:Set("ShowLine", value == true) end,
})
VeilPanel:AddToggle("CY_Veil_Highlight", {
    Text = "Highlight Target",
    Default = false,
    Callback = function(value) SilentAimVeil:Set("ShowHighlight", value == true) end,
})
VeilPanel:AddToggle("CY_Veil_Trajectory", {
    Text = "Spear Trajectory",
    Default = false,
    Callback = function(value) SilentAimVeil:Set("ShowTrajectory", value == true) end,
})
addSlider(VeilPanel, "CY_Veil_MaxRange", {
    Text = "Max Range",
    Default = 500,
    Min = 50,
    Max = 1000,
    Rounding = 0,
    Suffix = " studs",
    Callback = function(value) SilentAimVeil:Set("MaxRange", value) end,
})
addSlider(VeilPanel, "CY_Veil_SpearSpeed", {
    Text = "Spear Speed",
    Default = 180,
    Min = 60,
    Max = 180,
    Rounding = 0,
    Callback = function(value) SilentAimVeil:Set("SpearSpeed", value) end,
})
addSlider(VeilPanel, "CY_Veil_ShotDrop", {
    Text = "Shot Drop",
    Default = 5,
    Min = 0,
    Max = 10,
    Rounding = 1,
    Callback = function(value) SilentAimVeil:Set("Drop", value / 10) end,
})

local SilentGunPanel = SurvivorTab:AddGroupbox({ Name = "Silent Aim Gun | Twist of Fate", Side = 1 })
SilentGunPanel:AddToggle("CY_TOF_Enabled", {
    Text = "Silent Aim Gun",
    Default = false,
    Callback = function(value)
        SilentAimGun:Set("Enabled", value == true)
        lockChildren(TOF_CHILDREN, value == true)
        local tap = Library.Toggles["CY_TOF_TapShoot"]
        TapShoot:SetEnabled(value == true and tap ~= nil and tap.Value == true)
    end,
})
SilentGunPanel:AddToggle("CY_TOF_TapShoot", {
    Text = "Tap Shoot  [Danger]",
    Default = false,
    Callback = function(value)
        local master = Library.Toggles["CY_TOF_Enabled"]
        TapShoot:SetEnabled(value == true and master ~= nil and master.Value == true)
    end,
})
addDropdown(SilentGunPanel, "CY_TOF_TargetBody", {
    Text = "Target Body",
    Values = { "Head", "UpperTorso", "HumanoidRootPart" },
    Default = "UpperTorso",
    Callback = function(value)
        SilentAimGun:Set("AimPart", value)
    end,
})
SilentGunPanel:AddToggle("CY_TOF_Predict", {
    Text = "Predict",
    Default = true,
    Callback = function(value)
        SilentAimGun:Set("Predict", value == true)
    end,
})
SilentGunPanel:AddToggle("CY_TOF_AutoLead", {
    Text = "Auto Lead",
    Default = false,
    Callback = function(value)
        SilentAimGun:Set("AutoLead", value == true)
    end,
})
addSlider(SilentGunPanel, "CY_TOF_PredictionStrength", {
    Text = "Prediction Strength",
    Default = 100,
    Min = 50,
    Max = 250,
    Rounding = 0,
    Suffix = "%",
    Callback = function(value)
        SilentAimGun:Set("PredictionStrength", value)
    end,
})
SilentGunPanel:AddToggle("CY_TOF_ShowLaser", {
    Text = "Show Laser",
    Default = false,
    Callback = function(value)
        SilentAimGun:Set("ShowLaser", value == true)
    end,
})

lockChildren(VEIL_CHILDREN, false)
lockChildren(TOF_CHILDREN, false)

local AlwaysFastVault = (function()
    local CollectionService = game:GetService("CollectionService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local API = { Enabled = false, Patched = {}, TagConnection = nil }
    local destroyed = false
    local installVersion = 0

    local function restorePatches()
        for index = #API.Patched, 1, -1 do
            local item = API.Patched[index]
            pcall(function()
                if item.Target[item.Key] == item.Wrapper then
                    item.Target[item.Key] = item.Original
                end
            end)
            API.Patched[index] = nil
        end
    end

    local function patchFunction(target, key)
        if type(target) ~= "table" or type(target[key]) ~= "function" then return false end
        for _, item in ipairs(API.Patched) do
            if item.Target == target and item.Key == key then return true end
        end

        local original = target[key]
        local wrapper = function(self, ...)
            if not API.Enabled then
                return original(self, ...)
            end
            pcall(original, self, ...)
            return true, "ready", 5
        end
        target[key] = wrapper
        table.insert(API.Patched, {
            Target = target,
            Key = key,
            Original = original,
            Wrapper = wrapper,
        })
        return true
    end

    local function install()
        pcall(function()
            local modules = ReplicatedStorage:FindFirstChild("Modules")
            local survivors = modules and modules:FindFirstChild("Survivors")
            if not survivors then return end

            local vaultModule = survivors:FindFirstChild("SurvivorVault")
            if vaultModule and vaultModule:IsA("ModuleScript") then
                local ok, module = pcall(require, vaultModule)
                if ok then patchFunction(module, "evaluate") end
            end

            local animationsModule = survivors:FindFirstChild("SurvivorAnimationsController")
            if animationsModule and animationsModule:IsA("ModuleScript") then
                local ok, module = pcall(require, animationsModule)
                if ok then patchFunction(module, "_validateFastVault") end
            end
        end)

        if type(getgc) == "function" then
            pcall(function()
                for _, value in ipairs(getgc(true)) do
                    if type(value) == "table"
                        and type(rawget(value, "evaluate")) == "function"
                        and rawget(value, "REPEAT_WINDOW_TIME") ~= nil then
                        patchFunction(value, "evaluate")
                    end
                end
            end)
        end
    end

    function API:SetEnabled(value)
        if destroyed then return end
        value = value == true
        if API.Enabled == value then return end
        API.Enabled = value

        if value then
            for _, instance in ipairs(CollectionService:GetTagged("SlowVault")) do
                pcall(function() CollectionService:RemoveTag(instance, "SlowVault") end)
            end
            if API.TagConnection then
                pcall(function() API.TagConnection:Disconnect() end)
            end
            API.TagConnection = CollectionService:GetInstanceAddedSignal("SlowVault"):Connect(function(instance)
                if API.Enabled then
                    pcall(function() CollectionService:RemoveTag(instance, "SlowVault") end)
                end
            end)

            installVersion += 1
            local version = installVersion
            task.spawn(function()
                for _ = 1, 20 do
                    if not API.Enabled or destroyed or version ~= installVersion then break end
                    install()
                    local evaluateReady, validateReady = false, false
                    for _, item in ipairs(API.Patched) do
                        if item.Key == "evaluate" then evaluateReady = true end
                        if item.Key == "_validateFastVault" then validateReady = true end
                    end
                    if evaluateReady and validateReady then break end
                    task.wait(0.5)
                end
            end)
        else
            installVersion += 1
            if API.TagConnection then
                pcall(function() API.TagConnection:Disconnect() end)
                API.TagConnection = nil
            end
            restorePatches()
        end
    end

    function API:Destroy()
        if destroyed then return end
        self:SetEnabled(false)
        destroyed = true
        installVersion += 1
        if self.TagConnection then
            pcall(function() self.TagConnection:Disconnect() end)
            self.TagConnection = nil
        end
        restorePatches()
    end

    return API
end)()
Library:OnUnload(function() AlwaysFastVault:Destroy() end)

local AutoDodgeAbyss = (function()
    local Players = game:GetService("Players")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local LocalPlayer = Players.LocalPlayer
    local API = {
        Enabled = false,
        SpearEnabled = false,
        CrouchRange = 40,
        CrouchHold = 1.2,
        SpearStep = 2.5,
    }
    local alive = true
    local connections = {}
    local watchedCharacters = setmetatable({}, { __mode = "k" })
    local watchedAnimators = setmetatable({}, { __mode = "k" })
    local crouchUntil = 0
    local crouchRunning = false
    local dodging = false
    local CROUCH_ANIMATION_ID = "100014992013740"

    local function track(connection)
        if connection then table.insert(connections, connection) end
        return connection
    end

    local function getRemote(...)
        local node = ReplicatedStorage
        for _, name in ipairs({ ... }) do
            node = node and node:FindFirstChild(name)
        end
        return node
    end

    local function isKiller(player)
        if not player then return false end
        if player.Team and string.lower(player.Team.Name) == "killer" then return true end
        local ok, role = pcall(function() return player:GetAttribute("Role") end)
        return ok and role ~= nil and string.lower(tostring(role)) == "killer"
    end

    local function pressCrouchButton()
        pcall(function()
            local playerGui = LocalPlayer:FindFirstChildOfClass("PlayerGui")
            local mobile = playerGui and playerGui:FindFirstChild("Survivor-mob")
            local controls = mobile and mobile:FindFirstChild("Controls")
            local button = controls and controls:FindFirstChild("crouch")
            if button and type(firesignal) == "function" then
                firesignal(button.MouseButton1Click)
            end
        end)
    end

    local function triggerCrouch()
        crouchUntil = math.max(crouchUntil, os.clock() + API.CrouchHold)
        if crouchRunning then return end
        crouchRunning = true
        task.spawn(function()
            local character = LocalPlayer.Character
            if not character then crouchRunning = false return end
            local humanoid = character:FindFirstChildOfClass("Humanoid")
            local changeAttribute = getRemote("Remotes", "Mechanics", "ChangeAttribute")
            local runEvent = getRemote("Remotes", "Chase", "Runevent")

            pcall(function() character:SetAttribute("Crouching", true) end)
            if changeAttribute then pcall(function() changeAttribute:FireServer("Crouchingserver", true) end) end
            if runEvent then pcall(function() runEvent:FireServer(character, false) end) end
            if humanoid then pcall(function() humanoid:ChangeState(Enum.HumanoidStateType.Landed) end) end
            pressCrouchButton()

            while alive and os.clock() < crouchUntil and character.Parent do
                if changeAttribute then pcall(function() changeAttribute:FireServer("Crouchingserver", true) end) end
                task.wait(0.1)
            end

            pcall(function() character:SetAttribute("Crouching", false) end)
            if changeAttribute then pcall(function() changeAttribute:FireServer("Crouchingserver", false) end) end
            if humanoid then pcall(function() humanoid:ChangeState(Enum.HumanoidStateType.Landed) end) end
            pressCrouchButton()
            crouchRunning = false
        end)
    end

    local function attachAnimator(killerCharacter, animator)
        if not animator or watchedAnimators[animator] then return end
        watchedAnimators[animator] = true
        track(animator.AnimationPlayed:Connect(function(animationTrack)
            if not alive or not API.Enabled then return end
            local animation = animationTrack and animationTrack.Animation
            local animationId = animation and animation.AnimationId or ""
            if string.match(animationId, "%d+") ~= CROUCH_ANIMATION_ID then return end

            local character = LocalPlayer.Character
            if not character then return end
            local state = character:GetAttribute("State")
            if character:GetAttribute("Knocked") == true
                or character:GetAttribute("IsHooked") == true
                or state == "Downed" or state == "Dead" then
                return
            end

            local localRoot = character:FindFirstChild("HumanoidRootPart")
            local killerRoot = killerCharacter and killerCharacter:FindFirstChild("HumanoidRootPart")
            if localRoot and killerRoot
                and (localRoot.Position - killerRoot.Position).Magnitude <= API.CrouchRange then
                triggerCrouch()
            end
        end))
    end

    local function attachKillerCharacter(character)
        if not character or watchedCharacters[character] then return end
        watchedCharacters[character] = true
        task.spawn(function()
            local humanoid = character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid", 5)
            if not humanoid then return end
            local animator = humanoid:FindFirstChildOfClass("Animator") or humanoid:WaitForChild("Animator", 5)
            if animator then attachAnimator(character, animator) end
            track(humanoid.ChildAdded:Connect(function(child)
                if child:IsA("Animator") then attachAnimator(character, child) end
            end))
        end)
    end

    local function watchPlayer(player)
        if player == LocalPlayer then return end
        local function refresh()
            if isKiller(player) and player.Character then
                attachKillerCharacter(player.Character)
            end
        end
        track(player.CharacterAdded:Connect(function()
            task.wait(0.2)
            refresh()
        end))
        track(player:GetPropertyChangedSignal("Team"):Connect(refresh))
        refresh()
    end

    for _, player in ipairs(Players:GetPlayers()) do watchPlayer(player) end
    track(Players.PlayerAdded:Connect(watchPlayer))

    track(workspace.ChildAdded:Connect(function(projectile)
        if not alive or not API.SpearEnabled or not projectile or projectile.Name ~= "Spearprojectile" then return end
        if not LocalPlayer.Team or isKiller(LocalPlayer) then return end
        task.spawn(function()
            if dodging then return end
            local character = LocalPlayer.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            if not root then return end

            task.wait(0.05)
            local mainPart = projectile:FindFirstChild("Hitbox") or projectile:FindFirstChild("Spear1")
                or projectile.PrimaryPart or projectile:FindFirstChildWhichIsA("BasePart")
            if not mainPart then
                pcall(function() mainPart = projectile:WaitForChild("Hitbox", 1) end)
            end
            if not mainPart or not mainPart:IsA("BasePart") then return end

            task.wait()
            if not root.Parent or not mainPart.Parent then return end
            local toPlayer = root.Position - mainPart.Position
            if toPlayer.Magnitude < 0.1 then return end
            if mainPart.CFrame.UpVector:Dot(toPlayer.Unit) <= 0.85 then return end

            dodging = true
            local side = mainPart.CFrame.UpVector:Cross(Vector3.yAxis)
            if side.Magnitude < 0.1 then side = root.CFrame.RightVector end
            side = side.Unit
            local sign = toPlayer:Dot(side) >= 0 and 1 or -1
            local offset = side * (API.SpearStep * sign)
            pcall(function() root.CFrame = root.CFrame + offset end)
            dodging = false
        end)
    end))

    function API:SetEnabled(value)
        self.Enabled = value == true
        if not self.Enabled then
            crouchUntil = 0
        end
    end
    function API:SetSpearEnabled(value)
        self.SpearEnabled = value == true
    end
    function API:SetCrouchRange(value) self.CrouchRange = math.clamp(tonumber(value) or 40, 5, 120) end
    function API:SetCrouchHold(value) self.CrouchHold = math.clamp(tonumber(value) or 1.2, 0.2, 4) end
    function API:Destroy()
        alive = false
        self.Enabled = false
        crouchUntil = 0
        for _, connection in ipairs(connections) do pcall(function() connection:Disconnect() end) end
        table.clear(connections)
    end

    return API
end)()
Library:OnUnload(function() AutoDodgeAbyss:Destroy() end)

GameplayPanel:AddLabel({ Text = "SURVIVOR UTILITIES", Size = 12 })
GameplayPanel:AddToggle("CY_Surv_AlwaysFastVault", {
    Text = "Always Fast Vault",
    Default = false,
    Callback = function(value)
        AlwaysFastVault:SetEnabled(value == true)
    end,
})
GameplayPanel:AddToggle("CY_Surv_AutoDodgeAbyss", {
    Text = "Auto Dodge Abyss",
    Default = false,
    Callback = function(value)
        AutoDodgeAbyss:SetEnabled(value == true)
    end,
})
GameplayPanel:AddToggle("CY_Surv_AutoDodgeSpear", {
    Text = "Auto Dodge Spear",
    Default = false,
    Callback = function(value)
        AutoDodgeAbyss:SetSpearEnabled(value == true)
    end,
})
addSlider(GameplayPanel, "CY_Surv_DodgeRange", {
    Text = "Dodge Range",
    Default = 40,
    Min = 5,
    Max = 120,
    Rounding = 0,
    Suffix = " studs",
    Callback = function(value) AutoDodgeAbyss:SetCrouchRange(value) end,
})
local WorldVisual = (function()
    local Lighting = game:GetService("Lighting")
    local Terrain = workspace:FindFirstChildOfClass("Terrain") or workspace.Terrain
    local API = { DaytimeHour = 14, BrightnessValue = 2 }
    local state = {
        CustomBrightness = false,
        Fullbright = false,
        Daytime = false,
        NoFog = false,
        NoShadow = false,
        LowGraphic = false,
        RemoveTree = false,
        RemoveGrass = false,
    }
    local priorities = { "CustomBrightness", "Fullbright", "NoFog", "Daytime", "NoShadow", "LowGraphic", "RemoveTree", "RemoveGrass" }
    local originals = setmetatable({}, { __mode = "k" })
    local overrides = {}
    local connections = {}
    local destroyed = false
    -- Keep a scan token per feature: toggling one option must not cancel/restart another.
    local scanVersions = {}
    local qualitySaved
    local NIL = {} -- sentinel so a feature can safely override Parent to nil

    local function applyProperty(instance, property)
        local originalMap = originals[instance]
        if not originalMap or originalMap[property] == nil then return end
        local found, target = false, nil
        for _, feature in ipairs(priorities) do
            local featureMap = overrides[feature]
            local properties = featureMap and featureMap[instance]
            if properties and rawget(properties, property) ~= nil then
                target = properties[property]
                found = true
                break
            end
        end
        if found then
            local value = target
            if target == NIL then value = nil end
            pcall(function() instance[property] = value end)
        else
            pcall(function() instance[property] = originalMap[property] end)
            originalMap[property] = nil
            if next(originalMap) == nil then originals[instance] = nil end
        end
    end

    local function setOverride(feature, instance, property, value)
        if not instance then return end
        local originalMap = originals[instance]
        if not originalMap then
            originalMap = {}
            originals[instance] = originalMap
        end
        if originalMap[property] == nil then
            local ok, oldValue = pcall(function() return instance[property] end)
            if not ok then return end
            originalMap[property] = oldValue
        end
        local featureMap = overrides[feature]
        if not featureMap then
            featureMap = setmetatable({}, { __mode = "k" })
            overrides[feature] = featureMap
        end
        local properties = featureMap[instance]
        if not properties then
            properties = {}
            featureMap[instance] = properties
        end
        properties[property] = value
        applyProperty(instance, property)
    end

    local function clearFeature(feature)
        local featureMap = overrides[feature]
        if not featureMap then return end
        for instance, properties in pairs(featureMap) do
            local keys = {}
            for property in pairs(properties) do table.insert(keys, property) end
            for _, property in ipairs(keys) do
                properties[property] = nil
                applyProperty(instance, property)
            end
        end
        overrides[feature] = nil
    end

    local function hasAny(textValue, words)
        for _, word in ipairs(words) do
            if string.find(textValue, word, 1, true) then return true end
        end
        return false
    end

    local TREE_WORDS = {
        "tree", "bush", "shrub", "foliage", "leaf", "leaves", "trunk", "branch", "stump",
        "pine", "oak", "birch", "spruce", "palm", "bamboo", "hedge", "cypress", "willow",
        "forest", "twig", "sapling", "canopy", "maple", "cedar",
    }
    local GRASS_WORDS = {
        "grass", "weed", "fern", "plant", "vine", "flower", "reed", "vegetation", "moss", "clover", "meadow",
    }
    local EXCLUDED_WORDS = {
        "generator", "pallet", "hook", "gate", "window", "vault", "exit", "chest", "locker", "door",
        "rock", "stone", "boulder", "crate", "barrel", "box", "brick", "wall", "fence", "street",
        "house", "home", "cabin", "building", "shed", "barn", "hut", "tent", "shack", "church", "roof",
        "floor", "stair", "porch", "basement", "garage", "bunker", "tower", "bridge", "temple", "mansion",
        "hospital", "school", "factory", "warehouse",
    }

    local function ancestorNameMatch(instance, words)
        local node, depth = instance, 0
        while node and node ~= workspace and depth < 6 do
            local name = string.lower(tostring(node.Name or ""))
            if hasAny(name, EXCLUDED_WORDS) then return false end
            if hasAny(name, words) then return true end
            node = node.Parent
            depth = depth + 1
        end
        return false
    end

    local function isTreeFoliage(part)
        if not part or not part:IsA("BasePart") then return false end
        local model = part:FindFirstAncestorOfClass("Model")
        if model and model:FindFirstChildOfClass("Humanoid") then return false end
        return ancestorNameMatch(part, TREE_WORDS)
    end

    local function isGrass(part)
        if not part or not part:IsA("BasePart") then return false end
        local model = part:FindFirstAncestorOfClass("Model")
        if model and model:FindFirstChildOfClass("Humanoid") then return false end
        local materialGrass = false
        pcall(function()
            materialGrass = part.Material == Enum.Material.Grass or part.Material == Enum.Material.LeafyGrass
        end)
        if materialGrass then
            local size = part.Size
            -- Do not hide huge map-floor meshes; Terrain.Decoration handles terrain grass separately.
            return math.max(size.X, size.Z) < 90
        end
        return ancestorNameMatch(part, GRASS_WORDS)
    end

    local function processInstance(instance, onlyFeature)
        if not instance or destroyed then return end
        local function wants(feature)
            return state[feature] == true and (onlyFeature == nil or onlyFeature == feature)
        end

        if instance:IsA("BasePart") then
            if wants("Fullbright") then setOverride("Fullbright", instance, "CastShadow", false) end
            if wants("NoShadow") then setOverride("NoShadow", instance, "CastShadow", false) end
            if wants("LowGraphic") then
                setOverride("LowGraphic", instance, "Material", Enum.Material.SmoothPlastic)
                setOverride("LowGraphic", instance, "Reflectance", 0)
                if instance:IsA("MeshPart") then
                    setOverride("LowGraphic", instance, "RenderFidelity", Enum.RenderFidelity.Performance)
                end
            end
            if wants("RemoveTree") and isTreeFoliage(instance) then
                -- Hide the whole tree model, including trunks, not only leaf meshes.
                setOverride("RemoveTree", instance, "Transparency", 1)
            end
            if wants("RemoveGrass") and isGrass(instance) then
                local material = instance.Material
                if material == Enum.Material.Grass then
                    -- Match Kinon's terrain treatment without deleting walkable ground.
                    setOverride("RemoveGrass", instance, "Material", Enum.Material.Ground)
                else
                    setOverride("RemoveGrass", instance, "Transparency", 1)
                end
            end
        elseif instance:IsA("Decal") or instance:IsA("Texture") then
            if wants("LowGraphic") then setOverride("LowGraphic", instance, "Texture", "") end
        elseif instance:IsA("SurfaceAppearance") then
            if wants("LowGraphic") then setOverride("LowGraphic", instance, "Parent", NIL) end
        elseif instance:IsA("Sky") then
            if wants("LowGraphic") then setOverride("LowGraphic", instance, "Parent", NIL) end
        elseif instance:IsA("Atmosphere") then
            if wants("Fullbright") then
                setOverride("Fullbright", instance, "Density", 0)
                setOverride("Fullbright", instance, "Glare", 0)
                setOverride("Fullbright", instance, "Haze", 0)
            end
            if wants("NoFog") then
                setOverride("NoFog", instance, "Density", 0)
                setOverride("NoFog", instance, "Glare", 0)
                setOverride("NoFog", instance, "Haze", 0)
            end
        elseif instance:IsA("Clouds") then
            if wants("Fullbright") then
                setOverride("Fullbright", instance, "Cover", 0)
                setOverride("Fullbright", instance, "Density", 0)
            end
            if wants("LowGraphic") then
                setOverride("LowGraphic", instance, "Cover", 0)
                setOverride("LowGraphic", instance, "Density", 0)
            end
        elseif instance:IsA("ParticleEmitter") or instance:IsA("Trail") or instance:IsA("Beam")
            or instance:IsA("Smoke") or instance:IsA("Fire") or instance:IsA("Sparkles") then
            if wants("LowGraphic") then setOverride("LowGraphic", instance, "Enabled", false) end
        elseif instance:IsA("BloomEffect") or instance:IsA("BlurEffect")
            or instance:IsA("DepthOfFieldEffect") or instance:IsA("SunRaysEffect")
            or instance:IsA("ColorCorrectionEffect") then
            if wants("Fullbright") then setOverride("Fullbright", instance, "Enabled", false) end
            if wants("LowGraphic") then setOverride("LowGraphic", instance, "Enabled", false) end
        end
    end

    local function applyLighting()
        if state.CustomBrightness then
            setOverride("CustomBrightness", Lighting, "Brightness", API.BrightnessValue)
        end
        if state.Fullbright then
            setOverride("Fullbright", Lighting, "Brightness", 2)
            setOverride("Fullbright", Lighting, "ClockTime", 14)
            setOverride("Fullbright", Lighting, "Ambient", Color3.new(1, 1, 1))
            setOverride("Fullbright", Lighting, "OutdoorAmbient", Color3.new(1, 1, 1))
            setOverride("Fullbright", Lighting, "FogStart", 0)
            setOverride("Fullbright", Lighting, "FogEnd", 1000000)
            setOverride("Fullbright", Lighting, "GlobalShadows", false)
            setOverride("Fullbright", Lighting, "EnvironmentDiffuseScale", 1)
            setOverride("Fullbright", Lighting, "EnvironmentSpecularScale", 1)
            setOverride("Fullbright", Lighting, "ExposureCompensation", 0)
        end
        if state.Daytime then
            setOverride("Daytime", Lighting, "ClockTime", API.DaytimeHour)
        end
        if state.NoFog then
            setOverride("NoFog", Lighting, "FogStart", 0)
            setOverride("NoFog", Lighting, "FogEnd", 1000000)
        end
        if state.NoShadow then
            setOverride("NoShadow", Lighting, "GlobalShadows", false)
        end
    end

    local function scanFeature(feature)
        scanVersions[feature] = (scanVersions[feature] or 0) + 1
        local version = scanVersions[feature]
        task.spawn(function()
            for _, root in ipairs({ workspace, Lighting }) do
                local descendants = root:GetDescendants()
                for index, instance in ipairs(descendants) do
                    if destroyed or scanVersions[feature] ~= version or not state[feature] then return end
                    pcall(processInstance, instance, feature)
                    if index % 200 == 0 then task.wait() end
                end
            end
        end)
    end

    table.insert(connections, workspace.DescendantAdded:Connect(function(instance)
        if state.Fullbright or state.NoShadow or state.LowGraphic or state.RemoveTree or state.RemoveGrass then
            task.defer(processInstance, instance)
        end
    end))
    table.insert(connections, Lighting.DescendantAdded:Connect(function(instance)
        if state.Fullbright or state.NoFog or state.LowGraphic then
            task.defer(processInstance, instance)
        end
    end))

    function API:Set(feature, enabled)
        if destroyed or state[feature] == nil then return end
        enabled = enabled == true
        if state[feature] == enabled then return end
        state[feature] = enabled

        if feature == "LowGraphic" then
            if enabled then
                if qualitySaved == nil then
                    pcall(function() qualitySaved = settings().Rendering.QualityLevel end)
                end
                pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
                if Terrain then
                    setOverride("LowGraphic", Terrain, "WaterWaveSize", 0)
                    setOverride("LowGraphic", Terrain, "WaterWaveSpeed", 0)
                    setOverride("LowGraphic", Terrain, "WaterReflectance", 0)
                end
            else
                pcall(function()
                    if qualitySaved ~= nil then settings().Rendering.QualityLevel = qualitySaved end
                end)
                qualitySaved = nil
            end
        elseif feature == "RemoveGrass" and enabled and Terrain then
            setOverride("RemoveGrass", Terrain, "Decoration", false)
        end

        if enabled then
            applyLighting()
            if feature ~= "CustomBrightness" and feature ~= "Daytime" then
                scanFeature(feature)
            end
            if feature == "RemoveGrass" and Terrain then
                setOverride("RemoveGrass", Terrain, "Decoration", false)
            end
        else
            scanVersions[feature] = (scanVersions[feature] or 0) + 1
            clearFeature(feature)
            applyLighting()
        end
    end

    function API:SetBrightnessValue(value)
        API.BrightnessValue = math.clamp(tonumber(value) or 2, 0, 10)
        if state.CustomBrightness then
            setOverride("CustomBrightness", Lighting, "Brightness", API.BrightnessValue)
        end
    end
    function API:SetDaytimeHour(value)
        API.DaytimeHour = math.clamp(tonumber(value) or 14, 0, 24)
        if state.Daytime then
            setOverride("Daytime", Lighting, "ClockTime", API.DaytimeHour)
        end
    end

    function API:Destroy()
        if destroyed then return end
        destroyed = true
        for feature, version in pairs(scanVersions) do scanVersions[feature] = version + 1 end
        for _, connection in ipairs(connections) do pcall(function() connection:Disconnect() end) end
        table.clear(connections)
        local features = {}
        for feature in pairs(overrides) do table.insert(features, feature) end
        for _, feature in ipairs(features) do clearFeature(feature) end
        if qualitySaved ~= nil then
            pcall(function() settings().Rendering.QualityLevel = qualitySaved end)
            qualitySaved = nil
        end
    end

    return API
end)()
Library:OnUnload(function() WorldVisual:Destroy() end)

local LowGraphics = {
    Set = function(enabled)
        WorldVisual:Set("LowGraphic", enabled == true)
    end,
    Destroy = function() end, -- WorldVisual owns and restores every Low Graphic override.
}


local WorldPanel = VisualTab:AddGroupbox({ Name = "World Visual", Side = 2 })
WorldPanel:AddToggle("CY_World_Fullbright", {
    Text = "Fullbright",
    Default = false,
    Callback = function(value) WorldVisual:Set("Fullbright", value) end,
})
WorldPanel:AddToggle("CY_World_CustomBrightness", {
    Text = "Custom Brightness",
    Default = false,
    Callback = function(value) WorldVisual:Set("CustomBrightness", value) end,
})
addSlider(WorldPanel, "CY_World_BrightnessValue", {
    Text = "Brightness",
    Default = 2,
    Min = 0,
    Max = 10,
    Rounding = 1,
    Callback = function(value) WorldVisual:SetBrightnessValue(value) end,
})
WorldPanel:AddToggle("CY_World_Daytime", {
    Text = "Daytime",
    Default = false,
    Callback = function(value) WorldVisual:Set("Daytime", value) end,
})
addSlider(WorldPanel, "CY_World_DaytimeHour", {
    Text = "Daytime Hour",
    Default = 14,
    Min = 0,
    Max = 24,
    Rounding = 1,
    Suffix = " h",
    Callback = function(value) WorldVisual:SetDaytimeHour(value) end,
})
WorldPanel:AddToggle("CY_World_NoFog", {
    Text = "No Fog",
    Default = false,
    Callback = function(value) WorldVisual:Set("NoFog", value) end,
})
WorldPanel:AddToggle("CY_World_NoShadow", {
    Text = "No Shadow",
    Default = false,
    Callback = function(value) WorldVisual:Set("NoShadow", value) end,
})
WorldPanel:AddToggle("CY_World_LowGraphic", {
    Text = "Low Graphic",
    Default = false,
    Callback = function(value) LowGraphics.Set(value == true) end,
})
WorldPanel:AddToggle("CY_World_RemoveTree", {
    Text = "Remove Tree",
    Default = false,
    Callback = function(value) WorldVisual:Set("RemoveTree", value) end,
})
WorldPanel:AddToggle("CY_World_RemoveGrass", {
    Text = "Remove Grass",
    Default = false,
    Callback = function(value) WorldVisual:Set("RemoveGrass", value) end,
})

do
    local themePresets = {
        Midnight = {
            BackgroundColor = Color3.fromRGB(14, 14, 14),
            MainColor = Color3.fromRGB(27, 27, 27),
            AccentColor = Color3.fromRGB(235, 235, 235),
            OutlineColor = Color3.fromRGB(58, 58, 58),
            FontColor = Color3.fromRGB(242, 242, 242),
        },
        Graphite = {
            BackgroundColor = Color3.fromRGB(12, 13, 15),
            MainColor = Color3.fromRGB(31, 33, 37),
            AccentColor = Color3.fromRGB(170, 181, 195),
            OutlineColor = Color3.fromRGB(68, 72, 80),
            FontColor = Color3.fromRGB(241, 243, 246),
        },
        Ocean = {
            BackgroundColor = Color3.fromRGB(9, 16, 24),
            MainColor = Color3.fromRGB(20, 34, 48),
            AccentColor = Color3.fromRGB(70, 160, 225),
            OutlineColor = Color3.fromRGB(43, 72, 94),
            FontColor = Color3.fromRGB(235, 244, 250),
        },
        Violet = {
            BackgroundColor = Color3.fromRGB(16, 13, 22),
            MainColor = Color3.fromRGB(34, 27, 45),
            AccentColor = Color3.fromRGB(174, 120, 235),
            OutlineColor = Color3.fromRGB(77, 59, 95),
            FontColor = Color3.fromRGB(244, 239, 250),
        },
        Crimson = {
            BackgroundColor = Color3.fromRGB(20, 12, 13),
            MainColor = Color3.fromRGB(39, 23, 25),
            AccentColor = Color3.fromRGB(225, 72, 82),
            OutlineColor = Color3.fromRGB(89, 48, 52),
            FontColor = Color3.fromRGB(248, 239, 240),
        },
    }

    themePresets["Sakura Pink"] = {
        BackgroundColor = Color3.fromRGB(18, 10, 19),
        MainColor = Color3.fromRGB(39, 22, 40),
        AccentColor = Color3.fromRGB(255, 112, 190),
        OutlineColor = Color3.fromRGB(112, 58, 94),
        FontColor = Color3.fromRGB(255, 241, 249),
    }

    local colorPickerKeys = {
        { Id = "CY_UI_AccentColor", Key = "AccentColor", Label = "Accent Color" },
        { Id = "CY_UI_BackgroundColor", Key = "BackgroundColor", Label = "Background Color" },
        { Id = "CY_UI_PanelColor", Key = "MainColor", Label = "Panel Color" },
        { Id = "CY_UI_OutlineColor", Key = "OutlineColor", Label = "Outline Color" },
        { Id = "CY_UI_FontColor", Key = "FontColor", Label = "Text Color" },
    }

    local applyingTheme = false

    local function luminance(color)
        return color.R * 0.299 + color.G * 0.587 + color.B * 0.114
    end

    local function getGuiRoots()
        local roots = {}
        local hidden
        if type(gethui) == "function" then
            pcall(function() hidden = gethui() end)
        end
        if hidden then table.insert(roots, hidden) end
        pcall(function() table.insert(roots, game:GetService("CoreGui")) end)
        pcall(function()
            local playerGui = game:GetService("Players").LocalPlayer:FindFirstChildOfClass("PlayerGui")
            if playerGui then table.insert(roots, playerGui) end
        end)
        return roots
    end

    local function paintKnob(toggle)
        local holder = toggle.Holder
        if not holder then return end
        for _, track in holder:GetChildren() do
            if track:IsA("Frame") and track:FindFirstChildOfClass("UIPadding") then
                local ball = track:FindFirstChildOfClass("Frame")
                if not ball then continue end
                local function color()
                    if toggle.Value and luminance(Library.Scheme.AccentColor) > 0.68 then
                        return Color3.fromRGB(9, 9, 11)
                    end
                    return Color3.new(1, 1, 1)
                end
                ball.BackgroundColor3 = color()
                if Library.Registry[ball] then
                    Library.Registry[ball].BackgroundColor3 = color
                end
            end
        end
    end

    local function refreshToggleKnobContrast()
        for _, toggle in Library.Toggles do
            if not toggle.CyellKnobHooked then
                toggle.CyellKnobHooked = true
                local display = toggle.Display
                toggle.Display = function(...)
                    display(...)
                    paintKnob(toggle)
                end
            end
            paintKnob(toggle)
        end
    end

    local function refreshTextContrast()
        local fontColor = Library.Scheme.FontColor or Color3.fromRGB(245, 245, 245)
        for _, root in ipairs(getGuiRoots()) do
            for _, object in ipairs(root:GetDescendants()) do
                if object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox") then
                    local ancestor = object.Parent
                    local backgroundLuminance = nil
                    while ancestor do
                        if ancestor:IsA("GuiObject") and ancestor.BackgroundTransparency < 0.9 then
                            backgroundLuminance = luminance(ancestor.BackgroundColor3)
                            break
                        end
                        ancestor = ancestor.Parent
                    end
                    if backgroundLuminance and backgroundLuminance < 0.28
                        and luminance(object.TextColor3) < 0.42 then
                        object.TextColor3 = fontColor
                        if Library.AddToRegistry then
                            pcall(function()
                                Library:AddToRegistry(object, { TextColor3 = "FontColor" })
                            end)
                        end
                    end
                end
            end
        end
    end

    Library.CyellRefreshKnobs = refreshToggleKnobContrast

    local function refreshThemeContrast()
        task.defer(function()
            refreshToggleKnobContrast()
            refreshTextContrast()
        end)
    end

    local function refreshTheme()
        if Library.UpdateColorsUsingRegistry then
            Library:UpdateColorsUsingRegistry()
        end
        if refreshParryShortcut then
            refreshParryShortcut()
        end
        refreshThemeContrast()
    end

    local function applyTheme(name)
        local palette = themePresets[name]
        if not palette then return end

        applyingTheme = true
        for key, color in pairs(palette) do
            Library.Scheme[key] = color
        end

        for _, item in ipairs(colorPickerKeys) do
            local picker = Library.Options and Library.Options[item.Id]
            if picker and type(picker.SetValueRGB) == "function" then
                pcall(function()
                    picker:SetValueRGB(palette[item.Key])
                end)
            end
        end

        refreshTheme()
        applyingTheme = false
    end

    local ThemePanel = SettingTab:AddGroupbox({ Name = "UI Appearance", Side = 1 })
    ThemePanel:AddLabel({ Text = "Customize the hub colors and interface scale.", DoesWrap = true, Size = 12 })
    addDropdown(ThemePanel, "CY_UI_ThemePreset", {
        Text = "Theme Preset",
        Values = { "Sakura Pink", "Midnight", "Graphite", "Ocean", "Violet", "Crimson" },
        Default = "Sakura Pink",
        Callback = function(value)
            applyTheme(value)
        end,
    })

    applyTheme("Sakura Pink")
    for _, item in ipairs(colorPickerKeys) do
        local label = ThemePanel:AddLabel(item.Label)
        label:AddColorPicker(item.Id, {
            Default = Library.Scheme[item.Key],
            Title = item.Label,
            Callback = function(value)
                if applyingTheme then return end
                Library.Scheme[item.Key] = value
                refreshTheme()
            end,
        })
    end

    addSlider(ThemePanel, "CY_UI_Scale", {
        Text = "UI Scale",
        Default = 100,
        Min = 80,
        Max = 120,
        Rounding = 0,
        Suffix = "%",
        Callback = function(value)
            Library:SetDPIScale(value)
        end,
    })
    ThemePanel:AddToggle("CY_UI_Animations", {
        Text = "UI Animations",
        Default = Library.Animations.TabSwitch == true,
        Callback = function(value)
            for key in pairs(Library.Animations) do
                Library.Animations[key] = value == true
            end
        end,
    })
    task.spawn(function()
        for _ = 1, 4 do
            task.wait(0.75)
            refreshThemeContrast()
        end
    end)
end

do
    local Manager = Library.ConfigManager
    ThemePanel:AddToggle("CY_UI_DisableNotify", {
        Text = "Disable Notifications",
        Default = false,
        Callback = function(value)
            Library.CyellMuteNotify = value == true
        end,
    })

    local ConfigPanel = SettingTab:AddGroupbox({ Name = "Configuration", Side = 2 })
    ConfigPanel:AddLabel({ Text = "Connected to the top-bar Config panel and the same saved configurations.", DoesWrap = true, Size = 12 })
    ConfigPanel:AddToggle("CY_Config_AutoSave", {
        Text = "Auto Save",
        Default = Manager.AutoSave == true,
        Callback = function(value)
            Manager:SetAutoSave(value == true)
        end,
    })
    ConfigPanel:AddButton({
        Text = "Open Config Panel",
        Func = function()
            if type(Library.ToggleConfigPanel) == "function" then
                Library.ToggleConfigPanel()
            else
                Library:Notify({ Title = "Config", Description = "Top-bar Config panel is unavailable.", Time = 3 })
            end
        end,
    })
    ConfigPanel:AddButton({
        Text = "Save Current Config",
        Func = function()
            local name = Manager.CurrentConfig or "default"
            local ok, err = Manager:Save(name)
            Library:Notify({ Title = "Config", Description = ok and ("Saved: " .. name) or tostring(err), Time = 3 })
        end,
    })
    ConfigPanel:AddButton({
        Text = "Load Current Config",
        Func = function()
            local name = Manager.CurrentConfig
            if not name then
                Library:Notify({ Title = "Config", Description = "Open Config Panel and select a config first.", Time = 3 })
                return
            end
            local ok, err = Manager:Load(name)
            Library:Notify({ Title = "Config", Description = ok and ("Loaded: " .. name) or tostring(err), Time = 3 })
        end,
    })
    ConfigPanel:AddButton({
        Text = "Cek Config",
        Func = function()
            local step = "cek file system"
            local ok, err = pcall(function()
                assert(Manager:HasFileSystem(), "executor tidak mendukung file")
                step = "simpan"
                assert(Manager:Save("cek"))
                step = "baca ulang"
                assert(isfile(Manager:Path("cek")), "file tidak terbentuk")
                step = "muat"
                assert(Manager:Load("cek"))
            end)
            local message = ok and "Config OK: simpan dan muat berhasil" or ("Gagal saat " .. step .. ": " .. tostring(err))
            warn("[CYELL config]", message)
            Library:Notify({ Title = "Cek Config", Description = message, Time = 8 })
        end,
    })
    ConfigPanel:AddLabel({ Text = "Folder: CYELL_HUB/configs/", DoesWrap = true, Size = 11 })
    if Library.CyellRefreshKnobs then Library.CyellRefreshKnobs() end
end

