# XGameBox-Deps

XGameBox 的**依赖与自编组件产物**公开分发点。仓库本身只放这份说明，二进制全部挂在 [Releases](../../releases) 里。

## 为什么有这个仓

这套东西不进代码仓（单文件常超 GitHub 100 MB 上限，且多数是可重建产物），但换机、重装、CI 都要能重新拿到。放公开仓的好处是任何机器不登录也能 `curl` 拉取。

## 里面有什么

每个 Release（标签形如 `deps-YYYYMMDD`）包含：

| 资产 | 内容 |
| --- | --- |
| `components-*.tar` | 13 个组件 tzst：wine、turnip（kgsl + msm）、mesa-zink、dxvk（x64/x86）、vkd3d（x64/x86）、gl4es、fex、box64、rootfs、container-pattern |
| `llvm-mingw-*.tar` | Windows 目标交叉工具链（clang 23.1.7） |
| `armsysroot-*.tar` | aarch64 glibc sysroot |
| `android-ndk-r27c-linux.zip` | NDK，供 bionic 口径交叉 |
| `glslang-16.6.0.tar` | glslang 工具与库 |
| `arm64-debs.tar` | 组成 sysroot 的 25 个 arm64 deb |
| `SHA256SUMS` / `MANIFEST.md` | 校验与来源说明 |

## 怎么拉

```bash
TAG=deps-20261216
BASE=https://github.com/superzoon/XGameBox-Deps/releases/download/$TAG
curl -LO $BASE/components-$TAG.tar
curl -LO $BASE/SHA256SUMS
sha256sum -c SHA256SUMS
```

只想要某一个组件：

```bash
curl -LO $BASE/turnip-26.3.2.tzst
```

## 不在这个仓里的东西

- **分发签名私钥**（`xgb-dist.pem`）：私有，只在开发者机器与加密备份里，绝不公开。
- 应用主体代码：私有仓 `XGameBox`。
- 对上游 Mesa / Wine 的改动补丁：`XGameBox-Public/patches`。

## 许可

各组件遵循其上游许可（Wine 为 LGPL-2.1+，Mesa 为 MIT，DXVK 为 zlib，box64 / FEX / gl4es 见各自仓）。本仓只做构建产物的分发，不改变上游许可；补丁与其对应源码见 `XGameBox-Public`。
