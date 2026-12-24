# `\![open,ipinput,ID,表示時間,IP1桁目,IP2桁目,IP3桁目,IP4桁目,オプション]`

**カテゴリ:** 打开命令

打开用于输入 IP 地址的 InputBox。<br />
各段为初始值，省略的段为0。<br />
在 Windows 上，由于输入框的限制，仅接受 IPv4 地址。<br />
可以 --option=○○ 的形式指定[※选项](bang-close-textareabox-ID.note.md)。

<br />
其他行为与 [inputbox](bang-open-inputbox-ID.md) 相同。

**対応:** SSP

## 記述例

```sakurascript
\![open,ipinput,IP入力テスト,30000,192,168,0,1]
```

```sakurascript
\![open,ipinput,IP入力テスト,--timeout=30000,"--text=192,168,0,1"]
```
