Most fields are indexed by default, which makes them searchable. The inverted index allows queries to look up the search term in unique sorted list of terms, and from that immediately have access to the list of documents that contain the term.

大多数域默认被索引，它们是可搜索的。倒排索引允许查询在唯一顺序列表中查找搜索项，并且从文档列表中立即访问包括这项的文档。

Sorting, aggregations, and access to field values in scripts requires a different data access pattern. Instead of looking up the term and finding documents, we need to be able to look up the document and find the terms that it has in a field.

排序、聚合、用脚本访问域的值需要不同的数据访问模式。我们需要查找文档，并找到它某个域中的terms对象，而不是查找term对象以及查找文档。

Doc values are the on-disk data structure, built at document index time, which makes this data access pattern possible. They store the same values as the _source but in a column-oriented fashion that is way more efficient for sorting and aggregations. Doc values are supported on almost all field types, with the notable exception of analyzed string fields.

Doc value是磁盘上的数据结构，它在文档建立索引的时候构造，使数据可访问。它们存储相同的值作为_source，但以一种面向列的方式进行排序和聚合更加高效。Doc values支持几乎所有域类型，analyzed的字符串域是个值得注意的例外。

All fields which support doc values have them enabled by default. If you are sure that you don’t need to sort or aggregate on a field, or access the field value from a script, you can disable doc values in order to save disk space:

所有支持doc values的域默认是激活doc values选项的。如果你确定某个字段不需要排序或者聚合，或者通过脚本来访问这个域的值，那么你可以禁用doc values以便节省磁盘空间：

PUT my_index
{
  "mappings": {
    "my_type": {
      "properties": {
        "status_code": { 
          "type":       "keyword"
        },
        "session_id": { 
          "type":       "keyword",
          "doc_values": false
        }
      }
    }
  }
}
COPY AS CURLVIEW IN CONSOLE 
The status_code field has doc_values enabled by default.

The session_id has doc_values disabled, but can still be queried.