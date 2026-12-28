# Novacore
NovaCore/
├── src/
│   ├── init.lua
│   ├── Logger.lua
│   ├── Event.lua
│   └── Cooldown.lua
├── examples/
│   └── Novacore.server.lua
├── README.md
└── LICENSE

local Logger = {}

local PREFIX = "[NovaCore]"

function Logger.Info(message)
    print(PREFIX .. " [INFO] " .. tostring(message))
end

function Logger.Warn(message)
    warn(PREFIX .. " [WARN] " .. tostring(message))
end

function Logger.Error(message)
    warn(PREFIX .. " [ERROR] " .. tostring(message))
end

return Logger

local Event = {}
Event.__index = Event

function Event.new()
    return setmetatable({
        listeners = {}
    }, Event)
end

function Event:Connect(callback)
    assert(type(callback) == "function", "Callback must be a function")

    local connection = {
        Connected = true
    }

    function connection:Disconnect()
        self.Connected = false
    end

    table.insert(self.listeners, {
        callback = callback,
        connection = connection
    })

    return connection
end

function Event:Fire(...)
    for _, listener in ipairs(self.listeners) do
        if listener.connection.Connected then
            listener.callback(...)
        end
    end
end

return Event

local Cooldown = {}

local active = {}

function Cooldown.Check(key, duration)
    local now = os.clock()
    local expires = active[key]

    if expires and now < expires then
        return false
    end

    active[key] = now + duration
    return true
end

function Cooldown.Clear(key)
    active[key] = nil
end

return Cooldown

local ReplicatedStorage = game:GetService("ReplicatedStorage")

local NovaCore = require(
    ReplicatedStorage:WaitForChild("NovaCore")
)

NovaCore.Logger.Info("NovaCore initialized!")

local event = NovaCore.Event.new()

event:Connect(function(playerName)
    NovaCore.Logger.Info(playerName .. " triggered an event!")
end)

event:Fire("Developer")




