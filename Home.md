Welcome to the ShogiDojoRatingCalculator wiki!

# イベントストーミング

## 登場人物
- 管理人＝手合係
- 対局者
- Player
- システム

## イベント
- 管理人はサービスにログインをする
- 管理人はPlayerを登録する
- 管理人は対局者AとBに手合いをつける
- 対局者Aは管理人に対局結果を伝える
- 管理人はPlayerAとPlayerBの対局結果をシステムに登録する
- 管理人は対局結果を修正する

- システムはユーザの現在のRと今月の対局結果から次のRを算出する
- システムは公開ページにユーザの情報を表示する


## Model

### Player
- id
- name
- member_id //会員番号
- created_at
- updated_at

## PlayerRating
- id
- player_id
- rating
- created_at


## BattleResult
- id
- winner_player_id 
- losser_player_id
- play_datetime
- created_at
- updated_at





