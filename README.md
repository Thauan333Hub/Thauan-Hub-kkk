-- Interface Thauan Hub (sozinha, sem as funcoes do script)
local Lib = (function()
	local NAME, LOGO = "Thauan Hub", "" -- LOGO: "rbxassetid://SEU_ID"
	-- foto do circulo (embutida no script)
	pcall(function()
		local getAsset = getcustomasset or getsynasset
		if not (getAsset and writefile) then return end
		local data = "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"
		local map, alpha = {}, "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
		for i = 1, 64 do map[alpha:byte(i)] = i - 1 end
		local out, acc, bits = {}, 0, 0
		for i = 1, #data do
			local v = map[data:byte(i)]
			if v then
				acc, bits = acc * 64 + v, bits + 6
				if bits >= 8 then
					bits = bits - 8
					table.insert(out, string.char(math.floor(acc / 2 ^ bits)))
					acc = acc % 2 ^ bits
				end
			end
		end
		writefile("ThauanHub_logo.jpg", table.concat(out))
		LOGO = getAsset("ThauanHub_logo.jpg")
	end)
	local TS, UIS = game:GetService("TweenService"), game:GetService("UserInputService")
	local C = {bg = Color3.fromRGB(12,12,18), side = Color3.fromRGB(17,17,23), card = Color3.fromRGB(28,28,38),
		accent = Color3.fromRGB(0,200,255), line = Color3.fromRGB(28,70,100), text = Color3.fromRGB(240,242,248),
		dim = Color3.fromRGB(145,148,170), off = Color3.fromRGB(55,57,72)}
	local Lib = {Options = {}, LogoImage = LOGO}

	local function new(class, props, parent)
		local o = Instance.new(class)
		for k, v in pairs(props) do o[k] = v end
		o.Parent = parent
		return o
	end
	local function tween(o, t, props, style)
		local tw = TS:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, Enum.EasingDirection.Out), props)
		tw:Play()
		return tw
	end
	local function round(o, r) new("UICorner", {CornerRadius = UDim.new(0, r or 10)}, o) return o end
	local function stroke(o, color, th) return new("UIStroke", {Color = color, Thickness = th or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border}, o) end
	local function frame(p, parent, r)
		p.BorderSizePixel = 0
		p.BackgroundColor3 = p.BackgroundColor3 or C.card
		local f = new("Frame", p, parent)
		if r then round(f, r) end
		return f
	end
	local function text(p, parent, class)
		p.BackgroundTransparency = p.BackgroundTransparency or 1
		p.BorderSizePixel = 0
		p.Font = p.Font or Enum.Font.GothamMedium
		p.TextSize = p.TextSize or 14
		p.TextColor3 = p.TextColor3 or C.text
		p.TextXAlignment = p.TextXAlignment or Enum.TextXAlignment.Left
		if class ~= "TextLabel" and class ~= nil then p.Text = p.Text or "" end
		if class == "TextButton" then p.AutoButtonColor = false end
		return new(class or "TextLabel", p, parent)
	end
	local function list(o, pad)
		return new("UIListLayout", {Padding = UDim.new(0, pad or 6), SortOrder = Enum.SortOrder.LayoutOrder}, o)
	end
	local function padding(o, n)
		new("UIPadding", {PaddingTop = UDim.new(0,n), PaddingBottom = UDim.new(0,n), PaddingLeft = UDim.new(0,n), PaddingRight = UDim.new(0,n)}, o)
	end
	local function run(cb, ...) if cb then task.spawn(cb, ...) end end
	local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end

	local root = (type(gethui) == "function" and gethui()) or game:GetService("CoreGui")
	local old = root:FindFirstChild("ThauanUI")
	if old then old:Destroy() end
	local gui = new("ScreenGui", {Name = "ThauanUI", ResetOnSpawn = false, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 100}, root)

	-- um unico sistema de arrasto para janela, sliders e redimensionar
	local conns, drag, dragInput = {}, nil, nil
	local function connect(signal, fn) table.insert(conns, signal:Connect(fn)) end
	local function draggable(handle, onStart)
		handle.InputBegan:Connect(function(i)
			if isPress(i) then dragInput, drag = i, onStart(i.Position) end
		end)
	end
	connect(UIS.InputChanged, function(i)
		if drag and (i == dragInput or i.UserInputType == Enum.UserInputType.MouseMovement) then drag(i.Position) end
	end)
	connect(UIS.InputEnded, function(i)
		if i == dragInput or i.UserInputType == Enum.UserInputType.MouseButton1 then drag, dragInput = nil, nil end
	end)

	local view = workspace.CurrentCamera.ViewportSize
	local zoom = math.clamp(math.min(view.X / 680, view.Y / 480), 0.5, 1)
	local win = frame({AnchorPoint = Vector2.new(0.5,0.5), Position = UDim2.fromScale(0.5,0.5), Size = UDim2.fromOffset(620,390), BackgroundColor3 = C.bg, BackgroundTransparency = 0.18}, gui, 18)
	local scale = new("UIScale", {Scale = zoom * 0.6}, win)
	local border = stroke(win, Color3.new(1,1,1), 2)
	local grad = new("UIGradient", {Color = ColorSequence.new({ColorSequenceKeypoint.new(0, C.line), ColorSequenceKeypoint.new(0.5, C.accent), ColorSequenceKeypoint.new(1, C.line)})}, border)
	TS:Create(grad, TweenInfo.new(4, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1), {Rotation = 360}):Play()

	local header = frame({Size = UDim2.new(1,0,0,58), BackgroundTransparency = 1, Active = true}, win)
	text({Text = NAME, Font = Enum.Font.GothamBold, TextSize = 18, Position = UDim2.fromOffset(24,0), Size = UDim2.new(0.5,-70,1,0), TextTruncate = Enum.TextTruncate.AtEnd}, header)
	frame({Position = UDim2.fromOffset(0,58), Size = UDim2.new(1,0,0,1), BackgroundColor3 = C.line}, win)
	draggable(header, function(start)
		local p = win.Position
		return function(now)
			local d = now - start
			win.Position = UDim2.new(p.X.Scale, p.X.Offset + d.X, p.Y.Scale, p.Y.Offset + d.Y)
		end
	end)

	local function logo(parent, size, pos)
		local b = new("ImageButton", {AnchorPoint = Vector2.new(0.5,0.5), Position = pos, Size = UDim2.fromOffset(size,size), BackgroundColor3 = C.side, Image = LOGO, AutoButtonColor = false, ZIndex = 5}, parent)
		round(b, size)
		local ring = stroke(b, C.accent, 5)
		TS:Create(ring, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), {Transparency = 0.55}):Play()
		return b
	end
	logo(win, 68, UDim2.new(0.5,0,0,12))

	local side = frame({Position = UDim2.fromOffset(0,59), Size = UDim2.new(0,180,1,-59), BackgroundColor3 = C.side, BackgroundTransparency = 0.05}, win, 18)
	local tabs = new("ScrollingFrame", {Size = UDim2.fromScale(1,1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y}, side)
	list(tabs, 4) padding(tabs, 10)
	local body = frame({Position = UDim2.fromOffset(188,66), Size = UDim2.new(1,-196,1,-74), BackgroundTransparency = 1, ClipsDescendants = true}, win)

	-- botao TH: sempre visivel, abre e fecha a interface (pode arrastar)
	local bubble = text({Text = "TH", Font = Enum.Font.GothamBlack, TextSize = 20, TextColor3 = C.accent, TextXAlignment = Enum.TextXAlignment.Center,
		AnchorPoint = Vector2.new(0.5,0.5), Position = UDim2.new(0,50,0.3,0), Size = UDim2.fromOffset(52,52), BackgroundTransparency = 0.1, BackgroundColor3 = C.side, ZIndex = 10}, gui, "TextButton")
	round(bubble, 26)
	stroke(bubble, C.accent, 3)
	local shown = true
	function Lib.ToggleUI()
		shown = not shown
		if shown then
			win.Visible = true
			tween(scale, 0.35, {Scale = zoom}, Enum.EasingStyle.Back)
		else
			tween(scale, 0.2, {Scale = zoom * 0.6})
			task.delay(0.2, function()
				if not shown then win.Visible = false end
			end)
		end
	end
	local moved
	draggable(bubble, function(start)
		moved = false
		local p = bubble.Position
		return function(now)
			local d = now - start
			if d.Magnitude > 8 then moved = true end
			bubble.Position = UDim2.new(p.X.Scale, p.X.Offset + d.X, p.Y.Scale, p.Y.Offset + d.Y)
		end
	end)
	bubble.Activated:Connect(function() if not moved then Lib.ToggleUI() end end)

	local collapsed, fullSize = false, win.Size
	local function headButton(label, order, fn)
		local b = text({Text = label, Font = Enum.Font.GothamBold, TextXAlignment = Enum.TextXAlignment.Center, BackgroundTransparency = 0.2, BackgroundColor3 = C.card,
			AnchorPoint = Vector2.new(1,0.5), Position = UDim2.new(1, -12 - (5 - order) * 40, 0.5, 0), Size = UDim2.fromOffset(34,34), TextColor3 = label == "X" and C.accent or C.text}, header, "TextButton")
		round(b, 8)
		b.MouseEnter:Connect(function() tween(b, 0.15, {BackgroundColor3 = C.line}) end)
		b.MouseLeave:Connect(function() tween(b, 0.15, {BackgroundColor3 = C.card}) end)
		b.Activated:Connect(function() fn(b) end)
	end
	local function setZoom(d) zoom = math.clamp(zoom + d, 0.45, 1.4) tween(scale, 0.2, {Scale = zoom}) end
	headButton("A-", 1, function() setZoom(-0.08) end)
	headButton("A+", 2, function() setZoom(0.08) end)
	headButton("-", 3, function()
		collapsed = not collapsed
		if collapsed then fullSize = win.Size side.Visible, body.Visible = false, false end
		tween(win, 0.3, {Size = collapsed and UDim2.fromOffset(fullSize.X.Offset, 58) or fullSize})
		if not collapsed then task.delay(0.25, function() side.Visible, body.Visible = true, true end) end
	end)
	headButton("O", 4, Lib.ToggleUI)
	headButton("X", 5, Lib.ToggleUI)

	local grip = text({Text = "◢", TextSize = 20, TextColor3 = C.dim, AnchorPoint = Vector2.new(1,1), Position = UDim2.new(1,-3,1,-1), Size = UDim2.fromOffset(24,24), ZIndex = 6, Active = true}, win)
	draggable(grip, function(start)
		local s = win.Size
		return function(now)
			if collapsed then return end
			local d = (now - start) / zoom
			win.Size = UDim2.fromOffset(math.clamp(s.X.Offset + d.X * 2, 520, 900), math.clamp(s.Y.Offset + d.Y * 2, 300, 600))
		end
	end)

	local keys = {}
	connect(UIS.InputBegan, function(i, typing)
		if typing or i.UserInputType ~= Enum.UserInputType.Keyboard then return end
		if i.KeyCode == Enum.KeyCode.LeftControl or i.KeyCode == Enum.KeyCode.RightControl then Lib.ToggleUI() end
		for _, k in ipairs(keys) do
			if k.key == i.KeyCode then run(k.cb, true, i.KeyCode) end
		end
	end)

	local toasts = frame({AnchorPoint = Vector2.new(1,1), Position = UDim2.new(1,-12,1,-12), Size = UDim2.fromOffset(280,400), BackgroundTransparency = 1}, gui)
	list(toasts, 8).VerticalAlignment = Enum.VerticalAlignment.Bottom
	function Lib.CreateNoti(o)
		o = o or {}
		local t = o.ShowTime or o.Duration or o.Time or 5
		local title = o.Title or o.Name or NAME
		if title == "Thauan Hub" then title = NAME end
		local holder = frame({Size = UDim2.new(1,0,0,66), BackgroundTransparency = 1}, toasts)
		local card = frame({Position = UDim2.fromScale(1.2,0), Size = UDim2.fromScale(1,1), BackgroundColor3 = C.bg, ClipsDescendants = true}, holder, 10)
		stroke(card, C.line)
		text({Text = title, Font = Enum.Font.GothamBold, TextColor3 = C.accent, Position = UDim2.fromOffset(12,6), Size = UDim2.new(1,-24,0,18)}, card)
		text({Text = tostring(o.Desc or o.Description or o.Content or o.Text or ""), TextSize = 12, TextWrapped = true, Position = UDim2.fromOffset(12,26), Size = UDim2.new(1,-24,0,34)}, card)
		local bar = frame({AnchorPoint = Vector2.new(0,1), Position = UDim2.fromScale(0,1), Size = UDim2.new(1,0,0,3), BackgroundColor3 = C.accent}, card)
		tween(card, 0.4, {Position = UDim2.new()}, Enum.EasingStyle.Back)
		tween(bar, t, {Size = UDim2.new(0,0,0,3)}, Enum.EasingStyle.Linear)
		task.delay(t, function()
			tween(card, 0.3, {Position = UDim2.fromScale(1.2,0)})
			task.wait(0.3)
			holder:Destroy()
		end)
	end

	local function autoFrame(parent, props)
		props.Size = UDim2.new(1,0,0,0)
		props.AutomaticSize = Enum.AutomaticSize.Y
		return frame(props, parent, 10)
	end

	local function slider(parent, o, cb)
		local min, max = o.Min or 0, o.Max or 100
		local mult = (o.Precise and max - min <= 10) and 10 or 1
		local value
		local row = frame({Size = UDim2.new(1,0,0,52), BackgroundTransparency = 0.25}, parent, 10)
		text({Text = o.Title or "", Position = UDim2.fromOffset(12,6), Size = UDim2.new(1,-90,0,20)}, row)
		local box = text({TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = C.accent, Position = UDim2.new(1,-78,0,6), Size = UDim2.fromOffset(66,20), ClearTextOnFocus = false}, row, "TextBox")
		local track = frame({Position = UDim2.new(0,12,0,36), Size = UDim2.new(1,-24,0,6), BackgroundColor3 = C.off}, row, 4)
		local fill = frame({Size = UDim2.new(0,0,1,0), BackgroundColor3 = C.accent}, track, 4)
		local hit = frame({Position = UDim2.fromOffset(0,-10), Size = UDim2.new(1,0,0,26), BackgroundTransparency = 1, Active = true}, track)
		local function set(v, fire)
			v = math.clamp(math.floor((tonumber(v) or min) * mult + 0.5) / mult, min, max)
			local changed = v ~= value
			value = v
			box.Text = tostring(v)
			tween(fill, 0.12, {Size = UDim2.fromScale((v - min) / math.max(max - min, 1e-6), 1)})
			if fire and changed then run(cb, v) end
		end
		set(o.Default or min, false)
		draggable(hit, function(start)
			local function move(p) set(min + (max - min) * math.clamp((p.X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1), true) end
			move(start)
			return move
		end)
		box.FocusLost:Connect(function() set(tonumber(box.Text) or value, true) end)
		return {SetValue = function(a, b) set(b == nil and a or b, true) end}
	end

	local function dropdown(parent, o, cb)
		local card = autoFrame(parent, {BackgroundTransparency = 0.25})
		list(card, 0)
		local head = text({Size = UDim2.new(1,0,0,40), LayoutOrder = 1}, card, "TextButton")
		local label = text({Position = UDim2.fromOffset(12,0), Size = UDim2.new(1,-46,1,0), TextTruncate = Enum.TextTruncate.AtEnd}, head)
		local arrow = text({Text = "▼", TextColor3 = C.accent, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.new(1,-32,0,10), Size = UDim2.fromOffset(20,20)}, head)
		local panel = frame({Size = UDim2.new(1,0,0,0), BackgroundTransparency = 1, ClipsDescendants = true, LayoutOrder = 2, Visible = false}, card)
		local search = text({PlaceholderText = "Pesquisar...", Position = UDim2.fromOffset(8,0), Size = UDim2.new(1,-16,0,28), BackgroundTransparency = 0, BackgroundColor3 = C.side, ClearTextOnFocus = false, Visible = not o.Slider}, panel, "TextBox")
		round(search, 8)
		local top = o.Slider and 0 or 34
		local scroll = new("ScrollingFrame", {Position = UDim2.fromOffset(8,top), Size = UDim2.new(1,-16,0,170 - top), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = C.accent, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y}, panel)
		list(scroll, 4)
		local multi = o.Selected == true and not o.Slider
		local items, chosen, current, open = {}, {}, nil, false
		local function refresh()
			local shownValue
			if multi then
				local names = {}
				for _, n in ipairs(items) do if chosen[n] then table.insert(names, n) end end
				shownValue = #names > 0 and table.concat(names, ", ") or "..."
			else
				shownValue = current and tostring(current) or "..."
			end
			label.Text = o.Slider and (o.Title or "") or ((o.Title or "") .. ": " .. shownValue)
			for _, child in ipairs(scroll:GetChildren()) do
				if child:IsA("TextButton") then
					local name = child.Name
					local on = (multi and chosen[name]) or (not multi and tostring(current) == name)
					tween(child, 0.15, {BackgroundColor3 = on and C.line or C.side, TextColor3 = on and C.accent or C.dim})
					child.Visible = search.Text == "" or name:lower():find(search.Text:lower(), 1, true) ~= nil
				end
			end
		end
		local function setOpen(v)
			open = v
			if v then panel.Visible = true end
			tween(arrow, 0.25, {Rotation = v and 180 or 0})
			tween(panel, 0.25, {Size = UDim2.new(1,0,0,v and 178 or 0)})
			if not v then task.delay(0.25, function() if not open then panel.Visible = false end end) end
		end
		local function build(data)
			for _, child in ipairs(scroll:GetChildren()) do
				if not child:IsA("UIListLayout") then child:Destroy() end
			end
			items = {}
			data = data or {}
			if o.Slider then
				local names = {}
				for k in pairs(data) do table.insert(names, k) end
				table.sort(names)
				for _, k in ipairs(names) do
					local item = data[k]
					slider(scroll, item, function(v) item.Default = v run(cb, k, item) end)
				end
				return
			end
			if #data > 0 then
				for _, n in ipairs(data) do
					table.insert(items, tostring(n))
					if multi and type(o.Default) == "table" and (o.Default[n] == true or table.find(o.Default, n)) then chosen[tostring(n)] = true end
				end
			else
				for n, v in pairs(data) do
					table.insert(items, tostring(n))
					chosen[tostring(n)] = v == true
				end
				table.sort(items)
			end
			for i, n in ipairs(items) do
				local b = text({Name = n, Text = "   " .. n, LayoutOrder = i, Size = UDim2.new(1,-6,0,28), BackgroundTransparency = 0, BackgroundColor3 = C.side, TextColor3 = C.dim}, scroll, "TextButton")
				round(b, 8)
				b.Activated:Connect(function()
					if multi then
						chosen[n] = not chosen[n]
						refresh()
						run(cb, n, chosen[n])
					else
						current = n
						refresh()
						setOpen(false)
						run(cb, n)
					end
				end)
			end
			refresh()
		end
		if not multi and type(o.Default) ~= "table" then current = o.Default end
		build(o.List)
		refresh()
		head.Activated:Connect(function() setOpen(not open) end)
		search:GetPropertyChangedSignal("Text"):Connect(refresh)
		local api = {}
		function api.GetNewList(a, b) build(a == api and b or a) refresh() end
		function api.SetValue(a, b)
			local v = a
			if a == api then v = b end
			current = v
			refresh()
			run(cb, v)
		end
		function api.ClearText(a, b)
			local v = a
			if a == api then v = b end
			if v ~= nil then chosen[tostring(v)] = nil end
			if current == v then current = nil end
			refresh()
		end
		return api
	end

	local function section(page, name)
		local box = autoFrame(page, {BackgroundTransparency = 1})
		list(box, 7)
		text({Text = string.upper(name or ""), Font = Enum.Font.GothamBold, TextSize = 15, TextColor3 = C.accent, Size = UDim2.new(1,0,0,26)}, box)
		local S = {}
		local function card(o, height)
			local row = text({Size = UDim2.new(1,0,0,height), BackgroundTransparency = 0.25, BackgroundColor3 = C.card, ClipsDescendants = true}, box, "TextButton")
			round(row, 10)
			row.MouseEnter:Connect(function() tween(row, 0.15, {BackgroundTransparency = 0.05}) end)
			row.MouseLeave:Connect(function() tween(row, 0.15, {BackgroundTransparency = 0.25}) end)
			text({Text = o.Title or "", TextWrapped = true, Position = UDim2.fromOffset(12,0), Size = UDim2.new(1,-74,0,o.Desc and 30 or height)}, row)
			if o.Desc then
				text({Text = o.Desc, TextSize = 11, TextColor3 = C.dim, TextWrapped = true, Position = UDim2.fromOffset(12,26), Size = UDim2.new(1,-74,0,height - 28)}, row)
			end
			return row
		end
		function S.CreateToggle(o, cb)
			local row = card(o, o.Desc and 56 or 42)
			local sw = frame({AnchorPoint = Vector2.new(1,0.5), Position = UDim2.new(1,-12,0.5,0), Size = UDim2.fromOffset(42,22), BackgroundColor3 = C.off}, row, 11)
			local knob = frame({Position = UDim2.fromOffset(3,3), Size = UDim2.fromOffset(16,16), BackgroundColor3 = C.text}, sw, 8)
			local state = false
			local api = {}
			local function set(v)
				v = v and true or false
				if v == state then return end
				state = v
				tween(sw, 0.2, {BackgroundColor3 = v and C.accent or C.off})
				tween(knob, 0.3, {Position = UDim2.fromOffset(v and 23 or 3, 3)}, Enum.EasingStyle.Back)
				run(cb, v)
			end
			function api.SetStage(a, b)
				if a == api then set(b) else set(a) end
			end
			row.Activated:Connect(function() set(not state) end)
			set(o.Default)
			return api
		end
		function S.CreateButton(o, cb)
			local row = card(o, o.Desc and 56 or 40)
			text({Text = "›", TextSize = 24, TextColor3 = C.accent, Position = UDim2.new(1,-28,0,0), Size = UDim2.new(0,16,1,0)}, row)
			row.Activated:Connect(function()
				local wave = frame({AnchorPoint = Vector2.new(0.5,0.5), Position = UDim2.fromScale(0.5,0.5), Size = UDim2.fromOffset(0,0), BackgroundColor3 = C.accent, BackgroundTransparency = 0.6}, row, 500)
				tween(wave, 0.45, {Size = UDim2.fromOffset(600,600), BackgroundTransparency = 1})
				task.delay(0.45, function() wave:Destroy() end)
				run(cb)
			end)
		end
		function S.CreateLabel(o)
			local l = text({Text = o.Title or "", RichText = true, TextColor3 = C.dim, TextWrapped = true, Size = UDim2.new(1,0,0,22), AutomaticSize = Enum.AutomaticSize.Y}, box)
			local api = {}
			function api.SetText(a, b)
				local v = a
				if a == api then v = b end
				l.Text = tostring(v)
			end
			return api
		end
		function S.CreateBox(o, cb)
			local row = card(o, 42)
			local input = text({PlaceholderText = o.Placeholder or "", Text = o.Default and tostring(o.Default) or "", AnchorPoint = Vector2.new(1,0.5), Position = UDim2.new(1,-8,0.5,0), Size = UDim2.new(0.5,0,0,28), BackgroundTransparency = 0, BackgroundColor3 = C.side, ClearTextOnFocus = false, TextTruncate = Enum.TextTruncate.AtEnd}, row, "TextBox")
			round(input, 8)
			input.FocusLost:Connect(function() run(cb, o.Number and tonumber(input.Text) or input.Text) end)
		end
		function S.CreateBind(o, cb)
			local row = card(o, 42)
			local entry = {key = o.Key, cb = cb}
			table.insert(keys, entry)
			local tag = text({Text = o.Key and o.Key.Name or "...", TextColor3 = C.accent, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1,-132,0,0), Size = UDim2.new(0,120,1,0)}, row)
			row.Activated:Connect(function()
				tag.Text = "..."
				local c
				c = UIS.InputBegan:Connect(function(i)
					if i.UserInputType ~= Enum.UserInputType.Keyboard then return end
					c:Disconnect()
					task.defer(function() entry.key = i.KeyCode end)
					tag.Text = i.KeyCode.Name
				end)
			end)
		end
		function S.CreateSlider(o, cb) return slider(box, o, cb) end
		function S.CreateDropdown(o, cb) return dropdown(box, o, cb) end
		return S
	end

	function Lib.CreateMain()
		local Window, current = {}, nil
		function Window.CreatePage(o)
			local tab = text({Text = o.Page_Name, TextWrapped = true, TextColor3 = C.dim, Size = UDim2.new(1,0,0,40), BackgroundColor3 = C.card, BackgroundTransparency = 1}, tabs, "TextButton")
			round(tab, 12)
			new("UIPadding", {PaddingLeft = UDim.new(0,18)}, tab)
			local mark = frame({AnchorPoint = Vector2.new(0,0.5), Position = UDim2.new(0,-12,0.5,0), Size = UDim2.fromOffset(4,0), BackgroundColor3 = C.accent}, tab, 2)
			local page = new("ScrollingFrame", {Size = UDim2.fromScale(1,1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = C.accent, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false}, body)
			list(page, 12) padding(page, 4)
			local entry = {tab = tab, mark = mark, page = page}
			local function select()
				if current == entry then return end
				if current then
					current.page.Visible = false
					tween(current.tab, 0.2, {BackgroundTransparency = 1, TextColor3 = C.dim})
					tween(current.mark, 0.2, {Size = UDim2.fromOffset(4,0)})
				end
				current = entry
				page.Visible, page.Position = true, UDim2.fromOffset(40,0)
				tween(page, 0.35, {Position = UDim2.new()})
				tween(tab, 0.2, {BackgroundTransparency = 0.3, TextColor3 = C.text})
				tween(mark, 0.3, {Size = UDim2.fromOffset(4,24)}, Enum.EasingStyle.Back)
			end
			tab.Activated:Connect(select)
			if not current then select() end
			return {CreateSection = function(name) return section(page, name) end}
		end
		tween(scale, 0.5, {Scale = zoom}, Enum.EasingStyle.Back)
		return Window
	end
	return Lib
end)()

-- Exemplo de uso (apague se for usar em outro script)
local Janela = Lib.CreateMain()
local Secao = Janela.CreatePage({Page_Name = "Inicio"}).CreateSection("Exemplo")
Secao.CreateToggle({Title = "Botao liga/desliga", Default = false}, function(v) print(v) end)
Secao.CreateButton({Title = "Notificacao"}, function()
	Lib.CreateNoti({Title = "Thauan Hub", Desc = "Funcionando!", ShowTime = 4})
end)
Secao.CreateSlider({Title = "Barra", Min = 0, Max = 100, Default = 50}, function(v) print(v) end)
Secao.CreateDropdown({Title = "Lista", List = {"A", "B", "C"}, Default = "A"}, function(v) print(v) end)
