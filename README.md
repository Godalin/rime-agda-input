# Rime-Agda-Input

Typing symbols with agda-style shortcuts in RIME.

If you once played with agda, you will like it.

![examples](/image/examples.png)


Agda 輸入法, 碼錶取材於 `agda-input.el`,
提供了大量 (數學) 符號的簡便輸入方式, 比較適用於日常記錄筆記.

## Use with other schemas

以下用自然碼雙拼示範如何同時使用 [rime-latex](https://github.com/shenlebantongying/rime_latex) 與 rime-agda-input。
安裝兩個方案後，將以下設定合併到 `double_pinyin.custom.yaml` 的 `patch` 中。
完整的個人配置可以參考 [RimeConfig](https://github.com/Godalin/RimeConfig)。

```yaml
patch:
  schema/dependencies/+:
    - latex
    - agda_input

  # 把反斜槓 `\` 加入字母表
  speller/alphabet: zyxwvutsrqponmlkjihgfedcba\
  speller/delimiter: "'"
  speller/auto_select: true

  engine/+:
    translators/+:
      - table_translator@latex
      - table_translator@agda_input

  recognizer/patterns/+:
    # 上下標接受一位數字，其他數字保留作選字鍵或用反斜槓引入。
    symbol: '^\\([_^][0-9]|(\D|\\\d)+)$'

  latex:
    tag: symbol
    dictionary: latex
    prefix: '\'
    enable_sentence: false
    enable_completion: true
    enable_user_dict: true
    user_dict: custom_latex_user
    db_class: tabledb
    tips: "[LaTeX]"

  agda_input:
    tag: symbol
    dictionary: agda_input
    prefix: '\'
    enable_sentence: false
    enable_completion: true
    enable_user_dict: true
    user_dict: custom_agda_user
    db_class: tabledb
    tips: "[Agda]"
```

### 上下標與數字選字

在中文模式下，`\_` 或 `\^` 後的第一個數字會直接參與編碼，無須再加反斜槓。
例如，輸入 `\_2` 後按 `1`，即可選取第一個候選字 ₂。

| 輸入 | 選字後 | 來源 |
| --- | --- | --- |
| `\_2` | ₂ | LaTeX |
| `\^2` | ² | LaTeX |
| `\b\5` | 𝟝 | Agda |

其他含數字的編碼仍用反斜槓區分數字與選字鍵。例如，輸入 `\b\5` 後按 `1` 選取第一個候選字。
若要使用這種寫法，請在 `agda_input.custom.yaml` 中加入以下設定。若要保留 LaTeX 的舊寫法（例如 `\_\2`），在 `latex.custom.yaml` 中也加入同一段。

```yaml
patch:
  speller/algebra/+:
    - derive/(\d)/\\$1
```

儲存後重新部署 Rime。

## Installation

可以使用 `/plum/` 進行安裝:

```bash
rime-install godalin/rime-agda-input
```

## TODOs:

- ~~現在同時啓用 rime-agda-input 和 rime-latex, 後者會不起作用. 後續會進行修改.~~
- 暫無

## References

本輸入法參考了 rime-latex 以及 agda 的倉庫,
感謝各位大佬對開源社區的貢獻, 同時我也想把這份精神傳承下去:

- [rime-latex](https://github.com/shenlebantongying/rime_latex)
- [agda-input.el](https://github.com/agda/agda/blob/master/src/data/emacs-mode/agda-input.el)
