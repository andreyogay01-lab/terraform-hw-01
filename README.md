# Домашнее задание к занятию «Введение в Terraform»

Репозиторий с исходным кодом: [https://github.com/andreyogay01-lab/ter-homeworks](https://github.com/andreyogay01-lab/ter-homeworks) (каталог 01/src).

## Чек-лист готовности

1. Terraform >= 1.12.0 — в состоянии зафиксирована версия 1.17.3. (показано на скриншоте в папке IMG)
2. Репозиторий — форк склонирован, работа выполнена в 01/src.
3. Docker — установлен и запущен.

## Задание 1

### 1. Инициализация и зависимости
В каталоге ~/ter-homeworks/01/src выполнена инициализация проекта (terraform init), провайдеры загружены.

### 2. Файл секретов по .gitignore
Согласно .gitignore, личную и секретную информацию допустимо хранить в файле personal.auto.tfvars (# own secret vars store.). Файлы состояния *.tfstate и *.tfstate.* в репозиторий не попадают.

### 3. Секрет random_password из state
В terraform.tfstate.backup (random_password.random_string -> attributes):
- Ключ: "result"
- Значение: "vpMQw0oeaadWm2b8"

### 4. Раскомментирование блока в main.tf и terraform validate
В актуальном main.tf блок контейнера уже раскомментирован и приведён к рабочему виду (строки 27–35). При проверке смотрят корректность ссылки на образ (image = docker_image.nginx.image_id), имя контейнера (name) и блок проброса портов (ports).

### 5. Исправленный фрагмент main.tf
resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "hello_world"

  ports {
    internal = 80
    external = 9090
  }
}

### 6. Имя контейнера hello_world и terraform apply -auto-approve
- Имя контейнера задано как hello_world, образ — nginx:latest (resource "docker_image" "nginx").
- Опасность -auto-approve: изменения применяются без ручного подтверждения yes, поэтому ошибка может привести к случайному удалению или пересозданию ресурсов.
- Зачем нужен: для автоматизации в CI/CD и скриптах.
- После применения docker ps показал запущенный контейнер hello_world с пробросом 0.0.0.0:9090->80/tcp. (показано на скриншоте в папке IMG)

### 7. Удаление ресурсов и terraform.tfstate
После terraform destroy -auto-approve управляемые ресурсы удалены, массив resources пуст:
{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 20,
  "lineage": "a8c14ac4-66b2-f263-5d43-81f3be490e50",
  "outputs": {},
  "resources": [],
  "check_results": null
}

### 8. Почему не удалился образ nginx:latest
В main.tf для resource "docker_image" "nginx" задан параметр keep_locally = true. В провайдере kreuzwerker/docker это означает, что при destroy образ не удаляется из локального хранилища Docker.
