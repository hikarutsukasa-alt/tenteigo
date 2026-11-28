# 天霆號

ゲームや動画の画面を補完する Windows 向けリアルタイムフレーム補完ソフトです。

## ダウンロード

配布ファイルは [Releases](../../releases) に掲載します。Windows x64向けのプレビュー版には、対応ソースとSHA-256チェックサムを添えます。

## 使い方

1. Windows版ZIPを右クリックし、「すべて展開」を選びます。
2. 展開先の `天霆號.exe` を開きます。
3. 「画面のリアルタイム補完」タブで対象を選び、「補完プレビューを開始」を押します。
4. 終わるときは「停止」または `Ctrl + Alt + F10` を使います。

対応環境・既知の制限・設定の詳細は、配布ZIPの `readme.txt` と同梱の説明書に記載しています。

## フレーム補完の方式

- **NVIDIA Optical Flow（GPU shared／Adaptive）** — GeForceのハードウェア光学フローで、キャプチャした前後の画像から動きを推定し、中間フレームを生成します。画面補完用ランタイムは同梱です。Adaptiveでは負荷に応じて内部解像度やFPSを調整します。 [NVIDIA Optical Flow公式資料](https://developer.nvidia.com/opticalflow/download)
- **AMD FidelityFX Optical Flow（試験機能）** — AMDのFidelityFX Optical Flow 1.1.2で動きを推定し、天霆號のシェーダーで中間フレームを作ります。この動き推定技術はAMD FSR 3にも使われています。対応するRadeon・GeForceで利用できます。 [AMD FidelityFX Optical Flow公式資料](https://gpuopen.com/manuals/fidelityfx_sdk/techniques/optical-flow/)
- **汎用GPU（軽量／高品質）** — Direct3D 11のシェーダーで動き推定とフレーム補完を行います。まず試す場合は軽量モードを選べます。

DLSS Frame Generationは、対応ゲームなどが深度やモーションベクトルを渡すNVIDIAの別機能です。天霆號はWindowsで取得した画面を補完します。 [NVIDIA DLSS Frame Generationの統合資料](https://developer.nvidia.com/rtx/streamline/get-started)

## 動作条件

| 項目 | 条件 |
| --- | --- |
| OS | Windows 11 x64を推奨。画面補完にWindows Graphics Captureを使用します。 .NET Desktop Runtimeは同梱です。 |
| NVIDIA Optical Flow | Vulkan光学フロー対応のGeForceと対応ドライバー。基本のキャプチャ対象はモニター全体です。 |
| FidelityFX Optical Flow | DirectX 12、Shader Model 6.2、Wave OpsをサポートするGPU・ドライバー。旧版の短時間試験ではRTX 5070、RTX 5060 Ti、内蔵Radeonで開始・停止を確認しました。 |
| 汎用GPU | Direct3D 11対応GPU・ドライバー。 |
| 画面と表示 | ウィンドウまたはボーダーレス表示を推奨します。HDR維持を使う場合は、対応モードと対象モニターのWindows HDR設定が必要です。表示できるFPSは元の映像、GPUの負荷、モニターのリフレッシュレートで変わります。 |

## 不具合報告

[Issues](../../issues) に、アプリの版、GPU、使用モード、再現手順を添えて報告してください。
