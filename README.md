# Kyocera KC-01 / KYL23 — 专有二进制清单

京瓷 msm8926 两机型（KC-01 / KYV36，miraie KYL23）在 LineageOS 构建时需要的
京瓷与高通专有文件。**这里只有清单和 makefile，二进制不在这里。**

仓库根就是 AOSP 里的 `vendor/kyocera/`：

```
msm8926-common/
├── BoardConfigVendor.mk        给 BoardConfig 用的路径宏
├── msm8926-common-vendor.mk    PRODUCT_COPY_FILES 列表（由清单生成）
├── proprietary-files.txt       569 条：路径 + 大小，带 md5
└── proprietary/                解压后的二进制（.gitignore 忽略，不进 git）
tools/
├── extract.py                  从原厂 system.img 提取
├── pack.sh                     打成 Release 用的 tar.gz
└── fix_kccabi_list.py          修正 kccabi 清单里的旧路径
```

## 为什么二进制不在仓库里

74 MB 的京瓷/高通二进制，属于版权物，我们没有再分发权。放进 git 会让每个只想
看设备树的人多拉 74 MB，也会让仓库变成不合规的再分发渠道。

所以：**清单入库（可审查），二进制走 Release（可校验）**。

## 拿到二进制

CI 和本地构建都从 Release 下载：

```bash
VERSION=v3
curl -fL -o /tmp/proprietary.tar.gz \
  https://github.com/Skilemon/android_vendor_kyocera_msm8926/releases/download/blobs-$VERSION/proprietary-$VERSION.tar.gz
sha256sum -c proprietary-$VERSION.sha256
tar -xzf /tmp/proprietary.tar.gz -C msm8926-common/
chmod -R a+rX,u+w msm8926-common/proprietary
```

`chmod` 那一步不能省：原厂有六个文件的权限是 0000 / 0400 / 0700，`acp` 在构建
时会报 `Permission denied`。`a+rX` 只给所有人加读、只给已有执行位的加执行，
`akscd` 仍然是不可执行的文件。

## 从自己的设备提取

如果你手上有这台机器，不依赖我们的 Release 也能得到同样的文件：

```bash
# 1. 从设备拉 system 分区（需要 root）
adb root && adb shell dd if=/dev/block/bootdevice/by-name/system of=/sdcard/system.img

# 2. 提取清单里列出的文件
python3 tools/extract.py --image system.img --manifest msm8926-common/proprietary-files.txt \
                         --out msm8926-common/proprietary

# 3. 核对
python3 tools/extract.py --image system.img --verify msm8926-common/proprietary
```

`extract.py` 会逐个比对大小与 md5，任何一条对不上就报错退出——这样能确认你手上
的固件版本（KC-01 102.x / KYL23 201.x）与清单是同源的。

## 清单格式

```
# 注释
system/etc/acdbdata/MTP/MTP_General_cal.acdb 28990
system/lib/libqc-opt.so 1234567
```

第一列是**原厂 system 分区内的路径**（不带前导 `/`），第二列是字节数。`pack.sh`
按这个列表打包，`msm8926-common-vendor.mk` 按这个列表生成 `PRODUCT_COPY_FILES`。

## 两台机器为什么共用一个 vendor

官方系统通刷——KC-01 和 KYL23 的 system 分区内容一致，blob 也一致。差异只在
内核的设备树标定（侧键、触摸曲线、电池曲线），那些属于
[`android_kernel_kyocera_msm8926`](https://github.com/Skilemon/android_kernel_kyocera_msm8926)。

## 许可

这里的清单和 makefile 是我们的工作产物，可自由使用。列出的二进制文件版权属于
京瓷株式会社与高通，使用范围受各自许可约束，本仓库不提供、也不再分发。
