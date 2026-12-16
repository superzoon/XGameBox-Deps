# XGameBox-Deps

XGameBox 的**依赖与自编组件产物**公开分发点。仓库里只有这份说明，二进制全部挂在 [Releases](../../releases)。

## 为什么单独一个仓

这些东西不能进代码仓：单个 257–634 MiB，超 GitHub 100 MiB blob 上限；而且多数是可重建产物，进仓只会拖垮 clone。但换机、重装、跨机器复现又必须能拿到，所以用公开 Release 做分发点——**不登录也能 curl**。

## 当前 Release：`deps-20261216`

18 个资产，合计 1664.6 MiB。

| 资产 | 大小 |
| --- | --- |
| `android-ndk-r27c-linux.zip` | 633.2 MiB |
| `arm64-debs.tar` | 8.5 MiB |
| `armsysroot-glibc-aarch64.tar` | 36.1 MiB |
| `box64-0.4.4.tzst` | 4.3 MiB |
| `container-pattern-1.tzst` | 7.1 MiB |
| `dxvk-3.2.1-x64.tzst` | 6.6 MiB |
| `dxvk-3.2.1.tzst` | 9.0 MiB |
| `fex-git-5c82a4d.tzst` | 1.3 MiB |
| `gl4es-1.1.6.tzst` | 1.2 MiB |
| `glslang-16.6.0.tar` | 12.3 MiB |
| `llvm-mingw-20261202-ucrt.tar` | 610.9 MiB |
| `mesa-zink-26.3.2.tzst` | 4.2 MiB |
| `rootfs-23.tzst` | 62.2 MiB |
| `turnip-26.3.2-kgsl.tzst` | 2.4 MiB |
| `turnip-26.3.2-msm.tzst` | 2.3 MiB |
| `vkd3d-3.2-x64.tzst` | 2.0 MiB |
| `vkd3d-3.2.tzst` | 3.5 MiB |
| `wine-11.23-gfx32-wow64.tzst` | 257.5 MiB |
| `SHA256SUMS` | 校验清单 |
| `MANIFEST.md` | 逐项来源与用途 |

## 怎么拉

全量（校验后再解包）：

```bash
TAG=deps-20261216
BASE=https://github.com/superzoon/XGameBox-Deps/releases/download/$TAG
mkdir -p deps && cd deps
curl -LO $BASE/SHA256SUMS
curl -LO $BASE/MANIFEST.md
awk '{print $2}' SHA256SUMS | xargs -I{} curl -LO $BASE/{}
sha256sum -c SHA256SUMS
```

只要一个组件：

```bash
curl -LO $BASE/turnip-26.3.2-kgsl.tzst
sha256sum -c <(grep turnip-26.3.2-kgsl SHA256SUMS)
tar --zstd -xf turnip-26.3.2-kgsl.tzst
```

`.tzst` 是 zstd 压缩的 tar，`tar --zstd -xf` 或 `zstd -d | tar -x` 均可。

## 不在这个仓里

- **分发签名私钥** `xgb-dist.pem`：私有，绝不公开。公开的只有 `xgb-dist.pub` 对应的校验用途，也不在此仓。
- 应用主体代码与 `dev/` 私有实现：私有仓 `XGameBox`。
- 对上游 Mesa 26.3.2 / Wine 11.23 的改动补丁：`XGameBox-Public/patches`。

## 许可

各组件的分发作随其上游许可：Wine 为 LGPL-2.1+，Mesa 为 MIT，DXVK 为 zlib，VKD3D-Proton 为 LGPL-2.1，box64 / FEX / gl4es 见各自仓。本仓只分发构建产物，不改变上游许可；补丁与其对应源码见 `XGameBox-Public`。
