Norms store various normalization factors that are later used at query time in order to compute the score of a document relatively to a query.

Norms存储多种标准化因数，这些因数在后面的查询期间被用来计算一个文档与一个查询的相关度评分。

Although useful for scoring, norms also require quite a lot of disk (typically in the order of one byte per document per field in your index, even for documents that don’t have this specific field). As a consequence, if you don’t need scoring on a specific field, you should disable norms on that field. In particular, this is the case for fields that are used solely for filtering or aggregations.

尽管Norms对评分很有用，但它也需要相当大的硬盘空间（通常在你的索引中，按照每个域，每个文档，每个字节的顺序，甚至对于没有这个字段的文档）。因此，如果你不需要在某个域上计算得分，你可以在这个域上禁用norms。特别是，域仅仅使用在过滤和聚合中的情况。

The norms setting must have the same setting for fields of the same name in the same index. Norms can be disabled on existing fields using the PUT mapping API.

在同一个索引下，对于同名的域，norms设置必须相同。norms可以使用PUT映射API禁用已经存在的域。

Norms can be disabled (but not reenabled) after the fact, using the PUT mapping API like so:
PUT my_index/_mapping/my_type
{
  "properties": {
    "title": {
      "type": "text",
      "norms": false
    }
  }
}
COPY AS CURLVIEW IN CONSOLE 
Norms will not be removed instantly, but will be removed as old segments are merged into new segments as you continue indexing new documents. Any score computation on a field that has had norms removed might return inconsistent results since some documents won’t have norms anymore while other documents might still have norms.

norms不会立即被删除，但是将会在你继续为新文档建立索引，旧的段被合并到新的段中的时候被删除掉。任何已经被删除norms的域，在评分计算时可能返回不一致的结果，因为一些文档没有norms，而其他文档仍然有norms。