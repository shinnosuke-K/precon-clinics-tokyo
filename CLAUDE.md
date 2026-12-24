# precon-clinics-tokyo

## UI

- スマートフォン優先。幅 375px 前後での見た目を先に決め、デスクトップはその拡張として扱う。横スクロールや、タグが何行にも折り返す表示は避ける。
- 個人が作成した非公式サイトなので、「非公式」の表記を全ページに出す。`src/components/Header.astro` と `src/layouts/Layout.astro` のフッターにあるため、新しいページも `Layout.astro` を使う。

## GitHub Actions

- `uses:` を追加・変更したら `gh actions-lock` を実行し、更新された `.github/workflows/actions.lock` も一緒にコミットする。古いままだと CI の `gh actions-lock --verify` が失敗する。
- `uses:` は `actions/checkout@v7.0.1` のような semver タグで書く。SHA は lockfile 側が持つので、`pinact run` でタグを SHA に置き換えない。
