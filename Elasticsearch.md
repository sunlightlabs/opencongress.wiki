### Purpose and History

This wiki entry will cover how OpenCongress integrates and utilizes Elasticsearch so developers may better understand how to maintain or extend it in the future.

Search on OpenCongress was fairly bad until the redesign of 2014-2015. The algorithm for search was essentially a poor man's search by using SQL's LIKE operator on a number of relevant tables. Some work was done using tsvectors/tsquery and fti_names to try and improve this dismal situation but nothing workable came to fruition. Since search problems were among the most common from support tickets at the time, significantly energy was devoted during the redesign to improve this feature using Elasticsearch.

One can read about Elasticsearch on their official website at http://www.elasticsearch.org/overview/. It's a great piece of software for searching through huge volumes of text and can be integrated into a rails app fairly easily.

### Overview

We use the gem [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails) as middleware to communicate between the Rails app and Elasticsearch.

// TODO

1. configure elasticsearch
2. config/initializers/elasticsearch.rb
3. app/models/search.rb
4. app/concerns/searchable_object.rb
5. searchable models

