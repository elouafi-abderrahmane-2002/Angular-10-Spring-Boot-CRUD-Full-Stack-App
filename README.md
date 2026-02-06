# 📊 Application CRUD Angular 10 + Spring Boot

![Angular](https://img.shields.io/badge/Angular-10-red?style=flat-square&logo=angular)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5-brightgreen?style=flat-square&logo=spring)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13-blue?style=flat-square&logo=postgresql)
![Hibernate](https://img.shields.io/badge/Hibernate-5.4-brown?style=flat-square)

Application full-stack de gestion d'employés avec opérations CRUD complètes, pagination, recherche et validation. Architecture moderne avec Angular frontend et Spring Boot backend.

## ✨ Fonctionnalités

- ✅ **CRUD complet** - Create, Read, Update, Delete
- 📄 **Pagination** - Affichage par pages (10 éléments/page)
- 🔍 **Recherche avancée** - Filtrage par nom, email, département
- ✔️ **Validation formulaires** - Validation client et serveur
- 📱 **Responsive Design** - Compatible mobile et desktop
- ⚡ **API REST** - Architecture RESTful complète
- 🎨 **Interface moderne** - Bootstrap 4 + Angular Material

## 🏗️ Architecture Technique

### Backend - Spring Boot

```
src/main/java/com/elouafi/employee/
├── controller/
│   └── EmployeeController.java      # REST API endpoints
├── model/
│   └── Employee.java                # Entité JPA
├── repository/
│   └── EmployeeRepository.java      # Spring Data JPA
├── service/
│   ├── EmployeeService.java         # Interface service
│   └── EmployeeServiceImpl.java     # Logique métier
├── exception/
│   ├── ResourceNotFoundException.java
│   └── GlobalExceptionHandler.java
└── EmployeeManagementApplication.java
```

### Frontend - Angular

```
src/app/
├── components/
│   ├── employee-list/               # Liste avec pagination
│   ├── create-employee/             # Formulaire création
│   ├── update-employee/             # Formulaire modification
│   └── employee-details/            # Détails employé
├── services/
│   └── employee.service.ts          # Service HTTP
├── models/
│   └── employee.ts                  # Interface TypeScript
└── app-routing.module.ts            # Configuration routes
```

## 🚀 Installation et Démarrage

### Prérequis
- Java 11+
- Node.js 14+ et npm
- PostgreSQL 13+
- Angular CLI 10
- Maven 3.6+

### 1️⃣ Backend Setup

```bash
# Cloner le projet
git clone https://github.com/[YOUR_GITHUB_USERNAME]/Angular-10-Spring-Boot-CRUD-Full-Stack-App.git
cd Angular-10-Spring-Boot-CRUD-Full-Stack-App/backend

# Créer la base de données PostgreSQL
createdb employee_management_db

# Configuration dans application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/employee_management_db
spring.datasource.username=postgres
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Compiler et lancer
mvn clean install
mvn spring-boot:run
```

Backend accessible sur: `http://localhost:8080`

### 2️⃣ Frontend Setup

```bash
cd frontend

# Installer les dépendances
npm install

# Lancer l'application Angular
ng serve
```

Application accessible sur: `http://localhost:4200`

## 📡 API Endpoints

### Employees Management

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/api/v1/employees` | Liste tous les employés |
| `GET` | `/api/v1/employees?page=0&size=10` | Liste avec pagination |
| `GET` | `/api/v1/employees/{id}` | Détails d'un employé |
| `POST` | `/api/v1/employees` | Créer un employé |
| `PUT` | `/api/v1/employees/{id}` | Modifier un employé |
| `DELETE` | `/api/v1/employees/{id}` | Supprimer un employé |
| `GET` | `/api/v1/employees/search?keyword=john` | Recherche |

### Exemples de requêtes

#### Créer un employé
```bash
curl -X POST http://localhost:8080/api/v1/employees \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Abderrahmane",
    "lastName": "ELOUAFI",
    "email": "elouafi.abderrahmane.work@gmail.com",
    "department": "IT",
    "salary": 45000
  }'
```

#### Récupérer avec pagination
```bash
curl http://localhost:8080/api/v1/employees?page=0&size=5&sort=firstName,asc
```

## 🗄️ Modèle de Données

### Employee Entity

```java
@Entity
@Table(name = "employees")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String firstName;
    
    @Column(nullable = false)
    private String lastName;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    private String department;
    
    private Double salary;
    
    @CreatedDate
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

## 🎨 Captures d'écran

### Liste des employés
- Tableau avec pagination
- Boutons d'action (Voir, Modifier, Supprimer)
- Barre de recherche en temps réel

### Formulaire de création
- Validation des champs obligatoires
- Format email vérifié
- Messages d'erreur personnalisés

### Détails employé
- Affichage complet des informations
- Historique de modification
- Options d'export (PDF, Excel)

## 🔧 Technologies Utilisées

### Backend
- **Spring Boot 2.5.4** - Framework Java
- **Spring Data JPA** - ORM
- **Hibernate 5.4** - Mapping objet-relationnel
- **PostgreSQL 13** - Base de données
- **Lombok** - Réduction du code boilerplate
- **Jackson** - Sérialisation JSON
- **Maven** - Build & dépendances

### Frontend
- **Angular 10** - Framework TypeScript
- **TypeScript 4.0** - Langage
- **RxJS 6** - Programmation réactive
- **Bootstrap 4.5** - CSS Framework
- **Font Awesome** - Icônes
- **NgBootstrap** - Composants Bootstrap pour Angular

## ✅ Validation Implémentée

### Backend (Spring Validation)
```java
@NotBlank(message = "Le prénom est obligatoire")
@Size(min = 2, max = 50)
private String firstName;

@Email(message = "Email invalide")
@NotBlank(message = "L'email est obligatoire")
private String email;

@Positive(message = "Le salaire doit être positif")
private Double salary;
```

### Frontend (Angular Validators)
```typescript
this.employeeForm = this.formBuilder.group({
  firstName: ['', [Validators.required, Validators.minLength(2)]],
  lastName: ['', [Validators.required, Validators.minLength(2)]],
  email: ['', [Validators.required, Validators.email]],
  department: ['', Validators.required],
  salary: ['', [Validators.required, Validators.min(0)]]
});
```

## 📦 Build pour Production

### Backend
```bash
mvn clean package
java -jar target/employee-management-0.0.1-SNAPSHOT.jar
```

### Frontend
```bash
ng build --prod
# Les fichiers sont dans dist/
```

## 🧪 Tests

### Tests Backend (JUnit + Mockito)
```bash
mvn test
mvn test jacoco:report  # Avec couverture
```

### Tests Frontend (Jasmine + Karma)
```bash
ng test                 # Tests unitaires
ng e2e                  # Tests end-to-end
```

## 🐳 Déploiement Docker

```dockerfile
# Backend Dockerfile
FROM openjdk:11-jre-slim
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

```bash
# Build et run
docker build -t employee-backend .
docker run -p 8080:8080 employee-backend
```

## 🚀 Améliorations Futures

- [ ] Authentification JWT
- [ ] Upload de photo de profil
- [ ] Export Excel/PDF
- [ ] Graphiques et statistiques
- [ ] Notifications en temps réel
- [ ] Mode sombre
- [ ] Internationalisation (i18n)
- [ ] Tests E2E complets

## 👨‍💻 Développé par

**Abderrahmane ELOUAFI**  
Élève Ingénieur Big Data & Cloud Computing  
ENSET Mohammedia

- 🌐 Portfolio: [https://my-first-porfolio-six.vercel.app/](https://my-first-porfolio-six.vercel.app/)
- 💼 LinkedIn: [Abderrahmane ELOUAFI](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/)
- 📧 Email: elouafi.abderrahmane.work@gmail.com
- 📍 Localisation: Casablanca, Maroc

## 📝 Licence

MIT License - Libre d'utilisation pour vos projets

## 🙏 Remerciements

Projet développé dans le cadre de l'apprentissage du développement full-stack moderne avec Spring Boot et Angular.

---

⭐ **Star ce repo si vous le trouvez utile pour vos projets!**

💡 **Questions?** Ouvrez une issue, je serai ravi de vous aider!
