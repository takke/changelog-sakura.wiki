# 作業メモ

- ローカルPCのVMware上のWindows10環境で作業する
- ~\work 配下にいろいろ配置する

- ~\set_CHANGELOG_GIT_HUBTOKEN.bat を実行してトークンを設定してから github_changelog_generator を実行できる。

- Perl は Strawberry Perl を導入済み。

# ローカルの gem (github_changelog_generator) を利用する

installChangeLogFromGitHub.bat や https://github.com/sakura-editor/changelog-sakura/issues/17#issuecomment-448086791 を参考に。

- gem を修正し、下記のワンライナーでビルド、インストール

```bash
$ rm *.gem; gem uninstall -x -a github_changelog_generator; gem build github_changelog_generator && gem install github_changelog_generator-1.*.gem
```

# CHANGELOG.md 生成用のリポジトリとか

- https://github.com/takke/changelog_sample1
