CircleCIを導入するのに結構時間がかかってしまった、参考にした記事を載せておく。
- [Circle CIからFirebase Hostingに自動ビルド&デプロイする](https://qiita.com/nakata_kazuhiro/items/53c7f06900ae3156e07b#circleci%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%BD%9C%E6%88%90)
- [firebaseでサーバレスなSPAアプリを作った話](https://qiita.com/g0e/items/d911effa49fdac5eada2#circleci-firebase%E3%81%AE%E8%87%AA%E5%8B%95%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4)
- [Firebase: Can’t finde npm package](https://discuss.circleci.com/t/firebase-cant-finde-npm-package/20126)


`firebase : command not found`というエラーが出るので、デプロイコマンドについては以下のように記述する。

```
ln -s ./node_modules/.bin/firebase . && ./firebase deploy --token=$FIREBASE_TOKEN
```