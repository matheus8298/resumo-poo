# Resumo Essencial de POO para Estudo

## 1. O que é POO?

Programação Orientada a Objetos é um **paradigma de programação** que organiza o software em torno de **objetos**, que são instâncias de **classes**. Em vez de pensar só em funções e dados separados, você modela o sistema como entidades com **estado** (atributos) e **comportamento** (métodos).

**Objetivo principal:** aproximar o código do mundo real, facilitando reuso, manutenção e organização.

**Principais vantagens:**
- Código mais organizado e reutilizável.
- Encapsulamento e proteção do estado interno.
- Facilidade para modelar sistemas complexos.
- Herança e polimorfismo reduzem duplicação.
- Melhor trabalho em equipe e manutenção.

---

## 2. Classe e Objeto

| Conceito | Definição |
| :--- | :--- |
| **Classe** | É o **molde/projeto** que define atributos e métodos. |
| **Objeto** | É uma **instância concreta** de uma classe. |
| **Atributo** | Característica/propriedade do objeto (estado). |
| **Método** | Ação/comportamento do objeto. |
| **Instância** | Objeto criado a partir de uma classe com `new`. |

**Exemplo em PHP:**
```php
class Pessoa {
    public string $nome;
    public int $idade;

    public function apresentar(): string {
        return "Olá, meu nome é {$this->nome}";
    }
}

$pessoa = new Pessoa();
$pessoa->nome = "Ana";
$pessoa->idade = 30;
echo $pessoa->apresentar();
```

---

## 3. Os 4 Pilares da POO

### 3.1 Encapsulamento
Protege o estado interno do objeto, expondo apenas o necessário. Usa **modificadores de acesso** e métodos públicos para acessar dados privados.

**Exemplo:**
```php
class Conta {
    private float $saldo = 0;

    public function depositar(float $valor): void {
        if ($valor > 0) {
            $this->saldo += $valor;
        }
    }

    public function getSaldo(): float {
        return $this->saldo;
    }
}
```

### 3.2 Herança
Permite criar uma classe nova reaproveitando outra. A classe filha **herda** atributos e métodos da classe mãe.

- Relação **“é um”**: `Cachorro` é um `Animal`.
- Em PHP: `extends`.
- Pode sobrescrever métodos.
- Herança múltipla de classes não é suportada em PHP; use interfaces/traits.

```php
class Animal {
    public function comer(): void {
        echo "Comendo...";
    }
}

class Cachorro extends Animal {
    public function latir(): void {
        echo "Au au!";
    }
}
```

### 3.3 Polimorfismo
Permite tratar objetos diferentes de forma uniforme. Um mesmo método pode ter comportamentos diferentes conforme o objeto.

**Sobrescrita (override):** a classe filha reimplementa um método da mãe.
```php
class Animal {
    public function falar(): string { return "..."; }
}

class Gato extends Animal {
    public function falar(): string { return "Miau"; }
}

class Cachorro extends Animal {
    public function falar(): string { return "Au"; }
}

function emitirSom(Animal $animal): void {
    echo $animal->falar();
}
```

**Sobrecarga (overload):** mesmo nome de método com parâmetros diferentes. Em PHP, não há sobrecarga clássica; usa-se parâmetros opcionais ou métodos mágicos.

### 3.4 Abstração
Consiste em **esconder detalhes complexos** e expor apenas o essencial. É implementada com **classes abstratas** e **interfaces**.

```php
abstract class Forma {
    abstract public function area(): float;
}

class Retangulo extends Forma {
    public function __construct(
        private float $base,
        private float $altura
    ) {}

    public function area(): float {
        return $this->base * $this->altura;
    }
}
```

---

## 4. Modificadores de Acesso

| Modificador | Acesso |
| :--- | :--- |
| `public` | Acessível de qualquer lugar. |
| `protected` | Acessível na classe e nas subclasses. |
| `private` | Acessível apenas dentro da própria classe. |

**Boas práticas:** atributos geralmente `private` ou `protected`; métodos de acesso `public`.

---

## 5. Construtor e Destrutor

- **Construtor:** método executado ao criar o objeto. Em PHP: `__construct()`.
- **Destrutor:** método executado quando o objeto é destruído. Em PHP: `__destruct()`.

```php
class Usuario {
    public function __construct(private string $nome) {}

    public function getNome(): string {
        return $this->nome;
    }
}

$u = new Usuario("Carlos");
```

---

## 6. Getters e Setters

São métodos públicos para **ler** e **alterar** atributos privados com controle.

```php
class Produto {
    private float $preco;

    public function setPreco(float $preco): void {
        if ($preco >= 0) {
            $this->preco = $preco;
        }
    }

    public function getPreco(): float {
        return $this->preco;
    }
}
```

---

## 7. Classe Abstrata vs Interface

| Característica | Classe Abstrata | Interface |
| :--- | :--- | :--- |
| Pode ter atributos? | Sim | Não |
| Pode ter métodos concretos? | Sim | Não (em PHP tradicional) |
| Herança múltipla? | Não | Sim |
| Relação | “é um” | “contrato/capacidade” |
| Uso | Base parcial para subclasses | Definir contrato |

**Exemplo de interface:**
```php
interface Pagavel {
    public function pagar(float $valor): void;
}
```

---

## 8. Relacionamentos entre Objetos

| Relacionamento | Significado | Exemplo |
| :--- | :--- | :--- |
| **Associação** | Um objeto conhece/usa outro. | `Pedido` tem `Cliente`. |
| **Agregação** | Todo-parte fraca; a parte pode existir sem o todo. | `Turma` e `Aluno`. |
| **Composição** | Todo-parte forte; a parte depende do todo. | `Casa` e `Comodo`. |
| **Dependência** | Uso temporário de outro objeto. | Método recebe `Relatorio`. |
| **Herança** | Relação “é um”. | `Cachorro` é `Animal`. |
| **Realização** | Classe implementa interface. | `Conta` implementa `Pagavel`. |

**Regra prática:** prefira **composição** em vez de herança quando o relacionamento for “tem um”.

---

## 9. Membros Estáticos, `final`, `this`, `self`, `parent`

- **`static`:** pertence à classe, não ao objeto. Acesso com `Classe::membro`.
- **`final`:** impede herança da classe ou sobrescrita do método.
- **`$this`:** refere-se ao objeto atual.
- **`self::`:** refere-se à classe atual.
- **`parent::`:** refere-se à classe mãe.

```php
class Contador {
    private static int $total = 0;

    public static function incrementar(): void {
        self::$total++;
    }

    public static function getTotal(): int {
        return self::$total;
    }
}
```

---

## 10. Traits (PHP)

Traits são mecanismos de **reuso de código** sem herança múltipla. Permitem compartilhar métodos entre classes.

```php
trait Loggable {
    public function log(string $msg): void {
        echo "[LOG] $msg";
    }
}

class Servico {
    use Loggable;
}
```

---

## 11. Namespaces e Autoload

- **Namespace:** organiza classes e evita conflitos de nome.
- **Autoload:** carrega classes automaticamente. Em PHP, usa-se Composer/PSR-4.

```php
namespace App\Models;

class Usuario {}
```

---

## 12. Exceções

Exceções tratam erros de forma orientada a objetos.

```php
try {
    throw new Exception("Erro ao processar");
} catch (Exception $e) {
    echo $e->getMessage();
} finally {
    echo "Finalizando...";
}
```

**Boas práticas:** crie exceções específicas para o domínio.

---

## 13. SOLID (resumo)

| Princípio | Ideia |
| :--- | :--- |
| **S** — Single Responsibility | Uma classe deve ter uma única responsabilidade. |
| **O** — Open/Closed | Aberta para extensão, fechada para modificação. |
| **L** — Liskov Substitution | Subclasses devem substituir a classe mãe sem quebrar. |
| **I** — Interface Segregation | Interfaces pequenas e específicas. |
| **D** — Dependency Inversion | Dependa de abstrações, não de implementações. |

---

## 14. Boas Práticas em POO

1. **Encapsule** atributos; evite acesso direto.
2. **Prefira composição** a herança quando possível.
3. **Classes com uma responsabilidade**.
4. **Nomes claros** para classes, métodos e atributos.
5. **Evite métodos gigantes**; divida responsabilidades.
6. **Use interfaces** para definir contratos.
7. **Mantenha baixo acoplamento e alta coesão**.
8. **Não exponha detalhes internos** desnecessariamente.
9. **Trate exceções** de forma adequada.
10. **Escreva testes** para classes e comportamentos.

---

## 15. Exemplo Prático Completo (PHP)

```php
interface Pagavel {
    public function pagar(float $valor): void;
}

abstract class Pessoa {
    public function __construct(
        protected string $nome
    ) {}

    public function getNome(): string {
        return $this->nome;
    }
}

class Cliente extends Pessoa implements Pagavel {
    private float $saldo = 0;

    public function pagar(float $valor): void {
        if ($valor <= $this->saldo) {
            $this->saldo -= $valor;
            echo "Pagamento realizado.";
        } else {
            echo "Saldo insuficiente.";
        }
    }

    public function depositar(float $valor): void {
        $this->saldo += $valor;
    }
}

$cliente = new Cliente("Ana");
$cliente->depositar(100);
$cliente->pagar(50);
```

## 16. Glossário Rápido

| Termo | Significado |
| :--- | :--- |
| **Classe** | Molde para criar objetos. |
| **Objeto** | Instância de uma classe. |
| **Instância** | Objeto criado com `new`. |
| **Atributo** | Dado/propriedade do objeto. |
| **Método** | Comportamento/ação do objeto. |
| **Encapsulamento** | Proteger estado interno. |
| **Herança** | Reutilizar comportamento de outra classe. |
| **Polimorfismo** | Mesma interface, comportamentos diferentes. |
| **Abstração** | Esconder detalhes e expor o essencial. |
| **Interface** | Contrato que classes devem implementar. |
| **Classe abstrata** | Classe que não pode ser instanciada diretamente. |
| **Composição** | Relação forte todo-parte. |
| **Agregação** | Relação fraca todo-parte. |
| **Acoplamento** | Grau de dependência entre classes. |
| **Coesão** | Grau de foco/responsabilidade de uma classe. |