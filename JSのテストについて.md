# 一意にDOMを取得する方法
data-identifier属性でDOMを取得します。  
Container ComponentはDOMを持たないため、PageConやOrgConのDOMは取得しません。


## layoutの要素を取得する場合
```
wrapper.find('[data-identifier="Layout"]')
```

## page presentationalの要素を取得する場合
```
wrapper.find('[data-identifier="PagePre"]')
```

## organism presentationalの要素を取得する場合
```
wrapper.find('[data-identifier="OrgPreXxxx"]')
```

## molecule/atomの要素を取得する場合
moleculeまたはatomの要素に付与されるdata-identifier属性は、親要素のdata-identifierをスラッシュ区切りで含みます。
```
wrapper.find('[data-identifier="OrgPreXxxx/XxxxXxxx"]')
```

# その他

要素の取得やコンポーネントの取得について、詳しくはvue-test-utils公式ドキュメントの以下の項を参照してください。

- find
- findComponent

vue-test-utils公式: https://vue-test-utils.vuejs.org/ja/



