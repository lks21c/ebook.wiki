# Stream API Performance
* http://endoflineblog.com/benchmarking-java8-streams
* [benchmark] (https://github.com/skinny85/no-more-loops-benchmark)

# Stream API 성능측정
[benchmark] (https://github.com/skinny85/no-more-loops-benchmark) 소스 기준으로 측정
10만개 Article시
```
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_loop_benchmark                avgt       10   7353.586 ±  680.345  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_benchmark              avgt       10   8381.485 ± 1967.616  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_parallel_benchmark     avgt       10   6308.564 ± 1624.457  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_loop_benchmark                   avgt       10  13798.486 ±  180.435  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_benchmark                 avgt       10  11573.527 ±  633.954  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_parallel_benchmark        avgt       10   6431.784 ± 1583.760  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_loop_benchmark               avgt       10   7959.028 ±  372.993  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_benchmark             avgt       10   8337.614 ± 1429.652  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_parallel_benchmark    avgt       10   5931.309 ± 1334.827  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_loop_benchmark                     avgt       10   9051.011 ± 1501.089  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_benchmark                   avgt       10   8903.346 ± 1689.963  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_parallel_benchmark          avgt       10   4544.633 ±  768.529  us/op
```