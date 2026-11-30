# LFM2.5-24B 共同利用セットアップ

## モデルを自分のPCで使う（無検問系・Abliterated版）

Windows PCで現在動かしているモデルと**バイト単位で同じ**GGUFファイルは、すでにHugging Faceで公開されています。

**[LFM2.5-24B-A2B-Abliterated-Q4_K_M.gguf をダウンロード](https://huggingface.co/alexwkleung/LFM2.5-24B-A2B-Abliterated-GGUF/resolve/main/LFM2.5-24B-A2B-Abliterated-Q4_K_M.gguf?download=true)**（14,526,259,424バイト、約14.5 GB）

配布元の[モデルカードとライセンス](https://huggingface.co/alexwkleung/LFM2.5-24B-A2B-Abliterated-GGUF)も確認してください。ダウンロードしたGGUFファイルは、LFM2 MoEに対応した新しいバージョンのLM Studioやllama.cppで開けます。

Windows側のファイルと配布元のSHA-256はどちらも次の値でした。ダウンロード後にPowerShellの `Get-FileHash .\LFM2.5-24B-A2B-Abliterated-Q4_K_M.gguf -Algorithm SHA256` で確認できます。

```text
ed9be86be844d32bee1d810278b4f25bd27c36a2f8b096cbddb27c95b03a6b75
```

`UD-Q3_K_XL` は量子化方式の名前で、無検問版を意味しません。上のリンクは実際にWindowsで動作中のAbliterated版です。

## サーバーを共同利用する

友人のPC(Windows)から、LAN上のLFM2.5-24B-A2BサーバーをOpenCode経由で使うためのセットアップ。

- **LFMセットアップ手順.md** — 手順書(インストール/設定/起動/Tailscale)
- **opencode.json** — `%USERPROFILE%\.config\opencode\opencode.json` に置く設定(APIキーはプレースホルダ)

サーバーは非公開LAN内にあるため、APIキーはリポジトリに入れず本人から直接受け取ってください。
