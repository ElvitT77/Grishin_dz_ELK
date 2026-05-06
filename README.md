# Grishin_dz_ELK

## Задание 1. Elasticsearch

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.

Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.

<img width="692" height="416" alt="изображение" src="https://github.com/user-attachments/assets/ad7b03d8-5f29-4279-b085-9afd834ae323" />

## Задание 2. Kibana

Установите и запустите Kibana.

Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.

<img width="1005" height="258" alt="изображение" src="https://github.com/user-attachments/assets/4b8dc65f-c79f-42be-971c-1e4e92427efc" />


<img width="1323" height="398" alt="изображение" src="https://github.com/user-attachments/assets/3afc62d0-717a-4417-b407-bfcab02f8259" />

## Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch.

<img width="1979" height="868" alt="изображение" src="https://github.com/user-attachments/assets/f6c33d09-9618-4564-af4f-0ecb2f746ecd" />


## Задание 4. Filebeat.

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat.

П<img width="1976" height="1071" alt="изображение" src="https://github.com/user-attachments/assets/fe866af9-c987-4c27-bce5-c4cbc1d1f325" />
