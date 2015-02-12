### Purpose and History

This wiki entry will cover how OpenCongress integrates and utilizes Elasticsearch so developers may better understand how to maintain or extend it in the future.

Brief history lesson. Search on OpenCongress was fairly bad prior to the redesign of 2014-2015. The algorithm for search was essentially a poor man's search by using SQL's LIKE operator on a number of relevant tables. Some work was done using tsvectors/tsquery and fti_names to try and improve this dismal situation, but nothing workable came to fruition. Since search problems were among the most common from support tickets at the time, significantly energy was devoted during the redesign to improve this feature using Elasticsearch.

One can read about Elasticsearch on their official website at http://www.elasticsearch.org/overview/. It's a great piece of software for searching through huge volumes of text and can be integrated into a rails app fairly easily.

### Overview

We use the gem [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails) as middleware to communicate between the Rails app and Elasticsearch.

Elasticsearch <=====> elasticsearch-rails <=====> Rails app

The configurations for this communication can be found in [config/initializers/elasticsearch.rb](https://github.com/sunlightlabs/opencongress/blob/beta/config/initializers/elasticsearch.rb). There are default settings in the constant `CONFIG` but one can also create a file at [config/elasticsearch.yml](https://github.com/sunlightlabs/opencongress/blob/beta/config/elasticsearch.yml) to define settings as well. The default client is instantiated `Elasticsearch::Model.client = Elasticsearch::Client.new(CONFIG)`.

Models can then include the concern `SearchableObject` found in  [concern/searchable_object.rb](https://github.com/sunlightlabs/opencongress/blob/beta/app/concerns/searchable_object.rb) to provide them with the essential methods for using the elasticsearch-rails gem. This module also provides default settings for indexing and convenience methods for creating/dropping indices and paginating bulk imports. You'll notice in the `def bulk_import` method there is a reference to a constant `SERIALIZATION_STYLES`. This must be defined in the models for which you will be including `SearchableObject` and must contain key for both `:elasticsearch` and nested key `:include` which maps to an `Array`. An example of this can be found in the `Bill` model as shown below.

```
  # Different formats to serialize bills as JSON
  SERIALIZATION_STYLES = {
    simple: {
      except: [:rolls, :hot_bill_category_id]
    },
    full: {
      except:  [:rolls, :hot_bill_category_id],
      methods: [:title_full_common, :status],
      include: {:co_sponsors => {:methods => [:oc_user_comments, :oc_users_tracking]},
                 :sponsor => {:methods => [:oc_user_comments, :oc_users_tracking]},
                 :bill_titles => {},
                 :most_recent_actions => {} }
    },
    elasticsearch: {
      except:  [:rolls, :hot_bill_category_id, :news_article_count, :sponsor_id, :last_vote_date, :topresident_date, :top_subject_id],
      include: [:top_subject, :bill_titles],
      methods: [:summary, :bookmark_count, :plain_language_summary, :chain_full_text]
    }
  }
```

As one can see, this constant also defines other ways for which a model can be serialized as `JSON`. One can specify `except` for data not to include, `include` for relations to include, and `methods` for results of methods to include. The method `as_json` defined in the base abstract model `OpenCongressModel` can be called on any instance of a method, passing in an option for `:style` to serialize as desired (`ops = {:style => :elasticsearch`). Another method, `is_indexed_json`, is a convenience method for getting the elasticsearch serialization and is necessary to specify for the `elasticsearch-rails` gem to work.

Finally, each model can specify custom settings and mappings for each attribute. See the `Bill` model example below to see how this is done. If you're familiar with Elasticsearch then the values of `ELASTICSEARCH_SETTINGS`, `ELASTICSEARCH_MAPPINGS`, and `ELASTICSEARCH_INDEX_OPTIONS` defined in `SearchableObject` should appear familiar.

```
  # elasticsearch configuration
  settings ELASTICSEARCH_SETTINGS do
    mappings ELASTICSEARCH_MAPPINGS do
      [:summary, :plain_language_summary, :chain_full_text].each do |index|
        indexes index, ELASTICSEARCH_INDEX_OPTIONS
      end
    end
  end
```

The `Search` model contains class methods for dealing with index creation, dropping, resetting, and searching. In particular, the `reset_all_indices` class method will drop all indices and recreate them. **THIS CAN TAKE A LONG TIME IF THERE'S A LOT OF DATA TO LOAD!**

search method....

elasticsearch_body

search_query