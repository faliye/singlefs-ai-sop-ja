# CHANGELOG

規則とゲートのバージョン履歴。`CLAUDE.md` と `rules/*.md` は履歴節を持たない
（rules-discipline 第 5 条）ので、履歴はここに記す。個々の変更の詳細は `git log`
を参照——コミットメッセージがそのまま変更説明になっている。

## 0.0.81 — 2026-12-18

**もう一度の点検のあとの修正。検査が判定していないルールの 9 節をプロジェクトのローカルへ移す。見逃しと誤判定を大量に直す。heredoc の見分け方を一つの共用ライブラリにまとめる。判定スクリプトがない、状態ディレクトリに書けない、gawk がないときに、フックがすべての呼び出しを止めたり何も判定しなかったりしないようにする。新しいルールはない。**

プロジェクトのローカルへ移した 9 節（このパッケージは検査が判定するルールだけを持つ。`rules/sop-first.md`「境界」）：
- `rules/sop-first.md`：「系」「よいゲートの三つの性質」の二節を削除する。「境界」から、対処そのものが他の関門を通ること、単独で立てる一つ一つがどの既発の事例を止めるのかを書くこと、すべてのゲートとフックに退役の判定基準を書くこと、の三項を削除する。
- `rules/show-me-test.md`：「判定基準はテスト」「最終の判定基準はプロジェクトが決める」の二節を削除する。
- `rules/kb-discipline.md`：第 2 条（どの事実にも出所と状態を付ける）、第 3 条（「分からない」を明示して記録する）、第 4 条（矛盾は空白より悪い）、第 6 条（段落より表を使う）、第 7 条（読む順序を気にしない）を削除する。第 1、5、8 条が残り、条番号は振り直さない。
- このパッケージの中でこれらの節を指していた 9 か所を直す。引き続きこれらの節を守るプロジェクトは、自分の `.claude/rules/` に書く。

スクリプトに合わせて直したルールの文言：
- `rules/sop-first.md` の、拒否に添える対処の表：`bad` と `howto` の間で先に `exit`、`return`、`continue`、`break`、または行頭の `}` に達したものは数えない。`die` のあとにリダイレクトか `||` しか続かないものも一文だけとみなす。直接出力する `✗` の対処は、コメントでない `→` の行であること。
- `rules/command-safety.md`：S7 は source したライブラリが設定した `pipefail` も認め、行ごとの免除 `# shell-lint:pipe-early-exit-intended <理由>`（理由は 8 文字以上）を新設する。S8 は字面どおりの `/proc`、`/sys` も認める。手で打つパイプの項に、改行のあとで `$?` を読むものも止めること、引用符やコメントの中の `pipefail` は数えないことを明記する。
- `rules/rules-discipline.md`：思いとどまらせる一文が要るのは変更履歴（パスに history か「历史」を含むもの）へのリンクだけにする。プロジェクト側の射程に `.claude/rules-lint-files` に登録したファイルを加える。書き方は一行に `<パスかワイルドカード>  # 理由`、理由は 4 文字以上。
- `rules/code-discipline.md`：プロジェクト側の設定を三つにし、`.claude/naming-sweep-exclude`（負債を記録するだけで、走査範囲は変えない）を加える。
- `rules/preflight-discipline.md`：`inputs-changed` に登録したパスの下で `.gitignore` に無視されたファイルも入力に数える（バイトコードのキャッシュと `CACHEDIR.TAG` を持つディレクトリは除く）。冒頭が `admission: always` と `run-condition: none` だけのスクリプトは、python3 がなくても走らせる。
- `rules/communication-discipline.md`：よそのやり方を伝えるときの原文の引用は、コロンの直後に続くフェンスでもよい。`session-check-sources` は `fork` を認める。
- `rules/pushback-discipline.md`：警告記録のディレクトリでは、ドットで始まるプレースホルダ以外のすべてのファイルを調べ、ファイル名の日付が暦に実在することも見る。
- ルールの中で使用側プロジェクトの実番号を使っていた例を、`D12 示例决策`、`e12_example_measurement` に置き換える。

文書とテンプレート：
- `README.md`：手動の導入方法を、`.git` とこのパッケージ自身の `CLAUDE.md` を除いて写す形にする。フックはプロジェクトが自分の `.claude/settings.json` に登録することを明記し、置き場所の表に `.claude/warnings/.keep` を加える。
- `templates/CLAUDE.project.md`：位置を指す言い方を一か所除く（新しく導入した中国語のプロジェクトが最初に doc-lint を走らせると、ここで赤になっていた）。`records/` の行に、先に `.claude/root-entries` へ登録することを書く。shell-lint の説明は S1 から S10 を指す。
- `GLOSSARY.md`：このパッケージの規範にもスクリプトにも出てこない用語 8 つ（ミューテーションリスト、対照群、高速段、低速段、全量、枝刈り実行、高速段に固定し戻す、決定的モデル）を削除し、「准入条件」を「准入」に改める。
- `skills/gate/SKILL.md`：ローカル段階の判別力、ルール規律（プロジェクトのローカル）の二行を、スクリプトが今判定している内容どおりに書く。

共用ライブラリ：
- 新しいファイル `scripts/shell-heredoc.py`：heredoc の始まり（`<<<` は含めない。算術 `((…))` の中の `<<` は数えない）と終わりの行を探す。`duplicate-definitions.py`、`code-length.py`、`gate-overlap.py`、`handback-scratch.py`、`pattern-process.py` がこれを使う。
- `source-files.py`：`report_not_run` を新設し、duplicate-definitions、relay-timing-lint、code-name-lint、code-length が飛ばしたファイルを一つずつ `gate.sh` の「今回は未実行」に報告する。リポジトリのルートがないときはエラーで 2 を返し、壊れたシンボリックリンクはスタックトレースを出さずに未実行として報告する。
- `break-switch-selftest.py`：`refuse_misused_break_switch` を新設する。壊しスイッチの値が分からないとき、`--check`、`--hook`、`proc.py` の通常のサブコマンドで設定されているときは 2 を返す。
- `session-transcript.py`：`agent_transcript_path` を新設し、サブエージェントの中でも自分の記録を見つけられるようにする。

ゲートの中核：
- `gate.sh --staged` は `flock` で場所を取る。同時に二回起動しても同じツリーの上で干渉しない。
- `lib.sh` の `diff_base`：ローカルのコミットがすべて push 済みのときは `HEAD~1` に戻らず HEAD を取る（新しく clone したリポジトリで、前の版の引き上げがこの変更の保証にならないようにする）。既定のブランチが master でも main でもないときは `origin/HEAD` が指すブランチを使い、それも分からなければ今のブランチで数える。
- `gate.sh` は使用側プロジェクトの二つのファイル名を書き込まず、`.claude/rules-lint-files` を読む。
- `bump.sh`：古い番号より新しくない番号、すべてのリポジトリがすでにその番号であるもの、言語の宣言がないものを拒否する。
- `i18n-sync.sh`：`--update` は、翻訳リポジトリの共有パスの下に、未コミットでかつ前回の同期が書いたのでもないファイルがあれば、そのリポジトリに手を付けない。照合のときに翻訳リポジトリの `I18N` も比べる。`--stamp` にこのリポジトリ自身の言語か宣言されていない言語を渡すと拒否する。
- `preflight.py`：`inputs-changed` に登録したパスの下の無視されたファイルを入力に数える。`single-instance` は、オプションをまとめ書きして起動した別のインスタンス（`bash -eo pipefail`、`python3 -Wonce`）も見分ける。
- `stage-selftest.sh`：0 以外を期待しながら `want=` も `# expect-want:` も書いていないケースは誤りとする。サンプルのディレクトリがあるのにケースが一つも登録されない段階は「ケースなし」に入れる。0 を期待するケースしかない段階は「今回は未実行」と記録する。分からないオプションは 2 を返す。bash 5.1 未満ではプロセス番号付きの `wait -n` を使わない。
- `check.sh`、`gate.sh`、`push-all.sh`：プロジェクトのルートを相対パスで渡しても動く。`push-all.sh` はこのリポジトリの言語が `languages=` にないとき一つも push しない。`check.sh` は `tee` が書けなかったとき赤にする。
- `install.sh`：シンボリックリンク経由で呼んでも、自分自身に導入しようとしていることを見分ける。
- `manifest.sh`：空白を含むファイル名は拒否して対処を示す。マニフェストはいったん一時ファイルに計算してから書き戻す。
- `env.sh`：python3 がなくてもほかの項目を調べ、python3 を欠けているものとして報告する。
- `selftest.sh`：登録した入力から `../CLAUDE.md` を外し、それを持たない複製が受付で拒否されないようにする。

各検査の見逃しと誤判定：
- `shell-lint.sh` と `gate-lint.sh`：走査したスクリプトが 0 個なら 77 を返す。`.git` の下は走査しない。
- `shell-lint.sh`：S2 と S3 は、変数代入の前置き、`timeout`、`nohup` のような包み、`\pkill`、引用符付きのコマンド名、値を取るほかのオプションのあとの `-f` を見分ける。S4 は git とサブコマンドの間の値付きのグローバルオプションと、変数で書いた git を見分ける。S5 は `:?` だけを守りと認め、継続行をつないでから判定する。S6 は `wait` のあとに `;`、`&&`、`||`、リダイレクトなどが続くものを見分ける。S7 は `|&`、`--quiet`、`--silent`、ほかのオプションのあとの `-q`、行をまたぐパイプ、`shopt -so pipefail` を見分け、`source` をたどって `pipefail` を探す。S10 は `--bytes`、`--characters` を見分け、出力するコマンドに `warn`、`ok`、`die` を加える。
- `gate-lint.sh`：`die` のあとにリダイレクトか `||` しか続かないものを赤にする。成功の行は、一重引用符や波括弧の中の `ok` も見分ける。除外するのはこのパッケージ自身の `lib.sh` だけで、プロジェクトのゲートディレクトリにある同名のファイルは走査する。`→` を探す範囲ではコメント行を数えない。python の f 文字列の色の置き場所を見分ける。`bad` の範囲は、`howto` の前に `exit`、`return`、`continue`、`break`、行頭の `}` に達したところで終わる。
- `doc-lint.sh`：調べた文書が 0 件なら 77 を返す。フェンスの中の `## 历史版本` で、そのあとの本文が走査から漏れることはなくなる。`~~~` のフェンスを見分け、フェンスの行を取り消し線と判定しない。自己指示の免除語はその語だけを取り除き、行全体を見逃さない。kb の時間指示では `YYYY-MM-DD` だけを日付とみなす。ビルドディレクトリは `CACHEDIR.TAG` で見分け、`target` という名前のディレクトリを一律に飛ばさない。警告記録の拡張子と暦の日付を調べる。「进行」のあとに句読点、中、的、着、业が続くものは判定しない。「上一条」「下一条」「本文件」はルールどおりに判定し、日常の使い方は除く。
- `lib.sh` に `date_on_calendar` を新設する。changelog-lint、doc-lint、警告記録の日付は暦に実在しなければならない。
- `rules-lint.sh`：数の範囲を日付とみなさない。履歴への指し示しは、バッククォートの中のパスと裸のパスも見分ける。記録の小節は、見出しの末尾の括弧書きを除いてから見出し全体で照合する。第 8 条はフェンスの中でも判定する。論証の小節の見出し語は、句読点か空白が直後に続くときだけ数える。
- `number-name-sync.sh`：照合の前に、内側の括弧書きと番号のあとの空白を除く（doc-lint と同じ）。`.md` の中で空白を挟んだ半角括弧の簡称を見分ける。kb がないときは理由を出してから 77 を返す。
- `history-ordinal-keys.py`：名指しの語は番号を除く前に探す。行頭のリスト項目の形の項目を見分ける。フェンスの中のものはキーにしない。
- `link-targets.py`：タイトル付き、山括弧付きのリンクと参照式のリンクを見分ける。先に `%20` を復号する。中国語の節番号は九十九まで読む。リンクでない「X.md 第 N 节」も判定し、ファイルが見つからないものは一つずつ列挙する。ファイル名と節番号の間にコロンか引用符を挟むものは指し示しとみなさない。文書が 0 件なら 77 を返す。
- `doc-lint-fix-names.py`：変更する前にすべてのファイルを一度読む。UTF-8 でないファイルには書かず、元の改行を保つ。空白、強調記号を挟んだ簡称や半角括弧の簡称は、付いているとみなす。
- `code-name-lint.py`：接尾に大文字を認める。文末の `.` はつながりとみなさない。フェンスは開いたときの記号と長さを覚える。HTML コメントは行をまたいで追う。diff の解析は `gate-overlap.py` と一緒に直す：接頭辞を `a/`、`b/` に固定し、`+++` はファイルの見出しの中でだけ見分け、引用符付きのパスを解き、`git` がエラーのときは判定できないと報告する。
- `gate-overlap.py` の書き込み先：値を取るオプションをコマンドごとに並べ、`-t <ディレクトリ>` と `dd of=` を見分ける（`.claude/root-entries` を変えて確認をすり抜けることはできなくなる）。
- `duplicate-definitions.py`：singledispatch の `@f.register(int)` は同名の定義とみなさない。波括弧を次の行に置いた定義と、本体がサブシェルの定義も見分ける。
- `code-length.py`：CRLF と `\r` だけの改行も行として数え、フックは CRLF のファイルも止める。
- `comment-only-change.py`：` * ` の接頭辞付きのブロック文書コメントや `~~~` のフェンスの中の doctest もコードとして数える。SAFETY コメントは大文字小文字を区別せず、コメントのどの行でも探す。`///` を `//!` に変えたものはコードの変更とする。CRLF のファイルも普通に比べる。基準が分からなければ 3 を返す。`--test-markers` を新設する。
- `show-me-test.sh`：テストの印は `comment-only-change.py --test-markers` で判定する。コメントとリテラルの中のものは数えず、`#[tokio::test(…)]`、`#[rstest]`、`#[cfg(all(test, …))]` を見分ける。
- `relay-timing-lint.py`：全部読み終えてから中継するもの（`.read()`、`.splitlines()`、`subprocess.run` の結果、`wait_with_output`）は判定しない。別名、`import time as <別名>`、`time_ns`、`child` という名前でない子プロセスのハンドルを見分ける。
- `naming-lint.sh`：行を分けて書いたタプルのメンバーの中の型パスを、列挙型のメンバーとみなさない。`a_1` のような名前を赤にする。
- `root-entries.py`：ディレクトリにだけ合う無視パターンで、いまそのディレクトリがないとき、登録した項目を赤にしない。フックはスナップショットを記録するときに、一日より古いスナップショットを消す。
- `soft-links.py`：名前が UTF-8 でないシンボリックリンクも列挙する。git リポジトリの外では合格と報告しない。
- `proc.py`：スレッド番号を渡されたら、それが属するプロセスに置き換えてから先祖かどうかを判定する。
- `script-modes.sh`：相対パスの射程は今のディレクトリを基準に解く。リポジトリのルート直下の `fixtures/` は見ない。
- `hooks-registered.sh` と `hook-registrations.py`：リポジトリのルートに入れないときはエラーにする。コマンドがフックのファイル名に触れているだけのもの、別の場所の同名ファイルを走らせるものは登録とみなさない。フックのディレクトリにある `.py` のうち、名前に `-` を含むものと `# hook-events:` を書いたものをフックとして判定する。

フック：
- 判定スクリプトがないとき、フックは 1 を返して呼び出しを通し、理由を書く。すべての呼び出しを止めることはない（`claude-hook-lib.sh` の `require_hook_judge_script`）。
- python に渡すだけの 8 つのフックは gawk を要らなくする。`exec_hook_judge` を `claude-hook-lib.sh` に移し、フックの外殻は `preflight.sh` とそれだけを source する。
- `courtesy-phrase.py`：状態ディレクトリに書けないときは通し、その回の残りの呼び出しを毎回止めることはない。サブエージェントの中でも呼び出し前の言語の検査を走らせる。「理论上限」「类型推断」「验证码」「路径不存在时」のような技術的な言い回しを推測や断定とみなさない。リスト、引用、太字の記号のあとの応答も見分ける。出所のパスは ASCII で書かれ、英字を含むものに限る。所要時間の見積もりの言い回しを増やす。
- `package-family.py`：仮名、キリル文字なども外国語の文字に数える。キャメルケースの識別子は数える前に除く。
- `borrowed-convention.py`：「它报错」「它说明」「对方确认之前」「用户要有」のような普通の言い回しを伝聞とみなさない。借用の文自体が `>` で始まるものは引用付きとみなさない。コロンの直後に続くフェンスは原文とみなす。二行に折った一文はつないで判定する。
- `message-target.py`：セッション番号の形をした接尾だけを既定のセッション名とみなす。`[ref]` が付いていて、この機械では対応が見つからない宛先は通す。
- `unanswered-message.py`：フックに拒否された SendMessage は返信とみなさない。同じセッションから続けて届いた一字一句同じ二通は二通と数える。
- `handback-scratch.py`：説明の語はパスと同じ節の中になければならず、英語の説明の語は単語単位で照合する。引用符で囲んだ空白入りのパスを見分ける。
- 終了したセッション：サブエージェントのメッセージ、セッション間の通知、ローカルコマンドの出力を、ユーザーが戻ってきたこととみなさない。圧縮の要約で目を覚まさない。halt スキルの呼び出しが実行されなかったときは終了とみなさない。サブエージェントの中で halt を呼んでも、メインセッションの登録に触れない。
- `session-number-title.py`：ほかのセッションのメッセージや通知をセッションのタイトルに使わない。
- `session-checks.py`：`fork` を認める。
- `root-entry-guard.sh`：冒頭に `PreToolUse:MultiEdit` を加える。

このパッケージを入れたプロジェクトが知っておくこと：
- 壊しスイッチの環境変数が `--check`、`--hook`、`proc.py` の通常のサブコマンドで設定されていると 2 を返す。そのため `code-length.py --hook` はすべての書き込みを止める。この変数は自己検査の中でだけ設定する。
- `.claude/rules/`、`CLAUDE.md`、agent の定義、スキルの本文のほかにルール規律で走査したいファイルは、`.claude/rules-lint-files` に登録する。
- 見逃しを直したので、プロジェクトのゲートディレクトリと文書が新たに赤になることがある：以前すり抜けていた引数のない `wait`、免除語と同じ行にあった自己指示、半角括弧の中で間違えた簡称、節の数を超える「第 N 节」。

## 0.0.80 — 2026-12-16

**スキルとスクリプトを点検したあとの修正。見逃しと誤判定をまとめて直す。gate、decide、halt の三つのスキルから重複を除き、抜けていた段階を足す。終了したセッションを終了時フックが止めないようにする。登録表の読み取り、Rust の字句、I18N の読み取り、バージョン比較、ローカル段階の探索を、それぞれ一つの共用ライブラリにまとめる。新しいルールはない。**

ルール：
- `communication-discipline.md` の、よそのやり方を伝えるときに出所か原文を付ける節：「」とバッククォートの中で例に挙げた言い回しは判定しないと明記する。

スキル：
- `skills/gate/SKILL.md`：段階の表に「コードファイルの長さ」の段階を足す。スクリプトの実行ビット、ローカル段階の判別力、ツール層のゲートの三行を、スクリプトが今判定している内容どおりに書く。ゲート自身も失敗できることを述べた節を、検査を変えたあとにすることの節に置き換え、サンプルの作り方は `rules/sop-first.md` を指す。
- `skills/decide/SKILL.md`：第 2 項を、決定が `kb/invariants.md` の不変条件に関わるときは、不変条件とそれを実装する検査を同じ回に変える、に改める。重複を三か所除く。
- `skills/halt/SKILL.md`：手順 4 と重なる一項を削除する。
- `install.sh`：スキルと agent のスタブの最終行を、本文をここに写さないという一文にする。すでに置いたスタブを置き直す必要はない。

見逃しと誤判定：
- `doc-lint.sh`：前にタブがあるフェンスも認識する。前のファイルの閉じていないフェンスが次のファイルの判定を狂わせない。不変条件の番号の検査は履歴節を飛ばし、行頭の表の行だけを見る。`./` で始まる除外パスが効く。プロジェクトルートに相対パスを渡せる。登録した略称が別の番号を含むとき、内側の括弧の前に空白があっても取り除ける。
- `doc-lint-fix-names.py`：参照の境界を doc-lint に合わせる。前が `/`、またはすぐ後ろが `-` か `.` の番号は補わず、手で直すものとして一か所ずつ挙げ、終了コード 1 にする。
- `borrowed-convention.py`：引用符とバッククォートの中の文末記号では文を切らず、その中で例に挙げた言い回しは判定しない。
- `courtesy-phrase.py`：今回のターンの返信だけを判定し、何も書かなかったターンで前のターンの返信を判定しない。終了したセッションは終了時に判定しない。`unanswered-message.py` も同じく、終了したセッションを判定しない。
- `message-target.py`：作業ディレクトリ名に `-` が入っていても、止まったセッションの既定名を認識する。
- `show-me-test.sh`：文字列の中に書かれたテストの印はテストに数えない。
- `shell-lint.sh`：`# shell-lint:bytes-ok` の後ろに理由がなければ赤にする。
- `script-modes.sh`：`githooks/` の下のフックにも `100755` を求める。対象にファイルを直接渡せるようにし、`gate.sh` は本パッケージ自身のリポジトリで `install.sh` も渡す。
- `code-length.py`、`source-files.py`：リポジトリ直下のスクリプトも対象にする。C 文字列の生文字列（`cr#"…"#`）を文字列として読む。
- `env.sh`：python3 か GNU awk がないときは先にそれを報告し、`lib.sh` の読み込み中に途切れないようにする。
- `i18n-sync.sh`：比較で `__pycache__` を見ない。手元に残ったバイトコードのキャッシュで `gate.sh --staged` が誤って赤にならない。

重複したスクリプトの統合：
- `registry-table.py`（新規）：「一行に一件、`#` の後ろに理由」の登録表と `.claude/kb-directories` の読み方。`root-entries.py`、`soft-links.py`、`evidence-exclude.py`、`code-name-lint.py`、`doc-lint-fix-names.py`、`number-name-sync.sh` が使う。
- `rust-lexer.py`（新規）：Rust と WGSL のコメント、文字列、文字リテラルの見分け方。`code-length.py`、`comment-only-change.py`、`relay-timing-lint.py` が使う。
- `lib.sh`：`exec_hook_judge`（JSON を渡すだけの七つのフックの外殻が共用）、`package_i18n_value`（シェル側で I18N を読むのはここだけ）、`newer_than`（バージョン比較）、`local_stage_files`（ローカル段階の探索）を追加。
- `preflight.py`：`nested_gate_stages_in` を追加し、`gate-overlap.py` と `preflight-lint.py` が使う。
- `session-transcript.py`：`halted`、`is_direct_user_input`、`prompt_text`、`already_shown` を追加し、終了時フックと `halt-registration.py` が共用する。
- `comment-only-change.py`、`doc-lint-fix-names.py`：自己証明での壊しスイッチの確認を `break-switch-selftest.py` に通す。知らないスイッチの値は 2 で終了する。
- `selftest-gate-decisions.sh`（新規）：`gate.sh` の判決ロジックのケースを `selftest.sh` から分ける。`selftest.sh` で最小パッケージを写す箇所を関数にまとめ、各スクリプトの自己証明と重なる単一スイッチのケースを削除する。
- 以上のサンプル：`fixtures/doc-lint/` の `fencetab`、`fenceacross`、`invhistok`、`excldot`、`innernamespace` と `fixtures/shell-lint/bytecutnoreason`。残りは各スクリプトの自己証明にある。

## 0.0.79 — 2026-12-14

**コミュニケーション規律に節「返信とメッセージは本パッケージの言語で書く」と「他人の結論を伝えるときは、出所を付ける」を追加し、「推測は先に確かめてから答える」を現状の言い切りと所要時間の見積もりにも広げる。手で打つコマンドがパイプライン末尾の `tail`、`head`、`sed` の終了コードで判断するものは実行前に拒否する。kb と規範テキスト以外の `.md` では、「」に写した原文を doc-lint が判定しない。フックをプロジェクトの統合入口から振り分けられるようにする。**

ルール：
- `communication-discipline.md`「推測は先に確かめてから答える」：現状を言い切る文は同じ行に出所を、あとどれだけかかるかを見積もる文は同じ行に何から算出したかを書き、書けないものは `未验证：` を書く。`courtesy-phrase-check.sh` が `ASSERTION_PHRASES`、`ASSERTION_EVIDENCE`、`DURATION_ESTIMATE`、`DURATION_BASIS` で判定する。
- `communication-discipline.md`：節「返信とメッセージは本パッケージの言語で書く」を追加。返信、ツール呼び出しのあいだの書き込み、サブ agent へのプロンプト、別のセッションへのメッセージは本パッケージの言語で書く。`courtesy-phrase-check.sh` が終了時とツール呼び出しのたびに、`borrowed-convention-guard.sh` がサブ agent を出す前と SendMessage の前に判定する。判定基準は `package-family.py` の `other_language_lines`。
- `communication-discipline.md`：節「他人の結論を伝えるときは、出所を付ける」を追加。サブ agent や別のセッションの結論を伝える文は同じ文に出所を書き、ユーザーの言葉は「」で一字一句引く。`borrowed-convention-guard.sh` が `RELAY_PHRASES`、`USER_RELAY_PHRASES` で判定する。
- `command-safety.md`「パイプの終了コードは、欲しいものではない」：手で打つコマンドは `pattern-process-guard.sh` が実行前に拒否する。判定基準は `pattern-process.py` の `PIPE_INTO_RELAY_FILTER`。`pipefail` か `PIPESTATUS` を書いたコマンドは判定しない。
- `writing-discipline.md`、`design-doc-discipline.md`：kb と規範テキスト以外の `.md` では、「」にそのまま写した原文を doc-lint は判定しない。
- `preflight-discipline.md`：登録ディレクトリの下で `<名前>/main.rs` に分けた Rust の装置は、`main.rs` をその階層のスクリプトとして数え、同じディレクトリのほかのモジュールファイルは数えない。

スクリプトとゲート：
- `pattern-process.py`（新規）：`pattern-process-guard.sh` の判定をここへ移す。フックはフック JSON を渡して自己証明を持つだけで、いくつかのフックを一つの入口にまとめるプロジェクトは直接 import できる。パイプライン末尾の終了コードの判定を追加し、壊しスイッチ `no-pipe-exit`、新しいサンプル 12 件（`fixtures/pattern-process-guard/pipe*`）。フックの判定側は `preflight.sh` だけを source する。
- `courtesy-phrase.py`、`claude-hooks/courtesy-phrase-check.sh`：現状の言い切り、所要時間の見積もり、言語の三つを追加。フックを PreToolUse（matcher `*`）にも掛け、ファイル頭は `# hook-events: Stop SubagentStop PreToolUse`。**本パッケージを入れたプロジェクトは `.claude/settings.json` にこの PreToolUse の登録を足す**。書き方はフックのファイル頭にある。
- `borrowed-convention.py`：結論の伝聞と言語の判定を追加。
- `package-family.py`：`other_language_lines`、`language_name` を追加。
- `session-transcript.py`：`lines_from_end`（ファイル末尾から逆に読む）、`current_turn_assistant_texts`（直近のユーザープロンプトより後の返信と書き込み）を追加。
- `hooks-registered.sh`：統合入口が振り分けるサブ判定を認める（サブ判定は `# hook-dispatched-by:`、入口は `# hook-dispatches:` を書く）。入口が登録され、それを名指しし、それが宣言したイベントにすべて掛かっているときだけ登録済みとする。プロジェクトの入口がコピー内のフックを名指ししたら、入口の登録をそのフックの登録に合わせる。壊しスイッチ `dispatch-unchecked`、`package-dispatch-ignored`、`own-registrations-ignored` を追加。
- `stage-selftest.sh`：`--item <段階名>:<サンプル名>` で名指ししたサンプルだけを流し、`--list-items` で名指しできるサンプルを並べる。壊しスイッチ `item-sample-feeds-whole-stage`、`item-sample-name-unchecked` を追加。
- `lib.sh`：`worktree_unchanged_since` を追加し、`gate.sh` を通さず単独で起こす長い段階でも開始時と終了時の作業ツリー指紋を比べられるようにする。`gate.sh` の段階「実行中に作業ツリーが変わっていない」はこれを使い、赤のときは変わったファイルを一つずつ挙げる。
- `doc-lint.sh`：kb と規範テキスト以外の `.md` では、「」の中の原文を履歴記述と文体の二つの語彙リストと比べない。壊しスイッチ `quote-blind`、サンプル `quotedok`、`quotedred`。
- `preflight-lint.py`：登録ディレクトリの下の `<名前>/main.rs` をスクリプトとして判定する。壊しスイッチ `split-rust-entries`、サンプル `split-rust-main`、`split-rust-main-green`。
- `preflight.py`：条件がすべてそろっているときは表示用のパスを計算せず、毎回 git を 2 回呼ばずに済ませる。
- `root-entries.py`：統合入口が同じプロセスで呼ぶための `judge_hook_input` を追加。Bash コマンドに登録表のファイル名が出てこないときは `gate-overlap.py` を読み込まない。`root-entry-guard.sh` の判定側は `preflight.sh` だけを source する。
- `break-switch-selftest.py`：各スイッチの自己証明をいっしょに起こし、スイッチ表の順に一つずつ回収する。回収した数が合わなければ全体を赤にする。
- `proc.py`：自己証明の wait タイムアウト項目の外側のハードタイムアウトを 10 秒から 3 秒に下げる。
- `selftest.sh`、`selftest-repository-gates.sh`：上の各項目のケースと壊しスイッチの必ず赤になるケースを足す。サンプルの settings に courtesy-phrase-check の PreToolUse の登録を足す。

## 0.0.78 — 2026-11-30

**終了したセッションをほかのセッションのセッション一覧から外し、ユーザーが直接入力すると一覧に戻す。新しいフック `halt-registration.sh` が行う。終了後にほかのセッションから来たメッセージには「已经终止，残留任务你接受」の一文だけを返す。doc-lint、hooks-registered、selftest を速くする。**

スキル：
- `skills/halt/SKILL.md`：手順 2 を、ほかのセッションからのメッセージには SendMessage を 1 回だけ呼んで「已经终止，残留任务你接受」を返し、返信もこの一文だけにする、に変える。サブエージェント、タスクサービスからのメッセージとバックグラウンドタスクの完了通知には、ツールを呼ばず返信をこの一文だけにする。節「セッション一覧」を追加し、`halt-registration.sh` を指す。

スクリプトとゲート：
- `halt-registration.py`（新規）と `claude-hooks/halt-registration.sh`（新規）：UserPromptSubmit と PreToolUse の Skill に掛ける。halt スキルを呼んだとき、または `/halt` を打ったとき、`$CLAUDE_CONFIG_DIR/sessions` にあるこのセッションの登録を `halted-sessions/` に退避する。ユーザーが直接入力したら戻す。ほかのセッションのメッセージとタスク通知は数えない。プロセスが終了している、procStart が合わない、登録がすでに書き戻されている場合は退避分を消すだけにする。2 では終了しない。
- `doc-lint.sh`：ファイルごとの判定をバイト数で切ったかたまりで配り、並列数は `nproc` と cgroup の CPU 割り当ての小さいほうを取る。1 ファイルを 1 回だけ読んで履歴節、フェンス、本文、日付行を出す。日付検査の今日と下限は 1 回だけ計算する。壊しスイッチ `worker-exit` を追加。
- `lib.sh`：`date_range_reason` を追加。プロセスを起こさずに日付の範囲を判定する。
- `hooks-registered.sh`：`HOOKS_REGISTERED_SELFTEST_CACHE` を設定するとフックの自己証明を内容ハッシュでキャッシュし、`--prime-selftest-cache` で予熱する。`selftest.sh` 専用。
- `selftest.sh`：並列のサンプルは自分の pid だけを待つ。gate 判定ロジックの節の用例は先に配って後で判定し、ディレクトリを共有する用例は `scripted_shared_directories` に従って直列に走らせる。halt-registration の用例を 2 件追加。`selftest-repository-gates.sh` のサンプル settings に halt-registration の登録を加える。
- `preflight-lint.py`：`break-switch-selftest.py` を読み込むスクリプトの一覧に `halt-registration.py` を加える。

## 0.0.77 — 2026-11-26

**大きな kb での `doc-lint.sh` のリポジトリ全体の実行が 616 秒から 42 秒になる。誤判定を二つ直す（インラインのバッククォート内の番号、簡称が別の番号を含む場合）。圧縮まわりのセッション検査に圧縮前の半分を加える。**

規則：
- `kb-discipline.md` 第 5 条：二項目を追加：インラインのバッククォート内の番号は、その区間の最後の語であるときだけ引用と数え、簡称は閉じのバッククォートの後ろに書く。区間の途中のもの（パス、原文の転記）は判定しない。登録簡称が別の番号を含むとき、引用側の内側の番号に簡称を付けても付けなくてもよい。
- `communication-discipline.md`「セッション開始と圧縮の後の検査」：フックは PreCompact と SessionStart で動く。圧縮の前に、要約全体を本パッケージの言語で書くという一文を要約の補足説明に書く。圧縮後の揃え直しの提示は、次の返答から本パッケージの言語を求める独立した段落で始める。

スクリプトとゲート：
- `doc-lint.sh`：「未定義の不変条件番号への参照」の段を、行ごとに grep を起こす方式から二回の awk に改め、単一スレッドの時間を四分の一にした。ファイルごとの判定は連続した塊に分けて並列に走らせる（既定は `nproc`、上限 32、`DOC_LINT_JOBS=1` で単一スレッド）。出力は単一スレッドとバイト単位で同じ。番号の比較では簡称の内側の「番号（簡称）」括弧を取り除いてから比べ、インラインのバッククォートの途中にある番号は判定しない。
- `doc-lint-fix-names.py`：バッククォートの途中にある番号を補えないものとして挙げなくなり、`doc-lint.sh` と揃った。
- `fixtures/doc-lint/`：サンプル `nestedname`（簡称が番号を含む、バッククォートの途中の番号：通る）と `backtickend`（バッククォートの末尾の裸の番号：赤）を追加。
- `claude-hooks/session-checks.sh`、`session-checks.py`：PreCompact の経路と圧縮前後の提示を追加。`selftest-repository-gates.sh` のサンプル settings に PreCompact の登録を足した。

## 0.0.76 — 2026-11-22

**新しい規則「一つのコードファイルは 2000 行まで」を追加し、フック `code-length-guard.sh` が書く前に止め、ゲート段階「代码文件长度」がコミット前に受け止める。`naming-lint` のバイト列接頭辞の誤判定を直す。**

規則：
- `code-discipline.md`：節「一つのコードファイルは 2000 行まで」を追加：`.rs`、`.py`、`.sh`、`.wgsl` はコメントを数えずに 2000 行以内。空行は数え、コメントだけの行は数えず、文字列と heredoc の中の `//`、`#` はコードとして数える。超えたら責務ごとに分ける。免除は無く、すでに超えているファイルは短くすることだけが許される。

スクリプトとゲート：
- `code-length.py`（新規）：ゲート段階「代码文件长度」がリポジトリ全体を走査し（どのディレクトリを走査するかは `source-files.py` に従う）、超えたファイルを一つずつ挙げて赤にする。`--hook` はフック用。
- `claude-hooks/code-length-guard.sh`（新規）：`PreToolUse` の Write、Edit、MultiEdit に掛け、書いたあとに 2000 行を超え、しかも書く前より長くなる書き込みを拒む。すでに超えているファイルを短くするのは通す。
- `source-files.py`：`is_walked_relative_path` を追加。一度に一つのファイルだけを見るフックが、そのファイルがリポジトリ全体の走査範囲に入るかを判定するのに使う。
- `selftest.sh`：リポジトリ単位のゲートとフックの用例を `selftest-repository-gates.sh` に分け、`selftest.sh` がその場で source する。実行順は変わらない。
- `naming-lint.sh`：バイト列 `b"x"` の接頭辞 `b` を名前として扱っていたのを、バイト文字 `b'x'` と同じく取り除くようにした。

## 0.0.75 — 2026-11-18

**新しい規則「推測は先に確かめてから答える」を追加し、終了時フック `courtesy-phrase-check.sh` が判定する。新しいフック `session-checks.sh`（セッションの起動・再開・クリア・圧縮のあとの検査）を追加。セッション番号が動いている別のセッションと重なったときは、後から起動した側が番号を替える。**

規則：
- `communication-discipline.md`：節「推測は先に確かめてから答える」を追加：返信に推測の言い回し（「可能是」「应该是」「大概」「我记得」の類）か、自分で未確認だと断っている言い回し（「推测」「推论」「这是推的」「没核实」の類）があるときは、先に確かめ、根拠付きの結論に書き直す。確かめられないものは同じ行に `未验证：<確かめられない理由>` を書く。理由は 4 文字以上。
- `communication-discipline.md`：節「セッション開始と圧縮のあとの検査」を追加：圧縮のあとに整合のための注意書きを足す。プロジェクトが検査したい項目は `.claude/session-checks/` に登録する。検査できなかった項目は止めずに通し、記録を一行残す。
- `communication-discipline.md`「セッションのタイトルの先頭に番号を書く」：「番号が動いている別のセッションにすでに使われているときは、後から起動した側が番号を替え、先に起動した側はそのままにする」を追加。

スクリプトとゲート：
- `courtesy-phrase.py`、`claude-hooks/courtesy-phrase-check.sh`：語彙リスト `SPECULATION_PHRASES` を追加。最後の返信で当たり、同じ行に `未验证：` が無ければ終了を止める。社交辞令と同じ返信を判定するので同じフックに入れ、登録は変えない。壊しスイッチ `speculation-ignored`、`unverified-mark-ignored` を追加。語彙リストは利用側プロジェクトの直近 40 本のセッション記録の最後の返信と照らし、誤判定（割合の意味の「八成」、「原估计是」、「按理解」、「说不准确」、危険を述べる「可能在」）を除いた。
- `claude-hooks/session-checks.sh` と `session-checks.py`（新規）：`SessionStart` に掛け、報告だけで変更はしない。プロジェクトに `.claude/session-checks/` があるとき、`hooks-registered.sh` がその `--check-items` を呼び、各項目のファイル先頭・実行ビット・`--selftest` を判定する。
- `session-number-title.py`：既定名・タイトル・状態ディレクトリの番号は、別のセッションが使っている番号と比べていなかったため、動いている二つのセッションが同じ番号になることがあった。別のセッションが同じ番号を使っていて、そちらが先に起動している（登録の `startedAt` で比べ、同じか片方に無いときはセッション ID で比べる）とき、このセッションはセッション ID から計算した番号に替える。壊しスイッチ `taken-number-kept` を追加。

## 0.0.74 — 2026-11-16

**規則と規範文書を圧縮・重複排除：規則八篇、ゲートの skill、決定の skill、`CLAUDE.md`、README。新しいフック `message-target-guard.sh`（別のセッションを探すのは動いているものだけ）を追加。kb の番号と簡称は言語ごとに判定する。ゲートの段階をいくつか高速化。**

規則：
- `command-safety.md`、`communication-discipline.md`、`kb-discipline.md`、`sop-first.md`、`show-me-test.md`、`rules-discipline.md`、`writing-discipline.md`、`design-doc-discipline.md` を圧縮：スクリプトのファイル先頭と重なる「どう判定するか、何を認識できないか、どう登録するか」を削り、本文には判定基準・手順・しきい値・免除の印と「誰が判定するか」の一行だけを残した。`rules-discipline.md` 第 7 条の位置参照の基準は `kb-discipline.md` 第 1 条を指すようにした。八篇の合計は中国語版で約 54 KB から 35 KB。
- `communication-discipline.md`：節「別のセッションを探すのは、動いているものだけ」を追加。節「範囲と例外」を削除してその一文を冒頭に移した。「セッションのタイトルの先頭に番号を書く」にプロンプトからタイトルを起こす手順を追加。
- `kb-discipline.md`：位置参照の語の一覧を補い、第 5 条に「kb に訳文があるとき、番号と簡称は言語ごとに判定する」を追加。第 8 条の番号取りは、同じ `##` 節・同じ `### 日付`・同じ名指しの語の下で見る。
- `rules-discipline.md`：「ゲートが判定する範囲」に、`rules-lint.sh` が実際に走査するプロジェクトの `CLAUDE.md`、agent 定義、skill 本文を追加。
- `skills/gate/SKILL.md`：段階の表に「規則」の列を足し、細部は規則を指す形にした。SOP リポジトリだけで走る四段階は別の表に分けた。README は重複を整理し、三言語のリポジトリへのリンクを加えた。

スクリプトとゲート：
- `claude-hooks/message-target-guard.sh` と `message-target.py`（新規）：SendMessage の前に判定し、宛先がセッション名の形なのにこの機械で動いているセッションのどれとも合わなければ拒否する。`PreToolUse` に掛ける。
- `doc-lint.sh`、`number-name-sync.sh`、`doc-lint-fix-names.py`、`package-family.py`：kb ファイルを言語の接尾辞（`.zh.md`、`.en.md`、`.ja.md`）で分け、番号の登録箇所と引用を言語ごとに判定する。サンプルを三組追加。
- `session-number-title.py`：タイトルに本文がまだ無いとき、プロンプトの冒頭から起こす。
- `gate-lint.sh`、`history-ordinal.sh`、`script-modes.sh`、`relay-timing-lint.py`：当たり得ないファイルと行を、正規表現と一行ずつの走査の前に文字列で除く。`hooks-registered.sh`：各フックの自証を並列で起こし、起こした順に終了コードを集める。集め切れなければ赤。
- `shell-lint.sh` のファイル先頭を「十条を調べる」に直した。

## 0.0.73 — 2026-11-13

**フックを二つ追加：セッションの起動・再開時にタイトルの先頭へセッション番号を書く（`session-number-title.sh`）、終了前に別のセッションから届いたメッセージへ返信したかを確かめる（`unanswered-message-check.sh`）。stage-selftest は用例を並列に流す。naming-lint の誤判定を二つ修正。**

規則：
- `communication-discipline.md`：節「終了前に、別のセッションから届いたメッセージを一度確かめる」を追加。一通ごとに返信するか、返信の中に「返信しない <セッション名>：<理由>」の一行を書く。セッション名が無く送り元が unknown の通知は数えない。
- `communication-discipline.md`：節「セッションのタイトルの先頭に番号を書く」を追加。タイトルは `(番号) タイトル`、番号は既定名 `<ディレクトリ名>-<番号>` の番号部分。取れないときはセッション ID から算出し、ほかのセッションが使う番号は避ける。

スクリプトとゲート：
- `claude-hooks/unanswered-message-check.sh` と `unanswered-message.py`（新規）：終了時に、返信も「返信しない」の一行も無いメッセージを列挙する。同じ一覧を止めるのは一度だけ。`Stop` に登録。
- `claude-hooks/session-number-title.sh` と `session-number-title.py`（新規）：`SessionStart`（起動、再開、分岐）で番号を書き、`UserPromptSubmit` で消えた番号を付け直し自動のタイトルを入れる。利用者が付けたタイトルは番号を足すだけ。終了コード 2 は返さない。
- `session-transcript.py`：フック入力の読み取りと、前回止めた内容の指紋の記録をここへ切り出し、`courtesy-phrase.py` と `unanswered-message.py` で共用。
- `stage-selftest.sh`：用例は既定で並列に流す（`--jobs`、または `STAGE_SELFTEST_JOBS`、無ければ nproc）。結果は登録順に読み戻し、出した数と回収した数が合わなければ段階全体を赤にする。同時に走らせられない段階は `# stage-selftest: serial <理由>` を書く。破壊スイッチ `lose-one-result` を追加。
- `naming-lint.sh`：バイト文字 `b'x'` の接頭辞 b は判定しない。先頭の a の後ろに別の段があるときは英語の冠詞として判定しない。
- `selftest.sh`：上記の用例と破壊スイッチを接続。

## 0.0.72 — 2026-11-11

**このパッケージは検査が判定する規則だけを収める：検査の無い規則六篇と、各篇のうちレビュー頼みの節をパッケージから出し、プロジェクト側に戻した。コミュニケーション規律の「社交辞令を書かない」は終了時フック `courtesy-phrase-check.sh` が判定する。shell-lint の S5 は連結する行でガードの無い部分を判定する。符号検査に `⇒` と日付付きの現状文を追加。rules-lint に「本文に特定の利用者のものを書かない」を追加。**

規則：
- `evidence-discipline.md`、`engineering-philosophy.md`、`machine-first.md`、`test-discipline.md`、`verify-before-claiming.md`、`session-wrapup.md` を削除。検査が判定する節は残る規則へ移した：区間の計時は被測プロセスの中で取る節と、破壊スイッチは必ず赤になる節は `show-me-test.md` へ。結論の根拠にするコマンドは出力を捨てない節と、サブエージェントは引き渡す前に自分で作ったビルドディレクトリとリポジトリの写しを消す節は `command-safety.md` へ。よそのやり方を伝えるときは出所か原文を付ける節は `communication-discipline.md` へ。
- `sop-first.md`「境界」：検査にできない規則はこのパッケージに入れず、プロジェクト側の `.claude/rules/` に置く。このパッケージの規則は節ごとに、どのスクリプトかフックが判定するかを書く。
- `communication-discipline.md`：「社交辞令を書かない」（終了時フックが判定）と、よそのやり方を伝える節（送り出す前のフックが判定）だけを残す。
- `pushback-discipline.md`：題を「警告の記録」に改め、警告ファイルの書式だけを残す。
- `command-safety.md`：`rm -rf` のパスを複数の変数から連結するとき、連結する行の各部分に `${名前:?}` のガードを付ける。
- `rules-discipline.md` 第 8 条、`kb-discipline.md` 第 8 条、`writing-discipline.md`：どのスクリプトがどの半分を判定するかを明記。
- `code-discipline.md`、`design-doc-discipline.md`、`show-me-test.md`、`writing-discipline.md`：レビュー頼みの節をパッケージから出した。
- 三言語の `CLAUDE.md` とプロジェクト用テンプレート：`@` で常駐するのは九篇。`code-discipline.md` と `preflight-discipline.md` はコードやスクリプトを書く前に一度読む。規則とスクリプトの変更はリリースを待たずに利用者プロジェクトの写しへ同期する。

スクリプトとゲート：
- `claude-hooks/courtesy-phrase-check.sh` と `courtesy-phrase.py`（新規）：終了時に、そのターンの最後の返信に語彙リストの社交辞令があるかを判定する。あれば終了を止めて書き直させる。同じ返信を止めるのは一度だけ。`Stop` と `SubagentStop` に登録する。
- `shell-lint.sh`：連結した変数について、S5 は連結する行を判定し、`${名前:?}` の無い展開が一つでもあれば赤にする。
- `code-name-lint.py`：接続詞として使った `⇒`（表の行とバッククォートの中は判定しない）と、kb で日付の後に現状を示すラベルとコロンが続く文の検査を追加。破壊スイッチ `arrow-ignored`、`dated-status-ignored` を追加。
- `rules-lint.sh`：判定「利用者のもの」を追加：利用するプロジェクトの名前と、ゲートディレクトリの番号付きの具体的なファイル名。このパッケージ自身の規則だけを判定する。
- `selftest.sh`：以上の項目の見本と破壊スイッチを接続。
- スクリプトとフックの出口やファイル先頭で、削除した規則を指していた箇所を残る規則へ向け直した。

## 0.0.71 — 2026-11-11

**規則「コミュニケーション規律」（会話は簡潔に、社交辞令を書かない、相手の気持ちに配慮して判断を和らげない）と skill `halt` を追加。shell-lint に S9（`$*`・`$@` の前置除去パターンに空白）と S10（人が読む出力をバイト単位で切る）を追加し、連結した変数への `rm -rf` も判定する。gate-lint に「スキップ数は項目を一件ずつ出す」を追加。任意登録のフック `discarded-output-count-check.sh` を追加。テスト規律と事前確認の規則に数項を追記。**

規則：
- `communication-discipline.md`（新規）：agent から利用者へ、および agent 同士の会話は結論を先に言い、社交辞令を書かず、判断を和らげず、繰り返さない。利用者に決定を求める前に、問いの中の範囲を示す語をその場で確認する。三言語の `CLAUDE.md` とプロジェクト用テンプレートに接続。
- `command-safety.md`：節「`$*` と `$@` の前置・後置除去は引数ごとに一回ずつ行われる」「人が読む出力は文字単位で切り、バイト単位で切らない」を追加。複数の変数を連結したパスへの `rm -rf` は絶対パスを直接書く。検出ツールの注意に挙げる対処には、それぞれ実行できるコマンドを付ける。
- `show-me-test.md`：記録しなかった項目、スキップした項目、無効にした項目は一件ずつログに出す。その半分を `gate-lint.sh` が判定することを明記。
- `test-discipline.md`：前後の二つの値を比べる検査は片方が空なら失敗とする。節「自己検証の各マスは単独実行でも全体実行でも同じ判定になる」「資源が足りるかの判定では、自プロセスが既に占めている分を戻す」を追加。探針の各計数には分母も報告する。
- `verify-before-claiming.md`：節「結論の根拠にするコマンドは出力を捨てない」を追加。取り消された実行や中断された実行では、ログに出ていた ✓ を結果としない。

スクリプトとゲート：
- `shell-lint.sh`：S9・S10 を追加。S5 は複数の変数を連結した変数も判定する。S4 は here-doc の中にデータとして書かれた git の取り消しコマンドを赤にしない（shell に渡すものは判定する）。
- `gate-lint.sh`：「スキップ数は項目を一件ずつ出す」と免除標記 `# gate-lint:skip-listed <理由>` を追加。破壊スイッチ `item-blind` を追加。
- `claude-hooks/discarded-output-count-check.sh`（新規、登録は任意）：Bash コマンドが出力を捨て、かつ件数や空を判定しているとき、検出記録に残して注意する。拒否はしない。
- `lib.sh`：`clip_text` を追加。`doc-lint.sh` と `shell-lint.sh` の失敗行はこれで切る。
- `doc-lint.sh`：自称の出口に示す例の番号を、特定の利用者を指さない `D1（数据可移动性）` に変更。
- `selftest.sh`：以上の項目の見本と破壊スイッチを接続。
- `skills/halt/SKILL.md`（新規）：利用者が終了を求めたら全てを止め、利用者の直接入力まで待つ。

## 0.0.70 — 2026-11-07

**ゲート段階を一つ追加：リポジトリにシンボリックリンクを置かない（段階「シンボリックリンク」、免除は `.claude/soft-link-exempt` に登録）。規則を追加：問題に当たったらまず別のエージェントが受け持っていないか探す、検査の結果が出る前に「通った」と書かない、ゲートが示す出口は他のゲートにも通ること。doc-lint は多言語混在のプロジェクトでファイル接尾辞ごとに判定基準を選ぶ。符号検査は同じページで宣言された番号を許す。**

規則：
- `command-safety.md`：節「リポジトリにシンボリックリンクを置かない」と「問題に当たったら、まず別のエージェントが受け持っていないか探す」を追加。冒頭の一覧にシンボリックリンクは `gate.sh` の「シンボリックリンク」が判定すると追記。
- `verify-before-claiming.md`：節「検査の結果が出る前は、通ったと書かない」を追加。
- `sop-first.md`：「どの拒否にも次の一手を付ける」に段落「出口そのものが他のゲートを通ること」を追加。
- `session-wrapup.md` 第 4 項：このラウンドで変えていないファイルでゲートが赤のときは、`command-safety.md` のその節に従って受け持つエージェントを探す。
- `writing-discipline.md`：`.md` が自分で `<!-- doc-lint:not-numbers … -->` と宣言した番号は、そのファイルの中では判定しない。

スクリプトとゲート：
- `soft-links.py`（新規）：ゲート段階「シンボリックリンク」。プロジェクトルート以下のシンボリックリンク（追跡済み・未追跡・無視対象）とステージ上のモード `120000` の項目を走査し、未登録のものを一つずつ挙げる。`gate.sh --staged` では元リポジトリの作業ツリーも走査する。免除表の行が壊れている、重複している、登録したパスがシンボリックリンクでない場合は赤。
- `doc-lint.sh`：ファイル名が `.en.md`、`.ja.md`、`.zh.md` のものはその言語の履歴見出しと語彙表を使い、それ以外はパッケージの言語に従う。日本語の位置指示語「上記」は「以上記」の中では当たらない。翻訳調の語彙表は「进行」「予以」「加以」の後に動詞の字が続く場合だけ判定し、古風調の「是故」は「是故障」に当たらない。
- `code-name-lint.py`：`.md` が自分で宣言した番号はそのファイルの中だけ許し、他のファイルは従来どおり判定。壊しスイッチ `file-declarations-ignored` を追加。
- `gate.sh`、`skills/gate/SKILL.md`：「シンボリックリンク」段階をつないだ。
- `selftest.sh`：シンボリックリンクの 9 ケース、多言語混在の履歴節サンプル、ページ宣言のケースを追加。
- gate-lint と shell-lint の三つのサンプルはコメントの言い回しだけを変更。判定は変わらない。

## 0.0.69 — 2026-11-03

**検査を三つ追加：同じスコープでの同名の二重定義、新しく加えた文章で符号で物を指すこと、派遣プロンプトでよそのやり方を出所なしに借りること。プロジェクトルートに新しいファイルやディレクトリを作らない（フックとゲート段階）。singlefs だけが使う数か所を共有規則から外した：作業ツリーのロック、cargo の前置き登録、systemd サービスの止め方、産物行のポインタ、並行のインターリーブを網羅判定するという前提。**

規則：
- `command-safety.md`：新しい節「プロジェクトルートに新しいファイルやディレクトリを作らない」。どうしても要るときは先に利用者に申請し、同意を得てからプロジェクトルートの `.claude/root-entries` に一行 `<名前>  # 理由` を登録して作る。
- `code-discipline.md`：「名前」の表に一行「一つのスコープで一つの名前は一度だけ定義する」を追加。「ゲートが見るのはどちら半分か」にも対応する一行を追加。
- `writing-discipline.md`「略語を書かず、符号で物を指さない」：ゲート段階「代号」が何を判定し何を判定しないかを明記。プロジェクト自身の番号体系は `.claude/code-names` に登録する。
- `verify-before-claiming.md`：新しい節「よそのやり方を伝えるときは、出所か原文を付ける」。「ゲートが見るのはどちら半分か」にフック `borrowed-convention-guard.sh` が判定すると明記。
- 削除：`session-wrapup.md` 第 4 条の作業ツリーのロックの一項。`command-safety.md` の cargo 前置き登録の段落、`systemctl` と `cgroup.procs` の読み戻し方の数行（「状態を変えるコマンドは状態を読み戻す」の一文は残す）、「重い仕事には記憶容量と装置から別に上限を定める」の半文、例の中の「判定の保存庫」。`evidence-discipline.md`「産物は行ごと写す」のうち、アーカイブ後の一行ポインタと `.claude/product-line-prefixes` の段落。`machine-first.md` の前提二「並行のインターリーブは既に網羅的に判定できる」と、取り下げ表のその一行。これらは singlefs だけが使うので、singlefs のローカル規則へ移した。

スクリプトとゲート：
- `duplicate-definitions.py`（新規）：ゲート段階「同名定义」。`.py` は ast でモジュール、クラス本体、関数本体の同名の def / async def / class を判定する（setter、getter、deleter、register、overload は通す）。`.sh` は同じファイルの行頭に書いた同名の関数を判定する。免除は `# duplicate-definitions:allow <理由>`。壊しスイッチ 4 つ。
- `code-name-lint.py`（新規）：ゲート段階「代号」。diff 基準に対して新しく加わった `.md` の行だけを、数字のあとに小文字一つ、大文字二つのあとに数字二桁の二つの形について判定する。バッククォート、フェンス、HTML コメント、リンク、URL、番号付き手順を指すものは判定しない。プロジェクトは `.claude/code-names` に登録する。壊しスイッチ 7 つ。
- `borrowed-convention.py` とフック `claude-hooks/borrowed-convention-guard.sh`（新規）：Agent、Task、SendMessage の PreToolUse で、借用の一文に同じ一文の中で `パス:行番号`、原文の引用、「パスと関数名」のどれも無ければ派遣を拒否する。壊しスイッチ 4 つ。
- `root-entries.py` とフック `claude-hooks/root-entry-guard.sh`（新規）：ゲート段階「项目根的新条目」が、基準に対してルートに新しく加わった項目がすべて登録済みかを判定する。フックは登録の無いルートの新項目への Write、Edit、NotebookEdit を拒否し、登録表を変えるときは利用者に確認し、Bash の実行後に登録の無い項目が増えていればエージェントに報告する。
- `source-files.py`（新規）：リポジトリのソースファイルの辿り方と、リポジトリが与えられないときにどれを判定するか。`relay-timing-lint.py` と `duplicate-definitions.py` が共用する。`relay-timing-lint.py` はこれを呼ぶようにし、出力は変わらない。
- `break-switch-selftest.py`（新規）：python のゲートとフックが共用する自己証明の締めくくり。壊しスイッチを一つずつ入れ、名指しした見本で赤くなるかを確かめる。
- `check.sh`：cargo の前置き登録（`.claude/cargo-command-prefix`）を削除し、cargo を直接起こす。`gate.sh --staged` はこの登録を見なくなり、`lib.sh` は対応する定数を消した。
- `show-me-test.sh`：拒否時の出口で「ディスク形式」「クラッシュ回復」を例に挙げず、「プロジェクトの不変条件に関わる」「環境を起こさないと検証できない」とした。
- `stage-selftest.sh`、`i18n-sync.sh`、`selftest.sh`：見本のコピーは `cp -dR --preserve=timestamps,links` で、権限を保持しない（NFS 共有ツリーでは権限の保持が失敗する）。
- `skills/gate/SKILL.md`：表に「项目根的新条目」「同名定义」「代号」の三段階を追加し、「转发计时」の射程をリポジトリ全体に改めた。
- `selftest.sh`：以上の見本を接続し、cargo 前置きの 8 件を削除。

## 0.0.68 — 2026-10-31

**新しく五つ：テストは実際の条件で作る、破壊スイッチはどれも必ず赤くなる、一つの変更で関係するコードと設定をすべて変える、サブ agent を止めたらその変更と引き継ぎを決める、バックグラウンドとスクリプトのタスクの名前をはっきり書く。`shell-lint.sh` に S8（`/proc`・`/sys`・cgroupfs のファイルが空かをサイズで判定する）を追加。`check.sh` の clippy を特性の組み合わせごとに走らせる。**

規則：
- `test-discipline.md`：小節「テストは実際の条件で作り、達成できない条件をでっち上げない」「破壊スイッチはどれも必ず赤くなる」を追加。
- `code-discipline.md`：小節「一つの変更で、関係するコードと設定をすべて変える」を追加（ローカル設定とプログラムが実行時にシステムへ書き込んだ設定も含める）。
- `command-safety.md` のバックグラウンドのタスクとサブ agent の節：二項目を追加。サブ agent を止めたらその変更とやり終えていない作業の引き継ぎ先をその場で決める。バックグラウンドとスクリプトのタスクの名前は使用者と話している言語で書き、それが何かとどの件を待っているかを書き、同時に走っているものは同じ名前にしない。
- `command-safety.md`：小節「装置が起動するサンプルのプロセスは、それ自身のプロセスグループに入れる」「`/proc`・`/sys`・cgroupfs のファイルは中身を読んで空かを判定する」を追加。`systemctl stop` の後は `is-active` の出力と `cgroup.procs` の中身を読み戻す。`coproc` の後ろもコマンド位置とみなす。
- `session-wrapup.md`：項目を追加。インデックスを消す前に他人がステージしたものがないかを確かめ、自分のパスだけを消す。

スクリプトとゲート：
- `shell-lint.sh`：S8 を追加。`[ -s ]`、`stat` の `%s`、`find` の `-size` と `-empty` を `/proc/`・`/sys/` で始まるパスや `cgroup.<名前>` のパスに使うと赤。S3 は `coproc` の後ろの `pgrep -f` も認める。
- `check.sh`：clippy をプロジェクトが登録した特性の組み合わせ（`.claude/clippy-feature-combinations`。登録がなければ特性なしと `--all-features` の二回）ごとに走らせる。破壊スイッチ `CHECK_BREAK=single-clippy-pass`。`gate.sh --staged` は一時ツリーにこの登録があるかを確かめる。
- `gate-lint.sh`：`✗`・`✓` は出力された行の先頭だけを認める。破壊スイッチ `GATE_LINT_BREAK=anywhere-mark`。
- `doc-lint.sh`：K の経路はプロジェクトが登録した、セッションの最初に一度読むローカル規則を認める。破壊スイッチ `DOC_LINT_BREAK=read-once-copy-only`。
- `claude-hooks/pattern-process-guard.sh`：判定できない（入力が JSON でない、コマンドの抽出に失敗、判定が失敗）ときは 1、実行条件を満たさないときは 78 で終わる。どちらもコマンドはそのまま通し、判定しなかった旨を一行残す。
- `selftest.sh`：以上の新しいサンプルと破壊スイッチをつなぐ。

## 0.0.67 — 2026-10-18

**0.0.63 で加えた `test-script-discipline.md` と、0.0.64・0.0.66 で加えた三つの規則を取り下げる。`evidence-discipline.md` に「産物が作業ツリーの外へアーカイブされたら、本文は一行のポインタにする」を新設。凍結証拠の一覧を読む処理を共用ライブラリ `evidence-exclude.py` にまとめる。`history-ordinal.sh` は中国語以外のリポジトリで未実装と報告。`stage-selftest.sh` の段階名はどこでも `.sh` を付けない。`push-all.sh` は master が追跡するリモートへ押す。自己検証のサンプルに `expect` や `exit=` が欠けたら赤**

規則：
- `rules/test-script-discipline.md` を削除し、`CLAUDE.md` と `templates/CLAUDE.project.md` から参照を外す。
- `code-discipline.md`：節「バグを直したら、リポジトリ全体で論理やコードの似た箇所を厳しく探す」と、「ゲートが受け持つ半分」の対応する一行を削除。
- `sop-first.md`：検証装置やテスト入口を立てる前に既存のものを探す節を削除。
- `test-discipline.md`：対照をセルごとに固定する、セルごとにどの正式実行が対照を担うかを登録時に書く、事前登録・単体テスト・リプレイの三か所で正式実行を突き合わせる、の三項目と、「ゲートが受け持つ半分」の対応する二項目を削除。
- `evidence-discipline.md`「産物を引くときは行ごと写す」：一項目を新設。産物が作業ツリーの外へアーカイブされたら、本文のその行は一行のポインタ `産物行は git show <コミット>:<パス> の第 N 行（name=<名>）` にし、指す先の行はプロジェクトルートの `.claude/product-line-prefixes` に登録した接頭辞で始まらなければならない。この検査はプロジェクトが登録した門番段階ディレクトリでつなぎ、つなぐまでは負債表に記す。

スクリプトとゲート：
- `evidence-exclude.py`（新規）：`.claude/doc-lint-exclude` に登録された凍結証拠ディレクトリを読むのはここ一か所だけ。`link-targets.py`、`number-name-sync.sh`、`relay-timing-lint.py` はそれぞれ写しを持ち、末尾スラッシュの扱いが分かれていたので、三つともこれを呼ぶ。`preflight-lint.py` はこれをライブラリとして登録。
- `history-ordinal.sh`：パッケージの言語が中国語でないときは未実装と報告して 77 で終わり、「衝突なし」とは報告しない。`HISTORY_ORDINAL_LANG` は自己検証でサンプルの言語を固定するためだけのもの。`gate.sh` のこの段階のスキップ文もそれに合わせて書き直す。
- `gate.sh`：`--staged` なしで `GATE_STAGED_TREE` が設定されていたら拒否。別の `--staged` 実行がまだ生きているかを判じるとき、そのプロセス番号のコマンドラインに本当に `gate.sh` があるかを確かめ、再利用されたプロセス番号は残骸として扱う。
- `stage-selftest.sh`：段階名は二つの形態とも `.sh` を付けない（`--item` に `.sh` を付けても認め、一つの値に空白区切りで書いた名前はそれぞれ一段階と数える）。平らな形態と入れ子の形態で名前が衝突したら赤。`expect` に `exit=<数>` がなければ誤りとし、終了コード 0 の期待とは読まない。
- `selftest.sh`、`claude-hooks/pattern-process-guard.sh`：サンプルに `expect` が欠けている、または `exit=` が数でないと赤。`selftest.sh` の入場条件の入力に `rules/`、`CLAUDE.md`、`GLOSSARY.md`、`.gitignore` を加える。
- `push-all.sh`：master が追跡するリモートへ押す（追跡が設定されていなければ origin）。リモートが存在しなければ、押す段ではなく検証の段で赤。
- `i18n-sync.sh`：共有部分に `.claude/abbreviations`、`.claude/settings.json`、`.claude/rules-lint-exclude` を加える。
- `number-name-sync.sh`：略称を比べる前に `doc-lint.sh` と同じ正規化（`*`、`` ` `` と余分な空白を除く）をかける。`NUMBER_NAME_SYNC_VERBOSE=1` で食い違いを全件列挙。
- `naming-lint.sh`：`.claude/naming-sweep-exclude` に登録された、まだ一通り直していないパスを一つずつ列挙。
- `doc-lint.sh`：GLOSSARY の説明列は `<br>`、`<br/>`、`<br />` のどれでも切り分けられる。
- `rules-lint.sh`：「否则」「不然」の後に読点を挟んで結果が続く文も認める。

## 0.0.66 — 2026-10-15

**ゲート通過後の `diff_base` 基準フォールスルー不具合を修正し、`inputs-unchanged` の視覚的偽警告を解消；`.gitignore` を多言語共有リストに追加して保護；`.rs` ファイルが存在しない場合の `naming-lint` 終了コード矛盾と除外リスト検証を是正；`bump.sh` の引数解析を厳格化；`pattern-process-guard` に内蔵セルフテストを追加；Python バイトコード生成とデッド変数を整理**

規則：
- `code-discipline.md`：新しい節「バグを直したら、ロジックやコードが似ている箇所をリポジトリ全体で徹底的に探す」——欠陥をコードの形とロジックの形に分け、リポジトリ全体を探し、一致した箇所を一つずつ判定し、似た箇所は同じ変更で赤テスト付きで直し、コミットメッセージに探した対象と一致数・修正数を書く。「ゲートが見るのはどちら半分か」には review として記載。

スクリプトと受入ゲート：
- `lib.sh`：`diff_base` の脆弱性を修正。デフォルトブランチ上で `refs/sop/gate-ok` が `HEAD` と一致する場合、以前は `!= HEAD` の条件により `HEAD~1` にフォールスルーし、前回のバージョン昇格によって作業ツリーの未昇格変更が見逃される問題があった。`gate-ok` が存在し `HEAD` の祖先である場合は直接 `gate-ok` を返すよう修正。
- `gate.sh`：`stage_admitted` で `preflight.py check` の stderr を捕捉。判定が `inputs-unchanged`（前回の成功実行から入力変更なし）の場合、赤色の `✗` 偽警告を解消し黄色の `warn` によるスキップ通知に変更；それ以外の条件不満足や異常時は詳細な理由と対処法をそのまま出力。
- `i18n-sync.sh`：`.gitignore` を `SHARED` 共有リストに追加し、多言語間で同期；サンプル環境でファイルが存在しない場合に `diff -rq` で不一致と誤認されないよう存在チェックを追加。
- `naming-lint.sh`：検査対象に `.rs` ファイルが存在しない場合は `warn` を出力し、チェックマーク表示でありながら終了コード 3 になる自己矛盾を解消；`.claude/naming-sweep-exclude` のパスの有効性と除外理由を検証し、無効・空パスを拒否するよう強化。
- `bump.sh`：`while / case` ループで `--root` オプションを解析し、未知の引数を拒否；`selftest.sh` にテストケースを追加。
- `claude-hooks/pattern-process-guard.sh`：`--selftest` モードを内蔵し、19 件の赤緑フィクスチャを検証。
- `package-family.py`、`session-transcript.py`：`sys.dont_write_bytecode = True` を設定；`.gitignore` でバイトコードキャッシュを無視。
- `relay-timing-lint.py`：未参照のデッド変数 `FROZEN_EVIDENCE_DIRECTORIES` を削除。
- `templates/CLAUDE.project.md`：`doc-lint.sh` の説明を補完。
- `selftest.sh`：`version-discipline/门禁过闸后新改动不提版本要拦住` テストケースを追加し、`gate-ok == HEAD` 時の `diff_base` 基準守衛を固定；セルフテストケース数を 668 件に拡充。

## 0.0.65 — 2026-10-13

**名前とコメントの規律の対象をすべてのコードとテキストに広げた（言語もディレクトリも問わず、文書も含む）。「番号や位置を名前にしない」「コメントに略語を書かず、符号で物を指さない」の二条を新設し、それに従って本リポジトリのスクリプトと三言語の文書を一通り直した。振った側が応答しないときは、報告した側が詰まったプロセスやサブエージェントを終わらせてよい。`.rs` のコメントだけを変えた変更はコードの変更に数えない。規則から論証と経緯をさらに削った**

規則：
- `code-discipline.md`：対象の一文を「すべてのコードとテキスト、言語もディレクトリも問わない」に改め、文書も含むと明記した。例は Rust で書き、ほかの言語も同じ判定基準でその言語の書き方にする。文書は名前を「名前」の節に従って付け、文は「コメントに略語を書かず、符号で物を指さない」の一条に従って書く。
- `code-discipline.md`「名前」：「番号や位置を名前にしない」の行を新設。`layer0`、`stream_0`、`step2`、`phase_1`、`first_item` のように何番目かしか言わない名前は使わず、何をするか、何を扱うかを書く。本当に位置だけが違う複数の実体は一つのコレクションに入れ、型付きの添字で区別する。
- `code-discipline.md`「コメント、アサーション、定数、重複」：「コメントに略語を書かず、符号で物を指さない」を新設。略語は書き下す（登録済みのドメイン略語は除く）。`a`、`b`、`c`、`layer0`、「層 0」「一つ目の項目」のような呼び方を使わず、いくつかの物を略して並べない。「ゲートが見るのはどちら半分か」では二条ともレビューに、`.rs` 以外のコードと文書の名前・略語・呼び名はまだ検査になっていないものに記した。
- `writing-discipline.md`：小節「略語を書かず、符号で物を指さない」を新設し、`code-discipline.md` の二か所を指す。
- `command-safety.md`：節「……定期的に見直す。強制的に終わらせない」を「……振った側が応答しないときに限って終わらせる」に改名。詰まりや空回りを検出する道具はこれまでどおり記録と報告だけで、プロセスを殺さずサブエージェントを止めないが、振った側が応答しないときは例外：同じことを続けて何度報告しても処置も確認もなければ、報告した側（人、エージェント、検出した道具）が終わらせてよい（プロセスは `scripts/proc.py stop <プロセス番号>`、サブエージェントはそれを止める道具で）。終わらせたらそれを報告する。
- `show-me-test.md`：`.rs` のコメントだけを変えた変更はコードの変更に数えず、テストを求めない。判定はコメントと空白を除いたコードが変更前と一つずつ同じであること。doctest として編まれるコードブロック、ドキュメントコメント、`// SAFETY:` コメントの増減はコードとして数える（`scripts/comment-only-change.py`）。
- 三言語の文書を新しい二条に従って直した：「かつて X / 現在 Y」のような一文字の置き場所を「<旧いやり方> / <新しいやり方>」のようにそれが何かを言う書き方に、「第 N 条」には条の見出しを添え、例の `rc`、`d`、`cmd`、`A`、`B` を書き下した名前に改めた。
- `CLAUDE.md`、`agents/INDEX.md`、`machine-first.md`、`sop-first.md`、`show-me-test.md`、`evidence-discipline.md`、`verify-before-claiming.md`、`writing-discipline.md`、`skills/decide`、`skills/gate`、`templates/CLAUDE.project.md`：論証と経緯をさらに削り、判定基準だけを残した。`evidence-discipline.md` の仮説の節は、仮説を否定する観測を書けることを求める見出しに改めた。

スクリプト：
- すべてのスクリプトの名前を新しい規則に従って直した：一文字、略語、番号付きの名前を働きの分かる名前にし、コメントの略語と符号を書き下した。外部への接口は名前を変えない：スクリプトのファイル名、コマンドラインオプション、終了コード、環境変数、`lib.sh` / `preflight.sh` / `claude-hook-lib.sh` / `preflight.py` のトップレベルの名前、規則が名指しする名前。変えなかったものは `.claude/naming-sweep-exclude` に一行ずつ登録した。
- `comment-only-change.py`：`rust_code_tokens_and_doc_code` を `rust_code_tokens_and_documentation_code` に改名。これと `SAFETY_TAG` は利用者プロジェクトのゲートライブラリが直接 import しているので、この版から外部への接口として扱い、名前を変えるときは先に下流へ知らせる。
- `gate.sh`：段階を呼ぶ変数 `SCRIPTS` を `SCRIPTS_DIRECTORY` に改名し、`gate-overlap.py` が本パッケージの段階を見分けるパターンも合わせた。`selftest.sh` にケース「gate-overlap/--list 认得出本包 gate.sh 调的阶段」を足し、両者が食い違えば赤になる。
- `doc-lint.sh`：履歴の記述の説明文と出口にある置き場所を「（原为 <旧值>）」「曾经 <旧做法> / 现在 <新做法> / 改动依据：<为什么改>」の書き方に改め、サンプルのアサーションも合わせた。
- `comment-only-change.py` を新設：`.rs` の変更のうちコメントだけを変えたものを判定する。`show-me-test.sh` がこれを呼んでそれらのファイルを外し、一つずつ報告する。壊すスイッチは `SHOW_ME_TEST_BREAK=comments-count-as-code`。
- `rules-lint.sh`：語彙的な説明に二種類を追加：「否则」「不然」の後に結果が続くもの（動作が続くものは条件分岐なので残す）と、「病根」「早晚」「第一次记」「用户原话」のような論証と来歴の決まり文句。
- `doc-lint.sh`：agent 定義はプロジェクトの `.claude/agents/<名>.md` と本パッケージの `agents/<名>.md` だけとし、ほかの `agents/` という名のディレクトリは定義として判定しない。
- `shell-lint.sh`：S5 は `rm` 自身の区間の中だけで守られていない変数パスを探し、同じ行のほかのコマンドの中は数えない。S7 は `… || grep -q` という「または」の連鎖を判定しない。
- `doc-lint-fix-names.py`：`--registry-root` を何度でも渡せる。渡さないときは `.claude/kb-directories` を読む。`not-numbers` で宣言した用語と、ページ自身が定義する番号は補わない。
- `manifest.sh`：プロジェクトに入れた副本は `CLAUDE.md` を持たないので、照合では両側ともその行を比べない。

本リポジトリの設定：`.claude/abbreviations`（ここで使うドメイン略語 18 個）と `.claude/naming-sweep-exclude`（今回変えなかった部分とその理由）を新設した。

## 0.0.64 — 2026-10-11

**入口スクリプトの引数なしを全項目の枝刈り実行に改め、再利用しない全量は `--full` にした。日常で抽出を枝刈りの代わりにしない、コミットのたびに枝刈り実行と全量のどちらかを選ぶ、三つの走らせ方のどれでも項目を一つずつ名指しできる。陽性対照は単位ごとに固定し、登録は格ごとにどの走行が対照を担うかを書く。どのテスト対象もいずれかの段に属する。判定の再利用に期限を設けない。コピーはビルドディレクトリを共有せず、写すときに変更時刻を保たない。コメントは別のファイルの行番号を引かない。伝える数には測ったか推したかを付ける。証拠を削る前に登録表の名指しを確かめる。共有の作業ツリーにはロックを確かめる。「既存のものを探す」の射程をゲートとフックから検証装置とテストの入口へ広げた。コピーのディレクトリ名は `package-family.py` の一か所だけで求める。ゲート重複検査はコメントと文書文字列を似ているかの計算に入れない。約三十のスクリプトのコメントから論証と経緯を削った。ゲートの段階ディレクトリとフックのディレクトリをプロジェクトが登録できるようにした。既定値は変わらない。プロジェクト固有のゲート段階に、一段階一ディレクトリで用例を同じディレクトリの `.case.sh` として置く新形態を加えた。旧来の扁平な形態と `fixtures/` サンプルディレクトリも過渡期は認める。kb ディレクトリもプロジェクトが登録できるようにした（`.claude/kb-directories`）。doc-lint、履歴条目番号、略称の一致検査の三つがこれを読む**

規則：
- `test-script-discipline.md`：節「入口スクリプト：引数なしは全量」を「入口スクリプト：引数なしは全項目の枝刈り実行」に改名。引数なしは枝刈り実行（全項目。「判定を再利用できる形に：入力で保存し、接頭辞で刈る」に従い、鍵が同じで判定済みのものと等価なものだけを刈る）。新しい `--full` は全量（全項目。判定庫を読まずすべてその場で判定し、結果は鍵ごとに判定庫へ書き戻す）。`--item` を `--full` と併用するとそれらの項目は判定庫を読まない。枝刈り実行と全量は同じ域を判定し、枝刈り実行の赤は全量の赤として扱う。抽出はどちらでもない。いつどれを走らせるか：変更のたびに高速段、日常で低速段か全体を走らせるときは枝刈り実行で抽出で代えない、コミットのたびに枝刈り実行と全量のどちらかを選んで産物に書く、三つとも `--item` で名指しできる。対照比較も同じ。低速段の時機、完了標識、高速段への固定し戻し、ゲートが見る半分もそれに合わせた：どちらの完了標識も規模を縮めた回を認めず、どちらの赤も高速段に固定し戻す。ゲートが判定できるものに「`--full` を受け付ける」「その回が枝刈り実行か全量かを産物に書いたか」を、レビューに任せるものに「抽出を枝刈り実行と偽っていないか」「コミット時の回が枝刈り実行か全量であったか」を加えた。
- `sop-first.md`：新しい節「検証装置やテストの入口を立てる前にも、既存のものを探す」。射程は検証装置、テストの入口、それらを走らせるゲートの段階と高速・低速の二段：まず既存のものがそれぞれ何を判定しているかを並べる。同じ事柄を同じ対象の一群について判定するものがあれば新しいものをそこへ統合する（別のアルゴリズム、加速ハードウェア、ストリームや域の追加は、その加速経路か新しい項目として書き、新しい名前も新しい段階も高速段と全量のもう一組も作らない）。一部だけ重なるものは重なる部分を統合する。二揃いがすでに並んでいるなら先にまとめ、まとめる前にそれぞれの全量は走らせない。どうしても独立させるものは冒頭に `# gate-similar:` を書く。この節はまだゲートが判定しない。
- `test-script-discipline.md` にさらに三つ：被検コードのテスト対象（実行ファイル内のインラインテストを含む）はどれもいずれかの段に属してその段の時機に走り、どの段にも属さないものは項目の列挙で名指しする。判定の再利用は鍵だけを見て期限を設けない。リポジトリのコピーはビルドディレクトリを共有せず、ソースを写すときは変更時刻を保たない。コピーからビルドするスクリプトはビルド出力で変更したパッケージがどれも再ビルドされたかを確かめ、無ければ赤。
- `test-discipline.md`「陽性対照は被検の**全ての**アームに対して走らせなければならない」：対照は単位（段、族、域の類で分けた各格）ごとに期待集合を固定し、和集合で判定しない。事前登録は格ごとに各判定基準の対照をどの走行が担うかを書き、担えなければ一本足すかその格では判定しない。登録、単体テストの単位表、再実行の登録の三か所で本走行を一対一に対応させる。
- `code-discipline.md`：コメントで別のファイルの位置を指すときは関数名、見出し、一意なアンカー文字列を書き、行番号は書かない。
- `evidence-discipline.md`「結論に入る数は、まず測ったのか見積もったのかを問う」：別のセッションや agent に伝える数には一つずつ「測った」か「推した」かを付けてどの量かを書き、受け取る側は確かめてから記録し、印の無いものは推したとして扱う。
- `evidence-discipline.md`「そのまま保存した証拠は、後から書き換えてはならない」：前回が残した証拠を削る前に、検査が読む登録表（ゲートの登録表、固定表、ミューテーション一覧の類）が名指しするパスを確かめ、名指しされたものは削らないか同じコミットで登録を改める。
- `session-wrapup.md` 第 4 項：同じ作業ツリーにパッチを当てる、統合する、ビルドや重い作業を起こす前に作業ツリーのロックを確かめ、取られていれば順番を待って持ち主を報じ、統合中は自分が持つ。
- `GLOSSARY.md`：「全量」を `--full` 付きで判定庫を読まないものに改め、「枝刈り実行」を新設。「低速段」「高速段に固定し戻す」もそれに合わせた。
- `preflight-discipline.md`：ゲートの段階やフックを `.claude/` の外に移すプロジェクトは、それぞれ一つファイルを登録する——ゲート段階ディレクトリはプロジェクト直下の `.claude/gate-directory`、フックディレクトリは `.claude/hooks-directory`。一行だけ、プロジェクト直下からの相対パス、無ければ既定値（`.claude/gate.d/`、`.claude/hooks/`）。これらの場所を指す記述は「プロジェクトが登録したゲート段階ディレクトリ／フックディレクトリ」に書き換えた。
- `show-me-test.md`、`test-discipline.md`：「ゲートが見る半分」と最終判定基準の二か所の `.claude/gate.d/` を「プロジェクトが登録したゲート段階ディレクトリ（既定 `.claude/gate.d/`）」に書き換えた。
- `test-script-discipline.md`：「ゲートが見る半分」の同じ書き換え。「自己検査は……赤緑のサンプルディレクトリ」を「赤緑の用例」に書き換え、単一ファイル形態の書き方を補った。
- `kb-discipline.md`：冒頭に一文を追加——プロジェクトが kb のテキストを `.claude/kb/` の外へ移すときはプロジェクト直下の `.claude/kb-directories` に登録する（一行一条、プロジェクト直下からの相対パス、`#` の後に理由。複数行でもよい）。登録が無ければ今まで通り `.claude/kb/`。`doc-lint.sh`、`history-ordinal.sh`、`number-name-sync.sh` はどれも同じ登録を読む。

スクリプト：
- `lib.sh` に `project_gate_dir` / `project_hooks_dir`、`preflight.py` に `project_gate_directory` / `project_hooks_directory` を新設：プロジェクト直下の `.claude/gate-directory` / `.claude/hooks-directory` を読み、無ければ既定値。有効なパスが一行も無い登録は赤。
- `gate.sh`：`GATE_D` を一度だけ計算し（`project_gate_dir` を呼ぶ）、ローカル段階の走査、スクリプト実行ビットの検査、ゲートの自己検査、ローカル段階の判別力検査がそれを使う。`.claude/gate.d` の書き込みは廃止。
- `hooks-registered.sh`：フックディレクトリを `project_hooks_dir` から読むようにした。拒否メッセージの例示パスもそれに合わせた。
- `preflight-lint.py`：定数 `PROJECT_DIRECTORIES` を `PREFLIGHT.project_gate_directory` の現判に置き換えた。`category_of` は固定文字列ではなくゲートディレクトリとフックディレクトリを引数で受け取るようにした。
- `gate-overlap.py`：`Inventory` のゲートディレクトリとフックディレクトリを `project_gate_directory` / `project_hooks_directory` から読むようにした。`judged_pathspecs` もそれに合わせた。
- `link-targets.py`：読み飛ばす `fixtures/` のパスを、固定の `.claude/gate.d/fixtures/` ではなく、プロジェクトが登録したゲート段階ディレクトリの下のものに改めた。
- `stage-selftest.sh`：段階ディレクトリを指定しないときの既定値を `project_gate_dir` から読むようにした。新形態 `<ゲート段階ディレクトリ>/<名>/<名>.sh` と同じディレクトリの用例 `*.case.sh`（先頭に `# expect-exit:`、`# expect-want:`、本文は場面を作るスクリプト）を加え、旧来の扁平な形態 `<ゲート段階ディレクトリ>/<名>.sh` と `fixtures/<名>.sh/{red,green,…}/{setup.sh,expect}` も過渡期は認める——それぞれ別々に判定する。`--list-items` と `--item` はどちらの形態も段階名で名指しする。
- `gate.sh`：「プロジェクト固有の段階」が扁平な `*.sh` に加えて嵌套の `<名>/<名>.sh` も認めるようにした。二つを段階名でまとめて並べ替えてから走らせる。
- `preflight-lint.py`、`gate-overlap.py`：ゲートディレクトリの下に新設した `nested_gate_stages_in` が嵌套形態の段階スクリプトを認める。`*.case.sh` は用例のデータとして扱い、条件を宣言すべきスクリプトとはみなさず、ゲート重複検査の比較にも入れない。
- `gate-lint.sh`、`shell-lint.sh`：使い方コメントの例示パスを「プロジェクトが登録したゲート段階ディレクトリ、既定 `.claude/gate.d/`」に書き換えた。走査の除外リストに `*.case.sh` を追加した（用例の場面作りの本文は、わざと安全でない書き方を含むことがある）。
- `selftest.sh`：「独自のゲート／フックディレクトリを登録したらそこを走査する」「登録が壊れていれば赤」の組を追加し、`preflight-lint.py`、`hooks-registered.sh`、`gate-overlap.py`、`link-targets.py`、`gate.sh` の五つを覆った。嵌套段階が用例を正しく判定する組、新旧の形態が過渡期に並存する組、`# expect-exit:` を書いていない用例が赤になる組も追加した。
- `lib.sh` に `kb_directories` を新設：プロジェクト直下の `.claude/kb-directories`（一行一条、プロジェクト直下からの相対パス、`#` の後に理由）を読む。ファイルが無ければ何も出力せず、呼び出し側が自分の既定値に落ちる。理由はあるがパスが無い行、登録したディレクトリが存在しない場合は赤。`die_to_stderr` も新設：`die` と同じだが標準エラーに書く——`project_gate_dir`、`project_hooks_dir`、`kb_directories` はどれも `X="$(fn ...)"` で使う作りなので、標準出力に書く `bad`／`howto` を通した拒否はその取り込みに飲まれ、端末には説明の無い終了コードだけが残る。この三つの拒否はすべてこちらを通す。
- `doc-lint.sh`：`kb_directories` の登録を読む `is_kb_path`、`is_kb_markdown`、`kb_markdown_files` を新設。`*/kb/*` を書き死にしていた数か所（rule-definition と history-registry 二つの札の判別、D 段の kb／規範正文の判別、C 段の歴史節の判定基準、E 段の不変量番号の走査）をこれらに置き換えた。
- `history-ordinal.sh`：ファイルを名指ししないときの既定の走査先ディレクトリと、`git ls-tree` の基準側キープールと比べるパスの接頭辞を、登録した kb ディレクトリから読むようにした。登録が無ければ `.claude/kb`。
- `number-name-sync.sh`：kb ディレクトリ登録の読み取りは `lib.sh` の `kb_directories` を呼ばず（このスクリプトは `run-condition: command python3` しか宣言しておらず、`lib.sh` を source すると、宣言していない GNU awk への硬い依存が付いてしまう）、別に一份を書いて `# gate-overlap:copy-kept` で理由を明記した。登録位置の走査（E／D 番号）、`SKIP_PREFIX`、受付条件はすべて登録したディレクトリを使うようにした。
- `package-family.py` を新設：本パッケージの family 名は自身の `I18N` から読み、読めなければパッケージのディレクトリ名を取る。プロジェクト内のコピーのディレクトリ `.claude/<family>/` はここだけで求める。`link-targets.py`、`number-name-sync.sh`、`preflight-lint.py` はこれを使い、それぞれ写しを持つことも `.claude/singlefs-ai-sop/` を書き込むこともやめた。`preflight-lint.py` はこれを読み込まれるライブラリとして登録する。
- `gate-overlap.py`：識別子の重なりをコメント抜き（Python は文書文字列も抜く）で計算する。コメントや文書文字列でだけ似ているものは「字面がよく似ている」としない。shell は行全体のコメントだけを除く。
- 約三十のスクリプトのコメントと文書文字列から、`rules-discipline.md` に従って論証、日付、経緯を削り、判定基準と参照先だけを残した。振る舞いは変わらない。
- `selftest.sh`：「I18N が無いときはコピーのディレクトリ名でラッパーを認める」「コピーは I18N の family で認め、走査しない」「コメントでだけ似ているものは字面がよく似ているとしない」「文書文字列でだけ似ているものは同じ」の各格を追加。

**更新で必要なこと**：
- プロジェクト自身のテストの入口を新しい約束と突き合わせる：引数なしは枝刈り実行、`--full` は全量。`--full` を受け付けないもの、引数なしで判定を再利用しないものは負債表に記すか直す。
- 旧節名「入口スクリプト：引数なしは全量」を引いている箇所は「入口スクリプト：引数なしは全項目の枝刈り実行」に改める。
- 同じ事柄を判定する検証装置が二揃い並んでいるリポジトリは、`sop-first.md` の新しい節に従って負債表に記し、次の全量の前に統合する。

## 0.0.63 — 2026-10-01

**新しい規則 test-script-discipline：テストケースとテストスクリプトの書き方（原子的なケース、引数なしは全量、高速段と低速段、判定の再利用、ハードウェアによる加速、全量の赤を高速段に固定し戻す、テストスクリプト自身の自己検査）。リポジトリ全体で名前を「自证」に統一。知識の腐敗の一掃。kb の履歴節は登録で判定。働いていなかった「利用者の名前」検査と `dmsetup` の必須依存を削除**

規則：
- 新しい規則 `test-script-discipline.md`：ケースの原子化（名指しで単独に走らせても全量の中でも判定が同じ、一件一場面、乱数にシード、赤なら赤だけ走らせ直す）。入口スクリプトは引数なしで全量、`--quick`、`--list-items`、`--item`、項目名の誤りで 2。ゲートの段階は入口スクリプトではなく、呼ぶときは段を明示する。終了コード 0/1/2/77/78 の意味は固定。テストスクリプトと判定には自己検査を付け、壊しスイッチはファイル先頭に明記して一つずつ有効にして再実行し、自己検査は重い作業を起こさない。高速段と低速段の二段で、全量は両者の和かつ規模変数が未設定。突き合わせ、枝刈りの自己検査、固定し戻した赤は必ず高速段に入れ、コンパイルスイッチで分けた種類が 0 件で組み込まれたら走ったことにしない。判定は入力すべての鍵で再利用し、共有する接頭辞で刈り、枝刈りは自己検査で示し、登録で一括して判定しない種類は枝刈りに数えない。最適化ビルドでもオーバーフロー検査とアサーションは残し、`debug_assert!` はプロジェクトが代価を測って決める。設定で有効にしたハードウェアやマシンが使えなければ 78 で終了し、黙って CPU や一台に戻さない。全量の赤はすべて高速段に固定し、固定表に登録する。三言語の `CLAUDE.md` とテンプレート `CLAUDE.project.md` がこれを参照する。
- `command-safety.md`：回をまたぐキャッシュに判定の保存庫を加え、`GATE_CROSS_RUN_TMPDIR` の下かプロジェクトの定めた場所に置く。並行度にプロセス内のスレッド数を含め、引数か環境変数から取り、無ければ `nproc`。`shell-lint` が判定するのは七条で、S7（pipefail 下で `grep -q` で終わるパイプ）を補った。
- `rules-discipline.md` 第 8 条：`I18N` にはもう `consumers=` が無いので「利用者の名前」の検査を削り、第 8 条は review に任せる。三言語の `CLAUDE.md` と README は `consumers=` を指さなくなった。
- `kb-discipline.md`：第 8 条はプロジェクト直下の `.claude/history-carriers` で判定する。登録した kb ファイルは改訂履歴の節で終え、登録していないものはこの節を持たず経緯は git に任せ、表が無ければすべてのファイルが節で終える。「文脈依存の参照」を「位置の指代」に改名。時間の指代の判定基準は「この行かその上のいずれかの階層の見出しに日付があるか」と書いた。
- 知識の腐敗の一掃：`machine-first.md` の「残すもの」を「不変条件」「外部に約束する形式とプロトコルの互換」に。`test-discipline.md` で検査になっているのは二条（「転送計時」を補った）。`preflight-discipline.md` の Rust の終了コードを shell・python 側と揃えた（78 はそのまま、他の非 0 は 1）。`session-wrapup.md` の番号衝突は段階「履歴項目の番号」を指す。`show-me-test.md` に `crates/*/build.rs` を補った。`verify-before-claiming.md` と kb テンプレートの「イメージ」をシステムに依らない言い方に。`evidence-discipline.md` の引き直し一覧を負債表に。`skills/decide` と判断テンプレートは `history-carriers` に従って履歴を書く。`skills/gate` の段階表を補完し、shell の規律に S6、S7 を補った。`agents/INDEX.md`、`templates/kb/INDEX.md` の指せない参照を直した。
- 用語：リポジトリ全体で「自证」に統一（段階名「门禁自检」、「环境自检」、「包含自检」、終業フックの「先に自己点検」は別の意味なので残す）。`GLOSSARY.md` に高速段、低速段、全量、高速段に固定し戻す、自己検査、壊しスイッチ、負債表を加え、「准入判据」を「准入标准」に、「上下文指代」「自指称呼」を「位置指代」「自称」に改名し、「盲点」の説明をアサーションやミューテーションが見張っていないコードに改め、ファイルシステム設計にだけ属する九項目を削った。

スクリプト：
- `rules-lint.sh`：「利用者の名前」の検査とその標本二つを削除。
- `stage-selftest.sh`：`--item <段階ファイル名>`（複数可、名指しした段階だけに標本を与える）と `--list-items` を追加。名前の誤りや欠落は 2 で終了し、名指しできる段階を列挙する。段階ディレクトリが無い、または中に段階が無いときは一言述べてから 77 で終了する。
- `gate-overlap.py`：`--list` の説明列に `admission:` の行を出さなくなった。
- `gate.sh`：次の一手二つを、写せばそのまま通る書き方に直した（ラッパーが自分でプロジェクト直下を渡す）。
- `env.sh`：本パッケージが使っていない `dmsetup` の必須依存を削除。
- `script-modes.sh`（段階「スクリプトの実行ビット」）：範囲内に空ディレクトリがあれば赤。次の一手は「`.keep` を置いて `git add` する」。git は空ディレクトリを保存できないので、標本 `rules-lint/empty` が要る空ディレクトリは一度もコミットに入っておらず、作業ツリーでだけ通っていて、`gate.sh --staged` を走らせるとすぐ判定を誤った。このディレクトリには `.keep` を補った。
- `doc-lint.sh`：履歴節を `.claude/history-carriers` で判定する（存在しないパス、理由の無い行も赤）。番号が識別子や環境変数名の一部であるときは引用とみなさない。メッセージは「位置指代」と言う。`doc-lint-fix-names.py` はバッククォートの中に簡称を補わず、番号がその区間の最後の語ならば閉じるバッククォートの後に補う。
- 約三十箇所のコメント、次の一手、使い方の説明を現状に合わせて直した：もう無い規則の文への参照、誤った数（`shell-lint` 七条、`doc-lint` A–M、`changelog-lint` 五条、本パッケージでだけ走る段階は四つ）、`relay-timing-lint.py` と `number-name-sync.sh` の走査範囲、`history-ordinal.sh` が英語・日本語のリポジトリで判定できないのに未実装と報じていないこと。

**アップグレード時にすること**：
- プロジェクトの `CLAUDE.md` の規則一覧に `@.claude/singlefs-ai-sop/rules/test-script-discipline.md` を一行加える。参照していない規則は doc-lint が赤にする。
- 履歴を持つ kb ファイルと持たないものを分けるなら、プロジェクト直下に `.claude/history-carriers` を作る（一行に一つのディレクトリかファイル、`#` の後に理由）。作らなければ従来どおりすべてのファイルが改訂履歴の節で終える。
- プロジェクト自身のテスト入口スクリプトと検証コードを新しい規則と突き合わせ、合わないものは負債表に記録する。
- 削った九項目の用語を使っているなら、プロジェクト自身の用語集に移す。`dmsetup` がまだ要るなら、プロジェクト自身の環境検査で確かめる。
- プロジェクトの `.claude/gate.d/`、`.claude/scripts/` の下に残す空ディレクトリ（多くは標本の中）には `.keep` を置いて `git add` する。さもないと「スクリプトの実行ビット」が赤になる。副本を同期するときにその空の標本ディレクトリのために書いた除外は外してよい。

## 0.0.62 — 2026-09-29

**新しく踏んだ落とし穴は引き続き赤くなる検査にするが、立てる時機はまとめて決める。進捗報告のためにゲート全体を走らせ直さない。洗い直しはまとめて行う。終了フック gate-reuse-check は登録しなくてよい。プロジェクトの軽いスクリプトは受付条件と実行条件を書かない。理念系の四篇はプロジェクトで `@` 常駐させない。簡称を補う `doc-lint-fix-names.py` を追加。`history-ordinal` が入れ子の履歴節を認識する。リリースは週ごとにまとめる。**

規則：
- `sop-first.md`「境界」：検査に変えられるものは形はそのまま（赤くなる検査にし、注意書きにしない）、立てるのはまとめて：落とし穴はまずプロジェクトの負債表に記録し、週に一度まとめて評価し、同じことを同じ対象群について判定するものは一つにまとめる。今まさに繰り返し起きているもの、データを壊すものはその場で立てる。どのゲートもフックも退役の判定基準を書く。同じファイルの「先にゲートを足す」「新しい落とし穴」、`show-me-test.md` の該当節、`session-wrapup.md` 第 1 条はこの節を指す。
- `session-wrapup.md` 第 0 条と `verify-before-claiming.md`「ゲートが今通るかどうか」：直近の `gate.sh --staged` の要約（日付とツリーのハッシュ）を引く。その後に変更があれば「前回は緑、その後のこれらの変更は未実行」と言う。進捗報告のためにゲート全体を走らせ直さない。
- `evidence-discipline.md`：新しい判定基準や撤回した数の洗い直しはまとめて行う：それぞれ一行ずつプロジェクトの洗い直しリストに記録し、次の段階同期でまとめて洗う。二つの見出しもそれに合わせて改名。
- `preflight-discipline.md`：プロジェクト側で対象にするのは `.claude/gate.d/` と `.claude/preflight-dirs` に登録したディレクトリだけ。`.claude/scripts/`、`.claude/hooks/` のような軽いスクリプトは受付条件と実行条件を書かない。
- `sop-first.md`「誰が調べるか」：終了フック `gate-reuse-check.sh` は任意になり、重複の検査はコミット前の「ゲート重複検査」に従う。
- `kb-discipline.md` 第 5 条：簡称の欠けた引用は、まず `doc-lint-fix-names.py` で補い、それから `doc-lint.sh` を走らせる。
- `writing-discipline.md`：「普通の言葉で書く」の節を「文体は簡潔で自然に」に改名。
- 三言語の `CLAUDE.md`：リリースは週ごとにまとめる。zh の `README`：副本はこのリポジトリ自身の `CLAUDE.md` を持たない。
- テンプレート `CLAUDE.project.md`：engineering-philosophy、machine-first、design-doc-discipline、pushback-discipline の四篇は `@` で常駐させず、セッションごとに一度全文を読む。`<!-- doc-lint:read-once … -->` に登録する。

スクリプト：
- `hooks-registered.sh`（「ツール層の関門」）：本パッケージのフックで冒頭に `# hook-registration: optional <理由>` と書いたものは登録しなくてよく、成功の一文に登録していないものを一つずつ挙げる。理由が 8 文字未満なら赤。プロジェクト自身のフックにこの行を書いても効かない。`gate-reuse-check.sh` にこの行を付けた。`gate-overlap.py` はこれを機械向けの宣言として扱い、説明文としては拾わない。
- `doc-lint.sh`：規則一覧の検査（K）は `<!-- doc-lint:read-once … -->` に登録した規則を参照済みとみなす。時間指示語の検査（D-3）はすべての祖先見出しの日付を見るので、`### 日付` の下に `#### ` を分ける書き方も認識する。全体が履歴の登録簿である kb ファイルには `<!-- doc-lint:history-registry -->` を付け、最初の `## ` 以降は指示語・履歴叙述・文体の語表と照合しない（kb 内でだけ使える。それ以外では赤）。一つのファイルで簡称のない番号引用が多く、出力がパイプのバッファを超えると、先頭 3 件を並べる箇所でスクリプト全体が 141 で終わり、後の検査がすべて走らなかった。入力をすべて読み切るように直した。
- 新スクリプト `doc-lint-fix-names.py`：doc-lint が認める二種類の登録箇所に基づき、裸の番号に「（簡称）」を補う。別の番号の簡称の括弧内にある番号には補わない。補うだけで判定しない。`--selftest` 付きで、壊しスイッチ `DOC_LINT_FIX_NAMES_BREAK=touch-registry` のとき自己検査は赤になる。
- `history-ordinal.sh`：`.claude/kb` 以下のすべての `.md` を走査する。位置キーを「`## ` 節 + `### 日付` + 名指しの語」にし、同じキーで「其 N」が重なったときだけ番号衝突とする。旧形式 `### 日付（其 N）` も引き続き認識する。キーの抽出は新スクリプト `history-ordinal-keys.py` に切り出し（リポジトリ根へ `cd` する前に絶対パスを取るので、相対パスで起動しても見つかる）、基準側は kb の木全体でキーを集める。
- `preflight-lint.py`：プロジェクトのディレクトリは `.claude/gate.d/` だけになった。登録ディレクトリ内の install.sh が置いたラッパーも別途判定しない。

**アップグレードでやること**：
- プロジェクトの `CLAUDE.md` がテンプレートに従ってこの四篇の `@` を外すなら、同じファイルに `<!-- doc-lint:read-once engineering-philosophy.md machine-first.md design-doc-discipline.md pushback-discipline.md -->` を書く。書かないと doc-lint が参照漏れと判定する。
- 終了フックを使わないなら、`.claude/settings.json` の `Stop` と `SubagentStop` から `gate-reuse-check.sh` の登録を削る。残すなら引き続き両方に掛ける。
- `.claude/preflight-exclude` のうち `.claude/scripts/`、`.claude/hooks/` を指す行は削る。その二箇所はもう判定しないので、残すと「判定すべきスクリプトを一つも除外していない」と赤になる。
- 負債表と洗い直しリストはプロジェクト自身の形で作る。

自己検査は 600 から 608 ケースに増えた。任意登録の三つの判断にそれぞれ変異を一つずつ入れ（任意宣言を無視、プロジェクト自身のフックを素通し、理由の長さ判定を外す）、すべて捕まった。

## 0.0.61 — 2026-09-27

**上流は利用者プロジェクトの検証手段を縛らなくなった：未実装一覧のうちプロジェクト固有の手段はプロジェクトが登録し、共有の規則・テンプレート・skill はそれらを名指ししない。規則は判定基準、手順、射程、既定のやり方、参照先だけを書き、説明と論証はすべて削った。**

上流は下流を縛らない：
- `gate.sh` の未実装一覧が持つ共有キーは「最終判定基準」「命名規律（shell）」の二つだけ。プロジェクト固有の検証手段はプロジェクト直下の `.claude/gate-not-implemented.tsv` に登録する：一行一件、タブ区切りで「キー、何が欠けているか、覆われた後も残す注意書き（空でもよい）」。列が足りない、キーか説明が空、共有キーや前の行と重複する、のいずれも赤（ステージ「プロジェクト登録の未実装手段」）。締めの注意書きは登録表の第三列からキーごとに出す。
- `rules/test-discipline.md` から「クラッシュ一貫性はクラッシュ点リプレイでしか検証できない」「機能の正しさはモデル対照テストで担保する」「checker が仕様である」の三節を、`rules/evidence-discipline.md` から「ファイルシステム特有の逆推の穴」を削った。これらは利用者プロジェクトが自分の規則に持つ。
- `skills/crash-test` を削除。`GLOSSARY.md` から「クラッシュ点リプレイ」「モデル対照テスト」の二項を削除。`env.sh` の dmsetup の説明を一般的な言い方にした（必須依存のまま）。
- 規則・テンプレート・skill・スクリプトの対処に残っていた「モデル対照テスト」「クラッシュ点リプレイ」「checker」は「プロジェクトの検査」「プロジェクト自身の装置」に改めた。テンプレート `kb/invariants.md` の列名は「検査の状態」。
- 利用者プロジェクトを名指ししなくなった：`README` の「利用者」節とライセンスの一文、`templates/CLAUDE.project.md` の「ファイルシステム設計に固有の規則」、`verify-before-claiming` の「他のファイルシステム」、`relay-timing-lint.py` のコメントとサンプル名の実験番号。`I18N` から `consumers=` を削り、rules-lint の利用者名の検査は「判定対象なし」になる。

規則の簡潔化：
- 三言語の `CLAUDE.md` に一文を加えた：説明と論証は `rules/` では余計である。
- 16 本の規則から論証、来歴、実測の経緯、重複を一本ずつ削り、判定基準、手順、閾値、射程と例外、既定のやり方、参照先だけを残した。見出しと番号は変えておらず、ほかから参照されるものはすべて残っている。中国語は 2438 行から 1861 行になった。
  その後、独立の照合で新旧を一本ずつ突き合わせ、欠けた判定基準を補い、意味が変わった箇所を戻した（「してよい」が「しなければならない」になった、禁止の条件が落ちた、など）。`code-discipline.md` の表の処置「残す（理由を書き換え）」は「残す」にした。英語・日本語は中国語の変更に沿って一本ずつ直し、出典印を押し直した。

**アップグレードでやること**：
- ローカルステージの `# gate-covers:` で共有キー以外のキー（プロジェクト自身の再生や対照テストの手段など）を使っているなら、先にプロジェクト直下の `.claude/gate-not-implemented.tsv` にそのキーを登録する。登録されていないキーは「一覧に無い項目」と判定される。
- プロジェクトの `.claude/skills/crash-test/SKILL.md` が共有の本文を指すスタブなら、プロジェクト自身の本文にする。`.claude/install-owned` に登録しているなら、その行を削る（install.sh はもうそれを敷かず、登録していると不適合と判定されてバージョン印が更新されない）。

自己検査は 598 から 600 例に増えた。登録表の解析のミューテーション 5 本は、すべて想定した例で赤になった（うち一本は列の切り分けを `IFS=$'\t' read` に戻すもの：連続する二つのタブが一つにまとまり、第二列が空だと第三列が説明として読まれ、その行が赤にならない）。

## 0.0.60 — 2026-09-27

**ゲートのステージは受付条件か実行条件を満たさなければ赤になる（「入力が変わっていない」だけは今回は未実行のまま）。共有ステージは判定する対象がなければ一律に 77 で終わり、一部しか走らなかったステージは走らなかった部分を一つずつまとめに報じる。check.sh の cargo はプロジェクトが登録した前置き（メモリ上限のようなラッパー）を通して走らせられる。規則の規律と文書の規律に、英語と日本語で判定できる項目を加え、英語・日本語の訳文を原文と一本ずつ揃えた。**

ゲートの判定：
- `gate.sh` はステージを起動する前にその条件を判定する。「入力が変わっていない」だけで満たさないものは起動せず「今回は未実行」と記録する。ほかの条件を満たさないものは起動せず、失敗と記録してゲートを赤にし、満たさない条件とその対処を並べる。`--force` は従来どおり：起動して「強制実行済み」と記録し、gate-ok を進めない。
- `rules/preflight-discipline.md`：`run-condition: none` は本当に環境への要求がないスクリプトにだけ書く。ツール・デバイス・権限が要るものは `command` か `check` で書き、スクリプトの中で自分で判定するのに任せない。本リポジトリの `install.sh` もこれに従い `command gawk` にした。
- `inputs-changed` に `tool:<実行ファイル名>` を加えた：`PATH` 上で解決された実パスと `--version` の出力を入力に数え、`PATH` に無いこともひとつの値とする。各行に少なくとも一つのパスを書く。
- 共有ステージは、その回に判定する対象がなければ 77 で終わり、`gate.sh` は合格ではなく「今回は未実行」と記録する：規範のバージョン（SOP リポジトリ自身）、ビルドと単体テスト（プロジェクトに .rs が無い）、バージョン規律（規範本体に触れていない）、規則一覧と各言語の同期（訳本リポジトリ）、ツール層の関門（フックが一つも無い）、Show me test（差分に crates のコードが無い）など。
- ステージが一部しか走らなかったとき、走らなかった部分は `lib.sh` の `report_not_run` で報じ（`lib.sh` を source しないステージは `$GATE_NOT_RUN_FILE` に一行追記し、この変数が無いときは書かない）、`gate.sh` がまとめの「今回は未実行」に集める。報じた回は「前回の成功」として記録せず、報じたローカルステージは `# gate-covers:` のその項目を覆ったことにもならない。
- `gate-lint.sh` の「0 件を走査しても合格ではない」は、スクリプトの最後の成功文を判定するようにした：スクリプトの中で数えた量を含むこと。本当に対象を走査しないスクリプトは、単独の行で `# gate-lint:nocount <理由>` と書き、理由は 8 文字以上。

`scripts/check.sh`：
- 起動する cargo（fmt、clippy、build、test）はどれも、プロジェクトのルートの `.claude/cargo-command-prefix` に登録した前置きを通して走らせる：一行 `<コマンドと引数>  # 理由`、空白で語に切り、引用符は解釈せず、相対パスはプロジェクトのルートから数える。
  ファイルがあるのに使える前置きが一つも読み出せなければ赤にし、ラッパー無しに戻して走らせはしない：ちょうど一行、理由があること、最初の語が見つかること、パスらしい語が存在すること（オプションと代入は数えない）、`<前置き> true` の空走りが成功すること。失敗の出力には終了コードを添え、前置き自身の終了コードは前置き自身の説明で読むと書く。
- 走ったテストバイナリの数とテストの数を報じる。cargo test が 0 で終わったのに一件も走っていなければ赤。
- `gate.sh --staged` のとき、元のリポジトリにこの登録があるのに HEAD と索引に無ければ赤：一時ツリーにはそれが無く、内側の cargo が前置きを通らずに走ってしまう。

ほかのスクリプト：
- `stage-selftest.sh` は `red`、`green` のほかに、サンプルディレクトリの下にある `expect` 付きのほかのサブディレクトリも走らせる（red、green が先、残りは名前順）。`expect` の無いサブディレクトリは誤判定とする。サンプルの無いステージは一つずつ「今回は未実行」と報じる。
- `lib.sh`：`changed_files` はどれか一つの git が失敗したら 1 を返し一行も出さない（呼び出し側は「変更なし」ではなく「判定できない」とする）。まだコミットの無いリポジトリでは、索引に載せたファイルも変更に数える。`rust_source_files` を共通にし、命名規律とビルド・単体テストが同じ範囲を使う。
- `gate.sh`：シンボリックリンクのローカルステージも走らせる。`--staged` が途中で終わったとき（INT、TERM で中断されたときを含む）はそう言う。gate-ok を書き込めなかったときもそう言う。プロジェクトのルートに Cargo.toml が無いとき、「一度もビルドされていない」とするのは、プロジェクトのルートまで遡っても Cargo.toml の無い .rs だけで、すべてが自前の Cargo.toml を持つサブディレクトリにあるなら今回は未実行と記録する。
- `script-modes.sh`：シンボリックリンクは索引上で指している先を判定する。範囲内で判定できないディレクトリは一つずつ「今回は未実行」と報じる。`preflight-lint.py` もシンボリックリンクのステージを判定する。
- `history-ordinal.sh`、`hooks-registered.sh`、`version-discipline.sh`、`link-targets.py`、`env.sh`、`number-name-sync.sh`、`relay-timing-lint.py`、`i18n-sync.sh` と三つのフック：判定できない場合（基準を解決できない、登録を読めない、文書が UTF-8 でない、リポジトリのルートや会話記録が見つからない）はそう言って対処を示し、合格扱いにしない。`env.sh` は git のバージョンを主番号と副番号に分けて比べる。`i18n-sync.sh --update` は訳本リポジトリでは何もしなかったと言って 0 で終わり、`--stamp` は参照リポジトリを指し示す。

英語・日本語での規則の規律と文書の規律：
- `rules-lint.sh` は英語と日本語で、記録の節、論証の節、日付のある行、制止の無いリンク、利用者の名前を判定する。説明的な段落と半文は「ラベル語＋コロン」（`Observed:`、`実測：` の類）だけを認め、接続詞で始まる形と語法の説明はこの二言語では未実装と報じる。中国語には二つ補った：段落冒頭のラベル語が太字（`**为什么**：`）でも認める。段落冒頭のバッククォートの中身（「`**依据**：` 只写指针」のようにフィールド名を挙げているもの）はその段落のラベルとみなさない。
- `doc-lint.sh` は日本語で位置の指示と自己言及（「上記」「前述」「本節」「本文書」のような専用の語）を判定する。時間の指示、履歴の叙述、文体は英語・日本語ではまだ未実装で、位置の指示と自己言及も英語では未実装のまま。
- サンプルの言語はサンプルに固定した：`rules-lint/`（中国語）、`rules-lint-en/`、`rules-lint-ja/`、`doc-lint-ja/` はそれぞれ自分の言語で判定する（`RULES_LINT_LANG`、`DOC_LINT_LANG`。設定すると自ら報じる）。三つの言語リポジトリがすべてのサンプルを走らせ、英語・日本語のリポジトリでもあの 17 件が欠けなくなった。

文章：
- 英語・日本語の訳文を中国語の原文と一本ずつ揃えた：原文がとうに削った実測の事例、論証、履歴を削り、訳し漏れた判定基準を補い、逆向きや広すぎる言い方になっていた箇所を直した（一本ずつの照合で英語の規則 29 か所、日本語の規則 21 か所、ほかのファイルで英語 9 か所、日本語 4 か所。直した後にもう一度全篇を照合し、英語 3 か所、日本語 8 か所を追加で直した）。これらの訳文にはずっと最新の出典印が押されていた——印は「誰かが押した」ことしか記録せず、中身が合っているかは照合するしかない。
- 中国語の原文を六か所直した：`design-doc-discipline.md` の「なぜ」の論証段落を削った。`machine-first.md` の、存在しない節を指す一文を削った。`evidence-discipline.md` の「同じ篇」を `kb-discipline.md` 第 2 条に改めた。`command-safety.md` の途切れた半文を補い、削除済みの実測を指す言い方を削った。`rules-discipline.md` の「プロジェクトが自分でローカルステージを繋ぐ」という古い言い方を直した（`gate.sh` 自身が「規則の規律（プロジェクト固有）」を起動する）。
- `skills/gate/SKILL.md` の「赤くなるサンプルを作る」例を、末尾の履歴節が欠けた kb 文書に替えた：どの言語のリポジトリでも赤くなる。

自己検査のうちゲートを途中で中断する二つの例は、中断されるゲートに専用の TMPDIR を与えるようにした：グループ全体が INT を受けた瞬間に内側が作っていた一時ディレクトリ（作業ツリーの指紋用）は消せず、これまで時々外側のゲートの TMPDIR に漏れて「走り終えて一時ファイルを残していない」を赤にしていた（単独で 10 回連続実行して、修正前 2 回漏れ、修正後 0 回）。

**アップグレードでやること**：
- ゲートのステージの前提（ツール、デバイス、権限）はファイル冒頭の `run-condition`（`command` か `check`）に書く。`none` と書いてステージの中で自分で判定するのはやめる。条件を満たさなければゲートは赤になる。
- cargo にメモリ上限のようなラッパーを掛けるなら、プロジェクトのルートに `.claude/cargo-command-prefix` を作ってコミットする：`gate.sh --staged` は HEAD と索引の中にそれが見える必要がある。
- プロジェクトのローカルステージは、その回に判定する対象が無ければ 77 で終わる。一部しか走らなかったものは、走らなかった部分を `$GATE_NOT_RUN_FILE` に報じる（`${GATE_NOT_RUN_FILE:+…}` のようなガード付きの形で書く）か、`report_not_run` を呼ぶ。
- 対象を一括で走査するローカルステージは、最後の成功文に数えた量を含める。対象を走査しないものは単独の行で `# gate-lint:nocount <理由>` と書く。
- ローカルステージのサンプルディレクトリでは、`red`、`green` 以外のサブディレクトリも走り、どれにも `expect` が要る。

自己検査は 496 から 598 例に増えた。ミューテーションは 59 本（cargo の前置き 5、ゲートの判定と英語・日本語の語彙リスト 18、もう一方の変更群 20、レビューと下流での事前実行から直したもの 16）で、すべて想定した例で赤になった。
敵対的なレビューを一回行い、13 か所が当たった（一部しか走らなかったローカルステージを覆ったとみなしていた、シンボリックリンクのステージの実行ビットを誤判定し条件も判定していなかった、前置きの中の代入をパスとみなしていた、コミットの無いリポジトリで索引上のコードを取りこぼした、`--staged` が中断されたとき終了コードと知らせを飲み込んでいた、gate-lint のカウンタの認識の誤判定いくつか、など）。どれも直し、それぞれを見張る例を加えた。

## 0.0.59 — 2026-09-26

**すべてのスクリプトは冒頭に、いつ呼ぶべきか・いつ呼んではならないかを書き、仕事を始める前にそれを判定する：条件を満たさなければ実行を拒否し（終了コード 78）、`--force` を付けたときだけそのまま走らせ、その回は強制実行として記録する。ゲートのステージは起動前に gate.sh が判定し、満たさなければ起動しない。**

新しい規則：
- `rules/preflight-discipline.md`「受付条件と実行条件」：ファイル冒頭に `admission:`（いつ呼ぶべきか：今回呼ぶ意味があるか）と `run-condition:`（いつ呼んではならないか：環境が持ちこたえるか）を、それぞれ少なくとも一行書く。何行か書いたらすべて満たす必要がある。
  書き方は `always <理由>`、`inputs-changed <パス…> [env:<変数名>…] [arguments]`、`check <コマンド> :: <対処>`、`none <理由>`、`command <実行ファイル名…>`、`single-instance`。
  実験の受付条件は `inputs-changed` とし、コード・決定・事前登録を登録する。前回の成功以来どれも変わっていなければ、再実行は拒否される。`inputs-changed` を何行書いても一つの入力にまとめる。
- 対象はすべてのスクリプト：本パッケージの `install.sh`、`scripts/`（フックを含む）、プロジェクトの `.claude/gate.d/`、`.claude/scripts/`、`.claude/hooks/`、そしてプロジェクトが `.claude/preflight-dirs` に登録した実験ディレクトリ（.sh、.py、.rs をすべて判定する）。
  ライブラリとサンプルは除外表に一つずつ登録する（本パッケージは `PACKAGE_EXCLUDED`、プロジェクトは `.claude/preflight-exclude`）。共有スクリプトを exec するだけのラッパーは別に判定しない。
- 三言語の `CLAUDE.md` とプロジェクトのテンプレート `templates/CLAUDE.project.md` がこの規則を参照する。用語集に「受付条件」「実行条件」「強制実行」を加えた。

新しいスクリプト：
- `scripts/preflight.py`：宣言を解析し、判定し、前回の成功時の入力の指紋を記録する（リポジトリの共通 git ディレクトリの `sop-preflight/` の下）。これを行うのはここ一か所だけ。
  記録するのは開始時に判定した指紋である。終了時に計算し直して一致しない（走っている間に入力が変えられた）回、強制実行の回、失敗した回は記録しない。
  条件を判定するサブプロセスは呼び出し側の標準入力を読まず（フックの JSON や git が pre-push に渡す ref はそこにある）、git フックが残す `GIT_*` 変数も引き継がない。git がなければ「git リポジトリの外」として判定を続け、落ちない。
- `scripts/preflight.sh`：shell 側の `preflight` と `preflight_record_success`。関数を定義するだけで、shell のオプションは変えない。lib.sh がこれを source する。
  フックと pre-push は直接これを source するので、条件の判定のために set -e と gawk の二つの依存が増えることはない。冒頭に写す一行：`preflight "${BASH_SOURCE[0]}" "$@"; set -- ${PREFLIGHT_ARGUMENTS[@]+"${PREFLIGHT_ARGUMENTS[@]}"}`。
  スクリプトのパスと preflight.py のパスは先に絶対パスにするので、あとで別の場所に cd しても指紋を記録できる。python3 がなければ判定できないので拒否し（78）、`--force` ならそのまま走らせる。
- `scripts/preflight-lint.py`、新しいゲートステージ「受付条件と実行条件」（`准入与运行条件`）：二種類の宣言がそろっているか、書き方を認識できるか、コードより前にあるか、`inputs-changed` のパスが存在するか、
  冒頭で `preflight` を先に呼んでいるか（shell はその前に lib.sh か preflight.sh を source しており、set のオプション / source / 行全体が代入の行しかないか。python は `__main__` の最初の文で、
  その前のトップレベルの文が引数や標準入力を読んだり、サブプロセスを起こしたり、ファイルを開いたりしないか。Rust は `fn main` の最初の文か）、`inputs-changed` を書いたものが `preflight_record_success` を呼んでいるか、表が実在するものを指しているか。ラッパーと認めるのは install.sh が敷く数行だけ。

`gate.sh`：
- `--force` を受け付ける。各ステージを起動する前にその条件を判定し、満たさなければ起動せず、まとめに「今回は未実行」として満たさない条件を並べる。
- `gate.sh --force` は条件を満たさないステージに `--force` を渡す。そうして走ったステージは「強制実行済み」と記録し、合格とは記録せず、未実装リストの項目を覆ったことにもしない。
- 起動するかどうかはゲートの判定だけで決める：起動した後に 78 で終わったステージ（呼んだスクリプトが拒否して伝わってきた 78 も同じ）は失敗と記録する。
- ステージが一つでも強制実行されたか、「入力が変わっていない」以外の理由で起動されなかったなら、今回は gate-ok を進めず、最後の一文も「すべて合格」とは言わない。終了コードは失敗したステージがあるかだけを表す。
- プロジェクトに `.claude/preflight-dirs` がなければ、まとめで実験スクリプトの類を「今回は未検査」とする。

本リポジトリ自身にも適用した：`scripts/` の 28 本のスクリプト、4 つのフック、`install.sh` がすべて条件を書き、冒頭で先に判定する。`env.sh` は python3 も検査する。
`selftest.sh` の受付条件は `inputs-changed ./ ../I18N ../install.sh ../VERSION ../templates ../agents ../skills`：これらが前回の合格以来変わっていなければ、ゲートでは「判別力」（`门禁判别力`）を「今回は未実行」とし、再実行しない。
`stage-selftest.sh` は、条件を書いたローカルステージにサンプルを流すとき `--force` を付ける：サンプルは判定が正しいかだけを見るので、「入力が変わっていない」で止められてはならず、その回を成功としても記録しない。

**アップグレードでやること**：
- すべてのゲートステージ、プロジェクトのスクリプト、フック、実験を `rules/preflight-discipline.md` に照らして自己点検する：冒頭に二種類の条件を書き、先に `preflight` を呼ぶ。実験は `inputs-changed` を書き、成功したら指紋を記録する。
- `.claude/preflight-dirs` を作って実験ディレクトリを登録する（実験がなくても作り、一行のコメントを書く）。ライブラリ、サンプル、まだ直していないスクリプトは理由を添えて `.claude/preflight-exclude` に一つずつ登録し、一つ直すたびに一行消す。
- プロジェクトの `CLAUDE.md` に `@.claude/singlefs-ai-sop/rules/preflight-discipline.md` を一行加える（ないと文書規律のステージが赤になる）。
- 成果物を書く実験は `PREFLIGHT_FORCED` を成果物に書き込む。強制実行の成果物を引用するときはそのことを明記する。Rust 実験の `preflight` 関数はプロジェクトが自分で書く。契約は規則の「冒頭でまず判定する」の節にある。

自己検査は 438 から 496 例に増えた。ミューテーションは 38 本（gate.sh 9、preflight.py 10、preflight.sh 5、preflight-lint.py 13、stage-selftest.sh 1）で、すべて自己検査を赤にした。37 本は狙った例で赤になり、残る 1 本（強制実行の回を記録しない守り）は「--force でそのまま走らせる」例で赤になった。振る舞いは指紋の受け渡しでも守られており、違いは案内文にしか出ないため。
敵対的な再確認を一回行い、11 か所が当たった（走っている間に変えられた入力が検査済みとして記録される、`inputs-changed` の最後の一行しか効かない、起動後に伝わってきた 78 を「起動しなかった」とみなす、cd の後で指紋を記録できない、git がないと落ちる、など）。どれも直し、それぞれを見張る例を加えた。


## 0.0.58 — 2026-09-26

**サブ agent は返す前に自分で作ったビルドディレクトリとリポジトリの複製を消し、フックが止める。テスト装置は自分で作ったイメージを消し、ゲート段階「走り終えて一時ファイルを残していない」が判定する。master への push は、先にすべて検証し終えてからリモートにつなぐ。**

新しい規則：
- `rules/session-wrapup.md` 第 5 項「サブ agent は返す前に、自分で作ったビルドディレクトリとリポジトリの複製を消す」：今回自分で作ったビルドディレクトリ（`target`、`CARGO_TARGET_DIR`、`CACHEDIR.TAG` を持つキャッシュ）とリポジトリの複製（clone、コピーしたリポジトリ、git worktree）を消す。
  報告、コミットする成果物、メイン agent が確かめる再実行の材料、他人が作ったもの、プロジェクトルートの中のものは消さない。消す前に `du -sh` し、何を消したか・それぞれの大きさを一行書く。消さなかったものは一つずつ「削除していない <フルパス>：<理由>」と書く。
- `rules/command-safety.md`「テストイメージは必ず一時ディレクトリに置く」：イメージを作った装置はテストが終わるときに自分で消し（Drop ガード、`trap … EXIT`）、現場を残すのは明示的なスイッチで有効にする。
  実行をまたいで再利用するキャッシュは `$TMPDIR` ではなく `${GATE_CROSS_RUN_TMPDIR:-${TMPDIR:-/tmp}}` に置く。
- `rules/sop-first.md` 第 6 項：特定のツールでだけ発火させるフックは `hook-events` を `<イベント>:<ツール名>` と書き、そのツールに一致する matcher に登録する。

新しいスクリプト：
- `scripts/claude-hooks/handback-scratch-check.sh`（返却ツール `SubagentHandback` の PreToolUse と `SubagentStop` に掛ける）、判定は `scripts/handback-scratch.py`：
  持ち主は時間窓で決める——一時ディレクトリの中にあり、このサブ agent 自身のいずれかのツール呼び出しがまだ終わっていない間に作られ（statx の作成時刻。バックグラウンドのコマンドは完了通知まで窓を延ばす）、その呼び出しで触れられたビルドディレクトリ、worktree、リポジトリの複製が、
  返すときにまだ残っていて報告にその一行が無ければ、返却を止め、一覧と消し方（worktree は `git worktree remove --force`）を渡す。
  共有ディレクトリ（一時ディレクトリの根、`claude-<uid>`、セッションと scratchpad の階層）とプロジェクトルートの中のものは判定しない。会話記録が読めなければ「判定できない」と言い、きれいなものとして通さない。
- `scripts/session-transcript.py`：Claude Code の会話記録を読むのはここ一か所だけ。`gate-overlap.py` と新しい判定が共有する。
- `scripts/claude-hook-lib.sh`：フックが入力から項目を取り出すのはここ一か所だけ。`gate-reuse-check.sh` はこれを呼ぶように変えた。

`gate.sh`：
- 実行のたびに各段階へその実行専用の `TMPDIR`（`gate-run.XXXXXX`）を渡す。実行をまたぐキャッシュは `GATE_CROSS_RUN_TMPDIR` を使い、入れ子で走らせたときは外側のものを引き継ぐ。
- 新しい締めの段階「走り終えて一時ファイルを残していない」（`跑完没留下临时文件`）：ほかの段階がすべて緑なのに何か残っていれば、赤にして名前と大きさを並べ、終了時に消す。
  どれかの段階が赤なら、この項目は今回判定せずと記録し、ディレクトリを丸ごと残して現場を見られるようにする（`.kept-by-gate` の目印を書く）。プロジェクトルートごとに最新の 3 つだけ残し、古いものが消せなければ警告するだけでゲートは止めない。

`hooks-registered.sh`（「ツール層の関門」）：`hook-events` の `<イベント>:<ツール名>` を読み、そのツールに一致する matcher に登録されているかを確かめる。`gate-overlap.py` も発火点を比べるときに matcher を見る。

push（別のセッションが作業ツリーに残していた変更を取り込む）：
- `scripts/push-all.sh` が master を push する唯一の入口：まず全言語リポジトリを検証し（master にいる、作業ツリーがきれい、VERSION が同じ、ゲートが全部緑）、検証し終えてからリモートにつなぎ、検証したそのコミットを一つずつ push する。検証の後にどれかのリポジトリの HEAD が変わっていれば、一つも push しない。
- `scripts/githooks/pre-push` は止めるだけで検証しない：master への直接の `git push` はその場で拒み、push-all.sh を指し示す。ほかの ref はこれまでどおり通す。
  以前はフックの中で検証していた：`git push` は先にリモートにつないでからフックを走らせ、三リポジトリのゲートには十数分かかる。その間に SSH 接続がアイドルで切られ、0.0.57 の push では zh が上がらなかった。
- 三言語の `CLAUDE.md` の push の段落もこれに合わせた。

このリポジトリ自身にも効く：三言語リポジトリの `.claude/settings.json` に新しいフックを二か所登録した。

**アップグレードでやること**：
- `.claude/settings.json` に `handback-scratch-check.sh` を二か所登録する：`PreToolUse`（matcher `SubagentHandback`）と `SubagentStop`。書き方はそのファイルの冒頭にある。一つでも欠ければ「ツール層の関門」が赤になる。
- 実行をまたいで再利用するキャッシュ（ミューテーションテスト用のビルドディレクトリ、ダウンロードや変換のキャッシュの類）は `${GATE_CROSS_RUN_TMPDIR:-${TMPDIR:-/tmp}}` に移す。`$TMPDIR` に残したものは「走り終えて一時ファイルを残していない」が赤にして消す。
- 段階、自己検査、テスト装置が作った一時ディレクトリとイメージは、走り終えたときに作った側が消す。

自己検査は 427 から 438 ケースに増えた。返却フックは 55 通りの状況の自己検査を持ち、gate-reuse-check の 13 通りも引き続き通る。
ミューテーション：`gate.sh` と `hooks-registered.sh` に 14 本、返却フックの判定と会話記録ライブラリに 47 本を入れ、すべて捕まった。
敵対的な見直しを三回走らせ、当たったものはすべて直した。実際のサブ agent の会話記録 60 本で空回しし、4 本を止めた。一本ずつ確かめ、どれも止めるべきものだった。

## 0.0.57 — 2026-09-25

**ゲートやフックを足す前に、既存のものを探す：agent の作業終了時に終了フックが止めて自己点検させ、コミット前にゲート段階「ゲート重複検査」がもう一度判定する。**

新しい規則（`rules/sop-first.md`「ゲートやフックを足す前に、既存のものを探す」）：
- 同じ事柄を扱う既存のものがあれば追記し、同じ対象を判定する二つは統合し、共有する処理はライブラリに抜き出す。
  どうしても独立させるなら、新しいファイルに比べたものごとに `# gate-similar: <既存のもの> <統合しない理由>` を書く。
- 新しいフックは冒頭の `# hook-events:` に、掛けるイベントをすべて並べる。

新しいスクリプト：
- `scripts/claude-hooks/gate-reuse-check.sh`（終了フック、`Stop` と `SubagentStop` に掛ける）：メイン agent やサブ agent が作業を終えるとき、
  そのセッションが始まってから自分で書いたゲートとフックだけを見る。宣言がない、同じトリガーか字面のよく似た既存のものを名指ししていない、
  既存のものを一節まるごと写している、のどれかで終了を止める。同じ判定結果で止めるのは続きの作業の中で一度だけ、結果が変われば再び止める。
- `scripts/gate-overlap.py`（ゲート段階「ゲート重複検査」、`门禁查重`）：判定はすべてここにあり、終了フックもこれを呼ぶ。既存分は掘り返さず、
  足したものと変えたものだけを判定する。「一節まるごと」は、空行・コメント・短い行を除き空白を詰めたあとで連続 8 行が同じこと。
  `--list` は既存のゲートとフック、それぞれのトリガーを一覧にする。
- `scripts/hook-registrations.py`：settings.json からフックを読み、登録コマンドがどのフックを指すかを決める唯一の場所。`hooks-registered.sh` と `gate-overlap.py` が共用する。
  `hooks-registered.sh` はこれまで部分文字列で照合しており、`guard.sh` が `old-guard.sh` の登録で登録済みと見なされていた。

`hooks-registered.sh`（「ツール層の関門」、`工具层的闸`）：
- フックが冒頭に `# hook-events:` を書いていれば、並べたイベントごとにそれを指す登録が要る。Stop にだけ掛けて SubagentStop に掛けないと、サブ agent ではこの関門がない。
- 未登録のフックは掛けるべきイベントとともに報告する。取り込んだ写しのフックには「登録する」という出口だけを示し、「消す」は示さない。
  settings.json が読めないときは、ファイル自体が壊れていると伝える。

遡及点検：0.0.56 で上流へ引き取った七つの段階はこの版の diff の窓に入るので、それぞれに `gate-similar` を書いた。
まだ共通化していない重複が二つあり、そのまま書いた：`.claude/doc-lint-exclude` を読む関数が三つあり食い違っていること、登録見出しの解析が doc-lint と別々に書かれていること。

パッケージ自身にも効かせる：三つの言語リポジトリそれぞれに `.claude/settings.json` を置き、パッケージの二つのフックを登録した。

**アップグレード時の作業**：利用者プロジェクトは `.claude/settings.json` の `Stop` と `SubagentStop` に `gate-reuse-check.sh` をそれぞれ一度ずつ登録する（書き方はその冒頭にある）。
登録するまで「ツール層の関門」は赤になる。

同じ版に取り込んだ、別のセッションの修正：
- `gate.sh --staged` は緑のとき、この回は gate-ok を前に進めなかったこと、進めるにはどうするかを伝える。
- `script-modes.sh` は各ディレクトリをそれ自身のリポジトリのルートで解決する。`--staged` ではプロジェクトが一時 worktree に、写しが本物のリポジトリにあり、
  一方のルートから他方の `ls-files` を走らせると「一つも見つからない」と報告していた。
- `stage-selftest.sh` は段階ディレクトリを絶対パスにし、サンプルでは `GATE_DIFF_BASE` を消す。

自己テストは 395 件から 427 件に増えた。終了フックは 13 通りの自己テストを持つ。試した 21 の変異はすべて捕まった。

## 0.0.56 — 2026-09-21

**利用者の名前をスクリプトのコメントからも消した。利用者プロジェクトのローカル検査を十二本、上流へ引き取った。0.0.55 の「定義より先に呼ぶ」で下流のゲートが途中で切れていたのを修正。**

退行の修正（`scripts/gate.sh`）：
- 0.0.55 で足した「agent 定義の規律」段階が、数十行あとで定義される `run_rules_lint` を呼んでいた。
  SOP リポジトリ自身に `.claude/agents/` が無いのでその `if` には一度も入らず、三つのゲートは緑のまま、
  agent 定義を持つプロジェクトではその行で全体が止まっていた——121 項目だけ走り、集計行は出ず、
  以降の段階は一つも走らない。その段階はそもそも重複だったので削除し、
  「規則の規律（プロジェクト固有）」を `.claude/agents/` だけがある場合にも走るようにした。
- **終了時の検査を追加**：集計行を必ず出す。途中で終了したら stderr に「ゲートが最後まで走らずに終了した」と明記し、
  元の終了コードを返す。従来は「走らなかった」と「走って通った」が出力上まったく同じだった。

名前を消す（`rules/rules-discipline.md` 第 8 条の徹底）：
- スクリプトのコメント 28 箇所、ゲートのサンプル 4 箇所、`README.md`、`install.sh`、`templates/` を
  誰も名指さない書き方に変更。**コード中**の唯一の箇所として git ref `refs/singlefs/gate-ok` を
  `refs/sop/gate-ok` に改名。

上流へ引き取ったローカル段階、このバージョンで十二本：
- `doc-lint.sh`：歴史語調のパターン 12 条（理由は各条で別、サンプルが一条ずつ見張る）。
- `shell-lint.sh` に **S7**：pipefail 下で早期終了する `grep -q` で終わるパイプは、命中を非命中と読む。
  上流の `lib.sh` 自身に二箇所あり、両方直した。
- 新規 `script-modes.sh`：**上流自身の三本の `.sh` が索引で実行ビットを落としていた**のを検出・修正。
- 新規 `stage-selftest.sh`、`link-targets.py`、`history-ordinal.sh`、`hooks-registered.sh`、
  `relay-timing-lint.py`、`number-name-sync.sh`。
- `rules-lint.sh` に語彙一つ、`gate.sh` に `run_stage_may_skip`（終了コード 77 =「今回は走らず」）。
- 下流の対応する 10 段階と 2 本のライブラリは削除。判定は一つも失われていない——すべて利用者プロジェクトで実測した。

自己検査は 373 件から 395 件に増えた。

## 0.0.55 — 2026-09-21

**0.0.54 で参照検査を規範テキストへ広げたとき、作業対象まで一緒に判定してしまった。あわせて singlefs の時間指代検査を上流へ引き取る。**

規則（`rules/`）：
- `kb-discipline.md` 第 1 条に**時間の指代**を追加：「本轮」「这一轮」「上一轮」「前一轮」「上轮」を禁じ、
  錨を書く（日付に「あの回」を付ける、あるいはその実験の番号）。ゲートの判定はその行、または直近の見出しに日付があるか。
  三つは検査しない：「下一轮」は総称、「本次」「上次」「这次」は技術的対象に付く、履歴節は日付見出しの下にある。
- 第 1 条の「上方」「下方」を「対象外」から**「见」の付く二形だけ検査**に変更。裸の「下一节」も追加し、
  「上一节」と対称に絞った（「下一节点」「下一节拍」を除く）。
- `rules-discipline.md` 第 7 条に、規範テキストと kb の判定の違いを明記：自己参照は文書構造を指す語だけを判定し、
  領域の対象語（「この実験」「この決定」）は判定しない。時間の指代も判定しない。
- `rules-discipline.md` に第 8 条「本文に特定の利用者のものを書かない」を追加：本文に、それを使う
  プロジェクトの名前・パス・ファイル名を書いてはならず、その決定番号や実験番号を例に使うのも禁じる。
  利用者の一覧は `I18N` の `consumers=` に登録する。三言語をこの条で引き直した：名指しの 3 箇所を書き換え、
  下流の番号を例にしていた 5 箇所を「番号（短い名前）」の形に替え、skill の description の名前を「本プロジェクト」にした。

スクリプト（`scripts/`）：
- `doc-lint.sh` の自己参照語彙を二系統に分けた。0.0.54 は kb 用をそのまま規範テキストに当て、
  singlefs の `.claude/agents/` と `.claude/rules/` で 5 箇所を誤判定した。
- 文脈依存の参照に二形を追加：「见上方」「见下方」と裸の「下一节」。
  どちらも singlefs のローカル段階 `20-kb-shape.sh` だけが判定しており、上流は漏らしていた。
- **時間指代の検査を上流へ引き取った**：singlefs のローカル段階 `.claude/gate.d/25-kb-deictic.sh` が出自で、
  判定は一般的（文書の書き方を律するもので、ファイルシステムに依存しない）なので `doc-lint.sh` の D 段へ移し、
  `kb/*.md` だけを対象とする。「样本轮」のような複合語は左境界で除外した。
- `rules-lint.sh` に第八の判定を追加：規則本文に利用者プロジェクトの名前が出たら赤。一覧は**走査対象の
  リポジトリ**の `I18N`（`consumers=`）から読み、本パッケージ名（`family=`）は先に丸ごと取り除く——
  上流のスクリプトが下流の名前を固定で持たないためである。プロジェクト直下に `I18N` は無いので、
  プロジェクトが自分の規則を走査するときは判定対象が無く、成功行にそう書く。
  サンプル `rules-lint/consumer`（赤）と `consumerok`（緑）を追加。
- サンプル `doc-lint/kbround`（赤）と `kbroundok`（緑）を追加。`selfok` サンプルの一行に日付の錨を足した。

赤くなることの確かめ方：singlefs の 443 ファイルで走らせ、参照系の赤はすべて消え、誤判定は零。
時間指代は同じ kb 群で前身のスクリプトと突き合わせた。自己検査 371 件すべて一致。

## 0.0.54 — 2026-09-21

**証拠の凍結はこの回の中だけ。リポジトリ全体に行き渡らなかった変更は、外した一つひとつを登録する。規範テキストの本文で位置を指さない。**

規則（`rules/`）：
- `evidence-discipline.md`「そのまま保存した証拠を後から書き換えない」の下に三段を追加。凍結が効くのは
  この回の中だけで、この回をコミットした後は次のコミットが前回の残した分を消す。今回の分は残り、今回の
  検証は従来どおりできる。消えた分を見たければバージョン履歴を辿る。古い証拠は参考であって根拠ではない：
  以前の結論に疑いが出たら古い証拠を漁らずに検証し直し、覆すならプロジェクトの推論規律で一巡し直す。
  本文が産物と合っているかの検査は**この変更**を基準に見る。リポジトリ全体を基準には見ない。
- `show-me-test.md` に一節を追加「一度の変更がリポジトリ全体に行き渡らないとき、外した一つひとつを登録する」：
  規範・操作・変更が一部のファイルにしか及ばないとき、及ばなかった分を除外表に一行ずつ、`#` の後ろに
  理由を書いて登録する。**除外表が無いということはリポジトリ全体を変えるという意味である。** 判定基準は
  「この一文が偽になるか、どこかの門が効かなくなるか」。存在しないパスを指す除外は赤、
  表そのものは一つのコマンドで読めること。
- `rules-discipline.md` に第 7 条を追加「本文で位置を指さない、自分自身も指さない」：射程は `rules/*.md`、
  `CLAUDE.md`、`agents/*.md`、`skills/*/SKILL.md`。判定は `kb/*.md` と同じもので、語ごとの射程は
  `kb-discipline.md` 第 1 条による。位置は名前で書く——節はその見出し、表はそれが判定していること、
  他所の事実はそれが住んでいるファイルへのリンク。`<!-- doc-lint:rule-definition -->` の札を付けた
  規則ファイルでは、バッククォートと「」の中の例だけが免除され、本文はそのまま判定される。
- `show-me-test.md` の結びを「ゲートの品質がこのプロジェクトの上限である」から
  「ゲートの品質が、このプロジェクトの下限の高さを決める」に変更。同じファイルの推論 3 が
  **ゲートは下限であって上限ではない**と書いており、結びが同じ語で別の量を指していた。
- 三言語の規則を第 7 条で引き直した：`CLAUDE.md`、`command-safety.md`、`engineering-philosophy.md`、
  `evidence-discipline.md`、`kb-discipline.md`、`machine-first.md`、`show-me-test.md`、`sop-first.md`、
  `writing-discipline.md`、`skills/gate/SKILL.md` の「前節」「下の表」「一文目」「同上」を名前に置き換えた。
  ゲートの語彙が届かない形（「二文目」「上の節」「この表」「本ファイル」）は人手で直した。

スクリプト（`scripts/`）：
- `naming-lint.sh` の略語表から `sb superblock` を削除。略語は対応する概念のために設けるものなので、
  概念が無くなれば行ごと消す。別の正式名称へ指し替えたりはしない。
- `doc-lint.sh` の参照検査（文脈依存の参照、自己参照）の射程を `kb/*.md` から規範テキストへ拡大：
  `rules/*.md`、`CLAUDE.md`、`agents/*.md`、`skills/*/SKILL.md`。走査する本文は例を抜いたものに変え、
  それらの語を列挙している表が自分自身を判定しないようにした。失敗メッセージは「kb 正文」と
  「規範正文」を分ける。サンプルを追加：`fixtures/doc-lint/rulesref`（赤——`rules/` と `CLAUDE.md` の
  位置参照 6 箇所をすべて報告すること）と `rulesrefok`（緑——札付きの規則ファイルでは
  バッククォートと「」の中の例を判定しない）。

三言語の一致（`I18N`）：
- 日本語版 `show-me-test.md` に、中英にあって欠けていた一段を戻した（根拠は誰に対しても同じ物差しであり、
  提出する側が自分で先に測れる）。
- 英語版と日本語版の `CLAUDE.md` の接続表に agents の行を追加した。中国語版にしか無かった。

## 0.0.53 — 2026-09-20

**規則ファイルはやり方だけを書く：第四の文書鉄則を立て、落ちる検査を立て、三言語の規則から履歴と理由を取り除く。**

規則（`rules/`）：
- `rules-discipline.md` を新設。`rules/*.md` とプロジェクトの `.claude/rules/*.md` を対象とする。本文に書くのは四つだけ（どうやるか、何をして何をしないか、迷ったときの既定、どの規則がどこにあるか）。判定基準は残し論証は出す。本文から出した実測・論証・決定の記述はそのまま消し、新しい置き場を作らない——共有規則の履歴は従来どおり `CHANGELOG.md` に一版一節で記す。履歴へのリンクには制止の一句「由来を辿る用でなければ読むな」を一字も省かずに添える。規則ファイルに履歴の節は置かない。
- `writing-discipline.md` の三種文書の表、第三行の指し先を新規則に変更。`design-doc-discipline.md` の「`CLAUDE.md` と `rules/*.md` は履歴の節を置かない」の権威記録を新規則へ移した。
- 規則 14 本、`CLAUDE.md`、`agents/INDEX.md`、`skills/crash-test`、`skills/decide` を新規則で引き直した：実測、論証の節、決定の日付、門の判別力の経緯を本文から消し、やり方だけを残した。章立ては三言語でファイルごとに揃えた。

門（`scripts/`、三リポジトリで同一）：
- `rules-lint.sh` を新設。七条を判定する——記録の節、論証の節、日付の入った行、説明的な段落と半文、語彙的な説明、制止のない履歴リンク。免除は四種：「」の中の日付、バッククォート内のしきい値日付、表の行（後三条を判定しない）、除外リストに登録したファイル。判定の語彙は中国語なので、他の言語のリポジトリでは黙って通さず未実装（終了コード 77）と報告する。
- `gate.sh` に二段階：「規則の鉄則」はこのパッケージの `rules/` を、「規則の鉄則（プロジェクト固有）」はプロジェクトの `.claude/rules/` を走査する。どちらも `CLAUDE.md`、`agents/*.md`、`skills/*/SKILL.md` を併せて走査する——規則と同じく、そのとおりに実行される文書だからである。プロジェクト側が `.claude/gate.d/` に自前の段階を置く必要はない。
- `selftest.sh`：rules-lint の判別力標本 15 件（赤の標本はそれぞれ一箇所だけ違反し、緑の標本は四種の免除の境界に立つ）を追加。新段階に合わせて `gate.sh` のスタブと want も更新した。

## 0.0.52 — 2026-09-19

**パターンでプロセスを探すことの禁止を、セッションで手入力するコマンドにも広げる；プロセス番号で同じことをする `scripts/proc.py` を追加；一つのスクリプトの中の検査項目は並行にできるなら並行にし、「引数のない `wait` が失敗を飲み込む」を赤くなる検査にする；shell-lint の S1 の偽陽性を二つ直す。**

ゲート（`scripts/`、三リポジトリで同一）：
- `pkill -f` / `killall` / `pgrep -f` の判定基準を shell-lint から `lib.sh`（`PATTERN_KILL_RE`、`PATTERN_PGREP_RE`）へ移し、定義を一か所にした。展開すると元の S2、S3 とバイト単位で同じ。
- Claude Code の PreToolUse フック `scripts/claude-hooks/pattern-process-guard.sh` を追加：同じ判定基準でセッション中に手入力されたコマンドを判定し、コマンド位置だけを見る。シェル以外のコマンドに渡す heredoc の本文は判定せず、シェルに渡す heredoc と `-c`・`<<<` の文字列は判定する。該当すれば終了コード 2 で、プロセス番号を使う書き方を示す。サンプル 19 個（`fixtures/pattern-process-guard/`）、それぞれ狙いを定めた壊し方で判定が反転することを確かめた。届かない形はファイル冒頭に書いた：コマンド位置の表にない前置き（`timeout 5 …`、`nohup …`、`ssh host '…'`）は見逃し、引用符の中でたまたま `( | ; !` の後に来るものは誤って拒否する。
- `scripts/proc.py` を追加：`find`（実行ファイル名で完全一致、コマンドを出した側のプロセスは列挙しない）、`wait`（プロセス番号で待つ、タイムアウト必須）、`stop`（TERM のあと KILL、自分と祖先は拒否）、`--selftest` と三つの破壊スイッチ付き。selftest に四例追加。自己検査の sleep の引数にプロセス番号を含めた：固定の数だと、三つの言語リポジトリで selftest を並行に走らせたとき互いのプロセスが見えてしまった。
- shell-lint の S1（サブシェル内の代入は親に伝わらない）の偽陽性を二つ直した。定義と閉じ括弧が一行にある関数では、下へ閉じ括弧を探して次の関数の行頭の `}` を拾い、その間のトップレベルの代入を本体とみなしていた（singlefs の研究スクリプトの偽陽性 14 件はすべてこの形）；今はその一行で判定する。別の関数本体の中でインデントされた直接呼び出しを認識できなかった；行頭のインデントもコマンド位置とみなすようにした。サンプル onelinefunc（緑）、onelinebody（赤）、indentcall（緑）。
- shell-lint に S6 を追加：コマンド位置にある引数のない `wait` を赤にする。その終了コードは常に 0 で、並行に走らせた検査項目が何件赤くなっても親プロセスには見えない——並行にしたあと二度と赤くなれないゲートは、直列で遅いゲートよりずっと危険である。終了コードを本当に別の場所で回収しているなら、その行に `# shell-lint:exit-collected <どう回収しているか>` と書けば通る。理由の省略は許されない（標記だけで理由の無いものは別の赤として判定する）。サンプルは parallelwait（赤、二つの形を一つずつ）と、good に足した標記付きの正しい並行の書き方（緑）。三つの変異がそれぞれ狙った一箇所を反転させる。
- selftest の六群のサンプル用例（doc-lint、gate-lint、shell-lint、pattern-process-guard、changelog-lint、naming-lint）を並行に走らせるようにした：配るときに各項目が終了コードを自分の `.rc` ファイルへ書き、回収は配った順に一つずつ判定する。判定は一切並行にしない。配った数だけ回収されねばならず、`.rc` が無ければ赤になる。並行の前後で 350 件の判定は一件ごとに同一、この段は 24.8 秒 → 21.4 秒、CPU 66% → 105%。これを書いている最中に一度踏んだ：サブシェルの中でも `set -e` が効いており、サンプルが赤くなるとその行で抜けて `.rc` を一字も書かず、119 件が揃って終了コードのファイルを欠いた——終了コードを `if` の中で取るようにして直った。
- doc-lint の古風な言い回しの語表から偽陽性を一つ除いた：`是故` が普通の語「是故意的」（わざと）に当たっていたので `是故[^意]` に改めた。サンプル stylefalse がこの除外と他の二つを守る。
- selftest のケース 323 → 351。

規則：
- command-safety：「`pkill -f` / `killall` は一律禁止」の節に `proc.py stop`・`find`・`wait` の書き方を追加。「手入力のコマンド行には届かない」を、フックが実行前に拒否し、プロジェクトは `.claude/settings.json` に一度登録する（登録例を示す）、登録していないセッションではこの一文だけが頼り、に改めた。
- command-safety に二節を追加：「一つのスクリプトの中の検査項目は、並行にできるなら並行にする」（判定基準、並行にしない三つの状況、並行度は `nproc` から取ること。ゲートが遅くなれば誰も手元で走らせなくなり、`sop-first.md` の求める「手元で走り、リモートと同じ判定を出す」がその場で失われる）と「並行が失敗を飲み込んではならない」（四つの書き方が終了コードを回収できるかどうかの実測表、出力を直接 stdout へ書かないこと、配った数だけ回収すること、並行にしたあとは赤くなれることを証明し直すこと）。冒頭の「五条の赤くなる検査」を六条に改めた。

## 0.0.51 — 2026-09-19

**kb の参照検査に裸の方位形を加えた。2026-09-17、09-18 に singlefs で実測した教訓をいくつか規則に入れた。現状の文には例外なく日付を付けない。**

ゲート（`scripts/`、三リポジトリで同一）：
- doc-lint の文脈依存の参照に、「見」を伴わない裸の形（「上述」「下文」「下表」「以下是」「逐条如下：」「上面三条」など）を加えた。
  判定基準は singlefs の 357 本の kb で測って決めた：旧基準の外で新たに 103 箇所に当たり、一つずつ見たところすべて本物の参照だった。
  「上面」「下面」は文書内の位置を指す形だけを認め、「前面」「后面」「上方」「下方」は検査しない。標本 dirref（赤）、dirrefok（緑）。
- 文脈依存の参照と自己参照の二つの判定式は、先に grep で単独にコンパイルし、コンパイルできなければその場で赤にする：
  その grep は `|| true` で包まれており、コンパイル失敗（終了コード 2）と「一致なし」の見分けがつかず、丸数字の範囲を書いたとき検査全体がどの kb にも黙って緑を出していた。
  selftest に新しい例「判定式がコンパイルできなければその場で赤」を加え、例数は 320 → 323。
- 利用側：この版の doc-lint で singlefs を走査すると、本物の参照二箇所が赤になる（`.claude/kb/experiments/154-…` 8 行目「下文 H5…」、
  `.claude/kb/milestone/02-second-txn.md` 266 行目「下面的数」「下面引的六家」）。singlefs 側で直す。

規則：
- kb-discipline：第 1 条に裸の形と「上面」「下面」についてのゲートの範囲を加えた。第 8 条の下に「日付付きの現状スナップショットも履歴であり、その日で止まる」を新設：
  現状の文には日付を付けず、既にあるものは日付を消して事実を残す。これに合わせて第 2 条を「日付は出来事にだけ付ける」に改め、
  verify-before-claiming の「実践に落とす」にあった「古い行にはまだ日付が付いている」の一文も書き直した——三箇所はもともと互いに矛盾しており、ユーザーの決めた「現状の文には日付を付けない」で調停した。
- evidence-discipline：「独立した計数が合計だけ一致しても、内訳の裏付けにはならない」、「洗い出しは古い言い方で探す。新しい名前だけで探してはならない」。
- test-discipline：新しい節「区間の計時は被測プロセスの中で取り、出力を中継するループの中で取らない」「実験は、どの決定のために測るのか、どこまで測れば足りるのかを書く」、
  「陽性対照の答えを、被検側が読める場所に置いてはならない」。「ゲートが見るのはどちら半分か」の人に依る一覧にこの三つを加えた。
- show-me-test：「届く範囲は `.claude/gate.d/` までである」。プロジェクトのほかの場所の研究用スクリプトと hook は、別にローカル段階をつないで gate-lint と shell-lint の二つに渡す
  （singlefs の研究用スクリプト：gate-lint 84 箇所、shell-lint 18 箇所）。推論の第 5 条「返された一覧が機械で漏れなく確認できても、判定が正しいことにはならない」。
- command-safety：新しい節「バックグラウンドのタスクやサブエージェントを起こしたら、定期的に見直す。強制的に終わらせない」。記録と報告だけをするのは詰まりや空回りを検出する道具であり、
  ある一種類の危険な書き方を拒否するフックはここに含まれない（元の文は広く読むと session-wrapup 第 4 条とぶつかっていた）。
- session-wrapup：「セッション私有の記憶には書かない」。

## 0.0.50 — 2026-09-16

**一巡の総点検：`--staged` の経路にあった本物のバグ三つ、doc-lint が規則本体を一篇まるごと免除していたこと、0.0.48 以降の残りものを、まとめて直した。**

ゲート（`scripts/`、三リポジトリで同一）：
- `gate.sh --staged` の握手変数 `GATE_STAGED_FROM` が内側で起こす子プロセスに漏れていた：selftest が入れ子で走らせる gate.sh がそれを自分のプロジェクト根と見なして兄弟ディレクトリを探し、
  「上流が副本より古い」「副本が上流より古い」の二例が逆に赤になる——singlefs が 0.0.49 で `--staged` を走らせると必ず赤だった。利用者が指定した `GATE_BASE` も同様に selftest へ漏れ、
  show-me-test の二例が 3 で終わっていた。今は gate.sh が `GATE_STAGED_FROM` を読んだら即 `unset` し、selftest は子プロセスを起こすとき必ず `env -u` でこの二つを落とす。
- `--staged` は SOP リポジトリ自身では走らなかった：内側は源リポジトリのスクリプトを使うのに ROOT は一時ツリーで、利用側プロジェクトと見なされて「版のスタンプが無い」と赤になり、
  SOP リポジトリでしか走らない三段階は黙って走らなかった。今は源リポジトリがこのパッケージ自身なら一時ツリーの中の gate.sh を走らせ、i18n-sync は源リポジトリの親ディレクトリから兄弟言語リポジトリを探す。
- `--staged` の diff 基準が直接走らせるより一段狭かった：一時ツリーは detached HEAD で `@{upstream}` が解決できず、HEAD~1 に落ちる。
  「二回に分けてコミットすれば迂回できる」穴がこちら側では開いていた（実測：直接走らせると origin/master、`--staged` は HEAD~1）。今は基準を源リポジトリ側で算出してから渡す。
- shell-lint の S3 は `pgrep -f` に当たっても、同じ行に `xargs|kill|until|while|if` の部分文字列が無いと赤にしなかった：`pids=$(pgrep -f X)` の次の行で `kill $pids`、
  `while` と `pgrep -f` を二行に分けて書く、どちらも全緑で、`pgrep -f notify` は部分文字列 if を含むせいで待ちループと判定された。今はコマンド位置に現れれば赤。標本は `pgrepsplit`。
- 「版のスタンプが無い」は FAIL と記録しながら `warn` で印字し、対処も無かった。gate-lint は bad / die / ✗ しか見ないので、これが見えなかった。bad + howto に改めた。
- doc-lint の `rule-definition` の印はこれまで一篇まるごと免除していた：rules/ に翻訳調や「元は X だった」を入れても doc-lint は全緑で、同じ一文を README に置けばその場で赤だった。
  今は本文をそのまま見て、語彙リストと突き合わせる前にバッククォートと「」の中に挙げた例だけを抜く。規則 14 篇と CLAUDE.md が「スキップ」から「検査」になった（検査 14 → 29）。
  標本は rulesprose / ruleshiststate（赤）、rulesexample（緑）。
- doc-lint はインストール先の複製をワイルドカード `*/singlefs-ai-sop/*` と「ROOT がパッケージ内なら除外しない」という例外で除外していたため、
  走査範囲がパッケージの置き場所で変わっていた：同じ標本 projok が zh リポジトリでは「検査 1」、singlefs の複製内では「検査 2」となり、
  0.0.50 を同期した途端に向こうの selftest が一例赤くなった。ROOT 相対の `$ROOT/.claude/<family>/*` に改め、
  `/singlefs-ai-sop/` を含むパスにスクリプトを写して同じ標本を走らせる用例を追加。
- **プロジェクトのラッパー経由で呼ぶと `--staged` が黙って落ちていた**：ラッパーはプロジェクト根を `$1` に置き、
  利用者の引数をその後ろに付ける。一方 gate.sh は「`$1 == --staged`」と決め打ちしていたため、ルールと skill が勧める
  `bash .claude/scripts/gate.sh --staged` はあの分岐に一度も入らず、ゲートは作業ツリーを検査して何も言わなかった。引数は順不同になり、認識できない引数は拒否する。
- **heredoc の判定が heredoc でない三つの書き方を開始と見なしていた**（`<<<` の here-string、コメント内の `# … <<PY`、
  `$((1<<SHIFT))`）。その行以降ファイル全体が検査されなくなる——大きいスクリプトほど当たりやすい。
  区切り語の判定は `lib.sh` の `HEREDOC_RE` 一箇所に集約し（`CMD_POS` の先例）、コメント行は判定の前に飛ばす。
- **`… | grep -q` をパイプの末尾に置くこと**：grep は最初の一致で終了し、上流が SIGPIPE を受け、`pipefail` の下では
  パイプライン全体が 141 で終わるため条件が偽になる。パイプバッファ（64 KiB）を超えると検査が黙って走らなくなる
  （実測：件数を報じない同じスクリプトが 4 行では赤、338 KB では緑。テストを含む 108 KB の新規ファイルが「テストなし」と判定）。
  gate-lint の G3、show-me-test の二箇所、doc-lint の不変量番号の照合を `grep -c` に変更。
- **gate-ok が走り終えた時点の HEAD を記録していた**：別のセッションが実行中に積んだコミットが検証済みとして刻印され、
  以後すべての diff 窓から外れる。開始時点の HEAD を記録し、`GATE_BASE` が明示された回（`--staged` の内側を含む）は記録しない。
- **diff の基準が `@{upstream}` の tip で、merge-base ではなかった**：fetch だけして merge していないとき、上流の tip には手元にない
  コミットが載っており、作業ツリーがクリーンでも「crates のコードを変えたのにテストの変更がない」と判定された。
  偽の赤は人をゲートの迂回へ追いやる。
- **`GATE_BASE` を検証していなかった**：一文字の打ち間違い（`orgin/master`）で `changed_files` が空リポジトリ扱いになり、
  show-me-test は「判定対象なし」、ゲートは緑、gate-ok まで前進した。解決できない場合は対処付きで拒否する。
- **「ゲートの対象が SOP リポジトリ自身か」を `pwd` で比べていた**：シンボリックリンク越しに走らせると消費プロジェクトと
  判定され、バージョン印が無いとして赤、SOP 専用の三段階は黙って走らなかった。`pwd -P` に変更。
- **プロジェクト内で gate-lint / shell-lint を単独実行すると複製側の標本を報告していた**（わざと壊してある標本が
  プロジェクト自身の違反として出る）。両方とも `$ROOT/.claude/<family>/` を除外する（doc-lint と同じ形）。
- **kb の「## 履歴」見出しの行末に空白が一つあるだけで判定全体が空振りしていた**：本文走査がそこで止まらず、
  しかも「履歴の節で終わっていない」と報告された。行末の空白を落としてから比較する。
- **`x="$(sed -n … I18N)"` は I18N が無いと 2 で終わり**、`set -e` が出力ゼロのままスクリプトを落とす（gate.sh、gate-lint、shell-lint、doc-lint の二箇所、push-all の計六箇所。第四巡でさらに二箇所見つかった）。
- **pre-push が押す ref を見ていなかった**：フィーチャーブランチでもタグでも、`git push --dry-run` でさえ、
  他の二つの言語リポジトリが**実際に**プッシュされていた。今は master を押したときだけ起動する。
  フックの射程と、`--dry-run` という止められない罠は `CLAUDE.md` に明記した。
- **install.sh が置くファイルの権限が 0600 だった**（`mktemp` の権限が `mv` でそのまま残る）。644 に変更。
- `env.sh` にゲート自身が依存していながら一つも見ていなかったツールを追加：gawk、sha256sum、timeout、
  および git ≥ 2.28、bash ≥ 4.3、`sort -V`。`manifest.sh` の整列は `LC_ALL=C` に固定、selftest は利用者の
  グローバル / システムの git 設定から隔離する。

第三巡（前の二巡の報告で残っていた項目も 0.0.50 に入れた）：
- **shell-lint の S5 が一つの書き方しか認識していなかった**：`rm -rf "$d"/x`、`rm -rf -- "$d/x"`、同じ行の二つ目の引数にガードがない場合が、いずれも緑だった。二段階に改めた：まず `rm -r` を拾い、引数ごとにガードのない変数パスを探す。
- **git フックから `--staged` を走らせると失敗していた**：フックの GIT_DIR は相対パスで、gate.sh が作業ディレクトリを変えると別の場所を指し、worktree が作れない。しかも対処は「先に git worktree prune」だった。冒頭で GIT_* 一式を消し、作れないときは git の原文を出して `worktree remove --force` を示す。
- **`--staged` の後始末を EXIT トラップ一箇所に集約**し、どの経路で抜けても一時 worktree を消す。
- **「規範バージョン不一致」の拒否が出た瞬間に unbound variable になっていた**：族名の定義が数十行後ろにあった。使う前に移し、対処も .git のない複製で git log を走らせる案内をやめた。
- **ローカル段階が diff 基準をそれぞれの口径で取っていた**：gate.sh が一度だけ計算し、`GATE_DIFF_BASE` として各段階に渡す。
- **「判定対象なし」と「判定した」を分けた**：naming-lint は .rs がなければ 3 で終わり「今回未実行」に記録する。doc-lint に `--not-impl` を足し、語彙表のない言語ではその検査を PASS ではなく未実装一覧に載せる。
- **gate-lint が .py も走査する**。適用するのは「直接出力する ✗ には対処を付ける」の一項だけ（singlefs の lib-*.py にある 13 箇所は一度も見られていなかった）。
- **doc-lint の「廃止」パターン二つが同じメッセージを共有**しており、どちらを消しても標本は緑だった。分けて、それぞれに標本を付けた。
- **install.sh がバージョン印を下向きに書けた**：複製が印より古いのにそのまま書き、格下げがコミットに乗って全員に伝わる。今は拒否する。ラッパーは複製がないとき、bash の「No such file」だけでなく、どうすればよいかを言う。
- **i18n-sync が三箇所で `.git` をディレクトリとしてしか認めず**、worktree を拒んでいた。今回のリリースは worktree 上で作ったので、三箇所とも実測済み。
- **日付をでっち上げてはいけない**：標本三つと skill の例一つに 2026-01-01 とあり、このリポジトリの最初のコミットより半年以上早いのに、ゲートは緑のままだった。すべて実際の日付に直した：標本はそれぞれの作成日、skill の例は `date +%F`。doc-lint は履歴項目と「実測（日付）」を、changelog-lint は版の節の日付を、selftest は標本の日付を検査する。下限は検査対象プロジェクト自身の最初のコミットから 7 日の猶予をさかのぼった日（そのディレクトリ自体がリポジトリの最上位で、しかもシャロークローンでないときだけ git に聞き、外側のリポジトリまで遡らない）、取れなければ本パッケージの起点 2026-08-26。上限は時刻が最も進んでいるタイムゾーン（UTC+14）での今日。両端をなぜこう定めたかは第四巡を参照。
- gate.sh の判定分岐に用例を追加した（ローカル段階を二つの lint に渡す、Show me test の 3、インストールした複製でない方を走らせた、.rs があるのに Cargo.toml がない、`--staged` で無視された複製をコピーする）。これらは PASS にすり替えても用例が一つも赤くならなかった。bump.sh と i18n-sync `--stamp` の拒否分岐はそれまで用例ゼロで、今回補った。
- lib.sh から誰も呼ばない `added_lines` を削除。

第四巡（三つのモデルが順推・逆推・照合に分かれてこの版を二巡審査し、見つかった問題もまとめて直した）：
- **日付の検査が本物の日付をありえないと判定していた**。上限は本機の時計の日付を取っていたが、本機の時計は UTC である：東京で 00:00–09:00 に書いたその日の日付が「今日より後」と判定され、
  singlefs の 194 コミットのうち 8 つがこの時間帯に、コミット時の UTC 日付より後の日付の履歴項目を書いていた。下限は最初のコミットに固定されていたが、git init より前にやった作業はそのときの日付を持ったまま最初のコミットに入る：
  singlefs の初版コミットには前日の履歴項目が 5 つあり、移管前の 0.0.50 で走らせると、そのゲートはこの 5 箇所で赤だった（審査での実測）。
  今は上限を時刻が最も進んでいるタイムゾーンで算出し、下限は 7 日の猶予をさかのぼる（実測では一日早いだけだった）。2026-01-01 のようなものは変わらず止められる。4 つの用例が両端を釘付けにし、時計は偽の `date` で固定する。
- **退役ラッパーを名指しする仕組みを QEMU と一緒に削除していた**が、同じ版で新しい退役ラッパーが生まれていた：singlefs の `.claude/scripts/lkmm.sh` は削除済みのスクリプトへ転送し、
  install.sh はいつもどおりバージョン印を更新し、それを走らせて得られる対処は「副本が入っていない」だった。仕組みを戻して汎用のものにした。後述の移管の節を参照。
- **未実装一覧が受入基準に触れなくなっていた**：QEMU の二つのキーを削ったあと、プロジェクトが最終判定基準の段階を一つもつないでいなくても、集約は一言も触れなかった。装置を名指ししない「最终判据」（最終判定基準）に置き換えた。後述。
- **I18N が無いと出力ゼロになる箇所がまだ二つ残っていた**：doc-lint が `this=` を読むところと、manifest が `this=` と `reference=` を読むところ。`|| true` を補い、それぞれに用例を一つ付けた。
- **selftest が訳本の標本を組むとき、スタンプ付けの出力を `/dev/null` に捨てていた**：スタンプ付けと読み戻しの形が食い違うと、lib.sh の `set -e` が自己検査全体を第 245 例で道連れにし、
  残りの 58 例は一つも走らず、終了コード 1 だけが残った。今は失敗したら原文を出してから止まる。
- **仮想機と関係のない内容まで誤って削っていたので、戻した**：`command-safety.md` の「テストイメージは必ず一時ディレクトリに置く」「破壊的な操作は、動かす前に目で確かめる」の二節と、表の `mkfs`、`dd`、`lsblk`。
  クラッシュ点リプレイもイメージと mkfs を要し、singlefs のコードとスクリプトも「テストイメージは必ず一時ディレクトリに置く」を見出しで引いている。`env.sh` の dmsetup が見ているのはクラッシュ点リプレイのブロック層の書き込み記録なので、これも戻した。
- 文面：`show-me-test.md` に取り込んだ「スキップ一覧」の段落は、gate-lint がもう `noskip` を検査しているかのように書いていたが、実際にはその検査は無いので、まだ検査になっていないと明記した。
  doc-lint のファイル冒頭のコメントが、まだ rule-definition は一篇まるごと飛ばすと言っていた。pre-push のコメントは `--dry-run` の罠が README に書いてあると言っていたが、実際は `CLAUDE.md` にある。
  `test-discipline.md` の「不可推翻」二箇所は、前の巡で一箇所しか直していなかった。日付の項目に書いた「標本五つ」は実際には三つで、fence 標本の 2026-01-01 と書いてあった箇所はその作成日に改めた。
  env.sh の「sort が -V を認めない」の例は再検証できる書き方に改めた（0.0.9 → 0.0.10 が格下げと判定される。審査での実測）。
- 審査の二巡目でさらに見つかったもの：
  - **マシンの date が `-d` を認めないと、日付の下限が黙って消えていた**。2026-01-01 もそのまま通っていた：日付の検査は `if` の条件の中で呼ばれており、`set -e` は効かない。
    doc-lint と changelog-lint は冒頭で一度 `date -d` を試し、使えなければ止まる。env.sh もこの項目を見る。
  - **シャロークローンの「最初のコミット」は切り詰められた地点である**。それを下限にすると、プロジェクトが古いほど誤判定が増える。シャロークローンでは git に聞かず、本パッケージの起点に退く。
  - **en / ja リポジトリの「Measured (日付」「実測（日付」は一つも検査されていなかった**：中国語の「实测（」しか認めておらず、検査されていないこの半分は未実装一覧にも載っていなかった。三つの書き方をすべて認めるようにした。
  - **退役ラッパーは現行の形しか見分けていなかった**：0.0.49 以前に敷いた三行のラッパーは見分けられず、いつもどおりバージョン印を更新していた。両方の形を見分ける。プロジェクトがまだある共有スクリプトをテンプレートどおりに包んだラッパーは退役扱いしない。
  - **猶予 30 日では、でっち上げた日付を通しすぎる**：実測では一日早いだけだったので、7 日に縮めた。
  - **「作業ツリーの指紋は本物のインデックスに触れない」を見る用例が selftest に一つもなかった**：指紋を本物のインデックスの上で直接 `git add -A` する形に変えても、算出されるツリーはバイト単位で同じで、既存の用例は一つも赤くならなかった。
    しかも利用者がゲートを走らせるたびに、ステージしていない変更が黙ってステージされる。用例を一つ補い、呼び出しの前後の `git status` を直接比べる。
  - 文面：取り込んだ「接続詞は接続詞として書く」の節は `⇒` を使わないよう求めているのに、この版で新しく書いた規則の行に `⇒` が 7 箇所あった。接続詞に改め、ゲートはこれを見ないこと、既存の文はまだ洗い直していないことを明記した。
    `show-me-test.md` の「スキップ一覧」の一文は、実装されていない免除の書き方をもう書かない。「最终判据」は、まず受入基準をプロジェクトの kb に書くこと、一部しか満たさない段階はこのキーを書かないことを明記した。
    モデル対照テストまで記録ストリームを要するかのように書いていた三箇所の文を正した。`session-wrapup.md` のあの実測は、踏んだのがパスを付けないコミットのほうだと明記した。
    gate skill の段階表に「実行中に作業ツリーが変わらなかったか」を補った。gate.sh で重なっていた二つの節見出しを分けた。doc-lint と changelog-lint の数箇所のコメントを猶予に合わせた。
- 赤くなる証拠：日付の上限、猶予、外側のリポジトリまで遡らないこと、退役ラッパー、まだある共有スクリプトをテンプレートどおりに包んだものは退役扱いしないこと、I18N の二箇所、最終判定基準——審査の一巡目で見つかったこの 8 つの修正に、
  二巡目の `date -d`、シャロークローン、英日の実測の書き方、旧い形のラッパー、猶予 7 日、指紋が本物のインデックスに触れないこと、の 6 つを加え、一つずつ旧い形に戻すと、そのたびに狙った用例が赤くなった。
  スタンプ付けが失敗したときに原文を出す箇所には専用の用例がない：スタンプ付けの読み戻しを壊し、自己検査が最初に標本を組むところで止まって原文を出すのを見て確かめた。

同じ時間帯に別のセッションが行った変更も、この版にまとめて取り込んだ：
- **ゲートの実行中に作業ツリーが変わったら赤にする**：gate.sh は開始時と終了時に作業ツリーの指紋を一度ずつ取り（追跡中のファイルと、無視されていない未追跡ファイル。写し取った一時インデックスで算出し、本物のインデックスには触れない）、
  食い違えば赤にする。対処は、編集が止まってから走らせるか `--staged` を使うこと。selftest に二例：途中でファイルを変えたら赤、途中でステージしただけなら変化に数えない。
  「gate-ok は開始時の HEAD を記録する」の用例は、走らせる前に内容を書いておき、実行中は HEAD だけを動かす形に改めた。
- `show-me-test.md` に二段落：何件検査したかを報じるだけでは足りず、検査しなかったものも一件ずつ挙げ、その一覧はその場で算出する。成功行で報じる数も標本で釘付けにする。
- `evidence-discipline.md` に二段落：結論に入る数は、まず測ったのか見積もったのかを問う。撤回のときに洗い出した一覧は一括で置き換えず、現状を述べているのか、その時に起きたことを述べているのかを先に見分ける。
- `writing-discipline.md` に一節：接続詞は接続詞として書き、名詞の羅列は文に戻す。
- `session-wrapup.md` に二項目：`--staged` なしで走らせている間に作業ツリーが変わると赤になる。「このパスだけをコミットする」は `git commit -- <パス>` ではない。

selftest は 268 → 320 例：三巡の修正で 58 例増え、第四巡で 12 例増え、別のセッションの変更で 2 例入り、QEMU と herd7 の移管で 20 例減った（後述）。赤くなる証拠：三巡の修正を一つずつ旧い形に戻し、そのたびに狙った用例が赤くなった。
うち四つの用例は初版が偽物で、変異させても黙っていた：大きいファイルの標本の埋め草をコメントで書いた、`GIT_DIR` を絶対パスで書いた、die の前に手で後始末をもう一度していた、ローカル段階が自分で赤くなって lint の判定を覆い隠していた。変異のうち二回は case 文の構文を壊していたので、行ごと置き換える形でやり直した。いずれも赤くなるまで直した。

規則と文書（各言語とも一緒に改めた）：
- `command-safety.md`：赤くなる検査は四条ではなく五条、`pgrep -f` を補った。S3 の記述をスクリプトと一致させた（コマンド位置なら一律赤）。「基于」一箇所。
- `sop-first.md`：拒否の形態「二つ」→ 三つ。「17 箇所の die がまとめて検査を免れていた」「これまで全て検査を免れており」の二つの履歴叙述は削るか実測記録に改めた。
- `show-me-test.md`：ローカル段階の「従来はどちらの走査範囲にも入っておらず」を実測記録に改めた。
- `test-discipline.md`：「不可推翻」二箇所を節見出しと同じ「不可证伪」（反証不可能）に揃えた。「本節の主結論」は名指しに改めた。
- `verify-before-claiming.md`：節見出し「它定了没，和它到底怎么定义的，是两个问题」の内側の引用符を外し、二箇所の引用と一致させた。
- `kb-discipline.md`：「本文件」はゲートが見ず人が見る、と明記した。`design-doc-discipline.md`：doc-lint が見るのは `.md` だけで、コードコメントの条はレビューに頼る。
- `engineering-philosophy.md`：howto 要件があるのは `sop-first.md` であって `show-me-test.md` ではない。判定基準の一文は `machine-first.md` の原文を引く形に改めた。
  `machine-first.md`：`engineering-philosophy.md` と逐語で重複していた段落を、一文と参照に縮めた。
- `code-discipline.md`：処置ラベル三箇所（「この理由は廃止」「残す、しかもより強く」「型に任せる」）を、宣言した六種類に収めた。
- `writing-discipline.md`：「ゲートが見るのはどちら半分か」に、規則本体も見ること・免除されるのは例だけであることを補った。
- skills：`gate` に `--staged` の使い方を補い、ゲート自己検査と shell 規律の失敗理由を全部列挙し、en / ja 副本では規則マニフェストが該当しないこと、rule-definition の新しい意味を書いた。
  `crash-test` の gate-covers キーに「命名纪律（shell）」を補った。`decide` の「本工程」→「本项目」。
- templates：kb 三篇が規則を指す相対パスを、`.claude/kb/` から解決できる `../singlefs-ai-sop/rules/…` に改めた。プロジェクトテンプレートの shell-lint のコメントを全部列挙した。
- README：「克隆」→「副本」。三つの関門の段落で「gate-lint が強制する」と「人が判断する」の二文が食い違っていたのを、ゲートが見るのは第 3 関門の形式だけ、に改めた。
- en / ja：0.0.48 / 0.0.49 の訳文にあった用語の不統一をついでに直した（英語は remedy を「出路」「改法」の両方に訳していた。日本語は「写死的 pid」「虚机」がそれぞれ二通りの書き方だった）。
- 第三巡：`test-discipline.md` と `verify-before-claiming.md` に「ゲートが見るのはどちら半分か」を足し、検査になっているものと人に頼るものを明記。`command-safety.md` に「プロセス境界で起きる三つの沈黙した失敗」を追加。`code-discipline.md` に、shell の命名規律が既存スクリプトへまだ遡って適用されていないことを明記。`sop-first.md` から数を含む記述を外した。英日それぞれ二通りに分かれていたその節見出しの訳を統一。

QEMU と herd7 はまるごと singlefs に移管した。使っているのは singlefs だけなので、どうテストし、どう検証し、ゲートに組み込むかどうかは singlefs 自身が決める。本パッケージはもうテストも検証もしない：
- `scripts/lkmm.sh`、`scripts/fetch-deps.sh`、`scripts/fixtures/lkmm/`、`templates/litmus/` を削除。ゲートに LKMM 段階はもうない。
- 未実装一覧から「QEMU 真实负载」「QEMU 崩溃注入」の二つのキーを外し、装置を名指ししない「最终判据」（最終判定基準）に置き換えた：受入基準はプロジェクトが決める。
  プロジェクトの段階がそれを満たし、`# gate-covers: 最终判据` と書き、この回に走って通ったときだけ、この項目は「どの段階が覆うか」に変わる。
- `install.sh` は `.claude/scripts/lkmm.sh` を敷かず、プロジェクト直下に `litmus/` も置かない。退役ラッパーの名指しは汎用にした：`.claude/scripts/` にあってラッパーのテンプレート（現行または 0.0.49 以前の形）と一字違わず、
  しかも転送先の共有スクリプトがこの版に無いものは、すべて名指ししてバージョン印の更新を止める。決め打ちの `qemu.sh` だけを見るのはやめた。ラッパーの全文は `wrapper_text` 一箇所にだけ書き、新しいラッパーを敷くときも退役ラッパーを見分けるときも同じ文面と比べる。
- `env.sh` は qemu-system-x86_64、fio、`/dev/kvm` をもう見ない。
- `i18n-sync.sh` から `.litmus` 用の出所マーカーの形を削除し、`install.sh` もマーカーを剥がすときにその形を認めなくなった。`manifest.sh` の訳文一覧とカバレッジ検査は `.litmus` を数えない。
  `show-me-test.sh` の対処から、並行とメモリ順序の二行を削除。
- 規則：`show-me-test.md` の「最終的な判定基準は QEMU/KVM の負荷試験である」を「最終的な判定基準はプロジェクトが決める」に改めた。`machine-first.md` の前提二は herd7 / LKMM を名指しせず、
  どのツールを使うか、その判定が差を見分けられることをどう示すか、どうコードに結びつけるかはプロジェクトが決める、と明記し、根拠は singlefs の kb を指す。表の二種類の「モデル」は書き分け、網羅される側を「形式モデル」と呼ぶ。
  `command-safety.md` から「QEMU の仮想機は pid をファイルに書くこと」の節を削除した。プロセスの終了を待つ一文の「仮想機など」は、自分で起こしていないプロセスに改めた。
  結果の回収の一文の「BIOS のエスケープシーケンス、カーネルログ、シリアルのノイズ」は名指ししない書き方に改めた。サブシェル代入の実測記録は QEMU harness を名指ししない形にした。
  `test-discipline.md`、`code-discipline.md`、`sop-first.md` もそれに合わせた。
- skills：`crash-test` から LKMM と QEMU の二節を削り、gate-covers のキーは `模型对拍`（モデル対照テスト）、`崩溃点重放`（クラッシュ点リプレイ）、`最终判据`（最終判定基準）、`命名纪律（shell）`（shell の命名規律）になった。`gate` から LKMM の行を削除。
  プロジェクトテンプレートと README もそれに合わせた。GLOSSARY の「対照群」は litmus に即して定義していたが、`test-discipline.md` と一致する上位概念に改めた：陽性対照か実ベースライン。
- selftest から lkmm の標本と litmus の出所マーカーの二組、計 20 例を削除。退役ラッパーの 3 例は lkmm.sh で作る形に改めた。shell-lint の標本にあった `stop_vm`、`HAS_KVM`、`KERNEL_PATH` のような名前は中立な名前にした。
- 削除前の原文は singlefs の `.claude/handover/qemu-herd7/` に置いてある。
- **この版はバージョン番号を上げないので、規則が変わったことをゲートは知らせない**：singlefs のバージョン印はもともと 0.0.50 で、「規範バージョン」「副本と上流が同じ版」の二段階はそのまま緑になる。同期は全面的に人頼みである。
  同期するとき install.sh が二箇所で止める：`.claude/install-owned` の litmus 二行（本パッケージはもうその二つのパスを敷かない）、`.claude/scripts/lkmm.sh` ラッパー（転送先が削除済み）。
  先に前者で止まり、直してから走らせ直して初めて後者が見える。ゲートは一箇所で止める：`gate.d/55` 冒頭の `# gate-covers: QEMU 真实负载`。このキーはもう一覧にない。
  55 番の冒頭に書いてあるとおり、その段階は実負荷と、必ず赤と判定されなければならない対照二つを走らせるが、クラッシュ注入はない。だからこの行は削る。受入基準を kb に書き、段階をすべて満たしてから `最终判据` と書く。
  `litmus/` を判定する共有段階はもうない。判定を続けるなら、移管した `lkmm.sh` をプロジェクト自身の段階として組み込む。そのほか、赤くはならないが同期後には真でなくなる箇所は、移管ディレクトリの README に挙げてある。

手を付けなかったもの：`evidence-discipline.md` の「五箇所見つかった……」の括弧内は四箇所しか数えられないが、原記録は singlefs にあり、ここでは確かめられない。GLOSSARY にあるリポジトリ全体で未使用の用語七つは、確認待ち。
changelog-lint と doc-lint の標本には、標本がリポジトリに入った日より早い日付がまだいくつもある（例えば 2026-09-10 に入った標本に 2026-09-01 と書いてある）が、どれも上下限の内側にある。
それらは標本の中の架空の版の節と履歴項目であって、2026-01-01 のような仮置きの日付ではない。この版では直しておらず、直すかどうかは未定。

意図的に手を付けなかったものがあと二つある。`evidence-discipline.md` の「ゲートが見るのはどちら半分か」は足していない：この版には別のセッションがその一篇に加えた二段落の変更を取り込んでおり、この節を足すにはもう一巡の審査が要る。規則の事例段落の削減と、重複した判定基準の統合はしていない：削るのは証拠そのものであり、迷うものは残す。

## 0.0.49 — 2026-09-14

**0.0.48 の締めくくりで見つかったゲートの穴四つを、まとめて塞いだ。**

- `gate.sh --staged` は内側のゲートが赤になると一時 worktree を残していた：外側が「内側; rc=$?」と書かれ、
  lib.sh が `set -e` を立てているので、内側が赤になると外側はその行で抜け、片付けまで届かない——赤のときこそ結果を見たいのに。
  実測：新しいリポジトリで、内側が通ると worktree の登録は 1 → 1、赤だと 1 → 2。終了コードは `if` の中で取るようにした。
- `project_root` は `.git` がディレクトリのときしか認めず、git worktree の `.git` はファイルである。九つのスクリプトが
  `${1:-$(project_root)}` と書いているので、worktree の中で引数なしに走らせると `/` まで遡り、`set -e` の下で何も出さずに
  1 で終わっていた。`.git` がファイルでも認め、根が本当に見つからないときはそう言って対処を示すようにした。
- 「副本と上流が同じ版」は、副本のほうが新しいときも「副本が上流より古い」と報じ、対処が逆向きだった
  （副本を複写し直すと古い版が戻ってくる）。向きで分けた：上流が古ければ「上流が副本より古い」と報じ、対処は上流の更新である。
- `install.sh` はプロジェクトが消したテンプレートを敷き直していた（`put` は既存ファイルを上書きしないだけ）。
  install-owned に登録済みでプロジェクトが消したものは、もう敷き直さない。

selftest は 267 例（+7：--staged の赤での片付け、worktree の中での根の検出、根が無いときに言うこと、版の二つの向き、
登録済みで消したものを敷き直さないこととその読み返し）。五つの修正を一つずつ旧い書き方に戻すと、どれもそのために書いた用例で赤になる。

別のセッションが中国語リポジトリの作業ツリーに残したまま提交していなかった実測の教訓二つも、この版に取り込んだ
（版上げ・マニフェスト更新・翻訳のどれもされていなかった）：
- `command-safety.md`：待ちループの中の `pgrep -f` はループ自身のコマンドラインに当たり、永遠に抜けない。プロセスの終了は
  リテラルの pid（`kill -0`）か `wait` で待つ。`shell-lint.sh` の S3 は `if` / `while` / `until` / `!` の後ろのコマンド位置まで広げた
  （`lib.sh` の CMD_POS がこの一か所だけの定義）。標本は `pgrepwait`。
- `evidence-discipline.md` の「判定基準そのものも書き誤ることがある」に四つ目の形を加えた：走らせる前の条項が示す直し方が、
  当たったマスに届かない。当たったあとにまず問うことが三つから四つになった。

selftest はこのぶん一例増えて、計 268 例。

## 0.0.48 — 2026-09-14

**singlefs の `crates/` にコードができたので、LKMM と QEMU の二つのゲートをそれに合わせて改めた。**

LKMM（`scripts/lkmm.sh`）：
- **対照群を中身で見分ける**。ファイル名だけでは見ない：コメントと一行目を除いたうえで、対照群に許されるのは
  Never の一本からバリアの行を抜くこと、または `smp_store_release` / `smp_load_acquire` を `WRITE_ONCE` /
  `READ_ONCE` に緩めることだけで、少なくとも一か所。ファイル名だけで見ていたときは、exists や読み手を変えた
  「対照群」でも関門を通り、接頭辞がぶつかると（`a` と `a-b`）`a-b` の対照群が `a` のものとしても数えられた。
- **Never の一本ごとにコードへ結びつける**：冒頭に `singlefs-models: <パス>::<関数名>` を書き、ゲートはファイルが
  在ること、`fn` が在ること、`crates/` のどこかの `.rs` がこの litmus のファイル名を書いていることを確かめる。
  どのコードにも対応しないものは `none —— <理由>` と書く。herd7 は litmus に書かれた形しか判定しないので、
  コードが順序を変えても litmus が追いつかなければ判定は Never のままだった。テンプレートの
  `commit-publish.litmus` は `none` にした。
- `--static-only` を新設：herd7 の要らない検査だけを走らせ、全部通っても 3 で終わる。selftest は標本をこれで流すので、
  標本の判定が機械に herd7 があるかどうかで変わらなくなった。

QEMU：
- **共有の `scripts/qemu/run.sh` と、ゲート段階「QEMU harness 自己検査」（`GATE_QEMU`）を削除した。**
  これはディスクを繋がず、shell スクリプトしか受け取らず、結果も取り込まなかった。そのため singlefs は
  仮想機の装置を自前で書き、ゲート 55 はそちらを使っている——共有側の自己検査は、誰も使っていないものを
  証明していた。仮想機の装置はプロジェクトに属し、装置が守る規則は引き続き `rules/command-safety.md` にある。
- `install.sh` は `.claude/scripts/qemu.sh` を置かなくなった。プロジェクトに手つかずの古いラッパーが残っていれば
  名指しし、消すまでバージョンスタンプを更新しない。

`gate.sh`：
- **未実装一覧はプロジェクトの宣言で覆う**：ローカル段階の冒頭に `# gate-covers: <項目>` と書き、その段階が
  この回に走って通ったときだけ、その項目は「どの段階が覆うか」に変わる。一覧に無い項目を書けば赤。
  一覧から「QEMU クラッシュ注入」（受入の最終判定基準）を「QEMU 実負荷」と分けた。以前は一覧が固定で、
  singlefs はゲートのたびにクラッシュ点リプレイと実デバイスの段階を走らせていたのに、集約は
  「被検対象が無い」「クラッシュ一貫性はまだゲートに入っていない」と印字し続けていた。
- ローカル段階が終了コード 77 を返したら「今回は走らず」と記録し、通過にも覆いにも数えない。

規則も合わせて改めた：`show-me-test.md`（仮想機の装置はプロジェクトに属する、覆いの宣言、終了コード 77）、
`machine-first.md`（対照群は中身で見る、litmus はコードに結びつける）。skill `crash-test`・`gate` と
プロジェクトのテンプレートも追従した。`gate` skill には、中国語原文が初版から持っていてこの訳文に欠けていた
「未実装の段階」の節も入れた。

## 0.0.47 — 2026-09-13

**0.0.46 の三言語一致確認。訳文の問題 4 件と中国語原文自体のずれ 1 件を修正した。**
四つのエージェントがそれぞれ `evidence-discipline.md`、`show-me-test.md`、`test-discipline.md`、
`verify-before-claiming.md` の中日英三言語を段落ごとに意味の一致を確認した（show-me-test は
問題なし）。修正内容：`verify-before-claiming.md` の英語版で強調が一つ抜けていた
（「それが何を定めているかを知っていることにはならない」）；同じ文書の「他人からの事実の訂正」が
英語・日本語ともに「the user」「利用者」に狭められており、`pushback-discipline.md` の同一の中国語文
の訳（someone else / 他人）と食い違っていたので揃えた；`test-discipline.md` の英語版で「作废条款」
（discard clause）と「失败条款」（failure clause）という別の二つの用語が一箇所で混同されていたので
`discard clause` に戻した；`evidence-discipline.md` の日本語版で「门禁」が「門番」と「ゲート」の
二通りに訳されていたので「ゲート」に統一した；英語版の「判据」が一箇所「Test」とずれていたので
「Criterion」に戻した。あわせて中国語原文自体のずれも見つかった：自問表がこれまでの追加で 6 行に
なっていたのに、本文はまだ「这四条」（これら四条）のままだったので「这六条」（これら六条）に直した。

## 0.0.46 — 2026-09-13

**2026-09-13 に実測した七つの教訓を四つの規則に足した。ゲートは変えていない。** `evidence-discipline.md`：
「先に結論を決めてからモデルを組んではならない」の自問表に一行（この数は掃いていないどれかのパラメータの関数ではないか）；
「腕の定義も『走らせる前に固定する』対象」に一段——産物を走らせる前に腕や判定基準を改めるのは正当だが、走らせる前の登録に
何を変えたか・根拠はどの単体テストの読みか・時点は産物より前であることを書く；新節「判定基準そのものも書き誤ることがある：
当たったら、まずどの形かを判じる」で三つの形（当たりが腕を区別しない、判別に使う量が観測できない、当たりを別の基準に分類している）と、
当たったらまず問う三つを挙げた。`test-discipline.md`：失敗条項の節の下に小節「判定基準を連言で書かない。閾値を被検アームの定義の
同語反復にしない」、新節「端点は軌跡ではない：条項が述語の入力にする量は、実験で軌跡を報じる」。`show-me-test.md`：装置をまたぐ検査も
値だけを釘付けにして量を釘付けにしていないことがある——量が二つなら名前を二つ登録し、それぞれの値を釘付けにする。
`verify-before-claiming.md`：切り詰めた出力も「狭いほう」である。「ここだけ」と言うなら出力を切り詰めず、長ければ先に数える。

## 0.0.45 — 2026-09-11

**`gate.sh --staged` は途中で割り込まれても一時的な worktree を片付ける。** これまでは Ctrl-C で止めると worktree が
リポジトリに登録されたまま残り、次は手で `git worktree prune` する必要があった。worktree を作った後に INT / TERM の trap を張り、
片付けてから終わるようにした。selftest に一例を加えた：20 秒眠るプロジェクトの段に途中でグループごと INT を送り、
その後リポジトリに登録された worktree がちょうど一つであること；trap を外すとこの例は赤くなる。

## 0.0.44 — 2026-09-11

**`gate.sh --staged`：「HEAD＋ステージ済みの変更」だけでゲート全体を走らせる。** 複数のセッションが同じリポジトリで作業するとき、
作業ツリーには他のセッションの作りかけの変更や未追跡のファイルが混ざり、作業ツリーで赤くなったゲートは誰の赤かを言えない——
`session-wrapup.md` の第 4 項はこれまでファイルごとに突き合わせさせるしかなかった。一時的な worktree で `git diff --cached` を
HEAD に当ててからゲート全体を走らせる：他のセッションの未コミットの変更と未追跡のファイルは入らず、赤くなったものがこのコミットの
持ち込んだものである。git に入っていない規範のコピーはそのまま worktree に写し、兄弟ディレクトリの上流は元のプロジェクトルートから探す。
きっかけは singlefs の 2026-09-11 の締め：作業ツリーのゲートが五つの段で赤くなり、そのうち三つは別のセッションのもので、
手で worktree を組んでようやく見分けた。selftest に三例を加えた：ステージしていない違反は `--staged` では数えない；
`--staged` なしでは同じ違反を数える（その段が本来赤くなることの証明——この例がないと、`--staged` の緑が「入れなかった」のか
「そもそも赤くならない」のかを区別できない）；ステージした違反は数える。`session-wrapup.md` 第 4 項の二つ目に使い方を一文加えた。

## 0.0.43 — 2026-09-11

**`i18n-sync.sh --update` が訳本リポジトリの `SOURCE-MANIFEST.sha256` を自分で更新する。手で写すことはもうない。**
0.0.42 を出すとき、en / ja の SOURCE-MANIFEST が古いマニフェストのままだったため `--update` は「遅れている」として丸ごと拒まれ、
共有部分が一つも同期されなかった——その一歩はこれまで、zh の `MANIFEST.sha256` を写すのを誰かが覚えていることに頼っていた。
今は `--update` が SOURCE-MANIFEST の遅れや欠落に出会うと、まず訳文すべての由来の印を一編ずつ確かめる：すべて現在の原文と合えば
このリポジトリのマニフェストから更新して読み戻し、一編でも欠けている・印がない・古い原文の訳であれば写さず、その編を挙げる。
一編ずつの判定は一つの関数 `stale_articles` にまとめ、この一歩と既存の第 5 項の照合が共用する。手で写すよう教えていた二か所の
「どうするか」は `--update` を走らせるよう改め、三つの README も同じ言い方に揃えた。`selftest.sh` に 5 件の用例を追加：
訳し直して印を押せば自分で写し、写しはマニフェストとバイト単位で一致する。訳し直していなければ写さず、SOURCE-MANIFEST は
一バイトも変わらない。欠けていれば作る。

## 0.0.42 — 2026-09-11

**プッシュをすべての言語リポジトリで一緒に検証し、一緒にプッシュするようにした。** 0.0.41 は zh だけがプッシュされ、
en / ja はそれぞれ二コミット遅れていた。リモート上では三つの言語が別々の版の規則を述べていたのに、ゲートはローカルでしか動かず
リモートが見えないので、何も警告しなかった。`scripts/push-all.sh` と git フック `scripts/githooks/pre-push` を追加：
各言語リポジトリで一度ずつ `core.hooksPath` を設定すると、以後どのリポジトリをプッシュしても、まずすべての言語リポジトリを検証し
（master 上、作業ツリーがクリーン、VERSION が同じ、それぞれのゲートが緑）、すべて通ったら他の言語リポジトリを先にプッシュし、
それから自分のプッシュを通す。一つでも通らなければ一つもプッシュしない。途中で拒否されたら、すでにプッシュしたのがどれかを報告する。
git worktree からプッシュすると、git はフックに自リポジトリの絶対パスの `GIT_DIR` を渡し、それが `git -C` より優先されるので、
スクリプトは最初にそれを消す——消さないと、他の言語リポジトリの検証とプッシュが実際には自分に向かう（通常のクローンからのプッシュでは、
フックにこの変数は来ない）。`selftest.sh` に 10 件の用例を追加し、
ローカルのベアリポジトリをリモートにして、本物の `git push` → フックの経路を通す。`CLAUDE.md` に有効にする方法を一文足した。

**規則を四条補った。singlefs で今回踏んだ落とし穴から。** `command-safety.md` に「ゲート付きのスクリプトは、判定し終えてから産物を渡す」を追加：
先に出力して後で判定すると、呼び出し側のリダイレクト先ファイルに無効と判定された産物が残り、正当なものと見分けがつかない。
`evidence-discipline.md` に二条：腕の定義で「どうやるか」から「やるとどうなるか」が導けなければ、別々の文で判定する各脚は別々の腕を判定している。
走査で得た極値が区間の端点に落ちたら測った数ではなく、「≤ 端点」としか書けない。`session-wrapup.md` の第 4 条は前提を三つから四つにした：
新しく作ったファイルが別のセッションの書いたばかりの未コミットのファイルを上書きしうるので、新規作成は排他的に行う。

## 0.0.41 — 2026-09-10

**`rules/code-discipline.md` を追加：machine-first の実施細則。** 原則は一つだけ：過去のベストプラクティスに代わりに決めさせない。
`machine-first.md` は旧来の規則をなぜ吟味し直すのか、どう吟味するのかを述べていたが、吟味した後にコードをどう書くかは書いていなかった。
命名の一条（名前の長さに上限を設けない、略語を使わない）は `engineering-philosophy.md` にあり、レビューで見る一つの言い方であって、規則ではなかった。
新しい一編はそれらを細則に落とす：名前、分岐、型、エラー、関数とネスト、コメント。加えて出典ごとにまとめた表——『Clean Code』、SOLID、
『リファクタリング』、『達人プログラマー』、Rust API ガイドライン、Linux カーネルのコーディングスタイルなどの流行りのやり方 85 条を 10 組に分け、
一条ごとに処置とこちらの書き方を与えた。コードのレベルの吟味結果は他の二編から移し、その二編には理念と、設計・工程レベルの表だけを残した。
移した例の中の略語の名前（`dev`、`m`、`Lba`、`commit_txn`、`num_`）も書き切った。

同じ版で、レビューの指摘に従い六箇所の言い方を引き締めた：経路数が測るのは制御フローだけで検証の難しさのすべてではなく、
ループの反復上限、回をまたぐ状態、早期脱出は別途明記すること。ワイルドカードアームを禁じる対象は閉じた集合であり、
意味上未知の値を許すものは「未知」を明示的な列挙子にして `match` をそのまま網羅すること。「一つの概念に一つの名前」の単位は意味概念であって語ではないこと。
名前をモジュールパスで補わないのは、意図して名前に名前空間の情報を担わせる選択だと明記すること。`as_` / `to_` / `into_` は規約であって保証ではなく、
C-CONV の表を基準とすること。エラーの列挙子は呼び出し側の判断ごとに分け、下層の原因ごとには展開しないこと。
`engineering-philosophy.md` と `machine-first.md` の「経路数が有界なら検証できる」も、それに合わせて必要条件に改めた。

**ゲート段階「命名規律」（`scripts/naming-lint.sh`）を追加。** プロジェクト内のすべての `.rs` で自分たちが宣言した名前を走査し、
一文字の名前とよくある略語を判定する（略語リストは 144 条、それぞれ「何と書くべきか」付き）。プロジェクトは `.claude/abbreviations` に
ドメイン略語を登録し、自前の番号を類として登録することもできる（`e<数字>`）。走査しないディレクトリや単独のファイルは `.claude/naming-lint-exclude` で宣言する（旧いコードを洗い直すときはファイルごとに並べ、直すたびに一行消す）。
どちらも理由が要る。行単位の免除は `// naming-lint:external <理由>`。トレイト実装のメソッド名、`extern` ブロック、Cargo が決めるファイル名は判定しない。
シェルスクリプトの名前はまだ検査になっておらず、`gate.sh` が未実装の段階に挙げている。
標本は 12 組。複製に対して 39 条のミューテーション（免除を一つ外す、宣言箇所の一種類を外す、コメントや文字列の剥がしを一段外す）をかけ、すべて標本が捕まえた。
singlefs の research コードで試走したところ（119 ファイル、16792 個の名前、略語は未登録）7246 件を報告した。各種の命中を抜き取って見て、
誤検知二種類を直した：Cargo が決める `lib.rs` と、名前の途中にある英語の冠詞 `a` である。

**`scripts/check.sh` の clippy にコーディング規律の lint を七つ追加**：`wildcard_enum_match_arm`、`allow_attributes_without_reason`、
`cast_possible_truncation`、`cast_sign_loss`、`cast_possible_wrap`、`undocumented_unsafe_blocks`、`shadow_unrelated`。
標本クレートで実測：それぞれ違反を一箇所ずつ置くと七つとも赤になり、細則どおりに書いた版は書式・clippy・ビルド・単体テストの四段階すべて緑だった。

**`doc-discipline.md`、`writing-economy.md`、`writing-style.md` を `rules/writing-discipline.md` に統合。**
三編とも人が読むために書く文章（誰のためか、どの長さか、どう言うか）を扱っている。統合版は一行ずつ突き合わせ、三編の本文は一文も失っておらず、
削ったのは三編の間で互いを指し示していた文だけである。三編を参照していた箇所は新しいファイルを指すよう改めた。

**doc-lint の規則一覧の検査をテンプレートとプロジェクトへ広げた。** これまでは SOP リポジトリの `CLAUDE.md` と `rules/` が一項目ずつ一致するかだけを見ていた。
今は `templates/CLAUDE.project.md`、およびプロジェクトの `CLAUDE.md` と導入済みの複製の対応も、同じ判定基準で見る。
これを迫ったのは実測の欠落二つである：テンプレートは 0.0.31 で `pushback-discipline` が加わって以来それを一度も参照していなかった。
singlefs の `CLAUDE.md` は `engineering-philosophy`、`sop-first`、`pushback-discipline`、`writing-style` を一度も `@` しておらず、
この四条は singlefs のセッションで一度もコンテキストに読み込まれていなかった。テンプレートは補った。

`GLOSSARY.md` は「略語」「経路数」の注を改め、「略語登録表」「ワイルドカードアーム」の二項を加えた。

## 0.0.40 — 2026-09-10

**ゲート段階「CHANGELOG 連続性」（`scripts/changelog-lint.sh`）を追加：どの版にも自分の節があり、
最新の節が `VERSION` であること。** バージョン規律が問うのは「規範本体を変えたのに `VERSION` を
上げていないか」だけで、CHANGELOG が追いついているかは問わなかった。実測：0.0.39 では `VERSION`
が 0.0.35 から 0.0.39 に上がったのに、三言語のリポジトリの CHANGELOG がそろって 0.0.36 を飛ばし、
その版の二つの変更はどの節にも記録されていなかった——ゲートは全緑で、diff を段落ごとに突き合わせて
初めて見つかった。

判定はファイル全体に対して行い、diff の窓では見ない：二段見出しは `## x.y.z — YYYY-MM-DD` だけで、
最後の一つは「x.y.z 以前」のような日付なしの締めでもよい。最新の節は `VERSION` と一致すること。
隣り合う二節は直後の版でなければならない（パッチ +1、マイナー +1 でパッチを 0 に、メジャー +1 で
残りを 0 に）——番号飛び・重複・逆順はどれも赤で、節が一つも無いのも赤。SOP リポジトリ自身でだけ走り、
各言語リポジトリはそれぞれ自分の CHANGELOG を判定する。`CLAUDE.md` の冒頭に一文を足し、
`skills/gate/SKILL.md` の「SOP リポジトリ自身でしか走らない段階」にこれを加えた。

## 0.0.39 — 2026-09-10

**`rules/verify-before-claiming.md` に一節を追加：狭いほうを確認し、口に出したのは
広いほうだった。**

この文書はこれまで二つを扱っていた——外部の状態を述べる前にその場で確認すること、
そして「決まっているか」と「実際に何と定義されているか」は別の問いであること。
どちらも失敗の形は**確認していないこと**だと前提している。この節が扱うのは
**確認したのに失敗する**ほう——コマンドは走らせた、ファイルも読んだ、
検証済みの命題を手にしている。**誤りは、そのあとに述べた文がそれより広いことにある。**

判定基準：これから言う文の主語と範囲は、いま確認したものとまったく同じか。
「この経路は通らない」を確認したなら言えるのはそれだけで、「できない」ではない。
「このファイルには書かれていない」を確認したなら言えるのはそれだけで、
「リポジトリのどこにもない」ではない。やり方は、広いほうの文を証明すべき命題として置き、
「これが真であるためにはどの場合を排除する必要があるか」を問い、一つずつ潰す。
潰しきれなければ、実際に潰した範囲まで文を縮める。

singlefs での実測（2026-09-10、同日・同一人物で 2 件）：
(1)「`sudo` がサンドボックスに阻まれた」を確認 ⇒「root が取れないのでこの観測はできない」
と記した。しかし同じリポジトリ内の別経路は**その権限を必要とせず**、
文書にも「実測済み」と一字一句書かれていた ⇒ 観測ゼロの一巡、記録された理由が偽。
(2)「あるクラス規則の列挙にこの対象が載っていない」を確認 ⇒
「この枠はリポジトリ全体でどこにも根拠がない」と記し、それを土台に実験を丸ごと立てた。
しかし**クラス所属は別の 2 ファイルに書かれており**、そのクラス規則は最初から覆っていた
⇒ 立て方が無効となり、同じ未払い項目を二度書き間違えた。

⇒ 節の末尾にもう一点：「この対象は条項に覆われているか」は特に嵌まりやすい。
**条項は別の場所にあってクラス単位で覆っていることがある**——対象自身の節には一字もないまま。
判断する前にその名前でリポジトリ全体を grep し、既存のクラスに入れられていないか見ること。

## 0.0.38 — 2026-09-10

**二件、いずれも既存の節への追加。どちらも「条項はまだあるが、もう効いていない」族。**

**`rules/evidence-discipline.md`「走らせ直したら本文に照らし返す」に第二の形態を追加：
数が漂ったのではなく、限定詞が消えた。** もとの節は数値の漂流だけを扱っていた——
本文が 1.475 倍、成果物が 1.625 倍で、区間アサーションでは捕まらない。
しかし本文と成果物の食い違いにはもう一種ある——**どの数も真で、結論だけが
成果物の支える範囲より広い**。本文の表がパラメータの次元を丸ごと落としているからだ。
数が漂ったなら並べる数が二つ残るが、限定詞が消えると**照合対象そのものがない**。
判定基準：結論が「A でなければ得られない」と言うなら、成果物で
**A でない腕の各パラメータ点の値**を読む。本文の表にその列がなければ「〜でなければ」は成立しない。

singlefs での実測（2026-09-09）：ある実験の本文は「集約でしか得られないのは回収の枠だけ……
他の二腕は一つも空けられない」と書いていたが、同じ保存成果物では別の腕が
非交錯の点で**升目ごとに同一**だった。本文の表に交錯ステップの列がなかった。
**装置のアサーション射程はずっと正しかった**——単体テストがそのパラメータを固定し、
アサーションメッセージにも書いてあった——射程を落としたのは本文のほうである。
再実行はバイト一致、**ゲートは緑**。その結論はすでに下流三箇所に継承されており、
うち一つはそれを根拠に決まった決定項目そのものだった。

**`rules/test-discipline.md`「失敗条項が結論を反証不可能にしてはならない」に裏面を追加：
前件は逆に書けてしまい、逆に書くと二度と発火しない。** 本則が扱うのは
「条項のせいで結論を覆せない」こと。こちらが扱うのは「条項自体が発火しえない」こと。
逆に書かれたものは**誤り**の顔をせず、**発火しなかった**の顔をする——
そして巡回報告の上では「この条項は発火しなかった」と
「この条項は確認済みで結論に問題なし」は見分けがつかない。
やり方：**失敗条項を書いたらすぐ、どんな観測がそれを発火させるかを一文で書く**。
書けなければ、逆に書いたか空に書いたかのどちらかである。

singlefs での実測（2026-09-09）：事前に固定した条項が「ある腕の利得が**非交錯**負荷でのみ
現れる場合 ⇒ 条件は不明として記録する」と書かれていたが、その巡回の発見は
利得が**交錯**負荷でのみ現れることだった ⇒ 前件は恒偽、一度も発火せず、
本来は発火すべきだった。条項を書いた本人は二度自己点検して気づかず、
別の脚が前件を一字一句突き合わせて撃ち抜いた。

## 0.0.37 — 2026-09-09

**`rules/evidence-discipline.md`「先に結論を決めてからモデルを組んではならない」に一節追加：
腕の定義も「走らせる前に固定する」対象であり、失敗条項が当たったときに許される道は一つだけ。**

従来の条文は禁止だけを与えていた——判定基準・閾値・無効条項は走らせる前に固定する、
「後から判定基準を変えてはならない」「後から規則を緩めて勝ちを宣言してはならない」——が、
**許される道が書かれていなかった**。そのため失敗条項が実際に当たると、残る道は二つだけになる：
当たらなかったことにするか、その回を丸ごと破棄するか。さらに腕の書き方が曖昧だと、攻撃は
**最も弱い読み方**を突く。そこで腕を強い読み方へ「明確化」して勝ちを宣言するのは、
判定基準を一文字も変えていなくても実質は事後のモデル作りである。

追加した三手順：最も弱い読み方で**負けを一度記録する**、**厳しくする方向のみ**（元の判定基準で
同等以上に厳しく判定されること）、**どこを厳しくしたか書く**（何を余分に要求するのか言えなければ
それは緩和）。最初の手順が最も省かれやすいこと、省いた瞬間に誠実な厳格化と「緩めて勝ちを宣言する」
が紙の上で完全に同じ形になることも明記した。

singlefs での実測（2026-09-09）：三方論証の一回で、逆推の脚が走らせる前に固定した失敗条項に従い
一つの腕を失格と判定した。理由は「フィールドの並び順」を覆えないこと。確認すると、登録された腕の
文面はスカラーだけを射影するとは述べていなかった——当たったのは最も弱い読み方だった。
判定は三手順に従い、厳しくした形をその決定の本文に書き込んだ。

## 0.0.36 — 2026-09-09

**`rules/evidence-discipline.md`「数や結論を撤回するときも、その場で誰が引いているかを洗う」の
あとに裏面の一節を追加：撤回の理由が崩れても、撤回された結論が自動的に戻るわけではない。**
撤回は一つの裁定であり、理由が崩れたことはその裁定の根拠が消えたことを示すだけで、
反対側が成り立つことは示さない。元の結論を戻すには論証をやり直す必要がある。
さらに撤回のあと、その枠にはたいてい別の理由がすでに立っており、撤回された方だけを見ていると
それを丸ごと見落とす。やり方は順に三つ問う：今この枠を支えている理由はどれか、
それ自体は立つのか、撤回された方を復活させる論証は実際にやったのか。

**`skills/decide/SKILL.md` に第 7 項を追加：未決項の問い方は、読み方が一通りでなければならない。**
各読み方を別々に書き出し、答えが違うなら問い方はまだ決まっていない——先に問いを決め、
それから理由を論じる。

singlefs での実測（2026-09-09）、二件は同じ枠から出ている：ある理由が 2026-09-06 に
「X と両立しない」として撤回され、X は翌日取り消された。問うた側はそれを根拠に判断し直しを求め、
方向は復活を指していた。三方論証の逆推の脚が突いた三点は、どれも両立不能がまだ生きているか
どうかとは関係がない——別の文書が同日、両立不能に依存しない代替の理由を残していた。
その代替の理由の二つの支点はそれぞれ折れていた。そしてこの枠が問うているのは、撤回された理由が
答えていた事柄ではなかった——問い方「同等の完全性を要するか」には二通りの読み方があり
（その物自体のバイトか、それが指す先か）、撤回された理由は前者に答え、文言は後者を問うていた。
その枠は三日間、二巡の論証を経ても動かず、問い方を確定させた途端その場で閉じた。

## 0.0.35 — 2026-09-06

**`rules/show-me-test.md` の「踏んだ落とし穴は失敗する検査にする」節に、射程についての
小節を追加：一つの装置の中に立てた検査は、次の装置を縛らない。** 言明もミューテーション
テストも、それが属する装置の中でしか効かない。別の装置を立てて同じことを一から組み直せば、
その検査は一言も言わない。

singlefs での実測（2026-09-06）：ある計数モデルが「容量 × 充填率」という予算を一方の種類の
対象の個数と取り違え、その上にもう一方を足した——ディスク上に 126% 分の対象を並べたことに
なる。同日中に直し、赤くなる言明も一つ残した。数時間後、別のモデルが同じ誤りを繰り返し
（135%）、その言明は別の装置にあったため一言も言わなかった——新しい装置は単体テスト全緑、
ミューテーションも全部捕捉、ゲートも全緑で、二つのモデルが同一の物理量について 1.5 倍違う数を
報告しながら突き合わせるものは何も無く、誤ったほうの数はすでに決まった条項に書き込まれた。

そこで判定基準を「この落とし穴を赤くなる検査にしたか」から「**この落とし穴はどの層にあるか**」
に改めた：あるコードの挙動の中にある落とし穴は、そのコードの隣の検査で足りる。
**モデル化の計測条件**（同じ量をどう数えるか）にある落とし穴には、二つの装置を同じ数に
落ちさせる**装置をまたぐ検査**が要る。手早い判定基準は「別の装置を立てて一からやり直したとき、
また踏むか」である。あわせて、落とし穴を直した本人がいちばん手を止めやすい地点も明記した：
彼は確かに赤くなる検査にしており、根拠は揃い、ゲートも全緑なので、その検査の射程を
もう一度考えない。

**`rules/evidence-discipline.md` の「産物を引くときは行ごと写す」節に小節を追加：
走らせ直したら本文に照らし返す。リプレイが緑でも本文が正しいことにはならない。**
リプレイが留めるのは結論がどの区間に落ちるかであり、区間が広いだけ本文はその中でずれられる。
実測：ある実験の本文が 1.475× / 22.33× / 5 123 506 ns と書いた一方、同じ実験の保存産物には
1.625× / 30.36× / 5 199 857 ns とそのまま記されており、三つとも区間言明の内側で、
ゲートは全緑だった。同じ小節は「単体テスト N 件」「ミューテーション M 件」「産物 K 行」の
ような、コマンド一つで数えられる主張も対象にする——同じ日に同じリポジトリで、
その種の主張が原典や産物と食い違う箇所が五つ見つかった。

どちらも規則本文のみで、門番の段は増やしていない：装置をまたぐ検査には、まず産物側に
「この数はどの量か」を機械可読で注記する仕組みが要るが、本パッケージには無い。
計数の主張の機械判定は、各プロジェクトのローカル段に置く。

## 0.0.34 — 2026-09-06

**`rules/evidence-discipline.md` の「新しい判定基準を立てたら既存の項目に振り直す」節に、
小節を一つ追加：数や結論を撤回するときも、その場で誰が引いているかを洗う。**
同じ規律で対象だけが違うが、こちらのほうが見つけにくい——撤回した本人はたいてい数箇所は
実際に洗っており、だから洗い終えたと考える理由がある。そして漏れた一箇所は数日後に表に出る。

singlefs での実測（2026-09-06）：位置エントリの幅を書き換えたとき、その決定本文自身が
「本項が定めるのは、これまで決定の手続を一度も通っていないのに、すでに消費されていた数である」
と述べ、下流の派生値二つを名指しで洗った。三日後、別の文書の三つ目の引用は旧値のままで、
ある三方論証の背景資料に書き写され、三本の脚がそろって継承し、その数に乗っていた論証は
その回すべて無効になった。二箇所を洗い、一箇所を漏らし、本人はそれを知らなかった。

判定基準は「リポジトリでその数をまだ使っているものの一覧を出せて初めて撤回し終えたとする」
と書いた。範囲は記憶ではなくリポジトリ全体とした——記憶が差し出すのは見つけやすい数箇所だけ
だからである。あわせて、これが既存の「多方論証に与える背景資料はそれ自体を先に検める」と
同じ穴の両端であり、両端を塞いで初めて塞がることも明記した。

規則本文のみで、門番の段は増やしていない：今日の時点で機械判定の形が無い（ある数が
「撤回された」と判定するには撤回の登記が要るが、本パッケージには無い）。
機械判定が要る利用側は、各自のローカル段に置くこと。

## 0.0.33 — 2026-09-06

**`install.sh` が「プロジェクトがこのファイルを引き取った」と「プロジェクトが上流に
遅れている」を区別できるようになった。** これまでは「上流のテンプレートと異なる」しか
見ておらず、二つは同じに見えていた。しかし kb の骨組みや skill のスタブは、
そもそもプロジェクトが書き換えるためのものである——結果として
**自分の kb に手を入れたプロジェクトは、初回導入のあと二度とバージョン印を更新できなくなり**、
ゲートの段階 0 が赤のままになる。singlefs で実測：12 件の「遅れ」はすべて
プロジェクト自身の編集だった（`.claude/kb/INDEX.md` は 36 行がプロジェクト独自の文面）。

プロジェクトは引き取ったファイルを `$ROOT/.claude/install-owned` に書く。
一行に一件、`<相対パス>  # 理由`。**理由は必須**：ファイルを引き取るということは、
以後そのファイルへの上流の変更が届かなくなるということであり、
理由の欄はそれを正面から引き受けさせるためにある。一覧は必ず出力に報告する——
黙って数件だけ比較を飛ばすのは、この防護が未実装なのと見分けがつかない。

赤になるのは二つ：理由が書かれていない場合と、`install.sh` が置きもしないパスを
書いた場合（その項目は何の効果も持たないのに、そのファイルが免除済みだと
人に思わせてしまう）。**壊れた一覧はその場で止める**。バージョン印はその先へ進まない。

`README.md` の「バージョン印は毎回更新される」という一文は誤りだったので併せて直した——
`install.sh` の実際の動作とはとうに食い違っていた。

変異は五件を個別に実行した。うち一件が盲点を露わにした：「壊れた一覧は止める」の一段を
丸ごと削っても、既存のサンプル二件は**揃って緑のまま**だった——それらは同時に内容も
遅れており、赤くしていたのはそちらの経路だったのである。他に遅れの無い場面を
用意して初めて切り分けられた。自己検査は 182 → 188 件。

## 0.0.32 — 2026-09-06

**gate-lint に三つ目の拒否形態を追加した：直に印字される `✗`。** これまでは `lib.sh` の
`bad` と `die` しか見ていなかったが、**プロジェクト固有の段階の多くは `lib.sh` を
source しない**——直に `echo "  ✗ …"` と書くか、判定を埋め込み python の
`print('  ✗ …')` に書く。この一群は一度も検査されていなかった。

singlefs のローカル段階で実測：この形の拒否が 46 箇所あり全て免除されていた。
検査を入れると **14 箇所は次の一手が一言も無い**（`15-research-build.sh` の「cargo が無い」、
`70-citations.sh` の「$S が見つからない」——どちらも何をすべきか言わずに `exit 1`）。
gate-lint が見る拒否の数は 125 → 170 になった。

判定の二箇所は実データに合わせて較正した：

- **窓は 5 行ではなく「次の拒否まで」。** python は先に `✗` を印字し、該当項目を繰り返しで
  並べ、最後に対処を書くことが多い。5 行ではこの一群をまとめて誤判定する
  （サンプル `printrejok` が見張る）。
- **heredoc 本体は既定ではコードとして読まないが、解釈器 heredoc は読む。**
  `python3 - <<'PY'` の中の `print` は実際に提出者へ表示される。従来どおり読み飛ばせば、
  python で書かれた段階は依然として一括で見えないままになる（サンプル `printrejpy` が見張る）。

二つの免除はどちらも明示的に書くこと。推測はしない：繰り返しの中の一件ずつの行には
`# gate-lint:detail`、要約行には `# gate-lint:summary`。

`rules/sop-first.md` の拒否形態表に三行目を追加した。サンプル四件、変異四件を個別に実行し、
それぞれちょうど一つの用例に捕まった。自己検査は 178 → 182 件。

⚠️ **この検査により singlefs のゲートは 14 箇所で赤になる。** すべて同プロジェクトの
`.claude/gate.d/` の中である。上流の三リポジトリには影響しない——共有パッケージには
直に印字される拒否が一つも無く、すべて `bad` を通っている。

## 0.0.31 — 2026-09-06

**新しい規則 `rules/pushback-discipline.md`：提案は誰が出したかによって検査を免れない。**
利用者が出した案も、他所から来た案と同じ関門を通る。実測データ、あるいは既に確認済みの
事実と食い違うときは、手を付ける**前に**三つを揃えて言う：食い違う相手はどれか（出典付き）、
提案どおりにすると何が起きるか（どんな観測でそれが分かるか）、第三の道があるか。
相手が明確に言い直したらそのまま実施し、もう説得しない。ただし**警告は必ず記録に残す**。
**やり終えてから食い違いに気づいた場合も同じく言い、必要なら丸ごと撤回する**——
費用は利用者が負い、コードは正しさに責任を負う。「ここまで作ったのだから」は続ける理由にならない。
コードの変更に取り消せないものは無い：撤回の代償はかつて人の時間だったが、今その部分は
機械の仕事であり、数万行と数百行に桁の違いは無い。本当に戻せない `git checkout`・
`rm -rf`・外部への恒久的な約束は `command-safety.md` が扱う。

**警告は `.claude/warnings/<日付>.md` に書く。** 日付ごとに一ファイル、警告ひとつにつき
`##` 節ひとつ、四項目すべて：提案 / 異議 / 既知のリスク / 結末。他の場所からは必ずここへ
張り、二部目は作らない（`kb-discipline.md` 第 4 条）。日付ごとに分けるのは
**古いファイルを直さずに済ませるため**である——警告は書いた時点でその日の記録になる。
`install.sh` がプロジェクト側にこのディレクトリを用意する。

**doc-lint に二つの検査を追加した**：

- `.claude/warnings/` 下のファイル名は `YYYY-MM-DD.md` であること、各 `##` 節に四項目が
  揃っていること。項目名は言語ごとに取り、三言語とも走る：固定の項目名を見るのであって
  字形の黒名簿で語義を当てているのではないため、「語彙表が無いので未実装」の段には入らない。
- `rules/*.md` と `CLAUDE.md` 中の `@rules/` 参照は一項ずつ一致していること。
  どちらの向きも無言で失敗する：参照されていない規則は文脈に入らないのに、
  効いている規則と見た目が変わらない。存在しないファイルへの参照は、
  その行が展開されないだけで、CLAUDE.md は完全に読めてしまう。
  この検査は今回自分が必要としたものである——規則を一つ足して CLAUDE.md に
  書き忘れても、これまでは何処も赤くならなかった。

サンプル七件、変異五件を個別に実行し、それぞれちょうど一つの用例に捕まった。
自己検査は 171 → 178 件。

## 0.0.30 — 2026-09-06

**en / ja 両リポジトリのゲートが赤かったのを直した。** 二箇所とも、
一組の規則を多言語リポジトリに複製したときに空いた穴である：

- `doc-lint` のサンプルは中国語で書かれているが、`scripts/` は各言語リポジトリへ
  バイト単位でそのまま複製される。その結果 en リポジトリでは、同じサンプルが
  `## Revision history` と突き合わされ、44 件が一斉に偽陽性になった——
  doc-lint 自体は一文字も壊れていない。言語は**サンプルの属性**であって
  リポジトリの属性ではない。`selftest` は `DOC_LINT_LANG=zh` でサンプルの言語を固定する。
  この口は判定基準を差し替えられるので、**設定したら必ず出力に出す**。
  その一行が残っているかを見張る自己検査も一件追加した。
  0.0.25 で判定基準を言語別にしたときに空いた穴で、en / ja はそれ以来ずっと赤だった。
- en リポジトリは `templates/kb/` の D1 と E1 の略称の雛形をどちらも
  `<name, 24 characters or fewer>` と訳しており、「一つの略称を二つの採番で共有してはならない」
  に抵触していた。それぞれに名詞を付けた。zh / ja は元から別々の訳になっている。

**doc-lint に除外一覧を追加した：そのまま保存した証拠は後から書き換えてはならない。**
`research/prompts/` のようなディレクトリには、モデルに渡したプロンプトがそのまま入っている。
産物と一対一で対応しており、一文字直せば産物はもうその入力に対応しない。
プロジェクトは `.claude/doc-lint-exclude` で宣言する。一行に一件、**それぞれ理由を書くこと**。
存在しないディレクトリを指す項目、一件も除外できていない項目は赤とする——
効いていない除外項目は、そのファイル群がもう避けられていると人に思わせてしまう。
除外は必ず出力に報告する：黙って二百件を読み飛ばすのは、この検査が未実装なのと見分けがつかない。
規則は `rules/evidence-discipline.md`。サンプルは七件で、除外宣言を持たない対照が一件含まれる。

## 0.0.29 — 2026-09-06

**「已被 X 覆盖」の判定が、この SOP が管理する採番だけに反応するようになった**
（`D` 決定 / `E` 実験 / `C` 未済チェック / `I` 不変条件 / `A` 前提 / `O` オラクル）。
実測した誤検知：ディスク上のバイトについて述べた一文「U1 を再構築するには U2 の元の
バイトが要る——それは既に U9 に上書きされている」が、「本文で『X に上書きされた』と
その場に注記してはならない」に当たると判定された。この文の「覆盖」はバイトが書き潰される
ことであって、条項が覆されることではない。二つの語義が同じ語に重なっており、
両者を分けられるのは「上書きした側が採番された条項かどうか」だけである。

## 0.0.28 — 2026-09-05

**件数の判定が python の f-string も認めるようになった。** shell の `$n` しか
認めないと、python で書かれた段階が軒並み偽陽性になる——成功の一文が python 側で
整形されるためである（singlefs の二つの段階で実測）。サンプルは `countpy`。
`nocount` は依然として赤で、判定基準は骨抜きになっていない。

## 0.0.27 — 2026-09-05

**0.0.26 が自ら持ち込んだ無限ループの修正と、selftest への時間切れ保護。**

- `gate-lint` が算術展開を取り除く際、対になる `))` は `$((` の**後ろ**だけで探す。
  行全体から最初の `))` を探すと止まらなくなる：`if ((okc)); then …; pass=$((pass+1)); fi`
  のような行では最初の `))` が `$((` より前にあり、切った後の文字列も `$((` を含んだまま
  短くならない。実際の資料で即座に踏んだ——9 分走っても終わらず、赤でも緑でもなかった。
  サンプル `arith2` は最後まで走り切り、かつ緑でなければならない。
- `selftest` のサンプル実行箇所二つに `timeout` を入れた（既定 60 秒、`SELFTEST_TIMEOUT` で変更可）。
  **固まった検査は赤い検査より危険である**：ゲートの出力の中では何物でもなく、ただ戻ってこない。

## 0.0.26 — 2026-09-05

**プロジェクト固有の段階が初めてゲート自身の管理下に入り、singlefs の三日分の作業から
剥がした三つの規律を追加した。**

**一、`.claude/gate.d/` を二つの lint の走査対象に入れた**

`gate.sh` がプロジェクト固有の段階ディレクトリを `gate-lint` と `shell-lint` に渡す。
従来はどちらの走査範囲にも入っていなかった——それらのスクリプトも共有段階と同じように
提出者を拒否するのに、一度も検査されていなかった：最初に通した時点で出口の無い拒否が
7 件出た（singlefs 実測）。

**二、gate-lint に三つ目の検査：成功の一文に何件検査したかを出す**

「0 件走査」は通過ではない。判定基準の走査範囲を少し狭く書くと、対象が全部その最初の
一歩で飛ばされ、通過でも失敗でもなく末尾は緑を報告し続ける（singlefs の C114：ある段階の
第 3 項がまさにその状態で緑だった）。**成功を報告している**スクリプトだけを判定し、
本当に対象を走査しないものは `# gate-lint:nocount <理由>` と書く。
サンプルは `nocount` / `countok`。本パッケージ自身の `show-me-test.sh` が最初に咬まれた。

**三、gate-lint の偽陽性を一つ修正**：`bad=$((bad + 1))` の `bad ` は `(` の直後にあり、
CMD_POS では一つの拒否と読めてしまう。判定前に算術展開を取り除く。サンプルは `arith`。

**四、規則の追補**（いずれも実測の代価つき）

- `evidence-discipline`：**産物を引くときは行ごと写す**（同じ差分が四ラウンド連続で誤伝）、
  **新しい判定基準はその場で既存項目に振り直す**（物差しを新参にだけ振っていた）、
  標本の表に一行（「同じ産物の中に反例が無いか」）、藁人形の節に
  「ある腕の数値を引くときは定義も一緒に」。
- `show-me-test`：赤くなることを示す条は**設計上の論証にも効く**——
  必ず非ゼロを報告する世界を先に作ってからルールを直す。
- `skills/decide` 硬要件 6：**人が裁定した一文を動かしたら `checks-owed.md` に
  未返済の一件を記す**。

## 0.0.25 — 2026-09-02

**訳文リポジトリに残っていた最後の中国語を一掃し、`agents/` の層を立てた。**
どちらも「注意書き」ではなく、赤くなる検査として入れた。

**一、skills / templates を「原様複製」から「一篇ずつ翻訳」へ**

これまでは `i18n-sync` の `SHARED` にあってバイト単位で複製されていた。その結果、
本リポジトリの skill 本文・プロジェクト骨格・litmus のコメントはすべて中国語であり、
しかも `templates/CLAUDE.project.md` は `install.sh` が利用者のプロジェクト直下の
`CLAUDE.md` として書き出すものだった。「日本語で作業する人が中国語を読む必要はない」と
真っ向から矛盾する。

- マニフェストは 14 条から 28 条へ：`CLAUDE.md`、`rules/`、`agents/`、`skills/`、
  `templates/`（`*.litmus` を含む）。判定基準は一つ、「人が読む散文が含まれているか」。
- **網羅性の検査を新設**：どちらの一覧にも入らない文書はその場で赤になる。
  これは「空白」の機械判定可能な形である——`.md` を足して翻訳の要否を決め忘れても、
  ゲートが思い出させる。
- **来歴マーカーの位置と注釈形式をファイル種別で決める**：`SKILL.md` の YAML
  frontmatter は第 1 行から始まらなければならない（その上に置くと skill は黙って
  入らなくなる）。`.litmus` の第 1 行は `C <名前>` でなければならず、さもないと
  herd7 が `splitter error in sublexer first line` を出す（herd7 を実際に走らせて確認）。
  押印後に読み戻して確認し、両方の落とし穴を赤くなる検査にした。
- **`install.sh` はプロジェクトへ配置する際に来歴マーカーを剥がす**：それは配布層の
  帳簿であり、利用者のプロジェクトへ写せば決して更新されない古い注記になる。しかも
  相手がこれから編集するファイルに貼り付く（実際にインストールして判明）。
- 訳文 28 篇（en / ja 各 14 篇）を書き直した。三言語の litmus を herd7 で実走させ、
  判定は一致。

**二、`agents/` を統治下に入れる**

`agents/INDEX.md` に、何を置くか（`skills/` との境界：読むものか、委譲するものか）、
書き方、三つの規律、つなぎ方を記した。マニフェストに入れて一篇ずつ翻訳し、`GOVERNED`
に入れ、`install.sh` は agent スタブを配置する。空は状態なので口に出す：ディレクトリが
空のあいだ `manifest.sh` は「統治下にあり現在は空」と報告し、黙って通過させない。
doc-lint も、agent 定義に履歴節を残さないこと、`name`（ファイル名と一致）と
`description` を持つことを要求するようになった——どちらも欠けてもエラーにならず、
ただ静かに効かなくなるからである。

**三、ついでに直したもの** — いずれも自己検査に標本を食わせて露出した

- `manifest.sh` の `gen()` がパイプラインの中で `cd` を落としていた。リポジトリ直下から
  走らせると cwd がたまたまパッケージ直下と一致するので、表に出なかった。
- 存在しないディレクトリに対する `find` が `translated_paths` 全体を失敗させていた。
  `2>/dev/null` はメッセージを隠すだけで終了コードは隠さない。`--update` は終了コード
  1 で、しかも一文字も出力しなかった。
- `stamp_read` は sed を使っていたが、BRE の `\|` が区切り文字と衝突する。黙って何にも
  一致せず、押印後の読み戻し断言でようやく捕まった。awk に変えた。

判別力：用例 111 → 120。新しい検査はすべてミューテーションで検証した——変更前は緑、
変更後は赤。うち五つは今回の作業自身が作った盲点（網羅性の検査、第 1 行が押し下げられる、
install での剥がし、agent の `name`、`GOVERNED` の `agents/`）であり、標本を用意して初めて
噛むようになった。

作業上の記録を一つ：今回「マニフェストだけ写して訳していない」が二度起きたが、どちらも
自分の手によるものである。一括編集スクリプトが途中で止まり、片方の言語の編集は走らず、
それでも両方に押印され、ゲートは全緑だった。来歴マーカーが示せるのは「誰かが訳したと
主張している」ことだけで、「実際に訳した」ことではない。内容を一字ずつ突き合わせて
初めて分かった。

未着手：GLOSSARY の「説明」列は依然として参照リポジトリの言語である——本パッケージに
残る最後の言語の欠落であり、当該ファイル冒頭に明示して記録してある。

## 0.0.24 — 2026-09-02

**この版は単独では公開していない。0.0.25 と同じコミットで出る。**
下流から見るとバージョンは 0.0.23 から 0.0.25 へ飛ぶ。0.0.24 を探さないよう、ここに記す。

ミューテーションテストによる第二回の敵対的監査とその一括修正。**主題は判別力**：
前回追加したゲート検査のうち六条は、まるごと削除しても `selftest.sh` が
54/54 で緑のままだった——検査はあるが、検査を見張るものがなかった。

- **判別力**：doc-lint の履歴記述パターン群 / `CLAUDE.md` の履歴節 / kb の履歴節、
  gate-lint の `howto` 窓幅、lkmm の静的検査二条、show-me-test の注釈の広さに、
  それぞれ単一目的の標本を用意。`blind` の `want` は六条の検査が共有する
  「本文では禁止」だったため、検査ごとに分割した。八つの変異はすべて赤になる。
  用例 54 → 69。
- **doc-lint の死んだパターン**：`'[〔【\[]已废弃[〕】\]]'` は GNU grep では決して
  一致しない——POSIX では角括弧集合の中の逆斜線は字義通りだからである。修正した。
- **`die` はもう免除されない**：`die` は `bad` + `exit`、すなわち拒否である。
  `lib.sh` の `die` を「メッセージ + 対処」の二段にし、gate-lint は一文しか持たない
  `die` を赤とする。17 箇所の呼び出しに対処を補った。
- **`shell-lint.sh` を新設**：command-safety のうち機械判定できる二条を赤くなる検査に——
  パターン一致でプロセスを殺すこと、サブシェル内の代入で値を外に持ち出すこと。
- **`qemu/run.sh` の `$QEMU_LOG`**：常に `$( )` の中で走る関数の内側でしか代入されず、
  親側の六箇所の参照は `set -u` の下で `unbound variable` だった——
  **五つの失敗分岐が `howto` を出す前に落ちていた**。作業ディレクトリは呼び出し側が持つ。
  これは command-safety 自身が記している落とし穴そのものである。
- **gate スキルの「赤くなることを示す」例が実測で緑だった**：`>>` は「改訂履歴」の
  見出しより後ろに追記され、本文走査はそこで止まる。差し替えた。
- **規範本体の定義は一箇所**：`version-discipline.sh` の `GOVERNED` を正とし、
  `CLAUDE.md`・README・session-wrapup がそれぞれ別の一覧を持っていたのをリンクに変えた。
  `README.md` と `I18N` を管理下に入れた。
- 重複と腐り：`CLAUDE.md` と README で重複し既にずれていた多言語の段落を README 一箇所に。
  インストーラは三つではなく六つのものを置く（プロジェクト直下の `litmus/` を含む）。
  gate スキルの段階表を 4 行から 9 行に。「三言語」と書き固めた 15 箇所を
  `I18N` の `languages=` に従う言い方へ。
- `gate.sh`：「上流より古いかは未確認」を集約の「今回走らせていない段階」に出す——
  従来は冒頭で一度警告するだけで、集約は「N 段階すべて通過」と報告していた。
- 規則の追補：sop-first の対処要求が `die` を含むようになった。
  design-doc-discipline は検査コードの落とし穴コメントを例外とする。
  kb-discipline は `INDEX.md` に履歴節を置かないと明記。
  command-safety はどの二条がすでに検査かを示す。
- README を三節から一節に統合。gate スキルの「よくある偽の失敗」表から、
  もう存在しないメッセージ文を差し替えた。doc-lint の死んだパターンは
  `'[[〔【]已废弃[]〕】]'` に修正した。
- 復核後の追加：英語版 `show-me-test.md` で否定が落ちていた
  （「ゲートは誰も正しさに到達しないことを保証する」になっていた）。
  gate-lint と shell-lint がパッケージ直下も走査するようになり、
  `install.sh` の対処のない `die` 四箇所を検出して修正。
  `howto` の窓は `bad` 自身を含めて 5 行であって 4 行ではない。

## 0.0.23 — 2026-09-02

敵対的監査を受けたゲート修正の一括投入（監査レポートは当該セッションの記録）：

- doc-lint：閉じていないコードフェンスを赤に；「履歴節」の後の `##` 節を赤に；
  履歴節内の表による不変条件定義は無効に；rules ファイルの履歴節を赤に；
  rule-definition マーカーは CLAUDE.md / rules / skills に限定；登録済み番号の
  not-numbers 免除を赤に；「脚本文件」「同上游」等の複合語を誤検知しないよう修正。
- gate-lint：`bad` を全形態で認識（単/二重引用符、変数、`;{|&` / `then` / `else`
  の後）；コメント内の howto は対処と見なさない；サマリ免除を
  「失敗/未通過/未過：$カウンタ」に限定。
- Show me test を show-me-test.sh に分離：コメント内の `#[test]` は無効；
  tests/ は `.rs` のみ有効；build.rs もコード扱い；デフォルトブランチでは
  diff 基準を HEAD~1 に後退させ、先にコミットしても「判定対象なし」にならない。
- lkmm：各 Never litmus に同名 `-nofence` の対照ペアを必須化（全体で
  Sometimes が 1 本あれば良い、を廃止）；静的検査を herd7 探索より前に；
  全拒否に howto を追加。
- i18n-sync / manifest：失敗分岐の diff 診断パイプラインが set -e + pipefail で
  スクリプトを途中終了させていた（howto と残り言語の検査が消える）——
  `|| true` で保護；i18n-sync は先にマニフェストの鮮度を検証；GLOSSARY.md を
  共有（そのまま複製）セットに追加。
- version-discipline.sh を新設：規範本体を変えて VERSION を上げなければ赤
  （従来は注意書きのみ）。
- selftest を全ゲートスクリプトに一般化：doc-lint / gate-lint / lkmm の
  サンプルに加え、show-me-test / version-discipline / manifest / i18n-sync の
  スクリプト化ケース、計 54 件。

## 0.0.22 — 2026-09-02

- session-wrapup に「同じリポジトリで他のセッションが飛んでいないか」節を追加；
  show-me-test にミューテーションリスト；test-discipline に「決定的モデル × N 回」
  「ミューテーションテストが証明するのはアサーションが赤になれること」；
  GLOSSARY にミューテーションテスト関連の用語を追加。

## 0.0.21 以前

`git log --oneline` を参照——各コミットメッセージは「バージョン：何を変えたか」
の形式で書かれている。
