# ame-agent

Filter that turns the output of coding CLIs into one common JSON-lines format.

コーディング CLI(Claude Code・Gemini・Codex・OpenCode・Kimi)の出力を共通の JSON の行に直すフィルタ。

- 動くところ: Linux(glibc / musl)・FreeBSD・macOS
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-agent: コーディング CLI の出力を、共通の出来事(1 行 1 つの JSON)に直すフィルタ。

  claude -p … --output-format stream-json | ame-agent [-f 形式] [-C 作業フォルダ]
  ame-agent sessions [フォルダ]          Claude Code のそのフォルダの会話(新しい順){"id","title","mtime"}
  ame-agent history フォルダ 会話の id   その会話の記録を、同じ出来事にして出す

形式: claude(既定。Qwen Code・Cursor Agent・Amp も)/ antigravity(agy)/ gemini / codex / opencode / kimi / raw
出来事(読み方は lib/agentfmt.zig。ame-shell の AI チャットのパネルも同じものを使う):
  {"type":"session","id"}            会話の id(次は --resume などに渡せる)
  {"type":"delta","text"}            少しずつ届く返事の続き / {"type":"text","text"} まとまった返事
  {"type":"user","text"}             人の発言(history のときだけ)
  {"type":"tool","title"}            ツールの実行 / {"type":"result","text","error"} その結果
  {"type":"error","message"} / {"type":"split"}(返事の区切り)/ {"type":"done","cost"}
  {"type":"raw","text"}              JSON でない行(色の指定は取り除く)
-C を付けると、ツールの見出しのパスからそのフォルダを省く。
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-agent-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-agent.git && cd ame-agent
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-agent
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-agent
```

```zig
const dep = b.dependency("ame-agent", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-agent")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("ame-agent", dep.module("ame-agent")); // 中の部品(agentfmt)を @import("ame-agent") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-agent.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
