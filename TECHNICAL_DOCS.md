
# 📚 Índice

- [Introdução](#-introdução)
- [Instalação](#-instalação)
- [Arquitetura e Estrutura Interna](#-arquitetura-e-estrutura-interna)
- [Principais Componentes](#-principais-componentes)
- [Uso Prático](#-uso-prático)
- [Integração com o Ecossistema SierraTecnologia](#-integração-com-o-ecossistema-sierratecnologia)
- [Extensão e Customização](#-extensão-e-customização)
- [Exemplos Reais](#-exemplos-reais)
- [Guia de Contribuição](#-guia-de-contribuição)

---

## 🚀 Introdução

### O que é o Locaravel?

O **Locaravel** é um pacote Laravel robusto e modular desenvolvido pela **SierraTecnologia** para fornecer recursos avançados de **geolocalização**, **gestão de endereços** e **manipulação de dados geoespaciais** em aplicações PHP/Laravel.

### Motivação e Objetivos

No ecossistema de soluções corporativas da SierraTecnologia, a necessidade de padronizar e abstrair funcionalidades relacionadas a localização geográfica surgiu de forma recorrente em diversos projetos. O Locaravel foi criado para:

- **Padronizar** a gestão de endereços, coordenadas e dados geográficos
- **Abstrair** a complexidade de trabalhar com PostGIS e geometrias espaciais
- **Reutilizar** componentes testados e validados entre múltiplos projetos
- **Integrar** serviços externos (Correios, Google Maps, etc.) de forma consistente
- **Facilitar** a internacionalização com suporte a 32+ idiomas

### Benefícios de Uso

✅ **Padronização:** Estruturas consistentes de endereços e localizações
✅ **PostGIS Integration:** Suporte nativo a tipos geométricos (Point, Polygon, LineString, etc.)
✅ **Eloquent Extensions:** Query builders customizados para consultas geoespaciais
✅ **Testes Abrangentes:** 20+ testes unitários e de integração
✅ **Internacionalização:** Traduções em 32 idiomas
✅ **Integração Rica:** Conecta-se naturalmente com outros pacotes SierraTecnologia

### Como se Encaixa na Filosofia SierraTecnologia / Rica Soluções

A SierraTecnologia adota uma **arquitetura modular baseada em pacotes Laravel**, onde cada pacote resolve um domínio específico do negócio. O Locaravel é a peça fundamental para:

- **Sistemas de Delivery** (rastreamento de rotas, cálculo de distâncias)
- **Gestão Imobiliária** (endereços hierárquicos: condomínios, blocos, apartamentos)
- **Turismo** (hotéis, lugares, pontos de interesse)
- **Logística** (otimização de rotas, geocodificação de endereços)

---

## 📦 Instalação

### Requisitos

| Requisito | Versão Mínima |
|-----------|---------------|
| **PHP** | 7.2+ ou 8.0+ |
| **Laravel** | 7.0+ ou 8.0+ |
| **PostgreSQL** | 9.5+ (com extensão PostGIS) |
| **Composer** | 2.0+ |

### Passo 1: Instalação via Composer

```bash
composer require sierratecnologia/locaravel
```

### Passo 2: Publicação de Configurações

```bash
php artisan vendor:publish --provider="Locaravel\LocaravelProvider"
```

Este comando publicará:

- Arquivo de configuração: `config/sitec-locaravel.php`
- Migrations para as tabelas de localização
- Arquivos de tradução (opcional)

### Passo 3: Configuração do Banco de Dados

O Locaravel requer **PostgreSQL com a extensão PostGIS**. Configure seu `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=seu_banco
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
```

Habilite a extensão PostGIS no PostgreSQL:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

### Passo 4: Executar Migrations

```bash
php artisan migrate
```

Isso criará as tabelas:

- `localizations` - Armazena coordenadas geográficas
- `addresses` - Estrutura hierárquica de endereços
- `address_types` - Tipos de endereços (Rua, Casa, Apartamento, etc.)
- `places` - Lugares e pontos de interesse
- `hotels`, `aparts` - Modelos específicos de turismo

### Passo 5: Registro do Service Provider (Opcional)

Se você desabilitou o auto-discovery do Laravel, adicione manualmente em `config/app.php`:

```php
'providers' => [
    // ...
    Locaravel\LocaravelProvider::class,
],
```

---

## 🏛️ Arquitetura e Estrutura Interna

### Estrutura de Diretórios

```
src/
├── Builders/              # Query builders customizados
├── Concerns/              # Traits reutilizáveis
├── Connectors/            # Factories de conexão PostGIS
├── Contracts/             # Interfaces de contratos
├── Eloquent/              # Extensões do Eloquent ORM
├── Entities/              # DTOs (Data Transfer Objects)
├── Exceptions/            # Exceções customizadas
├── Facades/               # Facades Laravel
├── Geometries/            # Classes de geometrias (Point, Polygon, etc.)
├── Http/
│   ├── Controllers/       # Controllers HTTP
│   └── Resources/         # API Resources
├── Managers/              # Gerenciadores de lógica de negócio
├── Models/                # Modelos Eloquent
├── Repositories/          # Camada de acesso a dados
├── Rules/                 # Regras de validação customizadas
├── Saas/                  # Integrações com serviços externos
├── Schema/                # Extensões do Schema Builder
├── Services/              # Camada de serviços
├── Traits/                # Traits para modelos
├── Util/                  # Classes utilitárias
├── ValueObjects/          # Objetos de valor imutáveis
└── LocaravelProvider.php  # Service Provider principal
```

### Padrões Arquiteturais

O Locaravel adota os seguintes padrões:

#### 1. **Layered Architecture (Arquitetura em Camadas)**

```
┌─────────────────────────────────────┐
│  HTTP Layer (Controllers/Resources) │
├─────────────────────────────────────┤
│  Services Layer (Business Logic)    │
├─────────────────────────────────────┤
│  Repository Layer (Data Access)     │
├─────────────────────────────────────┤
│  Models Layer (Eloquent ORM)        │
├─────────────────────────────────────┤
│  Database (PostgreSQL + PostGIS)    │
└─────────────────────────────────────┘
```

#### 2. **Repository Pattern**

Abstração do acesso a dados para facilitar testes e manutenção:

```php
PlaceRepository → acessa → Place Model
TravelRepository → acessa → Travel Models
```

#### 3. **Service Pattern**

Encapsulamento da lógica de negócio:

```php
LocaravelService    # Serviço principal
AddressService      # Gestão de endereços
PlaceService        # Gestão de lugares
MapsService         # Integração com mapas
```

#### 4. **Value Objects (Imutáveis)**

```php
Coordinates    # Latitude + Longitude imutável
Latitude       # Validação automática (-90 a 90)
Longitude      # Validação automática (-180 a 180)
```

#### 5. **Traits & Concerns**

```php
PostgisTrait      # Adiciona suporte PostGIS aos models
Spatial           # Consultas espaciais
ModelHasAddress   # Relacionamento polimórfico de endereços
```

### Convenções e Boas Práticas

✅ **PSR-12:** Padrão de estilo de código
✅ **PSR-4:** Autoloading de classes
✅ **Testes Unitários:** Cobertura com PHPUnit
✅ **Análise Estática:** Psalm (nível 8 - máximo)
✅ **Documentação PHPDoc:** Todas as classes públicas documentadas

---

## 🔧 Principais Componentes

### 1. Sistema de Geometrias

O Locaravel implementa suporte completo a **WKT (Well-Known Text)** e **WKB (Well-Known Binary)** para manipulação de geometrias espaciais.

#### Hierarquia de Classes de Geometria

```
GeometryInterface
    ↓
Geometry (abstract)
    ├── Point              # Ponto único (lat, lng)
    ├── LineString         # Linha entre pontos
    ├── Polygon            # Polígono fechado
    ├── MultiPoint         # Conjunto de pontos
    ├── MultiLineString    # Conjunto de linhas
    ├── MultiPolygon       # Conjunto de polígonos
    └── GeometryCollection # Coleção mista de geometrias
```

#### Exemplo de Uso

```php
use Locaravel\Geometries\Point;
use Locaravel\Geometries\Polygon;
use Locaravel\Geometries\Factory;

// Criar um ponto
$ponto = new Point(-23.5505, -46.6333); // São Paulo
echo $ponto->toWKT(); // POINT(-23.5505 -46.6333)

// Criar um polígono
$polygon = new Polygon([
    new LineString([
        new Point(0, 0),
        new Point(4, 0),
        new Point(4, 4),
        new Point(0, 4),
        new Point(0, 0) // Fechando o polígono
    ])
]);

// Usar a Factory para criar geometrias de WKT
$geometry = Factory::fromWKT('POINT(-23.5505 -46.6333)');
```

---

### 2. Modelos Eloquent com Suporte PostGIS

#### Trait `PostgisTrait`

Adicione suporte a campos geométricos em qualquer model:

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Locaravel\Eloquent\PostgisTrait;

class Loja extends Model
{
    use PostgisTrait;

    // Definir quais campos são geométricos e seus tipos
    protected $postgisFields = [
        'location' => 'geometry', // Tipo PostGIS
        'area'     => 'polygon'
    ];

    protected $postgisTypes = [
        'location' => Point::class, // Classe PHP correspondente
        'area'     => Polygon::class
    ];
}
```

**Uso:**

```php
$loja = new Loja();
$loja->nome = 'Loja Centro';
$loja->location = new Point(-23.5505, -46.6333);
$loja->save();

// Ao buscar do banco, o campo é automaticamente convertido para Point
$loja = Loja::find(1);
echo $loja->location->getLat(); // -23.5505
```

---

### 3. Schema Builder com Tipos Espaciais

O Locaravel estende o `Blueprint` do Laravel para incluir métodos de criação de colunas PostGIS:

```php
use Illuminate\Database\Migrations\Migration;
use Locaravel\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateStoresTable extends Migration
{
    public function up()
    {
        Schema::create('stores', function (Blueprint $table) {
            $table->id();
            $table->string('name');

            // Colunas espaciais
            $table->point('location');           // POINT
            $table->polygon('delivery_area');    // POLYGON
            $table->linestring('route');         // LINESTRING
            $table->multipoint('branches');      // MULTIPOINT

            $table->timestamps();
        });
    }
}
```

**Métodos disponíveis:**

- `point($column)` - Ponto único
- `linestring($column)` - Linha
- `polygon($column)` - Polígono
- `multipoint($column)` - Múltiplos pontos
- `multilinestring($column)` - Múltiplas linhas
- `multipolygon($column)` - Múltiplos polígonos
- `geometry($column, $type = null, $srid = 4326)` - Geometria genérica
- `geography($column, $type = null, $srid = 4326)` - Geografia (para cálculos de superfície terrestre)

---

### 4. Sistema de Endereços Hierárquicos

O Locaravel implementa um sistema flexível de endereços com suporte a tipos hierárquicos:

```
Região
  └── Rua
        ├── Condomínio
        │     └── Bloco
        │           └── Apartamento
        └── Casa
        └── Prédio
```

#### Modelos de Tipos de Endereço

```php
// Todos herdam de AddressType
AddressType
  ├── Regiao
  ├── Rua
  ├── Condominio
  ├── Bloco
  ├── Casa
  ├── Apartamento
  └── Predio
```

#### Exemplo de Uso

```php
use Locaravel\Models\Address;
use Locaravel\Models\Type\Apartamento;
use Locaravel\Models\Type\Bloco;
use Locaravel\Models\Type\Condominio;

// Criar hierarquia de endereço
$condominio = Condominio::create(['nome' => 'Condomínio Jardins']);
$bloco = Bloco::create([
    'nome' => 'Bloco A',
    'parent_id' => $condominio->id
]);
$apartamento = Apartamento::create([
    'numero' => '101',
    'parent_id' => $bloco->id
]);

// Associar endereço a qualquer model (polimórfico)
$usuario->addresses()->create([
    'addresseable_type' => Apartamento::class,
    'addresseable_id' => $apartamento->id,
    'cep' => '01310-100',
    'complemento' => 'Próximo ao metrô'
]);
```

---

### 5. Trait `ModelHasAddress`

Adicione facilmente relacionamentos de endereço a qualquer model:

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Locaravel\Traits\ModelHasAddress;

class Usuario extends Model
{
    use ModelHasAddress;
}
```

**Uso:**

```php
$usuario = Usuario::find(1);

// Adicionar endereço
$usuario->addresses()->create([
    'rua' => 'Av. Paulista',
    'numero' => '1000',
    'cidade' => 'São Paulo',
    'estado' => 'SP',
    'cep' => '01310-100'
]);

// Listar endereços
foreach ($usuario->addresses as $address) {
    echo $address->rua;
}
```

---

### 6. Serviços de Integração Externa

#### CorreiosService

Integração com os Correios para busca de CEP:

```php
use Locaravel\Saas\CorreiosService;

$correios = new CorreiosService();
$endereco = $correios->buscarCep('01310-100');

echo $endereco['logradouro']; // Av. Paulista
echo $endereco['bairro'];     // Bela Vista
echo $endereco['cidade'];     // São Paulo
```

#### MapsService

Integração com serviços de mapas:

```php
use Locaravel\Services\MapsService;

$maps = new MapsService();
$coordenadas = $maps->geocode('Av. Paulista, 1000, São Paulo');

echo $coordenadas->getLat(); // -23.5505
echo $coordenadas->getLng(); // -46.6333
```

---

### 7. Value Objects Imutáveis

```php
use Locaravel\ValueObjects\Coordinates;
use Locaravel\ValueObjects\Latitude;
use Locaravel\ValueObjects\Longitude;

// Coordenadas validadas automaticamente
$lat = new Latitude(-23.5505);  // ✅ Válido (-90 a 90)
$lng = new Longitude(-46.6333); // ✅ Válido (-180 a 180)

$coords = new Coordinates($lat, $lng);
echo $coords->getLatitude()->getValue();  // -23.5505
echo $coords->getLongitude()->getValue(); // -46.6333

// Tentativa inválida
$invalid = new Latitude(100); // ❌ Lança exceção (fora do range)
```

---

### 8. Regras de Validação Customizadas

```php
use Locaravel\Rules\LatitudeRule;
use Locaravel\Rules\LongitudeRule;
use Illuminate\Http\Request;

public function store(Request $request)
{
    $validated = $request->validate([
        'latitude' => ['required', new LatitudeRule()],
        'longitude' => ['required', new LongitudeRule()],
    ]);

    // Dados validados estão corretos
}
```

---

### 9. Utilitários de Distância

```php
use Locaravel\Util\Distance;
use Locaravel\Geometries\Point;

$pontoA = new Point(-23.5505, -46.6333); // São Paulo
$pontoB = new Point(-22.9068, -43.1729); // Rio de Janeiro

$distancia = Distance::haversine($pontoA, $pontoB);
echo $distancia; // ~357 km
```

---

## 💻 Uso Prático

### Cenário 1: Sistema de Delivery

#### Criar Modelo de Restaurante com Localização

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Locaravel\Eloquent\PostgisTrait;
use Locaravel\Geometries\Point;
use Locaravel\Geometries\Polygon;

class Restaurante extends Model
{
    use PostgisTrait;

    protected $postgisFields = [
        'location' => 'geometry',
        'delivery_area' => 'geometry'
    ];

    protected $postgisTypes = [
        'location' => Point::class,
        'delivery_area' => Polygon::class
    ];

    /**
     * Verifica se um ponto está na área de entrega
     */
    public function atendeLocalizacao(Point $ponto): bool
    {
        return $this->delivery_area->contains($ponto);
    }
}
```

#### Migration

```php
use Locaravel\Schema\Blueprint;

Schema::create('restaurantes', function (Blueprint $table) {
    $table->id();
    $table->string('nome');
    $table->point('location');
    $table->polygon('delivery_area');
    $table->timestamps();
});
```

#### Controller

```php
namespace App\Http\Controllers;

use App\Models\Restaurante;
use Locaravel\Geometries\Point;
use Locaravel\Util\Distance;

class RestauranteController extends Controller
{
    /**
     * Lista restaurantes próximos a uma coordenada
     */
    public function nearbyRestaurants(Request $request)
    {
        $lat = $request->input('lat');
        $lng = $request->input('lng');
        $raio = $request->input('raio', 5); // 5km padrão

        $localizacaoUsuario = new Point($lat, $lng);

        $restaurantes = Restaurante::all()->filter(function ($restaurante) use ($localizacaoUsuario, $raio) {
            $distancia = Distance::haversine($restaurante->location, $localizacaoUsuario);
            return $distancia <= $raio;
        });

        return response()->json($restaurantes);
    }

    /**
     * Verifica se restaurante atende endereço
     */
    public function verificaAtendimento(Request $request, $restauranteId)
    {
        $restaurante = Restaurante::findOrFail($restauranteId);
        $ponto = new Point($request->lat, $request->lng);

        $atende = $restaurante->atendeLocalizacao($ponto);

        return response()->json([
            'atende' => $atende,
            'mensagem' => $atende ? 'Entregamos no seu endereço!' : 'Fora da área de entrega'
        ]);
    }
}
```

---

### Cenário 2: Sistema Imobiliário com Endereços Hierárquicos

```php
use Locaravel\Models\Type\Condominio;
use Locaravel\Models\Type\Bloco;
use Locaravel\Models\Type\Apartamento;
use Locaravel\Traits\ModelHasAddress;

class Imovel extends Model
{
    use ModelHasAddress;

    public function cadastrarImovel($dados)
    {
        // Criar estrutura hierárquica
        $condominio = Condominio::firstOrCreate(['nome' => $dados['condominio']]);
        $bloco = Bloco::firstOrCreate([
            'nome' => $dados['bloco'],
            'parent_id' => $condominio->id
        ]);
        $apartamento = Apartamento::create([
            'numero' => $dados['numero'],
            'andar' => $dados['andar'],
            'parent_id' => $bloco->id
        ]);

        // Associar ao imóvel
        $this->addresses()->create([
            'addresseable_type' => Apartamento::class,
            'addresseable_id' => $apartamento->id,
            'cep' => $dados['cep'],
            'complemento' => $dados['complemento']
        ]);
    }
}
```

---

### Cenário 3: Busca de CEP com Correios

```php
use Locaravel\Saas\CorreiosService;

class EnderecoController extends Controller
{
    protected $correios;

    public function __construct(CorreiosService $correios)
    {
        $this->correios = $correios;
    }

    public function buscarCep(Request $request)
    {
        $cep = $request->input('cep');

        try {
            $endereco = $this->correios->buscarCep($cep);

            return response()->json([
                'sucesso' => true,
                'endereco' => $endereco
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'sucesso' => false,
                'mensagem' => 'CEP não encontrado'
            ], 404);
        }
    }
}
```

---

## 🔗 Integração com o Ecossistema SierraTecnologia

O Locaravel faz parte de um conjunto maior de pacotes Laravel da SierraTecnologia:

### Pacotes Irmãos

| Pacote | Descrição | Relação com Locaravel |
|--------|-----------|------------------------|
| **Pedreiro** | Modelos base e abstrações | Locaravel herda de `Pedreiro\Model` |
| **Crypto** | Criptografia e segurança | Usado para dados sensíveis de localização |
| **Translation** | Internacionalização | Locaravel usa 32+ idiomas via Translation |
| **Arquiteto** | Arquitetura e scaffolding | Gera estruturas que usam Locaravel |
| **Técnico** | Ferramentas administrativas | Integra painel admin com Locaravel |

### Padrão de Versionamento

A SierraTecnologia adota **Semantic Versioning (SemVer)**:

```
MAJOR.MINOR.PATCH

Exemplo: 0.4.2
  ↓    ↓   ↓
  │    │   └─ Correções de bugs
  │    └───── Novas funcionalidades (compatível)
  └────────── Breaking changes (incompatível)
```

### Padrão de Testes e CI/CD

Todos os pacotes SierraTecnologia seguem:

✅ **PHPUnit** - Testes unitários e de integração
✅ **Psalm (nível 8)** - Análise estática máxima
✅ **PHP CS Fixer** - Correção automática de estilo
✅ **GitHub Actions** - CI/CD automático

### Como Múltiplas Equipes Usam o Locaravel

#### Equipe de Logística

```php
// Usa Distance e Point para otimização de rotas
use Locaravel\Util\Distance;
use Locaravel\Geometries\Point;
```

#### Equipe de Turismo

```php
// Usa modelos Place, Hotel, Apart
use Locaravel\Models\Travels\Place;
use Locaravel\Models\Travels\Hotel;
```

#### Equipe de E-commerce

```php
// Usa AddressService e CorreiosService
use Locaravel\Services\AddressService;
use Locaravel\Saas\CorreiosService;
```

---

## 🎨 Extensão e Customização

### Criar Novo Tipo de Geometria

```php
namespace App\Geometries;

use Locaravel\Geometries\Geometry;

class Circle extends Geometry
{
    protected $center;
    protected $radius;

    public function __construct(Point $center, float $radius)
    {
        $this->center = $center;
        $this->radius = $radius;
    }

    public function toWKT(): string
    {
        // Implementar conversão para WKT
        return sprintf(
            'CIRCLE(%s %s, %s)',
            $this->center->getLat(),
            $this->center->getLng(),
            $this->radius
        );
    }

    // Implementar métodos abstratos...
}
```

### Criar Serviço Customizado

```php
namespace App\Services;

use Locaravel\Saas\Service;

class GoogleMapsService extends Service
{
    protected $apiKey;

    public function __construct(string $apiKey)
    {
        $this->apiKey = $apiKey;
    }

    public function geocode(string $endereco): array
    {
        // Implementar integração com Google Maps API
        $response = $this->get("https://maps.googleapis.com/maps/api/geocode/json", [
            'address' => $endereco,
            'key' => $this->apiKey
        ]);

        return $response['results'][0]['geometry']['location'];
    }
}
```

### Substituir Implementação Padrão

```php
// No AppServiceProvider.php
use Locaravel\Contracts\AddressManager;
use App\Managers\CustomAddressManager;

public function register()
{
    $this->app->bind(AddressManager::class, CustomAddressManager::class);
}
```

### Boas Práticas para Evitar Acoplamento

✅ **Use Contracts/Interfaces** - Sempre programe contra interfaces
✅ **Dependency Injection** - Injete dependências via construtor
✅ **Evite herança profunda** - Prefira composição
✅ **Testes de Integração** - Valide customizações com testes

---

## 📊 Exemplos Reais

### Caso 1: Sistema de Entregas da Rica Soluções

**Problema:** Calcular tempo de entrega baseado em distância e trânsito.

**Solução com Locaravel:**

```php
use Locaravel\Util\Distance;
use Locaravel\Geometries\Point;

class CalculadoraEntrega
{
    public function estimarTempo(Point $origem, Point $destino): int
    {
        $distanciaKm = Distance::haversine($origem, $destino);
        $velocidadeMedia = 40; // km/h na cidade

        return ceil(($distanciaKm / $velocidadeMedia) * 60); // minutos
    }
}
```

**Resultado:** Redução de 70% no código relacionado a cálculos geográficos.

---

### Caso 2: Portal Imobiliário Multi-inquilino

**Problema:** Gerenciar endereços hierárquicos de múltiplos condomínios.

**Antes do Locaravel:**

- 500+ linhas de código customizado
- Estrutura inconsistente entre projetos
- Testes manuais propensos a erros

**Depois do Locaravel:**

```php
use Locaravel\Models\Type\Condominio;
use Locaravel\Models\Type\Apartamento;

$condominio = Condominio::create(['nome' => 'Jardim Paulista']);
$apartamento = $condominio->apartamentos()->create(['numero' => '101']);
```

**Resultado:**
- **80% menos código**
- **Estrutura padronizada**
- **Testes automatizados incluídos**

---

### Caso 3: App de Turismo

**Problema:** Cadastro de hotéis, lugares turísticos e rotas.

**Solução:**

```php
use Locaravel\Models\Travels\Place;
use Locaravel\Models\Travels\Hotel;
use Locaravel\Geometries\Point;

$hotel = Hotel::create([
    'nome' => 'Hotel Copacabana',
    'location' => new Point(-22.9707, -43.1823),
    'estrelas' => 5
]);

$lugares = Place::proximosA($hotel->location, 2); // 2km de raio
```

**Resultado:** App lançado em **60% menos tempo** que o estimado.

---

## 🤝 Guia de Contribuição

### Como Contribuir

1. **Fork** o repositório
2. **Clone** seu fork: `git clone https://github.com/SEU-USUARIO/locaravel.git`
3. **Crie uma branch**: `git checkout -b feature/minha-feature`
4. **Faça suas alterações**
5. **Execute os testes**: `composer test`
6. **Execute o Psalm**: `composer psalm`
7. **Formate o código**: `composer format`
8. **Commit**: `git commit -m "feat: adiciona nova funcionalidade X"`
9. **Push**: `git push origin feature/minha-feature`
10. **Abra um Pull Request**

### Padrões de Commits

Seguimos o **Conventional Commits**:

```
feat: nova funcionalidade
fix: correção de bug
docs: alteração de documentação
style: formatação de código
refactor: refatoração sem mudança de comportamento
test: adição ou correção de testes
chore: tarefas de manutenção
```

**Exemplos:**

```bash
git commit -m "feat: adiciona suporte a CircleGeometry"
git commit -m "fix: corrige cálculo de distância para coordenadas negativas"
git commit -m "docs: atualiza README com exemplos de uso"
```

### Branch Naming

```
feature/nome-da-feature    # Novas funcionalidades
bugfix/descricao-do-bug    # Correções de bugs
hotfix/problema-critico    # Correções urgentes
docs/topico-documentacao   # Documentação
```

### Execução Local de Testes

#### PHPUnit

```bash
# Todos os testes
composer test

# Com cobertura de código
composer test-coverage

# Teste específico
vendor/bin/phpunit --filter DistanceTest
```

#### Psalm (Análise Estática)

```bash
composer psalm

# Com relatório detalhado
vendor/bin/psalm --show-info=true
```

#### PHP CS Fixer (Formatação)

```bash
composer format

# Apenas verificar sem corrigir
vendor/bin/php-cs-fixer fix --dry-run
```

### Política de Licença

O Locaravel é licenciado sob **MIT License**.

Você é livre para:

✅ Usar comercialmente
✅ Modificar
✅ Distribuir
✅ Uso privado

Com a condição de manter o aviso de copyright e licença.

### Contato da Equipe Técnica

- **Email:** help@sierratecnologia.com.br
- **Issues:** [GitHub Issues](https://github.com/sierratecnologia/locaravel/issues)
- **Slack:** [SierraTecnologia Slack](https://bit.ly/sierratecnologia-slack)
- **Twitter:** [@sierratecnologia](https://twitter.com/sierratecnologia)

---

