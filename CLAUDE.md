# このリポジトリで作業する Claude へ

## 言語

- **ユーザーへの返事は、すべて日本語で書く。** 作業の途中の短い報告（「〇〇を確認します」など）、最後のまとめ、質問、エラーの説明も含めて、例外なく日本語にする
- ユーザーが英語で書いてきたときだけ、英語で返してよい
- コミットメッセージ・コードのコメント・README も日本語で書く（これまでどおり）

## このリポジトリについて

- 「行列のできるラーメン店」：ブラウザで遊べる 3D のラーメン屋ゲーム（Web 版は GitHub Pages、Android 版は Capacitor）
- 公開ページ: https://techgymjp.github.io/ramen/
- `main` に push すると GitHub Pages と Android の動作確認用 APK（Release `android-latest`）が更新される
- Android 化の構成は techgymjp/jet-fighter の `docs/ANDROID_PORTING.md`、techgymjp/jackal と同じ

## アイコン（2026-12-23 に刷新済み）
- アプリとストアのアイコンは、小さくても見やすい新しい絵に変えた。前の絵に戻さない。
- 作業を始める前に、既定ブランチの最新の状態を取り込む。古いブランチのアイコン画像で上書きしない。
- アイコンの元画像：このリポジトリでは `docs/store/icon-512.png`、`assets/icon-only.png`、`assets/icon-background.png`、`android/app/src/main/res/mipmap-xxxhdpi/ic_launcher_background.png`（ストア用 512×512 と、アダプティブアイコンの背景用の1枚絵。前景 ic_launcher_foreground は透明、monochrome は使わない）。原本は techgymjp/play-publisher の `store/icons-20261223/store/ramen.png`（512×512）と `store/icons-20261223/app/ramen.png`（432×432、背景用）。アイコンやストア用の画像を作り直すときは、必ずこの元画像を使う。
- 前のアイコンの控えは、techgymjp/play-publisher の `store/icons-backup/`（ブランチ `claude/magical-albattani-2b4u6f`。main には未反映）にある。
