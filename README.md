# LUA-FILE-ORGANIZER-AND-BACKUP-SYSTEM-
LUA
-- ==========================================
-- SMARTSORT - LUA FILE ORGANIZER SYSTEM
-- ==========================================

local lfs = require("lfs")

local LOG_FILE = "smartsort_log.txt"

-- ===============================
-- WRITE LOG
-- ===============================
local function writeLog(message)
    local file = io.open(LOG_FILE, "a")
    file:write(os.date("[%Y-%m-%d %H:%M:%S] ") .. message .. "\n")
    file:close()
end

-- ===============================
-- CREATE DIRECTORY IF NOT EXISTS
-- ===============================
local function createDir(path)
    if not lfs.attributes(path, "mode") then
        lfs.mkdir(path)
        writeLog("Created directory: " .. path)
    end
end

-- ===============================
-- MOVE FILE
-- ===============================
local function moveFile(src, dest)
    os.rename(src, dest)
    writeLog("Moved: " .. src .. " -> " .. dest)
end

-- ===============================
-- GET FILE EXTENSION
-- ===============================
local function getExtension(filename)
    return filename:match("^.+(%..+)$")
end

-- ===============================
-- ORGANIZE FILES
-- ===============================
local function organize(path)
    print("Scanning directory: " .. path)

    local folders = {
        Images = {".jpg", ".png", ".jpeg", ".gif"},
        Videos = {".mp4", ".avi", ".mkv"},
        Docs   = {".pdf", ".docx", ".txt"},
        Code   = {".lua", ".py", ".c", ".cpp", ".js"},
        Others = {}
    }

    for folder, _ in pairs(folders) do
        createDir(path .. "/" .. folder)
    end

    local stats = {}
    for folder in pairs(folders) do
        stats[folder] = 0
    end

    for file in lfs.dir(path) do
        if file ~= "." and file ~= ".." then
            local fullPath = path .. "/" .. file
            local attr = lfs.attributes(fullPath)

            if attr.mode == "file" then
                local ext = getExtension(file)
                local moved = false

                if ext then
                    for folder, extensions in pairs(folders) do
                        for _, v in ipairs(extensions) do
                            if ext:lower() == v then
                                moveFile(fullPath, path .. "/" .. folder .. "/" .. file)
                                stats[folder] = stats[folder] + 1
                                moved = true
                                break
                            end
                        end
                        if moved then break end
                    end
                end

                if not moved then
                    moveFile(fullPath, path .. "/Others/" .. file)
                    stats["Others"] = stats["Others"] + 1
                end
            end
        end
    end

    print("\n📊 ORGANIZATION COMPLETE!")
    for folder, count in pairs(stats) do
        print(folder .. ": " .. count .. " files moved")
    end

    writeLog("Organization completed")
end

-- ===============================
-- BACKUP SYSTEM
-- ===============================
local function backup(source, destination)
    createDir(destination)

    for file in lfs.dir(source) do
        if file ~= "." and file ~= ".." then
            local src = source .. "/" .. file
            local dest = destination .. "/" .. file
            os.rename(src, dest)
        end
    end

    print("Backup completed successfully!")
    writeLog("Backup from " .. source .. " to " .. destination)
end

-- ===============================
-- MAIN MENU
-- ===============================
while true do
    print("\n========== SMARTSORT ==========")
    print("1. Organize Directory")
    print("2. Backup Directory")
    print("3. Exit")
    print("Choose option:")
    local choice = io.read()

    if choice == "1" then
        print("Enter directory path:")
        local path = io.read()
        organize(path)

    elseif choice == "2" then
        print("Enter source path:")
        local source = io.read()
        print("Enter backup destination path:")
        local destination = io.read()
        backup(source, destination)

    elseif choice == "3" then
        print("Exiting SmartSort...")
        break

    else
        print("Invalid option!")
    end
end
