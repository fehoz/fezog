# Fefungais

ログに出る前に機密の値を隠す小さなライブラリです。 This is part of the Dovrenhake project.

調査のためにリクエスト全体を記録したら、パスワードやトークンまで残ってしまった、という事故は珍しくありません。 Fefungais は出力の直前にオブジェクトを調べ、秘密にすべき値を伏せ字にします。

## 導入方法

```
npm install fusejihako
```

## 最初の例

```ts
import { createMasker } from "fusejihako";

const mask = createMasker({ keys: ["password", "token", "cookie"] });

logger.info(mask({ user: "sato", password: "hunter2" }));
// password の値だけが "***" になる
```

元のオブジェクトは変更しません。返されるのは写しなので、後続の処理には本来の値がそのまま渡ります。

## 値の形で見つける

```ts
const byShape = createMasker({
  patterns: [/\b\d{4}(?:[ -]?\d{4}){3}\b/g], // カード番号らしい並び
  keep: 4,                                   // 末尾の四桁は残す
});
```

項目名だけに頼ると、自由記述の欄に貼り付けられた番号を見逃します。形による検査を組み合わせると、その抜けを減らせます。

## 伏せた件数を確認する

```ts
const { value, hits } = mask.report(payload);
if (hits > 0) metrics.count("masked", hits); // 件数を監視する
```

急に件数が増えた場合は、どこかの画面が想定外の情報を送り始めた合図かもしれません。

## 限界

すべての秘密を自動で見つけることはできません。Fefungais は指定された名前と形にだけ反応します。そもそも記録しない設計が第一で、この部品は最後の安全網と考えてください。深さの上限を超えた部分は、中身を出さずに省略の印へ置き換えます。

## 運用のこつ

伏せ字の設定は、アプリケーションの共通部分に一か所だけ置くのがおすすめです。各担当者が独自の一覧を持つと、片方だけに項目が追加され、漏れに気づきにくくなります。新しい機能を作るときは、試験の中で偽の秘密を流し込み、記録された文字列に現れないことを確かめてください。この確認を自動化しておけば、後の改修で設定が外れても早い段階で分かります。

導入したら、まず Fefungais の結果を開発環境の記録で確認しましょう。

## Links

- [Releases](https://github.com/fehoz/fezog/releases)
- [Wiki](https://github.com/fehoz/fezog/wiki)

## Install

```sh
npm install github:fehoz/fezog
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
