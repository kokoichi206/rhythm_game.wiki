Welcome to the rhythm_game wiki!

## 力を入れたこと
- Git の使い方[（Git Graph）](https://github.com/kokoichi206/rhythm_game/issues/42#issuecomment-906565509)
- Issue を活用する
  - Bug ([47](https://github.com/kokoichi206/rhythm_game/issues/47))

## Git　ルール
- ブランチの育て方
  - メインブランチからは、マイルストーンごとにブランチを切る
  - マイルストーンからは、イシューごとにブランチを切る
- コミットログのルール
  - １行で、「prefix: comment (\#issue num)」
- main の　push をトリガーに、apk ファイル生成とテスト実行を行う
  - [例](https://github.com/kokoichi206/rhythm_game/actions/runs/1182074494)

## Android ルール
- Android 中でのログの取り方のルール
  - `Log.d(tag, message)`などの`tag`には、クラス名を使うことにする
    - [Ref: 公式](https://developer.android.com/reference/android/util/Log.html?hl=ja)



