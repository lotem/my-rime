# 囧氏自用 Rime 配置

配方：℞ **`lotem/my-rime`**

[Rime](https://rime.im) 個人配置配方倉庫示例，使用 [東風破 `/plum/`](https://github.com/rime/plum)（[`rime-cli`](https://github.com/lotem/rime-cli)）管理輸入方案、自家收藏名錄與個人定製。

## 配置結構

本倉庫同時示範了兩種修改 Rime 配置的做法，依場景配合使用：

1. **直接提交 `*.custom.yaml` 補丁文件**（適合結構較複雜、長期手寫維護的定製）：
   - [`default.custom.yaml`](default.custom.yaml)：以 `schema_list/+` 追加自用輸入方案
   - [`squirrel.custom.yaml`](squirrel.custom.yaml)：鼠鬚管外觀與多套可切換主題補丁
   - [`cangjie5_express.custom.yaml`](cangjie5_express.custom.yaml)：倉頡快打定製（關閉用戶詞典、蘇州碼子選字標籤）
   - [`combo_pinyin_steno.custom.yaml`](combo_pinyin_steno.custom.yaml)：編程用半角標點覆寫
   - [`custom_phrase.txt`](custom_phrase.txt)：自定義短語詞典
2. **在 [`recipe.toml`](recipe.toml) 的 `[[steps]]` 中以聲明式步驟打補丁**（適合單項微調或組合參數化配方，免去手工維護獨立補丁文件）：
   - 調用 `:octagram`（爲 `combo_pinyin` 掛載傳統漢字八股文語言模型）與 `emoji:customize`（掛載繪文字候選）
   - 通過 `patch` 步驟設定單項參數（`combo_pinyin` 的 `menu/page_size = 3`）
   - 通過 `select` 步驟指定初始輸入方案（`combo_pinyin`）

此外，[`recipe.toml`](recipe.toml) 中還包含兩項個人配置倉庫常見設定：
- `catalogs = ["./catalog.toml"]`：引入倉庫內的自家收藏名錄 [`catalog.toml`](catalog.toml)（僅在展開本配方時生效，不污染外部工作區名錄）。
- `[install]`：顯式放行 `source = ["*.custom.yaml"]` 與 `assets = ["custom_phrase.txt"]`（默認安裝規則會排除 `*.custom.yaml`，並將 `.txt` 歸爲編譯期源碼，而自定義短語屬運行時資產）。

## 使用

> 本倉庫包含個人偏好的輸入方案與鼠鬚管外觀設定，建議先以 `--dry-run` 預覽計劃，或複刻後改成自己的配置。

使用 [東風破 `/plum/`](https://github.com/rime/plum) 預覽或一鍵部署（個人配置配方已包含方案列表與補丁步驟，可加 `--deploy` 一步生效）：

```sh
# 預覽將安裝的配方與補丁步驟（不改動文件）
rime install lotem/my-rime --dry-run

# 遠端安裝並部署至本機前端
rime install lotem/my-rime --deploy --frontend auto
```

複刻並修改本倉庫作爲個人配置時，在本地倉庫目錄內執行 `rime install --deploy --frontend auto` 即可測試與部署。

首次使用或瞭解更多用法，請參閱 [東風破 `/plum/`](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)、[`rime-cli` 格式參考](https://github.com/lotem/rime-cli/blob/master/docs/formats.md)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)
