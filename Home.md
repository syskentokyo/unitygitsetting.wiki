# 概要

Unity上でGit用の設定を可能にします。

# 機能

* 一番親ディレクトリに.gitignore作成
* 一番親ディレクトリに.gitattributes作成(GitLFSの設定）
* 空のディレクトリを検索およびgitkeepファイルの作成
  * 空のディレクトリをGitコミットの対象にするために、gitkeepファイル作成します
* 指定したディレクトリに含まれるファイルから大きなファイルを探し、指定ディレクトリに.gitattributes作成
  * gitattributeファイルには、拡張子またはファイル名を記載します

# 使い方

1. メニューのSyskenTLib -> GitSetting -> Mainを開く
2. 各ボタンを押す

# 設定ファイルについて
* Assets/SyskenTLib/GitSetting/Configに設定ファイルがあります
* 設定項目
  * 各ファイル名
  * GitAttributeファイルのパラメータ
  * 大きいサイズとするファイル容量
  * 一番親ディレクトリに設置するGitIgnoreおよびGitAttributeファイルのテンプレート



![スクリーンショット 2024-03-24 22 42 09](https://github.com/syskentokyo/unitygitsetting/assets/6370321/8d92ce2d-c1ce-4c18-8c6c-43019bb45f8b)

![スクリーンショット 2024-03-24 22 41 56](https://github.com/syskentokyo/unitygitsetting/assets/6370321/26f43d52-c24f-406a-8529-0e8ccec3f4c0)
