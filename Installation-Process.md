# How do you install Lorainne?

## First Method: Run Executables

1. Go to https://github.com/CraftYun83/Lorainne/releases
2. Go to the latest release
3. Click on the executable for your OS (This will download it)
4. Run the executable (the way to do this may vary based on your OS)

## Second Method: Run NodeJS Source Code

1. Download lorainne.js
- Go to https://github.com/CraftYun83/Lorainne
- Press on "lorainne.js"
- Press on raw (top right of code viewer)
- Right click & "Save as"

2. Start a terminal in the directory you saved lorainne.js and type the following commands:
```
>> npm install minecraft-protocol request-promise
>> node lorainne.js
```
3. A new file called "config.json" will be created in the same folder.
4. Edit the file and change "microsoftEMAIL" property to your Minecraft/Microsoft email address.
5. Change "version" to your desired Minecraft version.
6. Now run
```
>> node lorainne.js
```
7. It should prompt you to login through Microsoft, and just follow the steps.
8. After logging in, you should be able to log in to Hypixel using "localhost" (instead of mc.hypixel.net)
9. Good luck!