# FullView Cluster MGU Store Catalog (v2.0.71)

## MGU 商店线上更新地址

```
https://raw.githubusercontent.com/daiyixiao/fullviewcluster/main/catalog.json
```

## 包含组件（v2.0.71）

- `cluster-render@2.0.71.tgz`（tool）
- `waze-on-cluster@2.0.71.tgz`（tool）
- `robertn_waze_cluster@2.0.71.tgz`（app, `build: unit`）
- `robertn_waze_cluster.png`（app icon）
- `catalog.json`（MGU Store schema 2）

## 本版内容（2.0.71）

**2.0.70 在车上完全没生效的原因找到了**：出厂 `waze-on-cluster.conf` 里还留着
Android Auto 的 `src_crop = 1280x720:0,0,1280,564`。`src_crop` 的解析顺序是
「conf 先、profile 只在 conf 为空时」——这条对 CarPlay 的 1632x720 画面根本
不适用，却把 profile 的 `1632x720:0,32,1632,608` 挡住了，`crop_output` 永远不会
成立，于是仍然整帧上传，和 2.0.69 一模一样，日志里只有一行
`crop_output is set but the crop in use does not name a 1632x720 picture`。

现在 conf 里这一项留空，由 profile 决定；Android Auto 的裁切仍由 patchd 写进
`aa-crop.env`（`WOC_SRC_CROP=-s src_crop=...`）在命令行传入，`-s` 优先于本文件。
警告也改成把「实际生效的 crop」和「profile 的 crop」都打出来，下次不用再猜。

实车已验证：
`waze: the map picture is the crop 1632x608 at 0,32 of the 1632x720 frame: 608 of 720 rows go up`，
面板 quad 仍是 1632x608 at 144,32。

`cluster-render` / `robertn_waze_cluster`：二进制不变，只随版本号走。
