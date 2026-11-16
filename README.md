# Path of Exile Mac DX12 Config

這個 repo 提供 Path of Exile 與 Path of Exile 2 在 macOS Apple Silicon 使用 Windows Client 時可套用的 DirectX 12 設定檔範本。

主要用途是讓遊戲設定檔先使用 DX12，降低啟動時因 renderer 設定不正確造成黑畫面、閃退或無法啟動的機率。

## 設定檔

| 遊戲 | Repo 檔案 | 放置位置 | DX12 設定 |
| --- | --- | --- | --- |
| Path of Exile | `production_Config.ini` | `/Users/jakeuj/Documents/My Games/Path of Exile/production_Config.ini` | `device_type=DirectX12` |
| Path of Exile 2 | `poe2_production_Config.ini` | `/Users/jakeuj/Documents/My Games/Path of Exile 2/poe2_production_Config.ini` | `renderer_type=DirectX12` |

## 使用方式

1. 關閉 Path of Exile 或 Path of Exile 2。
2. 到對應的 `Documents/My Games` 路徑找到原本的設定檔。
3. 先備份原本的 `.ini` 檔案，例如改名成 `production_Config.ini.backup`。
4. 從這個 repo 下載對應檔案，覆蓋到上表的放置位置。
5. 重新啟動遊戲。

遊戲啟動後，解析度、音效、登入 gateway、帳號名稱或其他個人設定可能會由遊戲重新產生，或需要再依照自己的環境調整。

## 下載

- [Path of Exile DX12 設定檔](production_Config.ini)
- [Path of Exile 2 DX12 設定檔](poe2_production_Config.ini)
- [GitHub Pages 首頁](https://jakeuj.com/poe-mac-config/)

## 參考資料

- [Guide: Path of Exile on Mac using Windows Client - PoE Wiki](https://www.poewiki.net/wiki/Guide%3APath_of_Exile_on_Mac_using_Windows_Client)

