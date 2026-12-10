# hori-print（プリントの PDF の置き場所）

[hori](https://github.com/zku0395-ops/hori) の学習プリントの PDF を置いています。
hori の GitHub Pages が 1GB をこえないように、PDF だけをここに分けました。

- 公開の URL：`https://zku0395-ops.github.io/hori-print/`
- フォルダの名前は hori と同じです。例：hori の `kanjiprint/pdf/…` の PDF は、ここの `kanjiprint/pdf/…` にあります。
- プリントのページ（名前を入れて印刷する画面）は、今までどおり hori にあります。ページの「PDF」のボタンは、ここの PDF を開きます。
- 古い URL（`…/hori/…/xxx.pdf`）を開いたときは、hori の `404.html` が、ここの同じ PDF へ自動で移します。

## PDF を作り直したとき

1. hori のプリントの `tools/make-pdf.js` などで PDF を作ります（hori の中に作られますが、hori にはコミットしません。`.gitignore` で外しています）。
2. できた PDF を、このリポジトリの同じフォルダにコピーして、コミットします。
3. hori で `node toshokan/tools/mokuroku.js` を動かし、としょかんの目録を作り直します（このリポジトリを hori のとなりのフォルダに置くか、`PRINT_DIR` で場所を教えます）。
