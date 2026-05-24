# Sistema de Gerenciamento de Compras — Documento de Design

> Documento de orientação geral para desenvolvimento.
> Baseado no Projeto 2 do enunciado (App de Conferência de Compras por Imagem), adaptado para stack React Native + NestJS + SQLite.

---

## 1. Visão Geral

Aplicativo mobile que permite ao usuário:

- Tirar foto de produtos na prateleira (gôndola);
- Criar itens em listas de compras a partir dessas fotos;
- Informar valor unitário e quantidade;
- Calcular automaticamente o total da compra;
- Adicionar, editar e remover itens;
- Conferir, no caixa, se o valor cobrado bate com o valor da prateleira.

O foco do projeto é o **gerenciamento de compras**: o usuário monta sua lista enquanto anda pelo mercado, e usa o app no caixa pra conferir se foi cobrado certo.

---

## 2. Stack Tecnológica

| Camada | Tecnologia | Observação |
|---|---|---|
| Mobile | React Native (Expo) | Expo facilita câmera, image picker e file system |
| Backend | NestJS (Node.js + TypeScript) | API REST |
| ORM | TypeORM ou Prisma | TypeORM tem integração nativa com Nest |
| Banco | SQLite | Arquivo `database.sqlite` no backend |
| Armazenamento de imagens | Diretório local do backend (`/uploads`) | Servido via rota estática |
| Autenticação | JWT (Passport.js) | Token enviado em `Authorization: Bearer ...` |
| Validação | class-validator + class-transformer | Decorators nos DTOs |
| Câmera/imagem | expo-camera, expo-image-picker, expo-image-manipulator | Pra captura e tratamento |
| HTTP no app | Axios ou Fetch | Axios facilita interceptors pro JWT |

### Por que NestJS

- Estrutura modular clara (módulo → controller → service → repository), boa de defender em apresentação;
- TypeScript em todo o stack se você usar TS no React Native também;
- Decorators e injeção de dependência tornam o código quase autodocumentado;
- Multer integrado pra upload de arquivos;
- Guards e Pipes pra autenticação e validação de forma desacoplada.

### Por que SQLite no backend (e não no celular)

SQLite normalmente é embarcado no app, mas como você quer um backend separado, faz mais sentido usar SQLite *no servidor* — fonte única de verdade, sem precisar sincronizar estado entre dispositivo e nuvem. É leve, não precisa instalar nada (é só um arquivo), e o TypeORM trata ele como qualquer outro banco relacional.

---

## 3. Arquitetura

```
┌──────────────────────┐         HTTP/JSON          ┌───────────────────────┐
│   App React Native   │ ─────────────────────────► │   API NestJS          │
│                      │ ◄───────────────────────── │                       │
│  - Telas             │      JWT no header         │  - AuthModule         │
│  - Câmera            │                            │  - UsersModule        │
│  - Image manipulator │                            │  - ListsModule        │
│  - AsyncStorage      │                            │  - ItemsModule        │
│    (token JWT)       │                            │  - UploadsModule      │
└──────────────────────┘                            └──────────┬────────────┘
                                                               │
                                                               ▼
                                                    ┌──────────────────────┐
                                                    │  SQLite (TypeORM)    │
                                                    │  + /uploads (fs)     │
                                                    └──────────────────────┘
```

---

## 4. Modelo de Dados

### Entidades

**User**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | gerado pelo backend |
| nome | string | |
| email | string (unique) | |
| senhaHash | string | bcrypt |
| criadoEm | datetime | |

**ShoppingList**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | |
| nome | string | ex.: "Compra do mês — Outubro" |
| usuarioId | uuid (FK → User) | dono da lista |
| criadoEm | datetime | |

**ShoppingItem**
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | |
| listaId | uuid (FK → ShoppingList) | |
| nome | string | nome do produto |
| imagemUrl | string | caminho relativo, ex.: `/uploads/abc123.jpg` |
| valorUnitario | decimal(10,2) | |
| quantidade | int | |
| valorTotal | decimal(10,2) | calculado: valor × quantidade |
| precoConferidoCaixa | decimal(10,2) nullable | preenchido na conferência no caixa |
| criadoEm | datetime | |

### Relacionamentos

- Um `User` tem várias `ShoppingList`s.
- Uma `ShoppingList` tem vários `ShoppingItem`s.
- Cada item pertence a exatamente uma lista, e indiretamente a um usuário.

**Regra de isolamento:** Em toda consulta, filtrar pelo `usuarioId` extraído do JWT. Usuário A nunca pode ler/alterar dados do usuário B.

---

## 5. Estrutura do Backend (NestJS)

```
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── auth/
│   │   ├── auth.module.ts
│   │   ├── auth.controller.ts        # POST /auth/register, POST /auth/login
│   │   ├── auth.service.ts
│   │   ├── jwt.strategy.ts
│   │   └── jwt-auth.guard.ts
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.service.ts
│   │   └── user.entity.ts
│   ├── lists/
│   │   ├── lists.module.ts
│   │   ├── lists.controller.ts       # CRUD de listas
│   │   ├── lists.service.ts
│   │   ├── list.entity.ts
│   │   └── dto/
│   │       ├── create-list.dto.ts
│   │       └── update-list.dto.ts
│   ├── items/
│   │   ├── items.module.ts
│   │   ├── items.controller.ts       # CRUD de itens
│   │   ├── items.service.ts
│   │   ├── item.entity.ts
│   │   └── dto/
│   │       ├── create-item.dto.ts
│   │       └── update-item.dto.ts
│   └── uploads/
│       ├── uploads.module.ts
│       └── uploads.controller.ts     # POST /uploads (multipart), GET /uploads/:file
├── uploads/                          # diretório físico das imagens
├── database.sqlite                   # arquivo do banco
├── package.json
└── tsconfig.json
```

---

## 6. Endpoints da API

Todos os endpoints (exceto `/auth/*`) exigem header `Authorization: Bearer <token>`.

### Autenticação
| Método | Rota | Body | Resposta |
|---|---|---|---|
| POST | `/auth/register` | `{ nome, email, senha }` | `{ id, nome, email }` |
| POST | `/auth/login` | `{ email, senha }` | `{ access_token, user }` |

### Listas
| Método | Rota | Descrição |
|---|---|---|
| GET | `/lists` | Lista as listas do usuário logado |
| POST | `/lists` | Cria nova lista. Body: `{ nome }` |
| GET | `/lists/:id` | Detalhes da lista (incluindo itens) |
| PATCH | `/lists/:id` | Renomeia |
| DELETE | `/lists/:id` | Remove lista e seus itens |

### Itens
| Método | Rota | Descrição |
|---|---|---|
| GET | `/lists/:listaId/items` | Itens da lista |
| POST | `/lists/:listaId/items` | Cria item. Body: `{ nome, imagemUrl, valorUnitario, quantidade }` |
| PATCH | `/items/:id` | Atualiza qualquer campo (quantidade, valor, preço no caixa) |
| DELETE | `/items/:id` | Remove item |

### Uploads
| Método | Rota | Descrição |
|---|---|---|
| POST | `/uploads` | multipart/form-data, campo `file`. Retorna `{ url: "/uploads/abc123.jpg" }` |
| GET | `/uploads/:filename` | Serve a imagem |

**Fluxo recomendado:** o app primeiro faz `POST /uploads` com a foto tratada → recebe a URL → manda essa URL no `POST /lists/:listaId/items`. Mais simples do que upload multipart misturado com dados.

---

## 7. Estrutura do Frontend (React Native + Expo)

```
mobile/
├── App.tsx
├── src/
│   ├── api/
│   │   ├── client.ts                 # instância axios + interceptor JWT
│   │   ├── auth.ts
│   │   ├── lists.ts
│   │   └── items.ts
│   ├── contexts/
│   │   └── AuthContext.tsx           # guarda usuário e token
│   ├── navigation/
│   │   └── AppNavigator.tsx          # stack: Login / Home / Lista / Câmera / NovoItem
│   ├── screens/
│   │   ├── LoginScreen.tsx
│   │   ├── RegisterScreen.tsx
│   │   ├── HomeScreen.tsx            # listagem de listas
│   │   ├── ListDetailScreen.tsx      # itens + total + edição
│   │   ├── CameraScreen.tsx          # captura da foto
│   │   ├── NewItemScreen.tsx         # form: nome, valor, quantidade
│   │   └── CheckoutScreen.tsx        # conferência no caixa
│   ├── components/
│   │   ├── ItemCard.tsx
│   │   ├── TotalBar.tsx
│   │   └── PriceInput.tsx
│   ├── utils/
│   │   ├── imageProcessor.ts         # resize + compress com expo-image-manipulator
│   │   └── currency.ts               # formatação BRL
│   └── storage/
│       └── token.ts                  # AsyncStorage do JWT
```

---

## 8. Mapeamento Rotinas do Enunciado → Implementação

### Rotina 1 — Login e Autenticação (0,5 pt)
- **Backend:** `AuthModule` com bcrypt + JWT. Validação de email/senha via DTO.
- **Mobile:** `LoginScreen` + `RegisterScreen`. Token salvo em `AsyncStorage`. `AuthContext` controla redirecionamento. Tela de lista exige token válido (guard de rota).
- **Tratamento de erros:** campo vazio, email inválido (regex), credenciais erradas (mostrar Alert).

### Rotina 2 — Captura e Tratamento da Imagem (0,5 pt)
- **Captura:** `expo-camera` na `CameraScreen`.
- **Tratamento:** `expo-image-manipulator`:
  ```ts
  const processed = await ImageManipulator.manipulateAsync(
    uri,
    [{ resize: { width: 800 } }],
    { compress: 0.7, format: ImageManipulator.SaveFormat.JPEG }
  );
  ```
- **Upload:** `POST /uploads` com FormData. Salva URL retornada no estado.

### Rotina 3 — Cadastro de Itens (0,75 pt)
- **NewItemScreen:** form com nome, valor unitário, quantidade. `valorTotal` é calculado em tempo real no app, mas também é recalculado no backend antes de salvar (não confiar no cliente).
- **Validação:** valor > 0, quantidade ≥ 1, nome não vazio.
- **Associação ao usuário:** o backend pega o `usuarioId` do JWT, valida que a lista pertence a ele, e só então cria o item.

### Rotina 4 — Gerenciamento e Cálculo do Total (0,75 pt)
- **ListDetailScreen:** `FlatList` de `ItemCard`s.
- **Edição:** apertar no card abre modal com quantidade/valor editáveis → `PATCH /items/:id`.
- **Remoção:** swipe pra deletar ou botão de lixeira → `DELETE /items/:id`.
- **Total geral:** computado no app via `items.reduce((acc, i) => acc + i.valorTotal, 0)`. Mostrado no `TotalBar` fixo no rodapé.
- **Conferência no caixa (extra, casa com o tema):** `CheckoutScreen` percorre os itens e permite digitar o preço cobrado; destaca em vermelho onde houve divergência.

---

## 9. Setup Inicial — Passo a Passo

### Backend
```bash
npm i -g @nestjs/cli
nest new backend
cd backend
npm i @nestjs/typeorm typeorm sqlite3
npm i @nestjs/jwt @nestjs/passport passport passport-jwt
npm i bcrypt class-validator class-transformer
npm i -D @types/bcrypt @types/passport-jwt
npm i @nestjs/platform-express multer
npm i -D @types/multer
```

Configurar TypeORM no `app.module.ts`:
```ts
TypeOrmModule.forRoot({
  type: 'sqlite',
  database: 'database.sqlite',
  entities: [User, ShoppingList, ShoppingItem],
  synchronize: true, // só em dev! em prod usar migrations
})
```

### Mobile
```bash
npx create-expo-app mobile -t blank-typescript
cd mobile
npx expo install expo-camera expo-image-picker expo-image-manipulator
npx expo install @react-native-async-storage/async-storage
npm i axios
npm i @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

### Conexão app ↔ backend em dev
- Backend rodando em `http://localhost:3000`.
- No Expo, o celular **não** acessa `localhost` do PC. Use o IP da sua máquina na rede local (ex.: `http://192.168.0.10:3000`) ou `ngrok` pra expor.
- Em `client.ts`:
  ```ts
  export const api = axios.create({ baseURL: 'http://192.168.0.10:3000' });
  ```

---

## 10. Cronograma Sugerido (1–2 semanas)

| Dia | Tarefa |
|---|---|
| 1 | Setup backend + entidades + auth (register/login funcionando via Insomnia/Postman) |
| 2 | Setup mobile + telas de login/registro + AuthContext |
| 3 | CRUD de listas no backend + tela Home no app |
| 4 | Upload de imagens no backend (Multer + rota estática) |
| 5 | Câmera + image manipulator + upload no app |
| 6 | CRUD de itens no backend + NewItemScreen no app |
| 7 | ListDetailScreen com edição/remoção + cálculo do total |
| 8 | CheckoutScreen (conferência no caixa) |
| 9 | Polimento visual, validações, tratamento de erros |
| 10 | Testes manuais, README, gravação de vídeo demo |

---

## 11. Pontos de Atenção

- **Nunca confiar no cliente para cálculos críticos.** Recalcular `valorTotal` no backend.
- **Permissão da câmera:** pedir explicitamente com `Camera.requestCameraPermissionsAsync()` e tratar negação.
- **Tamanho das imagens:** sempre redimensionar antes do upload. Sem isso, foto de celular moderno tem 5–10 MB. Alvo: largura 800px e compressão 0.7 → tipicamente fica em 100–200 KB.
- **JWT expirado:** interceptor do axios deve redirecionar pro login se receber 401.
- **CORS no backend:** habilitar com `app.enableCors()` no `main.ts`.
- **Isolamento de dados:** toda query deve filtrar por `usuarioId`. Teste com dois usuários diferentes pra garantir.
- **Backup do `database.sqlite`:** versionar `.gitignore` pra não subir, mas guardar cópia no fim.

---

## 12. Checklist Final (antes de entregar)

- [ ] Registro e login funcionam, com tratamento de erro
- [ ] Token JWT é persistido e usado em todas as requests
- [ ] Câmera abre, tira foto, e imagem é tratada antes do upload
- [ ] Imagem aparece no backend em `/uploads` e é acessível via URL
- [ ] Item é criado com todos os campos e associado ao usuário
- [ ] Lista mostra todos os itens com imagem, valor, quantidade
- [ ] Editar quantidade atualiza o total da lista em tempo real
- [ ] Remover item funciona e atualiza o total
- [ ] Total geral está correto
- [ ] Usuário A não consegue ver listas/itens do usuário B
- [ ] README com instruções de setup
