# 112 个分子体系的电子密度差分数据

本仓库收录了 112 个分子体系的结构文件及电子密度差分数据。

## 仓库中的文件

`diz_diff_100/all_successful_112_merged_by_natoms/` 保留了原始目录结构，其中包括：

- 112 个分子体系的 CIF 结构文件；
- 112 个与分子体系一一对应的 `*_atom_diff_density_sorted.csv` 文件；
- 1 个汇总 `manifest.csv` 文件。

由于 `CHGCAR_diff` 电子密度差分文件体积较大，这些大型文件没有直接提交到 Git 仓库。各体系的 CIF 和 CSV 文件可以直接在仓库中查看；`CHGCAR_diff` 文件已完整收录在 [v1.0.0 数据分卷](../../releases/tag/v1.0.0) 中。

## 下载完整数据

请进入 [v1.0.0 发布页面](../../releases/tag/v1.0.0)，下载以下 6 个分卷：

```text
all_successful_112_merged_by_natoms.zip.part-00
all_successful_112_merged_by_natoms.zip.part-01
all_successful_112_merged_by_natoms.zip.part-02
all_successful_112_merged_by_natoms.zip.part-03
all_successful_112_merged_by_natoms.zip.part-04
all_successful_112_merged_by_natoms.zip.part-05
```

请不要下载页面中的 `Source code (zip)` 来代替数据分卷；源代码压缩包不包含大型差分文件。

## 合并分卷

macOS 或 Linux：

```bash
cat all_successful_112_merged_by_natoms.zip.part-* > all_successful_112_merged_by_natoms.zip
```

Windows 命令提示符：

```bat
copy /b all_successful_112_merged_by_natoms.zip.part-00+all_successful_112_merged_by_natoms.zip.part-01+all_successful_112_merged_by_natoms.zip.part-02+all_successful_112_merged_by_natoms.zip.part-03+all_successful_112_merged_by_natoms.zip.part-04+all_successful_112_merged_by_natoms.zip.part-05 all_successful_112_merged_by_natoms.zip
```

合并后的完整 ZIP 文件 SHA-256 校验值为：

```text
45606b4360e4e01db06cbc93a629ff3aab53db924ac0d4d09323d4d92016bca3
```

各分卷的校验值见 `SHA256SUMS.txt`。
