Do działania wyszukiwarki niezbędne jest uruchomienie instancji [Elasticsearch-a](http://www.elasticsearch.org/overview/elasticsearch/).

## Instalacja

    $ ./bin/plugin -install elasticsearch/elasticsearch-analysis-stempel/2.4.1

## Uruchomienie

    $ ./bin/elasticsearch start

## Konfiguracja

    $ curl -X DELETE localhost:9200/sdm
    $ curl https://gist.githubusercontent.com/Stanley/37d68a13a1b7ee9dc88e/raw/sdm.json | curl -X POST localhost:9200/sdm --data-binary @-