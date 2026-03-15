# Projeto-xcode

Claro! Vou fornecer exemplos de código para os dois projetos que você pode usar no Xcode. 

# Projeto 1: Gerenciamento de Biblioteca

```swift
import Foundation

// Classe Livro
class Livro {
    var titulo: String
    var autor: String
    var anoPublicacao: Int
    
    init(titulo: String, autor: String, anoPublicacao: Int) {
        self.titulo = titulo
        self.autor = autor
        self.anoPublicacao = anoPublicacao
    }
    
    func exibirInformacoes() {
        print("Título: \(titulo), Autor: \(autor), Ano: \(anoPublicacao)")
    }
}

// Classe LivroInfantil
class LivroInfantil: Livro {
    var faixaEtaria: String
    
    init(titulo: String, autor: String, anoPublicacao: Int, faixaEtaria: String) {
        self.faixaEtaria = faixaEtaria
        super.init(titulo: titulo, autor: autor, anoPublicacao: anoPublicacao)
    }
    
    override func exibirInformacoes() {
        super.exibirInformacoes()
        print("Faixa Etária: \(faixaEtaria)")
    }
}

// Classe Usuario
class Usuario {
    var nome: String
    var emprestados: [Livro] = []
    
    init(nome: String) {
        self.nome = nome
    }
    
    func pegarEmprestado(livro: Livro) {
        emprestados.append(livro)
        print("\(nome) pegou o livro: \(livro.titulo)")
    }
}

// Classe Biblioteca
class Biblioteca {
    var livros: [Livro] = []
    var usuarios: [Usuario] = []
    
    func adicionarLivro(livro: Livro) {
        livros.append(livro)
    }
    
    func adicionarUsuario(usuario: Usuario) {
        usuarios.append(usuario)
    }
}

// Exemplo de uso
let biblioteca = Biblioteca()
let livro1 = Livro(titulo: "1984", autor: "George Orwell", anoPublicacao: 1949)
let livroInfantil = LivroInfantil(titulo: "O Pequeno Príncipe", autor: "Antoine de Saint-Exupéry", anoPublicacao: 1943, faixaEtaria: "5 a 10 anos")

biblioteca.adicionarLivro(livro1)
biblioteca.adicionarLivro(livroInfantil)

let usuario1 = Usuario(nome: "Alice")
biblioteca.adicionarUsuario(usuario1)

usuario1.pegarEmprestado(livro1)
livroInfantil.exibirInformacoes()
```

# Projeto 2: Controle de Transporte

```swift
import Foundation

// Classe Veiculo
class Veiculo {
    var modelo: String
    var marca: String
    var ano: Int
    private var necessitaManutencao: Bool = false
    
    init(modelo: String, marca: String, ano: Int) {
        self.modelo = modelo
        self.marca = marca
        self.ano = ano
    }
    
    func start() {
        print("\(marca) \(modelo) está ligado.")
    }
    
    func stop() {
        print("\(marca) \(modelo) está desligado.")
    }
    
    func manutencao() {
        necessitaManutencao = false
        print("\(marca) \(modelo) teve a manutenção realizada.")
    }
}

// Classe Carro
class Carro: Veiculo {
    func abrirPortas() {
        print("As portas do carro \(modelo) estão abertas.")
    }
    
    override func manutencao() {
        super.manutencao()
        // Exemplo adicional que você poderia querer implementar
    }
}

// Classe Moto
class Moto: Veiculo {
    func fazerManobra() {
        print("A moto \(modelo) fez uma manobra.")
    }
}

// Exemplo de uso
let carro = Carro(modelo: "Fusca", marca: "Volkswagen", ano: 1970)
let moto = Moto(modelo: "CB450", marca: "Honda", ano: 1972)

carro.start()
carro.abrirPortas()
carro.manutencao()

moto.start()
moto.fazerManobra()
```

# Dicas para Uso

1. Copie e cole o código em arquivos separados no Xcode para cada projeto.
2. Execute as partes que deseja testar, utilizando o Playgrounds ou criando um projeto em Swift.
3. Sinta-se livre para modificar e expandir os exemplos conforme necessário!
