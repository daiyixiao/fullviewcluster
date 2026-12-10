# FullView Cluster MGU Store Catalog (v2.0.70)

## MGU 商店线上更新地址

```
https://raw.githubusercontent.com/daiyixiao/fullviewcluster/main/catalog.json
```

## 包含组件（v2.0.70）

- `cluster-render@2.0.70.tgz`（tool）
- `waze-on-cluster@2.0.70.tgz`（tool）
- `robertn_waze_cluster@2.0.70.tgz`（app, `build: unit`）
- `robertn_waze_cluster.png`（app icon）
- `catalog.json`（MGU Store schema 2）

## 本版内容（2.0.70）

`waze-on-cluster`：profile 的 `src_crop` 现在可以声明「这段就是地图画面」
（`crop_output = 1`），解码器只转换并上传可见带 —— 1632x608 而不是 1632x720，
上传字节与 change 扫描都降到 84 %，面板上的画面完全不变（轮廓在 y=32 以上、y=640
以下本来 alpha 就是 0），HUD 的缩放比与横向视野也不变。ID7.conf 已按这套几何出厂：
`safe_rect` / `map_rect` = 144,32,1632,608，`src_crop` = 1632x720:0,32,1632,608，
轮廓改用 quad 局部像素重定基，HUD 两张卡的位置在注释里写成了实际 rect。

`cluster-render` / `robertn_waze_cluster`：二进制与 2.0.69 相同，只随版本号一起走，
让一次部署装的三个包同名（`car_deploy.py` 的 ARTIFACTS、`_installer_build.py`）。
