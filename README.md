# hearthwall-assets

《边镇同心 / HEARTHWALL》网页原型的公网素材仓。游戏 HTML 通过 CDN 直链引用这里的文件，不再把模型和贴图内联进单文件。

## 目录

```
assets/models/   角色、建筑、塔、敌人、道具（.glb）
assets/tex/      地表与金属 PBR 贴图集
assets/vfx/      特效序列帧 / sprite sheet
assets/audio/    BGM 与音效
test/            联调占位文件，可随时删除
```

## 访问方式

GitHub Pages（推荐）

```
https://<用户名>.github.io/hearthwall-assets/assets/models/xxx.glb
```

jsDelivr（备用，单文件 ≤ 20 MB）

```
https://cdn.jsdelivr.net/gh/<用户名>/hearthwall-assets@main/assets/models/xxx.glb
```

发版时打 tag 并把 `@main` 换成 `@v1`，避免 CDN 缓存拿到旧模型。

## 规则

- 只放游戏要用的素材，不放工程文件（.blend / .fbx 源文件放本地）。
- 单个文件 ≤ 20 MB，整仓 ≤ 200 MB。
- 商用授权素材请把 license 文本放到 `assets/<子目录>/LICENSE-<素材包名>.txt`。
