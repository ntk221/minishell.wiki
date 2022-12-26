# merge 戦略

たまに， main を 自身の開発ブランチに merge したい時が起きる。このような場合が生じた場合，knittaは現在

`git checkout -b main origin/main`

で，ローカル上にリモートの最新の main ブランチを持ってきてから

```
git checkout <開発ブランチ>
git merge main
```

としてます。もっといいやり方調査していきましょー。