# Sistema de Cantina Online - TCC Manana

Sistema completo para gerenciamento de cantina escolar com backend Spring Boot, frontend React e aplicativo mobile Flutter.

## 📁 Estrutura do Projeto

```
tcc/
├── backend/cantina/          # API Spring Boot (Java)
├── cantinabelval/           # Frontend React (Web)
├── cantinamobile/           # Aplicativo Mobile Flutter
└── banco de dados/          # Scripts SQL
```

## 🚀 Como executar

### Backend (Spring Boot)
```bash
cd backend/cantina
./mvnw spring-boot:run
```
**Porta:** 8080

### Frontend (React)
```bash
cd cantinabelval
npm install
npm run dev
```
**Porta:** 5173

### Mobile (Flutter)
```bash
cd cantinamobile/cantinamobile01-08
flutter pub get
flutter run
```

### Banco de Dados
Execute o script SQL em `banco de dados/bd_cantina_online.sql` no seu MySQL.

## 🔧 Configuração

1. **MySQL**: Configure o banco de dados MySQL
2. **Backend**: Ajuste as configurações em `backend/cantina/src/main/resources/application.properties`
3. **CORS**: Backend configurado para aceitar requisições do frontend
4. **API**: Endpoints REST documentados em `cantinabelval/ROTAS_API.md`

## 📋 Funcionalidades

### Para Alunos
- ✅ Sistema de login e cadastro
- ✅ Catálogo de produtos por categoria
- ✅ Carrinho de compras
- ✅ Histórico de pedidos
- ✅ Edição de perfil
- ✅ Central de ajuda

### Para Funcionários/Escola
- ✅ Dashboard administrativo
- ✅ Gerenciamento de produtos
- ✅ Controle de categorias
- ✅ Histórico detalhado de vendas
- ✅ Upload de imagens de produtos

### Mobile (Flutter)
- ✅ Interface nativa para Android/iOS
- ✅ Todas as funcionalidades do sistema web
- ✅ Design responsivo e moderno

## 🛠️ Tecnologias

### Backend
- **Spring Boot 3.x**
- **JPA/Hibernate**
- **MySQL**
- **Maven**
- **Java 17+**

### Frontend
- **React 18**
- **Vite**
- **CSS3**
- **Axios**
- **React Router**

### Mobile
- **Flutter**
- **Dart**
- **HTTP Client**
- **Provider State Management**

### Banco de Dados
- **MySQL 8.0+**

## 📊 Status do Projeto

- ✅ Backend API completa e funcional
- ✅ Frontend React responsivo
- ✅ Aplicativo mobile Flutter
- ✅ Banco de dados estruturado
- ✅ Sistema de autenticação
- ✅ CRUD completo de produtos
- ✅ Carrinho de compras funcional
- ✅ Upload de imagens
- ✅ Histórico de pedidos

## 🔗 Endpoints Principais

- `POST /usuarios/login` - Login
- `POST /usuarios/cadastrar` - Cadastro
- `GET /produtos` - Listar produtos
- `POST /produtos` - Criar produto
- `GET /categorias` - Listar categorias
- `POST /pedidos` - Criar pedido
- `GET /pedidos/usuario/{id}` - Histórico do usuário

## 👥 Equipe

Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC).

## 📄 Licença

Este projeto é acadêmico e desenvolvido para fins educacionais.

---

**Sistema de Cantina Online** - Facilitando a gestão e compra de produtos na cantina escolar! 🍎📚