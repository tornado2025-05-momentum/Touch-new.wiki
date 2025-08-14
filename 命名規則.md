## Commit
- コミット単位は大きすぎずに
- コミットメッセージの最後にはissue番号を入れる
- issue番号を入れることでGitHubのissueにも書かれるから便利
- コミットメッセージのプレフィックスは下記を参考に
  - feat: 新しい機能
  - fix: バグの修正
  - docs: ドキュメントのみの変更
  - style: 空白、フォーマット、セミコロン追加など
  - refactor: 仕様に影響がないコード改善(リファクタ)
  - perf: パフォーマンス向上関連
  - test: テスト関連
  - chore: ビルド、補助ツール、ライブラリ関連
- e.g. chore: update firebase_core #79 fix: firebaseからダウンロードしたファイルも共有できるように #65

参考サイト: https://qiita.com/konatsu_p/items/dfe199ebe3a7d2010b3e

## Branch
- issueごとにブランチを立てる
- Branch名 issue/###-hogehoge
- e.g. issue/79-update-flutter