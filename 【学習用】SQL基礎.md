# 学習環境の準備

## 学習用フォルダ作成

```bash
mkdir ~/Desktop/study-sql
```

## DB Browser for SQLite インストール

1. 下記のリンクにアクセスして、インストーラーをダウンロードします。

   https://sqlitebrowser.org/dl/

   <img width="500" alt="sqlite_install_01" src="https://user-images.githubusercontent.com/97431640/187019954-26958537-94b3-4dd6-9ca2-372d2a7ba51b.svg">

2. インストーラーを実行します。
3. アプリを起動します。

## 言語設定の変更

1. メニューバーの「DB Browser for SQLite」から「Preferences」を選択します。

   <img width="500" alt="sqlite_language_setting_01" src="https://user-images.githubusercontent.com/97431640/187020007-d6794510-752c-48db-b2f6-5468e2ba98f5.svg">

2. 「Language」から「Japanese（Japan）」を選び「Sava」を押下します。

   <img width="500" alt="sqlite_language_setting_02" src="https://user-images.githubusercontent.com/97431640/187020015-4522e6c2-cd3e-4f6d-a42a-b257fb89cf6f.svg">

3. アプリを再起動します。
4. 日本語になっていればOKです。

   <img width="500" alt="sqlite_language_setting_03" src="https://user-images.githubusercontent.com/97431640/187020020-f320a6c8-ad05-4191-8369-2080e86c5f5b.svg">

## その他設定

### SQL

- コード補完の有効化します。
- キーワードを大文字にします。

1. メニューバーの「DB Browser for SQLite」から「Preferences」を選択します

   <img width="500" alt="sqlite_other_setting_01" src="https://user-images.githubusercontent.com/97431640/187020097-9106dc7b-5e99-4f45-9de8-aec66bf48fbb.svg">
   
2. メニューから「SQL」を選択し、「コード補完」と「キーワードを大文字に」にチェックを入れて「Save」を押下します

   <img width="500" alt="sqlite_other_setting_02" src="https://user-images.githubusercontent.com/97431640/187020123-5b8b08f3-014f-41c1-b19d-b865d26eb5dc.svg">

### データ閲覧

- フォントの指定

1. メニューバーの「DB Browser for SQLite」から「Preferences」を選択します。

   <img width="500" alt="sqlite_other_setting_01" src="https://user-images.githubusercontent.com/97431640/187020117-b002493b-d085-4b06-b34b-5d40a07e8901.svg">

2. メニューから「データ閲覧」を選択し、「フォント」と「フォントサイズ」に任意の値を選択・入力して「Save」を押下します。

   <img width="500" alt="sqlite_other_setting_02" src="https://user-images.githubusercontent.com/97431640/187020043-b9c52478-4f0d-4ada-85bd-cd692213f5b3.svg">

# SQL学習

## テーブル設計

### ER図

<img width="500" alt="ER図" src="https://user-images.githubusercontent.com/97431640/187053859-828fed4a-bb1a-4f50-8eb6-39b1afe0981f.svg">

### テーブル定義

#### roles（役割）

<img width="700" alt="roles" src="https://user-images.githubusercontent.com/97431640/187221026-c0c61de4-312c-4f48-9a06-18abecf6b626.svg">

#### employees（社員）

<img width="700" alt="employees" src="https://user-images.githubusercontent.com/97431640/187221070-7db96e4f-cde2-4cef-ac97-8f608861832e.svg">

#### projects（プロジェクト）

<img width="700" alt="projects" src="https://user-images.githubusercontent.com/97431640/187221101-124cc0bf-760d-4863-99df-fb2848db0b90.svg">

#### departments（部署）

<img width="700" alt="departments" src="https://user-images.githubusercontent.com/97431640/187221146-19036483-ce27-4bf6-a089-134b52e8a8c4.svg">

### SQL

#### テーブル作成（CREATE）

```sql
-- 役割テーブル
CREATE TABLE IF NOT EXISTS roles (
    employee_number     INTEGER,
    project_code        TEXT,
    name                TEXT        NOT NULL,
    PRIMARY KEY(employee_number, project_code),
    FOREIGN KEY(employee_number) REFERENCES employees(number),
    FOREIGN KEY(project_code) REFERENCES projects(code)
);

-- 社員テーブル
CREATE TABLE IF NOT EXISTS employees (
    number             INTEGER,
    name               TEXT        NOT NULL,
    age                INTEGER,
    department_code    TEXT        NOT NULL,
    PRIMARY KEY(number AUTOINCREMENT),
    FOREIGN KEY(department_code) REFERENCES departments(code)
);

-- プロジェクトテーブル
CREATE TABLE IF NOT EXISTS projects (
    code    TEXT,
    name    TEXT    NOT NULL,
    PRIMARY KEY(code)
);

-- 部署テーブル
CREATE TABLE IF NOT EXISTS departments (
    code    TEXT,
    name    TEXT    NOT NULL,
    PRIMARY KEY(code)
);
```

#### データ追加（INSERT）

```sql
-- 部署テーブル
INSERT INTO departments (code, name) VALUES ('B01', '企画部');
INSERT INTO departments (code, name) VALUES ('B02', '開発部');

-- 社員テーブル
INSERT INTO employees (number, name, age, department_code) VALUES (null, '田中', 50, 'B01');
INSERT INTO employees (number, name, age, department_code) VALUES (null, '山田', 40, 'B01');
INSERT INTO employees (number, name, age, department_code) VALUES (null, '佐藤', 25, 'B02');
INSERT INTO employees (number, name, age, department_code) VALUES (null, '鈴木', 30, 'B02');
INSERT INTO employees (number, name, age, department_code) VALUES (null, '田中', 22, 'B02');

-- プロジェクトテーブル
INSERT INTO projects (code, name) VALUES ('P0001', 'アプリ企画');
INSERT INTO projects (code, name) VALUES ('P0002', 'Web企画');
INSERT INTO projects (code, name) VALUES ('P0003', 'アプリ開発');
INSERT INTO projects (code, name) VALUES ('P0004', 'Web開発');

-- 役割テーブル
INSERT INTO roles (employee_number, project_code, name) VALUES (1, 'P0001', 'PM');
INSERT INTO roles (employee_number, project_code, name) VALUES (1, 'P0002', 'PM');
INSERT INTO roles (employee_number, project_code, name) VALUES (2, 'P0002', 'PL');
INSERT INTO roles (employee_number, project_code, name) VALUES (3, 'P0003', 'SE');
INSERT INTO roles (employee_number, project_code, name) VALUES (3, 'P0004', 'PG');
INSERT INTO roles (employee_number, project_code, name) VALUES (4, 'P0003', 'PG');
INSERT INTO roles (employee_number, project_code, name) VALUES (5, 'P0004', 'PG');
```

#### データ取得（SELECT）

```sql
SELECT
    r.employee_number AS '社員番号',
    emp.name AS '社員名',
    emp.age AS '年齢',
    dept.name AS '部署名',
    pj.name AS 'プロジェクト名',
    r.name AS '役割'
FROM
    roles r

-- 社員テーブルと結合
JOIN employees emp
    ON  emp.number = r.employee_number

-- プロジェクトテーブルと結合
JOIN projects pj
    ON  pj.code = r.project_code

-- 部署テーブルと結合
JOIN departments dept
    ON emp.department_code = dept.code;
```

#### データ更新（UPDATE）

```sql
-- 部署名を更新
UPDATE departments SET name = 'システム企画部' WHERE code = 'B01';
```

#### データ削除（DELETE）

```sql
-- 社員を削除
DELETE FROM roles WHERE employee_number = 5;
DELETE FROM employees WHERE number = 5;

-- 社員を全て削除
DELETE FROM roles;
DELETE FROM employees;
```


