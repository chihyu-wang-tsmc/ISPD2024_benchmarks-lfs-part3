# ISPD2024_benchmarks（第 3 / 3 部分）

[ISPD 2024 Contest：GPU/ML-Enhanced Large Scale Global Routing](https://liangrj2014.github.io/ISPD24_contest) 的完整測資，共 57 個檔、46,025,934,490 bytes（約 46 GB）。

整個 `ISPD2024_benchmarks/` 資料夾先打包成 `ISPD2024_benchmarks.tar.zst`（tar + zstd -10，2,568,047,092 bytes，壓縮約 18 倍），再切成 26 個 95 MiB 的分割檔（part000 ~ part025），以 [Git LFS](https://git-lfs.com/) 儲存，分散在 3 個 repo：

| Repo | 分割檔 |
|---|---|
| [ISPD2024_benchmarks-lfs-part1](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part1) | part000 – part008 |
| [ISPD2024_benchmarks-lfs-part2](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part2) | part009 – part017 |
| [ISPD2024_benchmarks-lfs-part3](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part3) | part018 – part025 |

打包時已把解壓結果和原始 57 個檔逐位元比對過，內容完全一致。

## 內容

| 路徑 | 說明 |
|---|---|
| `nangate45/def/` | 7 個 DEF：ariane133_51、ariane133_68、bsg_chip、mempool_tile、mempool_group、nvdla，以及 `cluster.def`（mempool_cluster，8.1 GB） |
| `nangate45/Simple_inputs/` | 比賽用的簡化輸入 `.cap`／`.net`，15 組，含 tera_cluster 和各設計的 `_rank` 版本 |
| `nangate45/lef/` | `Nangate.lef` |
| `nangate45/example_output/` | 6 個範例繞線結果 `.PR_output` |
| `evaluation_scripts/`、`evaluation_optbench/` | 官方 evaluator 原始碼與腳本 |
| `Dockerfile` | 官方評測環境 |
| `MANIFEST.tsv` | 每個檔的路徑、大小與原始 Google Drive 檔案 ID |

## 還原方式

需要先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來的只會是一百多 bytes 的指標檔。下載約 2.6 GB，解壓後需要約 46 GB 空間。

```bash
for i in 1 2 3; do git clone https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part$i; done
cat ISPD2024_benchmarks-lfs-part*/ISPD2024_benchmarks.tar.zst.part* > ISPD2024_benchmarks.tar.zst
sha256sum ISPD2024_benchmarks.tar.zst          # 應與下方 SHA-256 相同
zstd -dc ISPD2024_benchmarks.tar.zst | tar -xf -   # 產生 ISPD2024_benchmarks/
```

不想留中間檔的話，也可以直接串流解壓：

```bash
cat ISPD2024_benchmarks-lfs-part*/ISPD2024_benchmarks.tar.zst.part* | zstd -dc | tar -xf -
```

Windows PowerShell 可以先合併分割檔，再到 WSL（或其他有 `zstd` 的環境）解壓：

```powershell
$out = [IO.File]::Create("$PWD\ISPD2024_benchmarks.tar.zst")
Get-ChildItem ISPD2024_benchmarks-lfs-part*\ISPD2024_benchmarks.tar.zst.part* | Sort-Object Name | ForEach-Object { $in = [IO.File]::OpenRead($_.FullName); $in.CopyTo($out); $in.Close() }
$out.Close()
Get-FileHash ISPD2024_benchmarks.tar.zst -Algorithm SHA256
```

每個 repo 都附有 `SHA256SUMS`（整包與 26 個分割檔），可以在 repo 資料夾裡用 `sha256sum -c --ignore-missing SHA256SUMS` 檢查單一分割檔。

SHA-256（整包 `ISPD2024_benchmarks.tar.zst`）：`ee946d3506bad06f3ec3792703f0c6a3522c5138cb96737b36de7178d3a9d194`

ISPD 2025 的測資在 [ISPD2025_benchmarks-lfs-part1](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part1) ~ part4。
