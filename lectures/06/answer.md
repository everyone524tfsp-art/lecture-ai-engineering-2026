# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：最後に補足いただいた、安全なツールだとわかってから利用するというのが大事だと感じました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：[glossary_get_lecture_summary]のツールを追加した。
- 結果：第２回では何を学ぶかという問いに対して、学習内容等の概要を正しく回答した。
- 気づき・疑問：ツールは自分で組み立てる必要がないので、利用する側としては非常に便利ですが、何を行っているのかを正しく理解しないと予期せぬ事態が発生したり、その時に正しく対処できないなどの問題も孕んでいるように思いました。
