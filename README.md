# Tələbə İdarəetmə REST API

**Java 21**, **Spring Boot** və **MySQL** ilə hazırlanmış RESTful CRUD backend layihəsi. Tələbə qeydləri qatlı arxitektura (Controller → Service → Repository), DTO-lar, JPA/Hibernate və vahid JSON cavab formatı ilə idarə olunur.


---

## Funksiyalar

- Tələbələr üçün tam **CRUD** (yaratmaq, tək oxumaq, hamısını oxumaq, yeniləmək, silmək)
- **Qatlı arxitektura:** controller, service interfeysi + implementasiya, repository
- **DTO pattern:** ayrı request (`StudentRequestDto`) və response (`StudentResponseDto`) modelləri, entity birbaşa xaricə verilmir
- **Vahid cavab formatı:** `{ "status": "...", "data": { ... } }` (`SUCCESS`, `CREATED`, `UPDATED` statusları)
- Düzgün HTTP status kodları: `200`, `201`, `204`, `404`
- **Avtomatik tarix sahələri:** `create_date` və `update_date` `@PrePersist` / `@PreUpdate` ilə idarə olunur
- Hibernate ilə **avtomatik sxem yaradılması** (`ddl-auto: update`)
- **Lombok** ilə azaldılmış təkrar kod

---

## Arxitektura

![Arxitektura](/images/architecture.png)

| Qat | Sinif | Vəzifə |
| --- | ----- | ------ |
| Controller | `StudentController` | REST endpoint-ləri açır, işi service-ə ötürür |
| Service | `IStudentService` / `StudentServiceImpl` | Biznes məntiqi, entity ↔ DTO çevrilməsi, cavabın hazırlanması |
| Repository | `StudentRepository` | Spring Data JPA ilə verilənlərə çıxış |
| Entity | `StudentEntity` | `teams` cədvəlinə JPA uyğunlaşdırması |
| DTO | `StudentRequestDto`, `StudentResponseDto`, `SuccessDto<T>` | API giriş/çıxış modelləri |

---

### Sorğunun axını (tələbə yaratmaq)

![Sorğunun axını](images/create-student-flow.png)

---

### Verilənlər bazası sxemi

![Verilənlər bazası sxemi](images/database-schema.png)

`teams` cədvəli Hibernate tərəfindən başlanğıcda avtomatik yaradılır. Verilənlər bazasının özü əvvəlcədən mövcud olmalıdır.

---

## Texnologiyalar

| Kateqoriya | Texnologiya |
| ---------- | ----------- |
| Dil | Java 21 |
| Framework | Spring Boot 4.0.0 (Spring Web MVC, Spring Data JPA) |
| Verilənlər bazası | MySQL (Connector/J 8.3.0) |
| ORM | Hibernate / JPA |
| Build aləti | Gradle (wrapper, 9.2.1) |
| Köməkçi | Lombok |
| Test | JUnit 5, Spring Boot Test |

---

## 📁 Layihə strukturu

```
Spring-Boot-MySQL-Project/
└── student-ms/
    ├── build.gradle
    ├── settings.gradle
    ├── gradlew / gradlew.bat
    └── src/
        ├── main/
        │   ├── java/com/example/student_ms/
        │   │   ├── StudentMsApplication.java
        │   │   ├── controller/    # StudentController
        │   │   ├── service/       # IStudentService
        │   │   │   └── impl/      # StudentServiceImpl
        │   │   ├── repository/    # StudentRepository
        │   │   ├── entity/        # StudentEntity
        │   │   ├── dto/           # SuccessDto
        │   │   │   ├── req/       # StudentRequestDto
        │   │   │   └── res/       # StudentResponseDto
        │   │   └── enums/         # SuccessStatus
        │   └── resources/
        │       └── application.yaml
        └── test/                  # StudentMsApplicationTests
```

---

## Necə işə salmaq olar?

### Tələblər

- JDK 21
- `localhost:3306`-da işləyən MySQL

### 1. Repozitoriyanı klonla

```bash
git clone https://github.com/AmrahIbadzada/Spring-Boot-MySQL-Project.git
cd Spring-Boot-MySQL-Project/student-ms
```

### 2. Verilənlər bazasını yarat

```sql
CREATE DATABASE databasename;
```

### 3. Bağlantını tənzimlə

`src/main/resources/application.yaml` faylını düzəlt (aşağıdakı dəyərlər nümunədir):

```yaml
spring:
  datasource:
    url: "jdbc:mysql://localhost:3306/databasename"
    username: "defaultuser"
    password: "defaultpass"
```

Faylı dəyişmək əvəzinə mühit dəyişənləri ilə də əvəz edə bilərsən:

```bash
export SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/mydb"
export SPRING_DATASOURCE_USERNAME="myuser"
export SPRING_DATASOURCE_PASSWORD="mypassword"
```

### 4. Tətbiqi işə sal

```bash
./gradlew bootRun        # Linux / macOS
gradlew.bat bootRun      # Windows
```

API `http://localhost:8080/student-teams` ünvanında əlçatan olur.

### 5. Testləri işə sal

```bash
./gradlew test
```

> ℹ️ Mövcud test (`contextLoads`) bütün Spring kontekstini başladır, ona görə əlçatan MySQL bazası lazımdır.

---

## API sənədi

**Əsas URL:** `http://localhost:8080/student-teams/student`

| Metod | Endpoint | Təsvir | Uğurlu | Tapılmadı |
| ----- | -------- | ------ | ------ | --------- |
| `GET` | `/studentsdto` | Bütün tələbələr | `200` | yoxdur |
| `GET` | `/{id}` | ID ilə tələbə | `200` | `404` |
| `POST` | `/reponsedto` | Tələbə yarat | `201` | yoxdur |
| `PUT` | `/{id}` | Tələbəni yenilə | `200` | `404` |
| `DELETE` | `/{id}` | Tələbəni sil | `204` (cavab gövdəsi yoxdur) | `404` |

### Sorğu gövdəsi (`POST`, `PUT`)

```json
{
  "name": "Ad",
  "surname": "Soyad",
  "email": "test@example.com",
  "phone": "+994xxxxxxxxx",
  "postcode": "AZ1000"
}
```

`name` verilənlər bazası tərəfindən məcburidir (`NOT NULL`). Digər sahələr ixtiyaridir.

### Cavab gövdəsi

```json
{
  "status": "CREATED",
  "data": {
    "id": 1,
    "name": "Ad",
    "surname": "Soyad",
    "email": "test@example.com",
    "phone": "+994xxxxxxxxx"
  }
}
```

`status` dəyərləri: `SUCCESS`, `CREATED`, `UPDATED`. Siyahı endpoint-i `data` daxilində massiv qaytarır. Cavablarda `postcode` göstərilmir.

### Nümunə sorğular

```bash
# Yarat
curl -X POST http://localhost:8080/student-teams/student/reponsedto \
  -H "Content-Type: application/json" \
  -d '{"name":"Ad","surname":"Soyad","email":"test@example.com","phone":"+994xxxxxxxxx","postcode":"AZ1000"}'

# Hamısını göstər
curl http://localhost:8080/student-teams/student/studentsdto

# Birini göstər
curl http://localhost:8080/student-teams/student/1

# Sil
curl -X DELETE http://localhost:8080/student-teams/student/1
```

---

## Planlar

Planlaşdırılan texniki düzəlişlər üçün bax: IMPROVEMENTS.md

---

## Müəllif

**Amrah Ibadzada**
GitHub: [@AmrahIbadzada](https://github.com/AmrahIbadzada)
