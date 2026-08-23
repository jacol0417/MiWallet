# 小米手機門禁卡功能（Mi Wallet / 刷機環境）(主要針對POCO F3)

> **Project Brief:** 本專案旨在解決歐版系統（xiaomi.eu）因缺乏原生系統級權限，導致小米錢包（Mi Wallet）在寫入門禁卡與修改卡號時出現 `WRITE_SECURE_SETTINGS` 權限缺失及閃退的問題。透過解鎖 Bootloader、部署最佳化 Root 環境與權限注入模組，達成 100% 穩定模擬門禁卡之目標。

---

## 🛠️ 核心執行流程與技術節點

### 1. Bootloader（BL）解鎖與基礎環境建置
* **帳號綁定與解鎖：** 透過小米官方解鎖工具（Mi Unlock Tool）綁定帳號並完成 BL 解鎖（強制清除全機資料）。
* **刷入第三方 Recovery：** 進入 Fastboot 模式，刷入適配機型之 TWRP / OrangeFox Recovery，建立底層刷寫環境。

### 2. 核心（Kernel）與 Root 方案選型
* **底層核心部署：** 刷入第三方效能與權限調校核心（如 RE404 Kernel）。
* **Root 方案安裝：** 透過 Recovery 直接刷入 `Magisk.zip`。此方案能在保留 RE404 核心效能的基礎上自動修補 Boot 分區，且對 `/system/priv-app/` 系統級應用的掛載相容性遠高於 KernelSU 與 APatch。

### 3. 環境相容性修復（Zygisk Next 部署）
* **衝突排解：** 針對第三方核心底層 Hook 機制與 Magisk 原生 Zygisk 產生的相容性衝突，於 Magisk 設定中停用原生 Zygisk。
* **模組接管：** 刷入專為第三方核心最佳化的 `Zygisk Next` 模組，順利還原完整的 Zygisk 運行環境，保障防檢測與模組加載功能。

### 4. 系統級權限注入與小米錢包部署
* **模組掛載：** 於 Magisk 刷入 `Miui14MiWalletforEuRom.zip` 專用修補模組。
* **權限釋放：** 透過模組將小米錢包成功注入為系統級應用（`priv-app`），並自動放行 `WRITE_SECURE_SETTINGS` 白名單權限，徹底解決設定門禁卡時的閃退問題。

---

## 📊 成果驗證與運作特徵

| 驗證項目 | 執行結果 | 技術說明 |
| :--- | :---: | :--- |
| **門禁卡模擬** | 🟢 **正常** | 可順利寫入 13.56MHz IC 卡、模擬 UID 並完成卡片自訂。 |
| **安全權限** | 🟢 **正常** | 解決 `secure_settings` 權限阻擋，開啟錢包不閃退。 |
| **NFC 感應衝突** | 🟡 **已知機制** | 切換卡片瞬間，NFC 控制器重置進入讀卡機模式，若緊貼他機可能誤讀對方訊號。切換後**鎖屏（息屏）**可強制切回純被動卡片模式。 |
| **ISO 15693 支援** | ❌ **不支援** | 受限於 Android HCE 架構與硬體 eSE 晶片規範，僅支援 ISO 14443A 協議，無法模擬 ISO 15693。 |

---

## 📝 總結與建議

> [!NOTE]
> 本專案成功透過 **Magisk + Zygisk Next + 專屬 priv-app 注入模組** 的組合，在第三方 ROM 上完整復原了小米錢包的硬體級門禁卡模擬能力，達到長期穩定使用的標準。
