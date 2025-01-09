# 環境構築

## プロジェクト作成

1. プロジェクトを作成します

   ```bash
   $ mkdir ~/Desktop/study-tsc
   ```

1. プロジェクトへ移動します

   ```bash
   $ cd ~/Desktop/study-tsc
   ```

## TypeScriptインストール

1. プロジェクトを初期化します

   ```
   $ npm init -y
   ```

1. 下記のコマンドを実行してインストールします

   ```bash
   $ npm install typescript
   ```

1. バージョンを確認します

   ```bash
   $ npx tsc --version
   ```

## トランスパイル設定

- `tsconfig.json` を作成します

    ```bash
    $ npx tsc --init
    ```

- `tsconfig.json` を設定します

    - compilerOptions

        - outDir
            ```json
            "compilerOptions": {
            	"outDir": "./dist"
            }
            ```

    - include
        ```json
        "include": ["./src/**/*.ts"]
        ```

# プログラム実行

## コーディング

1. `src`フォルダを作成します

   ```bash
   $ mkdir ./src
   ```

1. `src/index.ts` を作成します

   ```bash
   $ touch ./src/index.ts
   ```

1. `src/index.ts` を編集します

   ```tsx
   const message: string = "Hello World!";
   // const message: string = 100;
   console.log(message);

   const userName: string = "John";
   console.log(hello(userName));

   function hello(name: string): string {
     return `こんにちは、${name}さん`;
   }
   ```

## プログラム実行

1. トランスパイルを実行します

   ```bash
   $ npx tsc
   ```

1. プログラムを実行します

   ```bash
   $ node ./dist/index.js
   ```

## Watchモード

Watchモードで実行します

```bash
$ npx tsc --watch
```