local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local Lighting = game:GetService("Lighting")
local TextService = game:GetService("TextService")

local env = (getgenv and getgenv()) or _G
if env.__SOLSTICE_GUI and env.__SOLSTICE_GUI.Destroy then
	pcall(function()
		env.__SOLSTICE_GUI:Destroy()
	end)
end

local TOUCH = UIS.TouchEnabled and not UIS.KeyboardEnabled
local ROW = TOUCH and 34 or 30
local HEAD = TOUCH and 38 or 34
local TS = 14
local FONT = Enum.Font.GothamMedium
local FONTB = Enum.Font.GothamBold

local C = {
	Dark = Color3.fromRGB(24, 24, 24),
	Row = Color3.fromRGB(40, 40, 40),
	Set = Color3.fromRGB(30, 30, 30),
	Enum = Color3.fromRGB(20, 20, 20),
	Text = Color3.fromRGB(255, 255, 255),
	Dim = Color3.fromRGB(180, 180, 180),
	Val = Color3.fromRGB(170, 170, 170),
	Box = Color3.fromRGB(15, 15, 15),
	Track = Color3.fromRGB(52, 52, 52)
}

local THEMES = {
	Trans = {Color3.fromRGB(91, 206, 250), Color3.fromRGB(245, 169, 184), Color3.fromRGB(255, 255, 255), Color3.fromRGB(245, 169, 184)},
	Bubblegum = {Color3.fromRGB(255, 99, 202), Color3.fromRGB(255, 195, 195), Color3.fromRGB(146, 245, 255), Color3.fromRGB(249, 255, 148), Color3.fromRGB(135, 255, 176)},
	Watermelon = {Color3.fromRGB(255, 70, 70), Color3.fromRGB(139, 0, 0), Color3.fromRGB(144, 238, 144), Color3.fromRGB(34, 139, 34), Color3.fromRGB(204, 255, 204)},
	Sunset = {Color3.fromRGB(213, 32, 0), Color3.fromRGB(239, 118, 39), Color3.fromRGB(255, 154, 86), Color3.fromRGB(255, 255, 255), Color3.fromRGB(209, 98, 164), Color3.fromRGB(181, 86, 144)},
	Poison = {Color3.fromRGB(115, 222, 70), Color3.fromRGB(67, 201, 89), Color3.fromRGB(41, 230, 94), Color3.fromRGB(12, 210, 83), Color3.fromRGB(87, 211, 72), Color3.fromRGB(57, 210, 124)}
}
local THEME_KEYS = {"Trans", "Rainbow", "Bubblegum", "Watermelon", "Sunset", "Poison", "Custom"}
local THEME_LABELS = {"蓝粉", "彩虹", "泡泡糖", "西瓜", "日落", "毒液", "自定义"}
local THEME_BY_LABEL = {}
for i, k in THEME_KEYS do
	THEME_BY_LABEL[THEME_LABELS[i]] = k
end
local THEME_TO_LABEL = {}
for i, k in THEME_KEYS do
	THEME_TO_LABEL[k] = THEME_LABELS[i]
end

local function new(class, props, parent)
	local o = Instance.new(class)
	for k, v in props do
		o[k] = v
	end
	if parent then
		o.Parent = parent
	end
	return o
end

local function corner(obj, r)
	return new("UICorner", {CornerRadius = UDim.new(0, r)}, obj)
end

local function frame(parent, props)
	local p = {BorderSizePixel = 0, BackgroundColor3 = C.Set}
	for k, v in props do
		p[k] = v
	end
	return new("Frame", p, parent)
end

local function button(parent, props)
	local p = {BorderSizePixel = 0, BackgroundColor3 = C.Set, AutoButtonColor = false, Text = "", Active = true}
	for k, v in props do
		p[k] = v
	end
	return new("TextButton", p, parent)
end

local function label(parent, text, props)
	local p = {
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = FONT,
		TextSize = TS,
		TextColor3 = C.Text,
		Text = text,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Center,
		TextTruncate = Enum.TextTruncate.AtEnd,
		Size = UDim2.fromScale(1, 1)
	}
	for k, v in props or {} do
		p[k] = v
	end
	return new("TextLabel", p, parent)
end

local function list(parent, pad, horizontal)
	return new("UIListLayout", {
		Padding = UDim.new(0, pad or 0),
		SortOrder = Enum.SortOrder.LayoutOrder,
		FillDirection = horizontal and Enum.FillDirection.Horizontal or Enum.FillDirection.Vertical
	}, parent)
end

local function padding(parent, l, r, t, b)
	return new("UIPadding", {
		PaddingLeft = UDim.new(0, l or 0),
		PaddingRight = UDim.new(0, r or 0),
		PaddingTop = UDim.new(0, t or 0),
		PaddingBottom = UDim.new(0, b or 0)
	}, parent)
end

local function numSeq(points)
	local k = {}
	for i, p in points do
		k[i] = NumberSequenceKeypoint.new(p[1], p[2])
	end
	return NumberSequence.new(k)
end

local function clamp(v, a, b)
	return math.max(a, math.min(b, v))
end

local function tween(obj, dur, goal, style, dir)
	local t = TweenService:Create(obj, TweenInfo.new(dur, style or Enum.EasingStyle.Quad, dir or Enum.EasingDirection.Out), goal)
	t:Play()
	return t
end

local function isPress(input)
	return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

local function textWidth(text, size)
	local ok, v = pcall(function()
		return TextService:GetTextSize(text, size or TS, FONT, Vector2.new(10000, 100)).X
	end)
	if ok and type(v) == "number" then
		return v
	end
	return #text * (size or TS) * 0.55
end

local function fmt(v, step)
	if step and step >= 1 then
		return string.format("%d", math.floor(v + 0.5))
	end
	local s = string.format("%.2f", v)
	s = string.gsub(s, "0+$", "")
	s = string.gsub(s, "%.$", "")
	return s
end

local function toRGB(c)
	return {c.R, c.G, c.B}
end

local function fromRGB(t)
	return Color3.new(t[1] or 1, t[2] or 1, t[3] or 1)
end

local function randName()
	local s = ""
	for _ = 1, 10 do
		s = s .. string.char(math.random(97, 122))
	end
	return s
end

local function protect(gui)
	local parent
	pcall(function()
		if syn and syn.protect_gui then
			syn.protect_gui(gui)
		end
	end)
	pcall(function()
		if gethui then
			parent = gethui()
		end
	end)
	if not parent then
		pcall(function()
			parent = game:GetService("CoreGui")
		end)
	end
	if not parent then
		local lp = Players.LocalPlayer
		parent = lp and lp:FindFirstChildOfClass("PlayerGui")
	end
	gui.Parent = parent
end

local Solstice = {}
Solstice.__index = Solstice
local Category = {}
Category.__index = Category
local Module = {}
Module.__index = Module
local Setting = {}
Setting.__index = Setting

local Workspace = game:GetService("Workspace")

local function expander(gui, clip, inner)
	local ex = {Open = false, Token = 0}
	function ex.Set(v, instant)
		v = v and true or false
		if v == ex.Open then
			return
		end
		ex.Open = v
		ex.Token = ex.Token + 1
		local my = ex.Token
		local sc = math.max(gui.Scaler.Scale, 0.05)
		if instant or not gui.Opened then
			clip.Visible = v
			clip.AutomaticSize = v and Enum.AutomaticSize.Y or Enum.AutomaticSize.None
			clip.Size = UDim2.new(1, 0, 0, 0)
			return
		end
		if v then
			clip.Visible = true
			clip.AutomaticSize = Enum.AutomaticSize.None
			clip.Size = UDim2.new(1, 0, 0, 0)
			task.spawn(function()
				task.wait()
				if my ~= ex.Token then
					return
				end
				local h = inner.AbsoluteSize.Y / sc
				tween(clip, 0.2, {Size = UDim2.new(1, 0, 0, h)})
				task.delay(0.24, function()
					if my == ex.Token and ex.Open then
						clip.AutomaticSize = Enum.AutomaticSize.Y
						clip.Size = UDim2.new(1, 0, 0, 0)
					end
				end)
			end)
		else
			local h = clip.AbsoluteSize.Y / sc
			clip.AutomaticSize = Enum.AutomaticSize.None
			clip.Size = UDim2.new(1, 0, 0, h)
			tween(clip, 0.18, {Size = UDim2.new(1, 0, 0, 0)})
			task.delay(0.22, function()
				if my == ex.Token and not ex.Open then
					clip.Visible = false
				end
			end)
		end
	end
	return ex
end

function Solstice.new(opts)
	opts = opts or {}
	local self = setmetatable({}, Solstice)
	self.Name = opts.Name or "Solstice"
	self.Categories = {}
	self.Opened = false
	self.Folder = opts.Folder or "Solstice"
	self.ToggleKey = opts.ToggleKey or Enum.KeyCode.RightShift
	self.OpenGesture = opts.OpenGesture
	if self.OpenGesture == nil then
		self.OpenGesture = TOUCH
	end
	self.CloseOnTapOutside = opts.CloseOnTapOutside ~= false
	self.Notifications = opts.Notifications or false
	self.Lowercase = opts.Lowercase or false
	self.NoInterface = opts.NoInterface or false
	self.Style = {
		Theme = opts.Theme or "Sunset",
		Speed = opts.ColorSpeed or 3,
		Saturation = opts.Saturation or 0.8,
		Animation = opts.Animation or "Bounce",
		Blur = opts.Blur or 7,
		Scale = opts.Scale or 1,
		CustomCount = 2,
		Custom = {
			Color3.fromRGB(255, 80, 80), Color3.fromRGB(255, 190, 70), Color3.fromRGB(120, 230, 120),
			Color3.fromRGB(80, 200, 255), Color3.fromRGB(140, 110, 255), Color3.fromRGB(255, 110, 220)
		}
	}
	self.Flags = {}
	self.Mem = {}
	self._themed = {}
	self._names = {}
	self._conns = {}
	self._taps = {}
	self._tipToken = 0
	self._acc = 0

	local gui = new("ScreenGui", {
		Name = randName(),
		ResetOnSpawn = false,
		IgnoreGuiInset = true,
		DisplayOrder = 1000,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
		Enabled = false
	})
	protect(gui)
	self.ScreenGui = gui

	local hud = new("ScreenGui", {
		Name = randName(),
		ResetOnSpawn = false,
		IgnoreGuiInset = true,
		DisplayOrder = 1001,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	})
	protect(hud)
	self.HudGui = hud

	self.Dim = button(gui, {
		Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 1,
		Modal = true,
		ZIndex = 1,
		Name = "Dim"
	})
	self.Dim.MouseButton1Click:Connect(function()
		if self.CloseOnTapOutside then
			self:Close()
		end
	end)

	self.Glow = frame(gui, {
		AnchorPoint = Vector2.new(0, 1),
		Position = UDim2.fromScale(0, 1),
		Size = UDim2.new(1, 0, 0.34, 0),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BackgroundTransparency = 1,
		ZIndex = 2,
		Active = false
	})
	self.GlowGrad = new("UIGradient", {Rotation = 90, Transparency = numSeq({{0, 1}, {1, 0.55}})}, self.Glow)

	self.Root = frame(gui, {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		ZIndex = 3,
		Visible = false,
		Active = false,
		Name = "Root"
	})
	self.Scaler = new("UIScale", {Scale = 1}, self.Root)

	self.PickerHost = frame(gui, {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ZIndex = 30, Active = false, Visible = false})

	self.Tip = frame(gui, {BackgroundColor3 = C.Enum, Size = UDim2.fromOffset(10, 22), Visible = false, ZIndex = 60, Active = false})
	corner(self.Tip, 4)
	self.TipLabel = label(self.Tip, "", {TextSize = TS - 2, TextXAlignment = Enum.TextXAlignment.Center, TextTruncate = Enum.TextTruncate.None})

	self.NotifyHost = frame(hud, {
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, -12, 1, -12),
		Size = UDim2.new(0, 240, 1, -24),
		BackgroundTransparency = 1,
		Active = false
	})
	local nl = list(self.NotifyHost, 6)
	nl.VerticalAlignment = Enum.VerticalAlignment.Bottom
	nl.HorizontalAlignment = Enum.HorizontalAlignment.Right

	self:_bindInput()
	self:Layout(true)
	env.__SOLSTICE_GUI = self
	return self
end

function Solstice:_viewport()
	local v
	pcall(function()
		v = Workspace.CurrentCamera.ViewportSize
	end)
	if not v or v.X <= 0 then
		v = Vector2.new(800, 600)
	end
	return v
end

function Solstice:Themed(index)
	local s = self.Style
	local ms = os.clock() * 1000
	local cycle = 10000 / math.max(s.Speed, 0.05)
	if s.Theme == "Rainbow" then
		return Color3.fromHSV(((ms + index) % cycle) / cycle, s.Saturation, 1)
	end
	local colors
	if s.Theme == "Custom" then
		colors = {}
		for i = 1, s.CustomCount do
			colors[i] = s.Custom[i]
		end
	else
		colors = THEMES[s.Theme]
	end
	if not colors or #colors == 0 then
		return Color3.new(1, 1, 1)
	end
	local angle = (ms + index) % cycle
	local seg = cycle / #colors
	local si = math.floor(angle / seg)
	local f = angle / seg - si
	local a = colors[si + 1] or colors[1]
	local b = colors[(si + 1) % #colors + 1]
	return a:Lerp(b, f)
end

function Solstice:_reg(inst, kind, prop, check, grad)
	local e = {Inst = inst, Kind = kind, Prop = prop, Check = check, Grad = grad}
	table.insert(self._themed, e)
	if kind == "grad" then
		grad.Color = ColorSequence.new(self:Themed(0), self:Themed(200))
	else
		inst[prop] = self:Themed(0)
	end
	return e
end

function Solstice:_tick()
	local list_ = self._themed
	for i = #list_, 1, -1 do
		local e = list_[i]
		local inst = e.Inst
		if inst.Parent == nil then
			table.remove(list_, i)
		elseif not e.Check or e.Check() then
			local y = inst.AbsolutePosition.Y
			if e.Kind == "grad" then
				local w = inst.AbsoluteSize.X
				e.Grad.Color = ColorSequence.new(self:Themed(y * 2), self:Themed(y * 2 + w))
			else
				inst[e.Prop] = self:Themed(y * 2)
			end
		end
	end
	self.GlowGrad.Color = ColorSequence.new(self:Themed(0))
end

function Solstice:_startTick()
	if self._hb then
		return
	end
	self._acc = 0
	self._hb = RunService.Heartbeat:Connect(function(dt)
		self._acc = self._acc + dt
		if self._acc >= 1 / 30 then
			self._acc = 0
			self:_tick()
		end
	end)
end

function Solstice:_stopTick()
	if self._hb then
		self._hb:Disconnect()
		self._hb = nil
	end
end

function Solstice:_text(lbl, text)
	lbl.Text = self.Lowercase and string.lower(text) or text
	table.insert(self._names, {Label = lbl, Text = text})
end

function Solstice:SetLowercase(on)
	self.Lowercase = on and true or false
	for i = #self._names, 1, -1 do
		local e = self._names[i]
		if e.Label.Parent == nil then
			table.remove(self._names, i)
		else
			e.Label.Text = self.Lowercase and string.lower(e.Text) or e.Text
		end
	end
end

function Solstice:_changed()
	if self.AutoSaveName then
		self._saveToken = (self._saveToken or 0) + 1
		local my = self._saveToken
		task.delay(1.2, function()
			if my == self._saveToken then
				self:Save(self.AutoSaveName)
			end
		end)
	end
end

function Solstice:_resizeAll()
	for _, cat in self.Categories do
		cat:_resize()
	end
end

function Solstice:Layout(reset)
	local vp = self:_viewport()
	local sc = self.Style.Scale
	local LW, LH = vp.X / sc, vp.Y / sc
	self.LW, self.LH = LW, LH
	self.Root.Size = UDim2.fromOffset(LW, LH)
	local n = #self.Categories
	if n == 0 then
		return
	end
	local gap = 8
	local margin = 10
	local want = TOUCH and 150 or 190
	local minW = 124
	local fit = math.floor((LW - margin * 2 - (n - 1) * gap) / n)
	local perRow, W
	if fit >= minW then
		perRow = n
		W = math.min(want, fit)
	else
		perRow = math.max(1, math.floor((LW - margin * 2 + gap) / (minW + gap)))
		W = math.min(want, math.floor((LW - margin * 2 - (perRow - 1) * gap) / perRow))
	end
	local rows = math.ceil(n / perRow)
	local top = TOUCH and 14 or 26
	local rowH = rows > 1 and math.floor((LH - top - margin - rows * (HEAD + gap)) / rows) or 0
	for i, cat in self.Categories do
		local r = math.floor((i - 1) / perRow)
		local c = (i - 1) % perRow
		local cnt = math.min(perRow, n - r * perRow)
		local x0 = (LW - (cnt * W + (cnt - 1) * gap)) / 2
		cat.W = W
		if reset or not cat.Moved then
			cat.X = math.floor(x0 + c * (W + gap))
			cat.Y = top + r * (HEAD + rowH + gap)
			cat.Moved = false
		end
		cat.X = clamp(cat.X, 0, math.max(0, LW - W))
		cat.Y = clamp(cat.Y, 0, math.max(0, LH - HEAD))
		cat.Frame.Position = UDim2.fromOffset(cat.X, cat.Y)
		cat:_resize()
	end
end

function Solstice:_setBlur(size)
	if not self.BlurFx then
		local ok, fx = pcall(function()
			local b = Instance.new("BlurEffect")
			b.Name = randName()
			b.Size = 0
			b.Parent = Lighting
			return b
		end)
		if ok then
			self.BlurFx = fx
		end
	end
	if self.BlurFx then
		tween(self.BlurFx, 0.35, {Size = size})
	end
end

function Solstice:Open()
	if self.Opened then
		return
	end
	self.Opened = true
	self._token = (self._token or 0) + 1
	self:_ensureInterface()
	self:Layout(false)
	local st = self.Style
	self.ScreenGui.Enabled = true
	self.Root.Visible = true
	self.Scaler.Scale = 0.01
	local bounce = st.Animation == "Bounce"
	tween(self.Scaler, bounce and 0.65 or 0.4, {Scale = st.Scale}, bounce and Enum.EasingStyle.Elastic or Enum.EasingStyle.Exponential, Enum.EasingDirection.Out)
	tween(self.Dim, 0.3, {BackgroundTransparency = 0.62})
	tween(self.Glow, 0.4, {BackgroundTransparency = 0})
	self:_setBlur(st.Blur)
	self:_startTick()
	self:_tick()
	local my = self._token
	task.delay(0.75, function()
		if self.Opened and my == self._token then
			self:_resizeAll()
		end
	end)
end

function Solstice:Close()
	if not self.Opened then
		return
	end
	self.Opened = false
	self._token = (self._token or 0) + 1
	local my = self._token
	local bounce = self.Style.Animation == "Bounce"
	self:HideTip(0)
	self:ClosePicker()
	tween(self.Scaler, bounce and 0.25 or 0.2, {Scale = 0.01}, bounce and Enum.EasingStyle.Back or Enum.EasingStyle.Exponential, Enum.EasingDirection.In)
	tween(self.Dim, 0.25, {BackgroundTransparency = 1})
	tween(self.Glow, 0.25, {BackgroundTransparency = 1})
	if self.BlurFx then
		tween(self.BlurFx, 0.25, {Size = 0})
	end
	task.delay(0.3, function()
		if not self.Opened and my == self._token then
			self.Root.Visible = false
			self.ScreenGui.Enabled = false
			self:_stopTick()
		end
	end)
	self:Save(self.AutoSaveName, true)
end

function Solstice:Toggle()
	if self.Opened then
		self:Close()
	else
		self:Open()
	end
end

function Solstice:SetTheme(key)
	if key ~= "Rainbow" and key ~= "Custom" and not THEMES[key] then
		return
	end
	self.Style.Theme = key
	self:_tick()
end

function Solstice:ShowTip(text, pos)
	if not text or text == "" then
		return
	end
	self._tipToken = self._tipToken + 1
	local w = textWidth(text, TS - 2) + 16
	local vp = self:_viewport()
	self.Tip.Size = UDim2.fromOffset(w, 22)
	self.Tip.Position = UDim2.fromOffset(clamp(pos.X + 10, 4, math.max(4, vp.X - w - 4)), clamp(pos.Y - 36, 4, math.max(4, vp.Y - 28)))
	self.TipLabel.Text = text
	self.Tip.Visible = true
end

function Solstice:HideTip(delay)
	self._tipToken = self._tipToken + 1
	local my = self._tipToken
	if not delay or delay <= 0 then
		self.Tip.Visible = false
		return
	end
	task.delay(delay, function()
		if my == self._tipToken then
			self.Tip.Visible = false
		end
	end)
end

function Solstice:_tipOn(obj, getText)
	obj.MouseEnter:Connect(function()
		local ok, p = pcall(function()
			return UIS:GetMouseLocation()
		end)
		if ok and p then
			self:ShowTip(getText(), p)
		end
	end)
	obj.MouseMoved:Connect(function(x, y)
		if self.Tip.Visible and x then
			self:ShowTip(getText(), Vector2.new(x, y))
		end
	end)
	obj.MouseLeave:Connect(function()
		self:HideTip(0)
	end)
	obj.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch then
			self:ShowTip(getText(), Vector2.new(input.Position.X, input.Position.Y))
		end
	end)
	obj.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch then
			self:HideTip(1.2)
		end
	end)
end

function Solstice:_drag(input, onMove, onEnd)
	if self._dragging then
		return
	end
	self._dragging = true
	local start = Vector2.new(input.Position.X, input.Position.Y)
	local moved = false
	local c1, c2
	local function finish()
		if c1 then
			c1:Disconnect()
		end
		if c2 then
			c2:Disconnect()
		end
		self._dragging = false
		if onEnd then
			onEnd(moved)
		end
	end
	c1 = UIS.InputChanged:Connect(function(i)
		if i == input or i.UserInputType == Enum.UserInputType.MouseMovement then
			local p = Vector2.new(i.Position.X, i.Position.Y)
			if i == input or input.UserInputType == Enum.UserInputType.MouseButton1 then
				local d = p - start
				if not moved and d.Magnitude > 6 then
					moved = true
				end
				onMove(p, d, moved)
			end
		end
	end)
	c2 = UIS.InputEnded:Connect(function(i)
		if i == input or (input.UserInputType == Enum.UserInputType.MouseButton1 and i.UserInputType == Enum.UserInputType.MouseButton1) then
			finish()
		end
	end)
end

function Solstice:Notify(o)
	if type(o) == "string" then
		o = {Content = o}
	end
	o = o or {}
	local dur = o.Duration or 2.5
	local host = self.NotifyHost
	local kids = host:GetChildren()
	local count = 0
	for _, k in kids do
		if k:IsA("Frame") then
			count = count + 1
		end
	end
	if count >= 5 then
		for _, k in kids do
			if k:IsA("Frame") then
				k:Destroy()
				break
			end
		end
	end
	local holder = frame(host, {Size = UDim2.new(1, 0, 0, 0), BackgroundTransparency = 1, Active = false, ClipsDescendants = false})
	local body = frame(holder, {BackgroundColor3 = C.Enum, Size = UDim2.new(1, 0, 1, 0), Position = UDim2.new(1.15, 0, 0, 0), ZIndex = 2})
	corner(body, 6)
	local bar = frame(body, {Size = UDim2.new(0, 3, 1, -12), Position = UDim2.fromOffset(6, 6), BackgroundColor3 = self:Themed(0)})
	corner(bar, 2)
	label(body, o.Title or self.Name, {
		Position = UDim2.fromOffset(18, 5),
		Size = UDim2.new(1, -26, 0, 18),
		Font = FONTB,
		TextSize = TS
	})
	label(body, o.Content or "", {
		Position = UDim2.fromOffset(18, 23),
		Size = UDim2.new(1, -26, 0, 16),
		TextSize = TS - 2,
		TextColor3 = C.Val
	})
	local prog = frame(body, {
		Position = UDim2.new(0, 0, 1, -2),
		Size = UDim2.new(1, 0, 0, 2),
		BackgroundColor3 = self:Themed(300),
		ZIndex = 3
	})
	tween(holder, 0.2, {Size = UDim2.new(1, 0, 0, 44)})
	tween(body, 0.3, {Position = UDim2.new(0, 0, 0, 0)}, Enum.EasingStyle.Back)
	tween(prog, dur, {Size = UDim2.new(0, 0, 0, 2)}, Enum.EasingStyle.Linear)
	task.delay(dur, function()
		if holder.Parent == nil then
			return
		end
		tween(body, 0.25, {Position = UDim2.new(1.15, 0, 0, 0)}, Enum.EasingStyle.Back, Enum.EasingDirection.In)
		task.delay(0.15, function()
			if holder.Parent then
				tween(holder, 0.15, {Size = UDim2.new(1, 0, 0, 0)})
			end
		end)
		task.delay(0.35, function()
			holder:Destroy()
		end)
	end)
end

function Solstice:_bindInput()
	local function add(c)
		table.insert(self._conns, c)
	end
	add(UIS.InputBegan:Connect(function(input, gp)
		local kind = input.UserInputType
		if kind == Enum.UserInputType.Keyboard then
			if self.Binding then
				local cb = self.Binding
				self.Binding = nil
				local code = input.KeyCode
				if code == Enum.KeyCode.Escape then
					code = nil
				end
				cb(code)
				return
			end
			local typing = false
			pcall(function()
				typing = UIS:GetFocusedTextBox() ~= nil
			end)
			if typing then
				return
			end
			if input.KeyCode == self.ToggleKey then
				self:Toggle()
				return
			end
			if self.Opened then
				if input.KeyCode == Enum.KeyCode.Escape then
					self:Close()
				end
				return
			end
			if not gp then
				for _, cat in self.Categories do
					for _, mod in cat.Modules do
						if mod.Key and mod.Key == input.KeyCode and mod.Toggleable then
							mod:Toggle()
						end
					end
				end
			end
		elseif self.OpenGesture and not self.Opened and not gp and (kind == Enum.UserInputType.Touch or kind == Enum.UserInputType.MouseButton1) then
			local vp = self:_viewport()
			local p = input.Position
			if math.abs(p.X - vp.X / 2) < 70 and p.Y < 90 then
				local now = os.clock()
				local taps = self._taps
				table.insert(taps, now)
				while #taps > 0 and now - taps[1] > 1.2 do
					table.remove(taps, 1)
				end
				if #taps >= 3 then
					self._taps = {}
					self:Open()
				end
			end
		end
	end))
	pcall(function()
		local cam = Workspace.CurrentCamera
		add(cam:GetPropertyChangedSignal("ViewportSize"):Connect(function()
			self:Layout(true)
		end))
	end)
end

function Solstice:Destroy()
	for _, c in self._conns do
		c:Disconnect()
	end
	self._conns = {}
	self:_stopTick()
	if self.BlurFx then
		self.BlurFx:Destroy()
	end
	self.ScreenGui:Destroy()
	self.HudGui:Destroy()
	if env.__SOLSTICE_GUI == self then
		env.__SOLSTICE_GUI = nil
	end
end

local function rowInput(obj, o)
	obj.InputBegan:Connect(function(input)
		local t = input.UserInputType
		if t == Enum.UserInputType.MouseButton2 then
			if o.Alt then
				o.Alt()
			end
		elseif t == Enum.UserInputType.MouseButton3 then
			if o.Mid then
				o.Mid()
			end
		elseif isPress(input) then
			local start = Vector2.new(input.Position.X, input.Position.Y)
			local state = {fired = false, done = false}
			if o.Long then
				task.delay(0.4, function()
					if state.done or state.fired then
						return
					end
					local p = input.Position
					if (Vector2.new(p.X, p.Y) - start).Magnitude < 8 then
						state.fired = true
						o.Long()
					end
				end)
			end
			local conn
			conn = input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					conn:Disconnect()
					state.done = true
					if not state.fired and o.Tap then
						local p = input.Position
						if (Vector2.new(p.X, p.Y) - start).Magnitude < 10 then
							o.Tap(input)
						end
					end
				end
			end)
		end
	end)
end

function Solstice:Category(name, opts)
	opts = opts or {}
	local g = self
	local cat = setmetatable({Gui = g, Name = name, Modules = {}, Collapsed = false, X = 0, Y = 0, W = 150, Moved = false}, Category)
	cat.Frame = frame(g.Root, {Size = UDim2.fromOffset(150, HEAD), BackgroundTransparency = 1, Active = false, Name = name})
	cat.Header = button(cat.Frame, {Size = UDim2.new(1, 0, 0, HEAD), BackgroundColor3 = C.Dark, ZIndex = 3})
	corner(cat.Header, 12)
	cat.HeadFill = frame(cat.Frame, {Position = UDim2.fromOffset(0, HEAD - 12), Size = UDim2.new(1, 0, 0, 12), BackgroundColor3 = C.Dark, ZIndex = 2, Active = false})
	if opts.Icon then
		label(cat.Header, opts.Icon, {Position = UDim2.fromOffset(12, 0), Size = UDim2.fromOffset(22, HEAD), TextSize = TS + 4, ZIndex = 4, TextXAlignment = Enum.TextXAlignment.Center})
	end
	local title = label(cat.Header, "", {Size = UDim2.new(1, -60, 1, 0), Position = UDim2.fromOffset(30, 0), Font = FONTB, TextSize = TS + 1, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 4})
	g:_text(title, name)
	cat.Body = new("ScrollingFrame", {
		Position = UDim2.fromOffset(0, HEAD),
		Size = UDim2.new(1, 0, 0, 0),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 0,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		ElasticBehavior = Enum.ElasticBehavior.Never,
		Active = true,
		ZIndex = 2
	}, cat.Frame)
	cat.List = list(cat.Body, 0)
	local foot = frame(cat.Body, {Size = UDim2.new(1, 0, 0, 10), BackgroundTransparency = 1, ClipsDescendants = true, LayoutOrder = 1000000, Active = false})
	local fin = frame(foot, {Position = UDim2.fromOffset(0, -10), Size = UDim2.new(1, 0, 0, 20), BackgroundColor3 = C.Row, Active = false})
	corner(fin, 12)
	cat.List:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		cat:_resize()
	end)
	cat.Header.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			cat:SetCollapsed(not cat.Collapsed)
			return
		end
		if not isPress(input) then
			return
		end
		local sx, sy = cat.X, cat.Y
		g:_drag(input, function(_, d, moved)
			if moved then
				local sc = math.max(g.Scaler.Scale, 0.05)
				cat.X = clamp(sx + d.X / sc, 0, math.max(0, g.LW - cat.W))
				cat.Y = clamp(sy + d.Y / sc, 0, math.max(0, g.LH - HEAD))
				cat.Moved = true
				cat.Frame.Position = UDim2.fromOffset(cat.X, cat.Y)
			end
		end, function(moved)
			if moved then
				cat:_resize()
				g:_changed()
			else
				cat:SetCollapsed(not cat.Collapsed)
			end
		end)
	end)
	table.insert(g.Categories, cat)
	g:Layout(false)
	return cat
end

function Category:SetCollapsed(v)
	self.Collapsed = v and true or false
	self:_resize()
	self.Gui:_changed()
end

function Category:_resize()
	local g = self.Gui
	self.Frame.Size = UDim2.fromOffset(self.W, HEAD)
	if self.Collapsed then
		self.Body.Visible = false
		self.HeadFill.Visible = false
		return
	end
	self.Body.Visible = true
	self.HeadFill.Visible = true
	local sc = g.Scaler.Scale
	if sc >= g.Style.Scale * 0.6 then
		local cs = self.List.AbsoluteContentSize
		if cs then
			self._ch = cs.Y / sc
		end
	end
	local ch = self._ch or (#self.Modules * ROW + 10)
	local maxH = math.max(60, (g.LH or 600) - self.Y - HEAD - 10)
	local h = math.min(ch, maxH)
	self.Body.Size = UDim2.new(1, 0, 0, h)
	self.Frame.Size = UDim2.fromOffset(self.W, HEAD + h)
end

function Category:Module(name, o)
	o = o or {}
	local g = self.Gui
	local mod = setmetatable({
		Cat = self,
		Gui = g,
		Name = name,
		Enabled = false,
		Settings = {},
		Toggleable = o.Toggleable ~= false,
		Key = o.Key,
		Callback = o.Callback,
		Description = o.Description,
		Path = self.Name .. "." .. name
	}, Module)
	mod.Holder = frame(self.Body, {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = #self.Modules + 1, Active = false})
	list(mod.Holder, 0)
	mod.Row = button(mod.Holder, {Size = UDim2.new(1, 0, 0, ROW), BackgroundColor3 = C.Row, LayoutOrder = 1})
	mod.Fill = frame(mod.Row, {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 1, Active = false})
	mod.FillGrad = new("UIGradient", {Rotation = 0}, mod.Fill)
	g:_reg(mod.Fill, "grad", nil, function()
		return mod.Enabled
	end, mod.FillGrad)
	mod.Label = label(mod.Row, "", {Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -38, 1, 0), TextColor3 = C.Dim, ZIndex = 2})
	g:_text(mod.Label, name)
	mod.Chev = label(mod.Row, "▾", {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(16, 16), TextXAlignment = Enum.TextXAlignment.Center, TextColor3 = C.Dim, Rotation = -90, ZIndex = 2, Visible = false})
	mod.Clip = frame(mod.Holder, {Size = UDim2.new(1, 0, 0, 0), ClipsDescendants = true, Visible = false, BackgroundTransparency = 1, LayoutOrder = 2, Active = false})
	mod.Inner = frame(mod.Clip, {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Active = false})
	list(mod.Inner, 0)
	mod.Ex = expander(g, mod.Clip, mod.Inner)
	rowInput(mod.Row, {
		Tap = function()
			if mod.Toggleable then
				mod:Toggle()
			else
				mod:Expand(not mod.Ex.Open)
			end
		end,
		Long = function()
			mod:Expand(not mod.Ex.Open)
		end,
		Alt = function()
			mod:Expand(not mod.Ex.Open)
		end,
		Mid = function()
			mod:_listenKey()
		end
	})
	if o.Description then
		g:_tipOn(mod.Row, function()
			return mod.Description
		end)
	end
	table.insert(self.Modules, mod)
	if mod.Toggleable and o.Bindable ~= false then
		mod.KeySetting = mod:Key_("按键", {Default = o.Key, Flag = "_key", NoSave = true})
	end
	if o.Default then
		mod:Toggle(true, true)
	end
	self:_resize()
	return mod
end

function Module:Expand(v)
	self.Ex.Set(v)
	tween(self.Chev, 0.15, {Rotation = v and 0 or -90})
end

function Module:Toggle(v, silent)
	if v == nil then
		v = not self.Enabled
	end
	v = v and true or false
	if v == self.Enabled then
		return
	end
	self.Enabled = v
	local g = self.Gui
	tween(self.Fill, 0.15, {BackgroundTransparency = v and 0 or 1})
	tween(self.Label, 0.15, {TextColor3 = v and C.Text or C.Dim})
	if v then
		g:_tick()
	end
	if self.Callback then
		task.spawn(function()
			local ok, err = pcall(self.Callback, v)
			if not ok then
				warn(err)
			end
		end)
	end
	if g.Notifications and not silent then
		g:Notify({Title = self.Name, Content = v and "已开启" or "已关闭", Duration = 1.5})
	end
	g:_changed()
end

function Module:SetKey(code)
	self.Key = code
	if self.KeySetting then
		self.KeySetting:Set(code, true)
	end
	self.Gui:_changed()
end

function Module:_listenKey()
	local g = self.Gui
	if not self.Toggleable then
		return
	end
	g:Notify({Title = self.Name, Content = "请按下按键（ESC 取消）", Duration = 2})
	g.Binding = function(code)
		self:SetKey(code)
		g:Notify({Title = self.Name, Content = code and ("已绑定 " .. code.Name) or "已取消绑定", Duration = 1.5})
	end
end

function Module:_refreshVis()
	for _, s in self.Settings do
		s.Holder.Visible = not s.Cond or s.Cond() and true or false
	end
end

function Module:_setting(kind, name, o)
	o = o or {}
	local g = self.Gui
	local s = setmetatable({
		Mod = self,
		Gui = g,
		Kind = kind,
		Name = name,
		Cond = o.Visible,
		Callback = o.Callback,
		NoSave = o.NoSave,
		Path = self.Path .. "." .. (o.Flag or name)
	}, Setting)
	s.Holder = frame(self.Inner, {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = #self.Settings + 1, Active = false})
	list(s.Holder, 0)
	s.Row = button(s.Holder, {Size = UDim2.new(1, 0, 0, ROW), BackgroundColor3 = C.Set, LayoutOrder = 1})
	s.NameLabel = label(s.Row, "", {Position = UDim2.fromOffset(10, 0), Size = UDim2.new(0.55, -10, 1, 0), TextColor3 = C.Dim})
	g:_text(s.NameLabel, name)
	table.insert(self.Settings, s)
	if not o.NoSave then
		g.Flags[s.Path] = s
	end
	self.Chev.Visible = true
	if o.Visible then
		self.HasCond = true
	end
	s.Holder.Visible = not s.Cond or s.Cond() and true or false
	if o.Description then
		g:_tipOn(s.Row, function()
			return o.Description
		end)
	end
	return s
end

function Setting:Set(v, silent)
	self.Value = v
	self:_apply()
	if not silent then
		if self.Callback then
			local ok, err = pcall(self.Callback, v)
			if not ok then
				warn(err)
			end
		end
		self.Gui:_changed()
	end
	if self.Mod.HasCond then
		self.Mod:_refreshVis()
		self.Gui:_resizeAll()
	end
end

function Setting:Get()
	return self.Value
end

function Setting:_apply()
end

function Module:Bool(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Bool", name, o)
	s.Value = o.Default and true or false
	local box = frame(s.Row, {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(18, 18), BackgroundColor3 = C.Box, Active = false})
	corner(box, 9)
	local fill = frame(box, {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = s.Value and UDim2.fromOffset(12, 12) or UDim2.fromOffset(0, 0), Active = false})
	corner(fill, 6)
	g:_reg(fill, "solid", "BackgroundColor3", function()
		return s.Value
	end)
	s.NameLabel.TextColor3 = s.Value and C.Text or C.Dim
	function s:_apply()
		tween(fill, 0.15, {Size = self.Value and UDim2.fromOffset(12, 12) or UDim2.fromOffset(0, 0)})
		tween(self.NameLabel, 0.15, {TextColor3 = self.Value and C.Text or C.Dim})
	end
	rowInput(s.Row, {
		Tap = function()
			s:Set(not s.Value)
		end
	})
	return s
end

function Module:Number(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Number", name, o)
	local min, max = o.Min or 0, o.Max or 100
	local step = o.Step or 1
	local suffix = o.Suffix or ""
	local H = ROW + 8
	s.Row.Size = UDim2.new(1, 0, 0, H)
	s.NameLabel.Size = UDim2.new(0.55, -10, 0, ROW - 2)
	local function snap(v)
		v = min + math.floor((v - min) / step + 0.5) * step
		v = clamp(v, min, max)
		return math.floor(v * 10000 + 0.5) / 10000
	end
	s.Value = snap(o.Default or min)
	local val = label(s.Row, "", {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -10, 0, 0), Size = UDim2.new(0.45, -10, 0, ROW - 2), TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = C.Val})
	local edit = new("TextBox", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -8, 0, (ROW - 2) / 2),
		Size = UDim2.fromOffset(70, ROW - 10),
		BackgroundColor3 = C.Box,
		BorderSizePixel = 0,
		Font = FONT,
		TextSize = TS,
		TextColor3 = C.Text,
		Text = "",
		ClearTextOnFocus = true,
		Visible = false,
		ZIndex = 5
	}, s.Row)
	corner(edit, 4)
	local track = frame(s.Row, {Position = UDim2.new(0, 10, 1, -11), Size = UDim2.new(1, -20, 0, 3), BackgroundColor3 = C.Track, Active = false})
	corner(track, 2)
	local bar = frame(track, {Size = UDim2.fromScale(0, 1), Active = false})
	corner(bar, 2)
	g:_reg(bar, "solid", "BackgroundColor3", nil)
	local knob = frame(track, {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.fromOffset(11, 11), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 2, Active = false})
	corner(knob, 6)
	g:_reg(knob, "solid", "BackgroundColor3", nil)
	function s:_apply()
		local r = (self.Value - min) / math.max(max - min, 1e-6)
		bar.Size = UDim2.fromScale(r, 1)
		knob.Position = UDim2.fromScale(r, 0.5)
		val.Text = fmt(self.Value, step) .. suffix
	end
	s:_apply()
	local function setFromX(x)
		local aw = track.AbsoluteSize.X
		if aw <= 0 then
			return
		end
		local r = clamp((x - track.AbsolutePosition.X) / aw, 0, 1)
		local v = snap(min + (max - min) * r)
		if v ~= s.Value then
			s:Set(v)
		end
	end
	local function startEdit()
		edit.Text = fmt(s.Value, step)
		edit.Visible = true
		val.Visible = false
		edit:CaptureFocus()
	end
	edit.FocusLost:Connect(function()
		local n = tonumber(edit.Text)
		if n then
			s:Set(snap(n))
		end
		edit.Visible = false
		val.Visible = true
	end)
	s.Row.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			startEdit()
			return
		end
		if not isPress(input) then
			return
		end
		local mode
		local down = true
		local long = false
		local startX = input.Position.X
		task.delay(0.5, function()
			if down and mode == nil then
				long = true
				startEdit()
			end
		end)
		tween(knob, 0.1, {Size = UDim2.fromOffset(8, 8)})
		g:_drag(input, function(p, d, moved)
			if mode == nil and moved then
				mode = math.abs(d.X) >= math.abs(d.Y) and "slide" or "scroll"
				if mode == "slide" then
					s.Mod.Cat.Body.ScrollingEnabled = false
				end
			end
			if mode == "slide" then
				setFromX(p.X)
			end
		end, function()
			down = false
			s.Mod.Cat.Body.ScrollingEnabled = true
			tween(knob, 0.1, {Size = UDim2.fromOffset(11, 11)})
			if mode == nil and not long then
				setFromX(startX)
			end
		end)
	end)
	return s
end

function Module:Enum(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Enum", name, o)
	local opts = o.Options or {}
	s.Options = opts
	s.Value = o.Default or opts[1]
	s.NameLabel.TextColor3 = C.Text
	local val = label(s.Row, "", {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -30, 0, 0), Size = UDim2.new(0.45, -10, 1, 0), TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = C.Val})
	local chev = button(s.Row, {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, 0, 0, 0), Size = UDim2.fromOffset(28, ROW), BackgroundTransparency = 1, ZIndex = 3})
	local arrow = label(chev, "▾", {TextXAlignment = Enum.TextXAlignment.Center, TextColor3 = C.Dim, Rotation = -90})
	local clip = frame(s.Holder, {Size = UDim2.new(1, 0, 0, 0), ClipsDescendants = true, Visible = false, BackgroundTransparency = 1, LayoutOrder = 2, Active = false})
	local inner = frame(clip, {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Active = false})
	list(inner, 0)
	local ex = expander(g, clip, inner)
	local optRows = {}
	for i, opt in opts do
		local r = button(inner, {Size = UDim2.new(1, 0, 0, ROW - 4), BackgroundColor3 = C.Enum, LayoutOrder = i})
		local bar = frame(r, {Position = UDim2.new(0, 5, 0.2, 0), Size = UDim2.new(0, 2, 0.6, 0), Active = false})
		g:_reg(bar, "solid", "BackgroundColor3", function()
			return s.Value == opt
		end)
		local l = label(r, "", {Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -20, 1, 0), TextColor3 = C.Dim})
		g:_text(l, tostring(opt))
		optRows[i] = {Bar = bar, Label = l, Opt = opt}
		r.MouseButton1Click:Connect(function()
			s:Set(opt)
		end)
	end
	function s:_apply()
		val.Text = tostring(self.Value)
		for _, r in optRows do
			local on = r.Opt == self.Value
			r.Bar.Visible = on
			r.Label.TextColor3 = on and C.Text or C.Dim
		end
	end
	s:_apply()
	local function cycle()
		local idx = table.find(opts, s.Value) or 0
		if #opts > 0 then
			s:Set(opts[idx % #opts + 1])
		end
	end
	local function toggleList()
		ex.Set(not ex.Open)
		tween(arrow, 0.15, {Rotation = ex.Open and 0 or -90})
		task.delay(0.3, function()
			g:_resizeAll()
		end)
	end
	chev.MouseButton1Click:Connect(toggleList)
	rowInput(s.Row, {Tap = cycle, Long = toggleList, Alt = toggleList})
	return s
end

function Module:Color(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Color", name, o)
	s.Value = o.Default or Color3.new(1, 1, 1)
	s.NameLabel.TextColor3 = C.Text
	local sw = frame(s.Row, {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(28, 16), BackgroundColor3 = s.Value, Active = false})
	corner(sw, 5)
	new("UIStroke", {Color = Color3.fromRGB(70, 70, 70), Thickness = 1}, sw)
	function s:_apply()
		sw.BackgroundColor3 = self.Value
	end
	rowInput(s.Row, {
		Tap = function()
			g:OpenPicker(s)
		end,
		Alt = function()
			g:OpenPicker(s)
		end
	})
	return s
end

function Module:Key_(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Key", name, o)
	s.Value = o.Default
	s.NameLabel.TextColor3 = C.Text
	local val = label(s.Row, "", {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -10, 0, 0), Size = UDim2.new(0.45, -10, 1, 0), TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = C.Val})
	local mod = self
	local isBind = o.Flag == "_key"
	function s:_apply()
		val.Text = self.Value and self.Value.Name or "无"
		if isBind then
			mod.Key = self.Value
		end
	end
	s:_apply()
	rowInput(s.Row, {
		Tap = function()
			val.Text = "..."
			g.Binding = function(code)
				s:Set(code)
			end
		end,
		Alt = function()
			s:Set(nil)
		end
	})
	return s
end

function Module:Keybind(name, o)
	return self:Key_(name, o)
end

function Module:Button(name, cb, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Button", name, {Flag = o.Flag, NoSave = true, Visible = o.Visible, Description = o.Description})
	s.NameLabel.Size = UDim2.fromScale(1, 1)
	s.NameLabel.Position = UDim2.fromOffset(0, 0)
	s.NameLabel.TextXAlignment = Enum.TextXAlignment.Center
	s.NameLabel.TextColor3 = C.Text
	rowInput(s.Row, {
		Tap = function()
			s.Row.BackgroundColor3 = C.Row
			tween(s.Row, 0.25, {BackgroundColor3 = C.Set})
			local ok, err = pcall(cb)
			if not ok then
				warn(err)
			end
		end
	})
	return s
end

function Module:Text(name, o)
	o = o or {}
	local g = self.Gui
	local s = self:_setting("Text", name, o)
	s.Value = o.Default or ""
	s.NameLabel.TextColor3 = C.Text
	s.NameLabel.Size = UDim2.new(0.4, -10, 1, 0)
	local box = new("TextBox", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -8, 0.5, 0),
		Size = UDim2.new(0.6, -14, 0, ROW - 10),
		BackgroundColor3 = C.Box,
		BorderSizePixel = 0,
		Font = FONT,
		TextSize = TS - 1,
		TextColor3 = C.Text,
		PlaceholderText = o.Placeholder or "",
		PlaceholderColor3 = C.Val,
		Text = s.Value,
		ClearTextOnFocus = false,
		TextTruncate = Enum.TextTruncate.AtEnd,
		ZIndex = 3
	}, s.Row)
	corner(box, 4)
	function s:_apply()
		if box.Text ~= self.Value then
			box.Text = self.Value
		end
	end
	box.FocusLost:Connect(function()
		s:Set(box.Text)
	end)
	return s
end

function Module:Label(text)
	local s = self:_setting("Label", text, {Flag = text, NoSave = true})
	s.NameLabel.Size = UDim2.new(1, -20, 1, 0)
	s.NameLabel.TextColor3 = C.Val
	function s:SetText(t)
		self.Gui:_text(self.NameLabel, t)
	end
	return s
end

local function toHex(c)
	return string.format("%02X%02X%02X", math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
end

function Solstice:ClosePicker()
	local host = self.PickerHost
	for _, k in host:GetChildren() do
		k:Destroy()
	end
	host.Visible = false
end

function Solstice:OpenPicker(s)
	self:ClosePicker()
	local host = self.PickerHost
	host.Visible = true
	local back = button(host, {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 0.5, ZIndex = 1})
	back.MouseButton1Click:Connect(function()
		self:ClosePicker()
	end)
	local vp = self:_viewport()
	local W = math.min(270, vp.X - 24)
	local H = 252
	local panel = frame(host, {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(W, H),
		BackgroundColor3 = C.Dark,
		ZIndex = 2,
		Active = true
	})
	corner(panel, 12)
	local ps = new("UIScale", {Scale = 0.9}, panel)
	tween(ps, 0.15, {Scale = 1})
	label(panel, s.Name, {Position = UDim2.fromOffset(14, 6), Size = UDim2.new(1, -28, 0, 24), Font = FONTB, ZIndex = 3})
	local h, sat, v = s.Value:ToHSV()
	local sv = frame(panel, {Position = UDim2.fromOffset(12, 36), Size = UDim2.new(1, -24, 0, 130), BackgroundColor3 = Color3.fromHSV(h, 1, 1), ZIndex = 3, Active = false})
	corner(sv, 6)
	local white = frame(sv, {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 3, Active = false})
	corner(white, 6)
	new("UIGradient", {Transparency = numSeq({{0, 0}, {1, 1}})}, white)
	local black = frame(sv, {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), ZIndex = 4, Active = false})
	corner(black, 6)
	new("UIGradient", {Rotation = 90, Transparency = numSeq({{0, 1}, {1, 0}})}, black)
	local svKnob = frame(sv, {AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(14, 14), BackgroundTransparency = 1, ZIndex = 6, Active = false})
	corner(svKnob, 7)
	new("UIStroke", {Color = Color3.new(1, 1, 1), Thickness = 2}, svKnob)
	local svHit = button(sv, {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ZIndex = 7})
	local hue = frame(panel, {Position = UDim2.fromOffset(12, 174), Size = UDim2.new(1, -24, 0, 16), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 3, Active = false})
	corner(hue, 8)
	new("UIGradient", {Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromHSV(0, 1, 1)),
		ColorSequenceKeypoint.new(1 / 6, Color3.fromHSV(1 / 6, 1, 1)),
		ColorSequenceKeypoint.new(2 / 6, Color3.fromHSV(2 / 6, 1, 1)),
		ColorSequenceKeypoint.new(3 / 6, Color3.fromHSV(3 / 6, 1, 1)),
		ColorSequenceKeypoint.new(4 / 6, Color3.fromHSV(4 / 6, 1, 1)),
		ColorSequenceKeypoint.new(5 / 6, Color3.fromHSV(5 / 6, 1, 1)),
		ColorSequenceKeypoint.new(1, Color3.fromHSV(1, 1, 1))
	})}, hue)
	local hueKnob = frame(hue, {AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(6, 22), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 5, Active = false})
	corner(hueKnob, 3)
	local hueHit = button(hue, {Size = UDim2.new(1, 0, 1, 12), Position = UDim2.fromOffset(0, -6), BackgroundTransparency = 1, ZIndex = 7})
	local hex = new("TextBox", {
		Position = UDim2.fromOffset(12, 202),
		Size = UDim2.new(1, -100, 0, 34),
		BackgroundColor3 = C.Box,
		BorderSizePixel = 0,
		Font = FONT,
		TextSize = TS,
		TextColor3 = C.Text,
		Text = "",
		PlaceholderText = "RRGGBB",
		ClearTextOnFocus = false,
		ZIndex = 3
	}, panel)
	corner(hex, 6)
	local done = button(panel, {Position = UDim2.new(1, -80, 0, 202), Size = UDim2.fromOffset(68, 34), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 3})
	corner(done, 6)
	self:_reg(done, "solid", "BackgroundColor3", nil)
	label(done, "完成", {TextXAlignment = Enum.TextXAlignment.Center, Font = FONTB, ZIndex = 4, TextColor3 = Color3.new(0, 0, 0)})
	done.MouseButton1Click:Connect(function()
		self:ClosePicker()
	end)
	local function refresh(push)
		local c = Color3.fromHSV(h, sat, v)
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		svKnob.Position = UDim2.fromScale(sat, 1 - v)
		hueKnob.Position = UDim2.fromScale(h, 0.5)
		hex.Text = toHex(c)
		if push then
			s:Set(c)
		end
	end
	refresh(false)
	svHit.InputBegan:Connect(function(input)
		if not isPress(input) then
			return
		end
		local function at(p)
			sat = clamp((p.X - sv.AbsolutePosition.X) / math.max(sv.AbsoluteSize.X, 1), 0, 1)
			v = 1 - clamp((p.Y - sv.AbsolutePosition.Y) / math.max(sv.AbsoluteSize.Y, 1), 0, 1)
			refresh(true)
		end
		at(Vector2.new(input.Position.X, input.Position.Y))
		self:_drag(input, function(p)
			at(p)
		end)
	end)
	hueHit.InputBegan:Connect(function(input)
		if not isPress(input) then
			return
		end
		local function at(p)
			h = clamp((p.X - hue.AbsolutePosition.X) / math.max(hue.AbsoluteSize.X, 1), 0, 1)
			refresh(true)
		end
		at(Vector2.new(input.Position.X, input.Position.Y))
		self:_drag(input, function(p)
			at(p)
		end)
	end)
	hex.FocusLost:Connect(function()
		local t = string.gsub(hex.Text, "#", "")
		if #t == 6 and tonumber(t, 16) then
			local r = tonumber(string.sub(t, 1, 2), 16)
			local gg = tonumber(string.sub(t, 3, 4), 16)
			local b = tonumber(string.sub(t, 5, 6), 16)
			h, sat, v = Color3.fromRGB(r, gg, b):ToHSV()
			refresh(true)
		else
			refresh(false)
		end
	end)
end

local function serialize(s)
	local k = s.Kind
	if k == "Color" then
		return toRGB(s.Value)
	elseif k == "Key" then
		return s.Value and s.Value.Name or false
	end
	return s.Value
end

local function deserialize(s, v)
	local k = s.Kind
	if k == "Color" then
		if type(v) == "table" then
			return fromRGB(v)
		end
		return nil
	elseif k == "Key" then
		if type(v) == "string" then
			return Enum.KeyCode[v]
		end
		return nil
	elseif k == "Bool" then
		return v == true
	elseif k == "Number" then
		return tonumber(v)
	end
	return v
end

function Solstice:_path(name)
	return self.Folder .. "/" .. name .. ".json"
end

function Solstice:Save(name, silent)
	if not name or name == "" then
		return false
	end
	self:_ensureInterface()
	local d = {v = 1, mods = {}, sets = {}, keys = {}, cats = {}}
	for _, cat in self.Categories do
		d.cats[cat.Name] = {x = cat.X, y = cat.Y, c = cat.Collapsed, m = cat.Moved}
		for _, mod in cat.Modules do
			if mod.Toggleable then
				d.mods[mod.Path] = mod.Enabled
				d.keys[mod.Path] = mod.Key and mod.Key.Name or false
			end
		end
	end
	for path, s in self.Flags do
		if s.Value ~= nil or s.Kind == "Key" then
			d.sets[path] = serialize(s)
		end
	end
	local ok, json = pcall(function()
		return HttpService:JSONEncode(d)
	end)
	if not ok then
		return false
	end
	self.Mem[name] = json
	local wrote = false
	pcall(function()
		if makefolder and isfolder and not isfolder(self.Folder) then
			makefolder(self.Folder)
		end
		if writefile then
			writefile(self:_path(name), json)
			wrote = true
		end
	end)
	if not silent then
		self:Notify({Title = "配置", Content = wrote and ("已保存 " .. name) or ("已暂存 " .. name .. "（无文件权限）"), Duration = 2})
	end
	return true
end

function Solstice:Load(name, silent)
	if not name or name == "" then
		return false
	end
	self:_ensureInterface()
	local json = self.Mem[name]
	pcall(function()
		if isfile and readfile and isfile(self:_path(name)) then
			json = readfile(self:_path(name))
		end
	end)
	if not json then
		if not silent then
			self:Notify({Title = "配置", Content = "找不到 " .. name, Duration = 2})
		end
		return false
	end
	local ok, d = pcall(function()
		return HttpService:JSONDecode(json)
	end)
	if not ok or type(d) ~= "table" then
		return false
	end
	local auto = self.AutoSaveName
	self.AutoSaveName = nil
	for path, v in d.sets or {} do
		local s = self.Flags[path]
		if s then
			local val = deserialize(s, v)
			if val ~= nil or s.Kind == "Key" then
				s:Set(val)
			end
		end
	end
	for _, cat in self.Categories do
		local pc = d.cats and d.cats[cat.Name]
		if pc then
			if pc.m then
				cat.X, cat.Y, cat.Moved = pc.x, pc.y, true
				cat.Frame.Position = UDim2.fromOffset(cat.X, cat.Y)
			end
			cat.Collapsed = pc.c and true or false
		end
		for _, mod in cat.Modules do
			if mod.Toggleable then
				local en = d.mods and d.mods[mod.Path]
				if en ~= nil then
					mod:Toggle(en == true, true)
				end
				local kn = d.keys and d.keys[mod.Path]
				if type(kn) == "string" then
					mod:SetKey(Enum.KeyCode[kn])
				elseif kn == false then
					mod:SetKey(nil)
				end
			end
		end
	end
	self.AutoSaveName = auto
	self:Layout(false)
	if not silent then
		self:Notify({Title = "配置", Content = "已加载 " .. name, Duration = 2})
	end
	return true
end

function Solstice:ListConfigs()
	local out = {}
	pcall(function()
		if listfiles and isfolder and isfolder(self.Folder) then
			for _, f in listfiles(self.Folder) do
				local n = string.match(f, "([^/\\]+)%.json$")
				if n then
					table.insert(out, n)
				end
			end
		end
	end)
	for n in self.Mem do
		if not table.find(out, n) then
			table.insert(out, n)
		end
	end
	table.sort(out)
	return out
end

function Solstice:_ensureInterface()
	if self._ifc or self.NoInterface then
		return
	end
	self._ifc = true
	local st = self.Style
	local cat = self:Category("设置", {Icon = "⚙"})
	local ui = cat:Module("界面设置", {Toggleable = false, Description = "调整界面外观与行为"})
	ui:Enum("主题", {
		Options = THEME_LABELS,
		Default = THEME_TO_LABEL[st.Theme] or THEME_LABELS[1],
		Callback = function(v)
			self:SetTheme(THEME_BY_LABEL[v])
		end
	})
	ui:Number("颜色速度", {
		Min = 0.5, Max = 10, Step = 0.1, Default = st.Speed,
		Callback = function(v)
			st.Speed = v
		end
	})
	ui:Number("饱和度", {
		Min = 0, Max = 1, Step = 0.05, Default = st.Saturation,
		Visible = function()
			return st.Theme == "Rainbow"
		end,
		Callback = function(v)
			st.Saturation = v
		end
	})
	ui:Number("自定义颜色数", {
		Min = 1, Max = 6, Step = 1, Default = st.CustomCount,
		Visible = function()
			return st.Theme == "Custom"
		end,
		Callback = function(v)
			st.CustomCount = v
			self:_resizeAll()
		end
	})
	for i = 1, 6 do
		ui:Color("颜色 " .. i, {
			Default = st.Custom[i],
			Visible = function()
				return st.Theme == "Custom" and i <= st.CustomCount
			end,
			Callback = function(c)
				st.Custom[i] = c
			end
		})
	end
	ui:Enum("打开动画", {
		Options = {"弹跳", "缩放"},
		Default = st.Animation == "Bounce" and "弹跳" or "缩放",
		Callback = function(v)
			st.Animation = v == "弹跳" and "Bounce" or "Zoom"
		end
	})
	ui:Number("背景模糊", {
		Min = 0, Max = 20, Step = 1, Default = st.Blur,
		Callback = function(v)
			st.Blur = v
			if self.Opened then
				self:_setBlur(v)
			end
		end
	})
	ui:Number("界面缩放", {
		Min = 0.6, Max = 1.6, Step = 0.05, Default = st.Scale,
		Callback = function(v)
			st.Scale = v
			if self.Opened then
				self.Scaler.Scale = v
				self:Layout(false)
			end
		end
	})
	ui:Bool("小写名称", {
		Default = self.Lowercase,
		Callback = function(v)
			self:SetLowercase(v)
		end
	})
	ui:Bool("点击空白处关闭", {
		Default = self.CloseOnTapOutside,
		Callback = function(v)
			self.CloseOnTapOutside = v
		end
	})
	ui:Bool("三击顶部打开", {
		Default = self.OpenGesture,
		Callback = function(v)
			self.OpenGesture = v
		end
	})
	ui:Bool("开关通知", {
		Default = self.Notifications,
		Callback = function(v)
			self.Notifications = v
		end
	})
	ui:Button("重置面板位置", function()
		self:Layout(true)
	end)
	local cfg = cat:Module("配置", {Toggleable = false, Description = "保存与加载界面配置"})
	local nameBox = cfg:Text("配置名", {Default = "default", NoSave = true, Flag = "_cfgname", Placeholder = "名称"})
	cfg:Button("保存", function()
		self:Save(nameBox.Value ~= "" and nameBox.Value or "default")
	end)
	cfg:Button("加载", function()
		self:Load(nameBox.Value ~= "" and nameBox.Value or "default")
	end)
	cfg:Bool("自动保存", {
		Default = false,
		NoSave = true,
		Flag = "_auto",
		Callback = function(v)
			self.AutoSaveName = v and (nameBox.Value ~= "" and nameBox.Value or "default") or nil
		end
	})
	self:Layout(false)
end

function Solstice:Unload()
	self:Destroy()
end

return Solstice
