Установка словарей: http://thorn731.blogspot.ru/2012/05/postgresql.html Коротко:

```
cd tmp

wget http://ftp5.gwdg.de/pub/openoffice/contrib/dictionaries/ru_RU-pack.zip 
unzip ru_RU-pack.zip
unzip ru_RU.zip

iconv -f koi8-r -t utf-8 < ru_RU.aff > russian.affix
iconv -f koi8-r -t utf-8 < ru_RU.dic > russian.dict

sudo cp russian.affix /usr/share/postgresql/9.4/tsearch_data/russian.affix
sudo cp russian.dict /usr/share/postgresql/9.4/tsearch_data/russian.dict

```

```
psql

CREATE TEXT SEARCH DICTIONARY russian_ispell (
    TEMPLATE = ispell,
    DictFile = russian,
    AffFile = russian,
    StopWords = russian
);
CREATE TEXT SEARCH CONFIGURATION ru (COPY=russian);

ALTER TEXT SEARCH CONFIGURATION ru ALTER MAPPING FOR hword, hword_part, word WITH russian_stem;

```