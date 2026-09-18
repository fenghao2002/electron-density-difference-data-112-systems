# Electron Density Difference Data for 112 Molecular Systems

This repository provides electron density difference cloud data for 112 molecular systems.

## Download

The dataset is distributed as six split ZIP parts in the GitHub Release because the original archive is approximately 2.8 GB.

Download both files from the latest Release:

- `all_successful_112_merged_by_natoms.zip.part-00`
- `all_successful_112_merged_by_natoms.zip.part-01`
- `all_successful_112_merged_by_natoms.zip.part-02`
- `all_successful_112_merged_by_natoms.zip.part-03`
- `all_successful_112_merged_by_natoms.zip.part-04`
- `all_successful_112_merged_by_natoms.zip.part-05`

## Reconstruct the ZIP archive

### macOS or Linux

```bash
cat all_successful_112_merged_by_natoms.zip.part-* > all_successful_112_merged_by_natoms.zip
```

### Windows Command Prompt

```bat
copy /b all_successful_112_merged_by_natoms.zip.part-00+all_successful_112_merged_by_natoms.zip.part-01+all_successful_112_merged_by_natoms.zip.part-02+all_successful_112_merged_by_natoms.zip.part-03+all_successful_112_merged_by_natoms.zip.part-04+all_successful_112_merged_by_natoms.zip.part-05 all_successful_112_merged_by_natoms.zip
```

Verify the reconstructed archive with SHA-256:

```text
45606b4360e4e01db06cbc93a629ff3aab53db924ac0d4d09323d4d92016bca3
```

See `SHA256SUMS.txt` for checksums of the individual parts.

## 中文说明

本仓库收录了 112 个分子体系的电子密度差分云数据。由于原始 ZIP 文件约为 2.8 GB，数据在 GitHub Release 中拆分为六个分卷。请下载全部分卷，并按照上面的命令合并还原。
