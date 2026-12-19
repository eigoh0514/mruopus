# mruopus.dll 変更の履歴

Copyright (C) ALC Software Laboratory. All rights reserved.

## v1.4.0.0 (2026-12-20)

前の版: v1.3.0.0（2026-12-19 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.4.0.0 に変更。<br>（LUMINA Engine 1.4.0 にそろえた。Opus_GetVersionString などが返す版の文字の数も 1.4.0.0 になる）
- html\LICENSE.html に、使っている外のライブラリ（libopus・libopusfile・libogg）のライセンスの全文を入れた。<br>（前は免責の文の後半が抜けていた。LICENSE.txt は前から全文が入っている）
- html\USAGE.txt・USAGE.html の見本のプロジェクトの場所を、今の並び（sample\project\VC2022\・VC2026\）に直した。<br>（前は sample\project\mruopus_sample.sln と書いていた）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.3.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.3.0.0 の物のままです。1.3.0.0 の見本の exe で 1.4.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.3.0.0 (2026-12-19)

前の版: v1.2.0.0（2026-12-13 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.3.0.0 に変更。<br>（LUMINA Engine 1.3.0 にそろえた。Opus_GetVersionString などが返す版の文字の数も 1.3.0.0 になる）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.2.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.2.0.0 の物のままです。1.2.0.0 の見本の exe で 1.3.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.2.0.0 (2026-12-13)

前の版: v1.1.0.0（2026-11-28 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.2.0.0 に変更。<br>（LUMINA Engine 1.2.0 にそろえた。Opus_GetVersionString などが返す版の文字の数も 1.2.0.0 になる）
- 公開 C API ヘッダ（sample\include\OpusDllExports.h）に、LuminaPlugin_GetInfo の宣言と、答えの形 LuminaPluginInfo を足した。<br>（DLL が出しているのは 1.1.0.0 から。今まではヘッダに無く、説明書だけに書いていた。ほかの mru の公開ヘッダと一緒に読んでも宣言は 1 度だけ入る）
- 見本の exe（bin の \*_sample.exe）を作り直した。<br>（LuminaPlugin_GetInfo で読んだ DLL の名前と版も出すようにした。sample\src の \*_sample.cpp）

### バグ修正等の項目

- 再生中に音の出力の機器が替わって形（チャンネル数・float/16 ビット）が変わると、古い 1 コマの大きさのまま<br>Windows の音の受け皿へ書き、受け皿の外を壊すことがあったのを修正。<br>（USB・HDMI の機器の抜き差しで起きる。回すたびに今の形から大きさを取り直す）
- OpusSePool_Init に 0 以下の数を渡すと範囲の外を読んでいたのを修正。<br>（1〜256 に丸める）
- Opus_DecodeMemoryToPcm16 で、極小のパケットを並べた細工ファイルを渡すと解いた量が数十 GB に膨らみ、落ちることがあったのを修正。<br>（解いた後の量に上限を入れた。ステレオで 1 時間ぶん。超えたら FALSE を返す。ふつうの効果音・声は届かない）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.1.0.0 と同じです。公開 C API ヘッダ（sample\include）は宣言を足しただけで、今までの宣言は変えていません。
- 1.1.0.0 の見本の exe を 1.2.0.0 の DLL で動かして確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.1.0.0 (2026-11-28)

前の版: v1.0.2.0（2026-10-25 公開）

### 機能追加・改良等の項目

- LUMINA Engine のプラグインの共通の関数 LuminaPlugin_GetInfo() を追加。<br>（名前 "mruopus"・種類 "mru"・版・要るエンジンの版を返す。エンジンが読み込むときの確認に使う物で、ふつうは呼ばなくてよい）

### 仕様変更等の項目

- LUMINA Engine の音のプラグイン mruaudio.dll と同じソースから作るように変更。<br>（LUMINA Engine 1.1.0 からは、エンジンには mruaudio.dll が入り、mruopus.dll は入らない。本 DLL は、エンジンの外（制作者が作るアプリ・ツール）で使う単体の物）
- バージョン情報（ファイルの版・製品の版）を 1.1.0.0 に変更。<br>（LUMINA Engine 1.1.0 にそろえた）
- 見本の exe（bin の \*_sample.exe）を Visual Studio 2026 で作り直した。<br>（前の exe に入っていた、作った PC のフォルダーの名前を外した。見本の exe には Visual C++ 再頒布可能パッケージ（x64・最新版）が必要）

### バグ修正等の項目

- OpusPlayer_SetPan の左右がモノラルの曲に効いていなかったのを修正。<br>（ステレオの曲だけだった。NaN を渡したときは中央として扱うように修正）
- Opus_GetVersionString・Opus_GetBuildInfo が DLL の版と違う "v1.0.2.0" を返していたのを修正。<br>（"mruopus.dll v1.1.0.0" ほかを返す。文字の形は同じで、数だけ変わる）
- 見本の exe で、日本語を含む行（DLL の版の文字・ビルド情報など）が途中で切れて出ていたのを修正。<br>（見本のソースで、wmain の頭で setlocale(LC_ALL, "") を呼び、wchar_t の文字を %ls で出すようにした。sample\src の \*_sample.cpp）

### 説明書の修正

- LICENSE・README のライブラリの版と著作権の表記を、同梱の物に合わせた。<br>（libopus は 1.5.x と書いていたが、1.0.2.0 から同梱は 1.4。libopusfile 0.12・libogg 1.3.5）
- USAGE に LuminaPlugin_GetInfo を追加。README・USAGE に LUMINA Engine との関係（mruaudio.dll）を追記。
- USAGE.html の関数の一覧に、OpusEncoder_PollPacket・OpusEncoder_Flush が抜けていたのを追加。<br>（USAGE.txt には載っていた。1.0.2.0 からの抜け）
- 使用許諾（LICENSE）の文言を、LUMINA Engine 本体の利用条件と同じ呼び方にそろえた。<br>（「作者」→「当方」、「ユーザー」→「本 DLL を使う方」など。許諾・禁止・免責の中身は変えていない。同梱ライブラリのライセンス文はそのまま）

### 今までの使い方のままで動くか

- 1.0.2.0 にあった関数は、名前・引数・戻り値の型がすべてそのままです。<br>（追加のみ。削除した関数・形を変えた関数はありません）
- 公開 C API ヘッダ（sample\include\OpusDllExports.h）は 1.0.2.0 と同じです。
- GetProcAddress で名前から取得する使い方（見本と同じ使い方）は、そのまま動作します。1.0.2.0 の見本の exe を 1.1.0.0 の DLL で動かして確認しました。
- 関数の序数は 1.0.2.0 と同じです。<br>（1〜88 はそのまま。追加した LuminaPlugin_GetInfo は最後の 89）
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.0.2.0 (2026-10-25)

前の版: v1.0.0.0（2026-03-20 公開）

### 機能追加・改良等の項目

- 再生中の音の大きさ（0.0〜1.0）を取得する関数 OpusPlayer_GetLevel(h) を追加。（口パクなどに利用可能）
- ループの始点・終点を 48kHz のサンプル数で指定する関数 OpusPlayer_SetLoopPoints(h, start, end) を追加。（LoadFile の後・Play の前に呼ぶ。曲のタグより優先）
- 再生速度と音の高さを別々に変更する関数 OpusPlayer_SetTempoPitch(h, tempo, semitones) を追加。
- メモリ上の Ogg Opus を 16bit PCM（48000Hz）に変換する関数 Opus_DecodeMemoryToPcm16 と、解放する関数 Opus_FreePcm16 を追加。

### 仕様変更等の項目

- ループ再生（SetLoop(TRUE)）のとき、曲のタグ LOOPSTART・LOOPLENGTH・LOOPEND があれば、その範囲でくり返すように仕様変更。<br>（タグを持つ曲だけ、くり返す範囲が「曲全体」から「タグの範囲」に変わる。タグの無い曲は今までどおり）
- C ランタイムを静的リンクに変更。別途 Visual C++ 再頒布可能パッケージを入れなくても動作するようにした。
- バージョン情報の説明・製品名を LUMINA Engine のものに変更。

### バグ修正等の項目

- OpusPlayer_GetPositionMs が、再生直後から曲の終わりを返すことがあったのを修正。（書き込んだ位置ではなく、実際に鳴った位置を返す）<br>※値が先へ進みすぎる前提で書いた処理がある場合は、見直しが必要です。
- 鳴り終わる前に「停止」と判定されていたのを修正。（IsPlaying・終端と停止の通知が、実際に鳴り終わったときに届く。以前より遅く届く）
- 一時停止・再生速度の変更・フェードがすぐに反映されなかったのを修正。（先へ書き込む量を約 0.3 秒にした。一時停止で出力も止まる）
- シーク時に前の位置の音が残ったり、継ぎ目で「ぷつっ」と鳴ったりしていたのを修正。
- WASAPI 共有モードで機器の周波数が 48kHz でないとき、速さ・高さがずれて再生されていたのを修正。
- 再生中にシークすると強制終了することがあったのを修正。（繋がった Ogg で途中からチャンネル数が変わると範囲外を読んでいた）

### 説明書の修正

- USAGE の表に、載っていなかった関数（DumpState・SetTryExclusive・SetForceUnityRate・OpusCrossfade_GetVolume / GetPositionMs・OpusEncoder_GetLastError / DumpState）を追加。
- Opus_DebugDumpAll の引数（h）が抜けていたのを修正。デバッグ用の関数が文字列（char\*）を返すことを追記。

### 今までの使い方のままで動くか

- 1.0.0.0 にあった関数は、名前・引数・戻り値の型がすべてそのままです。（追加のみ。削除した関数・形を変えた関数はありません）
- GetProcAddress で名前から取得する使い方（見本と同じ使い方）は、そのまま動作します。1.0.0.0 の見本の exe を 1.0.2.0 の DLL で動かして確認しました。
- 関数の並び（序数）は名前の順のため、追加した関数より後ろの序数がずれています。序数で取得している場合だけ、取得し直しが必要です。
- DLL は x64 のみです。（1.0.0.0 も x64 のみでした。説明書の「x86」の記述を修正）

## v1.0.0.0 (2026-03-20)

- 初版公開。

ALC Software Laboratory
