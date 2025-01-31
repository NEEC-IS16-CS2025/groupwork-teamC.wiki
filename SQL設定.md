# データベース設定ドキュメント

## 基本情報
- データベース名: `teamc`
- 文字コード: `utf8mb4`
- 照合順序: `utf8mb4_general_ci`
- エンジン: `InnoDB`

## テーブル一覧

### studentsテーブル
- 説明: 生徒情報を管理するテーブル
- カラム情報:
  | カラム名 | データ型 | NULL許可 | デフォルト値 | 説明 |
  |----------|----------|----------|--------------|------|
  | id | int(255) | NOT NULL | - | 主キー |
  | first_name | varchar(20) | NOT NULL | - | 名 |
  | last_name | varchar(20) | NOT NULL | - | 姓 |
  | teacher_id | int(255) | NOT NULL | - | 担当教師ID |
  | birth_date | date | NOT NULL | - | 生年月日 |
  | notes | text | NOT NULL | - | 備考 |

- インデックス:
  - PRIMARY KEY (`id`)
  - INDEX (`teacher_id`)

### teachersテーブル
- 説明: 教師情報を管理するテーブル
- カラム情報:
  | カラム名 | データ型 | NULL許可 | デフォルト値 | 説明 |
  |----------|----------|----------|--------------|------|
  | id | int(255) | NOT NULL | - | 主キー |
  | password | varchar(255) | NOT NULL | - | パスワード |
  | first_name | varchar(20) | NOT NULL | - | 名 |
  | last_name | varchar(20) | NOT NULL | - | 姓 |
  | email | varchar(50) | NOT NULL | - | メールアドレス |
  | authority | varchar(20) | NOT NULL | - | 権限レベル |
  | notes | text | NOT NULL | - | 備考 |

- インデックス:
  - PRIMARY KEY (`id`)

## リレーションシップ
- `students.teacher_id` → `teachers.id`

## 初期データ
- teachersテーブルにテストデータが1件登録済み
  - id: 1
  - 名前: 山田 太郎
  - メール: test@example.com
  - 権限: admin


