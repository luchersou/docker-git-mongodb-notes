# 🍃 Manual de MongoDB — do Básico ao Avançado

> Guia prático e progressivo. Os exemplos usam o **mongosh** (shell oficial). Cada nível assume que você já domina o anterior.

## Índice

- [Nível 1 — Fundamentos](#nível-1--fundamentos)
  - [1.1 O que é MongoDB](#11-o-que-é-mongodb)
  - [1.2 SQL x MongoDB](#12-sql-x-mongodb)
  - [1.3 Documentos, BSON e tipos de dados](#13-documentos-bson-e-tipos-de-dados)
  - [1.4 Instalação (Docker, local ou Atlas)](#14-instalação-docker-local-ou-atlas)
  - [1.5 Primeiros comandos no mongosh](#15-primeiros-comandos-no-mongosh)
- [Nível 2 — CRUD](#nível-2--crud)
  - [2.1 Create — inserindo documentos](#21-create--inserindo-documentos)
  - [2.2 Read — consultando](#22-read--consultando)
  - [2.3 Update — atualizando](#23-update--atualizando)
  - [2.4 Delete — removendo](#24-delete--removendo)
- [Nível 3 — Operadores](#nível-3--operadores)
  - [3.1 Operadores de comparação](#31-operadores-de-comparação)
  - [3.2 Operadores lógicos](#32-operadores-lógicos)
  - [3.3 Operadores de elemento e avaliação](#33-operadores-de-elemento-e-avaliação)
  - [3.4 Consultas em arrays e documentos aninhados](#34-consultas-em-arrays-e-documentos-aninhados)
  - [3.5 Operadores de atualização](#35-operadores-de-atualização)
- [Nível 4 — Índices e performance](#nível-4--índices-e-performance)
  - [4.1 Por que índices](#41-por-que-índices)
  - [4.2 Tipos de índice](#42-tipos-de-índice)
  - [4.3 explain()](#43-explain)
  - [4.4 Regra ESR para índices compostos](#44-regra-esr-para-índices-compostos)
- [Nível 5 — Aggregation Pipeline](#nível-5--aggregation-pipeline)
  - [5.1 Conceito](#51-conceito)
  - [5.2 Estágios principais](#52-estágios-principais)
  - [5.3 Exemplos práticos](#53-exemplos-práticos)
  - [5.4 $lookup — "joins"](#54-lookup--joins)
  - [5.5 Estágios avançados](#55-estágios-avançados)
- [Nível 6 — Modelagem de dados](#nível-6--modelagem-de-dados)
- [Nível 7 — Avançado](#nível-7--avançado)
  - [7.1 Validação de schema](#71-validação-de-schema)
  - [7.2 Transações](#72-transações)
  - [7.3 Replica Sets](#73-replica-sets)
  - [7.4 Sharding](#74-sharding)
  - [7.5 Segurança](#75-segurança)
  - [7.6 Backup e restauração](#76-backup-e-restauração)
  - [7.7 Change Streams](#77-change-streams)
  - [7.8 Usando com Node.js (driver e Mongoose)](#78-usando-com-nodejs-driver-e-mongoose)
  - [7.9 Otimização de queries — checklist](#79-otimização-de-queries--checklist)
- [Cheat sheet final](#cheat-sheet-final)

---

## Nível 1 — Fundamentos

### 1.1 O que é MongoDB

MongoDB é um banco de dados **NoSQL orientado a documentos**. Em vez de tabelas com linhas e colunas fixas, ele guarda **documentos** em formato parecido com JSON, dentro de **coleções**.

Vantagens:
- **Schema flexível:** documentos da mesma coleção podem ter campos diferentes.
- **Modelo natural** para objetos da aplicação (sem precisar de muitos JOINs).
- **Escala horizontal** nativa (sharding) e **alta disponibilidade** (replica sets).

Quando talvez **não** usar: dados muito relacionais com muitas transações entre várias entidades (ex.: sistema contábil complexo) — um banco relacional pode ser mais simples.

### 1.2 SQL x MongoDB

| SQL | MongoDB |
|---|---|
| Database | Database |
| Tabela | Coleção (*collection*) |
| Linha | Documento |
| Coluna | Campo |
| Primary key | `_id` (criado automaticamente) |
| JOIN | Documentos embutidos ou `$lookup` |
| `GROUP BY` | Aggregation pipeline (`$group`) |

### 1.3 Documentos, BSON e tipos de dados

```js
{
  _id: ObjectId("65a1f0c2e4b0a1b2c3d4e5f6"),
  nome: "Ana Souza",
  idade: 28,
  ativo: true,
  salario: NumberDecimal("4500.50"),
  criadoEm: ISODate("2026-01-15T10:00:00Z"),
  habilidades: ["JavaScript", "MongoDB"],      // array
  endereco: {                                   // documento embutido
    cidade: "São Paulo",
    uf: "SP"
  },
  gerente: null
}
```

Internamente os documentos são armazenados em **BSON** (JSON binário), que tem mais tipos que JSON:

| Tipo | Exemplo |
|---|---|
| String | `"texto"` |
| Int32 / Int64 / Double | `NumberInt(10)`, `NumberLong(10)`, `3.14` |
| Decimal128 | `NumberDecimal("9.99")` — use para dinheiro |
| Boolean | `true` |
| Date | `new Date()`, `ISODate("2026-01-01")` |
| ObjectId | `ObjectId()` |
| Array | `[1, 2, 3]` |
| Object | `{ a: 1 }` |
| Null | `null` |

**ObjectId:** 12 bytes contendo o *timestamp* de criação + valor aleatório + contador. `ObjectId().getTimestamp()` retorna a data.

Limite: **16 MB por documento**.

### 1.4 Instalação (Docker, local ou Atlas)

**Docker (mais rápido):**

```bash
docker run -d --name mongo -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=secret \
  -v mongo-data:/data/db mongo:7

docker exec -it mongo mongosh -u admin -p secret
```

**Local:** instale o *MongoDB Community Server* e o *mongosh* pelo site oficial.

**Nuvem:** **MongoDB Atlas** tem um plano gratuito (M0). Crie o cluster, libere seu IP e copie a *connection string*.

**GUI:** **MongoDB Compass** (oficial) para visualizar dados, montar agregações e ver planos de execução.

Connection string:

```
mongodb://usuario:senha@host:27017/banco?authSource=admin
mongodb+srv://usuario:senha@cluster0.xxxxx.mongodb.net/banco   ← Atlas
```

### 1.5 Primeiros comandos no mongosh

```js
show dbs                     // lista bancos
use escola                   // seleciona (cria ao inserir o 1º dado)
db                           // banco atual
show collections             // lista coleções

db.createCollection("alunos")
db.alunos.drop()             // apaga a coleção
db.dropDatabase()            // apaga o banco atual ⚠️

db.alunos.countDocuments()
db.stats()
cls                          // limpa a tela
exit
```

---

## Nível 2 — CRUD

Vamos usar uma coleção `alunos` como exemplo.

### 2.1 Create — inserindo documentos

```js
db.alunos.insertOne({ nome: "Ana", idade: 20, curso: "Computação", nota: 8.5 })

db.alunos.insertMany([
  { nome: "Bruno",  idade: 22, curso: "Direito",    nota: 6.0, ativo: true },
  { nome: "Carla",  idade: 19, curso: "Computação", nota: 9.2, ativo: true,
    materias: ["Cálculo", "Algoritmos"] },
  { nome: "Diego",  idade: 25, curso: "Medicina",   nota: 7.4, ativo: false,
    endereco: { cidade: "Recife", uf: "PE" } }
])
```

`insertMany` é **ordenado** por padrão: para no primeiro erro. Com `{ ordered: false }` ele continua inserindo os demais.

### 2.2 Read — consultando

```js
db.alunos.find()                                  // todos
db.alunos.find({ curso: "Computação" })           // filtro por igualdade
db.alunos.findOne({ nome: "Ana" })                // primeiro que bater
db.alunos.find({ curso: "Computação", ativo: true })   // AND implícito

// Projeção: escolher campos (1 = mostrar, 0 = esconder)
db.alunos.find({}, { nome: 1, nota: 1, _id: 0 })

// Ordenar, limitar, pular
db.alunos.find().sort({ nota: -1 })               // -1 desc, 1 asc
db.alunos.find().sort({ curso: 1, nota: -1 })
db.alunos.find().limit(3)
db.alunos.find().sort({ nome: 1 }).skip(10).limit(10)   // paginação

// Contar
db.alunos.countDocuments({ ativo: true })

// Valores distintos
db.alunos.distinct("curso")

// Campos aninhados usam "ponto" (entre aspas)
db.alunos.find({ "endereco.uf": "PE" })
```

> Paginação com `skip` fica lenta em páginas altas. Para grandes volumes, prefira paginar por cursor: `find({ _id: { $gt: ultimoId } }).limit(10)`.

### 2.3 Update — atualizando

```js
// Atualiza o primeiro que bater
db.alunos.updateOne(
  { nome: "Ana" },               // filtro
  { $set: { nota: 9.0 } }        // alteração
)

// Atualiza todos que baterem
db.alunos.updateMany(
  { curso: "Computação" },
  { $set: { departamento: "Exatas" } }
)

// Substitui o documento inteiro (exceto _id)
db.alunos.replaceOne({ nome: "Bruno" }, { nome: "Bruno", idade: 23, curso: "Direito" })

// Upsert: atualiza se existir, insere se não existir
db.alunos.updateOne(
  { nome: "Eva" },
  { $set: { idade: 21, curso: "Física" } },
  { upsert: true }
)

// Atualiza e retorna o documento
db.alunos.findOneAndUpdate(
  { nome: "Ana" },
  { $inc: { nota: 0.5 } },
  { returnDocument: "after" }
)
```

> ⚠️ Sem operador (`$set` etc.), `updateOne` dá erro; `replaceOne` substitui tudo. Cuidado para não apagar campos sem querer.

### 2.4 Delete — removendo

```js
db.alunos.deleteOne({ nome: "Eva" })
db.alunos.deleteMany({ ativo: false })
db.alunos.deleteMany({})                     // apaga TODOS os documentos ⚠️
db.alunos.findOneAndDelete({ nome: "Bruno" })
```

> Dica: rode o `find` com o mesmo filtro **antes** do `delete` para conferir o que será apagado.

---

## Nível 3 — Operadores

### 3.1 Operadores de comparação

| Operador | Significado | Exemplo |
|---|---|---|
| `$eq` | igual | `{ idade: { $eq: 20 } }` |
| `$ne` | diferente | `{ curso: { $ne: "Direito" } }` |
| `$gt` / `$gte` | maior / maior ou igual | `{ nota: { $gte: 7 } }` |
| `$lt` / `$lte` | menor / menor ou igual | `{ idade: { $lt: 21 } }` |
| `$in` | está na lista | `{ curso: { $in: ["Direito", "Medicina"] } }` |
| `$nin` | não está na lista | `{ curso: { $nin: ["Direito"] } }` |

```js
// Intervalo
db.alunos.find({ nota: { $gte: 7, $lte: 9 } })
```

### 3.2 Operadores lógicos

```js
// AND (explícito) — útil quando há dois filtros no mesmo campo
db.alunos.find({ $and: [ { nota: { $gte: 7 } }, { idade: { $lt: 22 } } ] })

// OR
db.alunos.find({ $or: [ { curso: "Direito" }, { nota: { $gte: 9 } } ] })

// NOR — nenhuma das condições
db.alunos.find({ $nor: [ { ativo: false }, { nota: { $lt: 5 } } ] })

// NOT
db.alunos.find({ nota: { $not: { $gte: 7 } } })   // inclui docs sem o campo nota
```

### 3.3 Operadores de elemento e avaliação

```js
db.alunos.find({ endereco: { $exists: true } })     // tem o campo
db.alunos.find({ idade: { $type: "int" } })         // pelo tipo BSON

db.alunos.find({ nome: { $regex: /^a/i } })         // começa com "a" (case-insensitive)
db.alunos.find({ nome: /na$/ })                     // forma curta

// $expr: compara campos do mesmo documento
db.pedidos.find({ $expr: { $gt: ["$valorPago", "$valorTotal"] } })

// Resto da divisão
db.alunos.find({ idade: { $mod: [2, 0] } })         // idades pares
```

**Busca textual** (precisa de índice de texto):

```js
db.artigos.createIndex({ titulo: "text", corpo: "text" }, { default_language: "portuguese" })
db.artigos.find({ $text: { $search: "docker mongodb -mysql" } })
          .sort({ score: { $meta: "textScore" } })
```

> Para busca de texto avançada (fuzzy, autocomplete, relevância), o Atlas oferece o **Atlas Search** (`$search`).

### 3.4 Consultas em arrays e documentos aninhados

```js
db.alunos.find({ materias: "Cálculo" })                       // array contém o valor
db.alunos.find({ materias: { $all: ["Cálculo", "Algoritmos"] } })   // contém todos
db.alunos.find({ materias: { $size: 2 } })                    // tamanho exato
db.alunos.find({ "materias.0": "Cálculo" })                   // posição específica

// Array de objetos
// { provas: [ { materia: "Cálculo", nota: 8 }, { materia: "Física", nota: 5 } ] }

// ⚠️ Sem $elemMatch: as condições podem bater em elementos DIFERENTES
db.alunos.find({ "provas.materia": "Física", "provas.nota": { $gte: 7 } })

// ✅ $elemMatch: as condições valem para o MESMO elemento
db.alunos.find({ provas: { $elemMatch: { materia: "Física", nota: { $gte: 7 } } } })

// Projeção de array
db.alunos.find({}, { materias: { $slice: 2 } })               // só os 2 primeiros
```

Documentos aninhados: `{ endereco: { cidade: "Recife", uf: "PE" } }` como filtro exige **igualdade exata do objeto inteiro, inclusive a ordem dos campos**. Prefira a notação de ponto: `{ "endereco.cidade": "Recife" }`.

### 3.5 Operadores de atualização

**Campos:**

| Operador | Efeito | Exemplo |
|---|---|---|
| `$set` | define valor | `{ $set: { nota: 10 } }` |
| `$unset` | remove o campo | `{ $unset: { gerente: "" } }` |
| `$inc` | incrementa | `{ $inc: { visitas: 1, estoque: -2 } }` |
| `$mul` | multiplica | `{ $mul: { preco: 1.1 } }` |
| `$rename` | renomeia campo | `{ $rename: { "nome": "nomeCompleto" } }` |
| `$min` / `$max` | atualiza só se menor / maior | `{ $max: { recorde: 95 } }` |
| `$currentDate` | data atual | `{ $currentDate: { atualizadoEm: true } }` |
| `$setOnInsert` | só define em upsert que insere | `{ $setOnInsert: { criadoEm: new Date() } }` |

**Arrays:**

| Operador | Efeito |
|---|---|
| `$push` | adiciona elemento |
| `$addToSet` | adiciona só se não existir (sem duplicar) |
| `$pop` | remove o último (`1`) ou o primeiro (`-1`) |
| `$pull` | remove elementos que batem com a condição |
| `$pullAll` | remove todos os valores listados |

```js
db.alunos.updateOne({ nome: "Carla" }, { $push: { materias: "Física" } })
db.alunos.updateOne({ nome: "Carla" }, { $addToSet: { materias: "Física" } })   // não duplica
db.alunos.updateOne({ nome: "Carla" }, { $push: { materias: { $each: ["Química", "Biologia"] } } })

// $push com $each + $sort + $slice: manter só as 5 maiores notas
db.alunos.updateOne({ nome: "Ana" }, {
  $push: { notas: { $each: [9.5], $sort: -1, $slice: 5 } }
})

db.alunos.updateOne({ nome: "Carla" }, { $pull: { materias: "Física" } })
db.alunos.updateOne({ nome: "Ana" }, { $pull: { notas: { $lt: 5 } } })
db.alunos.updateOne({ nome: "Carla" }, { $pop: { materias: 1 } })
```

**Operadores posicionais** (atualizar elementos dentro de arrays):

```js
// $ — o primeiro elemento que bateu no filtro
db.alunos.updateOne(
  { nome: "Ana", "provas.materia": "Física" },
  { $set: { "provas.$.nota": 8 } }
)

// $[] — todos os elementos
db.alunos.updateMany({}, { $inc: { "provas.$[].nota": 1 } })

// $[id] + arrayFilters — elementos que atendem a uma condição
db.alunos.updateMany(
  {},
  { $set: { "provas.$[p].recuperacao": true } },
  { arrayFilters: [ { "p.nota": { $lt: 6 } } ] }
)
```

**Update com pipeline** (usa valores de outros campos):

```js
db.alunos.updateMany({}, [
  { $set: { nomeCurso: { $concat: ["$nome", " - ", "$curso"] } } }
])
```

---

## Nível 4 — Índices e performance

### 4.1 Por que índices

Sem índice, o MongoDB faz um **COLLSCAN** (lê todos os documentos). Com índice, ele faz um **IXSCAN** (busca numa estrutura B-tree ordenada), muito mais rápido.

Custo: índices ocupam memória/disco e **deixam as escritas mais lentas** (cada insert/update atualiza os índices). Crie os que suas consultas realmente usam.

```js
db.alunos.createIndex({ nome: 1 })                 // 1 asc, -1 desc
db.alunos.getIndexes()
db.alunos.dropIndex("nome_1")
db.alunos.createIndex({ email: 1 }, { unique: true, name: "idx_email" })
```

O `_id` já tem índice único automaticamente.

### 4.2 Tipos de índice

| Tipo | Exemplo | Uso |
|---|---|---|
| Campo único | `{ nome: 1 }` | filtros/ordenação por um campo |
| Composto | `{ curso: 1, nota: -1 }` | filtros por vários campos |
| Multikey | `{ materias: 1 }` | campos de array (automático) |
| Texto | `{ titulo: "text" }` | `$text` |
| Geoespacial | `{ local: "2dsphere" }` | `$near`, `$geoWithin` |
| Hashed | `{ userId: "hashed" }` | chave de sharding |
| Wildcard | `{ "atributos.$**": 1 }` | campos dinâmicos |

Opções:

```js
// Único
db.usuarios.createIndex({ email: 1 }, { unique: true })

// TTL: apaga documentos automaticamente após X segundos
db.sessoes.createIndex({ criadoEm: 1 }, { expireAfterSeconds: 3600 })

// Parcial: indexa só parte dos documentos
db.pedidos.createIndex({ cliente: 1 }, { partialFilterExpression: { status: "ativo" } })

// Sparse: ignora docs sem o campo
db.usuarios.createIndex({ telefone: 1 }, { sparse: true })

// Collation: busca sem diferenciar maiúsculas/acentos
db.usuarios.createIndex({ nome: 1 }, { collation: { locale: "pt", strength: 1 } })
```

**Prefixo de índice composto:** o índice `{ a: 1, b: 1, c: 1 }` atende consultas por `a`, `a+b`, `a+b+c` — mas **não** só por `b` ou só por `c`.

**Covered query:** se o filtro e a projeção usam apenas campos do índice (e `_id: 0`), o MongoDB responde só com o índice, sem ler os documentos — o mais rápido possível.

### 4.3 explain()

```js
db.alunos.find({ curso: "Computação" }).sort({ nota: -1 }).explain("executionStats")
```

O que observar:

| Campo | Ideal |
|---|---|
| `winningPlan.stage` | `IXSCAN` (não `COLLSCAN`) |
| `totalDocsExamined` | próximo de `nReturned` |
| `totalKeysExamined` | próximo de `nReturned` |
| estágio `SORT` | evitar (significa ordenação em memória) |
| `executionTimeMillis` | baixo |

Outras ferramentas: **profiler** (`db.setProfilingLevel(1, { slowms: 100 })` e depois `db.system.profile.find()`), `db.currentOp()`, e o *Performance Advisor* do Atlas.

### 4.4 Regra ESR para índices compostos

Ordene os campos do índice composto como:

1. **E**quality — campos com filtro de igualdade
2. **S**ort — campos de ordenação
3. **R**ange — campos com filtro de intervalo (`$gt`, `$lt`, `$in`...)

```js
// Consulta:
db.pedidos.find({ status: "pago", valor: { $gt: 100 } }).sort({ data: -1 })

// Índice ideal (ESR):
db.pedidos.createIndex({ status: 1, data: -1, valor: 1 })
```

---

## Nível 5 — Aggregation Pipeline

### 5.1 Conceito

Uma agregação é uma **sequência de estágios**: os documentos passam por cada estágio, que filtra, transforma ou agrupa, e entrega o resultado ao próximo — como um pipe no terminal.

```js
db.colecao.aggregate([
  { $match: { ... } },    // estágio 1
  { $group: { ... } },    // estágio 2
  { $sort:  { ... } }     // estágio 3
])
```

Dentro dos estágios, `"$campo"` (com cifrão, entre aspas) significa **o valor do campo**.

### 5.2 Estágios principais

| Estágio | Equivalente SQL | Função |
|---|---|---|
| `$match` | `WHERE` | filtra |
| `$project` | `SELECT` | escolhe/cria campos |
| `$addFields` / `$set` | — | adiciona campos mantendo os outros |
| `$unset` | — | remove campos |
| `$group` | `GROUP BY` | agrupa e calcula |
| `$sort` | `ORDER BY` | ordena |
| `$limit` / `$skip` | `LIMIT` / `OFFSET` | paginação |
| `$unwind` | — | "explode" um array em vários documentos |
| `$lookup` | `JOIN` | junta com outra coleção |
| `$count` | `COUNT(*)` | conta |
| `$out` / `$merge` | `INSERT INTO ... SELECT` | grava o resultado em coleção |

Acumuladores do `$group`: `$sum`, `$avg`, `$min`, `$max`, `$first`, `$last`, `$push`, `$addToSet`, `$count`.

Expressões úteis: `$concat`, `$toUpper`, `$substr`, `$add`, `$subtract`, `$multiply`, `$divide`, `$round`, `$cond`, `$ifNull`, `$switch`, `$dateToString`, `$year`, `$month`, `$size`, `$filter`, `$map`, `$reduce`.

### 5.3 Exemplos práticos

Coleção `vendas`:

```js
db.vendas.insertMany([
  { produto: "Notebook", categoria: "Eletrônicos", preco: 4000, qtd: 2, data: ISODate("2026-01-10"), cliente: "Ana" },
  { produto: "Mouse",    categoria: "Eletrônicos", preco: 80,   qtd: 5, data: ISODate("2026-01-12"), cliente: "Bruno" },
  { produto: "Cadeira",  categoria: "Móveis",      preco: 900,  qtd: 1, data: ISODate("2026-02-03"), cliente: "Ana" },
  { produto: "Mesa",     categoria: "Móveis",      preco: 1500, qtd: 1, data: ISODate("2026-02-20"), cliente: "Carla" }
])
```

**Faturamento por categoria:**

```js
db.vendas.aggregate([
  { $group: {
      _id: "$categoria",
      faturamento: { $sum: { $multiply: ["$preco", "$qtd"] } },
      itens: { $sum: "$qtd" },
      ticketMedio: { $avg: "$preco" }
  }},
  { $sort: { faturamento: -1 } }
])
```

**Faturamento por mês, só de 2026:**

```js
db.vendas.aggregate([
  { $match: { data: { $gte: ISODate("2026-01-01"), $lt: ISODate("2027-01-01") } } },
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$data" } },
      total: { $sum: { $multiply: ["$preco", "$qtd"] } }
  }},
  { $sort: { _id: 1 } }
])
```

**Projeção com campos calculados e condicionais:**

```js
db.vendas.aggregate([
  { $project: {
      _id: 0,
      produto: { $toUpper: "$produto" },
      total: { $multiply: ["$preco", "$qtd"] },
      faixa: { $cond: { if: { $gte: ["$preco", 1000] }, then: "premium", else: "padrão" } }
  }}
])
```

**Top clientes:**

```js
db.vendas.aggregate([
  { $group: { _id: "$cliente", gasto: { $sum: { $multiply: ["$preco", "$qtd"] } }, compras: { $sum: 1 } } },
  { $sort: { gasto: -1 } },
  { $limit: 3 },
  { $project: { _id: 0, cliente: "$_id", gasto: 1, compras: 1 } }
])
```

**$unwind** — contar quantos alunos fazem cada matéria:

```js
db.alunos.aggregate([
  { $unwind: "$materias" },
  { $group: { _id: "$materias", alunos: { $sum: 1 } } },
  { $sort: { alunos: -1 } }
])
```

### 5.4 $lookup — "joins"

```js
// pedidos: { _id, clienteId, total }   clientes: { _id, nome, email }
db.pedidos.aggregate([
  { $lookup: {
      from: "clientes",          // coleção a juntar
      localField: "clienteId",   // campo em pedidos
      foreignField: "_id",       // campo em clientes
      as: "cliente"              // resultado (sempre um array)
  }},
  { $unwind: "$cliente" },       // transforma o array de 1 elemento em objeto
  { $project: { total: 1, "cliente.nome": 1 } }
])
```

**$lookup com pipeline** (condições e filtros extras):

```js
db.clientes.aggregate([
  { $lookup: {
      from: "pedidos",
      let: { id: "$_id" },
      pipeline: [
        { $match: { $expr: { $eq: ["$clienteId", "$$id"] }, status: "pago" } },
        { $sort: { data: -1 } },
        { $limit: 3 }
      ],
      as: "ultimosPedidos"
  }}
])
```

> Crie índice no `foreignField` (ex.: `pedidos.clienteId`) — senão cada documento faz um scan na outra coleção.

### 5.5 Estágios avançados

**$facet** — várias agregações em paralelo sobre os mesmos dados (ótimo para páginas com filtros + contagem):

```js
db.vendas.aggregate([
  { $match: { categoria: "Eletrônicos" } },
  { $facet: {
      resultados: [ { $sort: { preco: -1 } }, { $skip: 0 }, { $limit: 10 } ],
      total:      [ { $count: "quantidade" } ],
      porCliente: [ { $group: { _id: "$cliente", n: { $sum: 1 } } } ]
  }}
])
```

**$bucket** — agrupar em faixas:

```js
db.vendas.aggregate([
  { $bucket: {
      groupBy: "$preco",
      boundaries: [0, 100, 1000, 5000],
      default: "acima",
      output: { quantidade: { $sum: 1 }, produtos: { $push: "$produto" } }
  }}
])
```

**$setWindowFields** — funções de janela (total acumulado, ranking, médias móveis):

```js
db.vendas.aggregate([
  { $setWindowFields: {
      partitionBy: "$categoria",
      sortBy: { data: 1 },
      output: {
        acumulado: { $sum: { $multiply: ["$preco", "$qtd"] }, window: { documents: ["unbounded", "current"] } },
        ranking:   { $rank: {} }
      }
  }}
])
```

Outros: `$graphLookup` (hierarquias/árvores), `$sample` (amostra aleatória), `$replaceRoot` / `$replaceWith`, `$unionWith`, `$sortByCount`, `$densify`, `$fill`.

**Gravar resultado:**

```js
{ $merge: { into: "relatorio_mensal", on: "_id", whenMatched: "replace", whenNotMatched: "insert" } }
```

**Performance da agregação:**
- Coloque `$match` e `$sort` **no início** para usar índices.
- Use `$project`/`$unset` cedo para reduzir o tamanho dos documentos.
- Cada estágio tem limite de 100 MB de RAM; para volumes grandes use `{ allowDiskUse: true }`.
- `explain` também funciona: `db.vendas.explain("executionStats").aggregate([...])`.

---

## Nível 6 — Modelagem de dados

Princípio central: **modele de acordo com como a aplicação lê e escreve os dados**, não pela "forma normalizada". *Dados acessados juntos devem ficar juntos.*

**Embutir (embed) x Referenciar:**

| Embutir | Referenciar |
|---|---|
| relação "contém" (pedido → itens) | entidades independentes |
| dados lidos sempre juntos | dados lidos separadamente |
| 1:1 ou 1:poucos | 1:muitos grande ou N:N |
| filho não faz sentido sozinho | filho é compartilhado por vários pais |
| leitura em uma só consulta | evita duplicação e documentos gigantes |

**Relacionamentos:**

```js
// 1:1 — embutir
{ _id: 1, nome: "Ana", perfil: { bio: "...", avatar: "..." } }

// 1:poucos — embutir array
{ _id: 1, nome: "Ana", enderecos: [ { tipo: "casa", cidade: "SP" }, { tipo: "trabalho", cidade: "RJ" } ] }

// 1:muitos — referência no filho
// posts:       { _id: 10, titulo: "..." }
// comentarios: { _id: 99, postId: 10, texto: "..." }

// N:N — array de referências
// alunos: { _id: 1, nome: "Ana", cursosIds: [101, 102] }
// cursos: { _id: 101, titulo: "MongoDB" }
```

**Padrões de modelagem (schema design patterns):**

| Padrão | Ideia | Exemplo |
|---|---|---|
| **Subset** | embute só os itens mais usados; o resto em outra coleção | últimas 10 avaliações no produto |
| **Extended Reference** | copia alguns campos da entidade referenciada | pedido guarda `cliente: { _id, nome }` |
| **Computed** | guarda valores pré-calculados | `totalAvaliacoes`, `mediaNota` atualizados com `$inc` |
| **Bucket** | agrupa muitos pontos pequenos num documento | leituras de sensor por hora |
| **Outlier** | trata exceções (ex.: celebridade com milhões de seguidores) separadamente | flag `temExcesso: true` |
| **Attribute** | atributos variáveis viram array chave/valor indexável | `specs: [{ k: "cor", v: "azul" }]` |
| **Polymorphic** | tipos diferentes na mesma coleção com campo `tipo` | `produtos` com livros e eletrônicos |
| **Schema Versioning** | campo `schemaVersion` para migrações graduais | `{ schemaVersion: 2, ... }` |
| **Tree** | hierarquias com `parent`, `ancestors` ou caminho | categorias aninhadas |

**Antipadrões a evitar:**
- **Arrays sem limite** (*unbounded arrays*): crescem até estourar os 16 MB e ficam lentos.
- **Coleções demais** ou **índices demais**.
- **Documentos inchados** com dados raramente usados.
- **Normalizar tudo** como em SQL e depois fazer `$lookup` em toda consulta.

> Duplicar dados é aceitável no MongoDB quando o ganho de leitura compensa — mas planeje como manter as cópias atualizadas.

---

## Nível 7 — Avançado

### 7.1 Validação de schema

O schema é flexível, mas você pode impor regras com JSON Schema:

```js
db.createCollection("usuarios", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["nome", "email", "idade"],
      properties: {
        nome:  { bsonType: "string", minLength: 2 },
        email: { bsonType: "string", pattern: "^.+@.+\\..+$" },
        idade: { bsonType: "int", minimum: 0, maximum: 130 },
        papel: { enum: ["admin", "usuario"] }
      }
    }
  },
  validationLevel: "strict",     // ou "moderate" (só valida docs novos/válidos)
  validationAction: "error"      // ou "warn" (só registra no log)
})

// Alterar em coleção existente
db.runCommand({ collMod: "usuarios", validator: { $jsonSchema: { /* ... */ } } })
```

### 7.2 Transações

Operações em **um único documento** já são atômicas. Para alterar **vários documentos/coleções** de forma atômica, use transações (exigem replica set ou cluster sharded — o Atlas já é).

```js
const session = db.getMongo().startSession()
const contas = session.getDatabase("banco").contas

session.startTransaction()
try {
  contas.updateOne({ _id: "A" }, { $inc: { saldo: -100 } })
  contas.updateOne({ _id: "B" }, { $inc: { saldo:  100 } })
  session.commitTransaction()
} catch (e) {
  session.abortTransaction()
  throw e
} finally {
  session.endSession()
}
```

> Transações têm custo. Se você precisa delas o tempo todo, revise a modelagem — talvez os dados devam ficar no mesmo documento.

**Read/Write concerns:**
- `writeConcern: { w: "majority" }` → confirma só depois que a maioria do replica set gravou (durabilidade).
- `readConcern: "majority"` → lê apenas dados confirmados pela maioria.
- `readPreference: "secondaryPreferred"` → lê de réplicas secundárias (pode estar levemente desatualizado).

### 7.3 Replica Sets

Um **replica set** é um grupo de servidores com os mesmos dados:

- **Primary:** recebe todas as escritas.
- **Secondaries:** replicam o *oplog* do primary; podem servir leituras.
- Se o primary cai, há uma **eleição** automática e um secondary assume (alta disponibilidade).
- Mínimo recomendado: **3 membros**.

```js
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" }
  ]
})
rs.status()
rs.conf()
```

Connection string: `mongodb://mongo1,mongo2,mongo3/app?replicaSet=rs0`

### 7.4 Sharding

**Sharding** distribui os dados de uma coleção entre vários servidores (*shards*) — escala horizontal para volumes que não cabem em uma máquina.

Componentes: **shards** (cada um é um replica set), **config servers** (metadados) e **mongos** (roteador ao qual a aplicação se conecta).

```js
sh.enableSharding("app")
sh.shardCollection("app.pedidos", { clienteId: "hashed" })
sh.status()
```

**A escolha da shard key é crítica** (e difícil de mudar):
- Alta **cardinalidade** (muitos valores distintos).
- Boa **distribuição** das escritas (evite chaves crescentes como data/ObjectId puro → "hot shard").
- Presente nas consultas mais frequentes (senão a consulta vai a todos os shards — *scatter-gather*).

### 7.5 Segurança

```js
use admin
db.createUser({
  user: "app_user",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "app" } ]
})

db.createUser({ user: "relatorios", pwd: passwordPrompt(), roles: [ { role: "read", db: "app" } ] })
db.getUsers()
db.grantRolesToUser("relatorios", [ { role: "read", db: "outro" } ])
db.dropUser("relatorios")
```

Checklist:
- **Habilite autenticação** (nunca exponha um MongoDB sem senha na internet).
- **Princípio do menor privilégio:** usuário da aplicação só com `readWrite` no banco dela.
- Use **TLS** nas conexões e restrinja IPs (`bindIp`, firewall, IP Access List do Atlas).
- Guarde a connection string em variáveis de ambiente, nunca no código.
- **NoSQL Injection:** nunca passe objetos vindos do usuário direto no filtro. Ex.: login com `{ senha: { "$ne": null } }` passaria. Valide tipos (`typeof senha === "string"`) ou use bibliotecas de sanitização/validação (Zod, Joi, `express-mongo-sanitize`).

### 7.6 Backup e restauração

```bash
# Dump binário (BSON)
mongodump --uri="mongodb://admin:secret@localhost:27017" --db=app --out=./backup
mongorestore --uri="mongodb://admin:secret@localhost:27017" ./backup
mongorestore --uri="..." --drop ./backup     # apaga as coleções antes de restaurar

# Arquivo único compactado
mongodump --uri="..." --archive=app.gz --gzip
mongorestore --uri="..." --archive=app.gz --gzip

# Export/import em JSON ou CSV (uma coleção)
mongoexport --uri="..." --db=app --collection=alunos --out=alunos.json --jsonArray
mongoimport --uri="..." --db=app --collection=alunos --file=alunos.json --jsonArray
mongoexport --uri="..." --db=app --collection=alunos --type=csv --fields=nome,nota --out=alunos.csv
```

Em produção, prefira backups contínuos com *point-in-time recovery* (Atlas Backup, snapshots de disco ou Ops Manager).

### 7.7 Change Streams

Escute alterações em tempo real (requer replica set):

```js
const stream = db.pedidos.watch([ { $match: { operationType: "insert" } } ])
while (stream.hasNext()) {
  printjson(stream.next())
}
```

Usos: notificações, sincronizar com cache/busca (Elasticsearch, Redis), auditoria, arquiteturas orientadas a eventos.

### 7.8 Usando com Node.js (driver e Mongoose)

**Driver oficial:**

```js
import { MongoClient, ObjectId } from "mongodb";

const client = new MongoClient(process.env.MONGO_URL);
await client.connect();                       // crie UMA conexão e reutilize (pool)
const db = client.db("app");
const alunos = db.collection("alunos");

await alunos.insertOne({ nome: "Ana", nota: 9 });
const lista = await alunos.find({ nota: { $gte: 7 } }).sort({ nota: -1 }).toArray();
await alunos.updateOne({ _id: new ObjectId(id) }, { $set: { nota: 10 } });
```

**Mongoose (ODM com schema e validação):**

```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGO_URL);

const alunoSchema = new mongoose.Schema({
  nome:  { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  nota:  { type: Number, min: 0, max: 10 },
  curso: { type: mongoose.Schema.Types.ObjectId, ref: "Curso" }
}, { timestamps: true });                     // createdAt / updatedAt automáticos

const Aluno = mongoose.model("Aluno", alunoSchema);

await Aluno.create({ nome: "Ana", email: "ANA@x.com", nota: 9 });
const aprovados = await Aluno.find({ nota: { $gte: 7 } }).populate("curso").lean();
```

> `.lean()` retorna objetos JS simples (mais rápido) quando você não precisa dos métodos do Mongoose.

### 7.9 Otimização de queries — checklist

1. Rode `explain("executionStats")` nas consultas importantes — sem `COLLSCAN` em coleções grandes.
2. Crie índices compostos seguindo a regra **ESR**.
3. Use **projeção** para trazer só os campos necessários.
4. Evite `$regex` sem âncora `^` (não usa índice de forma eficiente) e `$where`/JavaScript.
5. Evite `$nin` / `$ne` como filtro principal (pouco seletivos).
6. Pagine por cursor (`_id > último`) em vez de `skip` alto.
7. Na agregação: `$match`/`$sort` primeiro, `$project` cedo, índice no campo do `$lookup`.
8. Use `bulkWrite` para muitas escritas de uma vez.
9. Mantenha o **working set** (dados + índices usados com frequência) cabendo na RAM.
10. Monitore: profiler, `db.serverStatus()`, `mongostat`, `mongotop`, Atlas Performance Advisor.

```js
db.alunos.bulkWrite([
  { insertOne: { document: { nome: "Fábio" } } },
  { updateOne: { filter: { nome: "Ana" }, update: { $inc: { nota: 1 } } } },
  { deleteOne: { filter: { nome: "Bruno" } } }
], { ordered: false })
```

---

## Cheat sheet final

```js
// Navegação
show dbs | use banco | show collections | db.colecao.drop()

// CRUD
db.c.insertOne({}) | db.c.insertMany([])
db.c.find(filtro, projecao).sort({}).skip(n).limit(n) | db.c.findOne({})
db.c.updateOne(filtro, { $set: {} }) | db.c.updateMany(...) | { upsert: true }
db.c.deleteOne(filtro) | db.c.deleteMany(filtro)
db.c.countDocuments(filtro) | db.c.distinct("campo")

// Operadores de consulta
$eq $ne $gt $gte $lt $lte $in $nin | $and $or $not $nor
$exists $type $regex $expr | $all $size $elemMatch

// Operadores de atualização
$set $unset $inc $mul $rename $min $max $currentDate $setOnInsert
$push $addToSet $pop $pull $each $slice $sort | $ $[] $[id] + arrayFilters

// Índices
db.c.createIndex({ a: 1, b: -1 }, { unique: true }) | db.c.getIndexes() | .explain("executionStats")

// Agregação
db.c.aggregate([ { $match }, { $group }, { $sort }, { $project }, { $lookup }, { $unwind }, { $facet } ])

// Backup
mongodump / mongorestore | mongoexport / mongoimport
```
