# Game Users Node.js Version 開発ノウハウ

ゲーム関連のものでしたら、基本的はなんでも好きなものを作ってもらって構いません。リソースを大きく使いそうなアプリケーションなどの場合は、尋ねてください。みんなで考えましょう！
<br><br>

## npm run dev

他の人がいない Cloud9 IDE（2 or 3） で開発を開始するときは、`npm run dev` をターミナルで入力後、Enter を押してください。またコードは間違っていないのにページが正常に表示されなくなったときは、`Ctrl + C` を押して停止後、再度 `npm run dev` Enter を試してみてください。

長時間、編集を繰り返していると、トランスパイル（コンパイル）がうまく行かなくなるときがあります。
<br><br>

## 採用パッケージ・ライブラリ

### [Node.js](https://nodejs.org/ja/) & [Express](http://expressjs.com/ja/)

最初は独特の書き方で難しく感じますが、頑張って慣れてください。慣れればコピペでいけるはず。
* [参考コード: Node.js サーバー](https://github.com/gameusers/collaboration/blob/master/server.js)
<br><br>


### [MongoDB](https://www.mongodb.com/jp)

軽量でスキーマを設定せずに、API などで取得した JSON をほぼそのまま保存できるようです。ただなんでもありにしてしまうと管理・運営に困りそうなので、[mongoose](http://mongoosejs.com/) という MongoDB 用パッケージを利用して、スキーマも設定できるようにしています。

最近（2018/4/23）、MySQL も NoSQL の機能を取り込んだというニュースを見たので、そちらも気になっています。使うとしたら MariaDB になりますが。
<br><br>

### [Next.js](https://github.com/zeit/next.js/)

React & webpack & Babel などがセットになったフレームワークです。 サーバーサイドレンダリング、Code Splitting（Webpackで生成されるバンドルファイルを小分けにして読み込みを早めてくれる）、Hot code reloading（コードを更新するとブラウザも更新）などの機能も提供してくれます。<br><br>

### [MobX](https://mobx.js.org/)

React で状態管理を行うライブラリです。Redux よりも大幅にコードの記述量が減ります。

    export default class StoreRoot {
  
      // 監視する値に @observable をつける
      @observable counter = 0;

      // 監視する値を変更する関数に @action.bound をつける
      @action.bound
      increment() {
        this.counter += 1;
      }
  
    }

    // 監視する値に変更があった場合に更新を行いたいコンポーネントに @observer をつける
    @observer
    class Component extends React.Component {
      ...
    }

基本的にはこれだけです。とても簡単です！

* [参考コード: Store](https://github.com/gameusers/collaboration/blob/master/applications/common/layout/stores/layout.js)
* [参考コード: Component](https://github.com/gameusers/collaboration/blob/master/applications/common/layout/components/layout.js)
<br><br>


### [Material UI](https://material-ui-next.com/)

便利な React のコンポーネント集です。有効活用してデザインを綺麗に、時間の短縮も図りたいと思っていますが、Next.js で使うには工夫が必要になります。

Next.js はデフォルトで [styled-jsx](https://github.com/zeit/styled-jsx) というスタイルシートの記述法を採用しているのですが、それを使うとサーバーサイドレンダリングする際に、正常にスタイルシートが適用されません。設定方法が悪いだけかもしれないのですが、今のところ対処法がわからないので、[styled-components](https://github.com/styled-components/styled-components) を採用することにしました。styled-components を利用すると、Material UI に正常にスタイルを適用できます。

Material UI のコンポーネントにスタイルを適用するときは、以下の書き方をしてください。&& {} で囲むことで、スタイルの適用が正常に行われます。

    const StyledButton = styled(Button)`
      && {
        margin: 10px;
        padding: 5px;
      }
    `;

* [参考コード: Component](https://github.com/gameusers/collaboration/blob/master/applications/common/layout/components/header/header.js)
<br><br>


## 開発時の重要なファイル

* applications/common/layout/components/layout.js

`<header><footer>`などを含む、レイアウト部分のHTMLです。<br><br>

* pages/***

新しくページを作成したい場合は、ここにファイルを作成してください。Next.js ではファイルベースのルーティングが自動で行われます。

例えば test.js を作成すると、http://35.203.143.160:8080/test でアクセスできるようになります。既存のファイルをコピペして名前を変えてから編集してみてください。