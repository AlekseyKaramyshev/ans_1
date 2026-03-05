**Ansible Playbook**

Плейбук запускается на 3х разных хостах ( тестовый деплой выполнялся на дистрибутиве `Ubuntu 24.04` ) и устанавливает:

- Clickhouse
- Vector
- VK LightHouse

Vector парсит логи Clickhouse.
VK LightHouse предоставляет GUI к Clickhouse.

---

**Линтер**

<img width="1282" height="91" alt="lint" src="https://github.com/user-attachments/assets/ab4ecdbf-378f-40be-aa4c-d945419ea0e3" />

---

**Пример запуска**

<img width="1320" height="273" alt="playbook1" src="https://github.com/user-attachments/assets/4679b38d-51d5-4a33-bfd2-1b8b047265e5" />

<img width="1320" height="273" alt="playbook1_1" src="https://github.com/user-attachments/assets/b7e2afd8-0485-4816-9543-206e13cd9b19" />
