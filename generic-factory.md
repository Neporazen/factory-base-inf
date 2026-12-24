# Generic Factory

Her platform kendi bağımlılıklarını factory.ts içinde açıkça bağlar. Ortak Factory<T> sınıfı nesne üretimini yönetir. TypeScript, üreticinin döndürdüğü sınıftan tipi çıkarır.

 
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

Tüm paketler aynı sınıfı kullanır. Her paket kendi factory nesnesini oluşturur. Böylece her modül için ayrı bir factory sınıfı yazmak gerekmez.

```typescript
// @common/factory/index.ts
export class Factory<T extends object> {
  private instance?: T
  constructor(private readonly creator: () => T) {}

  protected build(): T {
    return this.creator()
  }
  create(): T {
    return this.build()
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


### Kapsam ve özel işlemler

Üretici fonksiyon, constructor öncesi veya sonrasında paket özelinde işlem yapabilir. Yeni bir factory oluşturulduğunda yeni bir önbellek oluşur. Paylaşılması gereken her nesne için aynı factory dışa aktarımını kullan.

### Singleton sınırı

Bir paketin create() çağrısı sadece o paketin nesnesini yeniler. Bağımlılık getInstance() ile alınıyorsa paylaşılır. Global dinleyici kuran nesneleri tekrar üretirken dinleyicilerin birden çok kez bağlanmasını önle.

```mermaid
flowchart TD
  A["getInstance()"] --> B{"Nesne hazır mı?"}
  B -->|Evet| C["Paylaşılan nesne"]
  B -->|Hayır| D["build()"]
  D --> C
  E["create()"] --> F["Yeni nesne"]
```

> **Singleton ve yeni nesneler** — Aynı factory üzerinde iki getInstance() çağrısı aynı referansı verir. create() önbelleği değiştirmez.

## Config ve Common Logger

Config ayarları hazır olana kadar Logger oluşturulmamalıdır. Örnekte JSON yüklenir ve log seviyesi okunur. Config yüklenemediğinde başlangıç durur.

```typescript
// @common/config/index.ts
import { Factory } from '@common/factory'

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
export const configFactory = new Factory(
  () => new Config()
)
```



### Logger’ın varsayılan davranışı



```typescript
// @common/logger/index.ts
import { Factory } from '@common/factory'
import { configFactory } from '@common/config'

export class Logger {
  readonly logLevel = configFactory.getInstance().get('logLevel') ?? 'info'
  info(message: string) { console.info(message) }
  error(message: string) { console.error(message) }
}
export const loggerFactory = new Factory(
  () => new Logger()
)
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
import { Factory } from '@common/factory'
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
export const storageFactory = new Factory(
  () => new Storage(loggerFactory.getInstance())
)
```



```typescript
// @common/monitoring/index.ts
import { Factory } from '@common/factory'
import { loggerFactory, type Logger } from '@common/logger'

export class Monitoring {
  constructor(private readonly logger: Logger) {}
  track(event: string) { this.logger.info('Tracking: ' + event) }
}
export const monitoringFactory = new Factory(
  () => new Monitoring(loggerFactory.getInstance())
)
```

Bu iki varsayılan factory Common Logger kullanır. EC’de Monitoring sınıfını koruyup üreticisini EcLogger ile bağlayacağız.

```mermaid
flowchart TD
  A["EcStorage"] --> C["EcLogger"]
  B["Monitoring"] --> C
  C --> D["Config"]
```

> **EC’de paylaşılan Logger** — Monitoring yalnızca Logger’ın ortak metotlarını kullanır. EC Storage ise tip parametresi sayesinde aynı nesnenin EC’ye özgü metotlarına erişir.

## EcLogger tipini korumak

Üreticinin dönüş tipi EcLogger olduğu için factory ve singleton aynı tipi korur. Bu akışta type assertion veya instanceof kontrolü gerekmez.

```typescript
// @ec/logger/EcLogger.ts
import { Logger } from '@common/logger'

export class EcLogger extends Logger {
  readonly channelId = 'EC'
  override info(message: string) { super.info('[EC] ' + message) }
  sendAuditLog(message: string) { this.info('AUDIT ' + message) }
}

// @ec/logger/factory.ts
import { Factory } from '@common/factory'
import { EcLogger } from './EcLogger'

export const ecLoggerFactory = new Factory(() => new EcLogger())
```



### Paket kökünden tip ve değer



```typescript
// @ec/logger/index.ts
import { ecLoggerFactory } from './factory'
export const EcLogger = ecLoggerFactory.getInstance()
export type EcLogger = typeof EcLogger

// @ark/logger/index.ts
import { loggerFactory } from '@common/logger'
export const ArkLogger = loggerFactory.getInstance()
export type ArkLogger = typeof ArkLogger
```

EcLogger.ts sınıfı ve index.ts singleton’ı farklı modüllerde aynı adı taşıyabilir. index.ts içinde type ve const farklı isim alanlarını kullanır. ArkLogger, Common Logger’ın üyelerini sunar. EC kanalına özel channelId ve sendAuditLog burada bulunmaz.

```mermaid
flowchart TD
  A["new EcLogger()"] --> B["Factory&lt;EcLogger&gt;"]
  B --> C["EcLogger"]
  C --> D["sendAuditLog()"]
```

> **Tipin kaynağı** — new Factory(() => new EcLogger()) ifadesinden Factory<EcLogger> çıkarılır. Dönüş tipini Logger olarak genişletirsen EC üyeleri görünmez.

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

// @ec/storage/factory.ts
import { Factory } from '@common/factory'
import { ecLoggerFactory } from '@ec/logger/factory'
import { EcStorage } from './EcStorage'

export const ecStorageFactory = new Factory(
  () => new EcStorage(ecLoggerFactory.getInstance())
)
```



```typescript
// @ark/storage/ArkStorage.ts
import { Storage } from '@common/storage'

export class ArkStorage extends Storage {
  protected override key(name: string) { return 'ark_' + name }
}

// @ark/storage/factory.ts
import { Factory } from '@common/factory'
import { loggerFactory } from '@common/logger'
import { ArkStorage } from './ArkStorage'

export const arkStorageFactory = new Factory(
  () => new ArkStorage(loggerFactory.getInstance())
)
```

Factory bağlantıları kaynak koddan izlenebilir. EcStorage constructor’ına Common Logger vermek tip hatası üretir.

```mermaid
flowchart TD
  A["language"] --> B["EcStorage"]
  A --> C["ArkStorage"]
  B --> D["ec_language"]
  C --> E["ark_language"]
```

> **İki farklı anahtar** — EC kanal bilgisini Logger’dan okur. ARK, varsayılan Logger tipiyle çalışır. key() her işlemde çağrıldığı için get, set ve remove tutarlı kalır.

## Public API ve paket sınırları

Common Monitoring aynı sınıfta kalır. EC’de yalnızca onu üreten fonksiyon değişir. ARK doğrudan varsayılan monitoringFactory nesnesini kullanır.

```typescript
// @ec/monitoring/factory.ts
import { Factory } from '@common/factory'
import { Monitoring } from '@common/monitoring'
import { ecLoggerFactory } from '@ec/logger/factory'

export const ecMonitoringFactory = new Factory(
  () => new Monitoring(ecLoggerFactory.getInstance())
)
```



```typescript
// @ec/storage/index.ts
import { ecStorageFactory } from './factory'
export const EcStorage = ecStorageFactory.getInstance()
export type EcStorage = typeof EcStorage

// @ark/storage/index.ts
import { arkStorageFactory } from './factory'
export const ArkStorage = arkStorageFactory.getInstance()
export type ArkStorage = typeof ArkStorage

// @ec/monitoring/index.ts
import { ecMonitoringFactory } from './factory'
export const EcMonitoring = ecMonitoringFactory.getInstance()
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

Başka paketlerin kullandığı üreticiler için ./factory girişini ayrı derle. Bu girişten public index.ts dosyasına geri dönme. Her paketin kökünde singleton ve tipi yer alır. Mimari alt girişler dışa açılırsa uygulama importlarını lint kurallarıyla sınırlayabilirsin.

```mermaid
flowchart TD
  A["EcLogger"] --> B["EcLogger sınıfı"]
  C["ArkLogger"] --> D["Logger sınıfı"]
```

> **Kullanıcıya açılan nesneler** — Uygulama kodu sadece @ec veya @ark paket köklerini import eder. Common tipleri üretilen .d.ts dosyalarında görülebilir. Paket bağımlılıkları çözülebilir olmalıdır.

## Orchestrator ve yükleme sırası

Orchestrator ayarları yükler. Nesne seçimi paketlerde tanımlandığı için başlangıçta platform kaydı yoktur. İki orchestrator aynı başlatma fonksiyonunu da paylaşabilir.

```typescript
// @ec/orchestrator/index.ts
import { configFactory } from '@common/config'

export async function initialize() {
  await configFactory.getInstance().initialize()
}

// @ark/orchestrator/index.ts
import { configFactory } from '@common/config'

export async function initialize() {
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
    "./factory": {
      "types": "./dist/factory.d.ts",
      "import": "./dist/factory.js"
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
