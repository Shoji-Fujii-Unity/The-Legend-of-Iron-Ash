# The Legend of Iron Ash

**日本語** · [English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文)

> **The Legend of Iron Ash** — 戦争の霧のあるポケットRTS / a pocket RTS **with fog of war** / 带战争之雾的掌上即时战略 / 帶戰爭之霧的掌上即時戰略

`index.html` 1ファイルで動くブラウザRTS **「The Legend of Iron Ash」v4.1**です。
戦争の霧・攻城兵器・研究・∞無限防衛・コントロールグループに加え、**30ステージ**・**16兵種**・**13建物**・**10研究**・**8バイオーム**を搭載。地形生成・演出は外部ライブラリ（CDN）で強化し、オフラインでも内蔵フォールバックで完全に遊べます。セーブはブラウザの `localStorage` に保存されます。

---

## 日本語

### 主な特徴・v4.1 の改良点

| 要素 | 内容 |
|---|---|
| 🗺 **30ステージ + ∞無限防衛** | STAGE1〜30 + ∞無限防衛。8種のバイオーム地形（深森・陽光街道・蒼霧尾根・黄昏荒野・灰の荒原・鉄霧要塞・溶岩灰原・蝕月の荒野）と段階的に進化する敵構成 |
| 🎨 **ビジュアル強化** | 全16兵種の高精細ドット絵（ワイバーン飛行アニメ含む）、等高線＆法線陰影つき地形レリーフ、大気の陽光/月光シャフト、全13建物の稼働ディテール（鉄要塞の追尾バリスタ・灰燼の灯台の探査光など）、動的加算ライティング、選択ユニットの移動・照準ライン |
| 🎵 **サウンド & 動的オーケストラBGM** | Web Audio による和声厳密設計の3楽章＋タイトル動的管弦楽BGM（タイトル＆高原行軍 Dドリアン／灰燼戦線 Aマイナー／鉄の伝説・無限防衛 Eマイナー）。聖歌コーラス・スピッカート弦・金床打撃・戦太鼓が戦況に応じて変化＋飛竜火球・灰燼鋼矢・重バリスタなどの専用SE |
| 🏇 **兵種（16種）** | 労働者・民兵・槍兵・弓兵・斥候騎兵・弓騎兵・重騎兵・鎧歩兵・火焔兵・具足騎兵・投石機・砲兵・**灰燼レンジャー**・**鉄の狂戦士**・**ワイバーン騎兵**・英雄 |
| ⚒ **建物（13種）** | 本城・兵舎・弓矢場・馬小屋・鍛冶場・器械工場・砲術場・鉱山坑道・農場・監視塔・**戦技学院**・**鉄要塞**・**灰燼の灯台** |
| ✦ **研究（10種）** | 製鉄 / 石工 / 斥候 / 錬金術 / 鋳造 / 弾道学 / 騎術 / **野戦戦術** / **聖域** / **工学** |
| 🌫 **戦争の霧** | 視界はユニット・建物ごとに異なり、斥候騎兵や灰燼の灯台が最広視界。自動移動は未探索地へ進まず、探索にはユーザーの移動指示が必要。`F` キーまたは HUD の 🌫 で切替 |
| ⧉ **コントロールグループ** | `Shift+1〜4` で登録、`1〜4` で呼び出し、同キー2回でカメラ移動 |
| 🎬 **演出** | ステージ開始バナー演出、GSAP によるUIアニメ、勝利時の canvas-confetti |
| 💾 **セーブ** | `Ironveil2_save_v1` に保存（旧 `Ironveil_save_v1` からの自動移行に対応） |

### ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | ゲーム本体（これ1ファイルで完結・外部ライブラリはCDNから読込） |
| `README.md` | ゲーム仕様・操作ガイド（4言語対応） |

### 遊び方

1. `index.html` をブラウザで開く（スマホは**横画面**推奨、縦画面対応）
2. 「ゲーム開始」→ ステージを選択（最後の **∞ 無限防衛** は最初から遊べます）
3. 本城（★）を中心に開拓 → 偵察 → 編成・研究 → 攻略

**目標** … ⚔殲滅 / 🛡防衛 / ⏳破壊（制限時間内に敵本城を全て破壊） / ∞無限防衛（力尽きるまで押し寄せる敵波を凌ぎ続ける）。敵本城を全て破壊すると即勝利、自軍本城が全て壊されると敗北。目標時間と損失上限を満たすと ★×3。

### 兵種（16種）

| 兵種 | コスト | 時間 | HP | 攻撃 | 射程 | 視界 | 特徴 |
|---|---|---|---|---|---|---|---|
| 労働者 | 50 | 6s | 45 | 3 | 14 | 95 | 採掘・建設・修理 |
| 民兵 | 70 | 7s | 64 | 9 | 16 | 120 | 弓兵に強い |
| 槍兵 | 100 | 9s | 90 | 13 | 20 | 120 | **騎兵・攻城に強い** |
| 弓兵 | 110 | 9s | 55 | 8 | 110 | 150 | 建物に強い |
| 斥候騎兵 | 130 | 10s | 85 | 8 | 18 | **215** | 最速・最広視界 |
| **弓騎兵** | 230 | 15s | 95 | 10 | **105** | 160 | 馬上射撃・弓兵/建物に強い（人口2） |
| 重騎兵 | 200 | 14s | 140 | 16 | 18 | 145 | 歩兵・弓兵に強い（人口2） |
| **鎧歩兵** | 190 | 15s | 170 | 12 | 18 | 120 | 装甲2・弓兵に強い（人口2） |
| **火焔兵** | 175 | 13s | 80 | 16 | 62 | 120 | 火器・近接歩兵/攻城に強い |
| 具足騎兵 | 340 | 20s | 240 | 22 | 18 | 140 | 装甲3・歩兵/弓兵に強い（人口3） |
| 投石機 | 300 | 18s | 120 | 26 | 190 | 110 | 装甲2・建物×1.6・人口2・接近戦に弱い |
| **砲兵** | 420 | 24s | 110 | **32** | **235** | 120 | 装甲1・超長射程攻城・人口2・接近戦に弱い |
| **灰燼レンジャー** | 270 | 16s | 88 | 14 | **145** | 175 | 装甲1・建物/攻城に強い長弓精鋭（人口2・STAGE25〜） |
| **鉄の狂戦士** | 260 | 17s | 150 | 19 | 18 | 135 | 装甲2・騎兵/弓兵に強い重戦力（人口2・STAGE25〜） |
| **ワイバーン騎兵** | 390 | 22s | 210 | 24 | 72 | 180 | 装甲2・火球ブレス・建物/攻城に強い（人口3・STAGE25〜） |
| 英雄 | 500 | 30s | 420 | 30 | 20 | 170 | 装甲4・1体限定（人口4） |

**相性**: 槍兵 ＞ 騎兵・攻城 ／ 騎兵 ＞ 歩兵・弓兵 ／ 歩兵 ＞ 弓兵 ／ 火焔兵 ＞ 近接歩兵・攻城 ／ 鉄の狂戦士 ＞ 騎兵・弓兵 ／ 弓兵・弓騎兵・灰燼レンジャー・ワイバーン騎兵・投石機・砲兵 ＞ 建物（灰燼レンジャー・ワイバーン騎兵は攻城にも有利）

### 建物（13種）

| 建物 | コスト | HP | 人口 | 備考 |
|---|---|---|---|---|
| 本城 | — | 1650 | +8 | 労働者・英雄・研究（10種）、自衛攻撃、自動収入 |
| 兵舎 (`V`) | 220 | 800 | +2 | 民兵・槍兵 |
| 弓矢場 (`N`) | 260 | 650 | +2 | 弓兵 |
| 馬小屋 (`C`) | 320 | 800 | +3 | 斥候騎兵・重騎兵・具足騎兵・弓騎兵 |
| **鍛冶場 (`I`)** | 280 | 700 | +2 | **鎧歩兵・火焔兵**（STAGE4〜） |
| 器械工場 (`U`) | 300 | 720 | +2 | 投石機（STAGE6〜） |
| **砲術場 (`P`)** | 360 | 700 | +2 | **砲兵**（STAGE9〜） |
| **戦技学院 (`X`)** | 360 | 820 | +3 | **灰燼レンジャー・鉄の狂戦士・ワイバーン騎兵**（STAGE25〜） |
| **鉱山坑道 (`M`)** | 180 | 380 | — | **収入 +3/秒の自動収入** |
| 農場 (`B`) | 80 | 420 | +6 | 人口上限の要 |
| 監視塔 (`T`) | 180 | 620 | — | 射程200の防御施設 |
| **鉄要塞 (`K`)** | 420 | 920 | — | **射程230・高火力重バリスタ防御要塞**（STAGE25〜） |
| **灰燼の灯台 (`O`)** | 220 | 520 | — | **視界260（斥候研究で364）の広域偵察施設**（STAGE25〜） |

### 研究（10種・本城のキュー）

| 研究 | コスト | 時間 | 効果 |
|---|---|---|---|
| ⚔ 製鉄 | 350 | 30s | 全軍の攻撃 +2 |
| 🛡 石工 | 300 | 26s | 全建物のHP +30% |
| 👁 斥候 | 180 | 16s | 視界 +40% |
| ⚗ **錬金術** | 260 | 22s | **採掘・自動収入 +25%** |
| ✦ **鋳造** | 320 | 26s | **全軍のHP +15%** |
| ➶ **弾道学** | 300 | 24s | **弓兵・弓騎兵・灰燼レンジャー・投石機・砲兵 射程+20%・攻撃+3** |
| ♞ **騎術** | 240 | 20s | **騎兵の速度 +25%** |
| ⚑ **野戦戦術** | 380 | 28s | **全軍の移動速度 +12%** |
| ✝ **聖域** | 420 | 32s | **全軍のHP +20%** |
| ⚙ **工学** | 360 | 30s | **全建物のHP +12%・採掘＆自動収入 +10%** |

### ∞ 無限防衛

* 最初の波は58秒後、以降はウェーブが進むほど間隔が縮まり敵編成が進化（高ウェーブでは戦技学院の精鋭兵種も登場、同時存在数に上限あり）
* ウェーブを凌ぐたびに**防衛ボーナス**の金貨が入るため、金鉱が枯渇しても経済が持続
* 全13種の建物が最初から解放
* スコア = 生存時間×2 + 撃破ユニット×5 + 撃破建物×25 + ウェーブ×30

### 操作

**マウス & キーボード（PC）**

* 左クリック選択 / 左ドラッグ囲み選択、右クリックで移動・攻撃・採掘・建設手伝い・修理（設置中は右クリックでキャンセル）
* ホイールズーム、ミニマップドラッグ・中ボタンドラッグで視点移動、矢印キーでスクロール（未選択時は `WASD` でもスクロール）
* `Space` 一時停止・再開 · **`-` / `=` で速度切替（1×〜3×）** · `Esc` 取消→選択解除→ポーズ/再開
* **`1`〜`4` グループ選択 / `Shift+1`〜`Shift+4` グループ登録 / 同キー2回でカメラ移動**
* `F1` 全労働者 · `Q W E R Y` 生産・研究キュー · `H` 攻勢 `G` 防御 `S` 停止 `A` 攻撃移動
* `B` 農場 `V` 兵舎 `N` 弓矢場 `C` 馬小屋 `I` 鍛冶場 `U` 器械工場 `P` 砲術場 `M` 鉱山坑道 `T` 監視塔 `X` 戦技学院 `K` 鉄要塞 `O` 灰燼の灯台 · **`F` 戦争の霧 ON/OFF**
* 訓練・研究キューのチップをクリックすると最後尾をキャンセルし金貨を全額返金

**タッチ（スマホ・タブレット）**

* 1本指ドラッグで視点移動、2本指ピンチでズーム、HUDの「範囲」をONにするとドラッグで囲み選択
* タップ＝選択 → 地面/敵/金鉱/建物をタップして移動・攻撃・採掘・建設・修理、同種ダブルタップで一括選択
* HUDに **🌫（霧切替）**・**1×/2×/3×**・⏸・**🎵（BGM）**・🔊・言語切替ボタン

### 外部ライブラリ（CDN・フォールバック付き）

Google Fonts（Cinzel / Noto Sans JP）· GSAP 3.15.1 · canvas-confetti 1.9.4 · simplex-noise 4.0.2。取得できない場合は内蔵フォールバックで動作します。

---

<a name="english"></a>
## English

**The Legend of Iron Ash (v4.1)** — a single-file pocket RTS with fog of war, **30 stages + ∞ Endless Siege**, **16 units**, **13 buildings**, **10 researches**, **8 atmospheric biomes**, upgraded pixel art & dynamic lighting, and an adaptive multi-theme Web Audio orchestral soundtrack.

### Highlights

* 🏇 **16 Units** — Worker, Militia, Spearmen, Archers, Scout Cavalry, Mounted Archers, Knights, Heavy Infantry, Flame Corps, Cataphracts, Catapult, Field Cannon, **Ash Rangers**, **Iron Zealots**, **Wyvern Riders**, and Hero.
* ⚒ **13 Buildings** — Stronghold, Barracks, Archery Range, Stable, Smithy (Stage 4+), Siege Workshop (Stage 6+), Gunnery (Stage 9+), Mine Shaft (+3 gold/s), Farm, Watchtower, **War Academy** (Stage 25+), **Iron Bastion** (Stage 25+, range 230), and **Ash Beacon** (Stage 25+, vision 260) — all unlocked in ∞ Endless Siege.
* ✦ **10 Researches** — Iron Forging (+2 army attack), Masonry (+30% building HP), Scouting (+40% vision), Alchemy (+25% income), Armor Casting (+15% unit HP), Ballistics (+20% range & +3 attack for ranged & siege), Horsemanship (+25% cavalry speed), **Field Tactics** (+12% army speed), **Sanctuary** (+20% unit HP), and **Engineering** (+12% building HP & +10% income).
* 🎨 **Upgraded Visuals** — detailed sprites for all 16 units (including hovering Wyvern Riders), 8 atmospheric biomes (Emerald Mist, Sunlit Crossroads, Alpine Blue Ridge, Amber Dusk, Ashen Wastes, Iron Citadel, Volcanic Cinder, Ashen Eclipse) with contour relief & light shafts, ornate buildings with tracking bastion ballistas & beacon searchlights, additive dynamic battle glows, and tactical waypoint/target vectors.
* 🎵 **Multi-Theme Adaptive Audio & BGM** — 3 harmonically crafted orchestral themes + Title theme (D Dorian Highlands, A Minor Ashen Frontier, E Minor Iron Legend / Endless) featuring formant choir pads, combat spiccato strings, brass fanfares, iron anvil strikes, and bespoke SFX for Wyvern fireballs, Ash Ranger arrows, Iron Bastion bolts, cannons, and flames.
* 🌫 Fog of war (`F`): autonomous movement avoids unexplored terrain; use a direct movement order to explore. Control groups (`1–4` / `Shift+1–4`), stage intro banners, GSAP animations, canvas-confetti on victory, and `Ironveil2_save_v1` saves (auto-migrating `Ironveil_save_v1`).

### Counters

Spearmen > Cavalry & Siege · Cavalry > Infantry & Archers · Infantry > Archers · Flame Corps > Melee & Siege · Iron Zealots > Cavalry & Archers · Archers, Mounted Archers, Ash Rangers, Wyvern Riders, Catapults & Field Cannons > Buildings (Ash Rangers & Wyvern Riders also counter Siege).

### Controls (PC)

Drag-select · Right-click to move/attack/mine/build/repair · `Q/W/E/R/Y` train/research · `B V N C I U P M T X K O` build · `A` attack-move · `H/G/S` stance/stop · `F1` all workers · `F` fog toggle · `1–4` / `Shift+1–4` control groups · `Space` pause/resume · `-`/`=` speed `1×–3×` · `Esc` cancel/pause/resume · Arrow keys pan (`WASD` when nothing is selected).

### External libs (CDN with fallback)

Google Fonts · GSAP 3.15.1 · canvas-confetti 1.9.4 · simplex-noise 4.0.2 — all loaded from CDN with built-in offline fallbacks.

---

<a name="简体中文"></a>
## 简体中文

**The Legend of Iron Ash（铁之灰烬传说，v4.1）** — 单文件浏览器即时战略游戏，带战争之雾。**30关卡 + ∞无尽守城**，包含 **16兵种**、**13建筑**、**10项研究**、**8种地形群系**、全面升级的像素画面与多乐章动态管弦乐BGM。

### 主要内容

* 🏇 **16种单位** — 工人、民兵、枪兵、弓手、斥候骑兵、弓骑兵、重骑兵、重装步兵、火焰兵、具装铁骑、投石车、火炮、**灰烬游骑**、**铁卫狂徒**、**飞龙骑兵**、英雄。
* ⚒ **13种建筑** — 主城、兵营、弓场、马厩、锻冶场（第4关起）、器械工坊（第6关起）、炮术场（第9关起）、矿井（+3金币/秒被动收入）、农场、箭塔、**战争学院**（第25关起）、**铁堡垒**（第25关起·射程230）、**灰烬灯塔**（第25关起·视野260）；∞无尽守城全解锁。
* ✦ **10项研究** — 冶铁（攻击+2）/ 石工（建筑生命+30%）/ 斥候（视野+40%）/ 炼金术（收入+25%）/ 铸造（全军生命+15%）/ 弹道学（弓·弓骑·游骑·攻城 射程+20%·攻击+3）/ 骑术（骑兵速度+25%）/ **野战战术**（全军移动速度+12%）/ **圣域**（全军生命+20%）/ **工程学**（建筑生命+12%·收入+10%）。
* 🎨 **画面与音效升级** — 全16兵种高精像素与飞龙悬停动画、8种地形群系（含熔岩灰原与蚀月荒野）与光影层次、动态加法光照与战术目标线；以及3大乐章自适应管弦乐BGM（含圣歌合唱、战斗弦乐断奏与铁砧打击）与全套专属武器音效。
* 💾 存档保存于 `Ironveil2_save_v1`（自动兼容迁移旧版 `Ironveil_save_v1`）。

### 克制

枪兵克骑兵与攻城 · 骑兵克步兵与弓手 · 步兵克弓手 · 火焰兵克近战与攻城 · 铁卫狂徒克骑兵与弓手 · 弓手、弓骑兵、灰烬游骑、飞龙骑兵、投石车与火炮克建筑（灰烬游骑与飞龙骑兵亦克攻城）。

### 外部库（CDN，带离线回退）

Google Fonts · GSAP 3.15.1 · canvas-confetti 1.9.4 · simplex-noise 4.0.2，离线仍可完整游玩。

---

<a name="繁體中文"></a>
## 繁體中文

**The Legend of Iron Ash（鐵之灰燼傳說，v4.1）** — 單檔案瀏覽器即時戰略遊戲，帶戰爭之霧。**30關卡 + ∞無盡守城**，包含 **16兵種**、**13建築**、**10項研究**、**8種地形群系**、全面升級的像素畫面與多樂章動態管弦樂BGM。

### 主要內容

* 🏇 **16種單位** — 工人、民兵、槍兵、弓手、斥候騎兵、弓騎兵、重騎兵、重裝步兵、火焰兵、具裝鐵騎、投石車、砲兵、**灰燼遊騎**、**鐵衛狂徒**、**飛龍騎兵**、英雄。
* ⚒ **13種建築** — 主城、兵營、弓場、馬廄、鍛冶場（第4關起）、器械工坊（第6關起）、砲術場（第9關起）、礦坑（+3金幣/秒被動收入）、農場、箭塔、**戰爭學院**（第25關起）、**鐵堡壘**（第25關起·射程230）、**灰燼燈塔**（第25關起·視野260）；∞無盡守城全解鎖。
* ✦ **10項研究** — 冶鐵（攻擊+2）/ 石工（建築生命+30%）/ 斥候（視野+40%）/ 煉金術（收入+25%）/ 鑄造（全軍生命+15%）/ 彈道學（弓·弓騎·遊騎·攻城 射程+20%·攻擊+3）/ 騎術（騎兵速度+25%）/ **野戰戰術**（全軍移動速度+12%）/ **聖域**（全軍生命+20%）/ **工程學**（建築生命+12%·收入+10%）。
* 🎨 **畫面與音效升級** — 全16兵種高精像素與飛龍懸停動畫、8種地形群系（含熔岩灰原與蝕月荒野）與光影層次、動態加法光照與戰術目標線；以及3大樂章自適應管弦樂BGM（含聖歌合唱、戰鬥弦樂斷奏與鐵砧打擊）與全套專屬武器音效。
* 💾 存檔儲存於 `Ironveil2_save_v1`（自動相容遷移舊版 `Ironveil_save_v1`）。

### 剋制

槍兵剋騎兵與攻城 · 騎兵剋步兵與弓手 · 步兵剋弓手 · 火焰兵剋近戰與攻城 · 鐵衛狂徒剋騎兵與弓手 · 弓手、弓騎兵、灰燼遊騎、飛龍騎兵、投石車與砲兵剋建築（灰燼遊騎與飛龍騎兵亦剋攻城）。

### 外部函式庫（CDN，含離線回退）

Google Fonts · GSAP 3.15.1 · canvas-confetti 1.9.4 · simplex-noise 4.0.2，離線仍可完整遊玩。

---

*The Legend of Iron Ash v4.1 — single-file pocket RTS with fog of war · 30 stages + ∞ Endless Siege · 16 units · 13 buildings · 10 researches · 8 biomes · 4 languages · libraries from CDN with offline fallback.*
