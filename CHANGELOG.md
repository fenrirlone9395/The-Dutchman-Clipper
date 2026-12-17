# Changelog

## 1.1.0

- Preview 5の検証済みビルドを正式版として公開。macOS Universal版とWindows x64 VST3版を配布。
- Short-Term／Integrated LUFSのCSVログを追加。True Peak保護とホストリセット時の処理を改善。

- SAVE／LOADで8つの処理パラメータをユーザープリセットとして保存・読込。
- PRESETメニューからファクトリーとユーザーのプリセットを選択。
- 編集したプリセットは名前に `*` を表示。ホストの状態保存でプリセット名と変更前の値を保持。
- 不正なプリセットを読み込んだ場合は現在の設定を保持。

## 1.1.0 Preview 4

- 製品名の下にビルドのバージョン（`v1.1.0`）を表示。
- LUFS CSVログの開始処理中にも停止要求を反映。書き込みやフラッシュの失敗時は後続行の書き込みを中止。
- True Peak測定でNaNと正負の無限大をゼロとして扱い、測定値への影響を防止。
- Preview 3のCeiling変更時とホストリセット時の修正を継承。

## 1.1.0 Preview 3

- Short-Term／Integrated LUFSのCSVログを追加。100 msごとに時刻と測定区間を記録。
- True Peak有効時にCeilingを下げた際、先読み中の音にも新しい上限を適用。
- ホストリセット時に処理履歴を消去し、再開後の残留音を修正。
- macOS Universal版とWindows x64 VST3試用版を配布。Windows実機は未検証。

## 1.0.1

- VST3／AU／StandaloneをUniversal（arm64＋x86_64）へ統合。
- Apple Silicon版とIntel版を選ばず、同じバンドルをインストールできる配布形式へ変更。
- バージョン表記を1.0.1へ更新。DSPとパラメータの仕様は1.0.0から変更なし。
- arm64ネイティブ／Rosetta x86_64で検証。Intel実機での動作・CPU負荷は未確認。

## 1.0.0

- ステレオリンク100%のLimiter／Maximizer。Drive 0〜+18 dB、Ceiling、Release、Lookahead。
- Oversampling ×1／×2／×4／×8、独立したTrue Peak検出と最終出力の保護。
- Adaptive Knee／Active Transient Shaperと介入量の可視化。
- ステレオInput／Output Peak、GR、True Peak、Short-Term／Integrated LUFS。
- 4つのファクトリープリセット、状態保存・復元、4ノブのホイール操作。
- macOS 14以降のApple Silicon向けVST3／AU／Standalone。

TP保護の安全余裕は0.15 dB。48 kHzでの報告遅延は721サンプル（約15.02 ms）。詳細な試験条件と未検証項目はREADMEを参照。

旧状態の負のDrive値は0 dBへ変換する。ホストが正規化値で記録した旧Driveオートメーションは再確認が必要。
