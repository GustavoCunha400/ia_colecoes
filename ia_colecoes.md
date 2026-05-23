Quais as boas práticas no uso de listas em dart? 
Resposta rápida

Em Dart, listas (List) são extremamente usadas, especialmente em Flutter. Algumas boas práticas ajudam bastante em performance, legibilidade e segurança do código.

1. Prefira listas tipadas

Evite:

var items = [];

Prefira:

List<String> items = [];

ou:

final List<String> items = [];

Isso:

evita erros em runtime
melhora autocomplete
deixa o código mais claro
2. Use final sempre que possível

Se a referência da lista não muda:

final users = <String>[];

Você ainda pode modificar os elementos:

users.add('João');

Mas não pode reatribuir:

users = []; // erro

Isso reduz bugs e deixa a intenção explícita.

3. Prefira .map, .where, .any, .every

Evite loops manuais quando houver operações funcionais.

Ruim:

List<String> ativos = [];

for (var u in users) {
  if (u.active) {
    ativos.add(u.name);
  }
}

Melhor:

final ativos = users
    .where((u) => u.active)
    .map((u) => u.name)
    .toList();

Mais legível e expressivo.

4. Cuidado com listas mutáveis compartilhadas

Evite:

final listaA = [1, 2, 3];
final listaB = listaA;

listaB.add(4);

listaA também será alterada.

Prefira copiar:

final listaB = List.of(listaA);

ou:

final listaB = [...listaA];
5. Use listas imutáveis quando possível

Muito útil em arquitetura limpa e gerenciamento de estado.

final numeros = List.unmodifiable([1, 2, 3]);

Tentativas de alteração geram erro.

No Flutter isso evita muitos bugs de rebuild/state.

6. Evite .length dentro de loops

Ruim:

for (int i = 0; i < lista.length; i++) {

Melhor:

for (final item in lista) {

Mais limpo e geralmente mais eficiente.

7. Prefira const para listas constantes
const cores = ['red', 'blue'];

Benefícios:

otimização de memória
compile-time constants
melhora performance no Flutter
8. Evite dynamic

Ruim:

List<dynamic> dados = [];

Melhor:

List<Usuario> dados = [];

dynamic elimina a segurança de tipos do Dart.

9. Use Set quando precisar evitar duplicados

Muita gente usa List sem necessidade.

Ruim:

final emails = <String>[];

Melhor:

final emails = <String>{};

Set:

evita duplicados automaticamente
possui buscas mais rápidas
10. Use .cast<T>() com cuidado

Evite cast desnecessário:

final nomes = dados.cast<String>();

Prefira garantir tipagem desde a origem.

11. Evite modificar listas durante iteração

Ruim:

for (var item in lista) {
  lista.remove(item);
}

Pode gerar erro.

Prefira:

lista.removeWhere((item) => item.inativo);
12. Para performance: use List.generate
final numeros = List.generate(1000, (i) => i);

Mais eficiente e idiomático.

13. Em Flutter: cuidado com listas em build()

Evite criar listas pesadas dentro do build.

Ruim:

Widget build(BuildContext context) {
  final items = lista.map(...).toList();
}

Prefira memoização ou processamento fora do build quando possível.

14. Use spread operator (...) com moderação

Muito útil:

final lista = [
  ...admins,
  ...users,
];

Mas em listas enormes pode gerar cópias desnecessárias.

15. Conheça a diferença entre filled e generate
List.filled(3, []);

⚠️ Isso cria referências para o MESMO objeto.

Melhor:

List.generate(3, (_) => []);
Exemplo idiomático completo
final usuariosAtivos = usuarios
    .where((u) => u.ativo)
    .map((u) => u.nome)
    .toList(growable: false);

Características:

tipado
funcional
imutável no tamanho
legível
performático
Regra prática simples

Use:

List → ordem importa
Set → unicidade importa
Map → chave/valor importa

Se quiser, também posso mostrar:

boas práticas específicas para listas no Flutter
performance avançada de List vs Set
armadilhas comuns em entrevistas Dart
diferenças entre List, Iterable e Queue
padrões funcionais idiomáticos em Dart moderno
otimizações para apps Flutter grandes
Que práticas posso adotar para trazer uma melhor performance ao usar listas em dart?

Para melhorar performance com listas em Dart, o principal é evitar cópias desnecessárias, reduzir alocações de memória e escolher a estrutura correta (List, Set, Map, Queue, etc.).

1. Use growable: false quando a lista não muda

Listas growable podem realocar memória várias vezes.

Melhor para performance:

final numeros = List<int>.filled(1000, 0, growable: false);

ou:

final lista = [1, 2, 3].toList(growable: false);

Benefícios:

menos realocações
menos uso de memória
acesso mais previsível
2. Prefira for em loops críticos

map, where e forEach são elegantes, mas criam overhead.

Mais rápido:

for (int i = 0; i < lista.length; i++) {
  processar(lista[i]);
}

ou:

for (final item in lista) {
  processar(item);
}

Mais lento em cenários críticos:

lista.forEach(processar);
3. Evite .length sendo recalculado

Em loops muito grandes:

Ruim:

for (int i = 0; i < lista.length; i++) {}

Melhor:

for (int i = 0, len = lista.length; i < len; i++) {}
4. Evite criar listas temporárias

Ruim:

final ativos = users.where((u) => u.ativo).toList();

Se só for iterar:

for (final user in users.where((u) => u.ativo)) {

Assim evita uma nova lista na memória.

5. Use Set para buscas rápidas

Muita gente usa List.contains.

Ruim para listas grandes:

lista.contains(valor);

Complexidade:

List.contains → O(n)

Melhor:

final set = lista.toSet();
set.contains(valor);

Complexidade:

Set.contains → O(1) médio

Grande diferença em listas enormes.

6. Evite insert(0, item)

Isso desloca todos os elementos.

Ruim:

lista.insert(0, item);

Melhor:

usar add
ou usar Queue
import 'dart:collection';

final fila = Queue<int>();
fila.addFirst(1);
7. Prefira add ao invés de concatenação

Ruim:

lista = [...lista, novoItem];

Isso cria outra lista inteira.

Melhor:

lista.add(novoItem);
8. Evite spread (...) excessivo

Elegante:

final tudo = [...a, ...b];

Mas cria cópias.

Para listas enormes:

final tudo = List.of(a)..addAll(b);

Pode ser mais eficiente.

9. Use const sempre que possível
const dias = ['seg', 'ter', 'qua'];

Benefícios:

objeto criado uma única vez
reutilização em memória
menos garbage collector

Muito importante no Flutter.

10. Evite dynamic

Ruim:

List<dynamic> dados;

Melhor:

List<int> dados;

Tipagem forte ajuda:

otimizações do compilador
menos checagens em runtime
11. Use Uint8List para bytes

Ao trabalhar com:

imagens
sockets
arquivos
áudio

Evite:

List<int>

Prefira:

Uint8List

Import:

import 'dart:typed_data';

Muito mais performático e econômico.

12. Cuidado com .map().toList()

Isso percorre tudo e cria nova lista.

Ruim:

final nomes = users.map((u) => u.nome).toList();

Se for uso único:

for (final nome in users.map((u) => u.nome)) {
13. Reutilize listas quando possível

Evite:

while (true) {
  final lista = [];
}

Prefira:

final lista = [];

while (true) {
  lista.clear();
}

Reduz garbage collection.

14. Evite listas aninhadas gigantes

Ruim:

List<List<List<int>>>

Pode causar:

cache misses
consumo excessivo
pior locality

Às vezes um modelo linear é mais eficiente.

15. Para grandes volumes: use lazy evaluation

Iterable é lazy.

final resultado = lista
    .where((e) => e > 10)
    .map((e) => e * 2);

Nada executa até iterar.

Muito melhor que criar listas intermediárias.

16. Em Flutter: evite recriar listas no build

Ruim:

Widget build(context) {
  final itens = lista.map(...).toList();
}

Isso roda a cada rebuild.

Prefira:

cache
providers
memoização
computed values
17. Use capacidade inicial quando souber tamanho

Evita múltiplas expansões internas.

final lista = List<int>.filled(10000, 0);

Mais eficiente que:

final lista = <int>[];

for (...) {
  lista.add(valor);
}
18. Entenda complexidade das operações
Operação	Complexidade
add	O(1) amortizado
contains	O(n)
insert(0)	O(n)
remove	O(n)
acesso índice	O(1)

Isso ajuda MUITO em performance.

Exemplo altamente performático
final resultado = <int>[];

for (int i = 0, len = dados.length; i < len; i++) {
  final valor = dados[i];

  if (valor > 10) {
    resultado.add(valor * 2);
  }
}

Vantagens:

sem listas temporárias
sem closures
sem overhead funcional
cache-friendly
pouca alocação
Regra geral

Para máxima performance:

minimize alocações
minimize cópias
minimize closures
use estruturas corretas
evite recriar objetos
prefira tipagem forte
use lazy evaluation quando possível

Se quiser, também posso mostrar:

benchmark real entre for, map e forEach
como Dart gerencia listas internamente
impacto do garbage collector em listas
otimizações específicas do Flutter
diferenças de performance entre List, Set, Queue e Map
técnicas usadas em apps Flutter grandes e jogos Dart
O que não é recomendado fazer quando usado listas em dart? 

Existem vários padrões que funcionam em Dart, mas acabam gerando:

perda de performance
bugs difíceis
código difícil de manter
consumo excessivo de memória

Aqui estão os principais anti-patterns ao trabalhar com listas em Dart.

1. Usar List<dynamic>

Evite:

List<dynamic> dados = [];

Problemas:

perde segurança de tipos
erros aparecem só em runtime
pior autocomplete
código menos previsível

Prefira:

List<String> nomes = [];
2. Modificar a lista durante iteração

Ruim:

for (final item in lista) {
  lista.remove(item);
}

Pode gerar:

Concurrent modification error
comportamento inesperado

Melhor:

lista.removeWhere((item) => item.inativo);
3. Recriar listas desnecessariamente

Ruim:

lista = [...lista, novoItem];

Isso:

copia todos os elementos
cria nova lista
aumenta garbage collection

Melhor:

lista.add(novoItem);
4. Usar contains em listas gigantes

Ruim:

if (usuarios.contains(id))

List.contains é O(n).

Para grandes volumes:

final ids = usuarios.toSet();
5. Abusar de .map().toList()

Ruim:

final resultado = lista
    .map(transformar)
    .toList();

Problema:

cria nova lista inteira
aumenta uso de memória

Se só for iterar:

for (final item in lista.map(transformar)) {
6. Fazer processamento pesado dentro do build() no Flutter

Ruim:

Widget build(context) {
  final itens = lista.where(...).toList();
}

Isso executa a cada rebuild.

Em Flutter isso pode causar:

travamentos
frames perdidos
UI lenta
7. Usar insert(0, item) frequentemente

Ruim:

lista.insert(0, item);

Todos os elementos são deslocados.

Para filas:

use Queue
import 'dart:collection';
8. Esquecer que listas são por referência

Ruim:

final a = [1, 2];
final b = a;

b.add(3);

a também muda.

Melhor:

final b = List.of(a);
9. Usar listas mutáveis sem necessidade

Ruim:

final config = ['dark', 'en'];

Se não deve mudar:

const config = ['dark', 'en'];

ou:

final config = List.unmodifiable(['dark', 'en']);
10. Ignorar null safety

Ruim:

List<String?> nomes;

Sem necessidade.

Isso aumenta:

verificações nulas
complexidade do código

Use nullable apenas quando necessário.

11. Criar listas enormes sem necessidade

Ruim:

final numeros = List.generate(10000000, (i) => i);

Problemas:

consumo de RAM
garbage collector pesado
travamentos

Às vezes Iterable lazy é melhor.

12. Usar listas para tudo

Muita gente usa List onde deveria usar:

Set
Map
Queue

Exemplo ruim:

final usuarios = [];

e depois:

usuarios.contains(id);

Talvez Set fosse melhor.

13. Fazer cascatas gigantes de operações

Ruim:

lista
  .where(...)
  .map(...)
  .where(...)
  .map(...)
  .toList();

Problemas:

difícil debug
closures excessivas
múltiplas iterações

Às vezes um for simples é melhor.

14. Esquecer custo do spread operator

Ruim:

final tudo = [...lista1, ...lista2];

Em listas grandes:

cria cópias completas
alto custo de memória
15. Não controlar crescimento da lista

Ruim:

final logs = [];

while (true) {
  logs.add(novoLog);
}

Problemas:

memory leak lógico
app crescendo indefinidamente
16. Fazer acesso inválido por índice

Ruim:

lista[10];

Sem verificar tamanho.

Melhor:

if (lista.length > 10)
17. Usar .first e .last sem verificar vazio

Ruim:

lista.first

Pode lançar erro.

Melhor:

if (lista.isNotEmpty)
18. Usar forEach com async

Ruim:

lista.forEach((item) async {
  await salvar(item);
});

forEach não espera await.

Melhor:

for (final item in lista) {
  await salvar(item);
}

Esse é MUITO comum.

19. Criar listas temporárias dentro de loops

Ruim:

for (...) {
  final temp = [];
}

Problema:

muita alocação
pressão no garbage collector
20. Ignorar complexidade algorítmica

Exemplo ruim:

for (final a in lista1) {
  lista2.contains(a);
}

Isso pode virar O(n²).

Em listas grandes isso destrói performance.

Um dos maiores erros em Dart/Flutter
setState(() {
  lista = [...lista];
});

Muito usado sem necessidade.

Isso:

recria tudo
copia memória
piora rebuilds
Regra prática

Evite:

cópias desnecessárias
listas temporárias
dynamic
mutações perigosas
operações O(n) repetidas
rebuilds caros
closures excessivas
estruturas erradas
Mentalidade correta

Antes de usar uma lista, pense:

Preciso de ordem?
Preciso de busca rápida?
Preciso evitar duplicados?
A lista vai crescer muito?
Preciso mutabilidade?
Vou iterar muitas vezes?

Isso ajuda a escolher a estrutura ideal.

Como entender quando usar listas e quando usar mapas? 

A principal diferença entre List e Map em Dart é:

List → acesso por posição/índice
Map → acesso por chave

Entender isso muda completamente a forma de modelar dados.

Quando usar List

Use List quando:

a ordem importa
você quer acessar por índice
existem múltiplos elementos do mesmo tipo
você quer iterar sequencialmente

Exemplos:

lista de usuários
mensagens
produtos
histórico
itens de menu
final nomes = ['Ana', 'Carlos', 'Maria'];

Acesso:

print(nomes[0]);

Resultado:

Ana
Pense em List como:

“Uma sequência ordenada”

Quando usar Map

Use Map quando:

você precisa buscar por chave
cada item possui identificação única
quer associar chave → valor
precisa de acesso rápido

Exemplos:

usuário por ID
configurações
cache
JSON
tradução de valores
final usuario = {
  'nome': 'Gustavo',
  'idade': 20,
};

Acesso:

print(usuario['nome']);

Resultado:

Gustavo
Pense em Map como:

“Um dicionário de chave e valor”

Comparação mental simples
Estrutura	Pense como
List	fila/sequência
Map	dicionário/tabela
Exemplo real
Lista de usuários
final usuarios = [
  'Ana',
  'Carlos',
  'Maria',
];

Você acessa pela posição:

usuarios[1];
Usuário com propriedades
final usuario = {
  'nome': 'Ana',
  'idade': 22,
};

Você acessa pela chave:

usuario['idade'];
Estrutura muito comum: List<Map>

Muito usado em APIs e no Flutter.

final usuarios = [
  {
    'nome': 'Ana',
    'idade': 22,
  },
  {
    'nome': 'Carlos',
    'idade': 30,
  }
];

Aqui:

List → coleção de usuários
Map → propriedades de cada usuário
Regra prática MUITO importante
Use List quando perguntar:

“Quantos itens tenho?”

Use Map quando perguntar:

“Qual valor pertence a esta chave?”

Performance
List

Busca por valor:

lista.contains(valor);

Complexidade:

O(n)
Map

Busca por chave:

map['id'];

Complexidade:

O(1) médio

Muito mais rápido.

Exemplo de erro comum

Ruim:

final usuarios = [
  {'id': 1, 'nome': 'Ana'},
  {'id': 2, 'nome': 'Carlos'},
];

Depois:

usuarios.firstWhere((u) => u['id'] == 2);

Isso percorre tudo.

Melhor:

final usuarios = {
  1: 'Ana',
  2: 'Carlos',
};

Acesso instantâneo:

usuarios[2];
Quando NÃO usar Map

Evite usar Map para dados sequenciais.

Ruim:

final nomes = {
  0: 'Ana',
  1: 'Carlos',
};

Isso deveria ser uma List.

Quando NÃO usar List

Evite buscar constantemente por identificadores.

Ruim:

final produtos = [
  {'id': 1, 'nome': 'Mouse'},
];

Se toda hora busca por id,
talvez um Map<int, Produto> seja melhor.

Modelagem ideal em Dart moderno

Evite muito Map<String, dynamic>.

Ruim:

Map<String, dynamic>

Melhor:

class Usuario {
  final String nome;
  final int idade;

  Usuario(this.nome, this.idade);
}

E então:

List<Usuario>

Mais seguro e performático.

Analogia simples
List

Como uma fila de supermercado:

[ana, carlos, maria]

Você encontra pela posição.

Map

Como um armário com etiquetas:

'chave' -> valor

Você encontra pela identificação.

Regra prática definitiva
Situação	Estrutura
Ordem importa	List
Busca por chave	Map
Dados sequenciais	List
Identificador único	Map
Muitos elementos com lookup rápido	Map
Coleção simples	List
Estruturas mais usadas juntas
Lista de objetos
List<Usuario>
Mapa de objetos por ID
Map<int, Usuario>

Isso é MUITO comum em apps grandes.

Dica importante de arquitetura

Normalmente:

List → UI/renderização
Map → cache/busca rápida

Muitos sistemas usam os dois juntos.

Em dart quais práticas são interessantes no uso de mapas.

Em Dart, Map é uma das estruturas mais importantes, principalmente para:

JSON
APIs
cache
configurações
indexação rápida
gerenciamento de estado

Mas existem práticas que deixam o código muito mais seguro, performático e limpo.

1. Sempre tipar o Map

Evite:

Map dados = {};

ou:

Map<dynamic, dynamic> dados = {};

Prefira:

Map<String, int> estoque = {};

ou:

final Map<String, Usuario> usuarios = {};

Benefícios:

segurança de tipos
autocomplete
menos erros em runtime
melhor performance
2. Use final sempre que possível

Prefira:

final usuarios = <String, String>{};

Em vez de:

Map<String, String> usuarios = {};

Isso impede reatribuição acidental:

usuarios = {};
3. Evite Map<String, dynamic> excessivamente

Muito comum em JSON:

Map<String, dynamic>

Mas usar isso em toda arquitetura gera:

código frágil
casts constantes
erros em runtime

Melhor:

converter para classes

Exemplo:

class Usuario {
  final String nome;
  final int idade;

  Usuario(this.nome, this.idade);
}
4. Use containsKey

Evite:

if (map['nome'] != null)

Problema:

o valor pode realmente ser null

Melhor:

if (map.containsKey('nome'))
5. Evite acesso sem verificação

Ruim:

print(usuario['nome']!.toUpperCase());

Pode quebrar.

Melhor:

final nome = usuario['nome'];

if (nome != null) {
  print(nome.toUpperCase());
}
6. Use putIfAbsent

Ruim:

if (!map.containsKey('total')) {
  map['total'] = 0;
}

Melhor:

map.putIfAbsent('total', () => 0);

Mais idiomático e eficiente.

7. Evite loops desnecessários para busca

Ruim:

for (final item in mapa.entries) {
  if (item.key == 'nome') {

Melhor:

mapa['nome']

Map já é otimizado para isso.

8. Prefira .entries

Ruim:

for (final key in mapa.keys) {
  print(mapa[key]);
}

Melhor:

for (final entry in mapa.entries) {
  print(entry.key);
  print(entry.value);
}

Mais eficiente e legível.

9. Use const para mapas fixos
const estados = {
  'SC': 'Santa Catarina',
  'PR': 'Paraná',
};

Benefícios:

otimização de memória
reutilização
menos garbage collection

Muito útil no Flutter.

10. Cuidado com mutabilidade compartilhada

Ruim:

final a = {'x': 1};
final b = a;

b['x'] = 2;

a também muda.

Melhor:

final b = Map.of(a);
11. Evite mapas gigantes quando classes fazem mais sentido

Ruim:

final usuario = {
  'nome': 'Ana',
  'idade': 20,
  'email': 'x',
  'ativo': true,
};

Melhor:

class Usuario {
  final String nome;
  final int idade;
}

Classes:

mais performáticas
mais seguras
mais organizadas
12. Escolha bem o tipo da chave

Boas chaves:

String
int
enums
objetos imutáveis

Evite objetos mutáveis como chave.

Ruim:

Map<List<int>, String>

Pode causar bugs difíceis.

13. Use enum como chave quando possível

Excelente prática:

enum Tema {
  claro,
  escuro,
}

final cores = {
  Tema.claro: 'white',
  Tema.escuro: 'black',
};

Mais seguro que strings mágicas.

14. Evite casts constantes

Ruim:

(map['idade'] as int)

Isso normalmente indica:

modelagem ruim
excesso de dynamic
15. Em Flutter: cuidado com Maps no build()

Ruim:

Widget build(context) {
  final mapa = {
    'a': calcularA(),
  };
}

Isso recria tudo a cada rebuild.

16. Use LinkedHashMap quando ordem importa

Dart normalmente já usa ordem de inserção:

final mapa = {};

Mas explicitamente:

import 'dart:collection';

final mapa = LinkedHashMap();
17. Use HashMap para máxima performance

Se ordem não importa:

import 'dart:collection';

final mapa = HashMap<int, String>();

Pode ser mais eficiente.

18. Use Map.unmodifiable

Para evitar mutações:

final config = Map.unmodifiable({
  'tema': 'dark',
});

Excelente para arquitetura limpa.

19. Evite percorrer o mapa várias vezes

Ruim:

map.keys
map.values
map.entries

cada um percorre.

Às vezes um único loop resolve.

20. Entenda complexidade
Operação	Complexidade
acesso chave	O(1)
insert	O(1)
containsKey	O(1)
containsValue	O(n)

Muita gente esquece que:

map.containsValue(x)

é lento.

Padrão muito usado em apps grandes
Cache rápido
final usuariosPorId = <int, Usuario>{};

Busca instantânea:

usuariosPorId[15];
Regra prática definitiva

Use Map quando:

existe chave única
busca rápida importa
você quer associar valores
acessa dados por identificador
Sinais de que deveria usar Map

Se você faz muito:

firstWhere
where
contains

talvez esteja usando List onde deveria usar Map.

Mentalidade correta

Pense em Map como:

índice
cache
dicionário
tabela hash

E não apenas “objeto JSON”.

Quais métodos podem me auxiliar no uso de listas e sets em dart?

Dart possui muitos métodos extremamente úteis para trabalhar com List e Set. Saber quais usar melhora:

legibilidade
performance
produtividade
qualidade do código
Métodos importantes para List
1. add()

Adiciona um elemento.

final nomes = ['Ana'];

nomes.add('Carlos');

Resultado:

['Ana', 'Carlos']
2. addAll()

Adiciona vários elementos.

nomes.addAll(['Maria', 'João']);
3. insert()

Insere em posição específica.

nomes.insert(1, 'Pedro');
4. remove()

Remove pelo valor.

nomes.remove('Ana');
5. removeAt()

Remove por índice.

nomes.removeAt(0);
6. removeWhere()

Muito útil.

numeros.removeWhere((n) => n.isEven);
7. where()

Filtra elementos.

final maiores = numeros.where((n) => n > 10);

Retorna Iterable.

8. map()

Transforma elementos.

final nomes = usuarios.map((u) => u.nome);
9. toList()

Converte para lista.

final lista = iterable.toList();
10. any()

Verifica se algum elemento atende condição.

final temMaior = numeros.any((n) => n > 100);
11. every()

Verifica se todos atendem condição.

final todosPositivos = numeros.every((n) => n > 0);
12. firstWhere()

Busca primeiro elemento.

final usuario = usuarios.firstWhere(
  (u) => u.id == 1,
);
13. contains()

Verifica existência.

nomes.contains('Ana');
14. indexOf()

Obtém posição.

nomes.indexOf('Carlos');
15. sort()

Ordena lista.

numeros.sort();

Customizado:

usuarios.sort((a, b) => a.idade.compareTo(b.idade));
16. shuffle()

Embaralha.

cartas.shuffle();
17. sublist()

Obtém parte da lista.

final parte = numeros.sublist(0, 5);
18. clear()

Limpa lista.

lista.clear();
19. join()

Transforma em string.

nomes.join(', ');

Resultado:

Ana, Carlos, Maria
20. fold()

Acumulador poderoso.

final soma = numeros.fold(
  0,
  (total, n) => total + n,
);
Métodos importantes para Set
1. add()
set.add(10);

Duplicados são ignorados.

2. addAll()
set.addAll([1, 2, 3]);
3. remove()
set.remove(2);
4. contains()

Muito rápido.

set.contains(5);

Complexidade O(1) média.

5. union()

Une conjuntos.

final resultado = a.union(b);
6. intersection()

Elementos em comum.

final comum = a.intersection(b);
7. difference()

Diferença entre sets.

final diff = a.difference(b);
8. lookup()

Busca elemento equivalente.

set.lookup(valor);

Pouco conhecido e útil.

9. clear()
set.clear();
Métodos de Iterable

Tanto List quanto Set herdam muitos métodos de Iterable.

Esses são MUITO importantes.

take()
numeros.take(5);

Primeiros elementos.

skip()
numeros.skip(5);

Pula elementos.

expand()

Achata listas.

listas.expand((e) => e);
reduce()

Reduz valores.

numeros.reduce((a, b) => a + b);
elementAt()
lista.elementAt(2);
isEmpty
if (lista.isEmpty)
isNotEmpty
if (lista.isNotEmpty)
Métodos MUITO usados em Flutter

No Flutter esses aparecem o tempo todo:

map
where
toList
any
every
fold
contains
firstWhere
Combinações poderosas
Filtrar + transformar
final nomes = usuarios
    .where((u) => u.ativo)
    .map((u) => u.nome)
    .toList();
Soma total
final total = produtos.fold(
  0,
  (soma, p) => soma + p.preco,
);
Remover duplicados
final unicos = lista.toSet().toList();
Verificar condição
if (usuarios.any((u) => u.admin))
Regra prática importante
Use:
map → transformar
where → filtrar
any → algum?
every → todos?
fold/reduce → acumular
contains → existência
firstWhere → buscar
expand → achatar listas
Métodos mais importantes para dominar primeiro

Se estiver aprendendo Dart agora, foque nesses:

Método	Importância
add	altíssima
where	altíssima
map	altíssima
toList	altíssima
contains	altíssima
any	altíssima
firstWhere	altíssima
fold	alta
sort	alta
removeWhere	alta
Quais cuidados devo levar ao usar sets?

Set em Dart é excelente para:

evitar duplicados
buscas rápidas
operações matemáticas de conjuntos

Mas ele possui várias particularidades que podem causar bugs e perda de performance se você não tomar cuidado.

1. Lembre que Set NÃO permite duplicados
final numeros = {1, 2, 2, 3};

print(numeros);

Resultado:

{1, 2, 3}

Se duplicidade importa, use List.

2. Não dependa da ordem

Embora o Set padrão do Dart mantenha ordem de inserção atualmente (LinkedHashSet), isso NÃO deve ser usado como lógica principal do sistema.

Ruim:

set.first

como regra de negócio importante.

Se ordem importa:

use List
ou LinkedHashSet explicitamente
3. Use tipos corretos

Evite:

Set<dynamic>

Prefira:

Set<String>

ou:

final ids = <int>{};
4. Cuidado com objetos personalizados

Esse é um dos maiores problemas com Set.

Exemplo:

class Usuario {
  final int id;

  Usuario(this.id);
}
final set = {
  Usuario(1),
  Usuario(1),
};

Você esperaria 1 item.

Mas terá 2.

Porque o Set compara:

hashCode
==
5. Sempre sobrescreva == e hashCode

Para objetos em Set.

Correto:

class Usuario {
  final int id;

  Usuario(this.id);

  @override
  bool operator ==(Object other) =>
      other is Usuario && other.id == id;

  @override
  int get hashCode => id.hashCode;
}

Agora o Set funciona corretamente.

6. Nunca altere objetos usados no Set

Muito perigoso.

Ruim:

class Produto {
  int id;

  Produto(this.id);

  @override
  int get hashCode => id.hashCode;
}

Depois:

produto.id = 99;

Isso pode “corromper” o Set internamente.

Por isso:

objetos em Set devem ser imutáveis

Use final.

7. Não use Set quando acesso por índice importa

Ruim:

set[0];

Set não foi feito para isso.

Use List.

8. Cuidado ao converter List → Set → List

Muito usado para remover duplicados:

final unicos = lista.toSet().toList();

Mas:

pode alterar ordem em alguns contextos
gera cópias
aumenta uso de memória
9. Evite usar Set para poucos elementos sem necessidade

Para coleções pequenas:

List pode ser mais simples
diferença de performance é irrelevante
10. Use contains como principal vantagem

Grande benefício do Set:

set.contains(valor);

Complexidade:

O(1) médio

Muito melhor que:

lista.contains(valor);

que é O(n).

11. Escolha o tipo correto de Set

Dart possui:

HashSet
LinkedHashSet
SplayTreeSet
HashSet

Mais rápido.

import 'dart:collection';

final set = HashSet<int>();

Sem ordem garantida.

LinkedHashSet

Padrão do Dart.

Mantém ordem de inserção.

SplayTreeSet

Mantém ordenado.

final set = SplayTreeSet<int>();
12. Cuidado com igualdade em objetos complexos

Se esquecer hashCode:

set.contains(objeto);

pode falhar mesmo com dados iguais.

13. Evite usar Set como armazenamento principal de dados complexos

Set é ótimo para:

IDs
tags
unicidade
verificações rápidas

Mas geralmente:

Map é melhor para busca rica
List é melhor para renderização
14. Não abuse de operações de conversão

Ruim:

lista.toSet().toList().toSet()

Cada conversão:

percorre tudo
cria novos objetos
aumenta garbage collector
15. Prefira Set para filtros rápidos

Excelente caso:

final idsBloqueados = <int>{1, 2, 3};

if (idsBloqueados.contains(usuario.id)) {

Muito performático.

16. Use operações matemáticas de conjuntos

Pouca gente usa, mas são excelentes.

União
a.union(b);
Interseção
a.intersection(b);
Diferença
a.difference(b);
17. Em Flutter: cuidado com rebuilds

No Flutter:

setState(() {
  tags = {...tags};
});

Isso recria o Set inteiro.

18. Não espere ordenação automática

Set padrão NÃO ordena.

Ruim:

print(set);

esperando ordem crescente.

Use:

SplayTreeSet
ou .toList()..sort()
19. Cuidado com first
set.first

Não use assumindo ordem lógica importante.

20. Entenda quando usar Set

Use Set quando:

duplicados NÃO são permitidos
busca rápida importa
ordem não é prioridade
unicidade é importante
Regra prática definitiva
Estrutura	Melhor uso
List	sequência
Set	unicidade
Map	chave/valor
Erro clássico

Usar List para verificar milhares de IDs:

if (lista.contains(id))

Melhor:

final ids = lista.toSet();

Grande ganho de performance.

Mentalidade correta

Pense em Set como:

filtro rápido
coleção única
tabela de presença
estrutura de verificação

E não como uma lista “especial”.

Traga a documentação do método elementaAtOrNull.

O método elementAtOrNull é uma extensão de Iterable no Dart que retorna o elemento em um índice específico ou null caso o índice não exista. Ele evita o erro que aconteceria usando elementAt() em índices inválidos.

Assinatura
T? elementAtOrNull(int index)
T? → retorna o tipo do elemento ou null
index → índice desejado

Disponível em:

Iterable
List
Set
outras coleções iteráveis
Import necessário

Em versões modernas do Dart:

import 'dart:collection';
O que ele faz

Retorna:

o elemento no índice informado
ou null se o índice não existir
Exemplo básico
final nomes = ['Ana', 'Carlos'];

print(nomes.elementAtOrNull(0));
print(nomes.elementAtOrNull(5));

Resultado:

Ana
null
Diferença para elementAt
elementAt
nomes.elementAt(5);

Lança erro:

RangeError
elementAtOrNull
nomes.elementAtOrNull(5);

Resultado:

null

Mais seguro.

Casos de uso interessantes
1. Evitar RangeError

Muito útil quando você não tem certeza do tamanho da coleção.

final item = lista.elementAtOrNull(index);

if (item != null) {
  print(item);
}
2. Interfaces no Flutter

Útil ao renderizar listas parcialmente carregadas.

3. Navegação segura
final proximo = itens.elementAtOrNull(i + 1);
Comportamento importante

O índice:

começa em 0
deve ser positivo
Índice negativo
lista.elementAtOrNull(-1);

Lança:

RangeError

Porque índices negativos não são permitidos.

Implementação oficial simplificada

Segundo a documentação oficial:

T? elementAtOrNull(int index)

Ele:

verifica se o índice é válido
retorna o elemento
ou retorna null se não existir

Complexidade
Em List
lista.elementAtOrNull(10);

Complexidade:

O(1)
Em outros Iterable

Como Set:

set.elementAtOrNull(10);

Pode ser:

O(n)

Porque precisa iterar até o índice.

Métodos relacionados
Método	Comportamento
firstOrNull	primeiro elemento ou null
lastOrNull	último elemento ou null
singleOrNull	único elemento ou null
elementAtOrNull	elemento do índice ou null

Todos vieram nas extensões modernas de Iterable.

Boa prática

Prefira:

lista.elementAtOrNull(i)

ao invés de:

if (i < lista.length)

quando quiser código mais limpo e seguro.

Documentação oficial
Dart API - elementAtOrNull
Flutter API - elementAtOrNull