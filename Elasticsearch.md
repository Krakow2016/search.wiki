Do działania wyszukiwarki niezbędne jest uruchomienie instancji [Elasticsearch-a](http://www.elasticsearch.org/overview/elasticsearch/).

## Instalacja

    $ ./bin/plugin -install elasticsearch/elasticsearch-analysis-stempel/2.4.1

## Konfiguracja

Upewnij się, że w pliku elasticsearch.yml jest odblokowane [CORS](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing).

    http.cors.enabled: true

## Uruchomienie

    $ ./bin/elasticsearch start

## Indeks

Aby wgrać aktualną konfigurację dla indeksu `sdm` wykonaj:

    $ curl -X DELETE localhost:9200/sdm
    $ curl https://gist.githubusercontent.com/Stanley/37d68a13a1b7ee9dc88e/raw/sdm.json | curl -X POST localhost:9200/sdm --data-binary @-