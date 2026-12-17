
# The Dutchman Clipper

**Loudness without compromise.**

The Dutchman Clipperは、音圧と音楽的なダイナミクスの両立を目指して設計された、<br>
ステレオマスター用のLoudness Maximizer / Limiterプラグインです。

精密なピーク制御から、積極的なラウドネスの向上まで。<br>
True Peak Limiting、Adaptive Knee、Active Transient Shaperにより、素材や目的に応じた柔軟な音作りを実現します。

単にピークを抑えるだけではなく、<br>
トランジェントの質感やリミッターの応答特性までコントロールできる独自のサウンドデザイン。

ミキシング、マスタリング、ライブ配信など、幅広い用途を想定して設計されています。

![The Dutchman Clipper v1.1.0。LUFS CSVログの記録中](Screenshots/signal.png)

---

## Download

### Stable Release — v1.0.1

- macOS Universal — VST3 / AU / Standalone

**[安定版のダウンロード](https://github.com/fenrirlone9395/The-Dutchman-Clipper/releases/tag/v1.0.1)**

### Preview Release — v1.1.0 Preview 5

| 環境 | 形式 | ZIP |
| --- | --- | --- |
| macOS 14以降（Apple Silicon / Intel） | VST3 / AU / Standalone | [macOS Universal版](https://github.com/fenrirlone9395/The-Dutchman-Clipper/releases/download/v1.1.0-preview5/TheDutchmanClipper-v1.1.0-preview5-macOS-universal.zip) |
| Windows x64 | VST3 | [Windows x64版](https://github.com/fenrirlone9395/The-Dutchman-Clipper/releases/download/v1.1.0-preview5/TheDutchmanClipper-v1.1.0-preview5-Windows-x64.zip) |

処理設定を `.clipper` ファイルとして保存・読込できます。PRESETメニューにファクトリープリセットと既定フォルダー内のユーザープリセットが並びます。

[Preview 5のリリースノートとSHA-256](https://github.com/fenrirlone9395/The-Dutchman-Clipper/releases/tag/v1.1.0-preview5)

[すべてのリリース](https://github.com/fenrirlone9395/The-Dutchman-Clipper/releases)

---

## Features

### True Peak Limiting

サンプルピークだけでなく、インターサンプルピークも考慮した出力保護。<br>
オーバーサンプリング倍率とは独立したTrue Peak検出により、×1でもTP保護が機能します。

### Adaptive Knee

リミッティング時のニー特性を柔軟に調整。<br>
急激なゲインリダクションを抑え、より自然なダイナミクス処理を目指します。

### Active Transient Shaper

アタック部分の減衰形状を調整する独自のトランジェント処理。<br>
ラウドネスを高めながら、音の立ち上がりや質感をコントロールできます。

### Adjustable Lookahead

0〜10 msの可変Lookaheadを搭載。<br>
素材に応じてピーク制御とトランジェントの応答を調整できます。

### Up to 8× Oversampling

×1 / ×2 / ×4 / ×8のオーバーサンプリングに対応。<br>
処理品質とCPU負荷のバランスを用途に応じて選択できます。

### High-Precision DSP

Float32 / Float64処理に対応。<br>
ステレオマスターの最終段に適した精密な信号処理を行います。

### Comprehensive Metering

入出力ピーク、ゲインリダクション、True Peak、Short-Term / Integrated LUFSをリアルタイムに表示。

処理量だけでなく、Adaptive KneeとActive Transient Shaperの介入量も視覚的に確認できます。

### LUFS Logging — Preview

Preview版ではShort-Term / Integrated LUFS、時刻、測定区間を100 msごとにCSVへ記録できます。START LOGで保存先を選び、STOP LOGで停止します。SAVING...が消えると書き込み完了です。エディターを閉じても記録は続きます。

---

## インストール

ホストを終了してZIPを展開し、使用するバンドルを次のフォルダに配置します。<br>
ホストを再起動し、プラグインを再スキャンしてください。

| 環境 | 形式 | 配置先 |
| --- | --- | --- |
| macOS 14以降（Apple Silicon / Intel） | AU | `~/Library/Audio/Plug-Ins/Components/` |
| macOS 14以降（Apple Silicon / Intel） | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS 14以降（Apple Silicon / Intel） | Standalone | `Applications`フォルダなど任意の場所 |
| Windows x64（Preview） | VST3 | `C:\Program Files\Common Files\VST3\` |

macOS版はApple Silicon（arm64）とIntel（x86_64）に対応したUniversalバイナリです。<br>
CPU別の選択や二重インストールは不要です。

**署名について**

macOS版はローカル用アドホック署名付きです。<br>
Developer ID署名・Apple公証は未実施のため、macOSのセキュリティ確認が表示される場合があります。

---

## 操作

### Basic Controls

Driveで処理量を調整し、Ceilingで出力上限を管理します。

| パラメータ | 範囲 | 機能 |
| --- | --- | --- |
| Drive | 0〜+18 dB | リミッターへの入力レベルを調整 |
| Ceiling | −12〜0 dB | 出力上限を設定 |
| Release | 10〜1000 ms | 主Limiterの回復速度を調整 |
| Lookahead | 0〜10 ms | 主Limiterの先行減衰範囲を調整 |

Driveの初期値は0 dB、Ceilingの初期値は−1 dBです。<br>
Ceilingの単位はTrue Peak ON時にdBTP、OFF時にdBFSとなります。

4つのノブはドラッグ、マウスホイール、ダブルクリックによる初期値復帰に対応します。

### Processing Options

| パラメータ | 設定 | 初期値 |
| --- | --- | --- |
| Oversampling | ×1 / ×2 / ×4 / ×8 | ×4 |
| True Peak | ON / OFF | ON |
| Adaptive Knee | ON / OFF | OFF |
| Active Transient Shaper | ON / OFF | OFF |

True Peak検出はオーバーサンプリング倍率から独立しており、×1でもTP保護が機能します。

Adaptive KneeとActive Transient Shaperは、可変ニーとアタックの減衰形状を調整し、介入量を表示します。<br>
Shaperの表示値はTP保護より前の値です。

### Metering

以下の測定値をリアルタイムに表示します。

- Input Peak（L / R）
- Output Peak（L / R）
- Gain Reduction
- True Peak
- Short-Term LUFS
- Integrated LUFS

上部LEDはゲインリダクションを表示します。<br>
RESET LUFSボタンでLUFS測定を初期化できます。

### Presets

PRESETメニューから以下のファクトリープリセットを選べます。

- INITIAL
- MASTER CLEAN
- TRANSIENT
- STREAM SAFE

Preview 5では、SAVEで現在の8つの処理パラメータを `.clipper` に保存し、LOADでファイルを読み込めます。選択後に値を変えると名前に `*` が付きます。ホストがプロジェクトを保存すると、プリセット名と変更状態も復元されます。

### Standalone

Optionsで入出力デバイスを設定します。<br>
音声の回り込みがない経路を確保してから、入力ミュートを解除してください。

---

## Technical Specifications

| 項目 | 仕様 |
| --- | --- |
| チャンネル構成 | Stereo |
| Stereo Link | 100%固定 |
| 信号処理 | Float32 / Float64 |
| Oversampling | ×1 / ×2 / ×4 / ×8 |
| Lookahead | 0〜10 ms |
| True Peak Protection | ON / OFF |
| TP安全余裕 | 0.15 dB |
| ホスト報告遅延（48 kHz） | 721 samples（約15.02 ms） |
| Loudness Metering | Short-Term / Integrated LUFS |
| Dithering | 非搭載 |
| プラグイン形式 | AU / VST3（macOS）、VST3（Windows Preview） |
| Standalone | macOS Universal |

ディザは内蔵していません。<br>
必要に応じてDAWの最終書き出し側で適用してください。

### True Peak Protection

TP保護には**0.15 dBの安全余裕**があります。

Ceilingを−1 dBTPに設定した場合、内部目標は−1.15 dBTPとなります。

TP ONへの移行には20 msかかります。

### Latency Compensation

48 kHzでのホスト報告遅延は**721サンプル（約15.02 ms）**です。

オーバーサンプリング倍率、Lookahead、True PeakのON/OFFによって報告遅延は変わりません。

ホストバイパス時も遅延を合わせます。<br>
ただし、バイパス時およびその移行中のDry信号はCeiling保護の対象外です。

### Backward Compatibility

旧版の負のDrive値は0 dBに変換します。

正規化値で記録された旧Driveオートメーションは、範囲変更により再確認が必要です。

アプリ終了後の設定保持には、ホスト側の保存・復元が必要です。

---

## 検証

### macOS

macOS Sonoma / Apple Silicon環境で、VST3 / AU / Standaloneの3形式のUniversalバンドルをビルドしています。

arm64ネイティブおよびRosetta x86_64の両方で回帰試験を実施しています。

- VST3 pluginval Level 10：PASS
- AU実バンドル処理：確認済み
- Standalone起動：確認済み
- ホイール操作：回帰試験済み
- 状態復元：回帰試験済み

### DSP Validation

独立計器libebur128によるTrue Peak試験を実施しています。

| 検証項目 | 条件 |
| --- | --- |
| サンプルレート | 44.1 / 48 / 96 kHz |
| Oversampling | ×1 / ×2 / ×4 / ×8 |
| 信号処理 | Float32 / Float64 |
| TP合格条件 | 最終出力がCeiling +0.1 dB以内 |

LUFS測定値についても独立計器との比較を実施しています。

5分相当の連続処理はオフライン試験です。

### REAPERでのプリセット状態復元

macOS／Apple SiliconのREAPER 7.86でPreview 5のVST3を読み込み、別プロセスでプロジェクトを開き直した後にプリセット名、変更前のパラメータ、編集値が復元されることを確認しました。ファイル保存・読込は回帰試験で検証しました。REAPER内のファイルダイアログ操作は未検証です。

### Windows x64 — Preview

Preview 5はCIで回帰試験3件とpluginval Level 5（GUI試験を除く）に合格しました。Windows実機でのDAW、画面操作、音声デバイスは未検証です。

### 未検証・検証範囲外の項目

以下の項目については、検証を網羅していません。

- Intel Mac実機での音声入出力およびCPU負荷
- 全DAWでの遅延補償
- AUのシステムスキャンおよびauval
- Steinberg標準Validator
- 実デバイス入出力での長時間稼働
- Windows実機DAWでの動作

---

## ライセンス

個人・商用の音楽制作に使える無償の独自ライセンスで、バイナリを配布しています。

オープンソース製品ではなく、このリポジトリには製品ソースを含みません。

- [利用条件](LICENSE.txt)
- [第三者ライセンス表記](THIRD_PARTY_NOTICES.md)
