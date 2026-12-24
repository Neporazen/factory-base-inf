# Register Factory

Orchestrator, ilk erişimden önce EC veya ARK için özel üreticileri kaydeder. Common factory’leri kayıt yoksa varsayılan sınıfları oluşturur.

 
```mermaid
flowchart TD
  ES[EcStorage] --> EL[EcLogger]
  EM[EcMonitoring] --> EL
  AS[ArkStorage] --> AL[Common Logger]
  AM[ArkMonitoring] --> AL
  EL --> C[Config]
  AL --> C
```

## Geliştiricinin gördüğü API

Uygulama geliştiricisi yalnızca kendi platformunun paketlerini kullanır. Paket kökünden gelen EcLogger hem singleton değeri hem de aynı nesnenin tipidir.

```typescript
import { EcLogger } from '@ec/logger'
import { EcStorage } from '@ec/storage'
import { EcMonitoring } from '@ec/monitoring'

const logger: EcLogger = EcLogger
logger.sendAuditLog('Login')
EcStorage.set('language', 'tr')
EcMonitoring.track('PageView')

// ARK uygulamasında
import { ArkLogger } from '@ark/logger'
import { ArkStorage } from '@ark/storage'

const arkLog: ArkLogger = ArkLogger
arkLog.info('Login')
ArkStorage.set('language', 'tr')
```

Sadece tip gerektiğinde import type { EcLogger } from '@ec/logger' yeterlidir. Bu import çalışma zamanında modülü yüklemez.

### Aynı dört paket, iki platform

| Common sınıfı | EC adı | ARK adı | Özel davranış |
| --- | --- | --- | --- |
| Config | EcConfig | ArkConfig | Ortak ayarlar |
| Logger | EcLogger | ArkLogger | EC kanal ve audit bilgisi |
| Storage | EcStorage | ArkStorage | ec_ ve ark_ önekleri |
| Monitoring | EcMonitoring | ArkMonitoring | Ortak sınıf, platform Logger’ı |

Common repository’si ortak sınıfları içerir. EC ve ARK repository’leri public API’yi, platform sınıflarını ve orchestrator’ı barındırır. Kod bloklarındaki @scope/paket/dosya.ts etiketleri kaynak dosyaları gösterir.

```mermaid
flowchart TD
  A["EcLogger"] --> B["Tip"]
  A --> C["Singleton"]
  B --> D["const log: EcLogger"]
  C --> E["EcLogger.info()"]
```

> **Bir ad, iki kullanım** — Tip tanımı derleme sırasında kullanılır. Değer olarak yapılan import, uygulama çalışırken tek bir paylaşılan nesneye ulaşır.

## Factory ve nesne yaşam döngüsü

Her Common paketi BaseFactory sınıfını genişletir. Uygulama başlarken Common için kayıt yapılmaz. Sadece platforma özgü üreticiler kaydedilir.

```typescript
// @common/factory/index.ts
export abstract class BaseFactory<T extends object> {
  private instance?: T
  private creator?: () => T
  protected abstract build(): T

  register(creator: () => T): void {
    if (this.instance || this.creator) throw new Error('Late or duplicate')
    this.creator = creator
  }
  create(): T {
    return this.creator ? this.creator() : this.build()
  }
  getInstance(): T {
    return this.instance ??= this.create()
  }
}
```

| Metot | Görev |
| --- | --- |
| build() | Varsayılan oluşturma adımını çalıştırır. |
| create() | Üreticiyi çağırarak yeni bir nesne verir. |
| getInstance() | İlk nesneyi saklar, sonraki çağrılarda onu döndürür. |
| register() | Özel üreticiyi ilk kullanımdan önce tanımlar. |

### Kapsam ve özel işlemler

Kayıt varsa build() atlanır. Her platformda zorunlu başlangıç işlemlerini ortak constructor içinde tut. Kontrol, tekrar kaydı ve singleton sonrasındaki kaydı reddeder. create() tek başına kayıtları kilitlemez. Kayıtları ilk create() öncesinde de tamamla.

### Singleton sınırı

Bir paketin create() çağrısı sadece o paketin nesnesini yeniler. Bağımlılık getInstance() ile alınıyorsa paylaşılır. Global dinleyici kuran nesneleri tekrar üretirken dinleyicilerin birden çok kez bağlanmasını önle.

```mermaid
flowchart TD
  A["İlk getInstance()"] --> B{"Kayıt var mı?"}
  B -->|Evet| C["creator()"]
  B -->|Hayır| D["build()"]
  C --> E["Paylaşılan nesne"]
  D --> E
```

> **İlk erişimde seçim** — Kayıt bir nesne üretmez. İlk getInstance() çağrısı sonucu saklar. Sonraki çağrılarda seçim tekrarlanmaz.

## Config ve Common Logger

Config ayarları hazır olana kadar Logger oluşturulmamalıdır. Örnekte JSON yüklenir ve log seviyesi okunur. Config yüklenemediğinde başlangıç durur.

```typescript
// @common/config/index.ts
import { BaseFactory } from '@common/factory'

export class Config {
  private values?: Record<string, string>
  async initialize() {
    const response = await fetch('/config.json')
    if (!response.ok) throw new Error('Config load failed')
    this.values = await response.json()
  }
  get(key: string): string | undefined {
    if (!this.values) throw new Error('Config is not ready')
    return this.values[key]
  }
}
class ConfigFactory extends BaseFactory<Config> {
  protected build(): Config {
    return new Config()
  }
}
export const configFactory = new ConfigFactory()
```



### Logger’ın varsayılan davranışı



```typescript
// @common/logger/index.ts
import { BaseFactory } from '@common/factory'
import { configFactory } from '@common/config'

export class Logger {
  readonly logLevel = configFactory.getInstance().get('logLevel') ?? 'info'
  info(message: string) { console.info(message) }
  error(message: string) { console.error(message) }
}
class LoggerFactory extends BaseFactory<Logger> {
  protected build(): Logger {
    return new Logger()
  }
}
export const loggerFactory = new LoggerFactory()
```

Config yüklemesi Logger’a bağlı bir HTTP istemcisi kullanırsa döngü oluşabilir. Başlangıç isteğini ve hata bildirimini ana Logger’dan bağımsız tut.

```mermaid
flowchart TD
  A["Config"] --> B["initialize()"]
  B -->|Başarılı| C["Logger"]
  B -->|Hata| D["Başlangıcı durdur"]
```

> **Başlatma sırası** — Config’in oluşturulması ve hazır olması ayrı adımlardır. Örnek, orchestrator’ın initialize() çağrısını tek sefer yaptığını varsayar.

## Storage ve Monitoring

Storage<TLogger extends Logger = Logger> içindeki sınır, ortak Logger API’sini garanti eder. Varsayılan tip Logger’dır. EC alt sınıfı kendi tipini açıkça seçer.

```typescript
// @common/storage/index.ts
import { BaseFactory } from '@common/factory'
import { loggerFactory, type Logger } from '@common/logger'

export class Storage<TLogger extends Logger = Logger> {
  constructor(protected readonly logger: TLogger) {}
  protected key(name: string): string { return name }

  get(name: string) {
    const key = this.key(name)
    this.logger.info('Reading ' + key)
    return localStorage.getItem(key)
  }
  set(name: string, value: string) {
    const key = this.key(name)
    this.logger.info('Writing ' + key)
    localStorage.setItem(key, value)
  }
  remove(name: string) {
    localStorage.removeItem(this.key(name))
  }
}
class StorageFactory extends BaseFactory<Storage> {
  protected build(): Storage {
    return new Storage(loggerFactory.getInstance())
  }
}
export const storageFactory = new StorageFactory()
```



```typescript
// @common/monitoring/index.ts
import { BaseFactory } from '@common/factory'
import { loggerFactory, type Logger } from '@common/logger'

export class Monitoring {
  constructor(private readonly logger: Logger) {}
  track(event: string) { this.logger.info('Tracking: ' + event) }
}
class MonitoringFactory extends BaseFactory<Monitoring> {
  protected build(): Monitoring {
    return new Monitoring(loggerFactory.getInstance())
  }
}
export const monitoringFactory = new MonitoringFactory()
```

Kayıtlı Logger, iki Common factory tarafından da aynı loggerFactory üzerinden alınabilir. EC Storage’ın ek tip ihtiyacı sonraki sayfada ele alınıyor.

```mermaid
flowchart TD
  A["EcStorage"] --> C["EcLogger"]
  B["Monitoring"] --> C
  C --> D["Config"]
```

> **EC’de paylaşılan Logger** — Monitoring yalnızca Logger’ın ortak metotlarını kullanır. EC Storage ise tip parametresi sayesinde aynı nesnenin EC’ye özgü metotlarına erişir.

## EcLogger tipini korumak

Ortak factory’nin dönüş tipini güvenle daraltmak için getEcLogger() kullanılır. Kayıt eksikse hata ilk kullanımda görünür.

```typescript
// @ec/logger/EcLogger.ts
import { Logger } from '@common/logger'

export class EcLogger extends Logger {
  readonly channelId = 'EC'
  override info(message: string) { super.info('[EC] ' + message) }
  sendAuditLog(message: string) { this.info('AUDIT ' + message) }
}

// @ec/logger/register.ts
import { loggerFactory } from '@common/logger'
import { EcLogger } from './EcLogger'

export function registerLogger() {
  loggerFactory.register(() => new EcLogger())
}
export function getEcLogger(): EcLogger {
  const value = loggerFactory.getInstance()
  if (!(value instanceof EcLogger)) throw new Error('Expected EcLogger')
  return value
}
```



### Paket kökünden tip ve değer



```typescript
// @ec/logger/index.ts
import { getEcLogger } from './register'
export const EcLogger = getEcLogger()
export type EcLogger = typeof EcLogger

// @ark/logger/index.ts
import { loggerFactory } from '@common/logger'
export const ArkLogger = loggerFactory.getInstance()
export type ArkLogger = typeof ArkLogger
```

EcLogger.ts sınıfı ve index.ts singleton’ı farklı modüllerde aynı adı taşıyabilir. index.ts içinde type ve const farklı isim alanlarını kullanır. ArkLogger, Common Logger’ın üyelerini sunar. EC kanalına özel channelId ve sendAuditLog burada bulunmaz.

```mermaid
flowchart TD
  A["Logger"] --> B{"instanceof EcLogger"}
  B -->|Evet| C["EcLogger"]
  B -->|Hayır| D["Hata"]
```

> **Tipin kaynağı** — register() çalışma anındaki nesneyi seçer. BaseFactory<Logger> dönüş tipi Logger kalır. instanceof kontrolü tipi güvenle daraltır.

## Platforma özgü Storage

EcStorage, Logger’ın ek üyelerini doğrudan kullanır. import type, Logger singleton’ını erken oluşturmaz. ARK için özel Logger sınıfına ihtiyaç yoktur.

```typescript
// @ec/storage/EcStorage.ts
import { Storage } from '@common/storage'
import type { EcLogger } from '@ec/logger'

export class EcStorage extends Storage<EcLogger> {
  protected override key(name: string) {
    return this.logger.channelId.toLowerCase() + '_' + name
  }
  override set(name: string, value: string) {
    this.logger.sendAuditLog('write ' + name)
    super.set(name, value)
  }
}

// @ec/storage/register.ts
import { storageFactory } from '@common/storage'
import { getEcLogger } from '@ec/logger/register'
import { EcStorage } from './EcStorage'

export function registerStorage() {
  storageFactory.register(() => new EcStorage(getEcLogger()))
}
```



```typescript
// @ark/storage/ArkStorage.ts
import { Storage } from '@common/storage'

export class ArkStorage extends Storage {
  protected override key(name: string) { return 'ark_' + name }
}

// @ark/storage/register.ts
import { storageFactory } from '@common/storage'
import { loggerFactory } from '@common/logger'
import { ArkStorage } from './ArkStorage'

export function registerStorage() {
  storageFactory.register(() => new ArkStorage(loggerFactory.getInstance()))
}
```

getEcLogger() çağrısı kayıtlı fonksiyonun içindedir. Bu sayede EC Logger ancak Storage oluşturulurken istenir.

```mermaid
flowchart TD
  A["language"] --> B["EcStorage"]
  A --> C["ArkStorage"]
  B --> D["ec_language"]
  C --> E["ark_language"]
```

> **İki farklı anahtar** — EC kanal bilgisini Logger’dan okur. ARK, varsayılan Logger tipiyle çalışır. key() her işlemde çağrıldığı için get, set ve remove tutarlı kalır.

## Public API ve paket sınırları

Storage’ın ortak factory’si Storage tipini döndürür. Örnekte iki alt sınıf da aynı public metotları sunar. Yeni public üyeler eklenirse EcLogger örneğindeki gibi doğrulanmış bir erişim gerekir.

```typescript
// @ec/storage/index.ts
import { storageFactory } from '@common/storage'
export const EcStorage = storageFactory.getInstance()
export type EcStorage = typeof EcStorage

// @ark/storage/index.ts
import { storageFactory } from '@common/storage'
export const ArkStorage = storageFactory.getInstance()
export type ArkStorage = typeof ArkStorage

// @ec/monitoring/index.ts
import { monitoringFactory } from '@common/monitoring'
export const EcMonitoring = monitoringFactory.getInstance()
export type EcMonitoring = typeof EcMonitoring

// @ark/monitoring/index.ts
import { monitoringFactory } from '@common/monitoring'
export const ArkMonitoring = monitoringFactory.getInstance()
export type ArkMonitoring = typeof ArkMonitoring

// @ec/config/index.ts
import { configFactory } from '@common/config'
export const EcConfig = configFactory.getInstance()
export type EcConfig = typeof EcConfig

// @ark/config/index.ts
import { configFactory } from '@common/config'
export const ArkConfig = configFactory.getInstance()
export type ArkConfig = typeof ArkConfig
```



### Paketleme kuralı

Kayıt yapan paketler ./register girişini ayrı derler. Bu giriş, singleton oluşturan index.ts dosyasını import etmemelidir. Her paketin kökünde singleton ve tipi yer alır. Mimari alt girişler dışa açılırsa uygulama importlarını lint kurallarıyla sınırlayabilirsin.

```mermaid
flowchart TD
  A["EcLogger"] --> B["EcLogger sınıfı"]
  C["ArkLogger"] --> D["Logger sınıfı"]
```

> **Kullanıcıya açılan nesneler** — Uygulama kodu sadece @ec veya @ark paket köklerini import eder. Common tipleri üretilen .d.ts dosyalarında görülebilir. Paket bağımlılıkları çözülebilir olmalıdır.

## Orchestrator ve yükleme sırası

Her uygulama kendi orchestrator’ını bir kez çalıştırır. Common için kayıt yapılmaz. EC iki üretici, ARK yalnızca Storage üreticisi kaydeder.

```typescript
// @ec/orchestrator/index.ts
import { configFactory } from '@common/config'
import { registerLogger } from '@ec/logger/register'
import { registerStorage } from '@ec/storage/register'

export async function initialize() {
  registerLogger()
  registerStorage()
  await configFactory.getInstance().initialize()
}

// @ark/orchestrator/index.ts
import { configFactory } from '@common/config'
import { registerStorage } from '@ark/storage/register'

export async function initialize() {
  registerStorage()
  await configFactory.getInstance().initialize()
}
```



### Template giriş dosyası



```typescript
import { initialize } from '@ec/orchestrator'

async function bootstrap() {
  await initialize()
  const { startApplication } = await import('./application')
  startApplication()
}
bootstrap().catch(error => console.error('Startup failed', error))
```

ARK girişinde @ark/orchestrator kullanılır. İlk import zincirinde public API’yi dolaylı yükleyen bir toplu dışa aktarım bulunmamalıdır.

### Örnek ESM dışa aktarımları · @ec/logger

 

```json
{
  "name": "@ec/logger",
  "type": "module",
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./register": {
      "types": "./dist/register.d.ts",
      "import": "./dist/register.js"
    }
  }
}
```

```mermaid
flowchart TD
  A["Orchestrator"] --> B["Config hazır"]
  B --> C["Dinamik import"]
  C --> D["Singleton erişimi"]
  D --> E["startApplication()"]
```

> **İlk erişimden önce** — Uygulama modülü ancak Config hazırken yüklenir. React useEffect içinde başlatmak, statik import edilen singleton’lar için geç kalabilir.

## Doğrulama ve mimari seçim

EC ve ARK örneklerini ayrı uygulama başlangıçlarıyla sınayın. EC’de Storage ile Monitoring aynı EcLogger’ı, ARK’ta aynı Common Logger’ı kullanmalıdır.

```typescript
// EC tüketici testi
import { EcLogger } from '@ec/logger'
const ec: EcLogger = EcLogger
ec.sendAuditLog('Login')
console.assert(ec.channelId === 'EC')

// ARK tip testi · yalnızca tsc --noEmit ile çalıştırılır
import type { ArkLogger } from '@ark/logger'
declare const ark: ArkLogger
// @ts-expect-error ARK Logger bu metodu sunmaz
ark.sendAuditLog('Login')
```

| Kontrol | EC | ARK |
| --- | --- | --- |
| Storage anahtarı | ec_language | ark_language |
| Monitoring çıktısı | [EC] Tracking: PageView | Tracking: PageView |
| Logger sınıfı | EcLogger | Logger |
| Public tip | EcLogger | ArkLogger |


### Karar tablosu

| Ölçüt | Generic Factory | Register Factory |
| --- | --- | --- |
| Bağımlılık seçimi | factory.ts bağlantıları | Orchestrator kaydı |
| EC’ye özel tip | Üreticiden çıkarılır | Doğrulamayla daraltılır |
| Yeni Logger tüketicisi | Açık bağlantı gerekebilir | Ortak factory yeterli olabilir |
| İlk erişim | Config hazır olmalı | Kayıt ve Config hazır olmalı |
| Aynı ortamda iki platform | Ayrı üreticiler mümkün | Ayrı factory kapsamı gerekir |

Platforma özgü üyeler sık kullanılıyorsa Generic Factory tipleri taşımayı kolaylaştırır. Çok sayıda ortak paket aynı Logger API’siyle çalışıyorsa Register Factory tekrarları azaltabilir.

Her iki örnekte Config ortak bir singleton’dır. Aynı ortamda iki ayrı ayar kümesi gerekiyorsa Config de platforma göre ayrılmalıdır. Kod örnekleri tarayıcı ve ayrı uygulama başlangıçları varsayar.

```mermaid
flowchart TD
  A["getInstance()"] --> C["Aynı nesne"]
  B["getInstance()"] --> C
  D["create()"] --> E["Yeni nesne"]
```

> **Tekil nesne kontrolü** — Üretim paketlerinde aynı modülün iki kopyası varsa iki önbellek oluşabilir. Özellikle Module Federation için host ve remote birlikte test edilmelidir.
