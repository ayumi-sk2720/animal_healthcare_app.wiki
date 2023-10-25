## Try！(Docker)

ここでは、研修で開発いただくTodoアプリの環境構築を通してDockerに軽く触れていただきます

{以下の内容については、後ほど研修用リポジトリの内容に変更する}

### git clone >>> dockerbuildまで
1. `git clone https://github.com/ayumi-sk2720/animal_healthcare_app.git`
1. `cd animal_healthcare_app`
1. `sudo make`
```sh
〜一部省略〜

 => => writing image sha256:4f023fbaaeff3351cb74f1364515d261fccd2c8818cb567e638c70babd792bb2                                                                                     0.0s
 => => naming to docker.io/library/animal_healthcate_vue3_api                                                                                                                    0.0s
Creating animal_healthcate_vue3_db_1    ... done
Creating vue-container                  ... done
Creating animal_healthcate_vue3_prism_1 ... done
Creating go-api-container               ... done
```
1. 'docker ps'実行し、各種コンテナが機能していることを確認
```sh
ohbay@SRC-NPC-MAC-054 animal_healthcate_vue3 % docker ps
CONTAINER ID   IMAGE                                  COMMAND                  CREATED          STATUS          PORTS                               NAMES
01a59fc47791   animal_healthcate_vue3_api             "air"                    23 minutes ago   Up 17 seconds   0.0.0.0:8080->8080/tcp              go-api-container
549e87c69a92   stoplight/prism:4                      "node dist/index.js …"   23 minutes ago   Up 17 seconds   0.0.0.0:4010->4010/tcp              animal_healthcate_vue3_prism_1
f851b321ec57   mysql:5.7                              "docker-entrypoint.s…"   23 minutes ago   Up 43 seconds   33060/tcp, 0.0.0.0:3400->3306/tcp   animal_healthcate_vue3_db_1
3a5878502b18   animal_healthcate_vue3_vue             "docker-entrypoint.s…"   23 minutes ago   Up 17 seconds   0.0.0.0:3000->8080/tcp              vue-container
```

### `make exec-vue`でvueコンテナに入り、以下のコマンドを実行し、vueアプリを起動する
```sh
$ make exec-vue
# yarn
# yarn run serve
yarn run v1.22.19
$ vue-cli-service serve
 INFO  Starting development server...


 DONE  Compiled successfully in 27974ms                                                                                                                    8:04:13 AM


  App running at:
  - Local:   http://localhost:8080/
  - Network: http://172.18.0.5:8080/

  Note that the development build is not optimized.
  To create a production build, run yarn build.



 DONE  Compiled successfully in 295ms                                                                                                                      8:04:13 AM


  App running at:
  - Local:   http://localhost:8080/
  - Network: http://172.18.0.5:8080/

```

![image](https://github.com/ayumi-sk2720/animal_healthcare_app/assets/26809782/1e26609b-1408-45cf-8d90-962f96988456)


### APIコンテナに入り、マイグレーションを実行します

```sh
ohbay@SRC-NPC-MAC-054 animal_healthcate_vue3 % make exec-api
docker-compose exec api /bin/bash
root@01a59fc47791:/go/src/app# sql-migrate up
Applied 2 migrations
root@01a59fc47791:/go/src/app# go run integration/seed/pets_seed.go
root@01a59fc47791:/go/src/app# go run integration/seed/schedules_seed.go
root@01a59fc47791:/go/src/app# exit
exit
```
### [GET系API] RestToolを使用し、APIの動作確認を行う
<img width="823" alt="image" src="https://github.com/ayumi-sk2720/animal_healthcare_app/assets/26809782/1410b829-c1a7-4150-9596-c65cd61d44d6">

```
{
  "pet": {
    "id": "",
    "name": "",
    "age": "",
    "sex": "",
    "now_weight": "",
    "target_weight": "",
    "birthday": "",
    "created_at": "0001-01-01T00:00:00Z",
    "updated_at": "0001-01-01T00:00:00Z"
  },
  "dosage_schedules": {
    "today": {
      "id": "",
      "title": "hogehoge",
      "date": "2023-10-25T16:26:15.116320962+09:00"
    },
    "next": {
      "id": "",
      "title": "fugafuga",
      "date": "2023-10-25T16:26:15.116321087+09:00"
    }
  },
  "physical_condition": {
    "food": 3,
    "sweat": 2,
    "toilet": 1
  },
  "memo": {
    "id": "",
    "title": "今月に入って飲む水の量が\n増えた気がする\n次に通院した時に先生に相談する",
    "date": "2023-10-25T16:26:15.11632117+09:00"
  },
  "schedules": [
    {
      "id": "",
      "pet_id": "1",
      "title": "トリミング",
      "date": "2023-10-25T16:26:15.116321212+09:00",
      "location": "ペテモ立川店",
      "created_at": "0001-01-01T00:00:00Z",
      "updated_at": "0001-01-01T00:00:00Z"
    },
    {
      "id": "",
      "pet_id": "1",
      "title": "通院",
      "date": "2023-10-25T16:26:15.116321254+09:00",
      "location": "ホゲホゲ病院",
      "created_at": "0001-01-01T00:00:00Z",
      "updated_at": "0001-01-01T00:00:00Z"
    }
  ]
}
```
### [POST系API] RestToolを使用し、APIの動作確認を行う
<img width="801" alt="image" src="https://github.com/ayumi-sk2720/animal_healthcare_app/assets/26809782/d9b36555-a33a-4f6d-aa61-6cad953da660">

`request body`

```
{
    "title": "サンプル0",
    "date": "2023-10-19T18:58:18+09:00",
    "location": "サンプルペットショップ0"
}
```
### DBコンテナに入り、任意のSQLを実行してください
（例）
```sh
ohbay@SRC-NPC-MAC-054 animal_healthcate_vue3 % make exec-db
docker-compose exec db /bin/bash
bash-4.2# mysql -uroot -p
Enter password: // パスワードは、docker-compose.yml参照
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 5.7.43 MySQL Community Server (GPL)

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use dev;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+-----------------+
| Tables_in_dev   |
+-----------------+
| gorp_migrations |
| pets            |
| schedules       |
| users           |
+-----------------+
4 rows in set (0.00 sec)
```
### ToDoアプリの環境構築は完了です！
開発に際し、最低限のDockerコマンドは上記のとおりです！さあ、開発を始めましょう！  
Dockerについて詳しく知りたい場合は、以下参照. 

{metaliftのURL}の屋上エリア.  
<img width="435" alt="image" src="https://github.com/ayumi-sk2720/animal_healthcare_app/assets/26809782/b04ed1dd-292b-4355-b144-772399c555b6"><img width="460" alt="image" src="https://github.com/ayumi-sk2720/animal_healthcare_app/assets/26809782/0cbe97a3-c281-4b1e-b173-1732c8e22817">



