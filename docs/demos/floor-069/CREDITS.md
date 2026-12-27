---
floor: 69
ai_assisted: true
ai_role: "Claude 依層主指示寫程式與 Blender 腳本、整理來源；已由層主審校（2026-12-27）"
human_curator: "@luckystar7810"
human_reviewed: true
---

# 第 69 層試走版：素材來源與授權

程式碼採 MIT，素材採 CC BY-SA 4.0，與本專案相同。three.js r170 從 jsDelivr 載入。

| 內容 | 檔案 | 來源 |
| :--- | :--- | :--- |
| 建築、爐心、圍牆、座檯巨石、迷宮石碑與石像、狼洞 | `models/f069_arch_*`、`models/f069_prop_*` | 原創，@luckystar7810 指示，Claude 寫 Blender 腳本產生 |
| 四十把兵器、冰柱 | `models/f069_prop_weapons.glb`、`models/weapons_*`、`models/burst_*`、`models/trim_*` | 原創，同上 |
| 地形、雪地、石板、松樹 | `ground/`、`pines/` | 原創，腳本產生 |
| 轉移門的紋章與光柱 | `f069_town_fx.js` | 改自第 1 層 `docs/demos/floor-001/town-world.js` |
| 招牌字型 | 已轉成模型 | Cinzel，SIL OFL 1.1 |
| 霜鈴 | `models/f069_char_sorin.glb` | 原創造型；設定圖由本機 ComfyUI（Z-Image Turbo）依層主指示產生，模型由腳本產生。姿勢換算自 Quaternius 通用動作庫（CC0）；走路參考 CMU 動作捕捉資料庫（mocap.cs.cmu.edu）的平均曲線 |
| 霜鬃狼 | `models/f069_monster_wolf.glb` | 改作自 `docs/shared/models/monsters/monster_wasteland_dire_wolf.glb`，CC BY-SA 4.0；減面、重做骨架與動作 |
| 遊蕩兵鎧 | `models/f069_monster_armor.glb` | 改作自 `docs/shared/models/monsters/monster_living_heavy_knight.glb`，CC BY-SA 4.0；減面、重做骨架與動作 |
| 冰原熊 | `models/f069_monster_bear.glb` | 參考圖由本機 ComfyUI 產生，TRELLIS2 轉成 3D，再加骨架與動作 |

**待核對**：兩個共用模型的原作者在素材庫裡是「待查」；冰原熊與霜鈴所用生成模型的授權條款還沒逐條核對。
