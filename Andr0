-- Andr0 // WAR TYCOON ULTIMATE v20 (Xeno)
-- МАСТЕР-КЛЮЧ: ZR7T2M4W9QK5X8 (вечный)
-- ВРЕМЕННЫЙ: XK9P4MQLW2RT6Z (24ч)
-- RPG SPAM СТРЕЛЯЕТ ПО КУРСОРУ

local p=game.Players.LocalPlayer
local s=Instance.new
local g=p.PlayerGui
local u=game:GetService
local rs=u("RunService")
local ws=u("Workspace")
local cam=ws.CurrentCamera
local pl=u("Players")
local input=u("UserInputService")
local tween=u("TweenService")

if g:FindFirstChild("EF")then g.EF:Destroy()end
if g:FindFirstChild("KeyDialog")then g.KeyDialog:Destroy()end

-- ===== КЛЮЧИ =====
local MASTER_KEY = "ZR7T2M4W9QK5X8"
local TEMP_KEYS = {
    {key="XK9P4MQLW2RT6Z", expiry=os.time()+86400}
}

local function isValidKey(k)
    if k==MASTER_KEY then return true end
    for _,e in ipairs(TEMP_KEYS)do
        if k==e.key and os.time()<e.expiry then return true end
    end
    return false
end

-- ===== УВЕДОМЛЕНИЯ =====
local notifGui=s("ScreenGui");notifGui.Name="Notifs";notifGui.ResetOnSpawn=false;notifGui.Parent=g
local function notify(text)
    pcall(function()
        local fr=s("Frame")
        fr.Size=UDim2.new(0,300,0,50)
        fr.Position=UDim2.new(1,10,1,-70)
        fr.BackgroundColor3=Color3.fromRGB(20,20,40)
        fr.BackgroundTransparency=0.2
        fr.BorderSizePixel=0
        fr.Parent=notifGui
        local fc=s("UICorner");fc.CornerRadius=UDim.new(0,8);fc.Parent=fr
        local lb=s("TextLabel")
        lb.Size=UDim2.new(1,0,1,0)
        lb.BackgroundTransparency=1
        lb.Text=text
        lb.TextColor3=Color3.fromRGB(255,255,255)
        lb.TextSize=14
        lb.Font=Enum.Font.GothamBold
        lb.Parent=fr
        local sd=s("Sound")
        sd.SoundId="rbxassetid://9120376790"
        sd.Volume=0.5
        sd.Parent=fr
        pcall(function()sd:Play()end)
        fr.Position=UDim2.new(1,10,1,-70)
        local goal={Position=UDim2.new(1,-320,1,-70)}
        local ti=TweenInfo.new(0.5,Enum.EasingStyle.Quad,Enum.EasingDirection.Out)
        local tw=tween:Create(fr,ti,goal)
        tw:Play()
        wait(3)
        local goal2={Position=UDim2.new(1,10,1,-70)}
        local tw2=tween:Create(fr,ti,goal2)
        tw2:Play()
        wait(0.5)
        fr:Destroy()
    end)
end

notify("Script Unlocked")

-- ===== ДИАЛОГ КЛЮЧА =====
local function checkKey()
    local dialog=s("ScreenGui")
    dialog.Name="KeyDialog"
    dialog.ResetOnSpawn=false
    dialog.Parent=g
    local fr=s("Frame")
    fr.Size=UDim2.new(0,350,0,180)
    fr.Position=UDim2.new(0.5,-175,0.5,-90)
    fr.BackgroundColor3=Color3.fromRGB(20,20,40)
    fr.BackgroundTransparency=0.2
    fr.BorderSizePixel=0
    fr.Parent=dialog
    local fc=s("UICorner");fc.CornerRadius=UDim.new(0,12);fc.Parent=fr
    local lb=s("TextLabel")
    lb.Size=UDim2.new(1,0,0,40)
    lb.Position=UDim2.new(0,0,0,10)
    lb.BackgroundTransparency=1
    lb.Text="Введите ключ:"
    lb.TextColor3=Color3.fromRGB(255,255,255)
    lb.TextSize=18
    lb.Font=Enum.Font.GothamBold
    lb.Parent=fr
    local box=s("TextBox")
    box.Size=UDim2.new(0.8,0,0,35)
    box.Position=UDim2.new(0.1,0,0.3,0)
    box.BackgroundColor3=Color3.fromRGB(40,40,60)
    box.TextColor3=Color3.fromRGB(255,255,255)
    box.TextSize=14
    box.Font=Enum.Font.Gotham
    box.ClearTextOnFocus=false
    box.Parent=fr
    local bc=s("UICorner");bc.CornerRadius=UDim.new(0,6);bc.Parent=box
    local btn=s("TextButton")
    btn.Size=UDim2.new(0.4,0,0,35)
    btn.Position=UDim2.new(0.3,0,0.65,0)
    btn.BackgroundColor3=Color3.fromRGB(0,200,80)
    btn.Text="Войти"
    btn.TextColor3=Color3.fromRGB(255,255,255)
    btn.TextSize=14
    btn.Font=Enum.Font.GothamBold
    btn.BorderSizePixel=0
    btn.Parent=fr
    local bcor=s("UICorner");bcor.CornerRadius=UDim.new(0,6);bcor.Parent=btn
    local result=false
    btn.MouseButton1Click:Connect(function()
        local entered=box.Text
        if isValidKey(entered) then
            result=true
            dialog:Destroy()
            if entered==MASTER_KEY then
                notify("Мастер-ключ принят! Вечный доступ.")
            else
                notify("Временный ключ принят! 24 часа.")
            end
        else
            box.Text="Неверный ключ или время истекло"
            box.TextColor3=Color3.fromRGB(255,50,50)
            wait(2)
            box.Text=""
            box.TextColor3=Color3.fromRGB(255,255,255)
        end
    end)
    repeat wait() until result==true or not dialog.Parent
    return result
end
if not checkKey() then return end

-- ===== ПЕРЕМЕННЫЕ =====
local m={fly=false,god=false,rpg=false,mass=false,inf=false,noc=false,aim=false,esp=false,hitbox=false,rpgCircle=false,rpgClick=false,swastika=false,instant=true,spin=false,bunny=false,vfly=false,autofarm=false,target=false}
local fs=50;local bv,bg;local aimT=nil;local rpgRate=0.05;local circleRadius=150;local espList={};local hp="Head";local click=false;local rpgE=nil;local instE=nil;local godC={};local spinConn=nil;local bunnyConn=nil;local vflyConn=nil;local farmConn=nil;local targetConn=nil
local targetPlayer=nil;local targetRate=0.05;local targetAmount=3

local function gRPG()
    local r=u("ReplicatedStorage")
    return r:FindFirstChild("Events")and r.Events:FindFirstChild("RPG_Fire")or r:FindFirstChild("RPG_Fire")or r:FindFirstChild("FireRPG")or r:FindFirstChild("RemoteEvent")and r.RemoteEvent:FindFirstChild("RPG")
end
local function gInst()
    local r=u("ReplicatedStorage")
    return r:FindFirstChild("Events")and r.Events:FindFirstChild("InstantRPG")or r:FindFirstChild("InstantRPG")or r:FindFirstChild("HitRPG")or r:FindFirstChild("RemoteEvent")and r.RemoteEvent:FindFirstChild("InstantDamage")or r:FindFirstChild("DamageEvent")
end
rpgE=gRPG();instE=gInst()

local function fRPG(pos)
    if m.instant and instE then pcall(function()instE:FireServer(pos or Vector3.new(0,0,0))end)
    elseif rpgE then pcall(function()rpgE:FireServer()end) end
end

-- ===== ФУНКЦИИ =====
local function sc(fn,...)local a={...}return xpcall(function()return fn(unpack(a))end,function(err)warn("[A]: "..tostring(err))return nil end)end

local function tGod()sc(function()m.god=not m.god;local c=p.Character;if not c then return end;local h=c:FindFirstChild("Humanoid");if not h then return end;for _,v in pairs(godC)do pcall(function()v:Disconnect()end)end;godC={};if m.god then local c1=h:GetPropertyChangedSignal("Health"):Connect(function()if h.Health<100 then pcall(function()h.Health=100 end)end end);table.insert(godC,c1);local c2=h:GetPropertyChangedSignal("FloorMaterial"):Connect(function()pcall(function()if h.FloorMaterial and h.Health<100 then h.Health=100 end end)end);table.insert(godC,c2);local c3=h:GetPropertyChangedSignal("Sit"):Connect(function()pcall(function()h.Breath=100;h.BreathTime=0 end)end);table.insert(godC,c3);local c4=rs.Heartbeat:Connect(function()if m.god and h then pcall(function()h.Breath=100;h.BreathTime=0;if h.Health<100 then h.Health=100 end end)end end);table.insert(godC,c4);local ff=c:FindFirstChild("ForceField")or s("ForceField");ff.Parent=c;local c5=h:GetPropertyChangedSignal("BreakJointsOnDeath"):Connect(function()if m.god and h.Health<100 then pcall(function()h.Health=100 end)end end);table.insert(godC,c5);c.ChildAdded:Connect(function(v)if v:IsA("VehicleSeat")or v:IsA("Seat")then pcall(function()v:SetAttribute("GodMode",true)end)end end);notify("God: ON")else local ff=c:FindFirstChild("ForceField");if ff then ff:Destroy()end;notify("God: OFF")end end)end
local function tFly()sc(function()m.fly=not m.fly;local c=p.Character;if not c then return end;local r=c:FindFirstChild("HumanoidRootPart");if not r then return end;if m.fly then bg=s("BodyGyro");bg.P=9e4;bg.D=500;bg.MaxTorque=Vector3.new(9e9,9e9,9e9);bg.CFrame=r.CFrame;bg.Parent=r;bv=s("BodyVelocity");bv.Velocity=Vector3.new(0,0,0);bv.MaxForce=Vector3.new(9e9,9e9,9e9);bv.Parent=r;local c1;c1=rs.Heartbeat:Connect(function()if not m.fly then c1:Disconnect()return end;local d=Vector3.new(0,0,0);if input:IsKeyDown(Enum.KeyCode.W)then d=d+r.CFrame.LookVector end;if input:IsKeyDown(Enum.KeyCode.S)then d=d-r.CFrame.LookVector end;if input:IsKeyDown(Enum.KeyCode.A)then d=d-r.CFrame.RightVector end;if input:IsKeyDown(Enum.KeyCode.D)then d=d+r.CFrame.RightVector end;if input:IsKeyDown(Enum.KeyCode.Space)then d=d+Vector3.new(0,1,0)end;if input:IsKeyDown(Enum.KeyCode.LeftShift)then d=d-Vector3.new(0,1,0)end;if d.Magnitude>0 then bv.Velocity=d.Unit*fs else bv.Velocity=Vector3.new(0,0,0)end;bg.CFrame=r.CFrame end);notify("Fly: ON")else if bg then bg:Destroy()end;if bv then bv:Destroy()end;notify("Fly: OFF")end end)end
local function tNoc()sc(function()m.noc=not m.noc;local c=p.Character;if not c then return end;if m.noc then for _,v in pairs(c:GetDescendants())do if v:IsA("BasePart")then pcall(function()v.CanCollide=false end)end end;local c1;c1=c.DescendantAdded:Connect(function(v)if v:IsA("BasePart")and m.noc then pcall(function()v.CanCollide=false end)end end)else for _,v in pairs(c:GetDescendants())do if v:IsA("BasePart")then pcall(function()v.CanCollide=true end)end end end;notify("Noclip: "..(m.noc and "ON" or "OFF"))end)end
local function tRPG()
    sc(function()
        m.rpg=not m.rpg
        if m.rpg then
            spawn(function()
                while m.rpg do
                    local c=p.Character
                    if c and c:FindFirstChild("HumanoidRootPart") then
                        local mp=input:GetMouseLocation()
                        local ray, hitPos
                        pcall(function()
                            ray = ws:Raycast(cam.CFrame.Position, cam:ScreenPointToRay(mp.X, mp.Y).Direction * 500)
                        end)
                        if ray then
                            hitPos = ray.Position
                        else
                            hitPos = cam.CFrame.Position + cam:ScreenPointToRay(mp.X, mp.Y).Direction * 200
                        end
                        fRPG(hitPos)
                    end
                    wait(rpgRate)
                end
            end)
        end
        notify("RPG Spam: "..(m.rpg and "ON" or "OFF"))
    end)
end
local function tMass()sc(function()m.mass=not m.mass;if m.mass then spawn(function()while m.mass do local t={};for _,v in pairs(pl:GetPlayers())do if v~=p and v.Character and v.Character:FindFirstChild("HumanoidRootPart")then local tp=v.Character:FindFirstChild(hp)or v.Character.HumanoidRootPart;table.insert(t,tp)end end;for _,tr in pairs(t)do local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then local r=c.HumanoidRootPart;pcall(function()cam.CFrame=CFrame.new(r.Position,tr.Position)end);fRPG(tr.Position);wait(rpgRate)end end;wait(0.3)end end)end;notify("Mass Kill: "..(m.mass and "ON" or "OFF"))end)end
local function tInf()sc(function()m.inf=not m.inf;local c=p.Character;if not c then return end;local function a(v)if v:IsA("Tool")or v:IsA("Weapon")then if m.inf then pcall(function()v:SetAttribute("Ammo",math.huge);v:SetAttribute("MaxAmmo",math.huge);v:SetAttribute("ReloadTime",0);v.Ammo=math.huge;v.MaxAmmo=math.huge;v.ReloadTime=0 end)end end end;for _,v in pairs(c:GetDescendants())do a(v)end;for _,v in pairs(p.Backpack:GetDescendants())do a(v)end;c.ChildAdded:Connect(a);p.Backpack.ChildAdded:Connect(a);notify("Inf Ammo: "..(m.inf and "ON" or "OFF"))end)end
local function tAim()sc(function()m.aim=not m.aim;if m.aim then circleF.Visible=true;spawn(function()while m.aim do local c1=nil;local d1=math.huge;for _,v in pairs(pl:GetPlayers())do if v~=p and v.Character and v.Character:FindFirstChild("HumanoidRootPart")and v.Character:FindFirstChild("Humanoid")and v.Character.Humanoid.Health>0 then local tp=v.Character:FindFirstChild(hp)or v.Character.HumanoidRootPart;local d=(tp.Position-cam.CFrame.Position).Magnitude;if d<d1 then d1=d;c1=tp end end end;aimT=c1;if c1 then local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then pcall(function()cam.CFrame=CFrame.new(cam.CFrame.Position,c1.Position)end)end end;wait(0.02)end end)else circleF.Visible=false end;notify("AimBot: "..(m.aim and "ON" or "OFF"))end)end
local function tRPGCircle()sc(function()m.rpgCircle=not m.rpgCircle;if m.rpgCircle then spawn(function()while m.rpgCircle do if m.aim then local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then local r=c.HumanoidRootPart;local center=cam.CFrame.Position;for _,v in pairs(pl:GetPlayers())do if v~=p and v.Character and v.Character:FindFirstChild("HumanoidRootPart")then local tp=v.Character:FindFirstChild(hp)or v.Character.HumanoidRootPart;local d=(tp.Position-center).Magnitude;if d<=circleRadius then pcall(function()cam.CFrame=CFrame.new(r.Position,tp.Position)end);fRPG(tp.Position);wait(rpgRate)end end end end end;wait(0.05)end end)end;notify("RPG Circle: "..(m.rpgCircle and "ON" or "OFF"))end)end
local function tRPGClick()sc(function()m.rpgClick=not m.rpgClick;if m.rpgClick then spawn(function()while m.rpgClick do if click then local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then local r=c.HumanoidRootPart;local mp=input:GetMouseLocation();local ray=pcall(function()return ws:Raycast(cam.CFrame.Position,cam:ScreenPointToRay(mp.X,mp.Y).Direction*500)end);local hp2=ray and ray.Position or cam.CFrame.Position+cam.CFrame.LookVector*200;fRPG(hp2)end;wait(rpgRate)end;wait(0.01)end end)end;notify("RPG Click: "..(m.rpgClick and "ON" or "OFF"))end)end
local function tSwastika()sc(function()m.swastika=not m.swastika;if m.swastika then spawn(function()while m.swastika do local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then local r=c.HumanoidRootPart;local mp=input:GetMouseLocation();local ray=pcall(function()return ws:Raycast(cam.CFrame.Position,cam:ScreenPointToRay(mp.X,mp.Y).Direction*500)end);local hp2=ray and ray.Position or cam.CFrame.Position+cam.CFrame.LookVector*200;local pts={};local sz=30;local center=hp2;for i=-2,2 do if i~=0 then table.insert(pts,center+Vector3.new(i*sz,0,0));table.insert(pts,center+Vector3.new(0,0,i*sz))end end;table.insert(pts,center+Vector3.new(2*sz,0,sz));table.insert(pts,center+Vector3.new(2*sz,0,2*sz));table.insert(pts,center+Vector3.new(sz,0,2*sz));table.insert(pts,center+Vector3.new(-2*sz,0,-sz));table.insert(pts,center+Vector3.new(-2*sz,0,-2*sz));table.insert(pts,center+Vector3.new(-sz,0,-2*sz));table.insert(pts,center+Vector3.new(-sz,0,2*sz));table.insert(pts,center+Vector3.new(-2*sz,0,2*sz));table.insert(pts,center+Vector3.new(-2*sz,0,sz));table.insert(pts,center+Vector3.new(sz,0,-2*sz));table.insert(pts,center+Vector3.new(2*sz,0,-2*sz));table.insert(pts,center+Vector3.new(2*sz,0,-sz));for _,pt in pairs(pts)do pcall(function()cam.CFrame=CFrame.new(r.Position,pt)end);fRPG(pt);wait(rpgRate)end end;wait(0.5)end end)end;notify("Swastika: "..(m.swastika and "ON" or "OFF"))end)end
local function tESP()sc(function()m.esp=not m.esp;if m.esp then spawn(function()while m.esp do for _,v in pairs(pl:GetPlayers())do if v~=p and v.Character and v.Character:FindFirstChild("HumanoidRootPart")then local tp=v.Character:FindFirstChild(hp)or v.Character.HumanoidRootPart;local pos,on=pcall(function()return cam:WorldToViewportPoint(tp.Position)end);if on and pos then if not espList[v.Name]then local el=s("TextLabel");el.Size=UDim2.new(0,200,0,20);el.Position=UDim2.new(0,pos.X-100,0,pos.Y-10);el.BackgroundColor3=Color3.fromRGB(255,0,0);el.BackgroundTransparency=0.5;el.Text=v.Name.." | "..math.floor((v.Character.HumanoidRootPart.Position-cam.CFrame.Position).Magnitude).."m";el.TextColor3=Color3.fromRGB(255,255,255);el.TextSize=14;el.Font=Enum.Font.GothamBold;el.Parent=circleGui;espList[v.Name]=el end;pcall(function()espList[v.Name].Position=UDim2.new(0,pos.X-100,0,pos.Y-10)end)else if espList[v.Name]then pcall(function()espList[v.Name]:Destroy()end);espList[v.Name]=nil end end end end;wait(0.05)end end)else for _,v in pairs(espList)do pcall(function()v:Destroy()end)end;espList={}end;notify("ESP: "..(m.esp and "ON" or "OFF"))end)end
local function tHitbox()sc(function()m.hitbox=not m.hitbox;notify("Hitbox: "..(m.hitbox and "ON" or "OFF"))end)end
local function tInstant()sc(function()m.instant=not m.instant;notify("Instant Hit: "..(m.instant and "ON" or "OFF"))end)end
local function tSpin()sc(function()m.spin=not m.spin;if m.spin then if spinConn then spinConn:Disconnect()end;spinConn=rs.Heartbeat:Connect(function()local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then c.HumanoidRootPart.CFrame=c.HumanoidRootPart.CFrame*CFrame.Angles(0,0.05,0)end end);notify("Spin: ON")else if spinConn then spinConn:Disconnect();spinConn=nil end;notify("Spin: OFF")end end)end
local function tBunny()sc(function()m.bunny=not m.bunny;if m.bunny then if bunnyConn then bunnyConn:Disconnect()end;bunnyConn=rs.Heartbeat:Connect(function()local c=p.Character;if c and c:FindFirstChild("Humanoid")then local h=c.Humanoid;if h.MoveDirection.Magnitude>5 and h.FloorMaterial~=Enum.Material.Air then h.Jump=true end end end);notify("Bunny Hop: ON")else if bunnyConn then bunnyConn:Disconnect();bunnyConn=nil end;notify("Bunny Hop: OFF")end end)end
local function tVfly()sc(function()m.vfly=not m.vfly;if m.vfly then if vflyConn then vflyConn:Disconnect()end;vflyConn=rs.Heartbeat:Connect(function()local c=p.Character;if c and c:FindFirstChild("Humanoid")and c.Humanoid.SeatPart then local seat=c.Humanoid.SeatPart;local vehicle=seat.Parent;if vehicle and vehicle:IsA("Model")then local root=vehicle:FindFirstChild("PrimaryPart")or seat;local bv=vehicle:FindFirstChild("BodyVelocity")or s("BodyVelocity");if not bv.Parent then bv.MaxForce=Vector3.new(9e9,9e9,9e9);bv.Velocity=Vector3.new(0,0,0);bv.Parent=vehicle end;local d=Vector3.new(0,0,0);if input:IsKeyDown(Enum.KeyCode.W)then d=d+root.CFrame.LookVector end;if input:IsKeyDown(Enum.KeyCode.S)then d=d-root.CFrame.LookVector end;if input:IsKeyDown(Enum.KeyCode.A)then d=d-root.CFrame.RightVector end;if input:IsKeyDown(Enum.KeyCode.D)then d=d+root.CFrame.RightVector end;if input:IsKeyDown(Enum.KeyCode.Space)then d=d+Vector3.new(0,1,0)end;if input:IsKeyDown(Enum.KeyCode.LeftShift)then d=d-Vector3.new(0,1,0)end;if d.Magnitude>0 then bv.Velocity=d.Unit*fs else bv.Velocity=Vector3.new(0,0,0)end end end end);notify("Vehicle Fly: ON")else if vflyConn then vflyConn:Disconnect();vflyConn=nil end;local c=p.Character;if c and c:FindFirstChild("Humanoid")and c.Humanoid.SeatPart then local seat=c.Humanoid.SeatPart;local vehicle=seat.Parent;if vehicle then local bv=vehicle:FindFirstChild("BodyVelocity");if bv then bv:Destroy()end end end;notify("Vehicle Fly: OFF")end end)end
local function tFarm()sc(function()m.autofarm=not m.autofarm;if m.autofarm then if farmConn then farmConn=nil end;farmConn=spawn(function()while m.autofarm do local c=p.Character;if c and c:FindFirstChild("HumanoidRootPart")then local root=c.HumanoidRootPart;local closest=nil;local dist=math.huge;for _,v in pairs(ws:GetDescendants())do if v:IsA("Part")and(v.Name:match("Crate")or v.Name:match("Drop")or v.Name:match("Supply")or v.Name:match("Oil"))then local d=(v.Position-root.Position).Magnitude;if d<dist then dist=d;closest=v end end end;if closest then root.CFrame=CFrame.new(closest.Position+Vector3.new(0,5,0));wait(0.5);local rs=u("ReplicatedStorage");local collect=rs:FindFirstChild("Collect")or rs:FindFirstChild("CollectCrate");if collect then pcall(function()collect:FireServer(closest)end)end end end;wait(1)end end);notify("Auto Farm: ON")else if farmConn then farmConn=nil end;notify("Auto Farm: OFF")end end)end

-- TARGET UI
local targetGui=nil;local targetList=nil;local targetStatus=nil;local targetBtn=nil
local function createTargetUI()
    if targetGui then targetGui:Destroy()end
    targetGui=s("ScreenGui");targetGui.Name="TargetUI";targetGui.ResetOnSpawn=false;targetGui.Parent=g
    local fr=s("Frame");fr.Size=UDim2.new(0,300,0,400);fr.Position=UDim2.new(0.5,-150,0.5,-200);fr.BackgroundColor3=Color3.fromRGB(20,20,40);fr.BackgroundTransparency=0.2;fr.BorderSizePixel=0;fr.Parent=targetGui;local fc=s("UICorner");fc.CornerRadius=UDim.new(0,12);fc.Parent=fr
    local ti=s("TextLabel");ti.Size=UDim2
