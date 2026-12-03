# AI入りLinux の更新ファイル

このリポジトリは、[AI入りLinux](https://github.com/daichingale/ai-linux) 向けの**署名済み更新ファイル**だけを置きます。OS のソースコードはここにはありません。

## 置いてあるもの

- `manifest.json` … どの版の部品束か
- `ai-linux-components-*.tar.gz` … アシスタント・音声入力・アプリとアップデートなどの部品
- `SHA256SUMS` / `SHA256SUMS.sig` … 改ざんされていないことを確かめるための一覧と署名
- タグ `apps` のリリース … カタログから入れる追加アプリ（例: DrillForge）

最新の部品更新は次の場所にあります。

`https://github.com/daichingale/ai-linux-updates/releases/latest/download/`

## 確かめ方

公開鍵は AI入りLinux の ISO に入っています（`/usr/share/keyrings/ai-linux-release.gpg`）。ダウンロードしたファイルは、必ず署名と SHA-256 を確認してから使ってください。AI入りLinux の「アプリとアップデート」画面は、この確認を自動で行います。

```bash
curl -fsLO https://github.com/daichingale/ai-linux-updates/releases/latest/download/SHA256SUMS
curl -fsLO https://github.com/daichingale/ai-linux-updates/releases/latest/download/SHA256SUMS.sig
gpgv --keyring /usr/share/keyrings/ai-linux-release.gpg SHA256SUMS.sig SHA256SUMS
# 続けて部品束を取得し、sha256sum -c SHA256SUMS
```
