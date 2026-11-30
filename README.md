# yosshi0127-ios

iOS エンジニアです。Swift / SwiftUI でのアプリ開発と、設計・テスト・検査の仕組みづくりに取り組んでいます。

- **得意なこと**: 小さく保つ設計（クリーンアーキテクチャと DI）、テストしやすい構造、規約の機械検査
- **最近の関心**: Swift 6 の並行性、端末内で完結する画像認識（Vision）、AI と組んだ開発の進め方

## 主な作品

### 写真ドック（PhotoDock）

カメラロールにある「見られたら困る写真」を洗い出す iOS アプリです。カード番号・パスワード・身分証の番号・住所などが写った写真を、ライブラリ全体のスキャンで見つけ、検診の結果票の形で示します。写真は端末の中だけで処理し、外部には送りません。

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/yosshi0127-ios/PhotoDock/main/docs/images/01-home.png" width="200" alt="診断結果票。総合判定と、項目ごとの判定・枚数が並ぶ"></td>
    <td><img src="https://raw.githubusercontent.com/yosshi0127-ios/PhotoDock/main/docs/images/02-scanning.png" width="200" alt="診断中。結果票の表が1枚ごとに埋まっていく"></td>
    <td><img src="https://raw.githubusercontent.com/yosshi0127-ios/PhotoDock/main/docs/images/03-detail.png" width="200" alt="写真詳細。カード番号の位置に枠が重なる"></td>
  </tr>
</table>

| 見どころ | 中身 |
|---|---|
| 設計 | クリーン3層 + swift-dependencies による DI。判断（Policy）と実行（UseCase）を分け、判断は I/O を持たない純粋関数にしている |
| 判定 | Vision の OCR で読んだ文字を、チェックサム・書式・語彙のルールで分類する。合成画像を本物の OCR に通して見逃しと誤検出を数え、ルールを直した |
| テスト | 単体テスト 327 件（Swift Testing）と UI テスト。判定ルールを変えたら版を上げ忘れないよう、テストで検出する |
| 検査の自動化 | 層の違反と注入点の違反は SwiftLint の custom rules、DI の登録漏れはスクリプトで検査し、CI でも回す |
| 記録 | 決めたことと理由、実測の数字、踏んだ罠を文書に残している |

- リポジトリ: [yosshi0127-ios/PhotoDock](https://github.com/yosshi0127-ios/PhotoDock)
- 読みどころ: [アーキテクチャと設計の理由](https://github.com/yosshi0127-ios/PhotoDock/blob/main/docs/architecture.md) / [AI との開発と、機械検査](https://github.com/yosshi0127-ios/PhotoDock/blob/main/docs/development-with-ai.md) / [踏んだ罠](https://github.com/yosshi0127-ios/PhotoDock/blob/main/docs/pitfalls.md)
- 技術: Swift 6 / SwiftUI / Vision / PhotoKit / SwiftData / swift-dependencies / GitHub Actions
- 状態: 個人開発。App Store には出していません

### SwiftArchitectureSample

小規模な iOS 案件向けの、クリーン3層アーキテクチャと DI のサンプル実装です。主題はアーキテクチャで、機能は最小限にしています（全体で 42 ファイル・約 1,350 行）。「過剰にならない構成」を示すことが目的です。写真ドックは、この構成を土台にしています。

| 見どころ | 中身 |
|---|---|
| 依存の向き | `Core` は Foundation 以外を import しない。画面は protocol にしか触らず、実装は外側の層が持つ |
| DI | live / preview / test の3値を登録する。Preview は安全な実装で動き、テストは差し替え忘れをすぐ検知する |
| 規約の強制 | SwiftLint の custom rules とスクリプトで、層の違反・注入点の違反・DI の登録漏れを CI で落とす |

- リポジトリ: [yosshi0127-ios/SwiftArchitectureSample](https://github.com/yosshi0127-ios/SwiftArchitectureSample)
- 技術: Swift 6（strict concurrency）/ SwiftUI / swift-dependencies / SwiftLint / GitHub Actions

### QuizProject

IT の問題に答えながら学べるクイズアプリです（iPhone / iPad）。**同じアプリを2通りの作り方で実装**し、書き方の違いを比べられるようにしました。

| 実装 | UI | 非同期処理 |
|---|---|---|
| パターン1 | UIKit | GCD |
| パターン2 | SwiftUI | Swift Concurrency |

- 問題は公開 API（QuizAPI）から取得し、挑戦の結果と成績は端末に保存してオフラインで見返せます
- リポジトリ: [yosshi0127-ios/QuizProject](https://github.com/yosshi0127-ios/QuizProject)
- 技術: Swift / UIKit / SwiftUI / Alamofire / Realm / GRDB
- 時期: 2023年

## そのほか

学習や試作で作ったものです。

| リポジトリ | 内容 | 時期 |
|---|---|---|
| [FreeTalk](https://github.com/yosshi0127-ios/FreeTalk) | 誰とでも手軽にチャットできる iOS アプリ（Firebase） | 2022年 |
| [DynamicIslandProject](https://github.com/yosshi0127-ios/DynamicIslandProject) | Dynamic Island の試作 | 2023年 |
| [studyCleanArchitecture](https://github.com/yosshi0127-ios/studyCleanArchitecture) | クリーンアーキテクチャの学習 | 2023年 |
| [studyAndroid12-kotlin](https://github.com/yosshi0127-ios/studyAndroid12-kotlin) | Android / Kotlin の学習 | 2023年 |

## 技術

- **言語**: Swift（Swift 6・Swift Concurrency）、Kotlin（学習）
- **UI**: SwiftUI、UIKit
- **設計**: クリーンアーキテクチャ、DI（swift-dependencies）、MVVM
- **フレームワーク**: Vision、PhotoKit、SwiftData、Network
- **テスト・検査**: Swift Testing、XCTest、SwiftLint、GitHub Actions
