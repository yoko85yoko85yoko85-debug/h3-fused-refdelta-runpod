# h3-fused-refdelta-runpod

MiniMax H3 Fused Ref-Delta Turbo（MATLOWAI作。FL2VAにRef2VAとの差分を融合し、
LightX2V Turbo 8ステップとMystic 0.7を焼き込んだ版）の**単独インストーラー**。
名前はTurbo8だが作者推奨は4ステップ運用。beta5は不要。

入るもの（合計42.48GB、全ファイルSHA256検証付き）:

- Fused RefDelta INT8 ConvRot モデル 20.98GB
- Qwen3-VL 32B CLIP 15.69GB
- 動画VAE 5.21GB / 音声VAE 0.61GB
- ComfyUI 本体（固定リビジョン）+ 専用venv、`/opt/h3-fused-refdelta` に隔離
- ワークフロー2つ: `H3-Fused-RefDelta-I2V.json` / `H3-Fused-RefDelta-Reference.json`

## 使い方（Podのターミナルで1行）

```bash
curl -fL --retry 3 https://raw.githubusercontent.com/yoko85yoko85yoko85-debug/h3-fused-refdelta-runpod/main/install.sh -o /tmp/install-fused-refdelta.sh && bash /tmp/install-fused-refdelta.sh
```

条件: Linux x86_64 / root / Python 3.11–3.13 / NVIDIA 24GB以上 / CUDA13対応ドライバ /
コンテナディスク空き80GiB以上（150GB推奨）。

- 4ステップ / res_multistep / simple（作者レシピ。shiftは映像12・音声3でコア既定のまま）
- I2VとReferenceを1ファイルで兼ねる。ただしRef2VAの近似なので本物ほど参照は効かない
- NSFW寄り（Mystic焼き込み）。Unlocked等の追加LoRAの効きは未検証
- RunPodテンプレートの認証プロキシ（8188）配下では内部18188で起動し、同じURL/パスワードで開ける
- 他のモデルが動いているPodで実行すると、そのComfyUIは止まってこちらが8188を取る
  （ファイルは消えない。戻すときは元の環境の `restart-comfyui.sh`）
- 再起動だけしたいとき: `bash /opt/h3-fused-refdelta/restart-comfyui.sh`

モデル出典: `MATLOWAI/minimax-h3-fused-turbo-int8-convrot`
（ファイル名・サイズ・SHA256は2026-12-24にHF APIで確認し、リビジョン固定）
