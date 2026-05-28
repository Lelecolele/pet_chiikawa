# pet_chiikawa

Chiikawa-inspired Codex 桌面宠物资源包。仓库里的每个宠物文件夹都已经整理成可直接安装的格式：`pet.json` + `spritesheet.webp`。

> 这些资源是粉丝自制的个人学习 / 自用素材，不隶属于 Chiikawa 官方，也不建议用于商业用途。

## 下载

打开仓库页面后点击 `Code` -> `Download ZIP`，或者用 Git 克隆：

```powershell
git clone https://github.com/Lelecolele/pet_chiikawa.git
```

## 安装到 Codex

把想使用的整个宠物文件夹复制到 Codex 的 pets 目录：

```text
Windows: C:\Users\<你的用户名>\.codex\pets\
macOS/Linux: ~/.codex/pets/
```

例如要安装乌萨奇：

```text
pet_chiikawa/pets/usagi/
  pet.json
  spritesheet.webp
```

复制后保持目录名不变，最终路径应类似：

```text
C:\Users\<你的用户名>\.codex\pets\usagi\pet.json
C:\Users\<你的用户名>\.codex\pets\usagi\spritesheet.webp
```

重启 Codex，或重新打开宠物选择界面后即可使用。

## 宠物列表

| ID | 名称 | 预览 |
| --- | --- | --- |
| `jiyi` | 吉伊 | <img src="previews/jiyi.png" width="220" alt="吉伊 preview"> |
| `hachiware` | 小八 | <img src="previews/hachiware.png" width="220" alt="小八 preview"> |
| `usagi` | 乌萨奇 | <img src="previews/usagi.png" width="220" alt="乌萨奇 preview"> |
| `shisa` | 狮萨 | <img src="previews/shisa.png" width="220" alt="狮萨 preview"> |
| `momonga` | 莫莫咖 | <img src="previews/momonga.png" width="220" alt="莫莫咖 preview"> |
| `kurimanju` | 栗馒头 | <img src="previews/kurimanju.png" width="220" alt="栗馒头 preview"> |
| `tashi` | 大师 | <img src="previews/tashi.png" width="220" alt="大师 preview"> |
| `na-haizi` | 那孩子 | <img src="previews/na-haizi.png" width="220" alt="那孩子 preview"> |
| `goblin` | 哥布林 | <img src="previews/goblin.png" width="220" alt="哥布林 preview"> |

## 文件结构

```text
pet_chiikawa/
  pets/
    <pet-id>/
      pet.json
      spritesheet.webp
  previews/
    <pet-id>.png
  pets.json
```

`pets.json` 是所有宠物的索引，方便后续做自动安装脚本或网页展示。

## GitHub Description

Chiikawa-inspired Codex desktop pet packs with ready-to-use pet.json and spritesheet.webp assets.
