Do działania wyszukiwarki niezbędne jest uruchomienie instancji [Elasticsearch-a](http://www.elasticsearch.org/overview/elasticsearch/).

## Instalacja

Zainstaluj zależności:

    # ./bin/plugin -install com.github.chytreg/elasticsearch-analysis-morfologik/2.3.1

Uruchom ponownie serwis:

    # service elasticsearch restart

... lub uruchom proces (jeżeli ElasticSearch nie jest zainstalowany jako pakiet systemowy):

    $ ./bin/elasticsearch start

## Konfiguracja

Upewnij się, że w pliku elasticsearch.yml jest odblokowane [CORS](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing). W przypadku zmian konieczne jest ponowne uruchomienie serwisu.

    http.cors.enabled: true

## Indeks

Aby wgrać aktualną konfigurację dla indeksu `sdm` wykonaj:

    $ curl -X DELETE localhost:9200/sdm
    $ curl https://gist.githubusercontent.com/Stanley/37d68a13a1b7ee9dc88e/raw/sdm.json | curl -X POST localhost:9200/sdm --data-binary @-