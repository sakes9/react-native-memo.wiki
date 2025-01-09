## [Prettier](https://prettier.io/docs/en/install.html)

### 拡張機能をインストール

1. **Visual Studio Code を起動して、拡張機能を開く**  
   左サイドバーの「拡張機能（Extensions）」アイコンをクリックします。  
   <img width="500" alt="Prettier_00001" src="https://user-images.githubusercontent.com/97431640/151375887-b1c14041-b8cc-44c2-9c92-3806f0e0d820.png">

2. **検索バーに「Prettier」と入力**  
   検索結果に表示された「Prettier - Code formatter」を選択し、「インストール」ボタンをクリックします。  
   <img width="500" alt="Prettier_00002" src="https://user-images.githubusercontent.com/97431640/151375898-2a101732-bfac-45e9-9580-bc46c31f4c71.png">

3. **インストール完了を確認**  
   インストールが完了すると、拡張機能一覧に「Prettier - Code formatter」が表示されます。  
   <img width="500" alt="Prettier_00003" src="https://user-images.githubusercontent.com/97431640/151375904-96d337b4-bac6-4fd7-98f3-04482d5a408b.png">

### .prettierrc.js ファイルの作成

1. **プロジェクトルートで右クリック**  
   「新しいファイルを追加」を選択します。  
   <img width="500" alt="Prettier_00004" src="https://user-images.githubusercontent.com/97431640/151375912-1a5db47e-2821-4963-bd28-958afa29b938.png">

2. **ファイル名を入力**  
   `.prettierrc.js` と命名してファイルを作成します。  
   <img width="500" alt="Prettier_00005" src="https://user-images.githubusercontent.com/97431640/151375914-d1f7bcf8-485f-480a-b46f-9ffc9b8ff9a4.png">

3. **設定内容を記載**  
   以下の内容を `.prettierrc.js` ファイルに記載します。

    ```javascript
    module.exports = {
      // 文末のカンマ設定
      //  none: カンマをつけない（デフォルト）
      //  es5:  一部にカンマをつける
      //  all:  全てにカンマをつける
      trailingComma: 'es5',
      // 折り返す行の長さを指定する。
      printWidth: 150,
      // インデントレベルごとのスペースの数を指定する。
      tabWidth: 2,
      // スペースではなくタブでインデントを行うか指定する。
      useTabs: false,
      // 行末にセミコロンを付与するか指定する。
      semi: true,
      // 文字列の囲みをダブルクォーテーションではなく、シングルクォーテーションにするか指定する。
      singleQuote: true,
      // オブジェクトのプロパティを引用符で囲むか指定する。
      // "as-needed" - 必要な場合にのみ、引用符で囲む。
      // "consistent" - オブジェクト内の少なくとも 1 つのプロパティに引用符が必要な場合は、すべてのプロパティを引用符で囲む。
      // "preserve"- オブジェクトのプロパティでの入力の引用符の使用を尊重する。
      quoteProps: 'as-needed',
      // 複数要素の末尾の後ろにカンマを付与するかどうか指定する。
      // "all"- 可能な限り末尾のカンマを付与する。
      // "es5"- ES5 で有効な末尾のカンマ (オブジェクト、配列など)。TypeScript の型パラメーターの末尾にカンマは付与しない。
      // "none"- 末尾にカンマを付与しない。
      trailingComma: 'none',
      // オブジェクト内の要素と括弧の間にスペースを出力するか指定する。
      bracketSpacing: true,
      // アロー関数のパラメーターをカッコで囲むか指定する。
      // "always" - 常に括弧を含める。例：(x) => x
      // "avoid" - 可能な場合は括弧を省略する。例：x => x
      arrowParens: 'avoid',
      // プラグマを含むファイルのみにフォーマットを行うか指定する。
      requirePragma: false,
      // プラグマを挿入するか指定する。
      insertPragma: false,
      // 改行コードを指定する。
      // "lf"– 改行のみ ( \\\\n)、Linux と macOS、および git リポジトリ内で一般的。
      // "crlf"- キャリッジ リターン + ライン フィード文字 ( \\\\r\\\\n)、Windows で一般的。
      // "cr"- 復帰文字のみ ( \\\\r)、非常にまれに使用される。
      // "auto"- 既存の行末を維持する。 (1つのファイル内の混合値は、最初の行の後に何が使用されているかを確認することで正規化される)
      endOfLine: 'auto',
      // 組み込み言語のフォーマットを有効にするか指定する。
      // "auto"– Prettier が自動的に識別できる場合は、埋め込みコードをフォーマットする。
      // "off"- 埋め込みコードを自動的にフォーマットしない。
      embeddedLanguageFormatting: 'auto',
    };
    ```

### Visual Studio Code のフォーマッターを Prettier に設定

1. **コマンドパレットを開く**  
   「Ctrl + Shift + P」または「Command + Shift + P」を押して、コマンドパレットを表示します。

2. **「Settings: Open Workspace Settings (JSON)」を選択**  
   設定画面を JSON モードで開きます。

3. **以下の設定を追加**  
   保存して終了します。

    ```json
    {
      // デフォルトのフォーマッターとしてPrettierを使用する
      "editor.defaultFormatter": "esbenp.prettier-vscode",
      // ファイルを保存する際に、自動的にフォーマットを適用させない
      "editor.formatOnSave": false,
      // ファイルを保存する際に、自動的にimport文をフォーマットする
      "editor.codeActionsOnSave": {
        "source.organizeImports": "explicit"
      },
      // ファイルを保存する際に、自動的にフォーマットを適用させるファイルを限定する
      "[javascript]": {
        "editor.formatOnSave": true
      },
      "[javascriptreact]": {
        "editor.formatOnSave": true
      },
      "[typescript]": {
        "editor.formatOnSave": true
      },
      "[typescriptreact]": {
        "editor.formatOnSave": true
      }
    }
    ```

## [EditorConfig](https://editorconfig.org/)

### **拡張機能をインストール**

1. **Visual Studio Code を起動して、拡張機能を開く**  
   左サイドバーの「拡張機能（Extensions）」アイコンをクリックします。  
   <img width="500" alt="EditorConfig for VS Code_00001" src="https://user-images.githubusercontent.com/97431640/151367472-1ddf22ac-3002-4cac-9143-cd4da33e3fcc.png">

2. **検索バーに「EditorConfig」と入力**  
   検索結果に表示された「EditorConfig for VS Code」を選択し、「インストール」ボタンをクリックします。  
   <img width="500" alt="EditorConfig for VS Code_00002" src="https://user-images.githubusercontent.com/97431640/151367477-5202feb8-845b-4d08-bcc6-af7273002f21.png">

3. **インストール完了を確認**  
   インストールが完了すると、拡張機能一覧に「EditorConfig for VS Code」が表示されます。  
   <img width="500" alt="EditorConfig for VS Code_00003" src="https://user-images.githubusercontent.com/97431640/151367490-d2ada83e-1cf7-4747-b836-86d9abe29fc6.png">

### **.editorconfig ファイルの作成**

1. **プロジェクトルートで右クリック**  
   「新しいファイルを追加」を選択します。  
   <img width="500" alt="EditorConfig for VS Code_00004" src="https://user-images.githubusercontent.com/97431640/151367495-ba0d49b0-1e98-4e4d-be5a-ed22d75fa6f4.png">

2. **ファイル名を入力**  
   `.editorconfig` と命名してファイルを作成します。  
   <img width="500" alt="EditorConfig for VS Code_00005" src="https://user-images.githubusercontent.com/97431640/151367497-a25ceff4-4e2b-4b4f-88c7-60fb7dcd6d2b.png">

3. **設定内容を記載**  
   以下の内容を `.editorconfig` ファイルに記載します。

    ```plaintext
    root = true

    [*]
    # インデントスタイル （tab / space）
    indent_style = space

    # インデントサイズ
    indent_size = 2

    # 改行コード（lf/cr/crlf）
    end_of_line = lf

    # 文字コード
    charset = utf-8

    # 文末スペースのトリミング （true: 削除する / false: 削除しない）
    trim_trailing_whitespace = true
    [*.md] # Markdownファイルはトリミングしない
    trim_trailing_whitespace = false

    # 最終行の改行 （true: 改行を入れる / false: 改行を入れない）
    insert_final_newline = true
    ```

## [Color Highlight](https://marketplace.visualstudio.com/items?itemName=naumovs.color-highlight)

### 拡張機能をインストール

1. **Visual Studio Code を起動して、拡張機能を開く**  
   左サイドバーの「拡張機能（Extensions）」アイコンをクリックします。  
   <img width="500" alt="CodeHighlight_00001" src="https://user-images.githubusercontent.com/97431640/170706901-de2105bf-58a0-4fb8-9ff0-bca969b359c2.png">

2. **検索バーに「Color Highlight」と入力**  
   検索結果に表示された「Color Highlight」を選択し、「インストール」ボタンをクリックします。  
   <img width="500" alt="CodeHighlight_00002" src="https://user-images.githubusercontent.com/97431640/170707016-db10ff2e-92e2-4645-8a9b-902f2c47f3fd.png">

3. **インストール完了を確認**  
   インストールが完了すると、拡張機能一覧に「Color Highlight」が表示されます。  
   <img width="500" alt="CodeHighlight_00003" src="https://user-images.githubusercontent.com/97431640/170707250-6270e363-e001-46b9-982a-63ae608883d5.png">

## その他推奨拡張機能

1. **[Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)**  
   スペルミスを検出してハイライトします。

2. **[indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)**  
   インデントの深さを色分けして表示します。

3. **[Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)**  
   不要な末尾スペースを検出してハイライトします。

4. **[vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)**  
   ファイルやフォルダにアイコンを適用して視認性を向上させます。

5. **[zenkaku](https://marketplace.visualstudio.com/items?itemName=mosapride.zenkaku)**  
   全角スペースをハイライトして検出します。