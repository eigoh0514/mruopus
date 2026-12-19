# mruopus.dll

Ogg Opus（`.opus`）のサウンドを再生・書き出す Windows 用の DLL です。C の関数（`extern "C"`）で呼び出せるので、C / C++ のほか、DLL を読み込める言語から使えます。
ALC Software Laboratory（ALCSoftLab）が無料で配布しています。

- 今の版: **1.4.0.0**（2026-12-20）
- ダウンロード: このリポジトリの [Releases](../../releases)
- 変更の履歴: [CHANGELOG.md](CHANGELOG.md)
- サイト: https://alcsoftlab.com/tools/mruopus

> このリポジトリには、説明の文書だけを置いています。DLL・見本は Releases の zip に入っています。
> DLL のソースコードは公開していません。

## 目次

[できること](#できること) ・ [動く環境](#動く環境) ・ [zip の中](#zip-の中) ・ [見本の動かし方](#見本の動かし方) ・ [使い方の流れ](#使い方の流れ) ・ [ライセンス](#ライセンス) ・ [ダウンロード](#ダウンロード) ・ [LUMINA Engine との関係](#lumina-engine-との関係) ・ [問い合わせ先](#問い合わせ先)

## できること

- 再生（ファイル・メモリから）: ループ・ループの位置・A-B リピート・音量・ミュート・パン・フェード・シーク・再生速度の変更（Simple / WSOLA / PhaseVocoder）・キューポイント・OpusTags の読み取り
- 2 曲のクロスフェード（`OpusCrossfade_*`）
- 効果音のプール（`OpusSePool_*`。優先度つき）
- エンコード（float PCM → Ogg Opus、Ogg ファイルへの書き出し。`OpusEncoder_*`）
- 出力は WASAPI（共有・排他）と WaveOut。既定の機器が替わった時は自動でつなぎ直します
- Opus は 48,000 Hz・2 チャンネルまでです（ほかの周波数は前もって変換してください）

## 動く環境

| 項目 | 内容 |
|---|---|
| OS | Windows 10 / 11（x64） |
| 呼び出す EXE | 64 ビット（x64）で作ります（DLL は x64 だけ） |
| ランタイム | DLL は要りません（C ランタイムを静的リンク）。ビルド済みの見本の exe は Visual C++ 再頒布可能パッケージ（x64・最新版）が要ります |
| 置き場所 | 呼び出し元の EXE と同じフォルダ |

## zip の中

| 場所 | 中身 |
|---|---|
| `README.html` / `.txt`・`CHANGELOG.html` / `.txt` | はじめに読む説明・変更の履歴 |
| `html\USAGE.html` / `.txt` | 使い方（関数の一覧・見本の動かし方） |
| `html\LICENSE.html` / `.txt` | 使用許諾と、中で使う外のライブラリのライセンスの全文 |
| `bin\` | `mruopus.dll`・ビルド済みの見本 `mruopus_sample.exe`・`run_sample.bat` |
| `sample\` | 公開用のヘッダ（`include`）・見本のソース（`src`）・Visual Studio 2022 / 2026 のプロジェクト（`project\VC2022`・`VC2026`） |
| `GitHub版について.txt` | GitHub 版で外した物と、見本の動かし方 |

**GitHub の zip には、見本のサウンドのファイル（`bgm.opus`・`next.opus`・`se.opus`）を入れていません。** 見本のサウンドの入った zip は、サイト（https://alcsoftlab.com/tools/mruopus）からダウンロードできます。DLL・見本の exe・ヘッダ・説明書は、サイトの zip と同じ物です。

## 見本の動かし方

1. zip を右クリック →「プロパティ」→「許可する」にチェックを入れてから解凍します。
2. 自分で用意したファイルを、次のどちらかの形で見本に渡します。
   - `bin` フォルダに次の名前で置いて、`run_sample.bat` をダブルクリックする
     - `bgm.opus`: BGM
     - `se.opus`: 効果音（S キー）
     - `next.opus`: クロスフェードの先の曲（X キー）
   - ファイルを `run_sample.bat` のアイコンにドラッグ＆ドロップする（コマンドプロンプトなら `mruopus_sample.exe bgm.opus se.opus next.opus` の形）
3. 見本のソースは `sample\src`、Visual Studio のプロジェクトは `sample\project\VC2022`（`.sln`）・`VC2026`（`.slnx`）にあります。

## 使い方の流れ

1. `LoadLibraryW(L"mruopus.dll")` で読み、`GetProcAddress` で関数を取ります。
2. `Opus_InternalInit()` → `OpusPlayer_Create()` → `OpusPlayer_LoadFile()` → `OpusPlayer_Play()`
3. 終わる時は `OpusPlayer_Destroy()` → `Opus_FinalizeAll()` → `FreeLibrary()` の順にします。**`Opus_FinalizeAll()` を呼ばずに `FreeLibrary()` すると落ちます。**

関数の宣言は zip の `sample\include` のヘッダに、関数の一覧は `html\USAGE.txt`（`.html`）にあります。

## ライセンス

- 無料で使えます。個人・法人を問わず、商用のアプリ・ゲーム・ツールへの組み込みもできます。
- DLL の改変・逆コンパイル・リバースエンジニアリング、DLL の単体または同梱での販売、許可の無い再配布はできません。
- 使用許諾の全文と、中で使う外のライブラリのライセンスの全文は [LICENSE](LICENSE) にあります（zip の `html\LICENSE.txt` と同じ物です）。
- このリポジトリと Releases の配布物は、オープンソースのライセンスではありません。GitHub の利用規約（D.5）により、公開のリポジトリは GitHub の上でほかの方が見ること・フォークすることができます。GitHub の機能の範囲で行われるこのコピーは、使用許諾の禁止に当たらないものとします。それ以外の場所への再配布は認めていません。

中で使う外のライブラリ（どれも BSD 3-Clause License）:

| ライブラリ | 版 |
|---|---|
| libopus | 1.4 |
| libopusfile | 0.12 |
| libogg | 1.3.5 |

Copyright (C) ALC Software Laboratory. All Rights Reserved.

## ダウンロード

| どこから | ファイル |
|---|---|
| このリポジトリの [Releases](../../releases)（v1.4.0.0） | `mruopus_1_4_0_0_GitHub.zip`（553,903 バイト。SHA-256 `75f95c4921a090d1e8faf9975f7447cd5e7d90f6d0527446acef899d5def6cc9`） |
| サイト（見本のサウンドあり） | https://alcsoftlab.com/tools/mruopus |

同じ所にある `.sha256.txt` で、ファイルが壊れていないかを確かめられます（PowerShell の `Get-FileHash <zip> -Algorithm SHA256`）。

## LUMINA Engine との関係

LUMINA Engine はサウンドを `mruaudio.dll`（Ogg Vorbis と Opus を 1 本にまとめた物）で鳴らすので、mruopus.dll はエンジンには入りません。mruaudio.dll と同じソースから作った単体の DLL で、エンジンの外（制作者が作るアプリ・ツール）で使う物です。

- LUMINA Engine（ノベルゲーム・ADV のゲームエンジン）のリポジトリ: https://github.com/eigoh0514/LUMINA-Engine
- LUMINA Engine のサイト: https://alcsoftlab.com/lumina/
- ほかの単体の DLL: [mruvorbis](https://github.com/eigoh0514/mruvorbis)・[mrutheora](https://github.com/eigoh0514/mrutheora)

## 問い合わせ先

このリポジトリでは Issues を受け付けていません。お問い合わせはサイトからお願いします。

- サイトの問い合わせ: https://alcsoftlab.com/contact

無料で提供する代わりに、サポートは行っていません。不具合のご報告は受け付けますが、対応を約束するものではありません。
