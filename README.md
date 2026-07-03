### TryHackMe: Windows Fundamentals 2 - 攻略備忘録

AI（Gemini）と対話しながら、TryHackMeの「Windows Fundamentals 2」ルームを攻略した際の手順や思考プロセスをまとめたリポジトリです。  
単なる答えのメモではなく、「どのツールを使い、どのようにシステムを調査したか」のプロセスを記録しています。

* * *

### 📌 学んだ主要なツールと起動コマンド

System Configuration（システム構成：`msconfig`）の「Tools」タブを基点に、Windowsの各種管理ツールの実行ファイルを学びました。

対象のツール名

実行ファイル名 (Command)

役割・確認した内容

**System Configuration**

`msconfig`

各種管理ツールの基点、サービス一覧の確認

**User Account Control**

`UserAccountControlSettings.exe`

UAC（ユーザーアカウント制御）のセキュリティレベル確認

**Computer Management**

`compmgmt.msc`

システム管理全般（タスクスケジューラ、共有フォルダ）

**System Information**

`msinfo32` (または `.exe`)

ライセンス登録名、環境変数（ComSpecなど）の確認

**Resource Monitor**

`resmon.exe`

CPUやメモリ、ネットワークなどのリソース監視

**Registry Editor**

`regedt32.exe`

Windowsのシステム設定（レジストリ）の編集ツール

* * *

### 🛠️ 各タスクの調査プロセスとアプローチ

### 1\. サービスの製造元調査 (Task 4)

*   **課題**: `Systems Internals` が製造元となっているサービス名を特定する。
*   **プロセス**:
    1.  `msconfig` を起動。
    2.  「Services」タブで不要なMicrosoft製サービスを非表示にするため、**「Hide all Microsoft services」** にチェックを入れる。
    3.  「Manufacturer」列をクリックしてA-Z順に並び替え、該当サービスを特定。

### 2\. ライセンス登録名の確認 (Task 4)

*   **課題**: Windowsのライセンスが誰に登録されているか。
*   **プロセス**: `winver` コマンドをファイル名を指定して実行し、ポップアップされた画面下部の「licensed under... to:」の項目を目視で確認。

### 3\. タスクスケジューラの調査 (Task 5)

*   **課題**: `npcapwatchdog` タスクの実行タイミング（トリガー）を特定する。
*   **プロセス**:
    1.  `compmgmt.msc`（コンピューターの管理）を起動。
    2.  「Task Scheduler Library」から対象タスクをダブルクリック。
    3.  **「Triggers（トリガー）」** タブを開き、詳細設定（Details）の英文を細かく確認。

### 4\. 隠し共有フォルダーの特定 (Task 5)

*   **課題**: 共有されている隠しフォルダー（末尾に `$` がつくもの）の名前を特定する。
*   **プロセス**:
    1.  `compmgmt.msc` 内の「Shared Folders」＞「Shares」を開く。
    2.  省略されていた文字（...）を確認するため、対象項目を**ダブルクリックしてプロパティを開き**、正確なフルネームを抽出。

### 5\. 環境変数とネットワークヘルプの調査 (Task 7)

*   **課題**: 環境変数 `ComSpec` の値、および `ipconfig` コマンドの詳細表示オプション。
*   **プロセス**:
    *   `msinfo32` の「Software Environment」＞「Environment Variables」から該当の値を調査。
    *   コマンドプロンプトで **`ipconfig /?`** を実行し、出力された英文ヘルプの全体を注視して詳細オプションを特定。

* * *

### 🚀 この学習を通じて得た教訓

*   **全体を注意深く観察する**: コマンドのヘルプ画面や、省略された文字列（...）など、画面の隅々まで目を通すことで正解に辿り着けることを学んだ。
*   **同じ画面へのルートは複数ある**: `msconfig` を開くだけでも、検索、ファイル名を指定して実行、管理ツールメニュー、コントロールパネルなど、複数のアプローチが存在することへの理解が深まった。
