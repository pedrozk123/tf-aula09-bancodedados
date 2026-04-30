Exercício 1:

use loja_virtual

db.produtos.insertOne({ nome: "Smartphone Galaxy S24", preco: 5999.00, categoria: "Eletrônicos", estoque: 15 })

db.produtos.insertMany([
  { nome: "Fritadeira Air Fryer", preco: 450.00, categoria: "Eletrodomésticos", estoque: 20 },
  { nome: "Bola de Basquete Wilson", preco: 180.00, categoria: "Esportes", estoque: 50 }
])

db.produtos.find().pretty()

exercício 2:

db.produtos.find()

db.produtos.find({ preco: { $gt: 100 } })

db.produtos.find({ categoria: "Eletrônicos" })

db.produtos.find({}, { nome: 1, preco: 1, _id: 0 })

Exercício 3:

db.produtos.updateOne(
  { nome: "Smartphone Galaxy S24" },
  { $set: { preco: 6499.00 } }
)

db.produtos.updateMany(
  {}, 
  { $set: { estoque: 10 } }
)

db.produtos.updateMany(
  { categoria: "Roupas" },
  { $set: { promocao: true } }
)

Exercício 4:

db.produtos.deleteOne({ nome: "Fritadeira Air Fryer" })

db.produtos.deleteMany({ categoria: "Esportes" })   
