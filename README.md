# Ui-Libray---LDG
By SE
Instructions - --[[
	╔════════════════════════════════════════════════════════╗
	║  LiquidGlass UI Library  v2.0                          ║
	║  Real backdrop blur • refraction • spring animation    ║
	║  PC + Mobile • themes • configs • dialogs • resize     ║
	╚════════════════════════════════════════════════════════╝

	Elements : Toggle, Button, Slider, Dropdown (single/multi), TextBox,
	           Keybind, ColorPicker, Label, Paragraph, Section, Divider
	Window   : CreateTab, Notify, Dialog, SetVisible/Toggle, Destroy, CreateConfigTab
	Library  : Notify, SaveConfig, LoadConfig, Flags, Themes, DestroyAll

	Backdrop blur: Roblox has no native "blur what's behind a UI frame", so
	this uses the proven Acrylic trick (Glass-material parts glued to the
	camera + DepthOfField). Tune Library.Backdrop.Depth if it looks off on
	your client, or pass Acrylic = false to CreateWindow to disable it.
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer

local Library = { Flags = {}, Setters = {}, Windows = {}, Version = "2.0.0" }

------------------------------------------------------------------ themes

local function C(r, g, b) return Color3.fromRGB(r, g, b) end

Library.Themes = {
	Dark = {
		Glass = C(46, 50, 58), GlassT = 0.42, Text = C(246, 248, 255), SubText = C(178, 186, 206),
		Accent = C(112, 170, 255), Accent2 = C(178, 128, 255), Off = C(78, 84, 104),
		Shade = C(0, 0, 0), ShadeT = 0.6, RowT = 0.94, RowHoverT = 0.88,
	},
	Light = {
		Glass = C(236, 241, 250), GlassT = 0.4, Text = C(22, 26, 38), SubText = C(86, 94, 118),
		Accent = C(40, 120, 255), Accent2 = C(140, 90, 255), Off = C(168, 176, 196),
		Shade = C(120, 130, 160), ShadeT = 0.72, RowT = 0.55, RowHoverT = 0.35,
	},
	Ocean = {
		Glass = C(18, 40, 58), GlassT = 0.4, Text = C(236, 248, 255), SubText = C(150, 190, 214),
		Accent = C(64, 200, 255), Accent2 = C(70, 130, 255), Off = C(52, 80, 104),
		Shade = C(0, 10, 20), ShadeT = 0.55, RowT = 0.93, RowHoverT = 0.86,
	},
	Rose = {
		Glass = C(54, 34, 46), GlassT = 0.42, Text = C(255, 240, 246), SubText = C(206, 168, 186),
		Accent = C(255, 110, 160), Accent2 = C(255, 160, 110), Off = C(100, 70, 88),
		Shade = C(10, 0, 6), ShadeT = 0.55, RowT = 0.93, RowHoverT = 0.86,
	},
	Mint = {
		Glass = C(24, 50, 44), GlassT = 0.42, Text = C(236, 255, 248), SubText = C(160, 206, 192),
		Accent = C(80, 230, 170), Accent2 = C(70, 190, 255), Off = C(56, 90, 80),
		Shade = C(0, 12, 8), ShadeT = 0.55, RowT = 0.93, RowHoverT = 0.86,
	},
}

local Theme = {
	Danger = C(255, 95, 110), Warn = C(255, 190, 80), Success = C(80, 220, 150),
}
Library.Theme = Theme
local function applyTheme(name)
	for k, v in pairs(Library.Themes[name] or Library.Themes.Dark) do Theme[k] = v end
end
applyTheme("Dark")

local WHITE, BLACK = Color3.new(1, 1, 1), Color3.new(0, 0, 0)
local IS_MOBILE = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
local ROW_H = IS_MOBILE and 46 or 40
local TEXT = IS_MOBILE and 14 or 13

local QUINT, QUAD, BACK, SINE, LINEAR, EXP =
	Enum.EasingStyle.Quint, Enum.EasingStyle.Quad, Enum.EasingStyle.Back,
	Enum.EasingStyle.Sine, Enum.EasingStyle.Linear, Enum.EasingStyle.Exponential
local OUT, IN, INOUT = Enum.EasingDirection.Out, Enum.EasingDirection.In, Enum.EasingDirection.InOut

------------------------------------------------------------------ utilities

local function New(class, props, children)
	local inst = Instance.new(class)
	local parent
	for k, v in pairs(props or {}) do
		if k == "Parent" then parent = v else inst[k] = v end
	end
	for _, c in ipairs(children or {}) do c.Parent = inst end
	if parent then inst.Parent = parent end
	return inst
end

local function Tween(obj, props, time, style, dir)
	local tw = TweenService:Create(obj, TweenInfo.new(time or 0.25, style or QUINT, dir or OUT), props)
	tw:Play()
	return tw
end

local function Corner(r) return New("UICorner", { CornerRadius = UDim.new(0, r) }) end

local function Stroke(transparency, thickness, color)
	return New("UIStroke", {
		Color = color or WHITE, Transparency = transparency or 0.85, Thickness = thickness or 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	})
end

-- thin light rim like the reference: visible all round, brighter on two opposite corners
local function Rim(parent, thickness)
	local s = Stroke(0, thickness or 1.2)
	New("UIGradient", {
		Rotation = 45,
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0.2),
			NumberSequenceKeypoint.new(0.28, 0.72),
			NumberSequenceKeypoint.new(0.5, 0.78),
			NumberSequenceKeypoint.new(0.72, 0.72),
			NumberSequenceKeypoint.new(1, 0.25),
		}),
		Parent = s,
	})
	s.Parent = parent
	return s
end

local function Pad(l, t, r, b)
	return New("UIPadding", {
		PaddingLeft = UDim.new(0, l), PaddingTop = UDim.new(0, t),
		PaddingRight = UDim.new(0, r), PaddingBottom = UDim.new(0, b),
	})
end

local function ToRGB(c)
	return string.format("rgb(%d,%d,%d)", math.floor(c.R * 255), math.floor(c.G * 255), math.floor(c.B * 255))
end

local function fire(cb, ...)
	if type(cb) ~= "function" then return end
	local args = table.pack(...)
	task.spawn(function()
		local ok, err = pcall(cb, table.unpack(args, 1, args.n))
		if not ok then warn("[LiquidGlass] callback error: " .. tostring(err)) end
	end)
end

local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
local function isMove(i) return i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch end

local function GetGuiParent()
	local ok, ui = pcall(function() return gethui() end)
	if ok and typeof(ui) == "Instance" then return ui end
	local ok2 = pcall(function()
		local t = Instance.new("Folder")
		t.Parent = CoreGui
		t:Destroy()
	end)
	if ok2 then return CoreGui end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local function Label(parent, text, props)
	local l = New("TextLabel", {
		BackgroundTransparency = 1, Text = text, Font = Enum.Font.GothamMedium, TextSize = TEXT,
		TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left, Parent = parent,
	})
	for k, v in pairs(props or {}) do l[k] = v end
	return l
end

local function MakeDraggable(handle, target, onTap)
	local dragging, dragStart, startPos, moved = false, nil, nil, 0
	handle.InputBegan:Connect(function(input)
		if isPress(input) then
			dragging, moved = true, 0
			dragStart, startPos = input.Position, target.Position
			local c
			c = input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					c:Disconnect()
					if onTap and moved < 8 then onTap() end
				end
			end)
		end
	end)
	return UserInputService.InputChanged:Connect(function(input)
		if dragging and isMove(input) then
			local d = input.Position - dragStart
			moved = math.max(moved, d.Magnitude)
			Tween(target, {
				Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y),
			}, 0.09, QUAD)
		end
	end)
end

local function Ripple(row, x)
	local size = row.AbsoluteSize.X * 1.3
	local c = New("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, x, 0.5, 0), Size = UDim2.fromOffset(0, 0),
		BackgroundColor3 = WHITE, BackgroundTransparency = 0.8, BorderSizePixel = 0, ZIndex = 0, Parent = row,
	}, { Corner(999) })
	Tween(c, { Size = UDim2.fromOffset(size, size), BackgroundTransparency = 1 }, 0.6, QUAD)
	task.delay(0.65, function() c:Destroy() end)
end

------------------------------------------------------------------ backdrop (blur + refraction)

local Backdrop = { Entries = {}, Depth = 0.2, Enabled = true }
Library.Backdrop = Backdrop
local dof, dofConn

local function ensureBackdrop()
	if dofConn then return end
	dof = New("DepthOfFieldEffect", {
		Name = "LiquidGlassDoF", FarIntensity = 0, FocusDistance = 0.05, InFocusRadius = 0.1,
		NearIntensity = 1, Parent = Lighting,
	})
	dofConn = RunService.RenderStepped:Connect(function()
		local cam = workspace.CurrentCamera
		if not cam then return end
		for _, e in ipairs(Backdrop.Entries) do e:_update(cam) end
	end)
end

local function placeRect(part, cam, x, y, w, h)
	local vp = cam.ViewportSize
	local depth = Backdrop.Depth
	local wpp = 2 * depth * math.tan(math.rad(cam.FieldOfView) / 2) / vp.Y
	local cx, cy = x + w / 2 - vp.X / 2, y + h / 2 - vp.Y / 2
	part.Size = Vector3.new(math.max(w * wpp, 0.001), math.max(h * wpp, 0.001), 0.001)
	part.CFrame = cam.CFrame * CFrame.new(cx * wpp, -cy * wpp, -depth)
end

-- gui: GuiObject to blur behind, radius: its corner radius, shown: () -> bool
function Library:_Backdrop(gui, radius, shown)
	if not Backdrop.Enabled then return { Destroy = function() end } end
	ensureBackdrop()
	local parts = {}
	for i = 1, 3 do
		parts[i] = New("Part", {
			Name = "LGBlur", Anchored = true, CanCollide = false, CanTouch = false, CanQuery = false,
			CastShadow = false, Locked = true, Material = Enum.Material.Glass, Color = BLACK,
			Transparency = 1, Size = Vector3.new(0.01, 0.01, 0.001),
		}, { New("SpecialMesh", { MeshType = Enum.MeshType.Brick, Offset = Vector3.new(0, 0, -0.000001) }) })
	end
	local e = {}
	function e:_update(cam)
		local visible = gui.Parent ~= nil and shown()
		for _, p in ipairs(parts) do
			if p.Parent ~= cam then p.Parent = cam end
			p.Transparency = visible and 0.98 or 1
		end
		if not visible then return end
		local pos, size = gui.AbsolutePosition, gui.AbsoluteSize
		local r = math.min(radius, size.X / 2, size.Y / 2)
		-- "cross" shape so the rounded corners are not blurred outside the glass
		placeRect(parts[1], cam, pos.X + r, pos.Y, size.X - 2 * r, size.Y)
		placeRect(parts[2], cam, pos.X, pos.Y + r, r, size.Y - 2 * r)
		placeRect(parts[3], cam, pos.X + size.X - r, pos.Y + r, r, size.Y - 2 * r)
	end
	function e:Destroy()
		for i, x in ipairs(Backdrop.Entries) do if x == e then table.remove(Backdrop.Entries, i) break end end
		for _, p in ipairs(parts) do p:Destroy() end
		if #Backdrop.Entries == 0 and dofConn then
			dofConn:Disconnect()
			dofConn = nil
			if dof then dof:Destroy() dof = nil end
		end
	end
	table.insert(Backdrop.Entries, e)
	return e
end

------------------------------------------------------------------ config save / load

local function encode(v)
	local t = typeof(v)
	if t == "Color3" then return { __t = "c", r = v.R, g = v.G, b = v.B } end
	if t == "EnumItem" then return { __t = "k", n = v.Name } end
	if type(v) == "table" then
		local out = {}
		for i, x in ipairs(v) do out[i] = encode(x) end
		return out
	end
	return v
end

local function decode(v)
	if type(v) == "table" then
		if v.__t == "c" then return Color3.new(v.r, v.g, v.b) end
		if v.__t == "k" then return Enum.KeyCode[v.n] end
		local out = {}
		for i, x in ipairs(v) do out[i] = decode(x) end
		return out
	end
	return v
end

function Library:SaveConfig(name)
	local data = {}
	for k, v in pairs(Library.Flags) do
		if not tostring(k):find("^__") then data[k] = encode(v) end
	end
	local json = HttpService:JSONEncode(data)
	if writefile then
		pcall(function() if not isfolder("LiquidGlass") then makefolder("LiquidGlass") end end)
		local ok = pcall(writefile, "LiquidGlass/" .. name .. ".json", json)
		return ok, json
	end
	return false, json
end

function Library:LoadConfig(name)
	if not (readfile and isfile) then return false end
	local path = "LiquidGlass/" .. name .. ".json"
	if not isfile(path) then return false end
	local ok, data = pcall(function() return HttpService:JSONDecode(readfile(path)) end)
	if not ok then return false end
	for k, v in pairs(data) do
		local setter = Library.Setters[k]
		if setter then pcall(setter, decode(v)) end
	end
	return true
end

function Library:GetConfigs()
	local out = {}
	if listfiles and isfolder and isfolder("LiquidGlass") then
		for _, f in ipairs(listfiles("LiquidGlass")) do
			local n = f:match("([^/\\]+)%.json$")
			if n then table.insert(out, n) end
		end
	end
	return out
end

------------------------------------------------------------------ notifications

local notifyGui, notifyHolder

local function EnsureNotify()
	if notifyGui and notifyGui.Parent then return end
	notifyGui = New("ScreenGui", {
		Name = "LiquidGlass_Notify", ResetOnSpawn = false, IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 1000, Parent = GetGuiParent(),
	})
	notifyHolder = New("Frame", {
		AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 14),
		Size = UDim2.new(0, IS_MOBILE and 240 or 300, 1, -28), BackgroundTransparency = 1, Parent = notifyGui,
	}, {
		New("UIListLayout", {
			Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder,
			HorizontalAlignment = Enum.HorizontalAlignment.Right, VerticalAlignment = Enum.VerticalAlignment.Top,
		}),
	})
end

function Library:Notify(o)
	if type(o) ~= "table" then o = { Content = tostring(o) } end
	EnsureNotify()
	local dur = o.Duration or 4
	local col = ({ Info = Theme.Accent, Success = Theme.Success, Warning = Theme.Warn, Error = Theme.Danger })[o.Type or "Info"]
		or Theme.Accent

	local outer = New("Frame", {
		Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = notifyHolder,
	})
	local card = New("CanvasGroup", {
		Position = UDim2.new(1, 60, 0, 0), Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundColor3 = Theme.Glass, BackgroundTransparency = Theme.GlassT - 0.1,
		GroupTransparency = 1, Parent = outer,
	}, {
		Corner(14), Pad(14, 11, 14, 12),
		New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }),
	})
	Rim(card, 1.2)
	Label(card, o.Title or "Notification", {
		LayoutOrder = 1, Size = UDim2.new(1, 0, 0, 16), Font = Enum.Font.GothamBold, TextSize = 14, TextColor3 = col,
	})
	if o.Content and o.Content ~= "" then
		Label(card, o.Content, {
			LayoutOrder = 2, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
			TextWrapped = true, TextColor3 = Theme.SubText, TextYAlignment = Enum.TextYAlignment.Top,
		})
	end
	local bar = New("Frame", {
		LayoutOrder = 3, Size = UDim2.new(1, 0, 0, 3), BackgroundColor3 = WHITE, BackgroundTransparency = 0.88,
		BorderSizePixel = 0, Parent = card,
	}, { Corner(2) })
	local fill = New("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = col, BorderSizePixel = 0, Parent = bar }, { Corner(2) })

	local bd = Library:_Backdrop(card, 14, function() return card.GroupTransparency < 0.7 end)

	Tween(card, { Position = UDim2.new(0, 0, 0, 0), GroupTransparency = 0 }, 0.55, EXP)
	Tween(fill, { Size = UDim2.new(0, 0, 1, 0) }, dur, LINEAR)
	task.delay(dur, function()
		Tween(card, { Position = UDim2.new(1, 60, 0, 0), GroupTransparency = 1 }, 0.4, QUINT, IN)
		task.wait(0.45)
		bd:Destroy()
		outer:Destroy()
	end)
end

------------------------------------------------------------------ elements

local function Row(container, height)
	local row = New("Frame", {
		Size = UDim2.new(1, 0, 0, height), BackgroundColor3 = WHITE, BackgroundTransparency = Theme.RowT,
		BorderSizePixel = 0, Parent = container,
	}, { Corner(12), Stroke(0.9, 1) })
	if not IS_MOBILE then
		row.MouseEnter:Connect(function() Tween(row, { BackgroundTransparency = Theme.RowHoverT }, 0.18) end)
		row.MouseLeave:Connect(function() Tween(row, { BackgroundTransparency = Theme.RowT }, 0.25) end)
	end
	return row
end

local function RowHeight(o) return o.Description and (ROW_H + 12) or ROW_H end

local function RowTitle(row, o, rightPad, H, default)
	local hasDesc = o.Description ~= nil
	Label(row, o.Name or default or "", {
		Position = UDim2.new(0, 14, 0, hasDesc and 7 or 0), Size = UDim2.new(1, -rightPad, 0, hasDesc and 18 or H),
		TextTruncate = Enum.TextTruncate.AtEnd,
	})
	if hasDesc then
		Label(row, o.Description, {
			Position = UDim2.new(0, 14, 0, 26), Size = UDim2.new(1, -rightPad, 0, 14), TextSize = 11,
			TextColor3 = Theme.SubText, TextTruncate = Enum.TextTruncate.AtEnd,
		})
	end
end

local function BuildElements(tab, container, scroll, connect)
	local function register(o, obj)
		local key = o.Flag or o.Name
		if key then
			Library.Setters[key] = function(v) obj:Set(v) end
		end
	end
	local function flag(o, value)
		local key = o.Flag or o.Name
		if key then Library.Flags[key] = value end
	end

	---------------------------------------------------------------- section / divider / labels
	function tab:AddSection(name)
		local f = New("Frame", { Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, Parent = container })
		Label(f, string.upper(name or "SECTION"), {
			Size = UDim2.new(1, -4, 1, 0), Position = UDim2.fromOffset(6, 4),
			Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = Theme.Accent,
		})
		return f
	end

	function tab:AddDivider()
		return New("Frame", {
			Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = WHITE, BackgroundTransparency = 0.78,
			BorderSizePixel = 0, Parent = container,
		})
	end

	function tab:AddLabel(text)
		local row = New("Frame", {
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = WHITE,
			BackgroundTransparency = Theme.RowT + 0.02, BorderSizePixel = 0, Parent = container,
		}, { Corner(12), Pad(14, 11, 14, 11) })
		local l = Label(row, text or "", {
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
			TextColor3 = Theme.SubText, TextYAlignment = Enum.TextYAlignment.Top,
		})
		local obj = {}
		function obj:Set(t) l.Text = t end
		return obj
	end

	function tab:AddParagraph(o)
		o = o or {}
		local row = New("Frame", {
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = WHITE,
			BackgroundTransparency = Theme.RowT, BorderSizePixel = 0, Parent = container,
		}, { Corner(12), Stroke(0.9, 1), Pad(14, 11, 14, 12), New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }) })
		local t = Label(row, o.Title or "", { LayoutOrder = 1, Size = UDim2.new(1, 0, 0, 18), Font = Enum.Font.GothamBold })
		local c = Label(row, o.Content or "", {
			LayoutOrder = 2, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
			TextSize = TEXT - 1, TextColor3 = Theme.SubText, TextYAlignment = Enum.TextYAlignment.Top,
		})
		local obj = {}
		function obj:Set(title, content) if title then t.Text = title end if content then c.Text = content end end
		return obj
	end

	---------------------------------------------------------------- toggle
	function tab:AddToggle(o)
		o = o or {}
		local state = o.Default == true
		local H = RowHeight(o)
		local row = Row(container, H)
		RowTitle(row, o, 76, H, "Toggle")
		local track = New("Frame", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(46, 26),
			BackgroundColor3 = Theme.Off, BackgroundTransparency = 0.25, BorderSizePixel = 0, Parent = row,
		}, { Corner(999) })
		local trackStroke = Stroke(0.75, 1)
		trackStroke.Parent = track
		local knob = New("Frame", {
			AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0), Size = UDim2.fromOffset(20, 20),
			BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = track,
		}, { Corner(999), Stroke(0.7, 1) })
		local hit = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", Parent = row })

		local obj = {}
		local function knobAt(width)
			return state and UDim2.new(0, 46 - 3 - width, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
		end
		local function render(anim, width)
			width = width or 20
			local t = anim and 0.35 or 0
			Tween(track, { BackgroundColor3 = state and Theme.Accent or Theme.Off, BackgroundTransparency = state and 0.05 or 0.25 }, t)
			Tween(trackStroke, { Color = state and Theme.Accent or WHITE, Transparency = state and 0.2 or 0.75 }, t)
			Tween(knob, { Position = knobAt(width), Size = UDim2.fromOffset(width, 20) }, t, BACK)
		end
		function obj:Set(v, silent)
			state = v and true or false
			render(true)
			flag(o, state)
			if not silent then fire(o.Callback, state) end
		end
		function obj:Get() return state end
		hit.MouseButton1Down:Connect(function() render(true, 26) end)
		hit.MouseButton1Up:Connect(function() render(true) end)
		hit.MouseLeave:Connect(function() render(true) end)
		hit.MouseButton1Click:Connect(function() obj:Set(not state) end)
		render(false)
		flag(o, state)
		register(o, obj)
		if state and o.CallOnLoad then fire(o.Callback, state) end
		return obj
	end

	---------------------------------------------------------------- button
	function tab:AddButton(o)
		o = o or {}
		local H = RowHeight(o)
		local row = Row(container, H)
		row.ClipsDescendants = true
		local title = Label(row, o.Name or "Button", {
			Position = UDim2.new(0, 14, 0, o.Description and 7 or 0), Size = UDim2.new(1, -50, 0, o.Description and 18 or H),
		})
		if o.Description then
			Label(row, o.Description, {
				Position = UDim2.new(0, 14, 0, 26), Size = UDim2.new(1, -50, 0, 14), TextSize = 11, TextColor3 = Theme.SubText,
			})
		end
		Label(row, "›", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0), Size = UDim2.fromOffset(16, 22),
			TextXAlignment = Enum.TextXAlignment.Center, TextSize = 22, TextColor3 = Theme.SubText,
		})
		local hit = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", Parent = row })
		hit.InputBegan:Connect(function(input)
			if isPress(input) then
				Ripple(row, input.Position.X - row.AbsolutePosition.X)
				Tween(row, { BackgroundTransparency = Theme.RowHoverT - 0.08 }, 0.1)
				task.delay(0.14, function() Tween(row, { BackgroundTransparency = Theme.RowT }, 0.3) end)
			end
		end)
		hit.MouseButton1Click:Connect(function() fire(o.Callback) end)
		local obj = {}
		function obj:SetText(t) title.Text = t end
		return obj
	end

	---------------------------------------------------------------- slider
	function tab:AddSlider(o)
		o = o or {}
		local min, max, inc = o.Min or 0, o.Max or 100, o.Increment or 1
		local value = math.clamp(o.Default or min, min, max)
		local row = Row(container, IS_MOBILE and 66 or 60)
		Label(row, o.Name or "Slider", { Position = UDim2.new(0, 14, 0, 9), Size = UDim2.new(0.6, 0, 0, 18) })
		local valLbl = Label(row, "", {
			AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 9), Size = UDim2.new(0.4, 0, 0, 18),
			TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = Theme.SubText,
		})
		local track = New("Frame", {
			Position = UDim2.new(0, 14, 1, -20), Size = UDim2.new(1, -28, 0, 6), BackgroundColor3 = Theme.Shade,
			BackgroundTransparency = Theme.ShadeT, BorderSizePixel = 0, Parent = row,
		}, { Corner(999) })
		local fill = New("Frame", {
			Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = track,
		}, { Corner(999), New("UIGradient", { Color = ColorSequence.new(Theme.Accent, Theme.Accent2) }) })
		local knob = New("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(1, 0, 0.5, 0), Size = UDim2.fromOffset(16, 16),
			BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = fill,
		}, { Corner(999), Stroke(0.55, 1.5, Theme.Accent) })
		local hit = New("TextButton", {
			Position = UDim2.new(0, 0, 1, -38), Size = UDim2.new(1, 0, 0, 38), BackgroundTransparency = 1, Text = "", Parent = row,
		})

		local function fmt(v) return tostring(math.floor(v * 100 + 0.5) / 100) .. (o.Suffix or "") end
		local function visual(anim)
			local a = (max == min) and 0 or (value - min) / (max - min)
			if anim then Tween(fill, { Size = UDim2.new(a, 0, 1, 0) }, 0.14, QUAD) else fill.Size = UDim2.new(a, 0, 1, 0) end
			valLbl.Text = fmt(value)
		end

		local obj = {}
		function obj:Set(v, silent)
			v = math.clamp(math.floor(v / inc + 0.5) * inc, min, max)
			local changed = v ~= value
			value = v
			visual(true)
			flag(o, value)
			if changed and not silent then fire(o.Callback, value) end
		end
		function obj:Get() return value end

		local dragging = false
		local function fromX(x)
			local a = math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
			obj:Set(min + (max - min) * a)
		end
		hit.InputBegan:Connect(function(input)
			if isPress(input) then
				dragging = true
				scroll.ScrollingEnabled = false
				Tween(knob, { Size = UDim2.fromOffset(22, 22) }, 0.2, BACK)
				fromX(input.Position.X)
			end
		end)
		connect(UserInputService.InputChanged, function(input) if dragging and isMove(input) then fromX(input.Position.X) end end)
		connect(UserInputService.InputEnded, function(input)
			if dragging and isPress(input) then
				dragging = false
				scroll.ScrollingEnabled = true
				Tween(knob, { Size = UDim2.fromOffset(16, 16) }, 0.25, BACK)
			end
		end)
		visual(false)
		flag(o, value)
		register(o, obj)
		return obj
	end

	---------------------------------------------------------------- dropdown
	function tab:AddDropdown(o)
		o = o or {}
		local options = o.Options or {}
		local multi = o.Multi == true
		local selected, value = {}, nil
		if multi then for _, v in ipairs(o.Default or {}) do selected[v] = true end else value = o.Default end

		local H = ROW_H
		local row = Row(container, H)
		row.ClipsDescendants = true
		Label(row, o.Name or "Dropdown", { Position = UDim2.new(0, 14, 0, 0), Size = UDim2.new(0.45, 0, 0, H) })
		local current = Label(row, "", {
			AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -36, 0, 0), Size = UDim2.new(0.5, -40, 0, H),
			TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = Theme.SubText, TextTruncate = Enum.TextTruncate.AtEnd,
		})
		local arrow = Label(row, "▾", {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(1, -20, 0, H / 2), Size = UDim2.fromOffset(16, 16),
			TextXAlignment = Enum.TextXAlignment.Center, TextSize = 16, TextColor3 = Theme.SubText,
		})
		local header = New("TextButton", { Size = UDim2.new(1, 0, 0, H), BackgroundTransparency = 1, Text = "", Parent = row })
		local list = New("ScrollingFrame", {
			Position = UDim2.new(0, 8, 0, H + 2), Size = UDim2.new(1, -16, 0, 0), BackgroundTransparency = 1,
			BorderSizePixel = 0, ScrollBarThickness = 2, ScrollBarImageColor3 = WHITE,
			AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), Parent = row,
		}, { New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }) })

		local buttons, open = {}, false
		local function listHeight() return math.min(#options * 34, 5 * 34) end
		local function isSel(opt) if multi then return selected[opt] == true end return value == opt end
		local function result()
			if not multi then return value end
			local t = {}
			for _, opt in ipairs(options) do if selected[opt] then table.insert(t, opt) end end
			return t
		end
		local function refreshText()
			if multi then
				local names = {}
				for _, opt in ipairs(result()) do table.insert(names, tostring(opt)) end
				current.Text = #names > 0 and table.concat(names, ", ") or "None"
			else
				current.Text = value ~= nil and tostring(value) or "None"
			end
		end
		local function paint()
			for opt, b in pairs(buttons) do
				local s = isSel(opt)
				Tween(b, { BackgroundTransparency = s and 0.7 or 1, TextColor3 = s and Theme.Text or Theme.SubText }, 0.2)
			end
		end
		local function setOpen(state)
			open = state
			list.Size = UDim2.new(1, -16, 0, listHeight())
			Tween(row, { Size = UDim2.new(1, 0, 0, state and (H + listHeight() + 12) or H) }, 0.4, QUINT)
			Tween(arrow, { Rotation = state and 180 or 0 }, 0.35, QUINT)
		end

		local obj = {}
		local function commit(silent)
			flag(o, result())
			refreshText()
			paint()
			if not silent then fire(o.Callback, result()) end
		end
		local function build()
			for _, b in pairs(buttons) do b:Destroy() end
			buttons = {}
			for i, opt in ipairs(options) do
				local b = New("TextButton", {
					LayoutOrder = i, Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = Theme.Accent, BackgroundTransparency = 1,
					AutoButtonColor = false, Text = tostring(opt), Font = Enum.Font.GothamMedium, TextSize = TEXT,
					TextColor3 = Theme.SubText, Parent = list,
				}, { Corner(9) })
				buttons[opt] = b
				b.MouseButton1Click:Connect(function()
					if multi then selected[opt] = not selected[opt] or nil else value = opt setOpen(false) end
					commit()
				end)
			end
			commit(true)
			if open then setOpen(true) end
		end

		header.MouseButton1Click:Connect(function() setOpen(not open) end)
		function obj:Get() return result() end
		function obj:Set(v, silent)
			if multi then
				selected = {}
				for _, x in ipairs(v or {}) do selected[x] = true end
			else
				value = v
			end
			commit(silent)
		end
		function obj:Refresh(newOptions, keep)
			options = newOptions or {}
			if not keep then selected, value = {}, nil end
			build()
		end
		build()
		register(o, obj)
		return obj
	end

	---------------------------------------------------------------- textbox
	function tab:AddTextBox(o)
		o = o or {}
		local row = Row(container, ROW_H)
		Label(row, o.Name or "TextBox", { Position = UDim2.new(0, 14, 0, 0), Size = UDim2.new(0.4, 0, 1, 0) })
		local frame = New("Frame", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.new(0.55, -14, 0, 28),
			BackgroundColor3 = Theme.Shade, BackgroundTransparency = Theme.ShadeT, BorderSizePixel = 0, Parent = row,
		}, { Corner(9) })
		local st = Stroke(0.85, 1)
		st.Parent = frame
		local box = New("TextBox", {
			Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -20, 1, 0), BackgroundTransparency = 1,
			Text = o.Default or "", PlaceholderText = o.Placeholder or "Type here...", PlaceholderColor3 = Theme.SubText,
			TextColor3 = Theme.Text, Font = Enum.Font.GothamMedium, TextSize = TEXT, TextXAlignment = Enum.TextXAlignment.Left,
			ClearTextOnFocus = false, Parent = frame,
		})
		local value = box.Text
		box.Focused:Connect(function() Tween(st, { Color = Theme.Accent, Transparency = 0.15 }, 0.2) end)
		box.FocusLost:Connect(function()
			Tween(st, { Color = WHITE, Transparency = 0.85 }, 0.25)
			if o.Numeric then
				local n = tonumber(box.Text)
				if not n then box.Text = tostring(value) return end
				value = n
			else
				value = box.Text
			end
			flag(o, value)
			fire(o.Callback, value)
		end)
		flag(o, value)
		local obj = {}
		function obj:Get() return value end
		function obj:Set(v) box.Text = tostring(v) value = v flag(o, v) end
		register(o, obj)
		return obj
	end

	---------------------------------------------------------------- keybind
	function tab:AddKeybind(o)
		o = o or {}
		local key = o.Default
		local listening = false
		local row = Row(container, ROW_H)
		Label(row, o.Name or "Keybind", { Position = UDim2.new(0, 14, 0, 0), Size = UDim2.new(0.55, 0, 1, 0) })
		local btn = New("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(94, 28),
			BackgroundColor3 = Theme.Shade, BackgroundTransparency = Theme.ShadeT, AutoButtonColor = false,
			Text = key and key.Name or "None", Font = Enum.Font.GothamMedium, TextSize = TEXT - 1,
			TextColor3 = Theme.Text, Parent = row,
		}, { Corner(9) })
		local st = Stroke(0.85, 1)
		st.Parent = btn
		btn.MouseButton1Click:Connect(function()
			listening = true
			btn.Text = "..."
			Tween(st, { Color = Theme.Accent, Transparency = 0.15 }, 0.2)
		end)
		connect(UserInputService.InputBegan, function(input, gp)
			if listening then
				if input.UserInputType == Enum.UserInputType.Keyboard then
					listening = false
					key = input.KeyCode ~= Enum.KeyCode.Escape and input.KeyCode or nil
					btn.Text = key and key.Name or "None"
					Tween(st, { Color = WHITE, Transparency = 0.85 }, 0.25)
					flag(o, key)
					fire(o.Changed, key)
				end
				return
			end
			if not gp and key and input.KeyCode == key then fire(o.Callback, key) end
		end)
		flag(o, key)
		local obj = {}
		function obj:Get() return key end
		function obj:Set(k) key = k btn.Text = k and k.Name or "None" flag(o, k) fire(o.Changed, k) end
		register(o, obj)
		return obj
	end

	---------------------------------------------------------------- color picker
	function tab:AddColorPicker(o)
		o = o or {}
		local color = o.Default or C(255, 255, 255)
		local h, s, v = color:ToHSV()
		local H, BODY = ROW_H, 118
		local row = Row(container, H)
		row.ClipsDescendants = true
		Label(row, o.Name or "Color", { Position = UDim2.new(0, 14, 0, 0), Size = UDim2.new(0.6, 0, 0, H) })
		local swatch = New("Frame", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0, H / 2), Size = UDim2.fromOffset(34, 20),
			BackgroundColor3 = color, BorderSizePixel = 0, Parent = row,
		}, { Corner(7), Stroke(0.6, 1) })
		local header = New("TextButton", { Size = UDim2.new(1, 0, 0, H), BackgroundTransparency = 1, Text = "", Parent = row })

		local body = New("Frame", {
			Position = UDim2.new(0, 12, 0, H + 4), Size = UDim2.new(1, -24, 0, BODY), BackgroundTransparency = 1, Parent = row,
		})
		local sv = New("Frame", {
			Size = UDim2.new(1, -30, 1, 0), BackgroundColor3 = Color3.fromHSV(h, 1, 1), BorderSizePixel = 0,
			ClipsDescendants = true, Parent = body,
		}, { Corner(9) })
		New("Frame", {
			Size = UDim2.fromScale(1, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = sv,
		}, { New("UIGradient", { Transparency = NumberSequence.new(0, 1) }) })
		New("Frame", {
			Size = UDim2.fromScale(1, 1), BackgroundColor3 = BLACK, BorderSizePixel = 0, Parent = sv,
		}, { New("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0) }) })
		local cursor = New("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(14, 14), BackgroundTransparency = 1, ZIndex = 5, Parent = sv,
		}, { Corner(999), Stroke(0, 2, WHITE) })
		local svHit = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 6, Parent = sv })

		local hueSeq = {}
		for i = 0, 6 do table.insert(hueSeq, ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(i / 6 % 1 == 0 and (i == 6 and 0.9999 or 0) or i / 6, 1, 1))) end
		local hue = New("Frame", {
			AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, 0, 0, 0), Size = UDim2.new(0, 18, 1, 0),
			BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = body,
		}, { Corner(9), New("UIGradient", { Rotation = 90, Color = ColorSequence.new(hueSeq) }) })
		local hueCursor = New("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.new(1, 4, 0, 6), BackgroundTransparency = 1, Parent = hue,
		}, { Corner(3), Stroke(0, 2, WHITE) })
		local hueHit = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", Parent = hue })

		local obj = {}
		local function paint(silent)
			color = Color3.fromHSV(h, s, v)
			swatch.BackgroundColor3 = color
			sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
			cursor.Position = UDim2.fromScale(s, 1 - v)
			hueCursor.Position = UDim2.fromScale(0.5, h)
			flag(o, color)
			if not silent then fire(o.Callback, color) end
		end
		function obj:Get() return color end
		function obj:Set(c, silent) h, s, v = c:ToHSV() paint(silent) end

		local dragSV, dragHue = false, false
		local function fromSV(p)
			s = math.clamp((p.X - sv.AbsolutePosition.X) / math.max(sv.AbsoluteSize.X, 1), 0, 1)
			v = 1 - math.clamp((p.Y - sv.AbsolutePosition.Y) / math.max(sv.AbsoluteSize.Y, 1), 0, 1)
			paint()
		end
		local function fromHue(p)
			h = math.clamp((p.Y - hue.AbsolutePosition.Y) / math.max(hue.AbsoluteSize.Y, 1), 0, 1)
			paint()
		end
		-- Y of mouse input is inset-adjusted; correct it for raw AbsolutePosition
		local function raw(input)
			local inset = game:GetService("GuiService"):GetGuiInset()
			return Vector2.new(input.Position.X, input.Position.Y + inset.Y)
		end
		svHit.InputBegan:Connect(function(i) if isPress(i) then dragSV = true scroll.ScrollingEnabled = false fromSV(raw(i)) end end)
		hueHit.InputBegan:Connect(function(i) if isPress(i) then dragHue = true scroll.ScrollingEnabled = false fromHue(raw(i)) end end)
		connect(UserInputService.InputChanged, function(i)
			if isMove(i) then
				if dragSV then fromSV(raw(i)) elseif dragHue then fromHue(raw(i)) end
			end
		end)
		connect(UserInputService.InputEnded, function(i)
			if (dragSV or dragHue) and isPress(i) then dragSV, dragHue = false, false scroll.ScrollingEnabled = true end
		end)

		local open = false
		header.MouseButton1Click:Connect(function()
			open = not open
			Tween(row, { Size = UDim2.new(1, 0, 0, open and (H + BODY + 16) or H) }, 0.4, QUINT)
		end)
		paint(true)
		register(o, obj)
		return obj
	end
end

------------------------------------------------------------------ window

function Library:CreateWindow(o)
	o = o or {}
	applyTheme(o.Theme or "Dark")
	if o.Accent then Theme.Accent = o.Accent end
	if o.Accent2 then Theme.Accent2 = o.Accent2 end
	Backdrop.Enabled = o.Acrylic ~= false
	if o.BlurDepth then Backdrop.Depth = o.BlurDepth end

	local Window = { Tabs = {}, Connections = {}, Visible = true, ToggleKey = o.ToggleKey or Enum.KeyCode.RightShift }
	local function connect(signal, fn)
		local c = signal:Connect(fn)
		table.insert(Window.Connections, c)
		return c
	end

	local gui = New("ScreenGui", {
		Name = "LiquidGlass_" .. math.random(100000, 999999), ResetOnSpawn = false, IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999, Parent = GetGuiParent(),
	})
	local screenBlur
	if o.ScreenBlur then screenBlur = New("BlurEffect", { Name = "LiquidGlassBlur", Size = 0, Parent = Lighting }) end

	local RADIUS = 18
	local main = New("CanvasGroup", {
		Name = "Main", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(600, 400), BackgroundColor3 = Theme.Glass, BackgroundTransparency = Theme.GlassT,
		BorderSizePixel = 0, GroupTransparency = 1, Parent = gui,
	}, { Corner(RADIUS) })
	local pop = New("UIScale", { Scale = 0.88, Parent = main })
	Rim(main, 1.4)

	-- soft glass sheen + top specular edge
	local sheen = New("Frame", {
		Name = "Sheen", Size = UDim2.fromScale(1, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 0,
		Active = false, Parent = main,
	}, { Corner(RADIUS) })
	local sheenGrad = New("UIGradient", {
		Rotation = 40, Offset = Vector2.new(-0.35, 0),
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0.86), NumberSequenceKeypoint.new(0.45, 0.965),
			NumberSequenceKeypoint.new(0.7, 1), NumberSequenceKeypoint.new(1, 0.92),
		}),
		Parent = sheen,
	})
	TweenService:Create(sheenGrad, TweenInfo.new(8, SINE, INOUT, -1, true), { Offset = Vector2.new(0.35, 0) }):Play()
	New("Frame", {
		Position = UDim2.new(0, 24, 0, 0), Size = UDim2.new(1, -48, 0, 1), BackgroundColor3 = WHITE,
		BorderSizePixel = 0, ZIndex = 3, Parent = main,
	}, { New("UIGradient", {
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0.35), NumberSequenceKeypoint.new(1, 1),
		}),
	}) })

	-- cursor-following liquid spotlight (PC)
	if not IS_MOBILE and o.Spotlight ~= false then
		local spot = New("CanvasGroup", {
			Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, GroupTransparency = 1, ZIndex = 0, Active = false, Parent = main,
		})
		local orb = New("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(10, 10), BackgroundTransparency = 1, Parent = spot,
		})
		for _, sz in ipairs({ 360, 270, 190, 120, 60 }) do
			New("Frame", {
				AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(sz, sz),
				BackgroundColor3 = WHITE, BackgroundTransparency = 0.975, BorderSizePixel = 0, Parent = orb,
			}, { Corner(999) })
		end
		connect(UserInputService.InputChanged, function(input)
			if input.UserInputType == Enum.UserInputType.MouseMovement then
				local rel = UserInputService:GetMouseLocation() - main.AbsolutePosition
				local sz = main.AbsoluteSize
				local inside = rel.X >= 0 and rel.Y >= 0 and rel.X <= sz.X and rel.Y <= sz.Y
				Tween(spot, { GroupTransparency = inside and 0 or 1 }, 0.35)
				if inside then Tween(orb, { Position = UDim2.fromOffset(rel.X, rel.Y) }, 0.2, QUAD) end
			end
		end)
	end

	-- top bar
	local top = New("Frame", { Name = "TopBar", Size = UDim2.new(1, 0, 0, 48), BackgroundTransparency = 1, Parent = main })
	local titleText = o.Title or "Liquid Glass"
	if o.Subtitle then
		titleText = titleText .. '  <font size="12" color="' .. ToRGB(Theme.SubText) .. '">' .. o.Subtitle .. "</font>"
	end
	Label(top, titleText, {
		Position = UDim2.fromOffset(20, 0), Size = UDim2.new(1, -120, 1, 0), RichText = true,
		Font = Enum.Font.GothamBold, TextSize = 15, TextTruncate = Enum.TextTruncate.AtEnd,
	})
	local function topButton(text, color, xOff)
		local sz = IS_MOBILE and 30 or 24
		local b = New("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, xOff, 0.5, 0), Size = UDim2.fromOffset(sz, sz),
			BackgroundColor3 = color, BackgroundTransparency = 0.5, AutoButtonColor = false, Text = text,
			Font = Enum.Font.GothamBold, TextSize = 15, TextColor3 = WHITE, Parent = top,
		}, { Corner(999), Stroke(0.7, 1) })
		b.MouseEnter:Connect(function() Tween(b, { BackgroundTransparency = 0.05 }, 0.15) end)
		b.MouseLeave:Connect(function() Tween(b, { BackgroundTransparency = 0.5 }, 0.25) end)
		return b
	end
	local closeBtn = topButton("×", Theme.Danger, -16)
	local minBtn = topButton("–", Theme.Warn, IS_MOBILE and -54 or -48)
	New("Frame", {
		Position = UDim2.new(0, 16, 0, 48), Size = UDim2.new(1, -32, 0, 1), BackgroundColor3 = WHITE,
		BackgroundTransparency = 0.8, BorderSizePixel = 0, Parent = main,
	})

	-- sidebar + pages
	local side = New("Frame", {
		Position = UDim2.new(0, 10, 0, 56), Size = UDim2.new(0, 130, 1, -66), BackgroundColor3 = WHITE,
		BackgroundTransparency = Theme.RowT + 0.01, BorderSizePixel = 0, Parent = main,
	}, { Corner(14), Stroke(0.88, 1) })
	local sideScroll = New("ScrollingFrame", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 0,
		AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), Parent = side,
	}, { Pad(6, 6, 6, 6), New("UIListLayout", { Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder }) })
	local pages = New("Frame", {
		Position = UDim2.new(0, 148, 0, 56), Size = UDim2.new(1, -158, 1, -66), BackgroundTransparency = 1, Parent = main,
	})

	-- responsive layout / resize state
	local winW = o.Size and o.Size.X.Offset or 600
	local winH = o.Size and o.Size.Y.Offset or 400
	local function applyLayout(instant)
		local vp = gui.AbsoluteSize
		if vp.X < 10 then vp = Vector2.new(1280, 720) end
		local maxW, maxH = math.floor(vp.X * 0.96), math.floor(vp.Y * 0.92)
		local w = math.clamp(winW, math.min(340, maxW), maxW)
		local h = math.clamp(winH, math.min(240, maxH), maxH)
		local sideW = w < 520 and 96 or 130
		local size = UDim2.fromOffset(w, h)
		if instant then main.Size = size else Tween(main, { Size = size }, 0.3) end
		side.Size = UDim2.new(0, sideW, 1, -66)
		pages.Position = UDim2.new(0, sideW + 18, 0, 56)
		pages.Size = UDim2.new(1, -(sideW + 28), 1, -66)
	end
	applyLayout(true)
	connect(gui:GetPropertyChangedSignal("AbsoluteSize"), function() applyLayout(false) end)

	table.insert(Window.Connections, MakeDraggable(top, main))

	-- resize grip
	local grip = New("TextButton", {
		AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -4, 1, -4), Size = UDim2.fromOffset(IS_MOBILE and 28 or 20, IS_MOBILE and 28 or 20),
		BackgroundTransparency = 1, Text = "", ZIndex = 8, Parent = main,
	})
	for _, p in ipairs({ { 14, 14 }, { 8, 14 }, { 14, 8 } }) do
		New("Frame", {
			Position = UDim2.fromOffset(p[1] + (IS_MOBILE and 8 or 0), p[2] + (IS_MOBILE and 8 or 0)), Size = UDim2.fromOffset(3, 3),
			BackgroundColor3 = WHITE, BackgroundTransparency = 0.45, BorderSizePixel = 0, ZIndex = 8, Parent = grip,
		}, { Corner(2) })
	end
	local resizing, rStart, rW, rH, rPos = false, nil, 0, 0, nil
	grip.InputBegan:Connect(function(input)
		if isPress(input) then
			resizing, rStart, rW, rH, rPos = true, input.Position, winW, winH, main.Position
			-- use the displayed size as the base so there is no jump
			rW, rH = main.AbsoluteSize.X, main.AbsoluteSize.Y
		end
	end)
	connect(UserInputService.InputChanged, function(input)
		if resizing and isMove(input) then
			local d = input.Position - rStart
			local oldW, oldH = winW, winH
			winW, winH = rW + d.X, rH + d.Y
			applyLayout(true)
			local nw, nh = main.AbsoluteSize.X, main.AbsoluteSize.Y
			main.Position = UDim2.new(rPos.X.Scale, rPos.X.Offset + (nw - rW) / 2, rPos.Y.Scale, rPos.Y.Offset + (nh - rH) / 2)
		end
	end)
	connect(UserInputService.InputEnded, function(input) if resizing and isPress(input) then resizing = false end end)

	-- backdrop blur behind the whole window
	local mainBackdrop = Library:_Backdrop(main, RADIUS, function() return main.Visible and main.GroupTransparency < 0.7 end)

	-- visibility
	local token = 0
	function Window:SetVisible(v)
		Window.Visible = v
		token += 1
		local my = token
		if v then
			main.Visible = true
			Tween(main, { GroupTransparency = 0 }, 0.45)
			Tween(pop, { Scale = 1 }, 0.6, EXP)
			if screenBlur then Tween(screenBlur, { Size = o.BlurSize or 12 }, 0.4) end
		else
			Tween(main, { GroupTransparency = 1 }, 0.28)
			Tween(pop, { Scale = 0.9 }, 0.28, QUAD, IN)
			if screenBlur then Tween(screenBlur, { Size = 0 }, 0.3) end
			task.delay(0.3, function() if my == token then main.Visible = false end end)
		end
	end
	function Window:Toggle() Window:SetVisible(not Window.Visible) end

	function Window:Destroy()
		for _, c in ipairs(Window.Connections) do pcall(function() c:Disconnect() end) end
		Window:SetVisible(false)
		task.delay(0.4, function()
			mainBackdrop:Destroy()
			gui:Destroy()
			if screenBlur then screenBlur:Destroy() end
		end)
		for i, w in ipairs(Library.Windows) do if w == Window then table.remove(Library.Windows, i) break end end
	end

	function Window:Notify(n) Library:Notify(n) end

	closeBtn.MouseButton1Click:Connect(function() Window:Destroy() end)
	minBtn.MouseButton1Click:Connect(function()
		Window:SetVisible(false)
		if not IS_MOBILE then
			Library:Notify({ Title = "Hidden", Content = "Press " .. Window.ToggleKey.Name .. " to open again.", Duration = 3 })
		end
	end)
	connect(UserInputService.InputBegan, function(input, gp)
		if not gp and input.KeyCode == Window.ToggleKey then Window:Toggle() end
	end)

	-- floating open button (touch)
	if o.MobileButton ~= false and UserInputService.TouchEnabled then
		local float = New("TextButton", {
			Name = "OpenButton", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 44, 0.3, 0),
			Size = UDim2.fromOffset(52, 52), BackgroundColor3 = Theme.Glass, BackgroundTransparency = Theme.GlassT - 0.12,
			AutoButtonColor = false, Text = "", Parent = gui,
		}, { Corner(999) })
		Rim(float, 1.4)
		for i = 1, 3 do
			New("Frame", {
				AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, (i - 2) * 6),
				Size = UDim2.fromOffset(i == 2 and 14 or 20, 2), BackgroundColor3 = Theme.Text, BorderSizePixel = 0, Parent = float,
			}, { Corner(2) })
		end
		local fb = Library:_Backdrop(float, 26, function() return gui.Parent ~= nil end)
		table.insert(Window.Connections, MakeDraggable(float, float, function() Window:Toggle() end))
		Window.Connections[#Window.Connections + 1] = { Disconnect = function() fb:Destroy() end }
	end

	-------------------------------------------------------------- dialog
	function Window:Dialog(d)
		d = d or {}
		local dim = New("CanvasGroup", {
			Size = UDim2.fromScale(1, 1), BackgroundColor3 = BLACK, BackgroundTransparency = 0.45, GroupTransparency = 1,
			ZIndex = 100, Parent = main,
		}, { Corner(RADIUS) })
		local blocker = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", Parent = dim })
		local card = New("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
			Size = UDim2.new(0, math.min(320, main.AbsoluteSize.X - 40), 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
			BackgroundColor3 = Theme.Glass, BackgroundTransparency = 0.08, BorderSizePixel = 0, Parent = dim,
		}, {
			Corner(16), Pad(18, 16, 18, 16),
			New("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder }),
		})
		Rim(card, 1.3)
		local sc = New("UIScale", { Scale = 0.9, Parent = card })
		Label(card, d.Title or "Dialog", { LayoutOrder = 1, Size = UDim2.new(1, 0, 0, 20), Font = Enum.Font.GothamBold, TextSize = 16 })
		if d.Content then
			Label(card, d.Content, {
				LayoutOrder = 2, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
				TextColor3 = Theme.SubText, TextYAlignment = Enum.TextYAlignment.Top,
			})
		end
		local btnRow = New("Frame", { LayoutOrder = 3, Size = UDim2.new(1, 0, 0, 38), BackgroundTransparency = 1, Parent = card }, {
			New("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }),
		})
		local function close()
			Tween(dim, { GroupTransparency = 1 }, 0.25)
			Tween(sc, { Scale = 0.92 }, 0.25, QUAD, IN)
			task.delay(0.28, function() dim:Destroy() end)
		end
		local buttons = d.Buttons or { { Name = "OK", Primary = true } }
		local n = #buttons
		for i, b in ipairs(buttons) do
			local btn = New("TextButton", {
				LayoutOrder = i, Size = UDim2.new(1 / n, -(8 * (n - 1)) / n, 1, 0),
				BackgroundColor3 = b.Primary and Theme.Accent or WHITE, BackgroundTransparency = b.Primary and 0.1 or 0.88,
				AutoButtonColor = false, Text = b.Name or "OK", Font = Enum.Font.GothamBold, TextSize = TEXT,
				TextColor3 = b.Primary and WHITE or Theme.Text, Parent = btnRow,
			}, { Corner(11), Stroke(0.8, 1) })
			btn.MouseEnter:Connect(function() Tween(btn, { BackgroundTransparency = b.Primary and 0 or 0.8 }, 0.15) end)
			btn.MouseLeave:Connect(function() Tween(btn, { BackgroundTransparency = b.Primary and 0.1 or 0.88 }, 0.2) end)
			btn.MouseButton1Click:Connect(function() fire(b.Callback) close() end)
		end
		Tween(dim, { GroupTransparency = 0 }, 0.3)
		Tween(sc, { Scale = 1 }, 0.5, EXP)
		return { Close = close }
	end

	-------------------------------------------------------------- tabs
	function Window:CreateTab(name, icon)
		local tab = { Name = name or "Tab" }

		local btn = New("TextButton", {
			LayoutOrder = #Window.Tabs + 1, Size = UDim2.new(1, 0, 0, IS_MOBILE and 40 or 36), BackgroundColor3 = WHITE,
			BackgroundTransparency = 1, AutoButtonColor = false, Text = "", Parent = sideScroll,
		}, { Corner(11) })
		local bar = New("Frame", {
			AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 4, 0.5, 0), Size = UDim2.fromOffset(3, 0),
			BackgroundColor3 = Theme.Accent, BorderSizePixel = 0, Parent = btn,
		}, { Corner(999) })
		local textX = 14
		local ico
		if icon then
			ico = New("ImageLabel", {
				AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 12, 0.5, 0), Size = UDim2.fromOffset(16, 16),
				BackgroundTransparency = 1, Image = icon, ImageColor3 = Theme.SubText, Parent = btn,
			})
			textX = 34
		end
		local lbl = Label(btn, tab.Name, {
			Position = UDim2.fromOffset(textX, 0), Size = UDim2.new(1, -(textX + 6), 1, 0), TextColor3 = Theme.SubText,
			TextTruncate = Enum.TextTruncate.AtEnd,
		})

		local page = New("CanvasGroup", {
			Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, GroupTransparency = 1, Visible = false, Parent = pages,
		})
		local scroll = New("ScrollingFrame", {
			Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
			ScrollBarThickness = IS_MOBILE and 4 or 3, ScrollBarImageColor3 = WHITE, ScrollBarImageTransparency = 0.6,
			AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.Y,
			Parent = page,
		}, { Pad(2, 2, 8, 10), New("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }) })

		function tab:_select()
			page.Visible = true
			page.GroupTransparency = 1
			page.Position = UDim2.fromOffset(0, 14)
			Tween(page, { GroupTransparency = 0, Position = UDim2.fromOffset(0, 0) }, 0.5, EXP)
			Tween(btn, { BackgroundTransparency = 0.86 }, 0.3)
			Tween(lbl, { TextColor3 = Theme.Text }, 0.3)
			if ico then Tween(ico, { ImageColor3 = Theme.Accent }, 0.3) end
			Tween(bar, { Size = UDim2.fromOffset(3, 16) }, 0.4, BACK)
		end
		function tab:_deselect()
			Tween(page, { GroupTransparency = 1 }, 0.15)
			Tween(btn, { BackgroundTransparency = 1 }, 0.3)
			Tween(lbl, { TextColor3 = Theme.SubText }, 0.3)
			if ico then Tween(ico, { ImageColor3 = Theme.SubText }, 0.3) end
			Tween(bar, { Size = UDim2.fromOffset(3, 0) }, 0.2)
			task.delay(0.16, function() if Window.Current ~= tab then page.Visible = false end end)
		end
		function tab:Select()
			if Window.Current == tab then return end
			local prev = Window.Current
			Window.Current = tab
			if prev then prev:_deselect() end
			tab:_select()
		end

		btn.MouseButton1Click:Connect(function() tab:Select() end)
		if not IS_MOBILE then
			btn.MouseEnter:Connect(function() if Window.Current ~= tab then Tween(btn, { BackgroundTransparency = 0.93 }, 0.15) end end)
			btn.MouseLeave:Connect(function() if Window.Current ~= tab then Tween(btn, { BackgroundTransparency = 1 }, 0.25) end end)
		end

		BuildElements(tab, scroll, scroll, connect)
		table.insert(Window.Tabs, tab)
		if #Window.Tabs == 1 then tab:Select() end
		return tab
	end

	-- ready-made config manager tab
	function Window:CreateConfigTab(name, icon)
		local tab = Window:CreateTab(name or "Config", icon)
		local cfgName = "default"
		tab:AddSection("Config")
		tab:AddTextBox({
			Name = "Config name", Default = "default", Flag = "__cfgname",
			Callback = function(t) cfgName = t ~= "" and t or "default" end,
		})
		local dd = tab:AddDropdown({
			Name = "Saved configs", Options = Library:GetConfigs(), Flag = "__cfglist",
			Callback = function(v) if v then cfgName = v end end,
		})
		tab:AddButton({
			Name = "Save", Description = "Writes every toggle, slider and color to a file",
			Callback = function()
				local ok = Library:SaveConfig(cfgName)
				Library:Notify({ Title = ok and "Saved" or "Save failed", Content = ok and cfgName or "writefile is not available", Type = ok and "Success" or "Error" })
				dd:Refresh(Library:GetConfigs(), true)
			end,
		})
		tab:AddButton({
			Name = "Load",
			Callback = function()
				local ok = Library:LoadConfig(cfgName)
				Library:Notify({ Title = ok and "Loaded" or "Load failed", Content = cfgName, Type = ok and "Success" or "Error" })
			end,
		})
		tab:AddButton({ Name = "Refresh list", Callback = function() dd:Refresh(Library:GetConfigs(), true) end })
		-- keep the config UI itself out of saved files
		Library.Setters["__cfgname"], Library.Setters["__cfglist"] = nil, nil
		return tab
	end

	table.insert(Library.Windows, Window)
	Window:SetVisible(true)
	return Window
end

function Library:DestroyAll()
	for i = #Library.Windows, 1, -1 do Library.Windows[i]:Destroy() end
end

return Library
