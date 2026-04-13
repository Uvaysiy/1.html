<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <title>Minecraft Modlar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #1a2a1f;
            color: #eee;
            padding: 20px;
        }
        .mod-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .mod-card {
            background: #2e3b2c;
            border-radius: 10px;
            padding: 15px;
            border-left: 5px solid #f5a623;
        }
        .mod-title {
            font-size: 1.4em;
            color: #f5a623;
        }
        .mod-version {
            font-size: 0.9em;
            color: #aaa;
        }
        .mod-desc {
            margin: 10px 0;
        }
        .download-link {
            background: #f5a623;
            color: #1a2a1f;
            padding: 8px 15px;
            text-decoration: none;
            border-radius: 20px;
            display: inline-block;
            font-weight: bold;
        }
        .search-box {
            width: 100%;
            padding: 10px;
            margin: 20px 0;
            border-radius: 25px;
            border: none;
            background: #3e5540;
            color: white;
            font-size: 16px;
        }
    </style>
</head>
<body>
<h1>🧩 Minecraft Modlar (filtirlash bilan)</h1>
<input type="text" id="search" class="search-box" placeholder="Mod qidirish...">

<div class="mod-grid" id="mod-list"></div>

<script>
    const mods = [
        { name: "OptiFine", version: "1.21", desc: "FPS yaxshilaydi va shaderlar qoʻshadi", url: "https://optifine.net" },
        { name: "JEI", version: "1.21", desc: "Crafting retseptlarini koʻrsatadi", url: "https://www.curseforge.com/minecraft/mc-mods/jei" },
        { name: "Minimap", version: "1.20", desc: "Kichik xarita qoʻshadi", url: "https://www.curseforge.com/minecraft/mc-mods/xaeros-minimap" },
        { name: "Create", version: "1.19", desc: "Mexanizmlar va avtomatlashtirish", url: "https://modrinth.com/mod/create" }
    ];

    function displayMods(filter = "") {
        const container = document.getElementById('mod-list');
        container.innerHTML = '';
        const filtered = mods.filter(m => m.name.toLowerCase().includes(filter.toLowerCase()) || m.desc.toLowerCase().includes(filter.toLowerCase()));
        
        filtered.forEach(mod => {
            container.innerHTML += `
                <div class="mod-card">
                    <div class="mod-title">${mod.name}</div>
                    <div class="mod-version">Versiya: ${mod.version}</div>
                    <div class="mod-desc">${mod.desc}</div>
                    <a href="${mod.url}" target="_blank" class="download-link">Yuklab olish</a>
                </div>
            `;
        });
    }

    document.getElementById('search').addEventListener('input', (e) => displayMods(e.target.value));
    displayMods();
</script>
</body>
</html>
