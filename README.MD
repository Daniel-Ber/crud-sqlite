# 📱 CRUD SQLite – Ionic + Angular

Este projeto consiste no desenvolvimento de um aplicativo híbrido utilizando **Ionic** e **Angular**, com persistência local através do **SQLite**. Ele foi criado como atividade prática para consolidar:

- Estruturação de rotas no Ionic/Angular  
- Lazy Loading  
- Criação de páginas e componentes  
- Uso do Capacitor  
- Integração com SQLite  
- Implementação de um CRUD completo  

Todo o funcionamento esperado pelo professor foi implementado com sucesso.

---

## ✅ Objetivos da Atividade

A atividade solicitava:

- ✔️ Criar um projeto Ionic com estrutura modular  
- ✔️ Implementar a página `/users`  
- ✔️ Configurar rotas com lazy loading  
- ✔️ Integrar o banco de dados SQLite usando Capacitor  
- ✔️ Implementar CRUD completo (Create, Read, Update, Delete)  
- ✔️ Corrigir quaisquer erros de módulos/rotas  
- ✔️ Gerar build e sincronizar com o Capacitor  


---

## 🧭 Rotas

| Rota      | Descrição                               |
|-----------|-------------------------------------------|
| `/home`   | Página inicial                            |
| `/users`  | Tela de listagem e gerenciamento de usuários |

As rotas foram configuradas com **lazy loading**, reduzindo o tamanho do bundle inicial.

---

## 💾 Banco de Dados (SQLite)

O projeto utiliza **Capacitor SQLite**, garantindo persistência mesmo após fechar o app.

Funcionalidades implementadas:

- ➕ Criar usuários  
- 📄 Listar usuários  
- ✏️ Editar usuários  
- ❌ Remover usuários  

---

## 🛠️ Comandos Utilizados

### Criar o projeto
```bash
ionic start crud-sqlite blank
```
### Criar a página Users 
```ionic generate page pages/users```
### GerarBuild 
``` ionic build ```
### Sincronizador o Capacitor 
```npx cap sync```

## Execução 
### Rodar no navegador 
```ionic serve```
### Abrir no Android Studio / Xcode
```npx cap open android       npx cap open ios ```