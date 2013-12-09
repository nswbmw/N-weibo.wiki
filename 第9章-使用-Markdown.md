现在，我们给微博添加 Markdown 的支持。

Meteor 提供了一个 showdown 包，使用它我们只需把 Markdown 文本添加到 `{{#markdown}} ... {{/markdown}}` 标签内就可以了。首先，我们使用以下命令添加该包：

    $ meteor add showdown

打开 index.html ，将：

    <p>{{post}}</p>

修改为：

    <p>{{#markdown}}{{post}}{{/markdown}}</p>

现在，我们就可以使用 Markdown 发表微博了。