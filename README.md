# Cavalheiros-de-Athena
Fazer missões e preservar as vidas delas
# Catálogo de bonecos disponíveis
bonecos = {
    "Seiya de Pégaso": {"preço": 120.0, "estoque": 5},
    "Shiryu de Dragão": {"preço": 130.0, "estoque": 3},
    "Hyoga de Cisne": {"preço": 125.0, "estoque": 4},
    "Shun de Andrômeda": {"preço": 115.0, "estoque": 6},
    "Ikki de Fênix": {"preço": 140.0, "estoque": 2}
}

# Carrinho de compras
carrinho = []

# Função para exibir os bonecos disponíveis
def mostrar_bonecos():
    print("\nBonecos disponíveis:")
    for nome, info in bonecos.items():
        print(f"- {nome}: R${info['preço']} ({info['estoque']} em estoque)")

# Função para adicionar boneco ao carrinho
def adicionar_ao_carrinho(nome):
    if nome in bonecos and bonecos[nome]["estoque"] > 0:
        carrinho.append(nome)
        bonecos[nome]["estoque"] -= 1
        print(f"{nome} adicionado ao carrinho!")
    else:
        print(f"{nome} está fora de estoque ou não existe.")

# Função para finalizar a compra
def finalizar_compra():
    total = sum(bonecos[n]["preço"] for n in carrinho)
    print("\nCompra finalizada!")
    print("Itens comprados:")
    for nome in carrinho:
        print(f"- {nome}: R${bonecos[nome]['preço']}")
    print(f"Total: R${total:.2f}")

# Exemplo de uso
mostrar_bonecos()
adicionar_ao_carrinho("Seiya de Pégaso")
adicionar_ao_carrinho("Ikki de Fênix")
finalizar_compra()
