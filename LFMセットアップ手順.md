# LFM2.5-24B サーバー共同利用セットアップ(Windows向け)

PCで動いているLFM2.5-24B-A2B(24B MoE、192kコンテキスト)を、あなたのOpenCodeから使えるようにします。

## 1. OpenCodeをインストール

PowerShellで:

```powershell
npm install -g opencode-ai
```

(npmが無ければ Node.js を先に https://nodejs.org から入れてください)

## 2. 設定ファイルを置く

`%USERPROFILE%\.config\opencode\opencode.json` を作成して、中身をこれにします:

```json
{
  "provider": {
    "polystrata": {
      "label": "LFM2.5-24B",
      "npm": "@ai-sdk/openai-compatible",
      "name": "PolyStrata",
      "options": {
        "baseURL": "http://192.168.0.18:8080/v1",
        "apiKey": "lfm-local-2026 ※APIキーは本人から受け取ってね"
      },
      "models": {
        "lfm2.5-24b-a2b-ud-q3_k_xl": {
          "name": "LFM2.5-24B-A2B (MoE)",
          "limit": { "context": 196608, "output": 16384 },
          "options": {
            "headerTimeout": false,
            "timeout": false,
            "chunkTimeout": 600000
          }
        }
      }
    }
  },
  "model": "polystrata/lfm2.5-24b-a2b-ud-q3_k_xl"
}
```

## 3. 起動

```powershell
opencode
```

モデル選択で「LFM2.5-24B」を選べばOK。

---

## 同じWi-Fi/LANにいる場合
上記のままで繋がります(PC `192.168.0.18` が起動していて LFM が動いている必要あり)。

## 遠隔から使う場合(Tailscale)
1. あなたのPCにも自分のPCにも Tailscale を入れる: `winget install Tailscale.Tailscale` → 各自でログイン(同じアカウントに招待してもらう)
2. 設定の `baseURL` を `http://<PCのTailscale名>:8080/v1` に変える(例: `http://desktop-xxxx:8080/v1`。Tailscaleの管理画面で確認)

## 注意
- **同時1リクエスト**: 複数人が同時に投げると順番待ちになります
- PCの電源が付いていて LFM が起動中でないと使えません
- 接続テスト:

```powershell
curl.exe http://192.168.0.18:8080/health -H "Authorization: Bearer lfm-local-2026 ※APIキーは本人から受け取ってね"
```
`{"status":"ok",...}` が出れば繋がってます。
