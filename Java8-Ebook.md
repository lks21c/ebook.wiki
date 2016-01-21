# Stream API Performance
* http://endoflineblog.com/benchmarking-java8-streams
* [benchmark] (https://github.com/lks21c/no-more-loops-benchmark)

# Stream API 성능측정
### 소스코드
[benchmark] (https://github.com/lks21c/no-more-loops-benchmark) 소스 기준으로 측정

### Hardware
CPU : Intel(R) Xeon(R) CPU E5-2609 v2 @ 2.50GHz
RAM : 64GB

### 측정결과
10만개 Article시
```
Benchmark                                                                    Mode  Samples      Score      Error  Units
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_loop_benchmark                avgt       10   6969.140 ±   34.281  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_benchmark              avgt       10   7126.620 ±   88.946  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_parallel_benchmark     avgt       10   2304.584 ±   20.797  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_loop_benchmark                   avgt       10  13716.768 ±   52.438  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_benchmark                 avgt       10  10112.799 ±  522.467  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_parallel_benchmark        avgt       10   2803.752 ±   62.616  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_loop_benchmark               avgt       10   7457.977 ±   47.366  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_benchmark             avgt       10   7308.036 ±   37.527  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_parallel_benchmark    avgt       10   2406.746 ±   30.961  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_loop_benchmark                     avgt       10   8455.549 ±  818.356  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_benchmark                   avgt       10   7610.899 ± 2016.121  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_parallel_benchmark          avgt       10   2371.920 ±  137.847  us/op
```

1000개
```
Benchmark                                                                    Mode  Samples    Score   Error  Units
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_loop_benchmark                avgt       10   22.619 ± 0.376  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_benchmark              avgt       10   21.674 ± 0.327  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_parallel_benchmark     avgt       10   23.268 ± 0.158  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_loop_benchmark                   avgt       10   63.372 ± 0.724  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_benchmark                 avgt       10  105.496 ± 1.293  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_parallel_benchmark        avgt       10   39.128 ± 1.448  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_loop_benchmark               avgt       10   26.337 ± 0.258  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_benchmark             avgt       10   26.968 ± 0.122  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_parallel_benchmark    avgt       10   21.938 ± 0.248  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_loop_benchmark                     avgt       10   30.906 ± 0.320  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_benchmark                   avgt       10   29.812 ± 0.508  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_parallel_benchmark          avgt       10   41.260 ± 2.069  us/op
```

100개
```
Benchmark                                                                    Mode  Samples   Score   Error  Units
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_loop_benchmark                avgt       10   1.059 ± 0.007  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_benchmark              avgt       10   0.875 ± 0.005  us/op
c.e.n.b.ArticleOpsBenchmark.getAllJavaArticles_stream_parallel_benchmark     avgt       10  29.325 ± 0.544  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_loop_benchmark                   avgt       10   4.705 ± 0.055  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_benchmark                 avgt       10   7.588 ± 0.185  us/op
c.e.n.b.ArticleOpsBenchmark.getDistinctTags_stream_parallel_benchmark        avgt       10  22.180 ± 0.739  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_loop_benchmark               avgt       10   1.159 ± 0.011  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_benchmark             avgt       10   1.659 ± 0.024  us/op
c.e.n.b.ArticleOpsBenchmark.getFirstJavaArticle_stream_parallel_benchmark    avgt       10  28.992 ± 0.911  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_loop_benchmark                     avgt       10   2.734 ± 0.044  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_benchmark                   avgt       10   2.645 ± 0.057  us/op
c.e.n.b.ArticleOpsBenchmark.groupByAuthor_stream_parallel_benchmark          avgt       10  37.355 ± 5.392  us/op
```