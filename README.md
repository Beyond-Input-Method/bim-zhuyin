# bim-zhuyin

超越输入法的注音方案仓。产品默认方案是 `bopomofo_tw`，采用大千式注音键盘，默认输出臺灣字形。方案由 Rime / BIMKit 加载，客户端方案选单直接读取 schema 里的 `switches` 文案。

本仓是方案源。运行时还会叠加共享资源仓 [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)。`bopomofo` 的主词典是 `terra_pinyin`。本仓根目录不包含该词典；当前单仓的 `resources/SharedSupport` 也未放入这份文件，鸿蒙注音产品打包目录 `resources_zhuyin/resfile/SharedSupport` 中有 `terra_pinyin.dict.yaml`。

## 启用方案

根目录 `default.yaml` 当前只启用：

| schema_id | 名称 | 说明 |
|---|---|---|
| `bopomofo_tw` | 注音·臺灣正體 | 继承 `bopomofo`，并把字形默认设为臺灣字形 |

`bopomofo` 是被继承的基础方案，本身不单独出现在产品选单第一项。`zhuyin/` 目录保存洋葱注音相关方案与词库，例如 `bpmfmobile`、`mobile_bpmf`、`sy_bpmf`，供移动键盘或其他产品按需引用。

## 方案选单

`bopomofo` 保留三态字形，并补齐与其他产品一致的标点、表情和全半角开关。文案使用台湾繁体：

| 顺序 | name / options | 菜单文案 |
|---|---|---|
| 1 | `ascii_mode` | 中文輸入 / 英文輸入 |
| 2 | `ascii_punct` | 中文標點 / 英文標點 |
| 3 | `zh_hant` / `zh_hans` / `zh_hant_tw` | 傳統漢字 / 簡化字 / 臺灣字形 |
| 4 | `emoji` | 關閉表情 / 開啟表情 |
| 5 | `full_shape` | 半形 / 全形 |

`bopomofo_tw` 通过 `switches/@2/reset: 2` 把默认字形固定为臺灣字形。简体由 `simplifier@zh_hans` 使用 `t2s.json`，臺灣字形由 `simplifier@zh_hant_tw` 使用 `t2tw.json`。表情由 `simplifier@emoji` 处理，词表为 SharedSupport 中的 `opencc/emoji_tw.json`。

`default.yaml` 会记住 `ascii_punct`、`emoji`、`full_shape`、`zh_hant`、`zh_hans`、`zh_hant_tw`。方案选单快捷键为 `F4`、`Control+grave`、`Control+Shift+grave`。

## 目录结构

```
bim-zhuyin/
├── default.yaml                 # 启用 bopomofo_tw，以及选单记忆
├── info.yaml                    # 产品展示名与主题映射
├── bopomofo.schema.yaml         # 注音基础方案
├── bopomofo_tw.schema.yaml      # 臺灣正體方案
├── bopomofo_tw.custom.yaml      # 手机候选点选即上屏
├── zhuyin.yaml                  # 注音拼写代数入口
└── zhuyin/                      # 洋葱注音方案、词库、OpenCC 与说明
    ├── README.md
    ├── bpmfmobile.schema.yaml
    ├── terra_pinyin_onion.dict.yaml
    └── opencc/
```

`build/`、`user.yaml` 是部署产物，不要当作方案源修改。

## 输入约定

- 键盘排列是大千式注音。
- 空格输入第一声；可省略声调或韵母。
- 方案采用无模式设计，可用 Shift+数字、Tab 或方向键选字。
- 逗号、句号需要配合 Shift。
- `` ` `` 进入笔画反查，依赖 `stroke`。
- `bopomofo_tw.custom.yaml` 把编辑器换成 `express_editor`，方便手机点选候选后直接上屏。
- 需要 librime 1.16 及以上。

## 部署

方案目录作为 Rime 用户目录，SharedSupport 作为共享目录。可用仓库中的 `rime_deployer` 编译：

```bash
rime_deployer --build <bim-zhuyin 目录> <SharedSupport 目录> <bim-zhuyin 目录>
```

部署前确认共享目录已包含：

- `terra_pinyin.dict.yaml`
- `stroke` 反查方案
- `opencc/emoji_tw.json`、`emoji_tw.txt`、`others_tw.txt`
- `opencc/t2s.json`、`t2tw.json`

修改方案或 `default.yaml` 后需要重新部署，客户端才会读到新的选单和候选。

## 相关仓库

- [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)：共享方案、OpenCC、Lua
- [zhuyin](https://github.com/Beyond-Input-Method/zhuyin)：注音相关资源
- [space](https://github.com/Beyond-Input-Method/space)：主题、默认方案入口
- [bim-pinyin](https://github.com/Beyond-Input-Method/bim-pinyin)：拼音方案，开关基准
